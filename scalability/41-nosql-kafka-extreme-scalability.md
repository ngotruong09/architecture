# NoSQL và Kafka: mở cửa cho khả năng scale cực cao (Extreme Scalability)

Đã **thiết kế hệ thống để xử lý eventual consistency** bằng **compensating transaction**, nên giờ có thể **scale hệ thống lên giới hạn cao hơn rất nhiều**.

> 💡 **Cánh cửa tới extreme scalability đã mở.**

---

## 1. Ta đã đạt được gì?

Nhờ **compensating transaction** trong microservices:

| Mức | Yêu cầu |
|---|---|
| **Xuyên service** (global transaction) | ✅ **Không cần ACID nữa**: **eventually consistent** là đủ |
| **Bên trong một service** (local transaction) | ⚠️ **Vẫn phải ACID**. Ví dụ sửa dữ liệu inventory qua Inventory service, hay tạo order trong Order DB, đều phải là **ACID transaction** |

👉 Với **hai điều kiện** này, có thể **khám phá NoSQL DB và Kafka** để xem chúng **mang lại lợi ích gì**.

---

## 2. NoSQL Database

### Hạn chế của NoSQL không còn là vấn đề

- **NoSQL chỉ làm được eventually consistent transaction** (xuyên nhiều bản ghi hoặc nhiều node).
- Đó là **hạn chế của NoSQL**, nhưng **với hệ thống của ta thì không còn là hạn chế**, vì ta **đã xử lý được eventual consistency**.
- **Điều cần đảm bảo**: **bên trong một service phải làm được ACID transaction**.

❓ **Làm sao có ACID transaction trên NoSQL?** 👉 **Tái cấu trúc schema một chút.**

### Ví dụ: Order service

**Schema chuẩn hóa (normalized) trong RDBMS:**
- **Order table** (thông tin **header**): **khách hàng là ai**, **ngày giao hàng**…
- **Order line table**: **các dòng sản phẩm (line item)** của mỗi order. Mỗi order có **nhiều sản phẩm**, nên có **nhiều dòng**.

```
   RDBMS (normalized)
   ┌──────────── ORDER ─────────────┐     ┌──────────── ORDER_LINE ───────────────┐
   │ order_id │ customer │ deliv_dt │     │ order_id │ line_no │ product │ qty    │
   │   101    │  Alice   │ 2026-12-25│ 1─n │   101    │    1    │  P-01   │  2     │
   └────────────────────────────────┘     │   101    │    2    │  P-07   │  1     │
                                          └───────────────────────────────────────┘
   ✔ RDBMS: 1 transaction trên NHIỀU bảng ⇒ ACID dễ dàng
```

- **RDBMS** xử lý **nhiều bảng trong một transaction** **dễ dàng**.
- **NoSQL**: transaction **trên hai bảng** như vậy **không làm được**.

### Giải pháp: Aggregate Schema (gộp thành một bảng)

- **Gộp hai bảng thành một bảng** trong NoSQL schema.
- **Mỗi row** biểu diễn **một order hoàn chỉnh**, gồm:
  - **Order row** (header) từ bảng order, **và**
  - **Một hoặc nhiều row** từ bảng order line.

```
   NoSQL (aggregate schema): 1 row/document = 1 order hoàn chỉnh
   {
     "order_id": 101,
     "customer": "Alice",
     "delivery_date": "2026-12-25",
     "lines": [
       { "line_no": 1, "product": "P-01", "qty": 2 },
       { "line_no": 2, "product": "P-07", "qty": 1 }
     ]
   }
   ✔ Mọi thao tác trên 1 row là ACID ⇒ transaction của order là ACID
```

- **Không cần truy cập nhiều bảng** cho một transaction. Transaction "nhiều bảng" giờ chỉ là **transaction trên một bảng**, **một row**.
- **Mọi thao tác trên một row trong NoSQL là ACID transaction hoàn chỉnh.**
- 👉 Nhờ **aggregate schema**, có thể **làm ACID transaction ở mức service** trên NoSQL.
- Kết hợp với việc **hệ thống chịu được eventual consistency** xuyên service, ta **dùng được NoSQL**.

> 📝 **Bổ sung, ngoài bài giảng:** đây chính là khái niệm **Aggregate** trong **Domain-Driven Design (DDD)**: một cụm đối tượng được xem là **một đơn vị nhất quán**, và mỗi transaction chỉ sửa **một aggregate**. Các NoSQL như MongoDB và DynamoDB đảm bảo **atomicity ở mức một document hoặc một item**.

### Lợi ích: tự động phân vùng ngang (horizontal partitioning)

- Dùng NoSQL thì **dữ liệu tự động được phân vùng trên nhiều node**.
- Dữ liệu **phân vùng ngang** thì **phân tán**, và **tải cũng phân tán**.
- Với cùng một mức tải, có thể có **hàng trăm hay hàng nghìn máy** xử lý transaction.
- **Ví dụ**: tại một thời điểm có **1.000 transaction** và **1.000 node**, nên **có thể chia 1.000 transaction cho 1.000 node**.
- 👉 **Latency giảm** và **scalability rất cao**.

> Làm được điều này **nhờ hai yếu tố**:
> 1. **Đổi schema thành aggregate schema** (ACID trong service).
> 2. **Service được thiết kế để xử lý eventually consistent transaction** (xuyên service).

---

## 3. Kafka: phân vùng ngang cả Message Queue

### Thành phần duy nhất chưa được phân tán

| Thành phần | Phân tán ngang? |
|---|---|
| **Services** | ✅ Từ trước |
| **Database** | ✅ Giờ có, nhờ **NoSQL** |
| **Message queue** (mới đưa vào cho event-based SAGA) | ❌ **Chưa** |

### Giải pháp: dùng cùng partition key

- **Message queue cũng phân vùng ngang được**, với **cùng sơ đồ phân vùng (partitioning scheme)** như database.
- Dữ liệu là **dữ liệu transaction của order**, nên dùng **order ID làm partition key** ([bài 19](19-database-partitioning.md)).
- Nếu dùng message queue như **Kafka**, vốn hỗ trợ **phân vùng ngang các topic theo key**, thì **dữ liệu trong message queue cũng được phân vùng**.
- 👉 **Message queue cũng scale ngang được.**

```
                     partition key = order_id
   ┌──────────────── KAFKA TOPIC "orders" ─────────────────┐
   │ Partition 0 │ Partition 1 │ Partition 2 │ ... │ Part N│
   └──────┬──────┴──────┬──────┴──────┬──────┴─────┴───┬───┘
          ▼             ▼             ▼                ▼
   ┌──────────── NoSQL cluster (partition theo order_id) ───────┐
   │  Node 0   │   Node 1   │   Node 2   │   ...   │   Node N   │
   └────────────────────────────────────────────────────────────┘
          ▲             ▲             ▲                ▲
      Service instances (stateless, scale ngang)
```

> 📝 **Bổ sung, ngoài bài giảng:** Kafka đảm bảo **thứ tự message trong cùng một partition**. Vì mọi event của cùng một order ID rơi vào **cùng partition**, các event của một order **được xử lý đúng thứ tự**.

---

## 4. Kết quả: hệ thống scale "thực sự"

- **Mọi thành phần** của hệ thống giờ đều **phân tán ngang**:
  - **Services**: stateless, replicated.
  - **Database**: NoSQL, horizontally partitioned.
  - **Message queue**: Kafka, partitioned topics.
- 👉 **Hệ thống thực sự scalable (truly scalable)**, và **đạt được bất kỳ mức scalability nào**.

---

## 5. Tóm lại

> 💡 **Ý chính:**
> - **Compensating transaction** giúp hệ thống **chịu được eventual consistency xuyên service**. Chỉ còn yêu cầu **ACID bên trong một service**.
> - **NoSQL** chỉ có ACID **trên một row**. Ta **gộp schema chuẩn hóa thành aggregate schema** (ví dụ order + order lines trong **một row hoặc document**), nên **transaction trong service vẫn ACID**.
> - Từ đó dùng được **NoSQL**, vốn **tự động phân vùng ngang**, nên **tải và dữ liệu phân tán trên hàng nghìn node**.
> - **Kafka** phân vùng **topic theo key** (dùng **cùng partition key**, ví dụ order ID), nên **message queue cũng scale ngang**.
> - Khi **mọi thành phần đều phân tán ngang**, hệ thống đạt **extreme scalability**.

---

### Ghi chú sửa lỗi transcript
- "**asset**" (nhiều chỗ) → "**ACID**".
- "**With one writer, that are** transactions within a service" → "**Within one service, the** transactions … need to be ACID".
- "multiple **notes**" → "multiple **nodes**".
- "we have thousand **order** nodes" → "we have thousand nodes".
- "to **process processes** our transactions" → "to **process** our transactions".
