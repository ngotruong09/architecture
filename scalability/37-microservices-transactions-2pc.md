# Transaction trong Microservices: Distributed ACID (2PC) vs Compensating Transaction

**Transaction là phần khó nhất của microservices.** Làm transaction trong một **hệ thống phân tán** như microservices như thế nào?

---

## 1. Ví dụ: đặt hàng (Book Order)

Giả sử dùng **mô hình request–response đồng bộ (synchronous)**.

### Luồng xử lý

1. Request **đặt hàng** đi qua **Gateway service** tới **Order service**.
2. Order service **hỏi Inventory service**:
   - **Có đủ hàng trong kho không?**
   - Đủ thì **trừ số lượng đặt khỏi kho**, tức là ghi vào **Inventory DB**.
3. Order service **hỏi Shipment service**:
   - Order **có giao được tới địa chỉ khách hàng không?**
   - **Giao thế nào, khi nào**…
   - Quyết định xong thì **tạo shipment order**, tức là ghi vào **Shipment DB**.
4. Inventory và Shipment **đồng ý (go ahead)**, nên Order service **xác nhận order**, tức là ghi vào **Order DB**.
5. Order service **trả response** về client (Gateway service).

```
   Gateway ──► Order Service ──(1) check & deduct stock──► Inventory Service ──► [Inventory DB]
                    │
                    ├────────(2) plan & create shipment──► Shipment Service  ──► [Shipment DB]
                    │
                    └────────(3) confirm order ─────────────────────────────────► [Order DB]
```

### Một global transaction gồm 3 local transaction

- **Local transaction**: **một service làm transaction trên DB riêng của nó**.
  - Giống như **monolith truy cập DB của chính nó**.
  - Đây là **transaction bình thường**, **hoàn toàn ACID**.
- **Book order** cần **3 local transaction**:
  - một ở **Inventory DB**,
  - một ở **Order DB**,
  - một ở **Shipment DB**.
- 👉 Các **service phân tán, mỗi cái có DB riêng**, phải **phối hợp làm 3 local transaction** để **hoàn tất một global transaction** là "book order".

❓ **Làm như thế nào?**

---

## 2. Hai phương pháp

| Phương pháp | Mục đích bàn đến |
|---|---|
| **Distributed ACID transactions** | Để **hiểu độ phức tạp** của chúng, và vì sao chúng **không đảm bảo availability và scalability**, vốn là **lý do chính** để làm microservices |
| **Compensating transactions** | Thứ **thực sự được dùng** trong microservices (qua **SAGA pattern**) |

---

## 3. Distributed ACID Transaction: Two-Phase Commit (2PC)

- Distributed ACID transaction **hoàn toàn ACID**: transaction đặt hàng **Atomic, Consistent, Isolated, Durable**.
- Đạt được nhờ **Two-Phase Commit (2PC)**: mỗi transaction diễn ra **trong hai pha**.

### Coordinator

- **Order service** đóng vai **coordinator** (điều phối viên), vì nó là **ứng viên tự nhiên**.
- Cũng có thể dùng **một service riêng** làm coordinator.

### Pha 1: Prepare / Promise (chuẩn bị, hứa hẹn)

1. Coordinator **hỏi Inventory service và Shipment service**: *"Có sẵn sàng làm transaction này không?"*
2. Các service **lấy lock trên database** của mình.
3. Lock xong và **chắc chắn làm được transaction**, chúng **hứa (promise)** với Order service.

### Pha 2: Commit

1. Coordinator thấy **mọi participant đã hứa**, và **chính nó cũng đã lấy đủ lock**.
2. Coordinator **gửi yêu cầu commit** tới **mọi participant** (Inventory, Shipment).
3. **Chính nó cũng commit.**
4. Commit xong thì **trả response** cho client: *"Order đã được đặt."*

### Trường hợp thất bại: Rollback

- Trong **pha promise**, nếu **có service nói không làm được** (ví dụ **Shipment không làm được**, dù **Inventory làm được**):
  - Coordinator **gửi lệnh rollback** tới **mọi participant**.
  - Transaction **bị từ chối**, và **trả response từ chối** cho client.
  - Các service **đã lấy lock** sẽ **rollback thay đổi**.

```
            PHA 1: PREPARE / PROMISE              PHA 2: COMMIT (hoặc ROLLBACK)
   ┌──────────────┐  prepare?  ┌───────────┐     ┌──────────────┐  commit  ┌───────────┐
   │ Order Service│ ─────────► │ Inventory │     │ Order Service│ ───────► │ Inventory │
   │ (COORDINATOR)│ ◄───────── │ (lock DB) │     │ (COORDINATOR)│          └───────────┘
   │              │  promise   └───────────┘     │   + commit   │  commit  ┌───────────┐
   │              │  prepare?  ┌───────────┐     │   chính nó   │ ───────► │ Shipment  │
   │              │ ─────────► │ Shipment  │     └──────────────┘          └───────────┘
   │              │ ◄───────── │ (lock DB) │
   └──────────────┘  promise   └───────────┘     Nếu có bên KHÔNG promise ⇒ ROLLBACK tất cả
```

### Vấn đề của 2PC: không scale

- **Giữ lock trong thời gian dài.**
- Có **nhiều participant**, nên **transaction mất nhiều thời gian**.
- Các transaction này **chặn (block) những request khác** muốn **truy cập hoặc sửa dữ liệu đang bị lock**.
- 👉 **Không scale tốt**, chỉ hữu ích khi **yêu cầu scalability không cao**.
- Mà ta **làm microservices chính vì yêu cầu scalability cao**.
- 👉 **2PC không phù hợp với microservices**, và **không được dùng trong microservices**.

> 🔗 Liên hệ phần Performance: đây chính là **pessimistic locking** kéo dài qua nhiều service, nên **contention** (tranh chấp) và **serial access** tăng, đúng như Amdahl/USL dự báo.

---

## 4. Three-Phase Commit (3PC)

- **3PC là cải tiến của 2PC** để **tăng độ tin cậy (reliability)**.
- **Vấn đề của 2PC**: nếu giữa chừng **coordinator sập** hoặc **worker sập**, transaction **bị chặn (blocked) rất lâu**. Đặc biệt khi **coordinator sập**, các participant **không thể tiếp tục** cho tới khi coordinator quay lại.
- **3PC khắc phục** những nhược điểm về reliability đó.
- **Nhưng**: 3PC **vẫn có cùng vấn đề**, thậm chí **vấn đề scalability còn nặng hơn**.

| | **2PC** | **3PC** |
|---|---|---|
| ACID | ✅ | ✅ |
| Reliability (coordinator sập) | ❌ Bị **block** lâu | ✅ **Tốt hơn** |
| Scalability | ❌ Kém (lock lâu) | ❌❌ **Còn kém hơn** |
| Dùng trong microservices? | ❌ **Không** | ❌ **Không** |

---

## 5. Thứ thực sự dùng: Compensating Transaction với SAGA Pattern

- Microservices **thực sự dùng compensating transaction** (giao dịch bù trừ).
- Compensating transaction dùng **SAGA pattern**.
- **SAGA không phải thứ mới**: nó **ra đời cùng distributed transaction vào khoảng những năm 1980**.
- Cái mới là **SAGA trở nên phổ biến cùng với microservices**.
- SAGA **nới lỏng (relax) consistency và isolation**:
  - Transaction **không còn hoàn toàn ACID**.
  - Chúng là **eventually consistent**.
- 👉 Chi tiết sẽ học ở bài sau.

---

## 6. Tóm lại

> 💡 **Ý chính:**
> - Trong microservices, **một global transaction** (book order) gồm **nhiều local transaction** (mỗi service trên DB riêng, ACID).
> - **Distributed ACID transaction** dùng **2PC**: **pha 1 prepare/promise** (lock DB, hứa), **pha 2 commit** (hoặc rollback nếu có bên từ chối). Nó **hoàn toàn ACID** nhưng **giữ lock lâu, block request khác**, nên **không scale**.
> - **3PC** **cải thiện reliability** (không bị block khi coordinator sập) nhưng **scalability còn tệ hơn**.
> - 👉 **Microservices không dùng 2PC hay 3PC**, mà dùng **compensating transaction theo SAGA pattern**: **eventually consistent**, nới lỏng consistency và isolation.

---

### Ghi chú sửa lỗi transcript
- "these services will take **logs**" / "necessary **logs**" / "long duration of these **logs**" → "**locks**". Đây là khóa trên database, không phải log.
- "They will promise **transaction two, our** order service" → "They will promise **the transaction to our** order service".
- "atomic, consistent, **independent**, and durable" → "atomic, consistent, **isolated**, and durable". Chữ "I" trong ACID là **Isolation**.
