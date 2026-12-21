# Asynchronous Processing với Message Queue

---

## 1. Các use case quen thuộc của Message Queue

Message queue thường được dùng để:
1. **Tích hợp (integration) client và server có interface khác nhau, không tương thích.**
2. **Chuyển message một cách tin cậy (reliable delivery)** từ client tới server.

### Use case mới: Scalability

- Message queue còn **một use case nữa liên quan đến scalability**: **gánh bớt (offload) một phần tải ghi (write load) khỏi database**.
- Đây là **một cách dùng message queue rất mạnh**.

Cấu trúc bài:
- **Bài này**: dùng message queue **ở đâu** trong hệ thống. Queue đóng vai trò **bộ đệm (buffer)**.
- **Bài sau**: message queue **giúp scale hệ thống như thế nào**.

---

## 2. Ví dụ: Order booking (đặt hàng)

### Cách cũ: xử lý đồng bộ (synchronous)

Tại **Order service**:
1. **Validate** đơn hàng.
2. **Xử lý** đơn hàng:
   - Gọi **Inventory service** để **kiểm tra còn đủ hàng không**.
   - **Giữ chỗ (reserve) tồn kho.**
   - **Tạo order trong database.**
3. Xử lý xong mới **lưu vào database** và trả kết quả cho user.

👉 **Xử lý đơn hàng phức tạp và tốn thời gian.**

```
 User ──► Order Service ──► Inventory Service (check + reserve)
                       ──► Database (create order)
 User ◄── (đợi xử lý xong toàn bộ mới nhận response)
```

### Cách mới: xử lý bất đồng bộ (asynchronous) với Message Queue

Mục tiêu là cho người dùng **trải nghiệm nhanh hơn và tin cậy hơn**.

**Giai đoạn 1: nhận đơn (nhanh)**
1. Order service **nhận (accept) đơn hàng**.
2. **Validate** đơn hàng.
3. **Lưu (persist) đơn vào message queue.**
4. **Trả response ngay** cho user: *"Chúng tôi đã nhận đơn và đang xử lý."*
   - Đây **không phải xác nhận cuối cùng** rằng order **đã được tạo**.
   - Đây chỉ là **xác nhận đã nhận (acknowledgement)**.

**Giai đoạn 2: xử lý ở phía sau (background)**
1. Một thành phần khác là **Order Processing Server** lấy đơn từ queue.
2. Gọi **Inventory service** để kiểm tra tồn kho và **trừ tồn kho**.
3. **Xử lý và tạo order.**
4. Dùng **Notification service** để báo cho user:
   - **Order đã được tạo**, hoặc
   - **Order không tạo được** (kèm lý do).

```
  ┌──────┐  1.order  ┌───────────────┐ 2.persist ┌──────────────┐
  │ User │ ────────► │ Order Service │ ────────► │ Order Queue  │
  │      │ ◄──────── │  (validate)   │           └──────┬───────┘
  └──────┘ 3.ACK      └───────────────┘                  │ 4.pull
     ▲   "đã nhận"                                       ▼
     │                                     ┌──────────────────────────┐
     │                                     │ Order Processing Server  │
     │                                     └──┬──────────┬────────────┘
     │                          5.check/deduct│          │6.create order
     │                                        ▼          ▼
     │                               Inventory Service   Database
     │  7.notify (created / failed)
     └──────────────── Notification Service ◄───────────┘
```

### Vì sao ghi vào message queue rất nhanh?

- Message queue **được thiết kế để nhận message cực nhanh** và làm việc đó **rất hiệu quả**.
- **Khác với database**, nơi:
  - là **hệ thống phức tạp** gồm **bảng (table) và index**;
  - khi **insert** phải **duyệt qua nhiều dữ liệu**, **cập nhật index**, v.v.
- Message queue **tránh được tất cả những việc đó**, nên **thao tác ghi rất nhanh**.

---

## 3. Push hay Pull?

Order Processing Server có thể nhận đơn từ queue theo **hai cách**:

| Cách | Mô tả |
|---|---|
| **Push** | Queue **đẩy (notify)** đơn tới Order Processing Server |
| **Pull** | Order Processing Server **tự kéo** đơn từ queue |

- **Cả hai kiến trúc đều được.**
- **Nên dùng Pull** đặc biệt khi:
  - **Tải ở Order service rất cao**, và
  - Order processing **không theo kịp do giới hạn của database**.
  - 👉 Khi pull, server **tự xử lý theo đúng sức của mình** và không bị dồn quá tải.
- Trong ví dụ này chọn **Pull**: Order Processing Server **kéo đơn từ order queue**.

---

## 4. Khi nào dùng được Asynchronous Processing?

> 💡 **Dùng async processing ở những nơi mà thao tác chính là thao tác GHI (write-oriented), và không phải hiển thị thông tin ngay cho user.**

Cần phân biệt **hai kiểu tương tác**:

### a. Thao tác ĐỌC (read): ❌ không dùng async được

- User **yêu cầu xem thông tin**.
- Hệ thống phải **vào database lấy thông tin**, **xử lý nếu cần**, rồi **hiển thị ngay** cho user.
- Đây là mô hình **request–response**: đọc, xử lý, **hiển thị ngay**.
- 👉 **Không thể dùng async processing**, vì user đang chờ xem kết quả.

### b. Thao tác chủ yếu là GHI (write-oriented): ✅ dùng async được

- Ví dụ **xử lý order**:
  - **Đọc** dữ liệu tồn kho.
  - **Trừ tồn kho** trong bảng inventory, tức là **ghi**.
  - **Tạo order**, tức là **ghi** vào bảng order.
- Có **đọc** dữ liệu từ database, nhưng **không phải hiển thị dữ liệu đó cho user**. Dữ liệu **chỉ dùng cho việc xử lý**.
- **Kết quả xử lý** được **ghi ngược lại vào database**.
- 👉 Đây là **thao tác chủ yếu là ghi**, nên **dùng async processing được**.

| Loại thao tác | Đặc điểm | Async? |
|---|---|---|
| **Read** (request–response) | Đọc DB, xử lý, **hiển thị ngay** cho user | ❌ Không |
| **Write-oriented** | Đọc chỉ để xử lý, **kết quả ghi lại DB**, **không phải hiển thị ngay** | ✅ Có |

---

## 5. Tóm lại

> 💡 **Ý chính:**
> - Ngoài **integration** và **reliable delivery**, message queue còn dùng để **scale**, bằng cách **làm buffer để gánh bớt tải ghi khỏi database**.
> - **Order service** chỉ **validate rồi đẩy đơn vào queue** (rất nhanh) và **ACK ngay** cho user. **Order Processing Server** **pull** đơn từ queue để xử lý ở phía sau, rồi **thông báo kết quả** qua Notification service.
> - **Chỉ dùng async** cho **thao tác chủ yếu là ghi**, khi **không cần hiển thị kết quả ngay** cho user.

Bài tiếp theo: **asynchronous processing giúp scale hệ thống như thế nào**.

---

### Ghi chú sửa lỗi transcript
- "**right** load" / "**right** operation" / "**right** oriented" → "**write** load" / "**write** operation" / "**write**-oriented".
- "message **cues**" → "message **queues**".
- "put our **are** order" → "put our order".
- "show that data **too are** users" → "show that data **to our** users".
