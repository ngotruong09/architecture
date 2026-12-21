# Bài 40: Kiến trúc MongoDB và khi nào dùng

> Sau [mô hình dữ liệu document](39-mongodb-data-model.md), bài này xem **kiến trúc MongoDB** và **MongoDB dùng được ở đâu**: index và cái giá của nó, sharding (range và hash), replication primary–secondary, và hai use case điển hình.

---

## 1. Index: tìm nhanh, nhưng ghi CHẬM như RDBMS

```
   INSERT / UPDATE một document
        │
        ├──► ghi document
        ├──► cập nhật index 1
        ├──► cập nhật index 2      ◄── càng nhiều index, ghi càng CHẬM
        └──► cập nhật index N          (giống "over-indexing" trong RDBMS)
```

- Như đã bàn, **MongoDB index được**, nên **tìm kiếm rất nhanh**.
- **Đúng là index làm tìm kiếm rất nhanh**, nhưng **đồng thời** nó là **chi phí phụ cho ghi (write overhead)**:
  - **insert** và **update** sẽ **rất chậm**, vì ta **phải duy trì các index**,
  - **chậm ngang mức RDBMS**.
- Tính năng này **rất giống tính năng index của RDBMS** để tìm nhanh. Trong **RDBMS cũng có write overhead** do **index quá nhiều (over-indexing)**. → Ở MongoDB ta **cũng gặp độ trễ tương tự**.

| | MongoDB vs RDBMS |
|---|---|
| **Độ trễ (latency)** | **Không có gì đặc biệt**: **tốt ngang hoặc tệ ngang** RDBMS |
| **Khác biệt** | MongoDB **mở rộng theo chiều ngang** |

> Xem thêm: [RDBMS capabilities vs NoSQL](29-rdbms-capabilities-vs-nosql.md), [RDBMS scaling](30-rdbms-scaling.md)

---

## 2. Sharding: mở rộng ngang

- MongoDB **khác RDBMS** ở chỗ **mở rộng theo chiều ngang**: có thể **sharding** để mở rộng. Điều này **tương đương phân vùng (partition) dữ liệu**, như đã thấy ở các database khác.
- **Thay vì giữ dữ liệu trên một node**, ta **giữ trên nhiều node**, và có thể có **khá nhiều node**.
- → MongoDB **mở rộng ngang được** và **chứa được nhiều dữ liệu hơn hẳn RDBMS**, vốn **bị giới hạn bởi một node**.

### Sharding là TÙY CHỌN, theo từng collection

- Sharding trong MongoDB là **tùy chọn**:
  - có thể **tắt sharding** cho **bất kỳ collection nào** (collection = bảng trong MongoDB),
  - **muốn thì bật** sharding.

### Hai kiểu sharding

```
   RANGE SHARDING (mặc định)                     HASH SHARDING
   shard key ID:                                 hash(ID):
   Shard A: ID   1 … 100                         Shard A: hash rơi vào dải 1
   Shard B: ID 101 … 200                         Shard B: hash rơi vào dải 2
   Shard C: ID 201 … 300                         Shard C: hash rơi vào dải 3

   ID > 10 AND ID < 200 → chỉ Shard A, B ✓        ID = 201 → đúng 1 shard ✓
                                                  phân bố dữ liệu ĐỀU ✓
```

| | **Range sharding** | **Hash sharding** |
|---|---|---|
| **Mặc định?** | **Có**, bật sẵn | **Chuyển sang** nếu muốn |
| **Hợp khi** | Query là **range query** trên **shard key**, vd **ID > 10 và ID < 200** | Muốn **phân bố dữ liệu đều** theo shard key, và query là **equality query**, vd **ID = 201** |
| **Ưu thế** | Range query **hiệu quả** | **Nhỉnh hơn một chút** với equality query, **chạy nhanh hơn một chút** |
| **Phổ biến** | **Phổ biến hơn** | |

> Xem thêm: [Database partitioning](../scalability/19-database-partitioning.md), [Range vs hash partitioning](../scalability/20-range-vs-hash-partitioning.md)

---

## 3. Replication: master–slave (primary–secondary)

```
   Theo hình bài giảng (mỗi tập key có 1 primary, các node khác là secondary):

        Node 1                    Node 2                    Node 3
   ┌──────────────┐         ┌──────────────┐          ┌──────────────┐
   │ ■ Tập key K1 │──async─►│ □ Tập key K1 │          │ □ Tập key K1 │
   │   PRIMARY    │──async──┼──────────────┼─────────►│  SECONDARY   │
   │              │         │  SECONDARY   │          │              │
   │ □ (K2, K3…)  │         │ ■ K2 PRIMARY │          │ ■ K3 PRIMARY │
   └──────────────┘         └──────────────┘          └──────────────┘
     ■ = primary (xanh dương)    □ = secondary (xanh lá)

   GHI  ──► CHỈ primary            ──► KHÔNG có xung đột ghi
   ĐỌC  ──► primary HOẶC secondary ──► phân tán tải đọc
```

- MongoDB dùng **replication master–slave**.
- **Mỗi shard** chịu trách nhiệm **một số key**: nó là **primary** cho **những key đó**, đồng thời **giữ thêm một số key khác**, nơi nó đóng vai **secondary**.
- Ví dụ, có **một tập key** mà **node này là primary** (màu **xanh dương**); các node **màu xanh lá** là **secondary** cho tập key đó.
  - Hai node kia **chỉ là secondary cho tập key này**; chúng **có thể là primary** cho **tập key khác**.
  - Với **tập key đang bàn**, **node 1 là primary**, **node 2 và node 3 là secondary**.

> Đây là cách bài giảng vẽ. Trong MongoDB thực tế, mỗi shard là một **replica set** riêng (xem Bổ sung).

### Đọc và ghi

| Request | Đi tới | Hệ quả |
|---|---|---|
| **Đọc** | **Primary hoặc secondary**, bất kỳ node nào | **Phân tán tải** đọc |
| **Ghi** | **Chỉ primary** | **Không có xung đột ghi** |

### Consistency

| Chế độ | Cách làm | Kết quả | Cái giá |
|---|---|---|---|
| **Mặc định** (theo bài giảng) | Thay đổi ở primary được **replicate bất đồng bộ** sang secondary | **Eventual consistency** | |
| **Chỉnh theo từng query** | Cho replication **đồng bộ** | **Strong consistency** | **Độ trễ ghi tăng cao** |

> Xem thêm: [Database replication](../scalability/11-database-replication.md), [Cấu hình replication](../scalability/12-database-replication-configurations.md)

---

## 4. MongoDB dùng ở đâu? Hai use case

### Use case 1: scalability cao + lưu và tìm kiếm document

- **Mở rộng cao**, **lưu trữ document**, và **tìm kiếm document** dựa trên **index**.
- MongoDB dùng được cho **scalability rất cao**, **dù nó không cho độ trễ gì vượt trội** (xem mục 1).

### Use case 2: stack JavaScript end-to-end (JSON xuyên suốt)

```
   ┌──────────────────────┐   JSON   ┌──────────────────────┐   JSON (BSON)  ┌──────────────┐
   │ Single Page App (JS) │ ───────► │ Node.js              │ ─────────────► │   MongoDB    │
   │ object = JSON        │ ◄─────── │ (business logic)     │ ◄───────────── │  (backend)   │
   └──────────────────────┘          │ object = JSON        │                └──────────────┘
                                     └──────────────────────┘
             KHÔNG cần chuyển đổi định dạng object ở bất kỳ tầng nào
```

- MongoDB **làm rất tốt** khi ta có:
  - **giao diện JavaScript**,
  - **Node.js** làm **server business logic trung gian**,
  - **MongoDB làm backend**.
- Đây **không phải** trường hợp **scalability rất cao**. Use case này **nảy sinh** từ **định dạng MongoDB dùng để lưu dữ liệu**: **JSON**. Trong MongoDB nó ở **dạng nhị phân**, nhưng **về bản chất vẫn là định dạng dựa trên JSON**.
- Vd có **single page application** dùng **JavaScript**:
  - **object vốn được biểu diễn bằng JSON**,
  - nó giao tiếp với **Node.js**, nơi **object cũng ở dạng JSON**,
  - nếu **lưu và lấy** các object này **từ MongoDB**, ta **không cần chuyển đổi gì**, vì **vẫn là JSON**.
- → **Kể cả khi không cần scalability cao**, vẫn **có lý do dùng MongoDB**: khi **JSON là định dạng chủ đạo** và ta **không muốn chuyển đổi định dạng object**.

> Xem thêm: [Node.js intro](12-nodejs-intro.md), [Kiến trúc Node.js](13-nodejs-architecture.md)

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Kiến trúc sharded cluster thực tế:**
>
> ```
>   Client ──► mongos (router, stateless, nhiều instance)
>                 │  hỏi metadata
>                 ├──────────────► Config servers (replica set): shard key → chunk → shard
>                 ▼
>   ┌─ Shard A (replica set) ─┐  ┌─ Shard B (replica set) ─┐  ┌─ Shard C (replica set) ─┐
>   │ PRIMARY  SEC  SEC       │  │ PRIMARY  SEC  SEC       │  │ PRIMARY  SEC  SEC       │
>   └─────────────────────────┘  └─────────────────────────┘  └─────────────────────────┘
> ```
>
> - **Mỗi shard là một replica set riêng**, thường **≥ 3 node**: 1 primary + 2 secondary, hoặc có arbiter. Thông thường **một node không vừa là primary của shard này vừa là secondary của shard khác** như hình bài giảng. Kiểu "mỗi node primary cho một dải, secondary cho dải khác" giống mô hình của **Cassandra/Dynamo ring** hơn.
> - **mongos** định tuyến query: có shard key thì tới **đúng shard** (targeted); không có thì **scatter-gather** tới mọi shard.
> - Dữ liệu chia thành **chunk** (dải shard key). **Balancer** tự di chuyển chunk giữa các shard; từ 6.0 cân bằng theo **kích thước dữ liệu**.
> - **Đổi shard key** được: `refineCollectionShardKey` (4.4), **`reshardCollection`** (5.0). Từ 8.0 có `unshardCollection` / `moveCollection`.
>
> **Range vs hash, chính xác hơn:**
> - **Equality query trên shard key** thì **cả hai kiểu đều tới đúng một shard**. Lợi thế thật của **hashed** là **phân bố đều**, nhất là với key **tăng đơn điệu** (ObjectId, timestamp). Với **range**, key kiểu này dồn mọi insert vào **chunk cuối**, gây **hotspot**.
> - **Range query trên hashed key** phải **gửi tới mọi shard**.
> - Có thêm **zone sharding**: gắn dải key với shard theo vùng địa lý hay phần cứng.
> - Chọn shard key: **cardinality cao**, **tần suất đều**, **không tăng đơn điệu** (trừ khi hashed), và **có mặt trong đa số query**.
>
> **Replica set và consistency:**
> - **Bầu primary tự động** bằng giao thức kiểu **Raft** khi primary chết. Mặc định phát hiện sau khoảng **10 giây** (`electionTimeoutMillis`); trong lúc bầu **không ghi được**.
> - Replication qua **oplog**, về bản chất **bất đồng bộ**. Nhưng độ bền và tính nhất quán được điều khiển bằng:
>   - **Write concern**: `w: 1`, `w: "majority"` (**mặc định từ 5.0**), `j: true` (chờ journal). "Đồng bộ" trong bài giảng thực chất là **chờ đa số ack**, không phải chờ mọi node.
>   - **Read preference**: `primary` (**mặc định**), `primaryPreferred`, `secondary`, `secondaryPreferred`, `nearest`. Bài giảng nói đọc từ "primary hoặc secondary"; thực tế **mặc định chỉ đọc primary**, phải **chủ động bật** đọc secondary.
>   - **Read concern**: `local`, `majority`, `linearizable`, `snapshot`.
> - → Với cấu hình mặc định hiện nay (đọc primary + ghi majority), MongoDB **nhất quán mạnh**, không phải eventual.
> - Thuật ngữ "master–slave" đã được đổi thành **primary–secondary**.
>
> **Storage engine:** từ 3.2 mặc định là **WiredTiger**: B-tree, nén, **khóa mức document**. Không phải LSM như Cassandra/Bigtable, nên MongoDB **không tối ưu cho ghi cực lớn** bằng chúng. Điều này khớp nhận xét "độ trễ ngang RDBMS".
>
> **Use case 2 có tên:** **MEAN / MERN stack** (MongoDB, Express, Angular/React, Node.js). Lưu ý "không cần chuyển đổi" là tương đối:
> - các kiểu BSON như `ObjectId`, `Date`, `Decimal128` vẫn cần serialize sang JSON khi trả về client;
> - thực tế thường dùng **ODM** như **Mongoose**, kèm validation schema.
>
> **Use case khác hay gặp:** catalog sản phẩm, CMS, hồ sơ người dùng, backend mobile, dữ liệu có schema thay đổi nhanh, và dữ liệu cần query linh hoạt trên nhiều field (nhờ index phụ, aggregation pipeline).

---

## 💡 Ý chính

> - **Index**: tìm kiếm **nhanh**, nhưng **ghi (insert/update) chậm** vì phải **duy trì index**, giống **over-indexing của RDBMS**. Về **độ trễ**, MongoDB **tốt hay tệ ngang RDBMS**, không có gì đặc biệt.
> - **Khác RDBMS**: **mở rộng ngang bằng sharding** (= partition) trên nhiều node, **chứa nhiều dữ liệu hơn** RDBMS vốn bị giới hạn bởi một node.
> - **Sharding tùy chọn theo từng collection**. Hai kiểu:
>   - **range** (**mặc định**, **phổ biến hơn**): hợp với **range query** trên shard key (vd 10 < ID < 200);
>   - **hash**: **phân bố đều**, **nhỉnh hơn với equality query** (vd ID = 201).
> - **Replication master–slave**: mỗi tập key có **một primary**, các node khác là **secondary**. **Đọc** ở primary **hoặc** secondary (**phân tán tải**). **Ghi chỉ ở primary**, nên **không có xung đột ghi**.
> - Theo bài giảng, replicate **bất đồng bộ** cho **eventual consistency**; có thể chỉnh **theo từng query** thành **đồng bộ**, được **strong consistency** nhưng **độ trễ ghi tăng**. (Thực tế mặc định hiện nay là nhất quán mạnh; xem Bổ sung.)
> - **Use case**:
>   1. **Scalability cao** + **lưu document** + **tìm kiếm bằng index**, dù **độ trễ không vượt trội**.
>   2. **Stack JavaScript** (SPA + Node.js + MongoDB): **JSON xuyên suốt**, **không cần chuyển đổi object**. Đáng dùng **kể cả khi không cần scalability cao**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**Mongo DB's** architecture" / "**Mongo DBSD backend**" | **MongoDB's** architecture / **MongoDB as the backend** | Tên sản phẩm viết liền; "DBSD" là nghe nhầm "DB as the" |
| "**it it's going** to make our insert queries" | **it's going** to make | Lặp |
| "**they will be slow to the tune of our RDBMS, so we can...**" | they will be **as slow as in an RDBMS** | Câu bị bỏ dở |
| "very much similar to **what is, what exists** in RDBMS" | similar to **what exists** in RDBMS | Lặp |
| "in RDBMS also we have **right overheads**" | **write overheads** | Nghe nhầm |
| "So **both flavors of charting** are enabled" | **both flavors of sharding** are **supported** | Nghe nhầm "sharding" thành "charting" |
| "**Let's say like our ID is less than, or let's say** ID is greater than 10" | Let's say ID is greater than 10 and less than 200 | Nói vấp |
| "we want to say ID **equals to** 201" | ID **equals** 201 | Văn nói |
| "**But the generally**" | **But generally** | Thừa mạo từ |
| "**and at this so it is primary** for certain keys" | **so it is primary** for certain keys | Nói vấp |
| "where it **act as** secondary" | where it **acts as** secondary | Sai chủ-vị |
| "**It's not that sec...uh...**" | (bỏ) | Nói dở |
| "the first **note** is primary and second, third **note**" / "secondary **notes**" | first **node** / second, third **node** / secondary **nodes** | Nghe nhầm "node" thành "note" |
| "**Now if the, if a query is only for write**" | **If a request is a write** | Nói vấp |
| "Any changes that **goes** to primary" | Any changes that **go** to primary | Sai chủ-vị |
| "the case **of we have** a JavaScript **line**" | the case **where we have** a JavaScript **UI / front end** | Nghe nhầm |
| "**This is not the case of very high scalability MongoDB you will use for very high scalability although it won't provide any exceptional latency.**" | (diễn giải): This use case is not about very high scalability. For very high scalability you would also use MongoDB, although it won't give exceptional latency | Câu bị trộn hai ý |
| "**Jason**" (xuyên suốt) | **JSON** | Nghe nhầm |
| "objects will anyway be represented in **Jason node**" | represented in **JSON notation** | Nghe nhầm |
| "which **will use JavaScripts**" | which uses **JavaScript** | Không có số nhiều |
| "**which is, which will use**" | which uses | Lặp |
