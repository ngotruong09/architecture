# Bài 39: MongoDB: mô hình dữ liệu document

> Sau các database column family ([Bigtable](34-google-bigtable-data-model.md), [HBase](36-hbase.md), [Cassandra](37-cassandra.md)) và key-value ([DynamoDB](32-dynamodb-intro.md)), bài này nói về **MongoDB**, một **NoSQL database** khác. Điểm đặc biệt nhất của MongoDB là **schema của nó**.

---

## 1. MongoDB: NoSQL, phân vùng được

| Đặc điểm | Theo bài giảng |
|---|---|
| **Loại** | **NoSQL DB** |
| **Phân vùng (partition)** | **Được**, như mọi NoSQL DB khác |
| **Mở rộng** | **Mở rộng ngang** |
| **Nhất quán** | **Eventually consistent** (xem đính chính ở Bổ sung) |

- Các điểm trên sẽ bàn ở **slide sau**. Bài này **tập trung vào điều đặc biệt** của MongoDB: **schema**.

---

## 2. Key → DOCUMENT: không chỉ là "value"

| Database | Loại dữ liệu lưu |
|---|---|
| **Bigtable, HBase, Cassandra** | **Dữ liệu có cấu trúc** (column family) |
| **DynamoDB** | **Cặp key-value** |
| **MongoDB** | **Key → document** |

- MongoDB **cũng được gọi là database key-value**. Nhưng **nếu chỉ nói đó là "value"** thì **không làm rõ được khả năng** của MongoDB.
- Ở đây value là **một document**: về cơ bản là **JSON document ở dạng nhị phân**. Đó là **định dạng MongoDB dùng để lưu dữ liệu** (BSON).

### Điều then chốt: MongoDB "nhìn thấy" từng field

```
   DynamoDB (theo bài giảng):   key ──► [ value HỘP ĐEN ]       DB không biết bên trong
   MongoDB:                     key ──► { item, qty, size: { h, w, uom }, status }
                                         ▲ DB BIẾT TỪNG FIELD, kể cả field LỒNG NHAU
```

- **Điều then chốt**: MongoDB **biết từng field** trong **JSON document** mà ta **chèn vào MongoDB**.

---

## 3. Ví dụ: collection `inventory`

- Có **ba lệnh insert** vào MongoDB, cho **bảng (collection)** tên **`inventory`**. Ta chèn **ba item**: **journal**, **planner** và **postcard**.

```javascript
db.inventory.insertMany([
  { item: "journal",  qty: 25, size: { h: 14,    w: 21,    uom: "cm" }, status: "A" },
  { item: "planner",  qty: 75, size: { h: 22.85, w: 30,    uom: "cm" }, status: "D" },
  { item: "postcard", qty: 45, size: { h: 10,    w: 15.25, uom: "cm" }, status: "A" }
]);
```

> Giá trị lấy theo ví dụ `inventory` trong tài liệu chính thức của MongoDB, có thể khác slide.

| "Cột" (field) | Ý nghĩa |
|---|---|
| **item** | Tên item: journal, planner, postcard |
| **qty** | Số lượng (quantity) |
| **size** | **Field lồng nhau** gồm: |
| ├─ **size.h** | Chiều cao (height) |
| ├─ **size.w** | Chiều rộng (width) |
| └─ **size.uom** | Đơn vị đo (unit of measure) |
| **status** | Trạng thái |

### Cho phép LỒNG NHAU (nesting)

- **Giống JSON**, các "cột" này **có thể lồng nhau**: **h thuộc size**, **w thuộc size**, **uom thuộc size**.
- → MongoDB **cho phép lồng nhau**.

| | Bigtable, HBase, Cassandra | MongoDB |
|---|---|---|
| **Lưu dữ liệu có cấu trúc** | ✓ | ✓ |
| **Lồng nhau** | **Không có khái niệm lồng nhau** | **Có** |

- **Dù** các database như **Cassandra** **đã bắt đầu hỗ trợ một chút lồng nhau**, chúng **không bao giờ được thiết kế cho việc đó**.
- → MongoDB là **database thực sự được thiết kế** để **lưu JSON document lồng nhau**. Đó là **điểm đặc biệt** của MongoDB.

---

## 4. Lưu được rồi để làm gì? Hai lợi ích

> Điểm đặc biệt **không dừng ở việc lưu**. Mục đích của việc lưu như vậy **có hai mặt**.

### (1) Cập nhật TỪNG FIELD, không cần cập nhật cả document

```javascript
db.inventory.updateOne(
  { item: "paper" },                                   // chọn document
  { $set: { "size.uom": "cm", status: "P" } }          // chỉ sửa 2 field, kể cả field lồng nhau
);
```

- **Không cần cập nhật toàn bộ document**. Ta có thể nói: **cập nhật item "paper"**, đặt field **`size.uom` thành `"cm"`** và **`status` thành `"P"`**.
- → **Chọn field nào thì cập nhật field đó**, **không phải cập nhật cả document**.
- Làm được vậy vì **document "hiển thị" với MongoDB**: nó **biết cấu trúc document** mà nó đang lưu.

### (2) Tạo INDEX trên các field, kể cả field lồng nhau

- MongoDB **tận dụng điều đó** để **tạo index** cho các "cột" có trong document. Chúng có thể là **"cột" cấp cao nhất** hoặc **"cột" lồng nhau**.

```javascript
db.inventory.createIndex({ status: 1, qty: 1 });   // index field cấp cao nhất
db.inventory.createIndex({ "size.h": 1 });          // index field LỒNG NHAU
```

- → **Toàn bộ cấu trúc JSON hiển thị với MongoDB**: MongoDB **cập nhật được nó**, **tạo index được** cho nó.

---

## 5. Query theo giá trị field, kể cả cấp lồng nhau

- **Tìm kiếm nhanh** trong MongoDB vì **có thể có index trên từng "cột"**.

```javascript
// quantity < 30 VÀ status = "A"
db.inventory.find({ status: "A", qty: { $lt: 30 } });

// đi xuống cấp LỒNG NHAU: size.h < 15
db.inventory.find({ "size.h": { $lt: 15 } });
```

| Query | Ý nghĩa |
|---|---|
| `qty: { $lt: 30 }` | **quantity < 30** |
| `status: "A"` | **status = A** |
| `"size.h": { $lt: 15 }` | **Đi xuống phần tử lồng nhau**: **size.h < 15** |

- Query **đi được tới cấp lồng nhau** để tìm kiếm, và **nhanh hơn nếu có index** cho các field đó.

---

## 6. Tóm lại: điểm đặc biệt của MongoDB

| Khả năng | Nhờ đâu |
|---|---|
| Lưu **document mà MongoDB biết cấu trúc** | JSON/BSON, lồng nhau |
| **Tạo index** (field cấp cao nhất và lồng nhau) | MongoDB **biết cấu trúc** document |
| **Query** document **theo ID** hoặc **theo giá trị "cột"** | Index + document hiển thị |
| **Thêm "cột" động** | **Schema-less** |
| **Cập nhật từng field** | MongoDB **biết cấu trúc** document |

---

## 7. Atomic một document và "two-phase commit" nhiều document

| | |
|---|---|
| **Thao tác trên một document** | **Atomic**, như **mọi NoSQL document database** |
| **Nhiều document** | MongoDB **cung cấp thêm**: có thể **two-phase commit trên nhiều document** |

- **Nhưng đây không phải thứ thực sự mở rộng được (scalable)**. Đây là **những thứ có cho đủ tính năng (feature completion)**:
  - ta **sẽ không tìm tới một NoSQL database** nếu **phải làm two-phase commit**,
  - **có thể có vài lý do hiếm hoi** khiến bạn phải làm vậy,
  - nên **để cho đủ**, MongoDB **có thể đã cung cấp** những tính năng kiểu này.
- Khi **dùng NoSQL DB**, ta **không dựa vào các tính năng này**. Ta biết mình tới đây vì **khả năng mở rộng cao** và vì **bảng schema-less**.

> Xem thêm: [Microservices transactions và 2PC](../scalability/37-microservices-transactions-2pc.md), [RDBMS capabilities vs NoSQL](29-rdbms-capabilities-vs-nosql.md)

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Thuật ngữ MongoDB ↔ RDBMS:**
>
> | RDBMS | MongoDB |
> |---|---|
> | Database | Database |
> | **Table** | **Collection** |
> | **Row** | **Document** |
> | **Column** | **Field** |
> | Primary key | **`_id`** (bắt buộc, mặc định là `ObjectId` tự sinh) |
> | Join | `$lookup` (aggregation), nhưng thường **nhúng (embed)** dữ liệu thay vì join |
>
> **BSON** (Binary JSON) có **thêm kiểu** so với JSON: `Date`, `ObjectId`, `Decimal128`, `Int32/Int64`, binary… Giới hạn **16 MB mỗi document**. Lớn hơn thì dùng **GridFS** hoặc tách document.
>
> **Đính chính "eventually consistent":** MongoDB **không phải hệ leaderless** như Dynamo/Cassandra. Mỗi **replica set** có **một primary** nhận **mọi thao tác ghi** (kiểu leader–follower, bầu leader bằng giao thức kiểu Raft).
> - **Đọc từ primary** (mặc định) cho dữ liệu **mới nhất**. Kết hợp `readConcern: "majority"` / `"linearizable"` thì có **nhất quán mạnh**.
> - Từ MongoDB **5.0**, mặc định **`writeConcern: { w: "majority" }`**: ghi chỉ được ack khi **đa số** node đã nhận, không mất khi failover.
> - Chỉ khi **đọc từ secondary** (`readPreference: secondary`) mới là **eventual consistency**. Có **causal consistency session** để đảm bảo read-your-writes.
> - → Về CAP, MongoDB gần **CP** hơn (phía mất primary phải **bầu lại** mới ghi được), khác hẳn Cassandra.
>
> **Đính chính "two-phase commit":**
> - **Trước 4.0**, tài liệu MongoDB mô tả một **pattern 2PC do ứng dụng tự cài** (dùng collection `transactions`).
> - **Từ 4.0 (2018)** có **multi-document ACID transaction** thật trên **replica set**.
> - **Từ 4.2 (2019)** có transaction **trên sharded cluster**, bên trong dùng **two-phase commit giữa các shard**.
> - Lời khuyên của bài giảng vẫn đúng: transaction có **chi phí hiệu năng**, mặc định giới hạn **60 giây**, và tài liệu MongoDB khuyên **thiết kế schema (embed)** để đa số thao tác chỉ cần **atomic một document**.
>
> **Index trong MongoDB** (B-tree):
> - **single field**, **compound**;
> - **multikey** (tự index từng phần tử mảng);
> - **text**, **2dsphere** (địa lý), **hashed** (cho shard key);
> - **wildcard** (field động), **TTL** (tự xóa document hết hạn), **partial / sparse**.
>
> Atlas có thêm **Atlas Search** (Lucene) và **Vector Search**.
>
> **Schema-less nhưng có thể kiểm soát:** có **schema validation** bằng `$jsonSchema` ở mức collection, rất nên dùng trong production để tránh "dữ liệu rác".
>
> **"Cassandra cũng hỗ trợ chút lồng nhau":** Cassandra có **collection** (list/set/map) và **user-defined type (UDT)**, nhưng query/index trên phần lồng nhau hạn chế. Các database khác nay cũng hỗ trợ JSON tốt:
> - **PostgreSQL JSONB** (có GIN index), **MySQL JSON**;
> - **DynamoDB** có kiểu **Map/List** và update được field lồng nhau bằng *UpdateExpression*, nhưng **GSI chỉ trên attribute cấp cao nhất**.
>
> Vì vậy "value hộp đen" của DynamoDB trong [bài 32](32-dynamodb-intro.md) là cách nói đơn giản hóa.
>
> **Hiện trạng:**
> - Bản lớn gần đây là MongoDB **8.0** (2024).
> - Giấy phép **SSPL** từ 2018: mã nguồn mở được, nhưng **không được OSI công nhận** là open source.
> - Dịch vụ tương thích API: **Amazon DocumentDB**, **Azure Cosmos DB for MongoDB**, **FerretDB** (chạy trên PostgreSQL).

---

## 💡 Ý chính

> - **MongoDB**: NoSQL, **phân vùng được**, **mở rộng ngang**. Bài giảng nói nó **eventually consistent**; chi tiết để slide sau, và xem đính chính ở Bổ sung.
> - **Điểm đặc biệt: schema**:
>   - lưu **key → document** (JSON **dạng nhị phân**, BSON);
>   - gọi là key-value thì **không nói hết khả năng**;
>   - MongoDB **biết từng field** trong document.
> - **Lồng nhau**: field có thể lồng (vd `size.h`, `size.w`, `size.uom`). Bigtable/HBase/Cassandra **không có khái niệm này**; Cassandra mới hỗ trợ **chút ít** và **không thiết kế cho việc đó**. MongoDB **được thiết kế cho JSON lồng nhau**.
> - **Lợi ích của việc "nhìn thấy" document**:
>   - **cập nhật từng field** (vd `$set` `size.uom = "cm"`, `status = "P"`), **không cần cập nhật cả document**;
>   - **tạo index** cho field **cấp cao nhất và lồng nhau** → **tìm kiếm nhanh**;
>   - **query theo giá trị field** (`qty < 30`, `status = "A"`, `size.h < 15`).
> - Query **theo ID hoặc theo giá trị field**; **thêm field động**.
> - **Thao tác trên một document là atomic** (như mọi NoSQL). MongoDB có thêm **two-phase commit trên nhiều document**, nhưng **không thực sự scalable**, chỉ để **đủ tính năng**. Dùng NoSQL là vì **scalability cao** và **schema-less**, **không dựa vào** những tính năng đó.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "another **no SQL** DB" (xuyên suốt) | **NoSQL** | Viết đúng |
| "MongoDB **can be partition**" | can be **partitioned** | Sai dạng động từ |
| "focus on **what what** is special" | focus on **what** is special | Lặp |
| "**So, so far**" | So far | Lặp |
| "structured data in **big table Edge base** and Cassandra" | in **Bigtable, HBase** and Cassandra | Nghe nhầm "HBase" thành "Edge base" (lặp lại trong bài) |
| "**this is one of the insert statements in there are three insert statements**" | **there are three insert statements** for MongoDB into a collection called inventory | Nói vấp |
| "in a **table** called inventory" | in a **collection** called inventory | MongoDB gọi là collection |
| "**journal planner and postcards**" | **journal, planner and postcard** | Thiếu dấu phẩy; ví dụ dùng "postcard" |
| "**So they are named as the column name is item here**" | The column (field) name here is **item** | Nói vấp |
| "Then we have column name, quantity, then size" | then **qty** (quantity), then **size** | Tên field trong ví dụ |
| "**Edge** actually belongs to size" / "size dot **edge**, less than 15" | **h** (height) belongs to size / **size.h** < 15 | Nghe nhầm "h" thành "Edge" |
| "**so UOM belongs to size**" | **and uom** (unit of measure) belongs to size | Văn nói |
| "**It's store structured data not just big table but Edge Base and Cassandra**" | Not just Bigtable, but also HBase and Cassandra, **store** structured data | Ngữ pháp |
| "**Even if, let's say** databases like Cassandra" | **Even though** databases like Cassandra | Văn nói |
| "**So this is this was one database**" | This was one database | Lặp |
| "the specialty **doesn't end on** just storing them" | doesn't **end with** just storing them | Giới từ |
| "**We sure can just say** that update this item paper" | **We can just say**: update the item "paper" | Văn nói |
| "set the size dot uom field **two centimeter instead to P**" | set the **size.uom** field **to "cm"** and **status to "P"** | **Nghe nhầm**: "to cm" thành "two centimeter", "status to P" thành "instead to P" (khớp ví dụ `updateOne` trong tài liệu MongoDB) |
| "**they are, they can be** top level columns" | they can be top-level columns | Nói vấp |
| "So **that that's what these queries means**" | That's what these queries **mean** | Lặp; sai chủ-vị |
| "your queries **can be and go** to the nested level" | your queries **can go** to the nested level | Nói vấp |
| "**It can store documents which are known to its structure is known to MongoDB**" | It can store documents **whose structure is known to MongoDB** | Nói vấp |
| "**the, we can do** two phase commit" | we can do **two-phase commit** | Nói vấp; gạch nối |
| "which is the case with any **no SQL document**" | the case with any **NoSQL document database** | Nói thiếu |
| "**I mean, we won't come to a no SQL database**" | We wouldn't choose a NoSQL database if we had to do 2PC | Văn nói |
| "we are coming here for **schema list** tables" | **schemaless** tables | Nghe nhầm |
