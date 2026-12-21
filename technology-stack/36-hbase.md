# Bài 36: Apache HBase

> Đã hiểu [mô hình dữ liệu](34-google-bigtable-data-model.md) và [kiến trúc](35-google-bigtable-architecture.md) của Bigtable thì **HBase rất dễ hiểu**, vì **HBase là bản hiện thực mã nguồn mở của Bigtable**.

---

## 1. HBase và Bigtable: chỉ khác API

| Khía cạnh | So sánh |
|---|---|
| **Kiến trúc** | **Gần như không có gì khác** |
| **API** | **Hơi khác**. Đây là **điểm khác duy nhất** |
| **Khả năng, chức năng** | **Gần như không có gì khác** |

- Vì **HBase là bản mã nguồn mở phổ biến**, **Bigtable nay cũng cung cấp bộ API tương tự** HBase.
- → Nếu bạn **từ thế giới HBase** chuyển sang **làm việc trên Google Cloud**, bạn có thể **dùng trực tiếp những API quen thuộc**.

```
   Ứng dụng viết bằng HBase API ──────┬──► Apache HBase (tự vận hành)
                                       └──► Google Cloud Bigtable (API tương thích HBase)
```

---

## 2. Tên thành phần: chỉ là khác tên

| Bigtable | HBase | Ghi chú |
|---|---|---|
| **Tablet server** | **Region server** | |
| **GFS** (Google File System) | **HDFS** (Hadoop Distributed File System) | Tầng lưu trữ bên dưới. **Hadoop (HDFS)** là **bản mã nguồn mở của GFS** → **không có gì thực sự khác** |
| **Chubby** (lock server) | **ZooKeeper** | |

```
          BIGTABLE                                  HBASE
   ┌──────────────────┐                     ┌──────────────────┐
   │  Tablet server   │      ◄── tên ──►    │  Region server   │
   ├──────────────────┤                     ├──────────────────┤
   │  Chubby          │      ◄── tên ──►    │  ZooKeeper       │
   ├──────────────────┤                     ├──────────────────┤
   │  GFS             │      ◄── tên ──►    │  HDFS            │
   └──────────────────┘                     └──────────────────┘
```

- **Về kiến trúc**, đó là **những khác biệt duy nhất**, và **chỉ là khác tên**. **Còn lại mọi thứ đều giống**:

| Giống Bigtable | |
|---|---|
| **Schema** | **Column family** |
| **Key** | **Range partition** (phân vùng theo khoảng, key được sắp xếp) |
| **Lưu trữ bên dưới** | **HDFS** |

---

## 3. Nhất quán mạnh, đánh đổi một chút availability

### Nhất quán mạnh

- HBase **nhất quán mạnh**, **rất giống Bigtable**.

### Đánh đổi: availability khi có network partition

```
   Network partition chia cluster thành 2 phía:

   ┌──────── Phía LỚN (có quorum) ────────┐   ║   ┌─ Phía NHỎ (không quorum) ─┐
   │  node  node  node                    │   ║   │  node                      │
   └──────────────────────────────────────┘   ║   └────────────────────────────┘

   DynamoDB (theo bài giảng): phía NHỎ VẪN CHẠY TIẾP nếu client truy cập được,
                               dù phân vùng lớn hay nhỏ
   HBase / Bigtable:           phía KHÔNG CÓ QUORUM ──► NGỪNG HOẠT ĐỘNG
```

- So với các database như **DynamoDB** thì HBase **hy sinh một chút high availability**:
  - Ở DynamoDB, **dù có network partition**, **bất kể phân vùng lớn cỡ nào**, **phía nhỏ hơn vẫn có thể tiếp tục hoạt động** nếu **client truy cập được**.
  - Ở **HBase hay Bigtable**, một cluster **bị phân vùng** mà **không có quorum** thì **sẽ ngừng hoạt động**.
- → **Theo nghĩa đó**, HBase **không có tính sẵn sàng cao**.
- **Ngoài trường hợp đó**, nếu **một số node chết** và **số đó dưới ngưỡng**, HBase **vẫn có tính sẵn sàng cao**.

> Xem thêm: [CAP/PACELC, các đánh đổi của NoSQL](31-nosql-design-objectives-tradeoffs.md), [Availability](../reliability/05-availability.md)

---

## 4. Scalability và hiệu năng

| | HBase (giống Bigtable) |
|---|---|
| **Scalability** | **Mở rộng rất tốt**, lưu được **hàng petabyte dữ liệu** |
| **Throughput** | **Cực kỳ cao** |
| **Độ trễ ghi** | **Rất thấp** |

- Đó là HBase. Bài sau chuyển sang **database tiếp theo**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Bảng đối chiếu đầy đủ hơn Bigtable ↔ HBase:**
>
> | Bigtable | HBase |
> |---|---|
> | Tablet | **Region** |
> | Tablet server | **RegionServer** |
> | Master | **HMaster** (có thể chạy master dự phòng; ZooKeeper bầu master active) |
> | Chubby | **ZooKeeper** |
> | GFS / Colossus | **HDFS** (hoặc **S3** trên Amazon EMR) |
> | SSTable | **HFile** |
> | Memtable | **MemStore** |
> | Commit log | **WAL** (Write-Ahead Log) |
> | METADATA table (+ root tablet) | **`hbase:meta`** (bảng `-ROOT-` cũ đã bỏ từ 0.96; vị trí `hbase:meta` lưu trong ZooKeeper) |
> | Tablet split / merge | **Region split / merge** |
>
> **"Quorum" ở đây là quorum của ZooKeeper**, cần **đa số** node ZooKeeper (vd 3 hoặc 5 node). RegionServer bên phía thiểu số **mất session ZooKeeper** nên **tự abort**. Các region của nó **tạm không phục vụ** cho tới khi HMaster gán lại và **replay WAL**. Thời gian này gọi là **MTTR**, thường vài giây tới vài phút. Giảm bớt bằng **region replica** (từ HBase 1.0): đọc được từ replica với **timeline consistency** khi primary chết, nhưng **ghi vẫn chỉ qua primary**.
>
> **Về câu "phía nhỏ của DynamoDB vẫn chạy được":** mô tả này đúng với **Dynamo paper / Cassandra** (sloppy quorum, hinted handoff; xem [bài 33](33-dynamodb-architecture.md)). Dịch vụ **Amazon DynamoDB** ngày nay mỗi partition có **leader chọn bằng Multi-Paxos**. Phía không có đa số replica **không nhận ghi** cho partition đó; strongly consistent read cũng phải qua leader. DynamoDB vẫn rất sẵn sàng nhờ replicate qua **3 AZ** do AWS quản lý.
>
> **Khác biệt thực tế khi chọn:**
>
> | | Apache HBase | Cloud Bigtable |
> |---|---|---|
> | **Vận hành** | Tự lo HDFS, ZooKeeper, HMaster, tuning JVM/GC, compaction, region split | **Fully managed**, chỉ chọn số node hoặc bật autoscaling |
> | **Mở rộng tính năng** | Có **coprocessor** (giống trigger / stored procedure), custom filter. Có **Apache Phoenix** làm lớp **SQL** + secondary index | **Không hỗ trợ coprocessor**. Có **GoogleSQL**, HBase client cho Java, client riêng cho nhiều ngôn ngữ |
> | **Triển khai** | On-prem, hoặc managed như **Amazon EMR** (HBase trên S3), **Azure HDInsight** | Chỉ trên Google Cloud |
>
> **Lịch sử ngắn:** HBase bắt đầu năm 2007 (Powerset), trở thành **Apache top-level project** năm 2010. Facebook từng dùng cho Messages (2010), sau đó chuyển sang hệ khác. Dòng **2.x** là bản ổn định phổ biến; **3.0** đã có các bản beta.

---

## 💡 Ý chính

> - **HBase = bản mã nguồn mở của Bigtable**. Kiến trúc, khả năng và chức năng **gần như giống hệt**; **chỉ API hơi khác**. **Bigtable nay hỗ trợ API kiểu HBase**, nên người từ HBase sang Google Cloud **dùng ngay API quen thuộc**.
> - **Khác tên thành phần**: tablet server → **region server**; GFS → **HDFS** (Hadoop là bản mã nguồn mở của GFS); Chubby → **ZooKeeper**.
> - **Giống nhau**: schema **column family**, key **range partition**, lưu trữ bên dưới là **HDFS**.
> - **Nhất quán mạnh** như Bigtable, **hy sinh một chút availability**: cluster bị phân vùng mà **không có quorum** thì **ngừng hoạt động**. Theo bài giảng, DynamoDB thì phía nhỏ vẫn chạy được. Nếu số node chết **dưới ngưỡng**, HBase **vẫn sẵn sàng cao**.
> - **Mở rộng rất tốt** (petabyte), **throughput cực cao**, **độ trễ ghi rất thấp**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "because HBase is **open source implementation**" | is **an open-source implementation** | Thiếu mạo từ |
| "**because HBase is a popular open source implementation So, now Bigtable also has provided**" | **Because HBase is a popular open-source implementation, Bigtable now also provides** a similar set of APIs | Câu bị ngắt sai |
| "you've come **from Hbase world**" | come **from the HBase world** | Thiếu mạo từ; viết đúng tên **HBase** (lỗi lặp lại cả bài) |
| "The tablet servers **in Bigtables are called as** region servers" | The tablet servers **in Bigtable are called** region servers | "called as" là văn nói Ấn Độ |
| "**in Bigtable we use HDFS** as underlying storage" | in Bigtable we use **GFS** (nay là Colossus) | **Nói nhầm**: Bigtable dùng GFS, HBase mới dùng HDFS |
| "In Hbase, the underlying storage is **Hadoop so hadoop distributed file system**" | In HBase, the underlying storage is **HDFS, the Hadoop Distributed File System** | Văn nói |
| "**Hadoop** is actually the open source implementation of Google file system" | **HDFS** is the open-source implementation of the **Google File System** | Hadoop là cả hệ sinh thái; tên GFS viết hoa |
| "The lock server in Bigtable is **chubby** and here it is called **a zookeeper**" | is **Chubby**, and here it is called **ZooKeeper** | Tên riêng |
| "**it just the name difference**" | **it's just a difference in names** | Thiếu động từ |
| "it compromises **little or high availability**" | it compromises **a little on high availability** | Nghe nhầm "on" thành "or" |
| "**doesn't matter how big is the partition**" | **no matter how big the partition is** | Trật tự từ trong câu hỏi gián tiếp |
| "if certain number of nodes **goes down**" | if **a** certain number of nodes **go down** | Thiếu mạo từ, sai chủ-vị |
| "the writes are **off** very low latency" | the writes are **of** very low latency | Chính tả |
| "now we can move to the next database" | (bài giảng không nói tên database tiếp theo) | |
