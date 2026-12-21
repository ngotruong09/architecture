# Bài 31: NoSQL: mục tiêu thiết kế và các đánh đổi chung

> [Bài 29](29-rdbms-capabilities-vs-nosql.md) và [bài 30](30-rdbms-scaling.md) đã chỉ ra **giới hạn của RDBMS**, sinh ra từ **các lựa chọn kiến trúc** của nó. **NoSQL ra đời** với **những mục tiêu thiết kế** nhằm **vượt qua giới hạn đó**, **đặc biệt về scalability**. Để đạt được, NoSQL phải chấp nhận **các đánh đổi kiến trúc / thiết kế**. Bài này điểm qua **các mục tiêu và đánh đổi chung** đó, để mang theo khi xem **từng NoSQL database cụ thể**.

---

## 1. Tổng quan: được gì, mất gì

| # | Mục tiêu thiết kế (ĐƯỢC) | Đánh đổi (MẤT) |
|---|---|---|
| ① | **Scalability**: **scale ngang** trên **commodity hardware**, **chi phí thấp** | **ACID transaction**, **join** |
| ② | **Availability** cao hơn, chạy được **cả khi có network partition** | **Tính nhất quán dữ liệu** (thành **eventual consistency**) |
| ③ | **Schema linh hoạt**: thêm cột tùy ý, **không cần migration** | **SQL**, **secondary index**, **integrity constraint** |
| ④ | **Performance**: **aggregate schema phi chuẩn hóa**, không join | **Chuẩn hóa**; **query không dựa trên key** kém linh hoạt / không làm được |
| ⑤ | **Chủ yếu dựa trên memory**: **memory gộp** từ rất nhiều node | (không nêu) |

---

## 2. ① Scalability: scale NGANG trên COMMODITY HARDWARE

```
   RDBMS                                         NoSQL
   ──────                                        ─────
   ┌──────────────────────────┐                  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
   │  1 MÁY RẤT MẠNH,          │                  │ node │ │ node │ │ node │ │ node │ ...
   │  RẤT TIN CẬY (đắt)        │                  └──────┘ └──────┘ └──────┘ └──────┘
   │  scale DỌC                │                  commodity hardware (rẻ), scale NGANG
   └──────────────────────────┘                  dữ liệu PHÂN VÙNG trên nhiều node
   reliability nằm ở PHẦN CỨNG                   reliability nằm ở PHẦN MỀM
```

- **Mục tiêu thiết kế lớn nhất** của NoSQL: **scalability**.
- Ta biết RDBMS **không scale ngang được**. NoSQL **được tạo ra với scale ngang làm trọng tâm**: **phân vùng dữ liệu trên nhiều node** chạy trên **commodity hardware** (phần cứng phổ thông).

| | RDBMS | NoSQL |
|---|---|---|
| **Phần cứng** | **Không phải commodity hardware**, vì phải **cực kỳ tin cậy** | **Commodity hardware** |
| **Lý do** | Scale **dọc**, phải chạy trên **phần cứng rất tin cậy** | Chạy trên **nhiều node**, và **reliability được xây vào phần mềm** |
| **Chi phí** | **Cực kỳ cao** | **Chi phí scale giảm** → **scale ngang rất hiệu quả về chi phí** |

### Đánh đổi: mất ACID transaction và join

- Vì **không còn chạy trên một node** mà **trên nhiều node**, ta **mất**:

| Mất | Mức nghiêm trọng | Vì sao |
|---|---|---|
| **Join** | **Không quá nghiêm trọng** | **Vẫn làm được trong ứng dụng** |
| **ACID transaction** | ⚠ **Hạn chế lớn** | **Ứng dụng không làm được gì nhiều**. Có thể dùng **two-phase commit**, **transaction eventual consistency**, nhưng chúng **không thay thế đúng** ACID transaction về **performance** và **sự tiện lợi** |

> 🎯 **Cái giá lớn** khi chuyển sang NoSQL: **mất ACID transaction**.

---

## 3. ② Availability: kể cả khi có NETWORK PARTITION

- **Mục tiêu thiết kế khác**: **availability**. **Dù một số node không sẵn sàng**, vẫn phải có **node khác sẵn sàng** phục vụ database.
- Điều này **đặc biệt quan trọng** với NoSQL, vì chúng **chạy trên commodity hardware**.

| | RDBMS | NoSQL |
|---|---|---|
| **Availability** | **Đạt được** | **Vẫn tốt hơn** |
| **Khi có network partition** | **Không bao giờ** hoạt động được | **Một số** NoSQL database **vẫn hoạt động được** |

### Đánh đổi: mất tính nhất quán dữ liệu

- Availability là **lợi ích lớn**, nhưng **đổi bằng tính nhất quán dữ liệu**: transaction **không còn ACID**, mà trở thành **eventually consistent**.
- Ở NoSQL **có thể tinh chỉnh (tune) tính nhất quán**, **không phải kiểu được ăn cả ngã về không**.
- Nhưng **tăng tính nhất quán** thì **mất performance**, và **chính mục đích** chuyển sang NoSQL **không còn được đáp ứng** nếu đi theo hướng đó.
- → Có thể nói: ta **gần như mất tính nhất quán dữ liệu** ở NoSQL.

> Xem thêm: [replication](../scalability/07-replication.md), [availability](../reliability/05-availability.md).

---

## 4. ③ Schema linh hoạt

### Đạt được bằng cách nào?

- Bằng các loại **key-value**, **column family**, **document-oriented** database:
  - **Không có yêu cầu cứng** về **cột phải có** hay **kiểu dữ liệu** của cột.
  - **Thêm cột ngay khi cần (on the fly)**.
  - Với **key-value**, database **còn không quan tâm bên trong value có gì**.
- → **Đổi schema cùng với ứng dụng**. Nói cách khác: khi **đổi schema object** trong ứng dụng, **không cần lo về database**, database **tự thích nghi** với thay đổi. **Không phải chạy migration**, vì schema **linh hoạt hơn nhiều**.

### Đánh đổi

| Mất | Chi tiết |
|---|---|
| **SQL (Structured Query Language)** | Đôi khi database **không biết có những cột nào** (trường hợp **key-value**). **Không phải không có ngôn ngữ truy vấn**, nhưng **không linh hoạt bằng SQL** |
| **Secondary index** | Lấy object **qua key** được, nhưng **không có secondary index**, tức **index không dựa trên primary key / key của object**. **Không đúng với mọi database**: **document-oriented** database **có cả secondary index**, các loại khác có **index hạn chế**. Nhưng khi sang NoSQL, **nên mặc định là sẽ mất secondary index** |
| **Integrity constraint** | **Không có ràng buộc toàn vẹn**. **Không phải mất mát lớn**: mất integrity constraint thì **được thêm performance**, vì database **không phải kiểm tra ràng buộc** mỗi khi **có thay đổi dữ liệu (mutation)** |

---

## 5. ④ Performance: AGGREGATE SCHEMA phi chuẩn hóa

```
   Biết trước QUERY PATTERN ──► thiết kế AGGREGATE SCHEMA (phi chuẩn hóa) theo đó
                                       │
                     ┌─────────────────┴──────────────────┐
                     ▼                                    ▼
      Query DỰA TRÊN KEY, đúng pattern        Query "nghĩ ra SAU" (afterthought),
      ──► lấy CẢ cấu trúc 1 lần,              không dựa trên key
          KHÔNG join ✅ NHANH                 ──► chậm, hoặc KHÔNG LÀM ĐƯỢC ❌
```

- Để **tăng performance**, NoSQL dùng **Aggregate Schema**, **phi chuẩn hóa cao**.
- Nó **hợp với một số loại query** cần **cấu trúc phi chuẩn hóa**: lấy được **cả cấu trúc phi chuẩn hóa** đó **mà không cần join**.
- **Mất chuẩn hóa**, nhưng **không phải mất mát lớn**: bù lại có **Aggregate Schema**.

### Cái mất THỰC SỰ: query không dựa trên key

| | RDBMS | NoSQL |
|---|---|---|
| **Query trên cột bất kỳ** | **Chọn cột bất kỳ**, **lọc trên cột bất kỳ**, và filter **chạy rất tốt** nhờ **index** | **Không nắm rõ schema**, schema **tiến hóa tự do** → **có thể không có index**; **một số NoSQL** **không cho phép secondary index**. Query kiểu khác **làm được** nhưng **có thể không nhanh** |

- Khi tạo schema NoSQL, ta **đã biết query pattern**, và **tạo schema theo đúng pattern đó**.
- **Query nghĩ ra sau (afterthought)** có **nguy cơ chạy chậm**. **Có trường hợp** còn **không thể làm được**.
- → Thiết kế schema NoSQL **phải biết trước sẽ có những query nào**, rồi **thiết kế schema theo đó** để **đạt performance cao**.
- **Đánh đổi**: **không làm được query tùy ý (random query)** **không dựa trên key**, loại **thường cần secondary index**.

---

## 6. ⑤ Chủ yếu dựa trên MEMORY

```
   node 1: RAM nhỏ ┐
   node 2: RAM nhỏ │
   node 3: RAM nhỏ ├──► GỘP LẠI = LƯỢNG MEMORY KHỔNG LỒ
     ...           │
   node N: RAM nhỏ ┘
```

- Một điểm **thông minh** nữa: NoSQL **chủ yếu dựa trên memory**. Có được vì chúng **phân vùng ngang**.
- Chạy trên **rất nhiều máy** nên **dễ có nhiều memory** dưới dạng **memory gộp (aggregate memory)**.
- **Mỗi máy / mỗi node** có thể **chỉ có ít memory**, nhưng **gộp lại** là **lượng memory khổng lồ** để NoSQL chạy.

---

## 7. Mang theo khi xem từng NoSQL database

> 🎯 Đó là **những mục tiêu thiết kế và đánh đổi chung**. Hãy **ghi nhớ** khi xem **từng NoSQL database cụ thể** (DynamoDB, Bigtable, Cassandra, HBase, MongoDB, [bài 28](28-datastore-products-roadmap.md)).

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Định lý CAP:** khi có **network partition (P)**, hệ phân tán chỉ chọn được **Consistency (C)** hoặc **Availability (A)**.
>
> | Lựa chọn | Ví dụ | Hành vi khi partition |
> |---|---|---|
> | **AP** | **Cassandra**, **DynamoDB** (mặc định), Riak | **Vẫn phục vụ** đọc/ghi, dữ liệu có thể **lệch tạm thời** → eventual consistency |
> | **CP** | **HBase**, **MongoDB** (ghi qua primary), Bigtable | **Từ chối** một phần request để **giữ nhất quán** |
> | **RDBMS một node** | Oracle, PostgreSQL… | Không có khái niệm partition giữa các node. Tách khỏi primary thì **không phục vụ được** |
>
> **PACELC** mở rộng thêm: **khi không có partition (Else)**, vẫn phải chọn giữa **Latency (L)** và **Consistency (C)**. Đây đúng là ý "tăng nhất quán thì mất performance" trong bài giảng.
>
> **BASE vs ACID:** NoSQL hay được mô tả là **BASE**: **B**asically **A**vailable, **S**oft state, **E**ventually consistent.
>
> **Tunable consistency** (ví dụ Cassandra): chọn mức nhất quán **cho từng query** (`ONE`, `QUORUM`, `ALL`). Với N replica, nếu **R + W > N** (vd `QUORUM` cho cả đọc và ghi) thì đọc **luôn thấy bản ghi mới nhất**. DynamoDB có **eventually consistent read** (mặc định, rẻ hơn) và **strongly consistent read**.
>
> **Những chỗ bài giảng đã đơn giản hóa / đã cũ:**
> - **"Mất ACID"**: nhiều NoSQL ngày nay có transaction ở mức nhất định: **MongoDB** multi-document ACID (từ 4.0), **DynamoDB** `TransactWriteItems`, **Cassandra** có lightweight transaction (Paxos). Thường **chậm hơn** và **giới hạn phạm vi**.
> - **"Mất secondary index"**: **MongoDB** có secondary index đầy đủ, **DynamoDB** có **GSI / LSI**, **Cassandra** có **SAI** (Storage-Attached Index, từ 5.0).
> - **"Mất SQL"**: có ngôn ngữ **giống SQL**: **CQL** (Cassandra), **PartiQL** (DynamoDB), **MongoDB Query API / Aggregation Pipeline**, Bigtable hỗ trợ GoogleSQL.
> - **"Chủ yếu dựa trên memory"**: chính xác hơn là **ghi vào memory trước** rồi xả xuống đĩa. Cassandra, HBase, Bigtable dùng **LSM-tree**: ghi vào **commit log** (tuần tự) + **memtable** trong RAM, rồi flush thành **SSTable / HFile** trên đĩa. Dữ liệu **vẫn nằm chủ yếu trên đĩa**, nhưng **ghi rất nhanh** và **dữ liệu nóng** được cache trong RAM gộp của nhiều node.
>
> **Ngược lại**, **Distributed SQL** (Spanner, CockroachDB, YugabyteDB) cố đạt **scale ngang + ACID + SQL** cùng lúc, đổi lại **latency ghi cao hơn** (phải đồng thuận Raft/Paxos giữa các replica).

---

## 💡 Ý chính

> - Giới hạn của RDBMS đến từ **lựa chọn kiến trúc**. **NoSQL** ra đời với **mục tiêu vượt qua giới hạn**, nhất là **scalability**, và phải chấp nhận **đánh đổi**.
> - **① Scalability** (mục tiêu **lớn nhất**): **scale ngang**, **phân vùng dữ liệu** trên nhiều node **commodity hardware**, **reliability xây trong phần mềm** → **rẻ**. (RDBMS cần **phần cứng rất tin cậy, rất đắt**.) **Mất**: **join** (không nghiêm trọng, làm trong ứng dụng được) và ⚠ **ACID transaction** (**hạn chế lớn**; 2PC / eventual consistency **không thay thế đúng**).
> - **② Availability**: node khác **vẫn phục vụ** khi một số node chết; **một số NoSQL** chạy được **cả khi network partition** (RDBMS thì không). **Mất**: **tính nhất quán** → **eventual consistency**. Tinh chỉnh được, nhưng **tăng nhất quán thì mất performance**, đi ngược mục đích.
> - **③ Schema linh hoạt**: không yêu cầu cột / kiểu dữ liệu, **thêm cột tùy ý**, key-value **không quan tâm value**, **đổi schema theo ứng dụng, không migration**. **Mất**: **SQL** (có ngôn ngữ truy vấn nhưng kém linh hoạt), **secondary index** (nên mặc định là mất; document DB thì có), **integrity constraint** (mất nhỏ, **được thêm performance**).
> - **④ Aggregate schema phi chuẩn hóa**: lấy **cả cấu trúc không cần join** → **nhanh**. **Mất thực sự**: **query không dựa trên key** (afterthought) **chậm hoặc không làm được** → phải **biết query pattern trước** rồi mới **thiết kế schema**.
> - **⑤ Chủ yếu dựa trên memory**: **memory gộp** từ rất nhiều node → **khổng lồ**.
> - **Ghi nhớ** các mục tiêu và đánh đổi này khi xem **từng NoSQL database**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**RDBMS's**" (xuyên suốt) | **RDBMSs** | Số nhiều không dùng dấu sở hữu |
| "**Architectural trade-off or design trade-offs**" (câu không có động từ) | There were **architectural or design trade-offs** in NoSQL databases | Câu thiếu thành phần |
| "**trade offs**" | **trade-offs** | Thiếu gạch nối |
| "**So these NoSQL databases, they** were horizontally scalable" | These NoSQL databases were horizontally scalable | Thừa đại từ |
| "**no SQL**" (nhiều lần) | **NoSQL** | Viết đúng thuật ngữ |
| "in a very **cost effective** manner" | **cost-effective** | Thiếu gạch nối |
| "we cannot do **asset** transactions" (nhiều lần) | **ACID** transactions | Nghe nhầm "ACID" thành "asset" |
| "we cannot do **joints**" | we cannot do **joins** | Nghe nhầm |
| "**All the joints is** not a very severe limitation" | **Although joins are** not a very severe limitation | Nghe nhầm "Although" thành "All the" |
| "We can still do it **in within** the application" | **within** the application | Thừa giới từ |
| "**but as a transaction** is a big limitation" | **but losing ACID transactions** is a big limitation | Nghe nhầm |
| "**two phase commit**" | **two-phase commit** | Thiếu gạch nối |
| "they are not **exact replacement** of" | they are not **an exact replacement for** | Thiếu mạo từ, sai giới từ |
| "there should be **other node** that are available" | **other nodes** | Sai số ít/nhiều |
| "This was **specially** important" | **especially** important | Dùng sai từ |
| "**Our transactions here, they are** no longer **asset**" | Our transactions are no longer **ACID** | Thừa đại từ; nghe nhầm |
| "it's not **all or nothing game**" | it's not **an all-or-nothing game** | Thiếu mạo từ, gạch nối |
| "**So we, the very objective** of going to NoSQL" | **The very objective** of going to NoSQL… | Nói vấp |
| "flexible **Schema**" (viết hoa giữa câu, nhiều lần) | flexible **schema** | Viết hoa không cần thiết |
| "**By key value pair databases**, column family databases, document oriented databases. **Yeah, there is no hard requirement**" | **Through** key-value, column family and document-oriented databases, **there is no hard requirement**… | Câu bị ngắt sai |
| "we lose the **structured career language**" | we lose the **Structured Query Language** (SQL) | Nghe nhầm "query" thành "career" |
| "**which will happen in the case of key value**" | as happens with key-value databases | Văn nói |
| "**But that's not a big loss … When you lose integrity constraint**" | When you lose integrity **constraints** | Sai số ít/nhiều |
| "because **database don't have to** check" | because **the database doesn't have to** check | Sai chủ-vị |
| "to gain on **performances, that** they have Aggregate Schema" | to gain **performance is that** they have an aggregate schema | Sai số; thiếu "is" |
| "**de normalized**" / "**de-normalize**" | **denormalized** | Viết liền |
| "it works for **certain, certain kind** of queries" | for **certain kinds** of queries | Lặp, sai số |
| "without doing any **joint**" | without doing any **join** | Nghe nhầm |
| "we can't do **non-key key based queries**" | we can't do **non-key-based queries** | Nói vấp |
| "we can choose any columns, **we can query on**" | we can **query on any columns** | Câu lủng củng |
| "we may not have indexes **and some data, NoSQL databases they** don't even allow" | we may not have indexes, and **some NoSQL databases** don't even allow | Nói vấp |
| "**So our queries, they, we can do** different kind of queries" | We can do different **kinds** of queries | Nói vấp |
| "when we create **Schema and NoSQL databases**" | when we create **a schema in NoSQL databases** | Nghe nhầm "in" thành "and" |
| "**any queries that are after thoughts there is a risk of that those queries**" | **any queries that are afterthoughts risk** not performing well | Câu lủng củng |
| "**and would which would normally** require" | **which would normally** require | Nói vấp |
| "**they, they are** memory based because they are horizontally **partition**" | they are memory-based because they are horizontally **partitioned** | Lặp; sai dạng từ |
| "it is easy to have **lot of** memory" / "**small amount** of memory" / "**huge amount** of memory" | **a lot of** / **a small amount** / **a huge amount** | Thiếu mạo từ |
