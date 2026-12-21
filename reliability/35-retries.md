# 35. Stability Pattern 2: Retries (Thử lại)

> Pattern ổn định thứ hai là **Retries**. Giống [Timeouts (bài 34)](34-timeouts.md), pattern này cũng áp dụng cho **thành phần client**.

---

## 1. Retry dùng cho loại lỗi nào?

| Loại lỗi | Có nên retry? | Lý do |
|----------|---------------|-------|
| **Transient failure** (lỗi tạm thời, ví dụ do race condition) | ✅ Có | Thử lại thì có thể thành công |
| **System error** (lỗi hệ thống, ví dụ instance sập) | ✅ Có | Thử lại sang instance khác thì thành công |
| **Functional error** (lỗi nghiệp vụ / chức năng) | ❌ **Không** | Thử bao nhiêu lần cũng ra **cùng một lỗi** |

---

## 2. Trường hợp 1: Transient failure do race condition

**Ví dụ: dịch vụ đặt vé xem phim**

```
  Client 1 ──"đặt ghế A5"──┐
                           ├──► Reservation Service ──► Client 1: ✅ thành công
  Client 2 ──"đặt ghế A5"──┘                          └► Client 2: ❌ thất bại (ghế đã bị lấy)

  Client 2 RETRY ──"đặt ghế còn trống"──► Reservation Service ──► ✅ thành công (ghế khác)
```

- Nhiều client cùng đặt vé. **Race condition** xảy ra: hai client cùng đặt **một ghế**.
- Một client thành công, client kia **thất bại**.
- Đây là **lỗi tạm thời (transient)** vì nó do race condition gây ra.
- Nếu client kia **retry**, nó có thể đặt được **một ghế khác còn trống**, và giao dịch thành công.

---

## 3. Trường hợp 2: System error (instance sập)

```
                          ┌──────────────────────┐
  Client ──① gọi ───────► │ Service A – Inst 1 ✗ │  (sập giữa chừng)
     │                    └──────────────────────┘
     │                    ┌──────────────────────┐
     └──② RETRY ────────► │ Service A – Inst 2 ✅│  (qua LB, hoặc client tự chọn)
                          └──────────────────────┘
```

- Service A có **2 instance**. Client gọi Service A, và đúng lúc đó **instance đang xử lý sập**.
- Client **retry**, và request đi tới **instance khác còn sống**:
  - qua **Load Balancer** ở giữa, hoặc
  - client **tự có logic** chọn instance khác còn khả dụng (client-side LB, xem [scalability/25](../scalability/25-discovery-service-client-side-lb.md)).
- Đây cũng là lỗi **tạm thời**, vì gọi sang instance còn sống là **khôi phục được**.

---

## 4. Khi nào retry **không** giúp ích: Functional error

- Service trả về **lỗi chức năng**, ví dụ **thiếu thông tin** ở phía backend hoặc trong request của client, nên request **không thể thực hiện được**.
- Client retry **bao nhiêu lần** cũng nhận **cùng một lỗi**.
- 👉 **Không retry** những lỗi này.

### Thiết kế: dùng **mã trả về** để báo có nên retry không

- Service phải **cho client biết qua return code** rằng lỗi là:
  - **transient hoặc system error**, nên **retry**, hay
  - **loại lỗi khác**, **không đáng retry**.
- Với ứng dụng **RESTful**: trả về **HTTP 503 (Service Unavailable)** để báo client có thể **tự quyết định có retry hay không, và khi nào retry**.

```
  HTTP 503 Service Unavailable   ──►  "Tạm thời lỗi, bạn có thể thử lại"     ✅ retry
  HTTP 400 Bad Request           ──►  "Request của bạn sai/thiếu thông tin"  ❌ không retry
```

---

## 5. Exponential Backoff (lùi thời gian theo cấp số nhân)

### 5.1. Ý tưởng

Khi retry, client nên cấu hình **exponential backoff**: **mỗi lần thất bại thì chờ lâu gấp đôi** trước khi thử lại.

**Ví dụ:** một DB chỉ có **1 instance** bị sập và đang được **khởi động lại**. Đây không phải thiết kế lý tưởng, nhưng giúp minh họa ý chính.

```
  Lần thử:   #1 ✗      #2 ✗        #3 ✗              #4 ✗                         #5 ✅
             │──1s──►│────2s────►│──────4s──────►│───────────8s───────────►│ ... (16s)
                                                                     (DB đã khởi động xong)
```

- Chờ **1 giây** rồi thử. Thất bại thì chờ **2 giây**, rồi **4 giây**, **8 giây**, **16 giây**...
- Hữu ích khi **lời gọi quan trọng** và client **có thể chờ được**.

### 5.2. Exponential Backoff + **Random Jitter** (thời gian chờ ngẫu nhiên)

**Vấn đề:** Service A có **2 instance**, mỗi instance nhận **50% tải**, và đây là lượng tải **lớn**. Nếu **Instance 1 sập**, **toàn bộ** tải của nó **đột ngột dồn** sang Instance 2 **cùng một lúc**.

```
  KHÔNG jitter:  tất cả client retry cùng lúc  ──► ████████ đổ dồn vào Inst 2 ──► 💥 quá tải
                 t=1s: ████████  t=2s: ████████  t=4s: ████████   (dồn thành từng "đợt sóng")

  CÓ jitter:     mỗi client chờ thêm một khoảng ngẫu nhiên
                 t≈1s: ██ ██  ██ █ ██   ██ █  ██ ██   ──► tải dàn trải, Inst 2 chịu được ✅
```

👉 Kết hợp **exponential backoff** với **thời gian chờ ngẫu nhiên (random jitter)** để **không phải tất cả request** cùng chuyển sang instance kia **một lúc**.

---

## 6. Retry nguy hiểm: thực hiện **hai lần** một thao tác đã thành công

### Kịch bản

```
  Client ──① request ──► Service A – Inst 1
                              │ ② xử lý THÀNH CÔNG (đã ghi DB: trừ tiền 100k)
                              │ ③ 💥 SẬP trước khi gửi response
  Client ◄── ✗ (không nhận được response) ───┘
  Client ──④ RETRY ──► Service A – Inst 2 ──► ⑤ ghi DB lần nữa: trừ tiền 100k  ❌❌ (trừ 2 lần!)
```

- Client gọi Instance 1. Instance 1 **xử lý xong**, nhưng **ngay sau đó, trước khi trả response, thì sập**.
- Request **thực ra đã được xử lý**, nhưng **client không biết**, nên client **retry**.
- Nếu request đó **thay đổi dữ liệu trong DB**, thay đổi sẽ bị **thực hiện hai lần**.

### Giải pháp: **Idempotency Token** (khóa lũy đẳng)

```
  Client ──request (id = REQ-123)──► Inst 1 ──► DB: ghi thay đổi + lưu "REQ-123 đã xử lý" ──► 💥 sập
  Client ──RETRY (id = REQ-123)────► Inst 2 ──► kiểm tra DB: "REQ-123" đã tồn tại?
                                                  ├─ CÓ   ──► KHÔNG làm lại, trả "đã xử lý rồi" ✅
                                                  └─ CHƯA ──► xử lý bình thường
```

1. Khi gửi request, client đính kèm **một Request ID** (idempotency token).
2. Service **lưu Request ID vào DB**, đánh dấu "request này đã được thực hiện".
3. Khi request được retry, instance xử lý lần retry thấy **Request ID đã tồn tại** và đã được phục vụ, nên **không thực hiện lại**. Nó chỉ trả về rằng **request đã được xử lý**.

👉 Những request như vậy gọi là **idempotent request**. Chúng **tuyệt đối cần thiết** mỗi khi thiết kế hệ thống có retry.

> Liên hệ: idempotency đã gặp ở [scalability/40 – Event-based SAGA](../scalability/40-event-based-saga.md).

---

## 7. Tổng kết

| Khía cạnh | Nội dung |
|-----------|---------|
| Áp dụng cho | Thành phần **client** |
| Retry khi | **Transient failure** (race condition), **system error** (instance sập) |
| Không retry khi | **Functional error** (thiếu thông tin, request sai) |
| Báo hiệu | Dùng **return code**, ví dụ HTTP **503** thì client tự quyết định có retry và retry khi nào |
| Cách retry | **Exponential backoff** (1s, 2s, 4s, 8s...) **cộng random jitter** |
| Rủi ro | Thực hiện thao tác **hai lần**, nên dùng **idempotency token / request ID** |

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Mã HTTP thường được coi là retry được:**
>   - **408** Request Timeout.
>   - **429** Too Many Requests: nên tôn trọng header **`Retry-After`**.
>   - **502** Bad Gateway, **503** Service Unavailable (cũng có thể kèm `Retry-After`), **504** Gateway Timeout.
>   - **500** thì tùy trường hợp.
>   - Các mã **4xx còn lại** (400, 401, 403, 404, 422...) **không retry**.
> - **Race condition đặt vé:** thực tế thường trả **409 Conflict**. Việc "đặt ghế khác" là client **chọn lại**, chứ không phải gửi lại **y nguyên** request cũ. Gửi lại y nguyên ghế A5 thì vẫn thất bại.
> - **Công thức jitter phổ biến** (theo AWS Architecture Blog):
>   - **Full jitter:** `sleep = random(0, min(cap, base × 2^attempt))`.
>   - Ngoài ra còn *equal jitter* và *decorrelated jitter*.
> - **Luôn giới hạn retry:** số lần thử tối đa (ví dụ 3–5) và tổng thời gian tối đa. Retry vô hạn chính là một kiểu "tự DDoS".
> - **Retry storm / khuếch đại retry:** nếu **mỗi tầng** trong chuỗi gọi đều retry 3 lần, chuỗi 3 tầng có thể biến 1 request thành **3³ = 27** request đổ vào tầng cuối. Nguyên tắc: **chỉ retry ở một tầng** (thường gần client nhất), hoặc dùng **retry budget** (ví dụ retry không quá 10% tổng request).
> - **Kết hợp pattern:**
>   - Mỗi lần retry phải có **timeout** ([bài 34](34-timeouts.md)).
>   - Khi lỗi kéo dài, **Circuit Breaker** sẽ **dừng retry** để không dồn thêm tải vào service đang hỏng.
> - **Idempotency theo HTTP method:** `GET`, `PUT`, `DELETE` vốn idempotent theo đặc tả. `POST` thì **không**, nên cần **`Idempotency-Key`** header (ví dụ API của Stripe).
> - **Thư viện:** **Resilience4j** / **Spring Retry** (Java), **Polly** (.NET), **tenacity** (Python). Các service mesh như **Istio / Envoy** cũng có cấu hình retry sẵn.

---

## 💡 Ý chính

> - **Retry** áp dụng cho **client**. Chỉ dùng cho lỗi **tạm thời**:
>   - **race condition**: thử lại thì đặt được ghế khác;
>   - **instance sập**: thử lại thì sang instance khác.
> - **Không retry lỗi chức năng.** Service phải báo qua **return code** (ví dụ HTTP 503 nghĩa là có thể retry).
> - Retry với **exponential backoff** (1s, 2s, 4s, 8s...) **cộng random jitter**, để không dồn toàn bộ tải sang instance còn lại cùng một lúc.
> - Request đã xử lý xong nhưng response bị mất có thể bị **làm hai lần**. Giải pháp là **idempotency token (request ID)** lưu trong DB: thấy ID đã có thì không làm lại.
> - Retry giúp **ổn định hệ thống** khi có **lỗi tạm thời**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "with some random **X (mumbles)** time" | random **jitter / wait** time | Giảng viên nói không rõ. Ngữ cảnh là **jitter**, tức thời gian chờ ngẫu nhiên |
| "retry after one second, two seconds, four seconds, **then 16 seconds**" | 1, 2, 4, **8**, 16 giây | Giảng viên bỏ sót **8 giây** trong dãy cấp số nhân |
| "The situation where retries **does** not help us" | retries **do** not help | Chia động từ số nhiều |
| "the way to design that is, **is** to indicate" | the way to design that is to indicate | Lặp từ |
| "this will drive the point" | this will **drive home** the point | Thành ngữ: làm rõ ý |
| "if the other **service** which is retrying the request finds..." | the other **instance** that processes the retried request | Ý là instance xử lý request retry |
| "we should use **idempotent tokens**" | **idempotency** tokens | Thuật ngữ chuẩn là "idempotency token/key". "Idempotent" là tính từ chỉ request |
