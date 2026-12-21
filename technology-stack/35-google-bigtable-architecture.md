# Bài 35: Kiến trúc Google Bigtable

> Sau [mô hình dữ liệu column family](34-google-bigtable-data-model.md), bài này đi vào **kiến trúc Bigtable**. Mục tiêu là trả lời:
> - **Bigtable mạnh ở đâu**?
> - **Dùng Bigtable ở đâu**, cho **loại dữ liệu nào**?
> - **Có thể kỳ vọng mức scalability và reliability nào** từ Bigtable?

---

## 1. Lý do đầu tiên để dùng Bigtable: schema

| Đặc điểm | Ý nghĩa |
|---|---|
| **Không có schema (schema-less)** | Như đã bàn ở [bài 31](31-nosql-design-objectives-tradeoffs.md) |
| **Dữ liệu có cấu trúc (structured)** | Dữ liệu **lưu được ở dạng bảng–cột**. Nhưng **"bảng–cột"** ở đây **không phải bảng kiểu RDBMS**, mà là **bảng kiểu column family** |
| **Lưu theo thứ tự sắp xếp** | **Mọi row** trong Bigtable được **sắp xếp** → **rất có lợi cho range query** |
| **Mọi cột đều được index** | Như đã thấy, **mỗi cột có một index key**. Muốn tới **một cột cụ thể**, **index của Bigtable dẫn thẳng tới cột đó** |

---

## 2. Tổng quan kiến trúc

```
                      ┌──────────────────────── CLIENT ──────────────────────────┐
                      │  cache TABLET METADATA (index dạng B-tree) trong bộ nhớ  │
                      └───────┬───────────────────────────────────────┬──────────┘
          (CHỈ 1 LẦN: lấy     │                                       │ đọc / ghi TRỰC TIẾP
           tablet metadata)   │                                       │
                              ▼                                       ▼
   ┌──────────────┐    ┌──────────────┐          ┌──────────────┬──────────────┬──────────────┐
   │ LOCK SERVER  │◄───│    MASTER    │─ gán ──► │TABLET SERVER │TABLET SERVER │TABLET SERVER │
   │  (Chubby)    │    │ - node còn   │  tablet  │ tablet trong │ tablet trong │ tablet trong │
   │ mỗi tablet   │    │   sống?      │          │ BỘ NHỚ       │ BỘ NHỚ       │ BỘ NHỚ       │
   │ server giữ   │◄───┤ - gán tablet │          │ (1 bản duy   │              │              │
   │ 1 LOCK       │ giữ lock (gửi message định kỳ)│  nhất)       │              │              │
   └──────────────┘    └──────────────┘          └──────┬───────┴──────┬───────┴──────┬───────┘
                                                        │ load SSTable / ghi log / flush
                                                        ▼              ▼              ▼
                                    ┌────────────────────────────────────────────────────────┐
                                    │      GOOGLE FILE SYSTEM (GFS): lưu trữ BỀN, TIN CẬY   │
                                    │  SSTable (file lớn) + WRITE-AHEAD LOG, REPLICATE trên  │
                                    │  nhiều node (petabyte / exabyte)                       │
                                    └────────────────────────────────────────────────────────┘
```

---

## 3. Tầng lưu trữ bên dưới: Google File System (GFS)

- Bigtable có **tầng lưu trữ bên dưới** là **Google File System (GFS)**, dùng cho **lưu trữ bền, tin cậy (reliable persistent storage)**.
- **GFS y hệt Hadoop**. Thực ra **Hadoop chính là bản hiện thực mã nguồn mở của GFS**.
- **Hadoop / GFS** lưu **file lớn**, và lưu **tin cậy**:
  - nó có thể **replicate các file** trên **nhiều node**,
  - **dù vài node chết**, **dữ liệu vẫn sẵn sàng**.
- → Tầng lưu trữ này **bền**, **tin cậy**, và **lưu được file lớn**.
- Đây là **một sản phẩm riêng**, nhưng **Bigtable được xây trên nó**.

> Xem thêm: [Redundancy cho stateful component](../reliability/14-redundancy-stateful-components.md)

---

## 4. Tầng tablet server: phục vụ dữ liệu TỪ BỘ NHỚ

### Vì sao không phục vụ thẳng từ GFS?

- Bigtable **lưu dữ liệu trên GFS** để **bền**, nhưng **không thể phục vụ dữ liệu từ GFS**:
  - GFS lưu **file lớn**, **rất lớn**,
  - nếu phải **đọc các file đó rồi lấy dữ liệu** thì **sẽ tốn thời gian**.

### Tablet server

- Bigtable có **thêm một tầng tablet server** (transcript ghi "unlimited layers").
- **Tablet server** giữ các **SSTable (Sorted String Table)**, tức **một file dữ liệu đã sắp xếp**, và **nạp nó vào bộ nhớ**.

### Đường ĐỌC

```
   Client ──đọc──► Tablet server
                    ├── tablet ĐÃ có trong bộ nhớ ──► phục vụ TỪ BỘ NHỚ (nhanh)
                    └── tablet CHƯA có trong bộ nhớ ──► nạp từ GFS trước ──► rồi phục vụ client
```

- **Mọi thao tác đọc** của client **tới tablet server**, nơi **dữ liệu đã có sẵn trong bộ nhớ**, nên **dữ liệu được phục vụ từ bộ nhớ**.
- **Nếu tablet chưa có trong bộ nhớ**, tablet **được nạp từ GFS trước**, **rồi mới phục vụ** client.
- **Sau một thời gian**, **rất nhiều dữ liệu đã nằm trên tablet server**, nên về cơ bản nó **hoạt động như một cache**.
- → Khi Bigtable **đã "warm up"**, thao tác đọc **trở nên rất nhanh**.

### Đường GHI

```
   Client ──ghi──► Tablet server
                    │ (1) ghi vào WRITE-AHEAD LOG trên GFS
                    │     • log lưu TIN CẬY trên GFS
                    │     • file handle LUÔN MỞ sẵn ở tablet server
                    │     • GHI TUẦN TỰ (sequential) → xong "trong chớp mắt"
                    │ (2) ghi nội dung vào BỘ NHỚ
                    ▼
                  trả kết quả cho client

   Độ trễ ghi ≈ độ trễ ghi write-ahead log (rất nhỏ)
```

1. **Bước đầu tiên**: mọi thay đổi **được ghi trước vào một log** (redo log).
   - File log này được **lưu tin cậy trên GFS**, và **handle của nó luôn mở** ở tablet server.
   - Ghi vào log **rất nhanh**: đó là **ghi tuần tự (sequential write)**, **xong ngay lập tức**.
2. **Sau đó**, nội dung của thao tác ghi **được ghi vào bộ nhớ**.

- → **Độ trễ của thao tác ghi** **gần như bằng độ trễ Bigtable ghi dữ liệu vào log**, tức **write-ahead log**.
- Độ trễ này **rất nhỏ**: **ghi tuần tự**, file **đã mở sẵn**, tablet server **ghi được khá nhanh** mà **không cần xử lý gì khác**.

### Kết quả

| Thao tác | Tốc độ |
|---|---|
| **Ghi** | **Đặc biệt nhanh**: **luôn diễn ra trên bộ nhớ** (sau khi ghi log tuần tự) |
| **Đọc** | **Rất nhanh**, nhưng **đôi khi chậm lại** khi **dữ liệu chưa có trong bộ nhớ** |

---

## 5. Ghi vào bộ nhớ, node chết thì sao? Reliability của đường ghi

### Câu hỏi logic

> Ghi **diễn ra trong bộ nhớ**, nếu **node đó chết** thì **dữ liệu đã ghi trong bộ nhớ** sẽ ra sao?

### Trả lời: nhờ write-ahead log trên GFS

```
   Tablet server A CHẾT
          │
          ▼
   Khởi động tablet server B
          │ (1) đọc TABLET GỐC từ GFS
          │ (2) đọc các THAY ĐỔI trong WRITE-AHEAD LOG (cũng trên GFS)
          │ (3) ÁP DỤNG thay đổi vào tablet trong bộ nhớ
          ▼
   Dữ liệu khôi phục đầy đủ, không mất ghi
```

- Chính vì lý do đó ta **ghi trước dữ liệu vào write-ahead log**, vốn **lưu tin cậy trên GFS**.
- Nếu **tablet server này hỏng** và phải **khởi động tablet server khác**, thì tablet server mới sẽ:
  - **đọc toàn bộ dữ liệu từ GFS**,
  - **đọc thêm các thay đổi** trong **file write-ahead log**,
  - **áp dụng chúng** vào **tablet nó đang giữ trong bộ nhớ**.
- → Đường ghi vừa **tin cậy** vừa **cực nhanh**.

### Khi bộ nhớ đầy: flush

- Nếu **quá nhiều dữ liệu được ghi vào bộ nhớ** của tablet server, một số **tablet không còn được dùng** sẽ **được flush ngược về tầng lưu trữ bền**.
- Nếu **node crash trước khi flush** một tablet, Bigtable **luôn dựng lại được tablet** bằng cách:
  - **nạp tablet gốc từ GFS**,
  - cộng các **lệnh ghi đã được log** trong **file write-ahead log**.

> Xem thêm: [Phục hồi database: hot standby](../reliability/28-database-recovery-hot-standby.md), [Cơ chế failover cho stateful component](../reliability/26-stateful-failover-mechanisms.md)

---

## 6. Dùng cho lượng GHI rất lớn

- Thao tác đọc và ghi **cực nhanh** trong Bigtable, **đặc biệt là ghi**.
- → Bigtable dùng được cho **lượng ghi dạng bảng rất lớn**.
  - Vd có **dữ liệu streaming** đổ vào Bigtable: **có thể ghi trực tiếp lên Bigtable**.
- Nhờ **tablet server in-memory**, đọc và ghi có **throughput rất cao** và **độ trễ rất thấp**.

---

## 7. Một bản trong bộ nhớ → KHÔNG xung đột ghi → NHẤT QUÁN MẠNH

```
                       TẦNG BỘ NHỚ                    TẦNG LƯU TRỮ BỀN (GFS)
   Tablet "com.a…com.h" ──► CHỈ 1 tablet server ──►  NHIỀU bản sao (replicated)
                            (1 bản duy nhất,
                             mọi ghi vào ĐÂY)

   So sánh:
   Cassandra / Dynamo (peer-to-peer, master-master): NHIỀU chỗ ghi ──► CÓ THỂ xung đột ghi
   Bigtable: mỗi tablet đúng 1 tablet server     ──► KHÔNG có xung đột ghi
```

- Có **một bản dữ liệu duy nhất** cho **đọc và ghi**: **chỉ một tablet server** chịu trách nhiệm **xử lý một phần dữ liệu cụ thể**.
- Ở **tầng lưu trữ bền**, dữ liệu được **lưu replicate**, **có nhiều bản sao**. Nhưng **trong bộ nhớ chỉ có một bản**.
- Khi cần ghi, **chỉ có một bản** nên **ghi diễn ra trên bản đó**. Dữ liệu ấy **sau đó được ghi ngược lại vào SSTable trên GFS**.
- → Vì **chỉ một bản trong bộ nhớ** nhận ghi, **không có khả năng xung đột ghi (write conflict)**.

### So với kiến trúc phi tập trung

- Ở **kiến trúc phi tập trung** như **Cassandra**, vốn **peer-to-peer** (xem [bài 33](33-dynamodb-architecture.md)):
  - **điển hình** cho hệ **peer-to-peer** hoặc **master-master**: **có thể xung đột ghi**,
  - vì **có nhiều nơi để ghi**.
- Với Bigtable, **một tablet** chỉ có **một tablet server** nên **không có nhiều nơi để ghi** → **không có xung đột ghi**.
- Đây là **điểm cộng lớn**, và cũng là lý do **dữ liệu luôn nhất quán mạnh (strongly consistent)** trong Bigtable.

---

## 8. Mở rộng theo chiều ngang (horizontally scalable)

| Tầng | Phân tán thế nào |
|---|---|
| **GFS** | Có thể có **bất kỳ số node** nào để **lưu bao nhiêu dữ liệu cũng được**, tới **petabyte / exabyte** |
| **Tải của client** | **Luôn được phân tán** lên **các tablet server** |
| **Tải của tablet server** | **Được phân tán** lên **các node GFS** |

- → Bigtable **hoàn toàn phân tán**, nên **mở rộng ngang được**, và **mở rộng cực lớn (immensely scalable)**.

> Xem thêm: [Vertical vs horizontal scaling](../scalability/02-vertical-vs-horizontal-scaling.md)

---

## 9. Client biết kết nối tới TABLET SERVER nào?

> Trong kiến trúc Bigtable, **điều duy nhất cần hiểu thêm**: **client biết kết nối tới tablet server nào** cho **một request đọc/ghi** cụ thể như thế nào?

- **Client KHÔNG BAO GIỜ kết nối tới master server hay lock server** cho **bất kỳ thao tác đọc/ghi nào**.
- Client **chỉ tương tác với lock server hoặc master server MỘT LẦN** để **lấy tablet metadata**:
  - về cơ bản đó là **index logic dạng B-tree**,
  - client **lưu nó trong bộ nhớ** sau khi lấy từ master server hoặc lock server,
  - nó **chỉ cho client biết tablet nào nằm trên server nào**.
- **Ví dụ**: với key **com.hotel**, client **tra index B-tree này** và **tìm ra tablet nào** chịu trách nhiệm **phục vụ dữ liệu** của **hotel.com**.

> Xem thêm: [Định tuyến request trong database đã partition](../scalability/21-partitioned-db-request-routing.md)

---

## 10. Vai trò của MASTER và LOCK SERVER

### Master

| Nhiệm vụ | Chi tiết |
|---|---|
| **Kiểm tra node còn sống** | Xem các **tablet server node** có **còn sống** không |
| **Gán tablet cho server** | **Mỗi tablet server phục vụ tablet nào** do **master quyết định** |
| **Gán lại khi node chết** | Nếu tablet server **không còn sống**, master **gán lại các tablet** của nó cho **tablet server khác** |

### Làm sao biết một node còn sống? Lock

```
   Tablet server ──(gửi message ĐỊNH KỲ để giữ lock)──► LOCK SERVER
                                                         │
   Master kiểm tra:                                      │
   • tablet server GIỮ được lock      → còn sống ✓       │
   • tablet server KHÔNG giữ được lock → coi là CHẾT ✗   │
     (KỂ CẢ khi master vẫn kết nối được tới nó!)
          │
          ▼
   Master "giết" tablet server đó ──► chuyển dữ liệu (tablet) sang tablet server khác
```

- **Mọi tablet server bắt buộc giữ một lock** trong **lock server**.
- Nếu **không giữ được lock**, nó **bị coi là đã chết**.
- **Kể cả khi master kết nối được** tới nó, nhưng tablet server nói **"tôi không còn giữ lock"**, master **vẫn coi nó là chết**. Master **giết tablet server đó** và **chuyển dữ liệu sang tablet server khác**.
- Vì vậy các tablet server **liên tục gửi message định kỳ** tới lock server để **giữ lock**.

> Xem thêm: [Giám sát nội bộ cluster](../reliability/22-internal-cluster-monitoring.md), [Phương pháp health check](../reliability/20-health-check-methods.md)

---

## 11. Tổng kết: điểm mạnh và nơi dùng Bigtable

### Điểm mạnh

| Điểm mạnh | Nhờ đâu |
|---|---|
| **Throughput đọc/ghi rất cao, độ trễ thấp** | **Tablet server in-memory** + **ghi tuần tự** vào write-ahead log |
| **Không có xung đột ghi** | **Một tablet ↔ một tablet server** (một bản trong bộ nhớ) |
| **Nhất quán mạnh** | Cùng lý do trên |
| **Mở rộng ngang, mở rộng cực lớn** | **GFS** + **tablet server** đều **phân tán** |

### Dùng cho

- Dữ liệu **có cấu trúc**, **schema-less**, **lưu theo thứ tự sắp xếp**.
- Thứ tự sắp xếp **đặc biệt có ích** khi cần **range query**.

### Range query: sorted (Bigtable) vs hash partition (DynamoDB)

```
   Muốn đọc dữ liệu của hotel.com, hotel1.com, hotel2.com

   BIGTABLE (sắp xếp theo row key):
   ┌──────────────── 1 tablet / 1 server ────────────────┐
   │ com.hotel │ com.hotel1 │ com.hotel2 │ ...            │  ◄── NẰM LIỀN NHAU → I/O TỐI THIỂU
   └─────────────────────────────────────────────────────┘

   DYNAMODB (hash partition):
   Node 1: com.hotel2 …     Node 2: com.hotel …     Node 3: com.hotel1 …
            ▲                        ▲                        ▲
            └─── RẢI RÁC KHẮP NƠI → lấy từ NHIỀU node → I/O TĂNG ───┘
```

- Vd muốn **tìm dữ liệu** cho **hotel.com** và **hotel1.com**. Các key lưu ở đây là **com.hotel**, **com.hotel1**, và thêm **com.hotel2**.
- **Toàn bộ dữ liệu này sẽ nằm liền nhau**.
- → **Lượng I/O** Bigtable phải làm để **lấy dữ liệu cho cả ba key** là **tối thiểu**.
- Nếu dữ liệu **rải rác khắp nơi**, như với **hash partition** trong **DynamoDB**, ta sẽ phải **lấy dữ liệu từ nhiều machine node khác nhau**, và **I/O có thể tăng**.
- → Ở Bigtable, **range query cực kỳ hiệu quả**.

> Xem thêm: [Range vs hash partitioning](../scalability/20-range-vs-hash-partitioning.md)

### Tiếp theo: Cassandra

- Giờ đã biết **Bigtable** và **DynamoDB**, ta có thể **dễ dàng hiểu Cassandra**, vì Cassandra **dựa trên Bigtable** (và DynamoDB, xem Bổ sung).

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Vài chỗ bài giảng đơn giản hóa, theo paper Bigtable (OSDI 2006):**
>
> | Bài giảng nói | Chính xác hơn |
> |---|---|
> | "Hadoop là bản mã nguồn mở của GFS" | **HDFS** (Hadoop Distributed File System) là bản mã nguồn mở của GFS. **Hadoop** là hệ sinh thái rộng hơn (HDFS + MapReduce + YARN…). Tương tự **HBase ↔ Bigtable**, **ZooKeeper ↔ Chubby** |
> | Tablet server "nạp cả tablet vào bộ nhớ", "hoạt động như cache" | Ghi mới nằm trong **memtable** (bộ nhớ). Dữ liệu cũ nằm trong **SSTable bất biến trên GFS**. Đọc = **gộp memtable + các SSTable** (có **block cache** và **Bloom filter** để giảm I/O đĩa). Không phải toàn bộ tablet nằm trong RAM |
> | "Flush các tablet không dùng" khi bộ nhớ đầy | **Minor compaction**: khi **memtable** đạt ngưỡng thì **đóng băng**, ghi thành **SSTable mới** trên GFS, và **cắt bớt commit log**. **Merging / major compaction** gộp nhiều SSTable, **dọn phiên bản cũ và dữ liệu đã xóa** ([bài 34](34-google-bigtable-data-model.md)) |
> | "Client lấy metadata một lần từ master hoặc lock server" | Client đọc **vị trí root tablet từ Chubby**, rồi đọc **METADATA tablet** do **tablet server** phục vụ (phân cấp 3 tầng). **Master hoàn toàn không nằm trên đường dữ liệu của client**. Cache phía client **có thể cũ** (tablet bị di chuyển); khi gọi sai, client **tra lại** |
> | Mỗi tablet có một write-ahead log | Trong paper, **mỗi tablet server có MỘT commit log chung** cho mọi tablet nó phục vụ (giảm số file, tối ưu ghi tuần tự). Khi phục hồi, log được **sắp xếp theo (table, row, sequence)** để các server mới chỉ đọc phần mình cần |
>
> **Cơ chế lock chi tiết hơn:**
> - Mỗi tablet server tạo **một file có khóa** trong thư mục *servers* của Chubby; giữ lock bằng **Chubby session** (keep-alive định kỳ).
> - Master hỏi định kỳ trạng thái từng tablet server. Nếu server **báo mất lock** hoặc **không liên lạc được**, master **thử tự lấy lock** file đó. Lấy được nghĩa là Chubby vẫn sống, server kia có vấn đề, nên master **xóa file** (server đó không bao giờ phục vụ lại) rồi **gán lại tablet**.
> - Bản thân **master cũng giữ master lock** trong Chubby. Nếu session của master hết hạn, **master tự kết thúc**, tránh có hai master.
> - Cơ chế "**mất lock = coi như chết, dù vẫn kết nối được**" là cách **fencing**. Nó chống **split-brain**: hai tablet server cùng phục vụ một tablet sẽ phá vỡ đảm bảo "một chỗ ghi".
>
> **Cái giá của nhất quán mạnh (CP trong CAP):** khi một tablet server chết, các tablet của nó **tạm không truy cập được** tới khi master gán lại và server mới replay log (thường vài giây tới vài chục giây). Đây là đánh đổi so với mô hình **leaderless luôn ghi được** của Dynamo/Cassandra ([bài 31](31-nosql-design-objectives-tradeoffs.md)). Lưu ý nhất quán mạnh và atomic chỉ ở **phạm vi một row**.
>
> **Cloud Bigtable hiện nay:**
> - GFS đã được thay bằng **Colossus**. **Node (tablet server) không chứa dữ liệu**; dữ liệu nằm trên Colossus. Vì vậy **thêm/bớt node** hay **rebalance** chỉ là **gán lại tablet** (đổi con trỏ), không phải copy dữ liệu. Scale nhanh, có **autoscaling**.
> - **Một cluster** thì **nhất quán mạnh**. Khi bật **replication nhiều cluster/region**, mặc định là **eventual consistency** giữa các cluster. Muốn read-your-writes thì dùng app profile **single-cluster routing**.
>
> **Range partition có mặt trái: hotspot.** Vì key được sắp xếp, nếu key **tăng dần** (timestamp, ID tuần tự), mọi ghi mới dồn vào **tablet cuối cùng** trên **một server**. Cần thiết kế row key (field promotion, salting, đảo thứ tự) như đã nói ở [bài 34](34-google-bigtable-data-model.md). Bigtable có **tự động split/merge tablet** theo kích thước và tải, nhưng không cứu được key tuần tự thuần túy.
>
> **Khi nào nên và không nên dùng Bigtable:**
> - **Nên:** time-series, IoT, dữ liệu tài chính, adtech, lịch sử sự kiện người dùng, feature store cho ML, nguồn/đích cho batch (MapReduce, Dataflow, Spark), dữ liệu lớn (Google gợi ý từ cỡ **TB trở lên**).
> - **Không nên:** cần **transaction nhiều row**, **join / SQL ad hoc** phức tạp (dùng Spanner, BigQuery, Cloud SQL), dữ liệu nhỏ.
>
> **Cassandra không "giống hệt Bigtable".** Cassandra kết hợp:
> - **mô hình phân tán của Dynamo**: leaderless, consistent hashing, gossip, hinted handoff, tunable consistency;
> - **mô hình lưu trữ của Bigtable**: column family, **commit log + memtable + SSTable + compaction** (LSM-tree).
>
> Vì vậy Cassandra **không có** "một chỗ ghi duy nhất" như Bigtable, và vẫn có thể có xung đột ghi. Cassandra giải xung đột bằng **last-write-wins theo timestamp**, không dùng vector clock.

---

## 💡 Ý chính

> - **Schema Bigtable**: **schema-less**, cho dữ liệu **có cấu trúc dạng column family** (không phải bảng RDBMS), **lưu sắp xếp** (lợi cho **range query**), **mọi cột đều được index** qua index key.
> - **GFS** là tầng lưu trữ **bền, tin cậy**, replicate file lớn trên nhiều node. Đây là sản phẩm riêng, Bigtable xây bên trên. (Bản mã nguồn mở là **HDFS** trong Hadoop.)
> - **Không phục vụ trực tiếp từ GFS** vì file quá lớn, đọc chậm. Thay vào đó, **tablet server** nạp **SSTable** vào **bộ nhớ** và phục vụ từ đó; nếu chưa có thì nạp từ GFS trước. Nó **như cache**, nên **đọc rất nhanh khi đã warm up**.
> - **Ghi**:
>   1. Ghi trước vào **write-ahead log** trên GFS (handle **luôn mở**, **ghi tuần tự**).
>   2. Rồi ghi vào **bộ nhớ**.
>
>   Độ trễ ghi **≈ độ trễ ghi log**, nên **ghi đặc biệt nhanh**. Đọc có thể chậm khi dữ liệu chưa trong bộ nhớ.
> - **Node chết**: server mới **nạp tablet gốc từ GFS** và **áp dụng write-ahead log**, nên không mất dữ liệu. Bộ nhớ đầy thì **flush** xuống GFS; crash trước khi flush vẫn **dựng lại được** từ GFS + log.
> - Phù hợp cho **lượng ghi rất lớn**, vd **dữ liệu streaming** ghi thẳng vào Bigtable.
> - **Một tablet ↔ một tablet server** (một bản trong bộ nhớ, nhiều bản trên GFS) → **không có xung đột ghi**, khác với Cassandra (peer-to-peer / master-master) → **nhất quán mạnh**.
> - **Mở rộng ngang cực lớn**: GFS bao nhiêu node cũng được (**PB/EB**); tải client chia trên tablet server, tải tablet server chia trên node GFS.
> - **Định tuyến**: client **không bao giờ** đi qua master/lock server khi đọc/ghi. Nó chỉ lấy **tablet metadata (index B-tree) một lần**, **cache trong bộ nhớ**, rồi tự tìm tablet server cho key (vd com.hotel).
> - **Master**: kiểm tra tablet server còn sống, **gán tablet**, **gán lại** khi node chết.
> - **Lock server**: mỗi tablet server **phải giữ lock** (gửi message định kỳ). **Mất lock = chết**, dù master vẫn kết nối được; master giết nó và chuyển tablet đi.
> - **Range query hiệu quả**: com.hotel, com.hotel1, com.hotel2 **nằm liền nhau**, nên I/O **tối thiểu**. Với **hash partition (DynamoDB)**, dữ liệu **rải nhiều node**, nên I/O tăng.
> - Biết Bigtable + DynamoDB thì **dễ hiểu Cassandra** (bài tiếp theo).

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "we can use it for storing **structure data**" | **structured data** | Sai dạng từ |
| "**So, if you want to go to a particular column, we can actually, Bigtable's indexes**" | If we want to go to a particular column, Bigtable's indexes can lead us directly to it | Nói vấp |
| "**This GFS is exactly like Hadoop**. In fact, **Hadoop pairs** open source implementation of GFS" | GFS is like **HDFS**. In fact, **Hadoop's HDFS is an** open-source implementation of GFS | Nghe nhầm "is an/HDFS" thành "pairs"; chính xác là HDFS (xem Bổ sung) |
| "**these files are stored on this because these are very huge files**" | these files are very large | Lặp, không rõ nghĩa |
| "what Bigtable has **has unlimited layers** of tablet servers" | what Bigtable has is **an intermediate layer** of tablet servers | Nghe nhầm (có thể là "an in-memory layer") |
| "**tablet serves** store these **single string sorted table**" | **tablet servers** store these **SSTables (Sorted String Tables)** | Nghe nhầm tên SSTable |
| "**it's stores that in it's memory**" | **it stores** that in **its** memory | Sai chính tả it's/its |
| "So, after a certain duration **lot of** data" | **a lot of** data | Thiếu mạo từ |
| "**it mostly, it basically, acts like a cache**" | it basically acts like a cache | Nói vấp |
| "**if a request come for** write operations" | if a request **comes** for a write operation | Sai chủ-vị |
| "anything that has to be **redone is first redone on a log**" | any change is first **written to a (redo) log** | Nghe nhầm / diễn đạt sai, ý là "ghi trước vào log" |
| "that log file is **reliably keep on** GFS and **it's handle**" | is reliably **kept** on GFS and **its** handle | Sai dạng động từ, its/it's |
| "the write operation **order of contents** are there, **they are returned in memory**" | the **contents** of the write operation are **written in memory** | Nghe nhầm "written" thành "returned" (lặp lại nhiều lần trong bài) |
| "**Write a head log**" / "**write head log**" | **write-ahead log** | Nghe nhầm |
| "**Especially write tables are** particularly fast" | **Especially writes**, which are particularly fast | Nghe nhầm |
| "But write operations **is always happens** on memory" | write operations **always happen** in memory | Sai ngữ pháp |
| "Now the **logic in question** is that, **why write operations happened in memory and that node goes down**" | The **logical question** is: **if writes happen in memory and that node goes down**, what happens to the data? | Nghe nhầm "why" thành "if" |
| "**That the data that was already done in memory**" | the data that was already written in memory | Diễn đạt sai |
| "we have first **redone data into** our write-ahead log" | we first **write the data into** our write-ahead log | Như trên |
| "**When, so that where, write side reliable**" | **That way, writes are reliable** and extremely fast | Nghe nhầm "that way" thành "that where" (lặp nhiều lần) |
| "if, **it to much data is returned** into tablet servers memory" | if **too much data is written** into tablet servers' memory | Nghe nhầm |
| "**And if be before** flushing" | **And if, before** flushing | Nói vấp |
| "Bigtable can be used for very high **tabular writes**" | very high **write throughput** (of tabular data) | Có thể là nghe nhầm |
| "let's say you have some **screening data**" | some **streaming data** | Nghe nhầm |
| "read and write operations **they have been read very high throughput and in very low latency**" | read and write operations **have very high throughput and very low latency** | Câu lủng củng |
| "Now, because **that is a** single copy" | because **there is a** single copy | Nghe nhầm |
| "that data is later on **returned back to SS Tables**" | is later **written back to SSTables** | Nghe nhầm |
| "**that where writes are happening**" | that's where writes happen | Nghe nhầm |
| "like Cassandra, **which will peer to peer**" | which **is peer-to-peer** | Nghe nhầm |
| "there can be write conflicts because there are **multiple place**" | **multiple places** | Sai số nhiều |
| "there will be only one **tablet source**" | only one **tablet server** | Nghe nhầm |
| "So, **that won't be** any write conflict" | So **there won't be** any write conflict | Nghe nhầm |
| "**So, there that's a big plus**" | That's a big plus | Thừa |
| "**And which makes it** immensely scalable" | **which makes it** immensely scalable | Câu không đầy đủ |
| "a logical index of **B3 kinda of index**" | a logical index, a **B-tree kind of index** | Nghe nhầm "B-tree" thành "B3" (lặp lại) |
| "which client will store in **it's** memory" | **its** memory | Chính tả |
| "**So, that say if, there is a particular key, com dot hotel dot com**" | **Say** there is a particular key, **com.hotel** | Nghe nhầm; theo bài 34 key là tên miền đảo ngược |
| "which tablet is responsible **for up for serving**" | responsible **for serving** | Lặp |
| "**These tablets are server nodes that are alive and to assign tablets to nodes servers**" | to check whether the **tablet server nodes** are alive and to **assign tablets to tablet servers** | Nói nhầm |
| "what tablet each tablet servers will **server**" | what tablets each tablet server will **serve** | Chính tả, số ít/nhiều |
| "It also checks if the tablet **servers is** alive" | the tablet **server is** alive | Sai chủ-vị |
| "How does it know that a particular **nodes** is alive" | a particular **node** | Sai số ít |
| "And it kills that **tablet**" | it kills that **tablet server** | Nói nhầm: giết tablet server, không phải tablet |
| "**so that they are holding the lock**" | **so that they keep holding** the lock | Diễn đạt |
| "**or it has very high read/write throughput**" | **it has** very high read/write throughput | Thừa "or" |
| "**We can store, we can use this table, use this, use Bigtable** for Schema-less" | We can use Bigtable for schema-less, structured data | Nói vấp |
| "**So the big keys are done over here is** com dot hotel" | **The keys stored here are** com.hotel | Nghe nhầm |
| "**com dot hotel one, and lets have the rest com dot hotel two**" | com.hotel1, and **let's add** com.hotel2 | Nghe nhầm "rest" |
| "So the **amount of aisle**" / "**increase the aisle**" | the **amount of I/O** / increase the **I/O** | Nghe nhầm "I/O" thành "aisle" |
| "If this data is **charactered** all around" | If this data is **scattered** all around | Nghe nhầm |
| "which is done in **DyamoDB**" | **DynamoDB** | Chính tả |
| "from **different, different** machine nodes" | from **many different** machine nodes | Văn nói Ấn Độ (lặp từ để chỉ số nhiều) |
| "**And we can also understand that, this because it is exactly same as Bigtable**" | (diễn giải): Cassandra is **based on** Bigtable (and DynamoDB) | Câu bị cắt; "exactly the same" là phóng đại (xem Bổ sung) |
