# Bài 47: Kiến trúc Elasticsearch: sharding, replica, search phân tán và cách tổ chức index

> Đã biết Elasticsearch là **mô hình dữ liệu hướng document**, **lưu JSON document** và **tìm kiếm** được trên chúng ([bài 46](46-elasticsearch-full-text-search.md)). Bài này xem **tính chất còn lại**: Elasticsearch **mở rộng ngang**, nhờ đó **lưu được hàng petabyte dữ liệu**. Bài cũng xem **cách tổ chức index** khiến **thêm document rất nhanh**.

---

## 1. Lưu petabyte, nhưng mỗi lần chỉ TÌM một phần nhỏ

```
   TOÀN BỘ DỮ LIỆU TRONG ELASTICSEARCH: có thể tới PETABYTE
   ████████████████████████████████████████████████████████████
                         ▲
                 KẾT QUẢ MỖI LẦN TÌM: một phần RẤT NHỎ  ──► ✓ hợp Elasticsearch

   KẾT QUẢ ≈ cỡ toàn bộ dữ liệu  ──► ✗ KHÔNG hợp Elasticsearch (→ Hadoop)
```

- **Tổng dữ liệu** duy trì trên Elasticsearch **có thể tới petabyte**.
- Nhưng **không có nghĩa** là **dữ liệu ta tìm** **tại một thời điểm** **lớn tới mức đó**. Thực tế, dữ liệu được tìm **rất nhỏ**, chỉ **một phần nhỏ** của tổng.
- Nếu nó **tương đương kích thước tổng thể**, thì Elasticsearch **không phải use case tốt** cho **kiểu truy cập đó**.
- → **Tìm một lượng nhỏ dữ liệu** thì dùng Elasticsearch. Còn **bản thân tập dữ liệu** có thể **cực kỳ lớn**, tới **petabyte**.

---

## 2. Sharding + replica: mở rộng ngang và sẵn sàng cao

- **Lưu được petabyte** là vì **phân vùng (partition)**, hay **shard**, dữ liệu trên Elasticsearch.

```
        NODE 1                    NODE 2                    NODE 3
   ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
   │ [P] Shard 1      │     │ [P] Shard 2      │     │ [P] Shard 3      │   P = primary shard
   │ [R] Shard 2      │     │ [R] Shard 3      │     │ [R] Shard 1      │   R = replica shard
   └──────────────────┘     └──────────────────┘     └──────────────────┘
              ▲                        ▲                        ▲
              └──────────── MASTER điều phối ───────────────────┘
                 • gán dữ liệu cho các shard
                 • node chết → chuyển shard sang máy khác
```

- Vd **index** (tức "database") được **shard thành ba shard**: **shard 1, shard 2, shard 3**, nằm trên **ba node khác nhau**. → Elasticsearch **mở rộng ngang**.
- Có thể giữ **replica shard** trên **mỗi node**, giữ **nhiều hơn một replica**, và giữ **nhiều shard trên một node**.
- Điểm chính: **trên cùng một node** có thể giữ **vài shard** **và** **vài replica shard**:

| Node | Primary shard | Replica shard |
|---|---|---|
| **Node 1** | Shard 1 | **Shard 2** |
| **Node 2** | Shard 2 | **Shard 3** |
| **Node 3** | Shard 3 | **Shard 1** |

- → Elasticsearch **không chỉ mở rộng ngang**, mà còn **sẵn sàng cao**:
  - shard **được replicate**,
  - **một shard** hay **một node chết** thì vẫn có **bản sao của shard đó** trên **các node khác**.

### Master

| Trách nhiệm của master | |
|---|---|
| **Gán dữ liệu** | **Gán dữ liệu khác nhau** cho **các shard khác nhau** |
| **Xử lý node chết** | **Chuyển shard** sang **máy khác** |

> Xem thêm: [Database partitioning](../scalability/19-database-partitioning.md), [Redundancy cho stateful component](../reliability/14-redundancy-stateful-components.md)

---

## 3. Sharding theo HASH của document ID

```
   Client ──PUT doc(id=42)──► BẤT KỲ node nào (coordinator)
                                 │ shard = hash(42) → Shard 2
                                 ▼
                         node giữ PRIMARY Shard 2 ──► ghi document
```

- **Cơ sở để shard** dữ liệu trên Elasticsearch là **document ID**.
- **Đưa document vào**, Elasticsearch **tính hash** từ **document ID**, và dùng hash đó để **xác định shard (và node)** đích. Request **được chuyển tới shard đó**.

> Xem thêm: [Range vs hash partitioning](../scalability/20-range-vs-hash-partitioning.md), [Định tuyến request trong DB đã partition](../scalability/21-partitioned-db-request-routing.md)

---

## 4. PUT / GET / DELETE: đi tới MỘT shard

| Request | Đi tới đâu | Ghi chú |
|---|---|---|
| **PUT** (thêm / ghi) | **Luôn tới primary shard** | Client **kết nối node bất kỳ**; node đó **tính hash document ID** rồi **chuyển request** tới **node giữ primary shard** của document ID đó, và document **được chèn ở đó** |
| **DELETE** | **Luôn tới primary shard** | **Giống PUT** |
| **GET** (đọc theo ID) | **Một shard**, nhưng **không nhất thiết primary**: **bất kỳ shard nào** (primary hoặc **replica**) chứa document | **Cân bằng tải đọc** qua nhiều shard. **Sẵn sàng cao** vì có **nhiều bản sao** |

- → **PUT và GET** đều **chỉ tới một shard**. **PUT** (và **DELETE**) **luôn tới primary**. **GET** **có thể tới bất kỳ replica nào**.

---

## 5. SEARCH: phân tán tới MỌI shard, chạy song song

```
                         Client ──search "exception"──► Node bất kỳ = COORDINATOR
                                                              │ forward SONG SONG
                          ┌───────────────────────────────────┼───────────────────────────────┐
                          ▼                                   ▼                               ▼
                   Node 1: tìm trong                   Node 2: tìm trong               Node 3: tìm trong
                   inverted index (độc lập)            inverted index (độc lập)        inverted index (độc lập)
                          └───────────────── kết quả ─────────┼───────────────────────────────┘
                                                              ▼
                                              COORDINATOR TỔNG HỢP ──► Client
```

- **Search** **khác** PUT và GET: khi **tìm một chuỗi**, nó **có thể nằm trong bất kỳ document nào**.
- → Phải **tìm trên mọi document, trên mọi node**.
  - Vd search trên **một index** (tức một "database"): **index đó nằm trên node nào** thì ta **search trên tất cả các node đó** để **thỏa tiêu chí tìm kiếm**.

### Luồng

1. Client **kết nối node bất kỳ**.
2. Node đó **chuyển request** tới **mọi node khác** có thể chứa document.
3. **Tất cả các node**, **song song và độc lập**, **thực thi search**: **tra inverted index**, lấy kết quả.
4. Kết quả **trả về coordinator**.
5. **Coordinator tổng hợp kết quả** và **trả cho client**.

### Kết quả

| | Vì sao |
|---|---|
| **Độ trễ thấp** | Request **được phân tán**, chạy **song song** |
| **Thông lượng cao** | Search request **được phân tán** |

- → Trên Elasticsearch, ta search với **độ trễ rất thấp** và **thông lượng rất cao**.

---

## 6. Cách tổ chức index: dựa trên MERGE SORT

### Index KHÔNG được cập nhật với mỗi insert / update

- **Index của Elasticsearch** **dựa trên merge sort**.
- **Điều quan trọng**: index **không được cập nhật** với **mỗi lần update hay insert**.
- Khi dùng Elasticsearch, ta **tiếp tục PUT document mới**, **thậm chí update document**, nhưng **PUT và update** **không cập nhật index (cũ)**.

### Thực ra không có "update"

- Nhắc riêng **update** vì **trong Elasticsearch thực sự không có khái niệm update**:
  - update một document thực chất là **vô hiệu hóa (disable) document cũ**,
  - và **tạo document mới**.

### Index được dựng và gộp thế nào (ví dụ ngưỡng = 3)

```
   Thêm doc 1 → [i1]
   Thêm doc 2 → [i1] [i2]                (các inverted index RIÊNG RẼ, như một mảng)
   Thêm doc 3 → [i1] [i2] [i3]  ── đủ 3 ──► MERGE SORT ──► [ I(1-3) ]   (bỏ i1, i2, i3)

   Thêm doc 4,5,6 → [ I(1-3) ]  [i4] [i5] [i6] ── đủ 3 ──► [ I(1-3) ] [ I(4-6) ]
   Thêm doc 7,8,9 → [ I(1-3) ] [ I(4-6) ] [ I(7-9) ] ── tầng trên đủ 3 ──► [ I(1-9) ]  (index HỢP NHẤT)

   Thêm doc 10, 11 … → [ I(1-9) ] [ I(10-12) ] [i13] [i14]
                         ▲ RẤT LỚN   ▲ trung gian  ▲ nhỏ (document mới)

   SEARCH: duyệt LẦN LƯỢT mọi index trong danh sách (phần lớn dữ liệu nằm trong index LỚN NHẤT)
```

1. **Chèn một document mới** (giả sử là document duy nhất): Elasticsearch **tính inverted index chỉ cho document này**.
2. **Chèn thêm một document**: Elasticsearch **tính inverted index cho document đó**. Lúc này có **hai inverted index**, **vẫn tách riêng**.
3. **Chèn document thứ ba**: có **inverted index thứ ba**. Mọi inverted index **đều tách riêng**; có thể hình dung như **một mảng inverted index**, hiện có **ba** cái.
4. **Đạt kích thước ba** thì Elasticsearch (thực ra là **Lucene** bên dưới; đây **chính xác là việc Lucene làm**) **gộp ba index** thành **một index tầng cao hơn**, **bằng merge sort**, nên **khá nhanh**.
   - Gộp xong, **các index cũ bị loại bỏ**, vì đã **gộp vào một index**. Index mới này dùng để **tìm tới các document**.
5. **Thêm document tiếp**: mỗi document tạo **một index mới**. Đủ **ba index mới** thì chúng **gộp thành một index tầng cao hơn**.
6. Tiếp tục thêm: khi **chính tầng đó** có **ba index như vậy**, chúng **gộp thành một index hợp nhất**, và **các index kia bị loại bỏ**.
   - → Với **mọi document từ đầu tới đây**, ta có **một index hợp nhất**, là **index "sống" (live)** hiện tại; **không cần các index cũ nữa**.
7. Thêm document nữa thì lại tạo **index mới**; đủ ba thì **gộp** và **loại bỏ**…

### Danh sách index hiện tại

| Loại index | Mô tả |
|---|---|
| **Một index rất lớn** | Chứa **gần như toàn bộ** dữ liệu Elasticsearch |
| **Vài index trung gian** | |
| **Vài index rất nhỏ** | Cho **document mới tạo** |

- **Search** thì Elasticsearch **duyệt lần lượt** tất cả các index này. **Phần lớn dữ liệu** **nằm ở index lớn nhất**.
- **Có thêm index cỡ đó** thì **chúng lại được gộp** thành **index lớn hơn**. Quá trình **lặp đi lặp lại**.

### Merge chạy NỀN, định kỳ

- **Khi chèn document mới**, **cấu trúc index hiện có không bị thay đổi**: document mới được tạo thành **một index nhỏ**, **bên cạnh** các index lớn đang có.
- **Ở chế độ nền**, khi **mỗi tầng index đạt ngưỡng**, Elasticsearch **gộp**. Nó gộp **định kỳ**, gộp **index mới tạo** với **index cũ hơn**.

---

## 7. Chi phí: thêm RẺ, update/delete ĐẮT HƠN

| Thao tác | Chi phí | Vì sao |
|---|---|---|
| **Thêm document mới** | **Cực kỳ nhanh**, **không hề đắt** | **Không đụng index cũ**. Chỉ **thêm document** + **tạo inverted index cho riêng document đó**, rồi **thêm vào danh sách index**. **Không dẫn tới cập nhật index** |
| **Xóa document** | | **Không sửa index**: record đó **bị gỡ (disable)** |
| **Update document** | **Đắt hơn tương đối** (không quá đắt, nhưng **không tầm thường**) | Phải **tìm** → **disable** bản cũ → **thêm document mới** |

---

## 8. Index trên mọi node, trong BỘ NHỚ, kèm write-ahead log

```
   Mỗi node:
   ┌───────────────── BỘ NHỚ ─────────────────┐
   │  danh sách index (lớn, trung gian, nhỏ)   │ ◄── truy cập + duy trì NHANH
   └───────────────┬──────────────────────────┘
                   │ thỉnh thoảng FLUSH (cho reliability)
                   ▼
   ┌────────── ĐĨA ──────────┐   ┌──────── WRITE-AHEAD LOG ────────┐
   │ thay đổi ĐÃ flush        │   │ thay đổi CHƯA flush              │
   └──────────────────────────┘   └──────────────────────────────────┘
   Node chết → khởi động lại → đọc phần đã flush từ đĩa + áp dụng lại WAL vào bộ nhớ
```

- **Cấu trúc này có trên mọi node**. Khi search, **mọi node** dùng cấu trúc này để **tìm dữ liệu**.
- Index **riêng cho từng node** và **được duy trì trong bộ nhớ** → **truy cập và duy trì index khá nhanh**.
- **Thỉnh thoảng** index được **flush xuống đĩa** **vì reliability**:
  - node chết thì có thể **khởi động lại** và **đọc các thay đổi đã lưu trên đĩa**,
  - **các thay đổi chưa flush** nằm trong **file write-ahead log**, và **được áp dụng lại** vào **bộ nhớ**.
- → Đó là cách Elasticsearch **search rất nhanh** và **duy trì index nhanh** trong khi **record mới liên tục được chèn**.

> So sánh: cùng ý tưởng **ghi WAL + giữ trong bộ nhớ + gộp nền** với [Bigtable](35-google-bigtable-architecture.md) và [Cassandra](37-cassandra.md).

---

## 9. Dùng Elasticsearch cho gì?

- **Tìm kiếm record**, và trên kết quả có thể **lọc (filter)**, **tổng hợp (aggregate)**, **nhóm (group)**.
- → **Công cụ tuyệt vời** **cả cho reporting**, vì **tìm nhanh**, và trên kết quả search có thể làm các thao tác như **group by**, **filter**, **aggregate**, **những thao tác hay làm với SQL**.

### Điều cần nhớ

| | |
|---|---|
| **Tìm TRÊN** lượng dữ liệu khổng lồ | ✓ |
| **Kết quả** kỳ vọng **không lớn** | ✓ Elasticsearch |
| **Kết quả** kỳ vọng **rất lớn** | ✗ Có lẽ **không hợp** Elasticsearch → **Hadoop**, vì Hadoop **xử lý được tập kết quả lớn** |

- Tiếp theo: **Hadoop làm gì**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Công thức routing:**
>
> ```
> shard = hash(_routing) % number_of_primary_shards      (_routing mặc định = _id, hash Murmur3)
> ```
>
> - Hash ra **shard**, rồi **cluster state** cho biết shard đó nằm ở node nào.
> - Vì phép `%`, **số primary shard cố định khi tạo index**. Muốn đổi phải dùng **split / shrink** hoặc **reindex**. **Số replica** thì đổi lúc nào cũng được.
> - Có thể đặt **custom routing** (vd theo `user_id`) để mọi document của một user nằm chung shard; search chỉ cần hỏi một shard.
> - **Primary và replica của cùng shard không bao giờ ở cùng node**.
> - Mặc định từ 7.0 là **1 primary shard, 1 replica** (trước đó là 5 shard).
>
> **Master node:**
> - Master quản lý **cluster state** (mapping, vị trí shard), tạo/xóa index, cấp phát lại shard. Nó **không xử lý request dữ liệu**.
> - Production nên có **3 node master-eligible** (dedicated) để bầu master theo **quorum**, tránh **split-brain**.
> - Từ **7.0** có cơ chế cluster coordination mới, không phải cấu hình `minimum_master_nodes` bằng tay.
>
> **Đường ghi chính xác hơn:** primary index document trước, rồi **chuyển song song tới các replica in-sync**. Chỉ ack client khi **mọi replica in-sync** đã ghi. Replication trong Elasticsearch gần **đồng bộ**, không phải bất đồng bộ.
>
> **GET vs search:**
> - **GET theo ID là real-time**: thấy document ngay cả khi chưa refresh.
> - **Search là near real-time**: chỉ thấy sau **refresh**, mặc định 1 giây.
>
> **Search hai pha (query then fetch):**
> 1. **Query phase**: mỗi shard trả **top N (doc ID + score)**.
> 2. Coordinator **gộp và xếp hạng**.
> 3. **Fetch phase**: chỉ lấy `_source` của các document thắng.
>
> Vì vậy **phân trang sâu** rất đắt: `from + size` mặc định giới hạn **10.000**. Phân trang sâu dùng `search_after` + **PIT**. Đây cũng là lý do "kết quả lớn thì không hợp Elasticsearch". Elasticsearch còn có **adaptive replica selection** để chọn bản sao nhanh nhất.
>
> **"Index nhỏ / trung gian / lớn" = segment của Lucene:**
> - Thực tế **segment được tạo theo mỗi refresh** (gồm nhiều document), không phải theo từng document.
> - Lucene gộp bằng **TieredMergePolicy**: chọn các segment cỡ tương đương để gộp. "Đủ 3 thì gộp" là con số minh họa.
> - Xóa và update **đánh dấu document đã xóa** (bitmap `.liv`); **chỉ khi merge** mới dọn hẳn.
> - Index chỉ đọc (log cũ) có thể **force merge** về một segment để tìm nhanh hơn.
> - Đây chính là cấu trúc **LSM-like**, giống Bigtable/Cassandra.
>
> **"Index trong bộ nhớ" chính xác hơn:**
> 1. Document mới vào **indexing buffer** (heap).
> 2. **Refresh** tạo segment trong **filesystem cache** (chưa fsync).
> 3. **Flush** = **Lucene commit** (fsync segment xuống đĩa) + **cắt bớt translog**.
>
> **Translog** (write-ahead log của Elasticsearch) mặc định **fsync theo từng request** (`index.translog.durability: request`), nên **không mất document đã ack**. Segment nằm trên đĩa và được đọc qua **OS page cache / mmap**. Vì vậy khuyến nghị **heap ≤ ~50% RAM** (và dưới ~31 GB), phần còn lại để cho filesystem cache.
>
> **Vận hành cho log:**
> - Shard nên **khoảng 10–50 GB**. **Quá nhiều shard nhỏ** làm master và heap quá tải.
> - Dùng **data stream + rollover + ILM** (hot → warm → cold → frozen → delete) để quản lý vòng đời log theo thời gian.
> - **Replica không phải backup**: xóa nhầm index thì replica cũng mất. Cần **snapshot** ra S3 / GCS.
> - **Bật security** (mặc định bật từ 8.0). Rất nhiều sự cố lộ dữ liệu đến từ cụm Elasticsearch mở ra Internet không có xác thực.
>
> **Aggregation:** `terms` (≈ GROUP BY), `date_histogram`, `avg/sum/percentiles`… chạy trên **doc values** (lưu theo cột). Kết quả là **xấp xỉ** với một số loại (vd `terms` trên nhiều shard, `cardinality` dùng HyperLogLog++). Nay có thể viết bằng **ES|QL** hoặc **SQL** (`_sql` API). Kibana dựng dashboard trên đó.

---

## 💡 Ý chính

> - **Mở rộng ngang** nên lưu được **petabyte**. Nhưng mỗi lần **chỉ tìm một phần nhỏ**; kết quả **cỡ toàn bộ dữ liệu** thì **không hợp Elasticsearch**.
> - **Sharding**: index chia thành **shard** trên nhiều node. Mỗi node giữ **vài primary** và **vài replica** của shard khác, vd N1: P1 + R2, N2: P2 + R3, N3: P3 + R1. Nhờ đó vừa **mở rộng ngang** vừa **sẵn sàng cao**. **Master** gán dữ liệu cho shard và **chuyển shard** khi node chết.
> - **Shard theo hash(document ID)**:
>   - **PUT / DELETE** → client gọi **node bất kỳ**, node đó hash rồi chuyển tới **primary shard**;
>   - **GET** → **một shard bất kỳ** (primary **hoặc replica**), giúp **cân bằng tải đọc** và HA.
> - **Search** → coordinator gửi **song song tới mọi node** chứa index; mỗi node tra **inverted index độc lập**; coordinator **tổng hợp**. Kết quả là **độ trễ thấp, thông lượng cao**.
> - **Tổ chức index (Lucene)**:
>   - **không cập nhật index với mỗi insert**: mỗi document mới có **inverted index nhỏ riêng**;
>   - **đủ ngưỡng (vd 3)** thì **merge sort** thành index **tầng cao hơn**, **bỏ index cũ**;
>   - kết quả là **một index rất lớn + vài index trung gian + vài index nhỏ**; search **duyệt hết**; merge chạy **nền, định kỳ**.
> - **Không có update thật**: update = **disable bản cũ + thêm bản mới**. **Thêm document cực rẻ**; **update/delete đắt hơn** (tìm → disable → thêm).
> - Index **trên mọi node**, **trong bộ nhớ**, **thỉnh thoảng flush xuống đĩa**; thay đổi chưa flush nằm trong **write-ahead log** để **phục hồi**.
> - **Dùng cho**: search, **filter, aggregate, group by**, nên **reporting** tốt. **Tìm trên dữ liệu khổng lồ** với **kết quả nhỏ**. **Kết quả lớn → Hadoop** (bài sau).

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**the data that we, overall data that we can maintain**" | the overall data we can maintain | Nói vấp |
| "So wherever we want to search **small amount of data**" | search **a small amount of** data | Thiếu mạo từ |
| "**So our, let's say indexes sharded** into three shards" | Say our **index is sharded** into three shards | Nghe nhầm |
| "**because we can keep a replica shard on each node, I mean we can keep more than one replica**" | (diễn giải) we can keep replica shards on each node, more than one replica, and multiple shards per node | Nói vấp |
| "**are primary shard** on their respective nodes" | are **primary shards** | Số nhiều |
| "**So that way, the databases, Elasticsearch databases not only horizontally scalable**" | That way, **Elasticsearch is not only** horizontally scalable | Thiếu động từ |
| "**then we have the copy of those shards**" | then we have **copies** of those shards | Mạo từ, số nhiều |
| "compute hash using the document ID **of our database**" | the ID **of our document** | Nói nhầm |
| "it'll arrive at a particular **node ID**" | arrive at a particular **shard** (and thus node) | Không chính xác: hash xác định **shard** |
| "**Support and Get requests**, they go to only one shard" | **So Put and Get requests** go to only one shard | Nghe nhầm "So Put" thành "Support" |
| "**So we need to search, for that, we need to search on for all documents** on all nodes" | We need to search all documents on all nodes | Nói vấp |
| "**So wherever, on whichever node that particular index is located, that database is located**" | On whichever nodes that index (database) is located | Lặp |
| "you can continue to **update new documents, not update, you can continue to put** new documents" | you can continue to **put** new documents | Giảng viên tự sửa |
| "**once it reaches to a size of three**" | once it **reaches** a size of three | Thừa giới từ |
| "**So these three inverted index** will be merged" | these three inverted **indexes** | Số nhiều |
| "merged into **a higher level indexes**" | into **a higher-level index** | Số ít/nhiều |
| "As we add more **document**" | more **documents** | Số nhiều |
| "**If we add any more index, let's say, anymore document**" | If we add any more **documents** | Giảng viên tự sửa |
| "**So, the white indexes** that we see right now, they are the current indexes" | The indexes **shown in white** are the current ones | Ám chỉ màu trên slide |
| "**there are few intermediate indexes and few very lower level of indexes**" | there are **a few** intermediate indexes and **a few** low-level ones | Thiếu mạo từ (nghĩa khác) |
| "**It does not result into** update of indexes" | It does not **result in** updating the indexes | Giới từ |
| "**But it is not a trivial operation.**" | (đặt trong ngữ cảnh) Update is relatively expensive; **it isn't trivial** | Câu đứng sai chỗ |
| "**list of the, list of indexes**" | the list of indexes | Lặp |
| "**So the excess of index**" | So **access to the index** | Nghe nhầm "access" thành "excess" |
| "**they are there in a right ahead log file**" | they are in a **write-ahead log** (translog) | Nghe nhầm |
| "**like "group by filter", "aggregate"**" | like **group by, filter, aggregate** | Thiếu dấu phẩy, gộp sai |
| "**all those kind of operations**" | all those **kinds of** operations | Số nhiều |
| "**because Hadoop can deal with large amount of result set**" | because Hadoop can deal with **large result sets** | Diễn đạt |
