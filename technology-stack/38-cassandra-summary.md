# Bài 38: Tóm tắt Cassandra: tính năng và khi nào dùng

> Slide tóm tắt cho [Cassandra](37-cassandra.md). Nếu đã hiểu **DynamoDB hoạt động thế nào** ([bài 32](32-dynamodb-intro.md), [33](33-dynamodb-architecture.md)) và **Bigtable hoạt động thế nào** ([bài 34](34-google-bigtable-data-model.md), [35](35-google-bigtable-architecture.md)), thì **rất dễ hiểu Cassandra hoạt động ra sao** và **dùng Cassandra ở đâu**. Bài này điểm nhanh các tính năng của Cassandra.

---

## 1. Bảng tóm tắt: tính năng và nguồn gốc

| Tính năng Cassandra | Chi tiết | Kế thừa từ |
|---|---|---|
| **Mô hình dữ liệu** | **Column family**, **rất giống** mô hình trong Bigtable | **Bigtable** |
| **Lưu trữ** | Dữ liệu **giữ trong bộ nhớ** (memtable). Nhưng **không phải mọi thứ đều để trong bộ nhớ được**, và dữ liệu **cũng phải bền**, nên có **SSTable trên đĩa** | **Bigtable** |
| **Schema** | **Schema-less**. Lưu được **dữ liệu có cấu trúc** dạng **bảng có cột**, lưu theo **định dạng column family** | **Bigtable** |
| **Tính chất dữ liệu** | **Thưa (sparse)**, **bền (persistent)**, **phân tán (distributed)** | Bigtable + DynamoDB |
| **Phân tán dữ liệu** | **Hash partitioning**, **giống Dynamo / DynamoDB** | **DynamoDB** |
| **Mở rộng** | **Bao nhiêu node cũng được** → **mở rộng ngang** | Cả hai |
| **Hiệu năng** | **Đọc tốt**, **ghi cực kỳ tốt** | **Bigtable** (đường ghi) |
| **Availability** | **Rất cao**: mô hình replication **peer-to-peer** | **DynamoDB** |
| **Consistency** | **Eventual consistency**, **tinh chỉnh được thành strong** theo từng query | **DynamoDB** |
| **Xung đột ghi** | **Có thể xảy ra**, giải quyết **như DynamoDB** | **DynamoDB** |

---

## 2. Mô hình dữ liệu và lưu trữ: từ Bigtable

```
   ┌──────────── Cassandra node ────────────┐
   │   MEMTABLE (bộ nhớ)                     │  ◄── ghi nhanh, đọc nhanh
   │        │ không đủ chỗ + cần BỀN         │
   │        ▼ flush                          │
   │   SSTable  SSTable  SSTable (đĩa)       │  ◄── bền
   └─────────────────────────────────────────┘
```

- Mô hình dữ liệu là **column family**, **rất giống Bigtable**.
- **Lưu trữ cũng lấy cảm hứng từ Bigtable**:
  - dữ liệu **được giữ trong bộ nhớ**,
  - nhưng **không phải mọi thứ đều giữ được trong bộ nhớ**, và dữ liệu **cũng phải bền**,
  - nên có **các SSTable được lưu trên đĩa**.
- Dữ liệu **schema-less**: có thể lưu **dữ liệu có cấu trúc** dạng **bảng có cột**, lưu theo **định dạng column family**.
- → Dữ liệu **thưa**, **bền**, **phân tán**.

---

## 3. Phân tán bằng HASH partitioning: từ DynamoDB

- Dữ liệu được **phân tán bằng hash partitioning**.
- Cassandra **cũng hỗ trợ range partitioning**, nhưng **không nổi tiếng vì điều đó**. Khi nghĩ tới Cassandra, ta **luôn nghĩ tới hash partitioning**.
- Mô hình hash partitioning này **giống hệt Dynamo / DynamoDB**.
- Vì **dữ liệu được phân vùng**, ta có thể có **bao nhiêu node cũng được**, nên Cassandra **mở rộng ngang được**.

### Khi nào chọn Cassandra?

- **Có rất, rất nhiều dữ liệu** → Cassandra là **lựa chọn đúng**.
- **Đặc biệt** khi muốn **ghi với thông lượng rất cao**:
  - **đọc** trong Cassandra **tốt**,
  - nhưng **ghi cực kỳ tốt**.
- → Ta chọn Cassandra **vì khả năng ghi** của nó.

> Xem thêm: [Range vs hash partitioning](../scalability/20-range-vs-hash-partitioning.md)

---

## 4. Sẵn sàng cao, trải rộng nhiều data center: từ DynamoDB

```
   ┌──── Data center A (châu Á) ───┐            ┌──── Data center B (châu Âu) ───┐
   │   node ── node ── node        │◄══════════►│   node ── node ── node         │
   └───────────────────────────────┘  replicate └────────────────────────────────┘
                 ▲                   BẤT ĐỒNG BỘ               ▲
                 │                  (eventual consistency)     │
            client ở châu Á                              client ở châu Âu
   ── Một Dynamo ring / Cassandra ring có thể TRẢI QUA NHIỀU CHÂU LỤC ──

   Network partition giữa A và B:
   client vẫn ĐỌC + GHI được với node mà nó TRUY CẬP được  ──►  AVAILABILITY rất cao
```

- Cassandra **sẵn sàng cao** vì dùng **mô hình replication của DynamoDB**, tức **mô hình peer-to-peer**.
- **Ngay cả khi có network partition**, **node nào client truy cập được** thì client **làm việc được với node đó** **cho cả đọc và ghi**.

### Cluster trải trên nhiều data center xa nhau

- Vì vậy, **cluster của các database như DynamoDB và Cassandra** có thể được **thiết kế** sao cho:
  - **một số node nằm ở một data center**,
  - **các node khác nằm ở một data center ở rất xa**.
- → **Độ trải rộng** của **Dynamo ring** hay **Cassandra ring** có thể **rất lớn**, thậm chí **trải qua nhiều châu lục**.
- Làm được vậy là nhờ:
  - **thay đổi được replicate bất đồng bộ**,
  - **mô hình nhất quán là eventual consistency**.
- → Cassandra có **tính sẵn sàng rất cao**, **đánh đổi bằng tính nhất quán**.

> Xem thêm: [Datacenter redundancy](../reliability/17-datacenter-redundancy.md), [Active-active multi-region data sync](../scalability/31-active-active-multi-region-data-sync.md)

---

## 5. Consistency: eventual, tinh chỉnh được thành strong

| | Mô tả |
|---|---|
| **Mặc định** | **Eventual consistency** |
| **Tinh chỉnh** | **Tinh chỉnh thành strong consistency** được, **theo từng query** |
| **Cái giá** | **Tăng độ trễ**, **đặc biệt** khi các node **ở rất xa nhau**, trong **các data center khác nhau** |

> Xem thêm: [CAP/PACELC, tunable consistency R+W>N](31-nosql-design-objectives-tradeoffs.md)

---

## 6. Xung đột ghi

- Vì là **hệ peer-to-peer**, **có thể có xung đột ghi**.
- Theo bài giảng, xung đột được giải quyết **giống DynamoDB**, dùng **vector clock**, **timestamp** và **business rule**. Xem đính chính trong phần Bổ sung.

> Xem thêm: [bài 33](33-dynamodb-architecture.md) về vector clock và cách giải quyết xung đột

---

## 7. Lưu ý: khác biệt chỉ lộ ra ở QUY MÔ LỚN

- Giờ ta đã hiểu **nên kỳ vọng gì ở Cassandra**.
- Nhưng **một số tính năng liệt kê ở đây** **không tạo ra khác biệt gì ở quy mô nhỏ**.
  - Vd so sánh **Cassandra và HBase** trên **tập dữ liệu nhỏ**, **rất ít node**, thì **rất khó** đưa ra **đánh giá thực sự** về tính năng.
- → **Chỉ khi nhìn vào kiến trúc** của database, ta mới **xác định được use case đúng** cho nó.

### Đối chiếu nhanh Cassandra và HBase / Bigtable (theo các bài 35–38)

| | **Cassandra** | **HBase / Bigtable** |
|---|---|---|
| **Kiến trúc cluster** | **Peer-to-peer**, **không master** | **Master + region/tablet server + lock server** |
| **Partition** | **Hash** | **Range** (sắp xếp toàn bảng) |
| **Một key có bao nhiêu chỗ ghi** | **Nhiều** (mọi replica) → **có xung đột ghi** | **Một** (một tablet/region server) → **không xung đột** |
| **Consistency** | **Eventual**, tinh chỉnh được | **Strong** |
| **Network partition** | **Vẫn đọc/ghi** ở node truy cập được (**AP**) | Phía **không có quorum** **ngừng** (**CP**) |
| **Đường ghi** | Commit log + memtable + SSTable | Giống: WAL + memtable + SSTable |
| **Range query** | **Chỉ trong một partition** | **Rất hiệu quả trên toàn bảng** |
| **Trải nhiều data center** | **Tự nhiên**, ring xuyên châu lục | Cần thêm cơ chế replication giữa cluster |

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Đính chính: Cassandra KHÔNG dùng vector clock hay business rule.** Cassandra giải xung đột **chỉ bằng timestamp theo từng cell**, tức **last-write-wins (LWW)**.
> - Vector clock từng được đề xuất (CASSANDRA-580) nhưng **chưa bao giờ đưa vào**.
> - "Business rule" (client tự merge, như giỏ hàng trong Dynamo paper, hay *siblings* trong Riak) **không có** ở Cassandra.
> - Hệ quả: ghi đồng thời vào cùng một cell thì **một bản bị mất âm thầm**, và kết quả **phụ thuộc đồng hồ (NTP)**.
> - Các công cụ thay thế:
>   - kiểu **counter** (cộng dồn, không mất cập nhật),
>   - **collection** (set/list/map, merge ở mức phần tử),
>   - **lightweight transaction** (Paxos) cho compare-and-set.
>
> **Range partitioning trong Cassandra:** có **ByteOrderedPartitioner** / OrderPreservingPartitioner, sắp xếp toàn cục theo key. Nhưng chúng **dễ gây hotspot**, đã **deprecated** và **không khuyến nghị**. Thực tế "range" trong Cassandra nằm ở **clustering key bên trong một partition** ([bài 37](37-cassandra.md)).
>
> **Multi-DC đúng cách:**
> - Dùng `NetworkTopologyStrategy` với replication factor **riêng cho từng DC**, vd `{'dc_asia': 3, 'dc_eu': 3}`.
> - Thường dùng **`LOCAL_QUORUM`**: đủ quorum **trong DC gần nhất**, nên có **strong consistency trong phạm vi DC** mà **không trả độ trễ xuyên lục địa**. Bản sang DC khác vẫn **bất đồng bộ**.
> - **`EACH_QUORUM`** / **`QUORUM`** toàn cục thì mạnh hơn, nhưng **chậm** đúng như bài giảng cảnh báo.
> - Nói chính xác: coordinator **gửi ghi tới mọi replica cùng lúc**, chỉ **chờ đủ số ack theo consistency level**; các replica còn lại nhận "bất đồng bộ" so với phản hồi cho client.
>
> **"Strong consistency" của Cassandra có giới hạn:** QUORUM/QUORUM (R + W > N) cho **đọc thấy ghi đã được ack**, nhưng **không phải linearizable hoàn toàn**:
> - ghi thất bại một phần **không rollback**,
> - LWW vẫn phụ thuộc đồng hồ,
> - không có read-modify-write nguyên tử ngoài **LWT**.
>
> **DynamoDB ngày nay:** **Global Tables** replicate **bất đồng bộ** giữa các region, giải xung đột bằng **LWW**. Từ 2025 có thêm tùy chọn **multi-region strong consistency** (MRSC). Trong **một region**, DynamoDB có **strongly consistent read** qua leader của partition.
>
> **Use case điển hình của Cassandra:**
> - **Time-series** và IoT.
> - **Messaging / chat**. Discord dùng Cassandra nhiều năm rồi chuyển sang ScyllaDB (2022–2023).
> - **Activity feed**, lịch sử sự kiện, log, **write-heavy ở quy mô toàn cầu**.
> - Netflix và Apple là các người dùng rất lớn.
>
> **Không hợp với Cassandra:**
> - Query **ad hoc**, **join**, **aggregation** phức tạp, transaction nhiều row (trước khi có Accord).
> - Hệ cần **nhất quán mạnh tuyệt đối** cho mọi thao tác.
> - Dữ liệu nhỏ, nơi một RDBMS là đủ.
>
> **Về câu "chỉ khác biệt ở quy mô lớn":** đúng tinh thần của [system-performance / scalability](../scalability/01-performance-vs-scalability.md).
> - Benchmark nên chạy ở **quy mô và mẫu tải gần thực tế**: số node, lượng dữ liệu vượt RAM, lỗi mạng, multi-DC.
> - Các báo cáo **Jepsen** cho thấy hành vi khi có partition/lỗi mới là nơi các database khác nhau thật sự.

---

## 💡 Ý chính

> - Hiểu **DynamoDB + Bigtable** thì **dễ hiểu Cassandra** và biết **dùng nó ở đâu**.
> - **Từ Bigtable**:
>   - mô hình **column family**,
>   - lưu trữ **memtable trong bộ nhớ + SSTable trên đĩa** (không phải gì cũng để trong RAM được, và cần bền),
>   - **schema-less**, dữ liệu **có cấu trúc** dạng bảng–cột lưu theo column family,
>   - dữ liệu **thưa, bền, phân tán**.
> - **Từ DynamoDB**:
>   - **hash partitioning**. Range partitioning có hỗ trợ nhưng **không phải thế mạnh**; nghĩ tới Cassandra là nghĩ tới hash.
>   - **Mở rộng ngang** với bất kỳ số node nào.
> - **Khi nào chọn**: **rất nhiều dữ liệu**, **ghi thông lượng rất cao**. **Đọc tốt**, **ghi cực tốt**: chọn Cassandra **vì khả năng ghi**.
> - **Sẵn sàng rất cao** nhờ **replication peer-to-peer kiểu DynamoDB**: khi network partition, client vẫn **đọc/ghi** với node truy cập được.
> - **Ring có thể trải nhiều data center, nhiều châu lục**, nhờ **replicate bất đồng bộ** + **eventual consistency**. Đó là **availability cao, đánh đổi bằng consistency**.
> - **Consistency**: mặc định **eventual**, **tinh chỉnh thành strong theo từng query**, nhưng **tăng độ trễ**, nhất là khi node ở **các data center xa nhau**.
> - **Xung đột ghi** do peer-to-peer. Bài giảng nói giải "như DynamoDB" (vector clock, timestamp, business rule); thực tế Cassandra **chỉ dùng LWW theo timestamp**.
> - Nhiều tính năng **không tạo khác biệt ở quy mô nhỏ** (vd Cassandra vs HBase với ít node, ít dữ liệu). **Phải nhìn vào kiến trúc** mới xác định đúng use case.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**big table**" (xuyên suốt) | **Bigtable** | Tên sản phẩm viết liền |
| "**So there are SS tables which are kept on a disc**" | So there are **SSTables**, kept on **disk** | Tên riêng; chính tả "disk" trong ngữ cảnh máy tính |
| "**but because not everything can be kept in memory and the data has to be persistent also.**" | but **since** not everything can be kept in memory, and the data has to be persistent as well, | Câu không hoàn chỉnh (mệnh đề "because" đứng một mình) |
| "same as what is there in **Dynamo at this db**" | same as in **Dynamo / DynamoDB** | Nghe nhầm |
| "particularly if we want to **write our operations** with very high throughput" | if we want to **perform write operations** with very high throughput | Diễn đạt sai |
| "for **it's** write capabilities" | for **its** write capabilities | Chính tả |
| "**the node which is accessible to a client. A client can work with that node**" | **if a node is accessible to a client, the client can work with that node** | Một câu bị tách thành hai |
| "they **can be used over their cluster, can be designed**" | **their cluster can be designed** | Nói vấp |
| "some nodes are in one data center **and some other, and the other nodes are there**" | and the other nodes are in a far-away data center | Lặp |
| "**in a far located** data center" / "nodes are very **far located**" | in a **distant / far-away** data center | Văn nói |
| "the spread of **denim ring**" | the spread of the **Dynamo ring** | Nghe nhầm |
| "it **can span over continents also**" | it can **span continents** | "span over" thừa giới từ |
| "**Consistency in Cassandra eventually eventual eventual consistency model is there**" | Cassandra uses an **eventual consistency** model | Nói vấp, lặp |
| "in **different different** data centers" | in **different** data centers | Văn nói Ấn Độ (lặp từ) |
| "resolved in the same way as they're resolved in DynamoDB, **using vector clocks**, timestamps and business rules" | (giữ ý bài giảng) | **Sai về kỹ thuật**: Cassandra chỉ dùng LWW theo timestamp (xem Bổ sung) |
| "if you compare Cassandra and **Edge Base**" | Cassandra and **HBase** | Nghe nhầm |
| "**it is very hard to make out to get a real judgment** of features" | it is very hard to **make a real judgment** about the features | Nói vấp |
| "**then only you can figure out**" | **only then can you figure out** | Văn nói Ấn Độ; đảo ngữ sau "only then" |
