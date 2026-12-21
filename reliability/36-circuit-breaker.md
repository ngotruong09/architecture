# 36. Stability Pattern 3: Circuit Breaker (Cầu dao ngắt mạch)

> Pattern ổn định tiếp theo là **Circuit Breaker**. Giống [Timeouts](34-timeouts.md) và [Retries](35-retries.md), đây cũng là pattern **phía client**: client gọi một service sẽ tự cài đặt pattern này.

---

## 1. Ý tưởng cơ bản

- Client viết code sao cho nó **theo dõi tỷ lệ lỗi (failure rate)** của các request mình gửi đi.
- Ví dụ client gọi **Service A**, nó ghi nhận bao nhiêu request **thành công** và bao nhiêu **thất bại**.
- Khi **số lỗi trong một khoảng thời gian** **vượt một ngưỡng (threshold)**, client **ngừng gọi** service đó.

> 💡 **Tên gọi** lấy từ **cầu dao điện**: khi dòng điện bất thường (quá tải, chập), cầu dao **tự ngắt** để bảo vệ hệ thống, tránh cháy lan.
> - **Closed** (đóng mạch) nghĩa là **dòng điện chạy qua**, tức request **được gửi đi**.
> - **Open** (mở mạch) nghĩa là **ngắt dòng điện**, tức request **bị chặn**.

---

## 2. State Machine của Circuit Breaker

Pattern này duy trì một **máy trạng thái (state machine)** gồm 3 trạng thái:

```
                    tỷ lệ lỗi > ngưỡng
        ┌────────────────────────────────────────────┐
        │                                            ▼
  ┌───────────┐                               ┌───────────┐
  │  CLOSED   │                               │   OPEN    │
  │ (bình     │                               │ (ngừng    │
  │  thường – │                               │  gọi –    │
  │  gọi bình │                               │  dùng     │
  │  thường)  │                               │  fallback)│
  └───────────┘                               └───────────┘
        ▲                                        │     ▲
        │                       sau một khoảng   │     │ vẫn lỗi
        │  các lời gọi          thời gian chờ    │     │ > ngưỡng
        │  thành công           (tạm thời thử)   ▼     │
        │                                     ┌───────────┐
        └─────────────────────────────────────│ HALF-OPEN │
                                              │ (thăm dò: │
                                              │  Service A│
                                              │  đã hồi   │
                                              │  phục     │
                                              │  chưa?)   │
                                              └───────────┘
```

| Trạng thái | Khi nào | Client làm gì |
|------------|---------|---------------|
| 🟢 **CLOSED** | Mọi thứ **bình thường**, các lời gọi đều thành công | **Gọi service bình thường**, đồng thời theo dõi tỷ lệ lỗi |
| 🔴 **OPEN** | Tỷ lệ lỗi **vượt ngưỡng** | **Ngừng gọi** service và dùng **phương án thay thế** (fallback) |
| 🟡 **HALF-OPEN** | Code circuit breaker **tạm thời** chuyển sang để **thăm dò** | **Thử gọi** lại Service A xem nó **đã hồi phục chưa** |

---

## 3. Trạng thái OPEN: client xử lý thế nào khi không gọi service?

Khi circuit breaker **mở**, client **không gọi** Service A nữa. Nó xử lý theo **thứ tự ưu tiên**:

```
  Request cần Service A (circuit OPEN)
        │
        ▼
  ① Có GIÁ TRỊ MẶC ĐỊNH (default value) dùng được?  ── CÓ ──► dùng default ✅
        │ KHÔNG
        ▼
  ② Có GIÁ TRỊ ĐÃ CACHE (vừa gọi Service A với
     cùng tham số, giá trị còn trong cache)?          ── CÓ ──► dùng cached value ✅
        │ KHÔNG
        ▼
  ③ Gửi THÔNG BÁO LỖI về cho client của chính mình  ──────────► error message ⚠️
```

| Ưu tiên | Phương án | Ví dụ minh họa (bổ sung) |
|---------|-----------|--------------------------|
| ① | **Giá trị mặc định** | Service gợi ý sản phẩm lỗi thì hiển thị "Sản phẩm bán chạy" cố định |
| ② | **Giá trị đã cache** | Service tỷ giá lỗi thì dùng tỷ giá lấy được cách đây vài phút |
| ③ | **Trả lỗi** cho client của mình | "Tính năng tạm thời không khả dụng, vui lòng thử lại sau" |

---

## 4. Trạng thái HALF-OPEN: thăm dò để phục hồi

- Trong khi đang OPEN, code của circuit breaker sẽ **tạm thời chuyển** sang **HALF-OPEN**.
- Nghĩa là nó **sẵn sàng đánh giá lại** Service A xem **đã hoạt động trở lại chưa**.

| Kết quả thăm dò | Chuyển sang | Ý nghĩa |
|-----------------|-------------|---------|
| Vẫn lỗi **vượt ngưỡng** | 🔴 **OPEN** | Lại **ngừng gọi** Service A |
| Các lời gọi **thành công** | 🟢 **CLOSED** | Client **gọi Service A bình thường** trở lại |

---

## 5. Lợi ích

Nhờ duy trì circuit breaker (một state machine), ta **kiểm soát được tỷ lệ lỗi** khi Service A **không phản hồi**, dù vì lý do gì:
- Service A đang chịu **tải cao**, hoặc
- các **instance** hay cả **service** đã **sập**.

Circuit breaker đặc biệt hữu ích vì nó có cơ chế để:
- **Dừng** gọi khi service phản hồi **không tốt**.
- **Tiếp tục** gọi khi Service A **trở lại hoạt động bình thường**.

```
  KHÔNG circuit breaker:                   CÓ circuit breaker:
  Service A quá tải ──► client vẫn gọi     Service A quá tải ──► OPEN: client ngừng gọi
   ──► A càng quá tải ──► thread client     ──► A được "thở" để hồi phục
   kẹt (chờ timeout) ──► lỗi lan rộng       ──► client fail-fast + fallback
                                            ──► HALF-OPEN thử lại ──► CLOSED khi A ổn
```

---

## 6. So sánh với Timeout và Retry

| Pattern | Câu hỏi nó trả lời | Hạn chế nếu dùng một mình |
|---------|-------------------|---------------------------|
| **Timeout** | Chờ **tối đa bao lâu** cho một lời gọi? | Service đã hỏng nhưng client **vẫn mất đủ thời gian timeout** cho **mỗi** lời gọi |
| **Retry** | **Thử lại** khi lỗi tạm thời? | Lỗi kéo dài thì retry **càng dồn tải** vào service đang hỏng |
| **Circuit Breaker** | Có nên **gọi nữa không**? | Cần cấu hình ngưỡng hợp lý, cần fallback |

👉 Ba pattern này **bổ trợ nhau**:
- Timeout để không treo.
- Retry để vượt qua lỗi thoáng qua.
- Circuit breaker để **ngừng hẳn** khi lỗi kéo dài, rồi tự phục hồi.

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Khi nào chuyển sang Half-Open?** Thường sau một **khoảng thời gian chờ cố định** kể từ khi Open, ví dụ 30–60 giây (`waitDurationInOpenState`). Ở Half-Open chỉ cho **một số ít** lời gọi thử đi qua (`permittedNumberOfCallsInHalfOpenState`), không thả toàn bộ lưu lượng.
> - **Cấu hình điển hình (Resilience4j):**
>   - `failureRateThreshold: 50` (%) và `slidingWindowSize: 100` (100 lời gọi gần nhất, hoặc theo thời gian).
>   - `minimumNumberOfCalls`: tránh mở mạch khi mới có quá ít mẫu.
>   - **`slowCallRateThreshold` / `slowCallDurationThreshold`:** coi **lời gọi chậm** cũng là "lỗi". Đây là cách giải quyết đúng kịch bản **service chậm** ở [bài 34](34-timeouts.md).
> - **Một circuit breaker cho mỗi dependency** (hoặc mỗi endpoint). Không dùng chung một cái cho mọi service, vì B1 lỗi không nên chặn luôn B2, B3.
> - **Fallback** chính là **Graceful Degradation**: hệ thống xuống cấp "nhẹ nhàng" thay vì sập.
> - **Theo dõi và cảnh báo** mỗi khi circuit **đổi trạng thái**. Một circuit chuyển sang Open là tín hiệu quan trọng cho đội vận hành.
> - **Thư viện và hạ tầng:**
>   - **Resilience4j** (Java). **Netflix Hystrix** là bản tiên phong nhưng đã ngừng phát triển.
>   - **Polly** (.NET), **opossum** (Node.js), **gobreaker** (Go).
>   - **Istio/Envoy**: *outlier detection* tự loại instance lỗi khỏi pool, một dạng circuit breaker ở tầng mesh.
> - Pattern được phổ biến bởi **Michael Nygard** trong sách *"Release It!"* và **Martin Fowler** (bài viết *CircuitBreaker*).

---

## 💡 Ý chính

> - **Circuit Breaker** là pattern **phía client**: theo dõi **tỷ lệ lỗi**, và khi vượt **ngưỡng** trong một khoảng thời gian thì **ngừng gọi** service.
> - **State machine 3 trạng thái:**
>   - 🟢 **Closed**: gọi bình thường.
>   - 🔴 **Open**: ngừng gọi, dùng **default value**, nếu không có thì **cached value**, nếu cũng không có thì **trả lỗi**.
>   - 🟡 **Half-Open**: thử lại. Vẫn lỗi thì về Open, ổn thì về Closed.
> - Giúp **kiểm soát lỗi** khi service quá tải hoặc sập: **dừng** khi service có vấn đề, **tự tiếp tục** khi service hồi phục.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "Once **the it** discovers that **there, there** are failures" | Once **it** discovers that **there** are failures | Ngập ngừng, lặp từ |
| "So it will use that **wherever it is not possible to use default values. It will try to use cached values.**" | It will use that (default). **Wherever** it is not possible to use default values, it will try to use cached values. | Lỗi ngắt câu trong transcript làm đảo nghĩa. Thứ tự đúng: **default, rồi cache, rồi error** |
| "client will **stop again, stop** making any calls" | client will **again stop** making any calls | Lặp từ |
| "When service A resumes back **it's** normal execution" | **its** normal execution | it's / its |
| "keep track of how many times the request got a successful response" | theo dõi **cả thành công lẫn thất bại** để tính **failure rate** | Giảng viên chỉ nói "successful", nhưng mục đích là tính tỷ lệ lỗi |
| "In the meantime... will temporarily switch the state to half open" | **Sau một khoảng thời gian chờ** thì chuyển sang half-open | Giảng viên không nêu rõ điều kiện kích hoạt. Thực tế là sau một khoảng thời gian chờ đã cấu hình |
