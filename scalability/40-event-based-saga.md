# Event-based Transaction trong Microservices (SAGA bất đồng bộ)

Quay lại ví dụ **đặt hàng (order booking)**, lần này làm bằng **event qua message queue**.

---

## 1. Thành phần mới: Order Orchestrator

- Ở các ví dụ trước, request đi thẳng tới **Order service**.
- Bây giờ, phần **Order Orchestrator** được **tách logic (logically separated)** khỏi Order service.
  - Có thể **tách cả vật lý**, tức là chạy hai instance riêng, nếu cần.
- **Order Orchestrator**: **khởi động và điều phối compensating transaction** (SAGA) cho mỗi order.
- **Message queue**: nơi **publish và subscribe event** giữa orchestrator và các service.

---

## 2. Happy path: mọi bước thành công

| Bước | Ai publish | Event | Ai subscribe | Hành động |
|---|---|---|---|---|
| 1 | Order Orchestrator | **Create Order** | Order Service | Tạo order trong Order DB |
| 2 | Order Service | **Order Created** | Order Orchestrator | Biết order đã tạo |
| 3 | Order Orchestrator | **Reserve Inventory** | Inventory Service | Giữ chỗ hàng trong Inventory DB |
| 4 | Inventory Service | **Inventory Reserved** | Order Orchestrator | Biết hàng đã giữ |
| 5 | Order Orchestrator | **Create Shipment** | Shipment Service | Tạo shipment trong Shipment DB |
| 6 | Shipment Service | **Shipment Created** | Order Orchestrator | Biết order đã xử lý xong |
| 7 | Order Orchestrator | — | Client | **Trả response bất đồng bộ**: *"Order đã được tạo"* |

```
                            ┌──────────────────────┐
   Order Request ─────────► │  ORDER ORCHESTRATOR  │ ──► (7) async response cho client
                            └───┬──────────▲───────┘
                (1)Create Order │          │(2)Order Created
             (3)Reserve Inventory│          │(4)Inventory Reserved
              (5)Create Shipment │          │(6)Shipment Created
                                 ▼          │
                 ┌───────────────────────────────────────────┐
                 │               MESSAGE QUEUE               │
                 └───┬───────────────┬─────────────────┬─────┘
                     ▼               ▼                 ▼
              Order Service   Inventory Service   Shipment Service
                  │                 │                   │
              [Order DB]      [Inventory DB]       [Shipment DB]
```

---

## 3. Vấn đề reliability ở mức từng service

### Vấn đề 1: service sập sau khi xử lý nhưng trước khi ACK

**Luồng bình thường:**
1. Order Service **nhận event Create Order** (payload là order request).
2. **Tạo order** và **thay đổi DB**.
3. **Báo (acknowledge) cho queue** rằng event Create Order **đã được xử lý**.

**Sự cố:**
- **Sau khi transaction xong** nhưng **trước khi ACK** cho queue, **instance Order Service sập**.
- Queue **không nhận được ACK**, nên **tưởng order chưa bao giờ được xử lý**.
- Khi service **sống lại**, queue **gửi lại (redeliver) event** Create Order.
- 👉 **Thực tế order đã được xử lý rồi**, nên có nguy cơ **xử lý trùng lặp**.

**Giải pháp: idempotency (tính lũy đẳng)**
- Phải **xây sự "thông minh" vào Order Service**:
  - Nếu thấy event **có cùng order ID** mà nó **đã xử lý rồi**,
  - thì **không làm gì thêm**, chỉ **ACK event**.

```
   Queue ──Create Order(id=101)──► Order Svc ──► [DB: order 101 ✔]
                                       ✘ sập trước khi ACK
   Queue ──Create Order(id=101)──► Order Svc (instance mới)
                                       └─ "id=101 đã xử lý rồi" ⇒ bỏ qua, chỉ ACK ✔
```

### Vấn đề 2: service sập sau khi ghi DB nhưng trước khi publish event kết quả

**Sự cố:**
- Order đã **được tạo trong DB**, nhưng **trước khi** Order Service **publish event Order Created** vào queue thì instance **sập**.
- **Instance mới** khởi động lên **không biết** rằng order đã tạo và **cần publish event**.

**Giải pháp: lưu trạng thái trong DB và polling**
- Lưu **một trạng thái (status) trong database**, cho biết **event đã được publish vào queue chưa**.
- Trong Order Service có **một tiến trình polling**, **liên tục quét DB** tìm **order mới tạo mà chưa publish event**.
- Khi service **sống lại**, tiến trình này **thấy order chưa có event**, nên **publish event vào queue**.

```
   Order Svc: [DB] order 101, event_published = false
                ✘ sập trước khi publish
   Instance mới: poller quét DB ⇒ thấy order 101 chưa publish
                 ⇒ publish "Order Created(101)" ⇒ set event_published = true
```

> 📝 **Bổ sung, ngoài bài giảng:**
> - Vấn đề 1 được giải bằng **Idempotent Consumer pattern**.
> - Vấn đề 2 được giải bằng **Transactional Outbox pattern**: ghi dữ liệu nghiệp vụ và "outbox record" trong **cùng một local transaction**, rồi một **poller** (hoặc **CDC**, ví dụ Debezium) đọc outbox để publish event.
> - Message queue thường đảm bảo **at-least-once delivery**, nên **consumer phải idempotent**.

👉 Như vậy ta **đảm bảo reliability** của transaction **trong từng service**.

**Về mặt business flow**, mọi thứ **rất đơn giản**: Orchestrator publish event, service subscribe và xử lý, rồi publish event kết quả cho Orchestrator.

---

## 4. Failure path: Inventory không giữ được hàng, cần compensation

**Tình huống:** Inventory service **không giữ được hàng** vì **đã hết hàng**.

| Bước | Ai publish | Event | Ai subscribe | Hành động |
|---|---|---|---|---|
| 1 | Orchestrator | **Create Order** | Order Service | Tạo order |
| 2 | Order Service | **Order Created** | Orchestrator | |
| 3 | Orchestrator | **Reserve Inventory** | Inventory Service | **Thử giữ hàng nhưng thất bại** (hết hàng) |
| 4 | Inventory Service | ❌ **Inventory Reservation Failure** | Orchestrator | Ghi nhận: order **không thể xử lý tiếp**, nên **bắt đầu pha compensation** |
| 5 | Orchestrator | ↩️ **Undo Order** | Order Service | **Hoàn tác mọi thay đổi** đã làm trong Order DB |
| 6 | Order Service | **Order Undone** | Orchestrator | Biết order đã được hoàn tác |
| 7 | Orchestrator | — | Client | Gửi **thông báo xử lý order thất bại** (nếu cần) |

- **Không cần undo inventory**, vì **chưa có hàng nào được giữ**.
- **Chỉ cần Order Service** hoàn tác những gì nó đã làm.

```
   Orchestrator ──Create Order──► Order Svc ✔ ──Order Created──► Orchestrator
   Orchestrator ──Reserve Inventory──► Inventory Svc ✘ (hết hàng)
   Inventory Svc ──Inventory Reservation Failure──► Orchestrator
                                                       │ bắt đầu COMPENSATION
   Orchestrator ──Undo Order──► Order Svc ↩ (revert DB) ──Order Undone──► Orchestrator
   Orchestrator ──► thông báo "Order thất bại" cho client
```

---

## 5. Lợi ích của event-based (asynchronous) transaction

| | **Synchronous transaction** | **Event-based / Asynchronous transaction** |
|---|---|---|
| **Khi tải nặng** | Request **timeout**, phải retry | ✅ **Scale tốt hơn rất nhiều**, vì **phân tán tải theo thời gian** |
| **Thời gian hoàn tất** | ❌ **Phải xong trong thời gian quy định**, vì luôn có **timeout** | ✅ **Linh hoạt**: có thể **xong trong khoảng thời gian bất kỳ** |
| **Khi service sập** | Lỗi lan ngay về client | ✅ Event **nằm trong queue**, service **sống lại thì xử lý tiếp** |

> Async transaction có **"sự xa xỉ" (luxury)** là **hoàn tất trong khoảng thời gian tùy ý**, điều mà synchronous transaction **không có**.

---

## 6. Tóm lại

> 💡 **Ý chính:**
> - **Event-based SAGA**: **Order Orchestrator** (tách khỏi Order service) điều phối transaction bằng cách **publish event** (Create Order, Reserve Inventory, Create Shipment) vào **message queue**. Các service **subscribe, xử lý local transaction, rồi publish event kết quả** (Order Created, Inventory Reserved, Shipment Created).
> - **Failure path**: service publish **failure event**, và Orchestrator **chuyển sang compensation** bằng cách publish **undo event** cho những bước **đã thành công**.
> - **Reliability trong từng service**:
>   - **Idempotent**: nhận lại event cùng ID đã xử lý thì chỉ ACK.
>   - **Lưu trạng thái "đã publish event" trong DB** và **polling** để publish lại nếu sập giữa chừng (Transactional Outbox).
> - **Lợi ích**: **scale tốt khi tải cao** (phân tán tải theo thời gian), **không bị ràng buộc timeout**, và **tin cậy hơn** synchronous.

---

### Ghi chú sửa lỗi transcript
- "an event … **call** Inventory Reserved Event" → "an event … **called** Inventory Reserved Event".
- "constantly **pulls** this database" → "constantly **polls** this database".
- "because no inventory has been **resolved**" → "because no inventory has been **reserved**".
- "Not transaction goes down": giảng viên tự sửa, ý là "**một instance hay service** gặp lỗi", không phải transaction sập.
