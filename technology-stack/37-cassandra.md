# Bài 37: Apache Cassandra: mô hình dữ liệu, cluster và đường ghi/đọc

> Sau [DynamoDB](32-dynamodb-intro.md) ([kiến trúc](33-dynamodb-architecture.md)) và [Bigtable](34-google-bigtable-data-model.md) ([kiến trúc](35-google-bigtable-architecture.md)), bài này xem **Cassandra**. Ta lần lượt xét **từng tính năng** của Cassandra và **xem có thể dùng Cassandra ở đâu**.

---

## 1. Cassandra = Bigtable + DynamoDB

```
   Bigtable ───────────┐                      ┌──── DynamoDB (Dynamo)
   • column family      │                      │  • partition key + sort key
   • memtable / SSTable │   ┌──────────────┐   │  • hash partition
   • commit log (WAL)   ├──►│  CASSANDRA   │◄──┤  • peer-to-peer, không master
   • lưu thưa, triệu cột│   │ (mã nguồn mở)│   │  • replication, xử lý xung đột ghi
                        │   └──────────────┘   │
```

- Cassandra là **cơ sở dữ liệu mã nguồn mở**.
- Nó **ra đời sau DynamoDB và Bigtable**, nên **có đặc điểm của cả hai**.
- → Cassandra **thực chất là sự kết hợp của cả Bigtable và DynamoDB**.

---

## 2. Mô hình dữ liệu: column family, nhưng không giống hệt Bigtable

- Mô hình dữ liệu của Cassandra là **column family**, nhưng **không giống hoàn toàn** mô hình column family của Bigtable.
- Nó có **một số điểm giống Bigtable** và **một số điểm giống mô hình dữ liệu Dynamo**.

### Biểu diễn LOGIC (ví dụ)

| **Product ID** *(partition key)* | **Size** *(sort key)* | Name | Quantity | Discount |
|---|---|---|---|---|
| 1001 | L | *(giá trị)* | *(giá trị)* | *(trống)* |
| 1002 | M | *(giá trị)* | *(giá trị)* | *(giá trị)* |
| ◄──── **PRIMARY KEY** ────► | | | | |

> Bài giảng không nêu giá trị cụ thể của Name / Quantity / Discount. Bảng chỉ minh họa cột nào có dữ liệu.

- Trong Cassandra, **cả bảng** được gọi là **column family**: **một bảng = một column family**.
- Nó có **partition key** và **sort key**, **rất giống DynamoDB**.

### Khác DynamoDB: có các cột riêng biệt, không phải "hộp đen"

| | DynamoDB ([bài 32](32-dynamodb-intro.md), theo bài giảng) | Cassandra |
|---|---|---|
| **Phần giá trị** | **Một cột value "hộp đen"**, bỏ gì vào cũng được | **Các cột riêng biệt**, **giống Bigtable** |

### Hai cách nhìn, cùng một kết quả

| Cách nhìn | Mô tả |
|---|---|
| **Cách 1** | Vì **cả bảng** đã gọi là column family nên **không có column family nào bên trong**. Có thể coi mỗi **cột** ở đây là **một column family** **không có cột con** |
| **Cách 2** | **Bảng** là **column family**, và column family đó **có các cột này** |

- **Nhìn theo cách nào** thì **về logic** nó cũng **giống hệt định dạng bảng**.
- Đây **không phải cách dữ liệu được lưu**. Ta sẽ xem **nó được lưu thế nào** ở mục 3.

### Giống bảng RDBMS, nhưng primary key chia 2 phần

- **Về logic**, nó trở thành **một bảng rất giống bảng RDBMS**, có **primary key**.
- Nhưng **primary key chia thành 2 phần**, **rất giống DynamoDB**:

| Phần | Vai trò |
|---|---|
| **Partition key** | Quyết định **một row cụ thể** nằm ở **partition nào**, **y hệt DynamoDB** |
| **Sort key** | Quyết định **thứ tự của row** **bên trong partition** của partition key đó |

---

## 3. Cách LƯU THỰC SỰ: giống Bigtable, mỗi cột thành một row

- Khi đưa cấu trúc này vào **lưu trữ**, nó **trông khá giống lưu trữ Bigtable**. Đó là lý do Cassandra được gọi là **cơ sở dữ liệu column family**.

```
   LOGIC (1 row, 2 cột có giá trị)              LƯU TRỮ (2 row)
   ┌──────┬────┬──────┬──────────┐         ┌──────┬────┬──────────┬─────────┐
   │ 1001 │ L  │ name │ quantity │   ──►   │ 1001 │ L  │ name     │ <value> │
   └──────┴────┴──────┴──────────┘         │ 1001 │ L  │ quantity │ <value> │
                                           └──────┴────┴──────────┴─────────┘

   LOGIC (1 row, 3 cột có giá trị)              LƯU TRỮ (3 row)
   ┌──────┬────┬──────┬──────────┬──────────┐ ┌──────┬────┬──────────┬─────────┐
   │ 1002 │ M  │ name │ quantity │ discount │ │ 1002 │ M  │ name     │ <value> │
   └──────┴────┴──────┴──────────┴──────────┘ │ 1002 │ M  │ quantity │ <value> │
                                    ──►       │ 1002 │ M  │ discount │ <value> │
                                              └──────┴────┴──────────┴─────────┘
```

### Product 1001, size L

- Có **2 cột**: **name** và **quantity**.
- Ở đây **các cột thực sự đã trở thành một phần của các row**:
  - **name** và **quantity** giờ **là dữ liệu nằm trong row**, **không còn là tên cột** (tiêu đề cột),
  - **hoàn toàn giống Bigtable**: với **mỗi tên cột**, ta **lưu giá trị** tương ứng.
- → **Một row** được **chuyển thành 2 row**, vì nó có **2 cột được điền**.

### Product 1002, size M

- Có **3 cột**.
- Sau khi tách, có **3 row** cho **product 1002, size M**. **Ba cột** được **chuyển thành 3 row**: **name**, **quantity** và **discount**.

### Hệ quả: lưu được dữ liệu thưa, hàng triệu cột

- **Giống Bigtable** lưu được **dữ liệu thưa**, Cassandra cũng **có thể có bất kỳ số cột nào**, thậm chí **hàng triệu cột**, vì **các cột này thực chất là các row** trong Cassandra.
- → Trong Cassandra có thể **lưu dữ liệu có cấu trúc** **giống Bigtable**, và nó được **tách thành nhiều row** **giống Bigtable**.

---

## 4. Khác Bigtable: partition theo HASH, chỉ sắp xếp TRONG partition

```
   hash(1001) ──► Partition X ──► Node A        hash(1002) ──► Partition Y ──► Node C
                  ┌─────────────────────┐                      ┌─────────────────────┐
                  │ 1001 | L | ...      │                      │ 1002 | M | ...      │
                  │ 1001 | XL| ...      │ ◄─ sắp xếp           │ 1002 | S | ...      │
                  └─────────────────────┘   THEO SORT KEY      └─────────────────────┘
                                            trong partition

   Giữa các partition: KHÔNG sắp xếp, KHÔNG nằm liền nhau (khác Bigtable),
   rơi vào partition "ngẫu nhiên" theo giá trị băm (giống DynamoDB)
```

- **Điểm khác**: **mỗi product ID** sẽ được đưa tới **một partition khác nhau**.
  - Vd product ID này nằm trên **partition X**, ở **một node nào đó**,
  - còn **partition Y** có thể nằm trên **một node hoàn toàn khác**.
- Việc này **hoàn toàn phụ thuộc giá trị băm (hash)** của partition key, **giống DynamoDB**.

| | Bigtable ([bài 35](35-google-bigtable-architecture.md)) | Cassandra |
|---|---|---|
| **Sắp xếp** | **Mọi row** đều được sắp xếp (toàn bảng) | **Chỉ trong một partition key**: thứ tự do **sort key** quyết định |
| **Giữa các partition** | Nằm liền nhau theo thứ tự | **Không sắp xếp**, **không nằm cạnh nhau**. Giống DynamoDB, chúng rơi vào **partition ngẫu nhiên** theo **hash của product ID** (partition key) |

> Xem thêm: [Range vs hash partitioning](../scalability/20-range-vs-hash-partitioning.md)

---

## 5. Kết luận về mô hình dữ liệu: nghiêng về column family

- Mô hình dữ liệu Cassandra **kết hợp cả DynamoDB và Bigtable**.
- Nhưng **về kỹ thuật**, nó **vẫn là kiểu lưu trữ column family**, hay **ít nhất là gần với nó hơn**, vì:
  - ta **lưu được dữ liệu có cấu trúc**, **không có value hộp đen**,
  - ta **biết rõ tên cột và giá trị cột**,
  - ta **lưu được hàng triệu cột**.
- Đây đều là **tính năng của column family trong Bigtable**. **Bigtable là hệ thống đầu tiên** đưa ra **cấu trúc column family** này.
- → Cassandra **lấy phần lớn những điều đó**, rồi **thêm vài tính năng nhỏ từ DynamoDB** là **partition key và sort key**.

---

## 6. Cluster: mượn HOÀN TOÀN từ DynamoDB

```
            ┌──── Node A ────┐
           ╱                  ╲
     Node F                    Node B        • Peer-to-peer, KHÔNG có master
       │      (ring, mỗi node    │           • Phi tập trung hoàn toàn
     Node E    chịu trách nhiệm  Node C       • Mỗi node chịu trách nhiệm một tập KEY
           ╲   một tập key)     ╱            • Bản sao (replica) trên các node khác
            └──── Node D ──────┘
```

- **Giống Bigtable và DynamoDB**, Cassandra là database **mở rộng theo chiều ngang**, **chạy theo cluster**: dữ liệu **được phân vùng ra nhiều node khác nhau**.
- Nhưng **phần cluster** **được mượn hoàn toàn từ DynamoDB**, và **hai bên hoàn toàn giống nhau**:
  - **peer-to-peer**, **không có master**, **kiến trúc phi tập trung hoàn toàn**, giống DynamoDB,
  - **mỗi node chịu trách nhiệm một tập key nhất định**, **y hệt DynamoDB**.
- → **Không bàn lại phần này** (xem [bài 33](33-dynamodb-architecture.md)).

### Điều quan trọng cần nhớ

| Đặc điểm | Hệ quả |
|---|---|
| **Cluster / kiến trúc phi tập trung** | Đạt **tính sẵn sàng cao** **ngay cả khi có network partition** |
| **Nhiều master** (ghi được ở nhiều node) | **Luôn có thể xảy ra xung đột** khi ghi vào **các node bản sao của cùng một key**. Cassandra xử lý các xung đột ghi này **khá giống DynamoDB** (theo bài giảng; xem Bổ sung) |

> So với [Bigtable](35-google-bigtable-architecture.md): Bigtable **một tablet một tablet server** nên **không có xung đột ghi**, **nhất quán mạnh**. Cassandra **ưu tiên availability** nên **chấp nhận xung đột** và phải giải quyết chúng.

- Đến đây ta đã biết **Cassandra lưu loại dữ liệu nào**, và biết về **cluster Cassandra**, tức các tính năng **sẵn sàng cao** và **khả năng mở rộng**.

---

## 7. Hiệu năng: đường GHI (mượn từ Bigtable)

- Để hiểu **hiệu năng** và **độ trễ** của đọc/ghi, ta xem **thao tác ghi được thực hiện thế nào** trong Cassandra.
- Đây là chức năng Cassandra **mượn từ Bigtable**.
- (Giảng viên lưu ý đã **sửa lại hình minh họa**; nếu **số thứ tự các bước** trong video **chưa đúng** thì sẽ sửa.)

```
   Client
     │ (1) ghi tới Cassandra
     ▼
   ┌───────────────────────── NODE CASSANDRA ─────────────────────────┐
   │ (2) APPEND vào COMMIT LOG (write-ahead log) trên ĐĨA              │
   │     • file đã MỞ sẵn, chỉ thêm vào CUỐI file                      │
   │     • I/O TUẦN TỰ → cực nhanh                                     │
   │ (3) ghi vào MEMTABLE (trong BỘ NHỚ)                               │
   │ (4) ──► ACK cho client: "ghi xong"                                 │
   │                                                                   │
   │  …sau này, khi memtable ĐẦY:                                       │
   │  MEMTABLE ──flush──► SSTable trên ĐĨA                             │
   └───────────────────────────────────────────────────────────────────┘
          │ đồng thời
          ▼
   Thao tác cũng được REPLICATE tới các NODE BẢN SAO chịu trách nhiệm key đó
```

1. **Bước 1**: một thao tác ghi **tới Cassandra**.
2. **Bước 2**: **bất kỳ thao tác ghi nào** cũng **được ghi vào file write-ahead log** (commit log), **giống Bigtable**.
   - Đây là **I/O tuần tự** nên **cực nhanh**.
   - **File đã mở để ghi**, các lệnh ghi được **nhanh chóng thêm vào cuối file log**.
3. **Bước 3**: thao tác ghi **thực sự được thực hiện** trong **memtable**, **giống tablet trong bộ nhớ** của Bigtable.
   - Thực ra **Bigtable cũng dùng tên memtable và SSTable**. Các thuật ngữ **memtable** và **SSTable** **xuất phát từ Bigtable**.
4. **Ngay sau đó**, **xác nhận (ack)** được gửi cho **client**, báo **thao tác ghi đã hoàn tất**.

### Vì sao ghi rất nhanh?

| Thao tác | Vì sao nhanh |
|---|---|
| **Ghi commit log** | Có **chạm đĩa**, nhưng chỉ **thêm (append) dữ liệu vào cuối file**, **không truy cập ngẫu nhiên** → **I/O tuần tự**, **cực nhanh** |
| **Ghi memtable** | **Chỉ đưa dữ liệu vào bộ nhớ** rồi **xác nhận** |

- → Ta **không bao giờ ghi (ngẫu nhiên) xuống đĩa** trên đường ghi. Với **client** của Cassandra, **giống Bigtable**, **ghi diễn ra cực kỳ nhanh**.

### Memtable đầy → flush thành SSTable

- Khi **memtable đầy**, do **nhiều lệnh ghi đến** và **thiếu bộ nhớ**, các memtable **được lưu xuống đĩa dưới dạng SSTable**. Điều này cũng **rất giống Bigtable**.

---

## 8. Reliability của đường ghi

| Tình huống | Cách phục hồi |
|---|---|
| **Node chết TẠM THỜI** giữa lúc ghi (tắt máy tạm, sự cố tạm thời), **vài giây sau sống lại** | **Dựng lại memtable** bằng cách **đọc dữ liệu từ SSTable trên đĩa** và **áp dụng các thao tác trong commit log** |
| **Node chết HẲN**, dữ liệu **không khôi phục được**, node **không khởi động được** | Dùng **các node bản sao (replica) khác**: **mỗi thao tác** thực hiện trên một node **cũng được sao chép** sang **các node bản sao** của node chịu trách nhiệm **key đó** |

- → Đó là cách Cassandra duy trì **độ tin cậy nói chung** và **độ tin cậy của thao tác ghi nói riêng**.

> Xem thêm: [Redundancy cho stateful component](../reliability/14-redundancy-stateful-components.md)

---

## 9. Đường ĐỌC (giống Bigtable)

```
   Đọc key K
     ├── K có trong MEMTABLE? ──► lấy THẲNG từ BỘ NHỚ (nhanh)
     └── không có ──► nạp SSTable vào bộ nhớ ──► hoàn tất đọc (có thể chậm hơn)
```

- **Đọc cũng hoạt động giống Bigtable**:
  - nếu **key cần đọc đã có trong memtable**, nó được **lấy thẳng ra khỏi bộ nhớ**,
  - nếu **không có trong memtable**, **SSTable được nạp vào bộ nhớ**, **rồi mới hoàn tất đọc**.
- Hiệu năng đọc **rất nhanh**, nhưng **đôi khi có thể chậm lại** tùy dữ liệu **đã được cache hay chưa**.
- Còn **ghi luôn được thực hiện trên bộ nhớ**.

### Ghi với thông lượng rất cao

- → Cassandra, **giống Bigtable**, dùng được để đạt **thông lượng ghi rất cao (very high write throughput)**.
- Đó là **điều thực sự đặc biệt** của các database này: **ghi được với thông lượng rất cao**.

---

- Đó là **kiến trúc của Cassandra**. Phần tiếp theo sẽ **tóm tắt các tính năng** của Cassandra, **chúng kế thừa từ đâu**, và **có thể dùng Cassandra ở đâu**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Lịch sử:** Cassandra do **Facebook** xây năm 2007–2008 cho **Inbox Search**. Người viết chính là **Avinash Lakshman** (đồng tác giả **Dynamo paper**) và **Prashant Malik**. Mã nguồn mở năm 2008, thành **Apache top-level project** năm 2010. Đây là lý do phần cluster giống Dynamo đến vậy. Các mốc gần đây:
> - **4.0** (2021).
> - **4.1** (2022).
> - **5.0** (2024): **Storage-Attached Index (SAI)**, **vector search**, **trie memtable / trie SSTable**, **Unified Compaction Strategy**.
> - Transaction đa key **Accord** (CEP-15) dự kiến ở các bản sau 5.0.
>
> **Thuật ngữ hiện đại (CQL):** "column family" là tên **cũ** từ thời Thrift API. Từ khi có **CQL**, Cassandra gọi là **table**. "Sort key" trong Cassandra gọi là **clustering key / clustering column**. Ví dụ bài giảng viết bằng CQL:
>
> ```sql
> CREATE TABLE products (
>   product_id int,       -- partition key
>   size       text,      -- clustering column (sort key)
>   name       text,
>   quantity   int,
>   discount   decimal,
>   PRIMARY KEY ((product_id), size)
> ) WITH CLUSTERING ORDER BY (size ASC);
>
> SELECT * FROM products WHERE product_id = 1002;   -- đọc cả partition, đã sắp xếp theo size
> ```
>
> Partition key có thể **ghép nhiều cột** `((a, b), c)`. Query **phải chỉ rõ partition key**; lọc ngoài khóa cần index (SAI) hoặc `ALLOW FILTERING` (quét, nên tránh).
>
> **Lưu trữ vật lý:** cách nhìn "mỗi cột thành một row" là **mô hình khái niệm**, đúng nhất với storage engine trước 3.0. Từ **Cassandra 3.0**, storage engine được viết lại: các cell được **gom theo row trong partition**, partition/clustering key **không lặp lại cho từng cell**, nên tiết kiệm dung lượng hơn nhiều. Bản chất vẫn **thưa**: cột không có giá trị thì **không tốn chỗ**.
>
> **Partitioner:**
> - Mặc định là **Murmur3Partitioner** (hash), kèm **virtual node** (`num_tokens`, mặc định **16** từ bản 4.0).
> - Có **ByteOrderedPartitioner** sắp xếp toàn cục kiểu Bigtable, nhưng **không khuyến nghị** vì dễ hotspot.
> - Thiết kế tốt: partition **không quá lớn** (thường khuyên dưới khoảng **100 MB** hoặc vài trăm nghìn row), tránh **partition key nóng**.
>
> **Xung đột ghi: Cassandra KHÁC Dynamo paper.** Cassandra **không dùng vector clock**. Mỗi cell có **timestamp**, xung đột được giải bằng **last-write-wins (LWW)**:
> - Ưu: đơn giản, không cần client merge.
> - Nhược: phụ thuộc **đồng bộ đồng hồ (NTP)**, có thể **mất ghi đồng thời** một cách âm thầm.
> - Cần compare-and-set thì dùng **lightweight transaction** (`IF NOT EXISTS`, `IF col = ...`), chạy **Paxos** (chậm hơn nhiều).
>
> **Tunable consistency** (xem [bài 31](31-nosql-design-objectives-tradeoffs.md), [bài 33](33-dynamodb-architecture.md)):
> - Mỗi request chọn mức `ONE`, `QUORUM`, `LOCAL_QUORUM`, `EACH_QUORUM`, `ALL`.
> - Với replication factor N, **R + W > N** (vd QUORUM/QUORUM) cho đọc thấy ghi mới nhất.
> - Đi kèm **hinted handoff**, **read repair**, **anti-entropy repair** (Merkle tree, chạy `nodetool repair` định kỳ hoặc incremental repair).
>
> **Đường ghi chi tiết hơn:**
> - Client gửi tới bất kỳ node nào, node đó làm **coordinator**. Coordinator chuyển request tới **mọi replica** và chờ đủ số ack theo **consistency level**.
> - **Commit log dùng chung** cho mọi table trên một node. Mặc định `commitlog_sync: periodic` (fsync mỗi **10 giây**), nên ack có thể đến **trước khi fsync**. Độ bền thực tế dựa vào **replication**. Muốn chặt hơn thì dùng chế độ `batch` / `group`.
> - **Xóa cũng là ghi**: tạo **tombstone**, chỉ dọn sau `gc_grace_seconds` (mặc định 10 ngày) khi compaction. Xóa nhiều mà đọc qua nhiều tombstone sẽ chậm.
>
> **Đường đọc chính xác hơn:** SSTable **không được nạp nguyên vào bộ nhớ**. Đọc **gộp memtable + các SSTable liên quan**, theo thứ tự:
> 1. **Bloom filter**: loại SSTable chắc chắn không chứa key.
> 2. **Key cache / partition index**: tìm vị trí trên đĩa.
> 3. Đọc **block** (nhờ OS page cache).
> 4. Hợp nhất các phiên bản theo **timestamp**.
>
> **Compaction** (STCS, LCS, TWCS cho time-series, UCS từ 5.0) gộp SSTable để đọc nhanh. Đây là cấu trúc **LSM-tree**: **ghi rẻ, đọc và compaction tốn hơn**.
>
> **Các lựa chọn tương thích Cassandra hiện nay:**
> - **ScyllaDB**: viết lại bằng C++, cùng giao thức CQL.
> - **Amazon Keyspaces**: serverless trên AWS.
> - **Azure Managed Instance for Apache Cassandra** / **Cosmos DB for Apache Cassandra**.
> - **DataStax Astra DB**: DataStax được **IBM** mua lại năm 2025.

---

## 💡 Ý chính

> - **Cassandra**: mã nguồn mở, ra đời **sau DynamoDB và Bigtable**, là **sự kết hợp của cả hai**.
> - **Mô hình dữ liệu column family**:
>   - **Cả bảng là một column family**.
>   - **Primary key = partition key + sort key** (giống DynamoDB).
>   - Có **các cột riêng biệt**, **không phải value hộp đen** như DynamoDB.
>   - Về logic **giống bảng RDBMS**.
> - **Lưu trữ giống Bigtable**: mỗi **cột có giá trị** thành **một row** (1001/L có name, quantity → 2 row; 1002/M có name, quantity, discount → 3 row). Vì vậy lưu được **dữ liệu thưa**, **hàng triệu cột**.
> - **Partition theo hash** (giống DynamoDB): các partition rơi vào **node khác nhau**, **không sắp xếp giữa các partition**. **Chỉ sắp xếp trong partition** theo sort key (khác Bigtable sắp xếp toàn bảng).
> - Về kỹ thuật **gần column family hơn**: dữ liệu có cấu trúc, biết tên và giá trị cột, hàng triệu cột. **Bigtable là hệ đầu tiên** có column family; Cassandra **lấy phần lớn** từ Bigtable, **thêm partition/sort key** từ DynamoDB.
> - **Cluster mượn hoàn toàn từ DynamoDB**:
>   - **peer-to-peer**, **không master**, **phi tập trung**, mỗi node giữ **một tập key**;
>   - **sẵn sàng cao kể cả khi network partition**;
>   - **nhiều master** nên **có thể xung đột ghi** trên các replica, xử lý **giống DynamoDB** theo bài giảng (thực tế là **LWW theo timestamp**).
> - **Đường ghi (mượn từ Bigtable)**:
>   1. Ghi **commit log** (append, **I/O tuần tự**).
>   2. Ghi **memtable** (bộ nhớ).
>   3. **Ack** client.
>
>   Ghi **cực nhanh**. **Memtable đầy** thì **flush thành SSTable**. Thuật ngữ **memtable/SSTable** **đến từ Bigtable**.
> - **Reliability**: node chết tạm thì **dựng lại memtable** từ SSTable + commit log. Node chết hẳn thì dùng **replica** trên các node khác.
> - **Đường đọc**: có trong **memtable** thì đọc từ **bộ nhớ**, không thì **nạp SSTable**. Đọc nhanh nhưng **đôi khi chậm** khi chưa cache. **Ghi luôn trên bộ nhớ**, nên **thông lượng ghi rất cao**: điểm đặc biệt của Cassandra và Bigtable.

---

### Ghi chú sửa lỗi bản dịch / transcript

> Transcript lần này là **bản dịch máy sang tiếng Việt**, nhiều thuật ngữ bị dịch sai.

| Bản dịch | Sửa thành | Ghi chú |
|---|---|---|
| "**họ cột**" (xuyên suốt) | **column family** | Dịch máy thuật ngữ; giữ nguyên tiếng Anh cho rõ |
| "**khóa phân vùng / khóa sắp xếp**" | **partition key / sort key** (Cassandra gọi là **clustering key**) | Thuật ngữ |
| "nơi chúng ta có ID sản phẩm, **nó có kích thước**" | có **Product ID** và **Size** | "Size" là tên cột, không phải "nó có kích thước" |
| "**rất giống dữ liệu lớn** ở đây" / "**giống như dữ liệu lớn, Bigtable**" | rất giống **Bigtable** | Dịch máy hiểu "Bigtable" thành "big data" |
| "**rất giống với DPM của chúng ta**" | rất giống **RDBMS** | Nghe nhầm |
| "quyết định **vai trò** cụ thể sẽ nằm ở phân vùng nào" / "tất cả các **vai trò** đều được sắp xếp" | **row** cụ thể / tất cả các **row** | Nghe nhầm "row" thành "role" |
| "gọi là **cơ sở dữ liệu ít cột**" | gọi là **cơ sở dữ liệu column family** (wide-column) | Dịch sai |
| "tên và số lượng thực chất là một phần của **giá trị cột**, chứ không phải là **tên cột**" | name và quantity trở thành **dữ liệu nằm trong row**, không còn là **tiêu đề cột** | Diễn giải cho rõ ý |
| "**ba cột điểm được chuyển đổi** thành ba hàng" | **ba cột đó được chuyển** thành ba row | Nghe nhầm |
| "Trong Bigtable, chúng ta thấy rằng tất cả các vai trò đều được sắp xếp theo thứ tự **trong Cassandra, việc sắp xếp**…" | Trong Bigtable mọi row đều được sắp xếp; **còn trong Cassandra**, việc sắp xếp chỉ giới hạn trong một partition | Thiếu dấu câu nên hai ý dính vào nhau |
| "**phân vùng đó, phân vùng đó**, thứ tự sắp xếp" | trong partition đó, thứ tự do sort key quyết định | Lặp |
| "Vậy thì Bigtable chính là **chương trình** đầu tiên" | Bigtable là **hệ thống** đầu tiên | Dịch máy |
| "có thể mở rộng theo chiều ngang, **được nhóm lại**" / "**chức năng nhóm** được mượn" | **chạy theo cluster** / **phần cluster** (clustering) được mượn | Dịch máy "clustered" thành "nhóm" |
| "Mỗi nút chịu trách nhiệm cho **một tập hợp các nút** nhất định" | Mỗi node chịu trách nhiệm **một tập key** (một dải key) | Nói/dịch nhầm |
| "vì có **nhiều bậc thầy** trong Cassandra" | vì có **nhiều master** (multi-master) | Dịch máy "master" thành "bậc thầy" |
| "ghi vào **các nốt sao chép**" | ghi vào **các node bản sao** (replica node) | Nghe/dịch nhầm |
| "**bảng mem**" / "**bảng SS**" | **memtable** / **SSTable** | Dịch máy tên riêng |
| "**io** tuần tự" | **I/O** tuần tự | Viết đúng |
| "**khi có nhiều lệnh ghi được mở** và thiếu bộ nhớ" | khi **có nhiều lệnh ghi đến** và thiếu bộ nhớ | Dịch máy |
| "Bây giờ **nếu hoạt động đọc** cũng hoạt động giống như Bigtable **vì nếu các khóa cần đọc**" | **Hoạt động đọc** cũng giống Bigtable: **nếu** key cần đọc… | Thừa từ |
| "Đó là kiến trúc của **Cassandra Tables**" | kiến trúc của **Cassandra** | Có thể nghe nhầm |
| "Chúng tôi đã chạm vào đĩa…" / "Chúng ta…" | (thống nhất "ta") | Dịch máy lẫn ngôi |
| "nếu bạn nhận thấy các số này không chính xác trong video này, tôi sẽ sửa lại" | (giữ nguyên ý) | Giảng viên lưu ý về số bước trong hình |
