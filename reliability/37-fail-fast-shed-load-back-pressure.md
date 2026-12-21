# 37. Stability Patterns phía Server: Fail Fast, Shed Load, Back Pressure

> Nhóm pattern tiếp theo gồm **Fail Fast**, **Shed Load** và **Back Pressure**. Ba pattern này **liên quan với nhau** và được cài đặt **phía server**, tức thuộc về **server component**. Ba pattern trước đó ([Timeouts](34-timeouts.md), [Retries](35-retries.md), [Circuit Breaker](36-circuit-breaker.md)) là **phía client**.

---

## 0. Phân loại các stability pattern đã học

| Phía | Pattern |
|------|---------|
| **Client** | Timeouts, Retries, Circuit Breaker |
| **Server** | **Fail Fast, Shed Load, Back Pressure** (bài này) |

---

## 1. Fail Fast (Thất bại nhanh)

### 1.1. Kịch bản: service khởi động thiếu cấu hình

Một service đang **khởi động** và phát hiện **thiếu một số tham số thiết yếu** hoặc **biến môi trường (environment variables)**. Khi đó có **2 lựa chọn**:

| Lựa chọn | Mô tả |
|----------|-------|
| **A. Chạy tiếp** | Dùng **giá trị mặc định** (hoặc bỏ qua tham số thiếu) và tiếp tục phục vụ client |
| **B. Fail Fast** | **Tắt service ngay lập tức** và **cảnh báo** hoặc **gửi thông báo** rằng service đã tắt vì lỗi cụ thể |

### 1.2. Vì sao lựa chọn A nguy hiểm?

- Có **nhiều trường hợp** dùng giá trị mặc định là **ổn**.
- Nhưng cũng có **nhiều trường hợp** mà chạy với giá trị mặc định hoặc thiếu giá trị nghĩa là **che giấu lỗi**:
  - Lỗi bị phát hiện **muộn**, bởi **client** hoặc qua một cơ chế khác.
  - Đến lúc phát hiện thì **đã quá muộn**.

```
  CHẠY TIẾP với default sai:
  Khởi động ──► chạy "bình thường" ──► ... vài ngày ... ──► khách hàng phát hiện dữ liệu sai ──► 💥 quá muộn
                (lỗi bị che giấu)

  FAIL FAST:
  Khởi động ──► phát hiện thiếu DB_PASSWORD ──► ❌ TẮT NGAY + 🔔 cảnh báo ──► sửa cấu hình ──► khởi động lại ✅
```

👉 Cần **đánh giá cẩn thận** từng trường hợp. Ngay khi phát hiện vấn đề nghiêm trọng, **service đang khởi động phải tự tắt**.

### 1.3. Các tình huống Fail Fast khác

| Tình huống | Fail Fast nghĩa là |
|------------|-------------------|
| **Lỗi validation** (dữ liệu đầu vào sai) | Từ chối **ngay**, không xử lý tiếp nửa chừng |
| **Circuit breaker đang Open** khi gọi một service | **Trả lỗi/timeout request ngay lập tức**, không cố gọi và chờ |
| Circuit breaker Open và **không có** default hay cached value | **Trả lỗi về ngay**, đúng như [bài 36](36-circuit-breaker.md). Đây cũng là fail fast |

---

## 2. Shed Load (Giảm tải / Cắt bớt tải)

### 2.1. Ý tưởng

- Server phát hiện mình **không thể xử lý toàn bộ tải** từ client vì **tải quá cao**.
- Nếu tải **giảm xuống** thì xử lý được. Nói cách khác, server chỉ xử lý được **một phần** tải.

**Ví dụ:**

```
  100 request/giây ──►  ┌─────────────────────────────┐
                        │  Service (năng lực: 60 rps) │
                        │                             │
                        │  60 request  ──► ✅ xử lý   │
                        │  40 request  ──► ❌ TỪ CHỐI │  (không xếp hàng!)
                        └─────────────────────────────┘
```

- Nhận **100 request/giây**, nhưng chỉ xử lý được **60 request/giây**.
- **40 request còn lại**: thay vì **xếp hàng (queue)**, service **từ chối luôn**.

### 2.2. Vì sao không xếp hàng?

```
  NẾU XẾP HÀNG:   mỗi giây thêm 40 request vào hàng đợi
  t=1s: [40]   t=10s: [400]   t=60s: [2400] ──► hàng đợi phình to mãi
  ──► client nhận response SAU RẤT LÂU (hoặc bị timeout) ──► trải nghiệm tệ
```

- Nếu chọn xếp hàng, **hàng đợi sẽ phình to dần**.
- Client sẽ nhận response **sau một độ trễ rất lớn**.
- Trong nhiều trường hợp, điều này **làm xấu trải nghiệm** của client, hoặc làm giảm **khả năng gửi request** của client.

👉 Khi đó nên dùng chiến lược **shed load**.

### 2.3. Shed Load khác Fail Fast thế nào?

| | Fail Fast | Shed Load |
|---|-----------|-----------|
| Năng lực xử lý lúc đó | **Không xử lý được BẤT KỲ request nào** (trong phạm vi server component đó) | **Xử lý được một phần** request |
| Hành động | Từ chối/tắt **toàn bộ** | **Xử lý phần có thể**, **buộc phải từ chối** phần còn lại |

### 2.4. Nguyên nhân cần Shed Load

- Đã chạm **giới hạn đồng thời (concurrency limits)**: **thread**, **connection**, **số lượng request**.
- **Không đáp ứng được SLA**, vì service **phụ thuộc vào service khác** đang gây chậm.

👉 Dù lý do là gì: thay vì **bắt client chờ** rồi sau đó gửi thông báo **timeout**, nếu ta biết trước **xếp hàng cũng vô ích** thì **tốt hơn là shed load**, tức từ chối ngay.

---

## 3. Back Pressure (Áp lực ngược)

### 3.1. Ý tưởng

Back Pressure **rất giống Shed Load**. Khác biệt duy nhất:

> **Back Pressure được áp dụng bên trong một ranh giới hệ thống (system boundary), nơi ta KIỂM SOÁT ĐƯỢC CLIENT.**

### 3.2. Cách hoạt động

```
  ┌──────────────────────────── SYSTEM BOUNDARY (ta kiểm soát cả client) ─────────────────────────────┐
  │                                                                                                   │
  │   Client (code của ta)                                         Service                            │
  │       │ ── request ──────────────────────────────────────────► │ quá tải → SHED LOAD (từ chối)    │
  │       │ ◄──────────────────────────────── ❌ rejected ──────── │                                  │
  │       │  ⏳ chờ 1s (exponential backoff)                        │                                  │
  │       │ ── request ──────────────────────────────────────────► │ vẫn quá tải → ❌                 │
  │       │  ⏳ chờ 2s, rồi 4s, ...                                 │                                  │
  │       │ ── request ──────────────────────────────────────────► │ đã ổn → ✅                       │
  │                                                                                                   │
  │   ⇒ Service shed load  ⇒  client tự CHẬM LẠI  ⇒  tốc độ request giảm  ⇒  "áp lực ngược" lên client │
  └───────────────────────────────────────────────────────────────────────────────────────────────────┘
```

1. Giống shed load: service quá tải thì **từ chối** request.
2. Nhưng vì **client nằm trong tầm kiểm soát của ta**, client **thấy request bị từ chối**.
3. Client thực hiện **exponential backoff**: gọi lại server **sau một khoảng trễ**.
4. Nếu **vẫn không giải quyết được**, client **tăng khoảng trễ** thêm nữa.

👉 Ý nghĩa:
- Service, bằng cách **shed load**, đang **làm chậm client** một cách hiệu quả.
- Tức là service tạo ra **áp lực ngược (back pressure)** lên client.
- Nhờ vậy **tốc độ request** mà service nhận được **giảm xuống**.

### 3.3. Áp dụng cho client "không hoàn toàn trong tầm kiểm soát"

Back pressure **vẫn áp dụng được** cả cho những client **thường không nằm trong tầm kiểm soát** của ta:

| Loại client | Vì sao vẫn kiểm soát được |
|-------------|---------------------------|
| **Trình duyệt (browser)**, đặc biệt **JavaScript Single Page Application** | Các **lời gọi AJAX** do **script** thực hiện, và script đó **tải về từ chính server của ta**. Ta viết script để **tự backoff** khi thấy server đang shed load |
| **Mobile app** do ta cung cấp cho khách hàng | Code app do **ta viết**, nên áp dụng được cùng chiến lược |

```
  Server ──(tải JS/SPA về)──► Browser
  Browser chạy JS của TA ──AJAX──► Server quá tải ──❌──► JS tự backoff (1s, 2s, 4s...) ✅
```

---

## 4. So sánh 3 pattern phía server

| Pattern | Khi nào | Server làm gì | Client làm gì |
|---------|---------|---------------|---------------|
| **Fail Fast** | **Không thể** xử lý **bất kỳ** request nào (thiếu cấu hình, lỗi validation, dependency đang Open...) | **Tắt ngay** hoặc **từ chối ngay** và cảnh báo | Nhận lỗi **ngay**, không phải chờ |
| **Shed Load** | Chỉ xử lý được **một phần** tải | Xử lý phần có thể, **từ chối phần dư** (không xếp hàng) | Nhận lỗi **ngay** cho phần bị từ chối |
| **Back Pressure** | Như Shed Load, nhưng **client do ta kiểm soát** | Shed load | **Exponential backoff**, tự **giảm tốc độ** gửi |

> 💡 Điểm chung của cả ba: **trả lời "không" thật nhanh còn tốt hơn bắt client chờ lâu rồi mới thất bại.**

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Fail Fast khi khởi động, trong thực tế:**
>   - Validate cấu hình ngay lúc start, ví dụ Spring Boot `@Validated` + `@ConfigurationProperties`.
>   - Trên **Kubernetes**, container tự thoát với exit code khác 0, sẽ bị restart (CrashLoopBackOff) và **không được đưa vào phục vụ** (readiness probe thất bại), nên lỗi lộ ra ngay khi deploy.
> - **Mã HTTP khi shed load:**
>   - **503 Service Unavailable** (server quá tải) hoặc **429 Too Many Requests** (vượt hạn mức của client).
>   - Nên kèm header **`Retry-After`** để client biết chờ bao lâu.
>   - Liên hệ [bài 35 – Retries](35-retries.md).
> - **Shed load thông minh:**
>   - **Theo độ ưu tiên:** giữ request quan trọng (ví dụ thanh toán), bỏ request ít quan trọng (ví dụ gợi ý, analytics).
>   - **Bỏ request đã quá hạn:** client đã timeout rồi thì xử lý cũng vô ích.
>   - **Adaptive concurrency limit:** tự điều chỉnh giới hạn theo độ trễ đo được, ví dụ thư viện `concurrency-limits` của Netflix.
> - **Shed Load và Rate Limiting:**
>   - **Rate limiting** giới hạn theo **hạn mức của từng client** (quota), ví dụ 100 request/phút/API key.
>   - **Shed load** dựa trên **tình trạng thực tế của server** (đã quá tải chưa).
>   - Hai cách thường dùng **cùng nhau**.
> - **Back Pressure ở các tầng khác:**
>   - **TCP flow control** (receive window).
>   - **Reactive Streams** (`request(n)` trong Project Reactor / RxJava / Akka Streams).
>   - **Kafka consumer** theo mô hình **pull**, nên consumer tự quyết tốc độ.
>   - **Bounded queue**: hàng đợi có giới hạn, đầy thì chặn hoặc từ chối producer.
> - **Liên hệ System Performance:** hàng đợi không giới hạn làm **latency tăng không giới hạn** khi tải vượt năng lực (theo queueing theory, khi utilization tiến tới 100% thì thời gian chờ tiến tới ∞). Đó là lý do shed load **không xếp hàng**.

---

## 💡 Ý chính

> - **Fail Fast, Shed Load, Back Pressure** là các pattern **phía server**.
> - **Fail Fast:** khi **không thể phục vụ đúng** (thiếu tham số hoặc biến môi trường thiết yếu, lỗi validation, circuit breaker Open mà không có fallback) thì **dừng hoặc trả lỗi ngay**. Không chạy tiếp với default sai, vì như vậy là **che giấu lỗi**, đến khi phát hiện thì đã quá muộn.
> - **Shed Load:** xử lý được **một phần** tải (ví dụ 60/100 rps) thì **từ chối phần dư ngay**, **không xếp hàng**, vì hàng đợi chỉ làm client chờ lâu rồi timeout.
> - **Back Pressure:** shed load cộng với **client do ta kiểm soát**. Client thấy bị từ chối thì **exponential backoff** và tự **giảm tốc độ** gửi. Áp dụng được cả cho **SPA (JavaScript tải từ server)** và **mobile app**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "we can continue to serve **declines**" | serve **clients** | Lỗi nhận dạng giọng nói |
| "or **the other choices that we can** immediately shut down" | the other **choice is that we can**... | Lỗi ngữ pháp |
| "because **the load too high**" | the load **is** too high | Thiếu động từ |
| "if it **choose** to actually queue" | if it **chooses** | Chia động từ |
| "the circuit breaker is **on**" | circuit breaker is **open** | Ngữ cảnh: circuit Open (ngắt), không phải "on". Dễ nhầm vì "on" gợi ý "đang bật" |
| "if that also doesn't **dissolve** the problem" | doesn't **resolve** the problem | Lỗi nhận dạng |
| "the **AX** calls that client is making" | **AJAX** calls | Lỗi nhận dạng |
| "on **server sites**" | **server side** | Đồng âm sites/side |
| "if we are providing our **clients'** mobile applications" | providing our clients **with** mobile applications | Ý: ta cung cấp mobile app cho khách hàng |
| "Here, by meaning this, we should fail this service" | Ý là: **service này** phải fail (tự tắt), chứ không phải cả hệ thống | Giảng viên tự làm rõ "fail the system" nghĩa là "fail the service" |
