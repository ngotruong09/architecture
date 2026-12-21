# 34. Stability Pattern 1: Timeouts

> Đây là **pattern đầu tiên** trong chủ đề [System Stability](33-system-stability-intro.md): **Timeouts**.

---

## 1. Timeout áp dụng cho ai?

Timeout áp dụng cho **các thành phần client**:

| Loại client | Ví dụ |
|-------------|-------|
| **User Interface** | Web/mobile app gọi service |
| **Service client** | Một service mà **bản thân nó là service**, nhưng **gọi sang service khác** |

```
  ┌──────────┐        ┌─────────────┐        ┌────────────┐
  │    UI    │ ─────► │  Service A  │ ─────► │ Service B1 │
  │ (client) │        │ (vừa là     │ ─────► │ Service B2 │
  └──────────┘        │  service,   │ ─────► │ Service B3 │
                      │  vừa là     │        └────────────┘
                      │  client)    │
                      └─────────────┘
```

- UI gọi Service A. Service A lại gọi B1, B2, B3.
- Vì vậy **Service A trở thành service client** của B1, B2, B3.

---

## 2. Kịch bản: một service phía sau bị **chậm** (không phải chết)

### Thiết lập
- Service A có **số thread giới hạn**, giả sử **100 thread**.
- Mỗi request từ client, Service A gọi **một trong** B1, B2 hoặc B3 (có thể kết hợp nhiều service, nhưng để đơn giản coi như chỉ gọi một), rồi trả response về client.

### Sự cố đặc biệt: B1 **chậm**, không **chết**

| Trường hợp | Điều xảy ra |
|------------|-------------|
| B1 **sập hẳn** | Service A **phát hiện ngay**, và với request cần B1 thì trả lời ngay "service/API này không khả dụng". **Không kẹt thread.** |
| B1 **chậm** (do tải bên ngoài, lỗi phần cứng...) | B1 vẫn sống nhưng **mất rất lâu** mới trả lời, nên **thread của A bị kẹt** chờ B1 |

👉 Bài này xét trường hợp **khó hơn**: B1 **chậm**.

> 💡 Một service **chậm** nguy hiểm hơn một service **chết**: chết thì lỗi nhanh (fail fast), còn chậm thì "giữ chân" tài nguyên của bên gọi.

---

## 3. Thread của Service A cạn dần như thế nào?

Giả sử luôn có **50% request cần gọi B1**:

| Vòng | Thread còn rảnh | Gửi tới B1 (kẹt) | Gửi tới B2/B3 (trả về) | **Tổng thread kẹt ở B1** |
|------|-----------------|------------------|------------------------|--------------------------|
| 1 | 100% | 50% | 50% | **50%** |
| 2 | 50% | 25% | 25% | **75%** |
| 3 | 25% | 12,5% | 12,5% | **87,5%** |
| 4 | 12,5% | 6,25% | 6,25% | **93,75%** |
| ... | ... | ... | ... | → **100%** |

```
 Thread của Service A (100):
 Vòng 1: [██████████ B1 kẹt ██████████][          rảnh          ]   50% kẹt
 Vòng 2: [███████████████ B1 kẹt ███████████████][    rảnh    ]     75% kẹt
 Vòng 3: [██████████████████ B1 kẹt ██████████████████][ rảnh ]     87,5% kẹt
   ...
 Cuối:   [████████████████████ TẤT CẢ KẸT █████████████████████]   ❌ A ngừng phản hồi
```

- Với **mỗi vòng** request mới, nếu vẫn có request cần B1, Service A **mất thêm thread**.
- B2 và B3 vẫn trả về bình thường, nhưng thread **kẹt ở B1 thì không bao giờ được giải phóng**.
- **Cuối cùng Service A mất toàn bộ thread** và **ngừng phản hồi hoàn toàn**, kể cả với những request **không cần B1**.

### Hệ quả: Cascading Failure (lỗi dây chuyền)

```
  B1 chậm  ──►  A cạn thread, ngừng phản hồi  ──►  UI (và mọi client của A) cũng treo
   (1 service)        (lỗi lan lên)                       (lỗi lan tiếp)
```

> Một service **chậm** ở tầng dưới kéo sập **service gọi nó**, rồi lan tiếp lên trên. Đó là **cascading failure**.

---

## 4. Giải pháp: Đặt **Timeout**

- Nếu Service A đặt **timeout** cho lời gọi sang B1, ví dụ **2 hoặc 3 giây** tùy nhu cầu:
  - Sau khoảng thời gian đó, A **bỏ chờ** và **giải phóng thread**.
  - Request liên quan tới B1 nhận lỗi hoặc phản hồi thay thế, nhưng **A vẫn sống**, và các request tới B2, B3 vẫn được phục vụ.

```
  KHÔNG timeout:   A ──gọi──► B1 (chậm) .......... chờ mãi ........... ❌ thread kẹt vĩnh viễn
  CÓ timeout 2s:   A ──gọi──► B1 (chậm) ..2s.. ⏰ hủy ──► thread được giải phóng ✅
```

👉 **Timeout ngăn một service trở nên hoàn toàn không khả dụng.**

---

## 5. Nguyên tắc chung

- Tình huống này xảy ra với **bất kỳ client nào**:
  - ở tầng **UI**,
  - ở tầng **service client**,
  - với **bất kỳ service nào gọi sang service khác**.
- 👉 **Phải đặt timeout cho TẤT CẢ các lời gọi từ client**, để:
  - **không bị kẹt thread** (blocked threads),
  - **tránh cascading failure**.

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Nhiều thư viện mặc định KHÔNG có timeout** (chờ vô hạn), nên phải tự đặt:
>   - Python `requests`: mặc định không timeout.
>   - Java `HttpURLConnection`: timeout mặc định = 0, tức vô hạn.
>   - JDBC: query timeout mặc định thường không giới hạn.
> - **Các loại timeout:**
>   - **Connect timeout:** thời gian chờ thiết lập kết nối, nên ngắn (ví dụ dưới 1 giây).
>   - **Read/socket timeout:** thời gian chờ dữ liệu trả về.
>   - **Tổng timeout của request**, và **timeout lấy connection từ pool**.
> - **Chọn giá trị timeout:** dựa vào **độ trễ p99/p99.9** của service phía dưới, cộng thêm một khoảng an toàn. Không nên đặt "đại khái 30 giây".
> - **Timeout phân tầng / deadline propagation:**
>   - Tầng trên phải có timeout **dài hơn** tầng dưới. Nếu không, tầng trên bỏ cuộc rồi mà tầng dưới vẫn đang làm vô ích.
>   - gRPC có cơ chế **deadline** truyền xuyên suốt chuỗi gọi.
> - **Liên hệ System Performance:** theo **Little's Law** (số request đồng thời = throughput × latency), khi latency của B1 tăng vọt thì số thread bị chiếm cũng tăng tương ứng. Đây chính là cơ chế toán học đằng sau việc thread cạn dần.
> - Timeout thường đi **cùng** các pattern khác: **Retry** (có giới hạn và backoff), **Circuit Breaker** (ngừng gọi B1 khi nó liên tục timeout), **Bulkhead** (giới hạn số thread dành riêng cho B1 để không chiếm hết 100 thread).

---

## 💡 Ý chính

> - **Timeout** áp dụng cho mọi **client**: UI và service gọi service khác.
> - Service phía dưới **chậm** (không chết) nguy hiểm hơn chết, vì nó **giữ chân thread** của bên gọi.
> - Không có timeout thì mỗi vòng request lại mất thêm thread (50%, 75%, 87,5%... rồi 100%). Bên gọi **ngừng phản hồi hoàn toàn**, gây ra **cascading failure**.
> - Có timeout (ví dụ 2–3 giây) thì thread được **giải phóng** và service **vẫn sống**.
> - Quy tắc: **mọi lời gọi từ client đều phải có timeout.**

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "service clients, which are- **it sells services**" | which are **themselves services** | Đồng âm "it sells" / "itself". Ý: service client là **bản thân một service** nhưng gọi sang service khác |
| "we will take that **it, it** needs to make only individual call" | ...that **it** needs... | Lặp từ |
| "we do not end up with **block** threads" | **blocked** threads | Thiếu "-ed" |
| "**the following** service or following API is not available" | **the requested / that** service | Ý là service hoặc API được yêu cầu không khả dụng |
| "now **the,** some of the threads" | some of the threads | Ngập ngừng |
