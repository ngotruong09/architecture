# Bài 33: Kiến trúc DynamoDB: cụm ngang hàng, gossip, vector clock, quorum

> [Bài 32](32-dynamodb-intro.md) đã xem mô hình dữ liệu của DynamoDB. Bài này xem **kiến trúc**, để hiểu **điểm mạnh**, **điểm yếu** của DynamoDB và **chính xác nên dùng nó ở đâu**.
>
> ⚠ **Lưu ý quan trọng:** kiến trúc giảng viên mô tả (peer-to-peer, không có master, ghi ở node nào cũng được, gossip, vector clock, quorum R + W > N) là kiến trúc của **hệ thống Dynamo** trong **paper của Amazon năm 2007**. **Dịch vụ Amazon DynamoDB** hiện nay **vận hành khác** ở vài điểm then chốt. Xem phần **Bổ sung** cuối bài.

---

## 1. Chỉ hợp với khối dữ liệu NHỎ

- Loại database này **chỉ phù hợp với các khối dữ liệu nhỏ**: **value** của key phải **nhỏ hơn 1 MB**.
- **1 MB không hạn chế lắm**: trong 1 MB có thể đặt **một JSON lớn**, **một XML lớn**, hay **một chuỗi rất lớn**. Vậy nên nó **không hẳn là nhỏ**.
- Nhưng muốn đưa **file dữ liệu nhị phân** hay **file dữ liệu lớn** vào thì **không thể** đưa vào DynamoDB: nó **không được thiết kế** cho mục đích đó.

---

## 2. Tính năng nổi bật nhất: CỤM NGANG HÀNG (peer-to-peer), KHÔNG có master

```
                       ┌────────── CỤM NGANG HÀNG (không có master) ──────────┐
                       │                                                      │
   Client ──request──► │  Node A ──chuyển tiếp──► Node C  (giữ Key 1) ✓       │
   (key 1, đọc/ghi)    │  (node bất kỳ          Node B  (giữ Key 1)           │
                       │   client kết nối)      Node D  (giữ Key 1)           │
                       │                                                      │
                       │  Node E    Node F    Node G   ...                     │
                       └──────────────────────────────────────────────────────┘
          Key 1 nằm trên B, C, D ──► đọc / ghi Key 1 ở NODE NÀO TRONG BA cũng được
```

| Đặc điểm | Chi tiết |
|---|---|
| **Mỗi node** | **Chịu trách nhiệm** cho **một tập key** |
| **Master** | **Không có master** |
| **Ghi** | **Ghi được trên bất kỳ node nào** (trong số node giữ key) |

### Ví dụ

- Trong cụm có một số node. **Node B, node C, node D** chịu trách nhiệm cho **một key gọi là Key 1**, tức Key 1 **nằm trên B, C và D**.
- Client **có thể kết nối tới bất kỳ node nào trong ba node này** để **lấy** Key 1, hay để **cập nhật** Key 1.
- **Update là thao tác ghi**, **put cũng là thao tác ghi**. Dù Key 1 cần **put**, **update**, hay client chỉ cần **đọc**, client đều có thể **tới bất kỳ node nào trong ba node**.
- **Không cần lo** node nào là **bản gốc (master)**, node nào là **bản sao**.

### Cách hoạt động: node nhận request sẽ CHUYỂN TIẾP

- Client **kết nối tới một node bất kỳ** trong cụm, node đó **chuyển tiếp request** tới **một node chịu trách nhiệm cho key đó**.
- Trong hình: client kết nối (để **đọc hoặc ghi** key K), và request **được chuyển tiếp tới node C**.

### Vì sao rất mạnh?

```
   Node C SẬP ❌ (hoặc có NETWORK PARTITION)
        │
        ▼
   Không có khái niệm MASTER ──► vẫn GHI / ĐỌC Key 1 trên node B hoặc node D (node nào còn sống)
                                 ⇒ ĐIỀU KHÔNG LÀM ĐƯỢC trong kiến trúc MASTER–SLAVE
```

- Nếu **một node ngừng hoạt động**, vd **node C**, thì vì **không có khái niệm node chính**, vẫn **cập nhật key này** trên **node B hoặc node D**, **tùy node nào còn sẵn sàng**.
- **Ngay cả khi có network partition**, vẫn **thực hiện được thao tác ghi**. Điều đó **không thể làm** trong **kiến trúc master–slave** (so với [RabbitMQ](24-rabbitmq-architecture.md), [Redis](21-redis-cache.md), [RDBMS](30-rdbms-scaling.md)).

---

## 3. Node nào giữ key nào? CONSISTENT HASHING + VIRTUAL NODE

- **Mỗi node** chịu trách nhiệm cho **một tập key**, được quyết định qua **consistent hashing** hoặc **virtual node**.
- Như đã nói ([bài 20](20-memcached-architecture.md)), consistent hashing là **dạng hash nâng cao hơn**: **thêm hoặc bớt node** thì **không phải xáo trộn toàn bộ cụm**.
- Thực tế dùng **phiên bản consistent hashing nâng cao hơn một chút** (virtual node), **không bàn chi tiết** ở đây vì **tốn thời gian**.

---

## 4. Giao thức GOSSIP: lan truyền trạng thái cụm

```
   Node D ──ngẫu nhiên kết nối──► Node F, Node G
     │   ◄── "F giữ tập key nào, G giữ tập key nào"
     │   ──► "D giữ tập key nào"
     ▼
   Mỗi node đều NGẪU NHIÊN trao đổi với ĐỦ số node khác
   ⇒ TRẠNG THÁI CỤM lan ra TOÀN BỘ cụm
```

- Cụm dùng **giao thức gossip**: **mỗi node ngẫu nhiên kết nối** với **các node khác** trong cụm, **trao đổi thông tin** mà các node kia **chưa có**.
- Ví dụ **node D** kết nối tới **node F** và **node G**:
  - D **biết được** F chịu trách nhiệm **tập key nào**, G chịu trách nhiệm **tập key nào**,
  - D cũng **cho F và G biết** **D** chịu trách nhiệm **key nào**.
- **Tương tự**, **mỗi node** đều **ngẫu nhiên giao tiếp** với **đủ số lượng node** để **truyền trạng thái của cụm** đi **khắp cụm**.

---

## 5. Scalability: KHÔNG giới hạn số node

| Chỉ số | Giá trị |
|---|---|
| **Số node** | **Không giới hạn**: có thể có **bất kỳ số lượng node nào** |
| **Dữ liệu** | Hỗ trợ **hàng petabyte** |
| **Throughput** | Hỗ trợ **10 triệu thao tác đọc-ghi mỗi giây**, con số **thực sự rất lớn** |

---

## 6. High availability

- Nếu **bất kỳ node nào ngừng hoạt động**, vẫn còn **rất nhiều node khác**, tức **các node bản sao**, để **đọc và ghi**.

---

## 7. Xung đột khi ghi đồng thời: TIMESTAMP, VECTOR CLOCK, BUSINESS RULE

> (Giảng viên lưu ý: điểm này **lẽ ra không nằm trong phần high availability** mà **đi kèm với cụm ngang hàng**.)

```
   User 1 ──ghi Key 1 = "X"──► Node B ┐
                                       ├──► XUNG ĐỘT: hai giá trị khác nhau cho CÙNG key
   User 2 ──ghi Key 1 = "Y"──► Node D ┘     (cuối cùng phải lan tới MỌI bản sao)
                                       │
                                       ▼
                     Giải quyết: ① TIMESTAMP  /  ② VECTOR CLOCK  (hoặc cả hai)
                                 ③ vẫn không được ──► BUSINESS RULE tự đặt để HỢP NHẤT
```

- Vì **ghi được trên bất kỳ node nào**, Key 1 có thể được ghi trên **node B, node C, node D**.
- Nếu có **hai user**: một người **ghi Key 1 trên node B**, **cùng lúc** người kia **ghi Key 1 trên node D** → **có thể xung đột**, vì **hai giá trị khác nhau** được **cập nhật / đặt vào**.
- DynamoDB phải giải quyết xung đột này, vì **cuối cùng** trạng thái phải **lan tới từng bản sao**.

| Cách giải quyết | |
|---|---|
| ① **Timestamp** | |
| ② **Vector clock** | Có thể **dùng cả hai cách trên** |
| ③ **Business rule (quy tắc nghiệp vụ)** | Nếu **vẫn không giải quyết được**, có thể **thiết lập quy tắc nghiệp vụ** để **giải quyết xung đột khi hợp nhất** |

---

## 8. Tính nhất quán CÓ THỂ ĐIỀU CHỈNH (tunable consistency)

### Mặc định: eventual consistency, ưu tiên AVAILABILITY

- **Theo mặc định**, DynamoDB **không có tính nhất quán mạnh**: nó **ưu tiên availability hơn consistency**.
- Khi có update, một node **cần thời gian** để **lan truyền** sang **các node khác**. Trong **khoảng thời gian ngắn** đó, DynamoDB **không nhất quán**.
- Chính điều đó giúp DynamoDB **có availability cao**:
  - **một node cụ thể ngừng hoạt động** → vẫn kết nối **node khác** để **đọc hoặc ghi** key đó,
  - **thậm chí phần lớn node ngừng hoạt động**, **chỉ cần còn một node** client kết nối được → client **vẫn đọc và ghi** vào node đó.

### Khi cần nhất quán MẠNH: R + W > N

| Eventual consistency | Strong consistency |
|---|---|
| Trong **khoảng ngắn** khi giá trị **đang được lan truyền**, **hai client khác nhau** đọc key K **có thể nhận giá trị khác nhau** | **Tại bất kỳ thời điểm nào**, đọc giá trị K từ hệ thống, vd **hai client cùng đọc**, thì **đọc ra cùng một giá trị** |

- Nếu **không muốn** tình trạng không nhất quán, muốn hệ thống **nhất quán mạnh cho các truy vấn đó**:

```
   R = số node TỐI THIỂU phải ĐỌC
   W = số node TỐI THIỂU phải GHI
   N = tổng số node (giữ bản sao của key)

   Điều kiện nhất quán mạnh:   R + W > N

   Ví dụ N = 3, W = 2 (ĐA SỐ), R = 2 (ĐA SỐ):  2 + 2 = 4 > 3 ✓
        ghi:  [B ✓] [C ✓] [D  ]       ◄── đa số node có bản cập nhật
        đọc:  [B  ] [C ✓] [D ✓]       ◄── đa số node được đọc
                     ▲
              LUÔN có ít nhất 1 node CHUNG ──► thấy bản mới nhất
```

- Đặt **R** và **W**, tức **số node tối thiểu cần đọc** và **số node tối thiểu cần ghi**, sao cho **tổng của chúng lớn hơn tổng số node**.
- Làm vậy nghĩa là **mỗi khi ghi**, ta **ghi lên đa số node**.
  - Ví dụ có **tổng cộng 3 node**, ghi trên **2 node**: đó là **đa số**. **Phần lớn các node** đều **có bản cập nhật**.
  - **Khi đọc**, cũng **đọc từ đa số node**. Ở đây **đa số là 2**.
- **Nếu có bất kỳ sự không nhất quán nào**, ta sẽ **phát hiện ra**, rồi **đọc thêm từ nhiều node hơn** cho tới khi **có kết quả nhất quán**.
- **Không chỉ là chuyện đa số**: **miễn là** **số node ta ghi** cộng **số node ta đọc** **lớn hơn tổng số node**, ta **có được đọc và ghi nhất quán mạnh**.
- (Sẽ bàn thêm trong chủ đề **điện toán phân tán**.)

---

## 9. Tổng kết: dùng DynamoDB khi nào?

| Dùng DynamoDB để | |
|---|---|
| **Khả năng mở rộng rất cao** | ✓ |
| **Schema tự do**: ghi **bất kỳ value nào** | ✓ |
| ⭐ **Availability CỰC CAO**, **quan trọng nhất** | **Kể cả khi network partition**, khi **một số node ngừng hoạt động** hoặc **bị ngắt kết nối** khỏi node khác, **vẫn đọc và ghi** được trên **bất kỳ bản ghi nào** client tới được |

---

> **📝 Bổ sung, ngoài bài giảng: Dynamo (paper 2007) ≠ Amazon DynamoDB (dịch vụ hiện nay)**
>
> Bài giảng mô tả kiến trúc của **Dynamo**, hệ thống nội bộ Amazon trong paper **"Dynamo: Amazon's Highly Available Key-value Store" (SOSP 2007)**. Theo paper **"Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service" (USENIX ATC 2022)**, **dịch vụ DynamoDB** khác ở các điểm chính sau:
>
> | Khía cạnh | **Dynamo (paper 2007)**, như bài giảng | **Amazon DynamoDB (dịch vụ)** |
> |---|---|---|
> | **Replication** | **Leaderless**, peer-to-peer, ghi ở node nào cũng được | Mỗi partition có **một replication group 3 bản** (3 AZ) với **một LEADER** được bầu bằng **Multi-Paxos**. **Mọi thao tác ghi đi qua leader** |
> | **Định tuyến** | Node bất kỳ nhận rồi chuyển tiếp; thành viên cụm lan qua **gossip** | **Request router** tra **partition metadata service** để gửi tới đúng partition |
> | **Xung đột ghi** | **Vector clock**, ứng dụng tự hợp nhất (vd giỏ hàng) | **Không có xung đột** trong một region vì có leader. Ghi được xác nhận khi **2/3 replica** đã ghi **log** |
> | **Strong consistency** | Chọn **R, W** sao cho **R + W > N** | Đặt `ConsistentRead=true` → **đọc từ leader**. Mặc định là **eventually consistent read** (đọc từ replica bất kỳ, rẻ hơn một nửa) |
> | **Khi network partition** | Vẫn ghi được (sloppy quorum, **hinted handoff**) | Partition **mất leader** thì **bầu leader mới** (vài giây). Thiết kế theo hướng **CP trong một partition**, nhưng availability rất cao nhờ 3 AZ (SLA **99,99%**, global tables **99,999%**) |
> | **Kích thước value** | < 1 MB (đối tượng thường nhỏ) | **Mỗi item tối đa 400 KB** |
>
> **Ghi đa region (Global Tables):**
> - Mặc định là **active-active**, xung đột được giải bằng **last writer wins** (theo timestamp). Đây là chỗ gần nhất với "ghi ở đâu cũng được" của Dynamo.
> - Từ **2025** có thêm tùy chọn **multi-region strong consistency**.
>
> **Kiến trúc kiểu Dynamo (leaderless) ngày nay thấy ở đâu?** **Apache Cassandra**, **ScyllaDB**, **Riak**. Mọi điều bài giảng nói (consistent hashing + virtual node, gossip, tunable consistency `ONE / QUORUM / ALL`, R + W > N) **đúng y nguyên** với Cassandra. Cassandra giải xung đột bằng **last-write-wins theo timestamp**, không dùng vector clock.
>
> **Một số chi tiết kỹ thuật thêm của Dynamo / Cassandra:**
> - **N** trong R + W > N là **replication factor** (số bản sao của **một key**, thường là 3), **không phải tổng số node của cả cụm**.
> - **Sloppy quorum + hinted handoff**: replica chính sập thì ghi tạm sang node khác, kèm "gợi ý" trả lại sau.
> - **Read repair**: khi đọc thấy replica lệch thì sửa ngay. Đây chính là bước "phát hiện không nhất quán rồi xử lý" trong bài.
> - **Anti-entropy bằng Merkle tree**: định kỳ so và đồng bộ các replica.
>
> **Con số throughput thực tế:** AWS công bố DynamoDB phục vụ **hơn 100 triệu request/giây** lúc cao điểm trong các kỳ Prime Day gần đây. Con số "10 triệu" trong bài giảng là ước lượng cũ.

---

## 💡 Ý chính

> - DynamoDB chỉ hợp với **khối dữ liệu nhỏ**: value **< 1 MB** (vẫn đủ cho JSON/XML/chuỗi lớn), **không** dùng cho **file nhị phân / file lớn**.
> - **Tính năng nổi bật nhất**: **cụm ngang hàng**, **không có master**. Mỗi node giữ **một tập key** (vd Key 1 trên B, C, D). Client **đọc/ghi ở node nào cũng được**; node nhận request **chuyển tiếp** tới node giữ key. Node sập hay **network partition** vẫn **ghi được** trên node còn lại, điều **không làm được với master–slave**.
> - **Node giữ key nào**: **consistent hashing + virtual node** (thêm/bớt node không xáo trộn cả cụm).
> - **Gossip**: mỗi node **ngẫu nhiên** trao đổi với node khác (vd D ↔ F, G) để **lan trạng thái cụm**.
> - **Scalability**: **không giới hạn số node**, **petabyte** dữ liệu, **10 triệu thao tác đọc-ghi/giây**. **High availability**: node sập thì còn **nhiều node bản sao**.
> - **Xung đột** khi hai user ghi cùng key trên hai node: giải bằng **timestamp**, **vector clock**, và nếu cần thì **business rule** để hợp nhất.
> - **Tính nhất quán điều chỉnh được**: **mặc định eventual** (ưu tiên availability: còn một node là vẫn đọc/ghi được). Cần **nhất quán mạnh** thì đặt **R + W > N** (vd N = 3, ghi 2, đọc 2); phát hiện lệch thì **đọc thêm** tới khi nhất quán.
> - **Dùng DynamoDB** để có: **scale rất cao**, **schema tự do**, và ⭐ **availability cực cao ngay cả khi có network partition**.
> - ⚠ Đây là kiến trúc **Dynamo (paper 2007)**. **Dịch vụ DynamoDB** hiện nay dùng **leader per partition (Multi-Paxos)**; kiến trúc leaderless kiểu này đúng với **Cassandra** (xem Bổ sung).

---

### Ghi chú sửa lỗi bản dịch / transcript

> Transcript lần này **đã ở dạng tiếng Việt dịch máy**, nên bảng dưới đây liệt kê **lỗi dịch máy** và lỗi gốc của transcript.

| Bản dịch máy | Sửa thành | Ghi chú |
|---|---|---|
| "**Dynamo DB**" | **DynamoDB** | Viết đúng tên sản phẩm |
| "một **Jason** lớn" | một **JSON** lớn | Nghe nhầm |
| "**Không có chủ nhân**" | **Không có master** (node chính) | Dịch máy "no master" thành "chủ nhân" |
| "**cập nhật là một hoạt động đúng, cổng là một hoạt động đúng**" | **update là thao tác ghi, put cũng là thao tác ghi** | Dịch máy: "write" bị nghe thành "right" rồi dịch thành "đúng"; "put" thành "cổng" (port) |
| "**K Key One phải được chuyển**" | Key 1 phải được **put** | Dịch máy "put" thành "chuyển" |
| "**Khách hàng** có thể kết nối" | **Client (máy khách)** có thể kết nối | Dịch máy "client" thành "khách hàng" |
| "máy khách **kết nối với khóa K** ngay cả khi nó có thể được đọc hoặc **thao tác đúng**" | client kết nối (tới một node) **để đọc hoặc ghi key K** | Dịch máy; "write" → "đúng" |
| "chúng ta vẫn có thể **thực hiện quyền**" | vẫn có thể **thực hiện thao tác ghi** | Dịch máy "writes" (nghe thành "rights") thành "quyền" |
| "băm nhất quán hoặc **ghi chú ảo**" | consistent hashing hoặc **virtual node** | Dịch máy "nodes" (nghe thành "notes") thành "ghi chú" |
| "thêm hoặc bớt bất kỳ **nốt** nào" / "một **nốt nhạc** cần thời gian để truyền **hai nốt nhạc** khác" | **node** / một **node** cần thời gian để truyền **tới các node** khác | Dịch máy "node" (nghe thành "note") thành "nốt nhạc"; "to" thành "two/hai" |
| "vừa đọc vừa ghi vào **ghi chú** đó" / "số lượng **ghi chú** mà chúng ta đang viết" | **node** đó / số lượng **node** | Như trên |
| "**quy tắc kinh doanh**" | **business rule (quy tắc nghiệp vụ)** | Dịch máy sát chữ |
| "thông qua dấu thời gian hoặc đồng hồ vectơ. **Hãy sử dụng cả hai cách trên**" | thông qua timestamp hoặc vector clock, **hoặc cả hai** | Dịch máy "or both" thành câu mệnh lệnh |
| "**Nhưng giả sử trong một số trường hợp chúng ta không muốn có một hệ thống nhất quán.**" | …không muốn hệ thống **chỉ nhất quán cuối cùng (eventually consistent)** | Dịch máy bỏ mất "eventually", làm **đảo nghĩa** |
| "**Nếu cuối cùng nó nhất quán**" | Nếu hệ thống **eventually consistent** | Dịch máy sát chữ |
| "chúng ta sẽ **viết hai số lượng nút lớn nhất**" | chúng ta sẽ **ghi lên đa số (majority) các node** | Dịch máy "write to the majority of nodes" |
| "đọc từ phần lớn các **nút D**" | đọc từ **đa số các node** | Từ thừa |
| "tìm ra sự không nhất quán đó và sau đó chúng tôi sẽ **mở rộng**" | …rồi **đọc thêm từ nhiều node hơn** | Dịch máy "expand" |
| "trong **điện toán phân phối**" | trong **điện toán phân tán** (distributed computing) | Dịch máy sai thuật ngữ |
| "**Chúng tôi đọc, chúng tôi sử dụng** Dynamo DB cho **lược đồ miễn phí**" | Ta dùng DynamoDB cho **schema tự do** (free schema) | Nói vấp; dịch máy "free" thành "miễn phí" |
| "**ghi, đọc và ghi** trên bất kỳ bản ghi nào" | **đọc và ghi** trên bất kỳ bản ghi nào | Lặp |
| "lấy thông tin này mà các nút khác không có**..**" | …thông tin mà các node khác chưa có. | Dấu câu thừa |
