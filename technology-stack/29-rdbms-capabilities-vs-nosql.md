# Bài 29: Khả năng của RDBMS và những điểm NoSQL muốn khắc phục

> **NoSQL ra đời** vì RDBMS có **những thiếu sót**, **đặc biệt về scalability**. Trước khi vào từng NoSQL database ([lộ trình ở bài 28](28-datastore-products-roadmap.md)), bài này đi qua **các khả năng của RDBMS**, chỉ ra **chỗ thiếu sót** của chúng, và **NoSQL đề xuất giải quyết thế nào**.

---

## 1. RDBMS: database ĐA DỤNG, nhưng có GIỚI HẠN scale

| Đặc điểm | Chi tiết |
|---|---|
| **Đa dụng (general purpose)** | Nếu **không có yêu cầu chức năng đặc thù** nào với database → **RDBMS là lựa chọn đúng** |
| **Dung lượng dữ liệu** | Chỉ **chạy tốt với dữ liệu dưới 1 TB**. Ngày nay có thể scale lên **khoảng 5 TB**. Nhưng thường từ **1 TB** trở đi là **bắt đầu gặp vấn đề** scalability |
| **Số connection** | Bắt đầu gặp vấn đề scalability khi **số connection lên tới khoảng 10K** |
| **Nguyên nhân giới hạn** | **Số node** dùng được cho một RDBMS **bị giới hạn** (xem bài sau) |

---

## 2. Tổng quan các khả năng của RDBMS và đối trọng NoSQL

| Khả năng RDBMS | Ưu điểm | Nhược điểm / chỗ NoSQL làm khác |
|---|---|---|
| **① ACID transaction** | Cập nhật **nhiều record / bảng** **atomic**; dữ liệu **nhất quán cho mọi người đọc** | Chỉ đảm bảo được vì RDBMS **chỉ có một node**. Thêm node thì **tính nhất quán bị nới lỏng** |
| **② Schema cố định (well-defined)** | **Truy vấn linh hoạt** (select cột, filter, join); **tạo index** trên cột bất cứ lúc nào; **schema trước, query tiến hóa sau** | **Thêm / bỏ cột khó**; ứng dụng **gắn chặt** với database |
| **③ Join** | Ghép 2–3 bảng, ra **mọi kiểu kết quả**, **phân tích dữ liệu linh hoạt** | **Chậm** → NoSQL dùng **aggregate object**, **không cần join** |
| **④ Chuẩn hóa (normalization)** | **Không trùng lặp**, **tiết kiệm đĩa và memory** | Phải **join nhiều** → NoSQL **phi chuẩn hóa (de-normalize)** |
| **⑤ Ghi đè (overwrite) khi update** | Thiết kế cho thời **đĩa đắt** | NoSQL **tạo row mới kèm timestamp** → **versioning** |
| **⑥ Availability** | (bàn ở bài sau) | **Availability thấp** |

---

## 3. ① ACID transaction

- RDBMS là **đa dụng** **chính nhờ** các tính năng sắp bàn. Đầu tiên là **hỗ trợ ACID transaction**.
- Với ACID transaction:
  - có thể **cập nhật nhiều record hoặc nhiều bảng một cách atomic**,
  - dữ liệu **luôn nhất quán với mọi người đọc**.

### Nhưng: chỉ đảm bảo được vì CHỈ CÓ MỘT NODE

```
   RDBMS 1 NODE  ──► transaction ACID HOÀN HẢO, dữ liệu NHẤT QUÁN ✅
   RDBMS NHIỀU NODE ──► tính NHẤT QUÁN bắt đầu bị NỚI LỎNG ⚠ (xem bài sau)
```

- RDBMS **đảm bảo được** mọi tính chất này **vì chỉ có một node**.
- **Đưa thêm node** vào RDBMS thì **tính nhất quán bắt đầu bị nới lỏng** (sẽ thấy ở bài sau).
- Nói chung, khi dùng RDBMS thường **chỉ có một node**. Khi đó transaction **ACID hoàn hảo**, dữ liệu **nhất quán**.
- **Nhược điểm liên quan tới tính nhất quán** sẽ bàn **ngay sau**.

---

## 4. ② Schema cố định (well-defined schema)

### Ưu điểm

| Ưu điểm | Chi tiết |
|---|---|
| **Truy vấn trên dữ liệu** | **Chọn cột** muốn có trong output; **lọc row** bằng điều kiện trên nhiều cột; **join** bảng. Tất cả làm được vì có **schema rất rõ ràng** |
| **Index trên cột** | **Tạo index** trên cột, **tạo ngay khi cần (on the fly)**, giúp **tăng tốc tìm kiếm**. Làm được vì RDBMS **nhận biết các cột** |
| **Value không phải hộp đen** | Giá trị trong RDBMS **không phải black box** như ở **key-value database**. RDBMS **biết mỗi giá trị thuộc cột nào, bảng nào** |

### Thứ tự thiết kế: RDBMS vs NoSQL

```
   RDBMS:   SCHEMA trước ─────────────► QUERY tiến hóa SAU
            (lúc thiết kế chưa biết sẽ có những query nào)

   NoSQL:   biết ACCESS PATTERN / QUERY trước ─────────► thiết kế SCHEMA theo đó
```

| | RDBMS | NoSQL |
|---|---|---|
| **Lúc thiết kế schema** | **Chưa biết** sau này sẽ **hỗ trợ query nào** | **Đã biết access pattern**, tức **cách truy cập dữ liệu** → query **coi như đã biết** |
| **Thứ tự** | **Schema trước**, **query tiến hóa sau** | **Nghĩ về query trước**, rồi **thiết kế schema** dựa trên hiểu biết đó |

### Nhược điểm

| Nhược điểm | Chi tiết |
|---|---|
| **Thêm / bỏ cột khó** | **Không dễ**, **nhất là** khi database **đã chạy production**: phải **database migration** đủ thứ |
| **Ứng dụng gắn chặt với database** | **Đổi định nghĩa object** trong ứng dụng thì **cũng phải đổi schema** RDBMS. Hai thứ **đi liền nhau** → **gắn chặt (tightly coupled)** → **cản trở ứng dụng tiến hóa** |

---

## 5. ③ Join

| Ưu điểm | Nhược điểm |
|---|---|
| Lấy **2–3 bảng**, **join** lại, ra **mọi kiểu kết quả** mong muốn. Giúp **phân tích dữ liệu khá linh hoạt** | **Làm chậm query**: **lúc nào cũng dựa vào join** **không phải điều hay**. Ta **chịu performance hit** với join |

### NoSQL: AGGREGATE OBJECT, không cần join

```
   RDBMS (chuẩn hóa, phải JOIN):
   ORDERS ──┐
            ├── JOIN ──► kết quả      ⏳ chậm
   ITEMS ───┤
   CUSTOMER ┘

   NoSQL (aggregate object, KHÔNG JOIN):
   { order_id: 1,
     customer: { name: "An", ... },       ◄── object NGUYÊN DẠNG như ở
     items: [ {sku: "A", qty: 2}, ... ] }      tầng business / application
                                          ⚡ đọc 1 lần là đủ
```

- Như đã nói, trong NoSQL **đã biết trước sẽ chạy query nào**. Vậy **sao không đổi cấu trúc schema** sao cho **tối ưu cho query**, để **không phải join**?
- NoSQL làm điều đó bằng **aggregate object**: object **nguyên dạng như ở tầng business / application** được **đưa thẳng vào NoSQL database** (sẽ thấy ở các bài sau).

---

## 6. ④ Chuẩn hóa dữ liệu (normalization)

### Ưu điểm của chuẩn hóa

- **Design pattern quan trọng** của RDBMS: **chuẩn hóa dữ liệu**, schema **được chuẩn hóa**.
- **Dữ liệu không bị trùng lặp**, tức là:
  - **lưu hiệu quả**, **không tốn nhiều dung lượng đĩa**,
  - khi **nạp vào memory**, lượng memory cần **cũng giảm**, hay nói cách khác memory **được dùng hiệu quả**.

### Nhưng với hệ thống lớn ngày nay

| Yếu tố | Thực tế hiện nay |
|---|---|
| **Dung lượng đĩa** | **Hoàn toàn không phải vấn đề** |
| **Memory** | **Cũng không còn là vấn đề lớn** trong hệ thống **scale ngang**, vì làm việc với **nhiều node**, và trên nhiều node có thể **gộp lại được memory lớn hơn nhiều** |

- **Đôi khi dữ liệu chuẩn hóa trở thành overhead**, vì phải **join quá nhiều** để truy cập nó.
- Nếu **phi chuẩn hóa (de-normalize)** dữ liệu, ta **tránh được cái giá của join**.
- NoSQL database **cố bỏ schema chuẩn hóa**, **chuyển sang schema phi chuẩn hóa** hơn.
- **Tất nhiên** việc này **cũng có nhược điểm riêng**. Nhưng nếu **mục tiêu thiết kế là scalability**, đôi khi phải **cân bằng các đánh đổi** đó.

---

## 7. ⑤ Ghi đè khi update vs tạo row mới (versioning)

```
   RDBMS:   UPDATE price = 120  ──► GHI ĐÈ giá trị cũ trên đĩa
            [ id=1 | price=100 ]  ──►  [ id=1 | price=120 ]      (bản cũ MẤT)

   NoSQL (một số):  tạo ROW MỚI kèm TIMESTAMP
            [ id=1 | price=100 | t1 ]
            [ id=1 | price=120 | t2 ]  ◄── row HIỆN TẠI          (bản cũ VẪN CÒN → VERSIONING)
```

| | RDBMS | Một số NoSQL database |
|---|---|---|
| **Khi update** | **Ghi đè** giá trị đã ghi trên đĩa | **Tạo một row hoàn toàn mới** kèm **timestamp mới**, row đó **thành row hiện tại** |
| **Phiên bản cũ** | Mất | **Vẫn lưu được** → **versioning dữ liệu** |
| **Lý do thiết kế** | Thiết kế **cũ**, từ thời **đĩa đắt** | Ngày nay **đĩa hoàn toàn không đắt** |

> → Thiết kế **cũ**, ra đời khi **đĩa còn đắt**, **không còn là quyết định thiết kế tốt** trong **bối cảnh hiện nay**.

---

## 8. ⑥ Availability thấp (bài sau)

- **Một điểm chưa bàn** ở đây: **availability thấp** của RDBMS.
- Bài sau sẽ bàn **RDBMS replication** được làm thế nào cho **reliability và availability**, và **thiếu sót về availability** ở đó.

---

> **📝 Bổ sung, ngoài bài giảng: nhìn nhận cân bằng hơn**
>
> **Các con số "1 TB, 10K connection" chỉ là ngưỡng kinh nghiệm, và đã cũ.** PostgreSQL, Oracle, SQL Server, MySQL ngày nay chạy **hàng chục TB** trên một node là bình thường, nếu có index và partitioning hợp lý.
> - Giới hạn connection thường do **mô hình mỗi connection một process / thread** (vd PostgreSQL). Cách xử lý phổ biến là **connection pooler** (**PgBouncer**, RDS Proxy, ProxySQL), không nhất thiết phải đổi database.
> - **Nút thắt thật sự** thường là **tải ghi trên một primary duy nhất** và **giới hạn scale dọc**.
>
> **Đổi schema không còn quá đau:**
> - PostgreSQL 11+ `ADD COLUMN` có default là **tức thì** (không rewrite bảng).
> - MySQL có **online DDL**, cùng công cụ **gh-ost**, **pt-online-schema-change**.
> - Công cụ migration: **Flyway**, **Liquibase**.
> - Mẫu **expand → migrate → contract** cho phép đổi schema **không downtime**.
>
> **Ranh giới SQL / NoSQL đã mờ:**
> - RDBMS có **cột JSON** (PostgreSQL **JSONB** có index GIN, MySQL JSON, SQL Server JSON), cho phép lưu **aggregate** ngay trong RDBMS.
> - Ngược lại, MongoDB có **multi-document ACID transaction** (từ 4.0), DynamoDB có **TransactWriteItems**.
> - **Distributed SQL** (Spanner, CockroachDB, YugabyteDB) có **ACID trên nhiều node**. Vậy câu "ACID chỉ đảm bảo được với một node" đúng với **RDBMS truyền thống**, không phải giới hạn lý thuyết.
>
> **Cái giá của phi chuẩn hóa:**
> - **Update anomaly**: cùng một dữ liệu nằm ở nhiều chỗ, sửa phải sửa **mọi chỗ**, dễ **không nhất quán**.
> - **Query mới** không nằm trong access pattern dự tính thì **khó / tốn kém**. Đó là cái giá của "**query trước, schema sau**" (vd **single-table design** của DynamoDB).
>
> **Về versioning:** RDBMS cũng **giữ nhiều phiên bản bên trong** thông qua **MVCC** (PostgreSQL tạo tuple mới khi UPDATE, Oracle dùng undo), nhưng chỉ để phục vụ **concurrency**, rồi dọn đi (VACUUM). Còn **Bigtable / HBase** lưu **nhiều phiên bản theo timestamp** cho mỗi cell như **tính năng cho người dùng**, cấu hình được số version giữ lại. Nhiều RDBMS cũng có **temporal table** (SQL:2011, SQL Server system-versioned tables).

---

## 💡 Ý chính

> - **NoSQL ra đời** vì RDBMS có **thiếu sót, đặc biệt về scalability**.
> - **RDBMS là database đa dụng**: không có yêu cầu đặc thù thì **chọn RDBMS**. Nhưng **chạy tốt dưới ~1 TB** (nay ~5 TB), gặp vấn đề khi **~10K connection**, vì **số node bị giới hạn**.
> - **① ACID**: cập nhật nhiều record/bảng **atomic**, dữ liệu **nhất quán**, **nhưng chỉ vì có một node**. Thêm node → **nhất quán bị nới lỏng**.
> - **② Schema cố định**: **query linh hoạt** (select, filter, join), **index trên cột** (RDBMS **hiểu cột**, value không phải hộp đen). **Schema trước, query sau** (NoSQL: **biết access pattern trước**, rồi mới thiết kế schema). **Nhược**: **thêm/bỏ cột khó** (migration), ứng dụng **gắn chặt** database, **cản trở tiến hóa**.
> - **③ Join**: linh hoạt nhưng **chậm** → NoSQL dùng **aggregate object** (object nguyên dạng từ tầng application), **không cần join**.
> - **④ Chuẩn hóa**: không trùng lặp, **tiết kiệm đĩa và memory**. Nhưng ngày nay **đĩa không còn là vấn đề**, memory **gộp được trên nhiều node** → chuẩn hóa thành **overhead join** → NoSQL **phi chuẩn hóa** (có nhược điểm, nhưng vì scalability thì **phải cân bằng đánh đổi**).
> - **⑤ Ghi đè khi update** là thiết kế **thời đĩa đắt**. Một số NoSQL **tạo row mới kèm timestamp** → **versioning**.
> - **⑥ Availability thấp**: bàn ở bài sau, cùng **RDBMS replication**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "and **how does NoSQL tries** to address that" | and **how NoSQL tries** to address that | Sai trật tự câu hỏi gián tiếp |
| "how NoSQL **propose** to address that" | how NoSQL **proposes** to address that | Sai chủ-vị |
| "once **the number of connections they reach** about 10K" | once **the number of connections reaches** about 10K | Thừa đại từ, sai chủ-vị |
| "**the limit particularly is because that** the number of nodes **that we can use inside for an RDBMS they are limited**" | the limit is **because the number of nodes we can use for an RDBMS is limited** | Câu lủng củng |
| "**So one it is general purpose** database. **Other is** it supports ACID" | **First, it is a general-purpose** database. **Second,** it supports ACID | Văn nói |
| "**But now all these properties RDBMS is able to ensure because**" | **RDBMS is able to ensure all these properties only because** there is a single node | Câu đảo |
| "or let's call it a **well defined** schema" | a **well-defined** schema | Thiếu gạch nối |
| "We can filter the **roles**" | We can filter the **rows** | Nghe nhầm |
| "by applying **condition**" | by applying **conditions** | Sai số ít/nhiều |
| "that can **speed** our searches" | that can **speed up** our searches | Thiếu tiểu từ |
| "because RDBMS **recognized** those columns" | because RDBMS **recognizes** those columns | Sai thì |
| "they are not **black box**" | they are not **black boxes** | Sai số ít/nhiều |
| "add a new column or **remove a new column**" | add a new column or **remove an existing column** | Nói nhầm |
| "Our application **is gets** tightly coupled" | Our application **gets** tightly coupled | Thừa "is" |
| "**every time relying on joins only** is not a great thing" | **always relying on joins** is not a great thing | Văn nói |
| "**So joins has** an advantage" / "**joins is** a great functionality" | **Joins have** an advantage / **Joins are** a great functionality | Sai chủ-vị |
| "we are going to do **so, can't we change**" | we are going to do, **can't we change** | Thừa "so" |
| "**so objects, whatever as they exist** in the business layer … **as it is**" | objects **as they exist** in the business layer **are put as-is** into NoSQL databases | Nói vấp |
| "we do not consume **that much of** disk space" | we do not consume **that much** disk space | Thừa "of" |
| "**disc** space" | **disk** space | Chính tả |
| "in **a horizontally scalable systems**" | in **horizontally scalable systems** | Thừa mạo từ |
| "we can have **much more larger** memories" | we can have **much larger** memory | Lặp so sánh hơn |
| "**NoSQL databases they try** to get rid of" | **NoSQL databases try** to get rid of | Thừa đại từ |
| "**Of course also has** its own downsides" | **Of course, that also has** its own downsides | Thiếu chủ ngữ |
| "**trade offs**" | **trade-offs** | Thiếu gạch nối |
| "we **override** the values" | we **overwrite** the values | Dùng sai từ |
| "**But what some of the NoSQL databases they do is because these days disk is not expensive at all. So they create**" | **Some NoSQL databases, because disk is cheap these days, create** an entirely new row | Câu bị ngắt sai |
| "it allows **to store**" | it allows **us to store** | Thiếu tân ngữ |
