# Mô hình giao tiếp giữa Microservices: Synchronous vs Asynchronous

Trước khi vào **event-based transaction** trong microservices, cần xem **mô hình giao tiếp giữa các microservice**. Phần này **đặt bối cảnh** để hiểu **vì sao nên dùng mô hình event-based** cho transaction.

---

## 1. Hai mô hình giao tiếp

Transaction trong microservices có thể làm theo **hai cách**, **tùy mô hình giao tiếp** được chọn:

| Mô hình | Dựa trên |
|---|---|
| **Synchronous** | Xử lý **đồng bộ** (request–response) |
| **Asynchronous** | Xử lý **bất đồng bộ** (message, event) |

> 🔗 Hai kiểu xử lý này đã được bàn trong bối cảnh scalability ở [bài 15](15-asynchronous-processing.md) và [bài 16](16-async-processing-scalability.md).

---

## 2. Khi nào dùng loại nào? (nhắc lại)

### Asynchronous processing

- Dùng cho **tải ghi (write load)**, tức là ghi vào database, **tốn thời gian**,
- **và** **không cần trả kết quả hay phản hồi ngay** cho user.
- 👉 Để hệ thống **scalable**, nên **xử lý bất đồng bộ** các request như vậy.

### Synchronous processing

- **Phù hợp hơn nhiều** khi cần **phản hồi ngay** để **trải nghiệm người dùng tốt hơn**.
- Thường **phản hồi ngay ở bất cứ đâu có thể**.
- **Có thể phản hồi ngay** khi:
  - **Đọc ít dữ liệu** từ database, **và**
  - **Xử lý ít**.

| | **Synchronous** | **Asynchronous** |
|---|---|---|
| **Loại thao tác** | **Đọc** ít dữ liệu, xử lý ít | **Ghi** vào DB, tốn thời gian |
| **Phản hồi** | **Ngay lập tức** | **Hoãn lại (deferred)** |
| **Mục tiêu** | **Trải nghiệm người dùng** | **Scalability** (và reliability, availability) |

---

## 3. Synchronous communication không đáng tin cậy

- Giao tiếp đồng bộ **không phải là hình thức giao tiếp đáng tin cậy (reliable)**.
- Khi service **không phản hồi kịp**, hoặc **hoàn toàn không phản hồi** vì **instance xử lý request bị sập**, thì **client phải retry**.
- Nếu client là **user**: user **không thấy response** (lỗi ở đâu đó giữa chừng), nên thường **gửi lại request**.

### Retry không phải chiến lược tốt khi tải cao

- Khi **tải hệ thống cao**, request **thất bại vì tải cao**, hay **timeout vì tải cao**,
- thì **retry càng làm tải tăng thêm**, nên **không phải chiến lược tốt**.

### Chiến lược tốt hơn: Asynchronous processing

- Async **hoãn việc xử lý**, và **xử lý khi tải giảm bớt**.
- 👉 **Phản hồi hoãn lại (deferred response)** là **chiến lược tuyệt vời** cho **tải dạng ghi (write load)**.

---

## 4. Kết luận cho transaction trong microservices

- Để có **scalability cao**, nên **xử lý bất đồng bộ**.
- Async còn mang lại **reliability và availability cao hơn** (sẽ bàn sau).
- Từ góc độ scalability: **xử lý bất đồng bộ cho các transaction có thể mất nhiều thời gian** là **chiến lược đúng** và **có khả năng scale**.

```
   SYNCHRONOUS (request–response)
   Client ──req──► Order ──req──► Inventory ──req──► Shipment
          ◄─resp──       ◄─resp──           ◄─resp──
   ✘ service chậm hoặc sập  ⇒ timeout ⇒ client RETRY ⇒ tải càng tăng

   ASYNCHRONOUS (event/message-based)
   Client ──► Order ──event──► [ Queue / Event Bus ] ──► Inventory, Shipment...
          ◄── ACK ngay                (xử lý khi có tài nguyên)
   ✔ hấp thụ peak, không retry dồn dập, tin cậy hơn
```

> 💡 **Ý chính:**
> - Giao tiếp giữa microservices có **hai mô hình**: **synchronous** (phản hồi ngay, hợp cho **đọc ít, xử lý ít**) và **asynchronous** (hoãn phản hồi, hợp cho **ghi, tốn thời gian**).
> - **Synchronous không tin cậy**: lỗi hoặc timeout buộc **retry**, mà **retry khi tải cao chỉ làm tệ hơn**.
> - Với **transaction dài** (như đặt hàng qua nhiều service), **async/event-based** là chiến lược **scalable và tin cậy hơn**.
> - Bài sau: **event-based transaction** trong microservices.

---

### Ghi chú sửa lỗi transcript
- "wherever we have a **right** kind of load" → "wherever we have a **write** kind of load".
- "read small amount of **databases**" → giảng viên tự sửa thành "small amount of **data** from databases".
