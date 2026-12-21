# Bài 28: Lộ trình các database phân tán (distributed databases)

> [Bài 27](27-datastores-intro.md) nêu thách thức của lớp datastore. Database là **một chủ đề khổng lồ**, nên bài này khoanh vùng: module sẽ **tập trung vào database nào**, **phân loại** ra sao, và **mục tiêu** khi xem xét từng database.

---

## 1. Phạm vi: các database KHÁC RDBMS

- **Database là chủ đề rất lớn**, nên ta **tập trung vào một số database khác RDBMS**.
- **Giả định** bạn **đã biết RDBMS** là gì, ví dụ **Oracle**, **SQL Server**.
- Tuy vậy, ta vẫn sẽ xem **một số điểm / tính năng của RDBMS** để **so sánh với distributed database**, nhằm hiểu rõ hơn:
  - **vì sao** cần distributed database,
  - chúng **giúp ở đâu**,
  - chúng **phù hợp** ở đâu trong **bức tranh tổng thể**, và **không phù hợp** ở đâu.

---

## 2. Bốn loại distributed database

```
                          DISTRIBUTED DATABASES
                                   │
      ┌────────────────┬───────────┴────────────┬───────────────────┐
      ▼                ▼                        ▼                   ▼
  KEY-VALUE       COLUMN FAMILY           DOCUMENT-ORIENTED       GRAPH
  ✅ DynamoDB     ✅ Bigtable              ✅ MongoDB              ⏭ KHÔNG bàn
                  ✅ Cassandra
                  ✅ HBase
```

| Loại | Sản phẩm sẽ bàn | Có bàn không? |
|---|---|---|
| **Key-value** | **DynamoDB** | ✅ |
| **Column family** | **Bigtable**, **Cassandra**, **HBase** | ✅ |
| **Document-oriented** | **MongoDB** | ✅ |
| **Graph** | (không) | ⏭ **Không bàn** |

> → **Chỉ tập trung** vào **ba loại** đầu.

---

## 3. Mục tiêu khi xem xét từng database

| Câu hỏi | Khía cạnh |
|---|---|
| **Chức năng** của database là gì? Có **tính năng độc đáo** nào về **chức năng**? | **Functional** |
| Có **tính năng độc đáo** nào về **yêu cầu phi chức năng**: **performance**, **scalability**, **reliability**? | **Non-functional** |

> Đây chính là **hai khía cạnh đánh giá platform product** đã nêu từ [bài 00](00-overview.md) và [bài 01](01-reference-system.md).

---

## 4. Đích đến: biết đặt database nào vào đâu

```
   DynamoDB ──► Bigtable ──► Cassandra ──► HBase ──► MongoDB
                                                        │
                                                        ▼
                     HIỂU: MỖI database được thiết kế cho MỘT USE CASE nhất định
                           ──► biết NÊN đặt database nào vào ĐÂU
```

- Khi **đã đi qua hết** các database này, ta sẽ **hiểu nên đặt một database cụ thể vào đâu**.
- **Mỗi database được thiết kế cho một use case nhất định**. Ta muốn hiểu **use case đó là gì**, nơi **database đó phù hợp**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **"Gia phả" của các database sắp học:**
>
> ```
>   Google BIGTABLE paper (2006) ─────┬──────────────► HBase (Hadoop, mô hình Bigtable)
>   (mô hình dữ liệu column family)   │
>                                     ├──────────────► CASSANDRA (Facebook, 2008)
>   Amazon DYNAMO paper (2007) ───────┘                 = mô hình dữ liệu Bigtable
>   (phân tán: consistent hashing,                      + kiến trúc phân tán Dynamo
>    leaderless, eventual consistency)
>                                     └──────────────► DynamoDB (AWS, 2012)
>                                                       dịch vụ managed, lấy cảm hứng từ Dynamo
>                                                       (nhưng kiến trúc khác paper gốc)
> ```
>
> **Phân biệt "column family / wide-column" với "columnar":**
> - **Column family / wide-column** (Bigtable, Cassandra, HBase): mỗi row có thể có **số cột khác nhau, rất nhiều cột**, nhóm theo column family. Dùng cho **OLTP quy mô lớn**.
> - **Columnar** (Redshift, BigQuery, ClickHouse, Parquet): **lưu theo cột** để **phân tích**, thuộc lớp OLAP/analytics.
>
> Tên gần giống nhau, nhưng là **hai thứ khác hẳn**.
>
> **Các loại database khác bài giảng không đề cập:**
>
> | Loại | Ví dụ | Use case |
> |---|---|---|
> | **Graph** | **Neo4j**, Amazon Neptune, JanusGraph | Quan hệ phức tạp: mạng xã hội, phát hiện gian lận, recommendation |
> | **Time-series** | InfluxDB, TimescaleDB, Prometheus | Metrics, IoT |
> | **Search** | **Elasticsearch / OpenSearch** | Full-text search, log |
> | **Vector** | pgvector, Pinecone, Milvus, Qdrant | Tìm kiếm ngữ nghĩa, ứng dụng AI / RAG |
> | **NewSQL / Distributed SQL** | **Google Spanner**, **CockroachDB**, **YugabyteDB**, TiDB | **SQL + ACID** nhưng **scale ngang** như NoSQL |
>
> Xem thêm: [NoSQL và Kafka cho khả năng scale cực lớn](../scalability/41-nosql-kafka-extreme-scalability.md).

---

## 💡 Ý chính

> - Database là **chủ đề rất lớn** → tập trung vào các database **khác RDBMS** (giả định đã biết RDBMS như **Oracle, SQL Server**). Vẫn xem **một số tính năng RDBMS** để **so sánh**, hiểu **vì sao cần distributed database**, chúng **giúp ở đâu**, **hợp / không hợp** ở đâu.
> - **Bốn loại distributed database**: **key-value**, **column family**, **document-oriented**, **graph**. **Không bàn graph**.
> - Sản phẩm sẽ bàn: **key-value → DynamoDB**; **column family → Bigtable, Cassandra, HBase**; **document → MongoDB**.
> - **Mục tiêu**: hiểu **chức năng**, **tính năng độc đáo về chức năng**, và **về phi chức năng** (**performance, scalability, reliability**).
> - **Đích đến**: **mỗi database được thiết kế cho một use case** → biết **đặt database nào vào đâu**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**A databases are** a huge topic" | **Databases are** a huge topic | Thừa mạo từ |
| "So **let's say like** Oracle and SQL Server" | **for example,** Oracle and SQL Server | Văn nói |
| "**that we would like to compare them** with distributed databases" | **which we would like to compare** with distributed databases | Thừa tân ngữ |
| "and **where do they help us**" | and **where they help us** | Sai trật tự câu hỏi gián tiếp |
| "**and they are a good fit** in our scheme of things" | and **where they are a good fit** in our scheme of things | Thiếu "where", làm lệch nghĩa |
| "which are of four different types. **So key-value pair column family databases**" | four types: **key-value, column family, document-oriented**, and graph | Thiếu dấu câu |
| "on these three **kind** of databases" | these three **kinds** of databases | Sai số ít/nhiều |
| "**Big Table**" | **Bigtable** | Tên sản phẩm viết liền |
| "**documentary oriented** databases" | **document-oriented** databases | Dùng sai từ |
| "to find out **what is the functionality** of these databases?" | to find out **what the functionality** of these databases **is** | Sai trật tự câu hỏi gián tiếp |
| "we will look at **Dynamo**, Big Table" | **DynamoDB**, Bigtable | Đang nói về sản phẩm DynamoDB (Dynamo là paper/hệ thống nội bộ của Amazon) |
| "we would have developed **the understanding**" | we will have developed **an understanding** | Sai mạo từ, sai thì |
| "**what is that use case** where a particular database fits in" | **what that use case is** | Sai trật tự câu hỏi gián tiếp |
