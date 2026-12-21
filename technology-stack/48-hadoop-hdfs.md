# Bài 48: Hadoop HDFS: hệ thống file phân tán

> Lựa chọn lưu trữ thứ hai cho tầng analytics (sau [Elasticsearch](46-elasticsearch-full-text-search.md)) là **Hadoop Distributed File System**, gọi tắt là **Hadoop HDFS**. Ta muốn **lưu log file vào HDFS** vì **lưu được file nguyên trạng**, và **lý do lớn hơn** là **xử lý được lượng dữ liệu lớn**.

---

## 1. Vì sao cần Hadoop khi đã có Elasticsearch?

| | Elasticsearch ([bài 47](47-elasticsearch-architecture.md)) | Hadoop HDFS |
|---|---|---|
| **Lưu dữ liệu lớn** | ✓ | ✓ |
| **Xử lý dữ liệu lớn** | ✗ Chỉ **tìm các mẩu nhỏ**; **kết quả phải nhỏ**, lớn thì **không xử lý được** | ✓ |
| **Use case** | **Search** | **Xử lý (processing)** |
| **Cách đọc** | Dùng **index**, **lấy chọn lọc** một số dữ liệu | **Đọc toàn bộ** dữ liệu (hoặc **phần lớn**) trong storage |

- Khi **không phải use case search** mà là **use case xử lý dữ liệu**: vd muốn **xử lý toàn bộ dữ liệu** trong storage, có thể **cỡ petabyte**. **Làm sao xử lý?**
- Lúc này phải **thực sự đọc một lượng dữ liệu khổng lồ**. **Không phải** dùng index để **lấy chọn lọc** một ít dữ liệu, mà là **xử lý toàn bộ** dữ liệu, **nếu không toàn bộ thì cũng phần lớn**.
- → **Đó là chỗ Hadoop xuất hiện**.

---

## 2. Hadoop về khái niệm: file storage PHÂN TÁN

- **Về khái niệm**, Hadoop là **công cụ rất đơn giản**: **một file storage**, công cụ **lưu file**.
- **Điều duy nhất** khiến Hadoop **đặc biệt**: nó là **file storage phân tán**, **không chỉ là file storage**.

### "Phân tán" nghĩa là gì?

```
   FILE 1 GB
   ┌────────────────────────────────────────────────────────────────────┐
   │ chunk 1 │ chunk 2 │ chunk 3 │ chunk 4 │ ... │ chunk 9 │ chunk 10   │  (mỗi chunk ~100 MB)
   └────┬─────────┬─────────┬─────────┬───────────────┬─────────┬───────┘
        ▼         ▼         ▼         ▼               ▼         ▼
     Node 1    Node 2    Node 3    Node 4    ...   Node 9    Node 10
        │         │         │         │               │         │
     đếm từ    đếm từ    đếm từ    đếm từ           đếm từ    đếm từ    ◄── SONG SONG
        └─────────┴─────────┴─────────┴───────┬───────┴─────────┘
                                              ▼
                                     NHANH HƠN ~10 LẦN
```

- **Một file** lưu trên Hadoop **bị chia thành các chunk** và **lưu trên nhiều node**.
- **Thay vì** file storage nằm trên **một node / một máy**, file storage nằm trên **nhiều máy**.

### Kích thước chunk

- Vd có **một file rất lớn**, **trên 100 MB**, có thể **cỡ GB**. Giả sử file **1 GB**:
  - file được **chia thành các chunk**, vd **64 MB**: đó là **chunk size** Hadoop dùng,
  - có thể **cấu hình** **64 MB** hay **128 MB**, mỗi mảnh sẽ là **64 MB hoặc 128 MB** theo cấu hình.
- Nếu chia mỗi mảnh **100 MB**, thì **1 GB** cho **10 mảnh (split)**. **Một file lớn** bị **chia thành 10 split** và **lưu trên nhiều node**.

### Vì sao lưu trên nhiều node? Đọc SONG SONG

- Khi đã **lưu trên nhiều node**, ta **đọc được tất cả các chunk song song**.
- Vd phải **xử lý một file lớn**: có thể chỉ là **tìm một chuỗi** trong file, hoặc **đếm tổng số từ** trong file, nghĩa là **phải xử lý toàn bộ file**.
- File **chia thành 10 chunk** nằm trên **10 máy khác nhau** thì có thể **đếm từ trong mỗi chunk song song**.
- → Tiến trình **nhanh hơn 10 lần**. Đó là **điểm đặc biệt** của Hadoop.

---

## 3. Tóm tắt đặc điểm HDFS

| Đặc điểm | Chi tiết |
|---|---|
| **Hệ thống file phân tán** | File **chia thành chunk**, **lưu trên nhiều node** |
| **Mở rộng ngang** | **Bao nhiêu node cũng được** |
| **Dữ liệu không cấu trúc** | Lưu **file dữ liệu không cấu trúc**. **Log file**, vốn là **dữ liệu không cấu trúc**, **lưu dễ dàng** |
| **Lưu nguyên trạng** | File lưu **đúng như nó là**, **dưới dạng file**. **Không cần biến đổi gì** |
| **Dung lượng** | **Petabyte**. Kích thước file lưu được **thực sự rất lớn** |
| **File nhỏ** | Hadoop **không phải lựa chọn đúng** |
| **File lớn** | **Lựa chọn đúng** cho file **thực sự lớn**, **trên 100 MB** |

---

## 4. Ghi file: chia chunk và replicate

```
                    (1) hỏi: ghi file ở đâu?
   ┌──────────┐ ─────────────────────────────► ┌──────────────────────────────────┐
   │  CLIENT  │ ◄───────────────────────────── │ MASTER NODE                      │
   │ (Hadoop  │  (2) danh sách DATA NODE        │ trong BỘ NHỚ:                    │
   │  client  │                                 │ • cấu trúc thư mục               │
   │  library)│                                 │ • file → các chunk → data node   │
   └────┬─────┘                                 └──────────────────────────────────┘
        │ (3) ghi TRỰC TIẾP với data node (không qua master nữa)
        │     client library CHIA file thành chunk
        ├───────── chunk 1 ─────────► DATA NODE 1 ──replicate──► DATA NODE 3
        ├───────── chunk 2 ─────────► DATA NODE 2 ──replicate──► DATA NODE 1
        │          ("mango, orange…")
        └───────── chunk 3 ─────────► DATA NODE 3 ──replicate──► DATA NODE 2
                   ("banana, pineapple…")

   Kết quả:
   DATA NODE 1: chunk 1, chunk 2(R)    DATA NODE 2: chunk 2, chunk 3(R)    DATA NODE 3: chunk 3, chunk 1(R)
```

### Bước 1–2: hỏi master node

- **Client** muốn **ghi file này** lên Hadoop.
- Client **liên hệ master node** bằng **Hadoop client library**.
- Master **cung cấp đủ thông tin** cho client library: file này **có thể được ghi ở đâu**, **trên những data node nào**.

### Bước 3: làm việc TRỰC TIẾP với data node

- **Sau đó**, client **không cần nói chuyện với master node** nữa. Client **làm việc trực tiếp với data node** để **ghi toàn bộ nội dung file**.
- → **Lượng tương tác** giữa client và master node **khá tối thiểu**; **phần lớn thời gian** client **làm việc trực tiếp với data node**.
- → **Toàn bộ hệ thống mở rộng được**: **master node không trở thành nút thắt cổ chai**.

### Master node giữ gì?

| Master node giữ (trong bộ nhớ) | |
|---|---|
| **Cấu trúc thư mục** | |
| **Ánh xạ** | **File nào** bị chia **thành bao nhiêu chunk**, và **các chunk đó nằm ở đâu**, **trên data node nào** |

- **Khi bắt đầu** **ghi hoặc đọc** từ data node, client **cần thông tin đó**, và **lấy nó từ master node**. Có thông tin rồi thì client **sẵn sàng ghi** lên **data node** của Hadoop.

### Chia chunk

- **Client library** **chia file** thành **các chunk nhỏ**:

| Chunk | Nội dung bắt đầu bằng | Ghi lên |
|---|---|---|
| **Chunk 1** | (phần đầu file) | **Data node 1** |
| **Chunk 2** | "mango, orange…" | **Data node 2** |
| **Chunk 3** | "banana, pineapple…" | **Data node 3** |

### Replicate

- **Trong lúc ghi các chunk**, **data node** **đồng thời chịu trách nhiệm replicate** chunk sang **data node khác**:

| Chunk | Bản chính | Bản sao (replica) |
|---|---|---|
| **Chunk 1** | Data node 1 | **Data node 3** |
| **Chunk 2** | Data node 2 | **Data node 1** |
| **Chunk 3** | Data node 3 | **Data node 2** |

- → File **không chỉ được chia thành nhiều chunk**, mà **còn được replicate**.

---

## 5. Độ tin cậy cao: lưu trữ lâu dài

- Vd **replication factor là 5**: **dù một node chết**, vẫn còn **bốn node** chứa dữ liệu.
- → Hadoop **lưu file với độ tin cậy rất cao**, và **ta kiểm soát được hệ số tin cậy** đó.
- → Dùng được làm **lưu trữ dài hạn**, **lưu trữ vĩnh viễn** cho file:
  - đưa **lượng dữ liệu khổng lồ** vào, **petabyte và hơn nữa**,
  - **lưu vĩnh viễn** trên Hadoop.
- → Hadoop **cũng dùng được làm kho lưu trữ dài hạn (long-term archive)**.

> Xem thêm: [Redundancy cho stateful component](../reliability/14-redundancy-stateful-components.md), [Replication](../scalability/07-replication.md)

---

## 6. Điểm đặc biệt thật sự: XỬ LÝ dữ liệu lớn bằng MapReduce

- Như đã nói, **điểm đặc biệt** của Hadoop **không chỉ là lưu trữ lớn**, mà là **xử lý được lượng dữ liệu lớn**, thông qua **MapReduce**.
- **Vì sao MapReduce xử lý được dữ liệu lớn?** Vì giờ ta **đọc song song** được: file lớn **chia thành hàng trăm chunk** thì **xử lý nhanh hơn hàng trăm lần**.
- Ở phần **MapReduce** sẽ thấy MapReduce **tận dụng điều đó** thế nào, và vì sao Hadoop là **lựa chọn đúng** để **lưu file vĩnh viễn** và **xử lý lượng dữ liệu lớn**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Thuật ngữ chuẩn:**
>
> | Bài giảng | HDFS |
> |---|---|
> | Master node | **NameNode** |
> | Data node | **DataNode** |
> | Chunk / split | **Block** (khi lưu); **input split** (khi xử lý MapReduce) |
> | Directory structure + mapping | **Namespace** (`fsimage` + **edit log**) |
>
> **Block size và replication mặc định:**
> - Block mặc định **64 MB ở Hadoop 1.x**, **128 MB từ Hadoop 2.x**. Thường đặt **128–256 MB**.
> - **Replication factor mặc định = 3**.
> - Con số "100 MB → 10 split" là để dễ tính. Chính xác: 1 GB = 1024 MB, chia 100 MB được **10 block đầy + 1 block 24 MB**. **Block cuối chỉ chiếm đúng dung lượng thật**, không bị đệm cho đủ.
>
> **Ai replicate thật sự: write pipeline.** Client ghi **từng packet** tới **DataNode 1**, DataNode 1 **chuyển tiếp** sang **DataNode 2**, DataNode 2 sang **DataNode 3**. Ack đi ngược lại theo pipeline. Client chỉ gửi **một bản** dữ liệu qua mạng. Đây là ý "data node chịu trách nhiệm replicate" của bài giảng.
>
> **Rack awareness** (với replication 3):
> - bản 1 trên **node local** của client (hoặc node ngẫu nhiên);
> - bản 2 trên node ở **rack khác**;
> - bản 3 trên **node khác cùng rack với bản 2**.
>
> Như vậy **chịu được mất cả một rack** mà vẫn tiết kiệm băng thông giữa các rack. DataNode gửi **heartbeat** (mặc định 3 giây) và **block report** về NameNode. DataNode chết thì NameNode **tự sao chép lại** các block thiếu cho đủ replication factor.
>
> **Đọc file:** client hỏi NameNode vị trí block, rồi đọc **trực tiếp** từ DataNode **gần nhất**. Kết hợp với **data locality** của MapReduce (**đưa tính toán tới chỗ dữ liệu**, không kéo dữ liệu đi), Hadoop xử lý được petabyte.
>
> **NameNode từng là single point of failure:**
> - Hadoop 1.x chỉ có Secondary NameNode, làm checkpoint chứ **không phải standby**.
> - Từ **Hadoop 2.x** có **HA**: Active + Standby NameNode, đồng bộ edit log qua **JournalNode** (quorum), tự failover bằng **ZooKeeper** (ZKFC).
> - Có **Federation** (nhiều NameNode chia namespace) khi một NameNode không đủ.
>
> **Vì sao file nhỏ là vấn đề ("small files problem"):** mỗi file/block tốn khoảng **150 byte heap trên NameNode**. Hàng trăm triệu file nhỏ sẽ làm **NameNode hết bộ nhớ**, và mỗi file nhỏ là một task MapReduce, tốn overhead. Cách xử lý: gộp file (**SequenceFile**, **HAR**), hoặc lưu dạng cột như **Parquet / ORC** với file lớn.
>
> **Write-once, read-many:** HDFS cho **ghi tuần tự và append**, **không sửa ngẫu nhiên** giữa file. Nó tối ưu **thông lượng**, không tối ưu **độ trễ**, nên không hợp làm storage cho ứng dụng tương tác.
>
> **Hadoop 3.x: erasure coding.** Có **erasure coding** (vd Reed-Solomon 6+3): chi phí lưu trữ **~1,5 lần** thay vì **3 lần** với replication, rất hợp cho dữ liệu lạnh / archive.
>
> **Hiện trạng:**
> - Trên **cloud**, HDFS phần lớn được thay bằng **object storage** (S3, GCS, ADLS) với độ bền "11 số 9", **tách compute khỏi storage** (EMR, Dataproc, Databricks đọc thẳng S3/GCS).
> - Kho lưu trữ dài hạn giá rẻ thường là **S3 Glacier / GCS Archive** ([bài 15](15-cloud-storage-static-data.md)).
> - On-prem vẫn dùng HDFS. Apache có thêm **Ozone**, một object store kế thừa HDFS và giải quyết bài toán file nhỏ.
> - HDFS chính là bản mã nguồn mở của **GFS** ([bài 35](35-google-bigtable-architecture.md)), và là tầng lưu trữ của **HBase** ([bài 36](36-hbase.md)).

---

## 💡 Ý chính

> - **Vì sao HDFS**: lưu **log file nguyên trạng**, và **quan trọng hơn** là **xử lý lượng dữ liệu lớn**. **Elasticsearch** lưu được nhiều nhưng **chỉ tìm mẩu nhỏ** (kết quả phải nhỏ). Use case **xử lý toàn bộ / phần lớn dữ liệu** (petabyte, không dùng index chọn lọc) cần **Hadoop**.
> - Hadoop về khái niệm **rất đơn giản**: **file storage**, nhưng **phân tán**. File **chia thành chunk** (**64 / 128 MB**, cấu hình được; vd 1 GB / 100 MB ≈ 10 split) và lưu **trên nhiều node**. Nhờ đó **đọc / xử lý song song**: 10 chunk trên 10 máy thì **nhanh ~10 lần** (vd đếm từ).
> - **Đặc điểm**:
>   - **mở rộng ngang**;
>   - lưu **dữ liệu không cấu trúc** (log) **nguyên dạng file**, **không biến đổi**;
>   - **petabyte**;
>   - hợp **file lớn (> 100 MB)**, **không hợp file nhỏ**.
> - **Ghi file**:
>   1. **Client library** hỏi **master node** ghi ở **data node nào**.
>   2. Sau đó **làm việc trực tiếp với data node**, nên **master không thành nút thắt**. Master giữ **cấu trúc thư mục + ánh xạ file → chunk → data node** **trong bộ nhớ**.
>   3. Client library **chia chunk** (chunk 1 → DN1, chunk 2 → DN2, chunk 3 → DN3).
>   4. **Data node replicate** chunk sang node khác (1 → DN3, 2 → DN1, 3 → DN2).
> - **Replication factor** (vd 5: chết một node vẫn còn 4 bản) cho **độ tin cậy rất cao, kiểm soát được**. Dùng được làm **lưu trữ dài hạn / vĩnh viễn / archive** cho **petabyte trở lên**.
> - **Điểm đặc biệt thật sự**: **xử lý dữ liệu lớn bằng MapReduce** nhờ **đọc song song** (hàng trăm chunk thì nhanh hàng trăm lần). Bài sau: MapReduce.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "which is also **called as** Hadoop HDFS" | also **called** Hadoop HDFS | "called as" là văn nói Ấn Độ |
| "**Elastic search**" / "**Elastic Search**" | **Elasticsearch** | Tên sản phẩm |
| "we can't process **large amount of data**" | **a large amount of** data / **large amounts of** data | Thiếu mạo từ |
| "**So we will first see what does it mean** that it is a distributed file storage" | We'll first see **what it means** | Câu hỏi gián tiếp |
| "**and possibly it the size is in GBs**" | and possibly **its size is in GBs** | Nói vấp |
| "chunks of let's say **64 MBs**" | chunks of, say, **64 MB** | Đơn vị không thêm "s" |
| "and we can configure it **64 MB 128 MB**" | we can configure it **to 64 MB or 128 MB** | Thiếu giới từ, liên từ |
| "**10 different machine**" | 10 different **machines** | Số nhiều |
| "**and that that could be just finding some string in in that file**" | that could be just finding some string in that file | Lặp |
| "**parallelly**" | **in parallel** | Văn nói Ấn Độ |
| "**That it is, it is a distributed file system.**" | It is a distributed file system | Lặp |
| "**So not, so we don't even need** to do any transformation" | We don't even need to do any transformation | Nói vấp |
| "**Hadoop is right choice**" | Hadoop is **the right** choice | Thiếu mạo từ |
| "**contacts master node**" | contacts **the master node** (the **NameNode**) | Thiếu mạo từ; thuật ngữ chuẩn |
| "this particular file can be **returned on**" | this file can be **written to** | Nghe nhầm "written" thành "returned" (giống bài 35) |
| "**So the amount of time that client or the amount of interaction**" | The amount of interaction a client has with the master | Nói vấp |
| "**break this down, break down this file into small, small chunks**" | break this file down into **small chunks** | Lặp; "small, small" là văn nói Ấn Độ |
| "**Our chunk number two is also replicated on data node one and our chunk number two on data node one.**" | Chunk 2 is also replicated on data node 1 | Lặp |
| "**if we had, if our replication factor is five**" | if our replication factor is five | Nói vấp |
| "**Specialty of Hadoop is that can, that it can process**" | **The specialty** of Hadoop is that it can process | Nói vấp, thiếu mạo từ |
| "**Map-Reduce**" | **MapReduce** | Tên chuẩn |
| "**Why Map-Reduce is able to** process" | **Why is MapReduce able to** process…? | Câu hỏi trực tiếp cần đảo ngữ |
