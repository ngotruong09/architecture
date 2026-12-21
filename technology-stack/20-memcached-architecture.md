# Bài 20: Kiến trúc Memcached: cluster, cache-aside, hashing, multi-get

> [Bài 19](19-memcached-intro.md) giới thiệu Memcached là **cache tập trung** lưu **key-value**. Bài này xem **Memcached hoạt động thế nào**: client **biết các node** ra sao, **pattern cache-aside**, client **chọn node cho mỗi key** bằng **hashing**, **multi-get song song**, vì sao **throughput cao**, **latency dưới 1 ms**, và **nhược điểm lớn nhất**.

---

## 1. Memcached cluster

```
              MEMCACHED CLUSTER
   ┌────────────────┐   ┌────────────────┐
   │  Node 1        │   │  Node 2        │   ... (bao nhiêu node cũng được,
   │  IP: 10.0.0.1  │   │  IP: 10.0.0.2  │        tùy lượng dữ liệu cần cache)
   └────────────────┘   └────────────────┘
```

- Memcached có thể cài **thành một cluster nhiều node**.
- Ví dụ có **2 node**, nhưng có thể có **bao nhiêu node tùy ý**, **tùy lượng dữ liệu** muốn lưu trong cache.
- **Mỗi node có một số thứ tự** (node 1, node 2…) và **một địa chỉ IP**.
- **Client của Memcached** **biết cluster có bao nhiêu node**, và **biết IP của tất cả các node**.

---

## 2. Client biết thông tin cluster bằng cách nào?

```
   MEMCACHED CLIENT (service)
   └── client library
         │
         │ ① DNS call ──► DNS trả IP của 1 (hoặc vài) node, vd Node 1
         │
         │ ② gọi Node 1: "cho tôi cluster info"
         ▼
       Node 1 trả về: • cluster có BAO NHIÊU node
                      • IP của TẤT CẢ các node
         │
         │ ③ client library CACHE thông tin này
         ▼
       Client biết TOÀN BỘ thông tin cần để làm việc với cluster
```

1. Memcached client dùng **client library**.
2. Client library **gọi DNS** để lấy **IP của một node Memcached bất kỳ**.
   - Thực tế có thể nhận **IP của nhiều node**: ví dụ cluster có **10 node**, DNS có thể trả về **IP của 2–3 node**. **Cũng được**.
   - Client library **dùng một trong các IP đó**.
3. Giả sử DNS trả về **IP của node 1** → client library **gọi node 1** để **lấy cluster info**.
4. Response trả về cho client: **cluster có bao nhiêu node**, và **IP của tất cả các node**.
5. Client library **cache thông tin này**.

→ Đó là cách client **biết toàn bộ thông tin về Memcached cluster**, thứ **cần thiết để làm việc** với cluster.

---

## 3. Pattern CACHE-ASIDE

- **Memcached client** có thể là **bất kỳ service nào muốn dùng cache**; ở đây nó dùng Memcached.
- Memcached theo **pattern cache-aside**: client **chỉ lấy được từ cache** **những key mà chính client đã đưa vào** Memcached.

```
   LẦN 1 (cache trống):
   Client ──GET key3──► Memcached ──► ❌ MISS (không có gì)
   Client ──query────► DATABASE ──► lấy value của key3
   Client ──SET key3─► Memcached (vào MỘT node trong cluster)

   LẦN 2:
   Client ──GET key3──► Memcached ──► ✅ HIT ──► có value, KHÔNG cần tới database
```

1. Client **tìm key 3**: value của key 3 là gì?
2. Giả sử **mới khởi động**, **Memcached chưa có gì** → **cache miss**: client **không nhận được gì**.
3. Client biết **key 3 không có trong Memcached** → **tới database**, **lấy value của key 3**.
4. Client **đưa key 3 vào Memcached cluster**, vào **một trong các node**.
5. Từ đó **key 3 có sẵn** trong cluster.
6. **Lần sau** request cho key 3 đến, client hỏi cluster và **nhận được value**. **Lần này không phải tới database**, vì **cache hit**.

> → Đây gọi là **pattern cache-aside**.

---

## 4. Client chọn NODE cho mỗi key thế nào? HASHING

### Câu hỏi

- Khi **put** hay **get** key 3, **làm sao client biết** phải tới **node nào**?
- Giả sử key 3 **nằm ở node 1**: client biết phải tới **node 1** để **put** key 3, và tới **node 1** để **get** key 3 bằng cách nào?

### Cách làm: hash(key) mod số node

```
   node_index = hash(key) mod (tổng số node)

   key3 ──► hash(key3) = 8137 ──► 8137 mod 2 = 1 ──► Node 1 ──► IP 10.0.0.1

   GIỐNG HASH TABLE:
   Hash table:   key ──hash──► BUCKET
   Memcached:    key ──hash──► NODE
```

1. Client **tính hash của key**.
2. Lấy hash **chia lấy dư (modulo)** cho **tổng số node** → ra **một giá trị** nằm trong **khoảng từ 1 đến tổng số node**.
   - Ví dụ **tổng số node là 100** → giá trị có thể là **bất kỳ số nào từ 1 đến 100**.
3. **Giống hệt cách hash table hoạt động**: hash table có **các bucket**, ở đây ta có **các node**.
4. → Tính ra **index của node**.
5. Như đã thấy, client **đã biết** **mỗi số thứ tự node ứng với IP nào**.
6. → Với key 3, client tìm ra **số thứ tự node** và **IP của node** để **put key**, cũng như để **get** thông tin đó.

### Lần sau: cùng phép tính → cùng kết quả

- Lần sau cần **get key 3**, client **làm lại đúng phép tính đó** và **ra cùng kết quả**: **node 1**.
- Tới **node 1** và **lấy được value của key 3**, vì chính **node này** đã được dùng để **put** key 3.

### Điểm quan trọng: CLIENT quản lý trạng thái

```
   Client A ──┐   cùng client library
   Client B ──┼── cùng thông tin số node  ──► cùng phép tính hash(key) mod N
   Client C ──┘   cùng IP các node            ──► CÙNG node cho CÙNG key
```

- **Chính client quản lý trạng thái** của **tất cả các node**: **dữ liệu nào nằm trong Memcached** là do **client chịu trách nhiệm lưu**.
- Kể cả có **rất nhiều client** dùng các node này, chúng đều **ra cùng kết quả**, vì:
  - **dùng cùng client library**,
  - có **cùng thông tin** về **tổng số node**,
  - làm **cùng phép tính**: hash của key mod tổng số node,
  - → đều **ra cùng index node** cho **cùng một key**.

> **Phần lớn các cache** đều **hoạt động theo cách này**.

---

## 5. Thực tế dùng CONSISTENT HASHING

- Để **đơn giản**, bài giảng nói là **tính hash**. Điều đó **rất gần với thực tế**, nhưng **thực tế dùng consistent hashing**.
- **Consistent hashing** là **một biến thể của hashing**, **dạng nâng cao hơn**, sẽ bàn ở **chủ đề khác**.
- Tạm hiểu: nếu **tăng hoặc giảm số node**, tức thay đổi **thừa số "tổng số node"** trong phép tính, thì **không ảnh hưởng toàn bộ cluster**.

| | Hash thường (mod N) | Consistent hashing |
|---|---|---|
| **Đổi số node** | **Gần như mọi key** phải **chuyển sang node khác hẳn** | **Không ảnh hưởng toàn bộ cluster**, chỉ một phần nhỏ key bị dời |

- Nhưng **tạm thời** cứ **hình dung nó là hash**: **với mọi mục đích thực tế**, hình dung như vậy **không sai**.

> Xem thêm: [range vs hash partitioning](../scalability/20-range-vs-hash-partitioning.md), [định tuyến request trong DB phân vùng](../scalability/21-partitioned-db-request-routing.md).

---

## 6. Multi-get: lấy nhiều key qua MỘT API, SONG SONG

```
   Client: get_multi([key1, key2])
       │
       ├── hash(key1) ──► Node 2 ──► IP Node 2 ─┐
       │                                        ├──► lấy SONG SONG
       └── hash(key2) ──► Node 1 ──► IP Node 1 ─┘
```

- Có thể **lấy nhiều key** chỉ qua **một API**: đưa vào **N key**, ví dụ **key 1 và key 2**.
- Client **tính hash cho key 1 và key 2 độc lập**, làm hết các phép hashing, và **lấy ra index node**:
  - **node 1** phụ trách **key 2**,
  - **node 2** phụ trách **key 1**,
  - client **biết IP** của các node đó.
- → Tới **node 2** lấy **key 1**, tới **node 1** lấy **key 2**, và hai value **được lấy song song**.

> Vậy với **multi-get API** có thể **thao tác song song**.

---

## 7. Vì sao throughput RẤT CAO?

```
   100 service node (= 100 client) ──► truy cập SONG SONG các node Memcached
                                         │
           mỗi node Memcached: MULTI-CORE ──► càng nhiều thao tác song song
                                         │
           KEY ĐƯỢC PHÂN VÙNG (partitioned): mỗi node giữ TẬP KEY KHÁC NHAU
                                         │
                                         ▼
                        thao tác SONG SONG THỰC SỰ ──► THROUGHPUT RẤT CAO
```

- Thật ra **thao tác song song vốn đã xảy ra**: ví dụ service có **100 node**, tức **100 client** của Memcached cluster. **Tất cả** có thể **truy cập các node song song**, và mọi key đều **lấy được độc lập**.
- Có thể cho **mỗi node chạy nhiều core** → **tăng thêm thao tác song song**.
- Vì **key được phân vùng (partitioned)**, **mỗi node phụ trách một tập key khác nhau** → thao tác **song song thực sự** → **throughput rất cao**.

### Horizontally scalable

- Memcached **rõ ràng scale ngang được**, nên mới có **throughput cao** như vậy.
- Gọi là **scale ngang** vì có thể **thêm bao nhiêu node cũng được**, và **mỗi node phụ trách một tập key khác nhau**. Tức là **dữ liệu được phân vùng (partitioned)**.

> Xem thêm: [database partitioning](../scalability/19-database-partitioning.md).

---

## 8. Latency DƯỚI 1 MILI GIÂY

| Nguồn dữ liệu | Latency (con số **ước lượng**) |
|---|---|
| **Cache** (Memcached node) | **< 1 ms** (sub-millisecond) |
| **NoSQL database** | **1–5 ms** |
| **RDBMS** | **5–20 ms** |

- Điều **phi thường** khi dùng cache: **latency dưới 1 mili giây**. Thời gian **lấy một key và value** từ một node Memcached **chưa tới 1 ms**.
- Còn tới **database** thì dễ dàng **ở mức vài mili giây** trở lên.
- Đây là **con số ước lượng**, nhưng điểm chính là **latency dưới 1 ms cực kỳ tốt**, và **cải thiện được bất kỳ kiến trúc nào** về mặt latency.

> 🎯 **Ở đâu cần latency thấp**, **nhất định nên cân nhắc dùng cache**. **Memcached là ứng viên tuyệt vời**.

> Xem thêm: [các con số latency](../system-performance/16-latency-numbers.md).

---

## 9. Đánh giá Memcached

### Ưu điểm

| Ưu điểm | |
|---|---|
| **Rất tốt khi làm cache** | ✓ |
| **Mã nguồn mở** | ✓ |
| **Có mặt từ rất lâu** → giải pháp **đã được tôi luyện (hardened)** | ✓ |
| **Scale rất tốt** | ✓ |

### Nhược điểm LỚN NHẤT: mất dữ liệu khi node crash hoặc restart

```
   Node crash / restart (tệ nhất: RESTART TOÀN HỆ THỐNG)
        │
        ▼
   MẤT TOÀN BỘ dữ liệu trong cache
        │
        ▼
   Cache phải "ấm" lại dần (fill lại key) ──► trong thời gian đó PERFORMANCE GIẢM
        │
        ▼
   Hệ thống KHÔNG HỎNG: client miss thì vẫn lấy từ NGUỒN GỐC (database)
```

- **Dữ liệu bị mất** nếu **một node crash** hoặc **bị restart**.
- **Tệ nhất**: vì lý do nào đó phải **restart toàn bộ hệ thống** → **mất mọi thứ** trong cache.
- Cache cần **thời gian** để **xây lại**, tức **được lấp đầy key trở lại**, và **chỉ khi đó** hệ thống mới **chạy tối ưu** trở lại.
- → **Restart cache** có thể **làm giảm performance** của hệ thống. Đó là **nhược điểm rất lớn** của Memcached.

### Nhưng không phải vấn đề quá nghiêm trọng

| Ảnh hưởng | |
|---|---|
| **Hệ thống có hỏng không?** | **Không**. Memcached client biết nếu **dữ liệu không có trong Memcached**, nó vẫn **lấy được từ nguồn gốc**, ở đây là **database** |
| **Hệ quả** | **Chỉ performance giảm** trong **một khoảng thời gian ngắn**. Hệ thống **vẫn hoạt động**, **không có vấn đề gì ngoài performance** |

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Về cơ chế "gọi DNS rồi hỏi một node để lấy cluster info":** đây là tính năng **Auto Discovery** của **AWS ElastiCache for Memcached**. Client gọi **configuration endpoint** (một tên DNS), rồi gửi lệnh `config get cluster` để nhận danh sách node. **Memcached thuần (open source)** **không có** cơ chế này: các node **không biết nhau**, client thường được **cấu hình sẵn danh sách server**, hoặc đi qua proxy như **mcrouter** (Meta) hay **twemproxy**. Gần đây Memcached có **proxy tích hợp** (built-in proxy, viết bằng Lua).
>
> **Về hashing:**
> - Thực tế index là `hash(key) mod N`, cho giá trị **0 đến N−1**. Bài giảng đánh số "1 đến N" cho dễ hình dung.
> - **Vì sao mod N có vấn đề?** Đổi từ N sang N+1 node thì khoảng **N/(N+1)** số key (vd **~99%** với 100 node) **đổi node**, tức gần như **toàn bộ cache bị miss** cùng lúc.
> - Với **consistent hashing** (vd thuật toán **ketama**), các node được đặt trên một **vòng hash**, mỗi node có nhiều **virtual node**. Thêm một node thì chỉ khoảng **1/(N+1)** số key bị dời.
>
> **Về multi-get:** gom nhiều key thành ít round trip là **tối ưu rất quan trọng**. Nhưng nếu key của một request **rải trên quá nhiều node**, thêm node **không giảm** số round trip. Meta gọi đây là vấn đề **"multiget hole"**.
>
> **Về "hệ thống không hỏng khi mất cache":** chỉ đúng nếu **database đủ sức gánh** toàn bộ tải khi cache trống. Nhiều hệ thống lớn **thiết kế DB dựa trên giả định cache hit ratio cao** (vd 95%). Mất cache thì tải DB có thể **tăng gấp hàng chục lần** → DB quá tải → **sự cố dây chuyền** (thundering herd / cache stampede). Cách giảm thiểu:
> - **Restart cuốn chiếu** từng node, không restart tất cả cùng lúc.
> - **Warm restart**: từ **Memcached 1.5.18**, dùng tùy chọn `-e` để lưu cache ra file bộ nhớ, giữ được dữ liệu khi restart có kiểm soát.
> - **Cache warming**: nạp trước các key nóng.
> - **Request coalescing / lock**: khi miss, chỉ một request đi lấy từ DB.
> - **Rate limit** / **load shedding** phía DB (xem [fail fast, shed load, back pressure](../reliability/37-fail-fast-shed-load-back-pressure.md)).
>
> **Nếu cần cache có replication, lưu bền:** cân nhắc **Redis** (replica, persistence), sẽ bàn ở các bài sau.

---

## 💡 Ý chính

> - Memcached chạy **thành cluster**, **bao nhiêu node tùy ý** (tùy lượng dữ liệu). Mỗi node có **số thứ tự** và **IP**.
> - **Client library** gọi **DNS** lấy IP của **một (hoặc vài) node**, rồi hỏi node đó **cluster info** (**số node** + **IP tất cả node**), rồi **cache lại**.
> - **Pattern cache-aside**: client chỉ lấy được key **chính nó đã đưa vào**. **Miss** → lấy từ **database** → **put vào cache**. Lần sau → **hit**, không cần tới DB.
> - **Chọn node**: **hash(key) mod tổng số node**, giống **hash table** (bucket ↔ node). **Cùng phép tính → cùng node** cho put và get. **Client quản lý trạng thái**; mọi client dùng **cùng library, cùng thông tin** → ra **cùng node** cho cùng key. **Phần lớn cache** hoạt động như vậy.
> - Thực tế dùng **consistent hashing**: **thêm/bớt node không ảnh hưởng toàn bộ cluster** (hash thường thì gần như mọi key phải đổi node).
> - **Multi-get**: lấy **nhiều key qua một API**, mỗi key tới node tương ứng, **song song**.
> - **Throughput rất cao**: nhiều client truy cập **song song**, node **multi-core**, key **phân vùng** (mỗi node một tập key) → **song song thực sự**. **Scale ngang**: thêm node tùy ý.
> - **Latency < 1 ms** (NoSQL **1–5 ms**, RDBMS **5–20 ms**, số ước lượng) → **cần latency thấp thì nên dùng cache**.
> - **Ưu điểm**: mã nguồn mở, **lâu đời, đã tôi luyện**, **scale rất tốt**. **Nhược điểm lớn nhất**: **mất dữ liệu khi node crash/restart** (tệ nhất là restart toàn hệ thống) → cache phải ấm lại, **performance giảm tạm thời**. Nhưng **hệ thống không hỏng**, vì miss thì vẫn lấy từ **database**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**Memcache**" (xuyên suốt) | **Memcached** | Tên sản phẩm đúng |
| "the IP address of any one of the Memcache **node**" | …of any one of the Memcached **nodes** | Sai số ít/nhiều |
| "Client library will use any one of **that IP address**" | any one of **those IP addresses** | Sai số ít/nhiều |
| "**and the-what client gets back** in the response is" | **what the client gets back** in the response is | Nói vấp |
| "**what are the IP addresses** of all the nodes" | **what the IP addresses** of all the nodes **are** | Sai trật tự câu hỏi gián tiếp |
| "**So that's how, that's how** client library gets this information" | That's how the client library gets this information | Lặp |
| "**whatever a client can retrieve from cache is only that, only those keys** can be retrieved" | a client can **only retrieve the keys that it has itself put** into Memcached | Nói vấp |
| "let's say **Memcache is looking for** key three" | say **the client is looking for** key three | Nói nhầm chủ ngữ |
| "**when client-when mem client** will try to access" | when **the Memcached client** tries to access | Nói vấp |
| "because this time there will be **a cache here**" | because this time there will be **a cache hit** | Nghe nhầm |
| "that is called **less cache-aside** pattern" | that is called **the cache-aside** pattern | Nghe nhầm "the" thành "less" |
| "how **did** our client **knew**" | how **did** our client **know** | Sai dạng động từ |
| "it has to go **to key three, to node one** to put key three" | it has to go **to node one** to put key three | Nói nhầm rồi tự sửa |
| "it will do **a percentile** with the total number of nodes" / "hash key **percentile**" | it will do **a modulo** with the total number of nodes | Nghe nhầm / dùng sai từ ("%" đọc là modulo) |
| "in the range of **one, two, the total number of nodes**" | in the range of **one to the total number of nodes** | Nghe nhầm "to" thành "two" |
| "**if total number of nodes are** a hundred" | if **the total number of nodes is** a hundred | Sai chủ-vị |
| "**And Memcache, we have already seen it already knows**" | **As we have seen, the Memcached client already knows** | Lặp, sai chủ ngữ |
| "**what is the IP address**" (câu hỏi gián tiếp, nhiều lần) | **what the IP address is** | Sai trật tự câu hỏi gián tiếp |
| "client itself is managing the state of **the, all the nodes, what-whatever data**" | the client itself manages the state of all the nodes, **whatever data** is in Memcached | Nói vấp |
| "**they will, they will all arrive**" | they will all arrive | Lặp |
| "for **the simplicity sake**" | for **simplicity's sake** | Sai sở hữu cách |
| "**Although** it is very close to what happens in effect, **but** in reality" | **Although** it is very close to what happens, in reality… | Thừa "but" sau "although" |
| "**consistent hashing is something which is used which is** a variation of hashing" | consistent hashing is a variation of hashing | Lặp |
| "**each node will have to actually go into a different node** altogether" | **each key** will have to go **to a different node** altogether | Nói nhầm "node" thành "key" |
| "**but for now you can think of, even if you think of it as hash, your imagination or for all practical purposes**, it won't go wrong" | for now, **even if you think of it as plain hashing, for all practical purposes** you won't go wrong | Nói vấp |
| "it'll retrieve the data **into** cache" | retrieve the data **from** the cache | Sai giới từ |
| "**There's one more thing that we can look over here is**" | One more thing **to look at here is** | Sai cấu trúc |
| "compute the hash for key one and key two **in, independently**" | …**independently** | Nói vấp |
| "**it knows by comp-by doing this computation that key one is responsible, node one is responsible** for key two" | by doing this computation **it knows that node one is responsible** for key two | Nói vấp, nhầm rồi tự sửa |
| "retrieved **parallelly**" / "can **parallelly** access" | retrieved **in parallel** | "parallelly" không chuẩn |
| "with **load multi** API" | with the **multi-get** API | Dùng sai tên (API thường gọi là `get_multi` / multi-get) |
| "**So there are 100 nodes of this, 100 clients for this** Memcache cluster" | so there are **100 clients** of this Memcached cluster | Lặp |
| "each node is responsible for **different set** of keys" | **a different set** of keys | Thiếu mạo từ |
| "So we say that the data is **partition**" | the data is **partitioned** | Sai dạng từ |
| "from the, **from a** Memcache node" | from a Memcached node | Lặp |
| "it will be, **easily be** in the order of five milliseconds for **no SQL** databases, **or maybe between one to five** milliseconds **and between five to 20** milliseconds for RDBMS" | it will easily be **one to five milliseconds** for **NoSQL** databases and **five to 20 milliseconds** for RDBMS | Nói vấp; "between … to" sai, phải "from … to" / "between … and"; viết đúng NoSQL |
| "data is lost if a node crashes or **restarted**" | crashes or **is restarted** | Thiếu trợ động từ |
| "**So if a node crashes, or the worst thing will be that**" | If a node crashes, or **worse**, … | Câu bỏ lửng |
| "then we lose **the everything**" | then we lose **everything** | Thừa mạo từ |
| "**for it to filled up, get filled up** with keys, **and then only** the system will start" | for it to **get filled up** with keys, and **only then** will the system start | Nói vấp; văn nói Ấn Độ |
| "**system still knows that if the client, Memcache client knows** that if the data is not available" | **the Memcached client knows** that if the data is not available | Nói vấp |
| "**So that system** will continue to work" | **So the system** will continue to work | Nghe nhầm |
