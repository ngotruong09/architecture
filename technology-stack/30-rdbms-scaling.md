# Bài 30: Scale RDBMS: các cách làm và giới hạn

> [Bài 29](29-rdbms-capabilities-vs-nosql.md) đã xem các khả năng của RDBMS. Bài này xem nhanh **cách scale RDBMS**: dù RDBMS **chỉ scale dọc được**, ta vẫn **làm được vài việc** để **scale thêm một chút** và **tăng reliability**. Mục đích là đặt trong **bối cảnh NoSQL**: **RDBMS làm được gì**, **giới hạn ở đâu**, và **vì sao cần NoSQL**.

---

## 1. Tổng quan các cách scale RDBMS

```
   ① SCALE DỌC          ② PHÂN VÙNG DỌC            ③ READ REPLICA          ④ RELIABILITY
   (phần cứng mạnh      (mỗi service một           (chia tải ĐỌC)          (standby ĐỒNG BỘ)
    hơn, có GIỚI HẠN)    database node riêng)
                                                                           ⑤ ORACLE RAC
                                                                           (nhiều node xử lý,
                                                                            CHUNG đĩa)
```

| # | Cách | Scale được gì | Giới hạn |
|---|---|---|---|
| ① | **Scale dọc** | Phần cứng **mạnh hơn** | **Có giới hạn** |
| ② | **Phân vùng dọc** theo service | Tải mỗi DB **giảm theo số phần** | **Mất transaction xuyên database** |
| ③ | **Read replica** (bất đồng bộ) | **Đọc** | **Ghi không scale**; đọc **không nhất quán** tức thời |
| ④ | **Replication đồng bộ** cho standby | **Reliability** | Không scale |
| ⑤ | **Oracle RAC** | Một phần | **Đĩa dùng chung** → nút thắt; **rất đắt** |

---

## 2. ① Scale dọc

- Việc **đầu tiên** để scale RDBMS: **scale dọc**, tức tìm **phần cứng mạnh hơn**.
- Nhưng việc này **có giới hạn**.

> Xem thêm: [vertical vs horizontal scaling](../scalability/02-vertical-vs-horizontal-scaling.md).

---

## 3. ② Phân vùng dọc (vertical partitioning) theo service

```
   TRƯỚC: 1 database node cho 3 service
   ┌─────────┐ ┌─────────┐ ┌───────────┐
   │ Catalog │ │  Order  │ │ Inventory │
   └────┬────┘ └────┬────┘ └─────┬─────┘
        └───────────┼────────────┘
                    ▼
            ┌───────────────┐
            │  1 DB NODE    │  ◄── gánh TOÀN BỘ tải
            └───────────────┘

   SAU: mỗi service một database node RIÊNG
   ┌─────────┐      ┌─────────┐      ┌───────────┐
   │ Catalog │      │  Order  │      │ Inventory │
   └────┬────┘      └────┬────┘      └─────┬─────┘
        ▼                ▼                 ▼
   ┌─────────┐      ┌─────────┐      ┌───────────┐
   │Catalog  │      │ Order   │      │ Inventory │   ◄── mỗi node ~ 1/3 tải
   │DB node  │      │ DB node │      │ DB node   │
   └─────────┘      └─────────┘      └───────────┘
```

- Ví dụ trước đây có **một RDBMS** cho **ba service**: **catalog**, **order**, **inventory**. Cả ba **dùng chung một database**, tức **một database node**.
- **Lưu ý**: vẫn có thể có **ba database riêng trên một node**, nhưng **đó không phải điều đang nói**. Ý ở đây là các database được **deploy trên các node riêng**.
- Nghĩa là:
  - **catalog service** truy cập **một database node** **chỉ host catalog database**,
  - **order service** truy cập database node **chỉ host order database**,
  - **tương tự** với **inventory database**.
- (Sơ đồ vẽ **nhiều máy** cho mỗi database, lý do sẽ **rõ ngay sau đây**; tạm coi **mỗi database là một node**.)

### Lợi ích

- Dù **chỉ một node** cho mỗi database, ứng dụng **scale tốt hơn đáng kể**, không chỉ "một chút".
- Thay vì truy cập **một database node**, giờ truy cập **ba database node riêng biệt**.
- Giả sử **tải từ các service ngang nhau**, thì tải trên mỗi database **giảm còn một phần ba** so với **tải gộp từ mọi service** trước đây.

### Cái giá: không còn transaction xuyên database

- Phải đảm bảo **code được viết để chạy độc lập (isolated)**. **Tương tự microservices**.
- **Không thể giả định** catalog service **truy cập được bảng của order service**.
- → **Không thể làm transaction** **gộp bảng catalog và bảng order**. **Không còn khả năng đó**.
- Phải dùng **kiểu transaction khác**:
  - **two-phase commit (2PC)**, **hoặc**
  - **eventual consistency**.

> Xem thêm: [vertical partitioning & microservices](../scalability/18-vertical-partitioning-microservices.md), [microservices: transaction và 2PC](../scalability/37-microservices-transactions-2pc.md), [saga và compensating transaction](../scalability/38-saga-compensating-transactions.md).

---

## 4. ③ Read replica: scale ĐỌC

```
                      WRITE + READ
   Service ─────────────────────────► MASTER
      │                                  │  replicate BẤT ĐỒNG BỘ
      │           READ                   ├──────────────► READ REPLICA 1
      ├─────────────────────────────────►│                    ⏳ trễ một chút
      │           READ                   └──────────────► READ REPLICA 2
      └─────────────────────────────────────────────────►     ⏳ trễ một chút
                                         (thêm 4, 5... replica tùy ý)
```

- Nếu **một database vẫn còn nhiều tải**, bước tiếp theo là **read replica**.
- **Mọi thay đổi** trên database node được **replicate sang các replica node**. Ví dụ có **hai replica node**.
- Dùng các **secondary replica** để **chia tải đọc với master**. Có thể có **4, 5, bao nhiêu read replica tùy ý**.

### Nhược điểm: đọc KHÔNG nhất quán tức thời

- Query đọc trên replica **không còn nhất quán** với query trên master, vì **replication cần thời gian**, **không xảy ra tức thì**.
- Khi **có ghi trên master**, trạng thái replica sẽ **hơi khác** master.
- → Với **mỗi lần update** trên master, sẽ có **sự không nhất quán trong một khoảnh khắc ngắn**.

### Ghi KHÔNG scale

| Thao tác | Làm ở đâu | Scale? |
|---|---|---|
| **Write** | **Chỉ master** | ❌ **Không scale**, vẫn như cũ |
| **Read** | **Ở mọi node** | ✅ **Scale được** |

> Xem thêm: [database replication](../scalability/11-database-replication.md), [cấu hình database replication](../scalability/12-database-replication-configurations.md).

---

## 5. ④ Reliability: standby ĐỒNG BỘ, read replica BẤT ĐỒNG BỘ

```
                  ┌──── replicate ĐỒNG BỘ ────► STANDBY (cho RELIABILITY)
                  │     (ghi chỉ commit khi        trạng thái GIỐNG HỆT master
   MASTER ────────┤      đã ghi ở CẢ HAI)
                  │
                  └──── replicate BẤT ĐỒNG BỘ ──► READ REPLICA 1, 2, 3 ... (cho tải ĐỌC)
                                                   → eventual consistency
```

### Standby cho reliability: replication đồng bộ

- Để có **reliability**, ta **thiết lập replication** cho standby.
- Phải dùng **replication đồng bộ (synchronous)**, vì nếu **master sập**, replica phải **ở đúng trạng thái** master đã có.
- **Không write nào được commit** cho tới khi **đã được ghi trên cả hai instance**.

### Read replica: replication bất đồng bộ

| Nếu read replica cũng đồng bộ | Thực tế với read replica |
|---|---|
| **Làm được**, nhưng **mọi transaction ghi** sẽ **cực kỳ chậm**, bị **kéo chậm** bởi các secondary replica | Vì read replica **có thể rất nhiều**, ta **thường không** làm đồng bộ |
| Mở rộng triết lý này cho read replica thì sẽ có **rất nhiều node** phải **chờ** trước khi **commit transaction** | Dùng **replication bất đồng bộ** → **eventual consistency**, nhưng **gánh bớt tải đọc** khỏi database |

> 🎯 Đó là **những khả năng hạn chế** để scale RDBMS.

> Xem thêm: [database recovery: hot standby](../reliability/28-database-recovery-hot-standby.md), [warm standby](../reliability/29-database-recovery-warm-standby.md).

---

## 6. ⑤ Oracle RAC (Real Application Clusters)

```
   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
   │ Instance 1   │   │ Instance 2   │   │ Instance 3   │   ◄── NHIỀU node XỬ LÝ
   └──────┬───────┘   └──────┬───────┘   └──────┬───────┘
          └──────────────────┼──────────────────┘
                             ▼
                 ┌───────────────────────┐
                 │   ĐĨA DÙNG CHUNG      │   ◄── VẪN là MỘT database
                 │   (shared disk)       │       → NÚT THẮT
                 └───────────────────────┘
```

- **Có một thứ nữa** hay được nhắc tới: ví dụ **Oracle RDBMS** có **Oracle RAC**, **Real Application Clusters**.
- Ở đó **có thể có nhiều node xử lý**, nhưng **database vẫn là một**: các node **dùng chung đĩa**.
- Các instance **không chia sẻ gì với nhau**, nhưng **đĩa vẫn dùng chung** → **vẫn còn nút thắt**.

| Đánh giá Oracle RAC | |
|---|---|
| **Scale** | **Scale được tới mức nào đó**, nhưng **không phải giải pháp có khả năng scale cao** |
| **Chi phí** | **Khá đắt** → xét **chi phí cho scalability** thì **không phải lựa chọn tốt** |
| **Khi nào cân nhắc** | **Nhiều tiền để tiêu**, chỉ cần **scale thêm từng chút một (incremental)** |
| **Khi nào không** | Cần **scale rất rất lớn** → **thực sự không phải lựa chọn** |

---

## 7. Tiếp theo

> Đó là **cách RDBMS hoạt động** và **cách RDBMS scale**. Tiếp theo xem **NoSQL database vượt qua các giới hạn này của RDBMS** thế nào, cả về **chức năng** (như **schema**) lẫn **scalability**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Oracle RAC chính xác hơn là kiến trúc SHARED-DISK**, không phải "shared-nothing". Các instance **chia sẻ đĩa** và còn **đồng bộ buffer cache với nhau** qua **Cache Fusion** trên mạng interconnect tốc độ cao. Chi phí phối hợp lock/cache giữa các node chính là lý do RAC **không scale tuyến tính**. Đối lập với nó là **shared-nothing** (mỗi node có CPU, RAM, đĩa riêng), mô hình của hầu hết NoSQL và distributed SQL (xem [microservices shared-nothing](../scalability/36-microservices-shared-nothing.md)).
>
> **Bước mà bài giảng bỏ qua: SHARDING RDBMS (phân vùng ngang).** Đây là cách **scale ghi** cho RDBMS: chia một bảng lớn theo **shard key** ra nhiều database node, mỗi node là một RDBMS độc lập.
> - Công cụ: **Vitess** (MySQL, dùng ở YouTube, Slack), **Citus** (PostgreSQL).
> - Hoặc tự sharding ở tầng ứng dụng.
> - Cái giá: **query / transaction xuyên shard** khó; **resharding** phức tạp. Đây cũng chính là thứ NoSQL làm **sẵn từ thiết kế** (xem [database partitioning](../scalability/19-database-partitioning.md)).
>
> **Replication đồng bộ thực tế linh hoạt hơn:**
> - **PostgreSQL** `synchronous_standby_names = 'ANY 1 (s1, s2)'`: chỉ cần **một trong các standby** xác nhận (quorum).
> - **MySQL semi-synchronous replication**: chờ ít nhất một replica **nhận** (chưa cần apply).
> - Tự động failover: **Patroni** (PostgreSQL), **Orchestrator** / **MySQL InnoDB Cluster**, hoặc dịch vụ managed (**RDS Multi-AZ**, Cloud SQL HA).
>
> **Vấn đề "read-your-writes" với read replica bất đồng bộ:** user vừa ghi xong, đọc từ replica **chưa thấy** dữ liệu mới. Cách xử lý:
> - Đọc từ **master** ngay sau khi ghi (trong vài giây), hoặc theo **session**.
> - Theo dõi **replication lag** và chỉ đọc từ replica đã bắt kịp **LSN/GTID**.
>
> **Kiến trúc cloud-native:** **Amazon Aurora**, **Google AlloyDB**, **Azure SQL Hyperscale** tách **compute** khỏi **storage phân tán**. Replica đọc **chung storage**, nên lag chỉ cỡ **mili giây**, có tới **15 read replica**. Nhưng **ghi** vẫn qua **một writer** (Aurora Limitless Database mới bổ sung sharding cho ghi).

---

## 💡 Ý chính

> - RDBMS **chỉ scale dọc**, nhưng vẫn **làm được vài việc** để scale thêm và tăng reliability. Mục đích: hiểu **giới hạn** của RDBMS → **vì sao cần NoSQL**.
> - **① Scale dọc**: phần cứng mạnh hơn, **có giới hạn**.
> - **② Phân vùng dọc**: mỗi service (**catalog, order, inventory**) một **database node riêng** → tải mỗi DB **giảm ~1/3**, **scale đáng kể**. Cái giá: code phải **chạy độc lập** (giống microservices), **không còn transaction xuyên bảng của service khác** → dùng **2PC** hoặc **eventual consistency**.
> - **③ Read replica**: master replicate sang **nhiều replica**, chia **tải đọc**. Nhưng đọc trên replica **không nhất quán tức thời** (replication cần thời gian). **Chỉ master ghi được** → **đọc scale, ghi không scale**.
> - **④ Reliability**: standby dùng **replication đồng bộ** (master sập thì standby **giống hệt**; write chỉ commit khi **ghi ở cả hai**). Read replica **nhiều** nên dùng **bất đồng bộ** (đồng bộ thì **ghi cực chậm**) → **eventual consistency**.
> - **⑤ Oracle RAC**: **nhiều node xử lý** nhưng **dùng chung đĩa** → **vẫn có nút thắt**, scale **có giới hạn**, **rất đắt**. Chỉ hợp khi **nhiều tiền** và cần **scale thêm từng chút**, **không** hợp khi cần **scale rất lớn**.
> - Tiếp theo: **NoSQL vượt qua giới hạn** của RDBMS về **chức năng (schema)** và **scalability** thế nào.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**Although** RDBMS are only vertically scalable, **but** still we can do **few things**" | **Although** RDBMS are only vertically scalable, we can still do **a few things** | Thừa "but" sau "although"; thiếu mạo từ (làm đổi nghĩa) |
| "**no SQL**" (xuyên suốt) | **NoSQL** | Viết đúng thuật ngữ |
| "**What is it that we can do** in RDBMS, **and what are the limitations**" | what we can do in RDBMS, what the limitations are | Câu hỏi gián tiếp |
| "We can still have three separate databases in one node, **but not what we are talking about**" | …**but that is not what we are talking about** | Thiếu chủ ngữ, động từ |
| "**Databases, we should be able to deploy** on separate nodes" | We should be able to deploy **the databases** on separate nodes | Câu đảo |
| "**Although** I've shown several machines over here, **but**" | **Although** I've shown several machines here, let's consider one node | Thừa "but" |
| "catalog service **access**" / "order **services accessing**" | catalog service **accesses** / order service **accesses** | Sai chủ-vị |
| "**Now, why we need** lots of other machines" | **Why we need** lots of other machines **will become clear** | Câu hỏi gián tiếp |
| "three separate **data nodes**" | three separate **database nodes** | Nói tắt |
| "**So the load on one database, assuming it was equal because of all services, so it will get reduced**" | Assuming the load from all services was equal, the load on each database **will be reduced** to one third | Câu lủng củng |
| "**Here we cannot assume that we can do catalog service, can access** order service tables" | We cannot assume that **the catalog service can access** order service tables | Nói vấp |
| "**different kind** of transactions" | **a different kind** of transactions | Thiếu mạo từ |
| "**two phase commit**" | **two-phase commit** | Thiếu gạch nối |
| "still there is **lot of** load" | there is **a lot of** load | Thiếu mạo từ |
| "**So we can, whatever changes** we are doing" | **For whatever changes** we make to our database node, we can have replica nodes | Nói vấp |
| "**as many we want**" | **as many as we want** | Thiếu "as" |
| "**Now the only drawback over here is this. That** now these read queries" | The only drawback **is that** these read queries… | Câu bị ngắt sai |
| "**For reliability, what do we do for reliability?**" | What do we do for reliability? | Lặp |
| "**then the all-write transactions**" | **then all write transactions** | Thừa mạo từ, gạch nối sai |
| "They will **get slow down**" | They will **get slowed down** | Sai dạng động từ |
| "**'til**" | **until** | Văn nói |
| "**we'll have to, for which we'll have to wait**" | for which we'll have to wait | Nói vấp |
| "**because there are a lot, can be lots in number**" | because they can be numerous | Nói vấp |
| "**but it takes away some load off. It takes away some read load**" | but it takes some read load off our database | Lặp |
| "Oracle RDBMS comes with **the** Oracle RAC" | comes with Oracle RAC | Thừa mạo từ |
| "**They share the same disc. So, it's a share-nothing architecture for instances, but the disc is still shared.**" | They share the same **disk**. The instances **share nothing else**, but the disk is still shared. | Chính tả; RAC thực chất là kiến trúc **shared-disk** (xem phần Bổ sung) |
| "**and it's not- It can scale** to some extent" | It can scale to some extent | Câu bỏ dở |
| "looking for some incremental **stability**" | some incremental **scalability** | Nghe nhầm |
| "**this is how RDBMS scale**" | this is how RDBMS **scales** | Sai chủ-vị |
| "**how no SQL databases, they overcome**" | how **NoSQL databases overcome** | Thừa đại từ |
