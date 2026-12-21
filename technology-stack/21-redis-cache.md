# Bài 21: Redis Cache: vượt trội Memcached ở đâu?

> Với yêu cầu **object caching**, có **hai lựa chọn vững chắc, scale tốt, rất phổ biến**: **Memcached** ([bài 19](19-memcached-intro.md), [bài 20](20-memcached-architecture.md)) và **Redis Cache**. Bài này xem **Redis có thêm gì** so với Memcached: **cấu trúc dữ liệu**, **chế độ data store (lưu đĩa)**, **replication master–slave**, và **một hạn chế** cần nhớ.

---

## 1. Redis hay Memcached?

```
   MEMCACHED ──────────► REDIS CACHE (ra đời SAU)
                         • lấp MỌI khoảng trống của Memcached
                         • thêm RẤT NHIỀU tính năng
                         = làm được mọi thứ Memcached làm, VÀ NHIỀU HƠN
```

- **Redis ra đời sau Memcached**, nên nó **lấp đầy mọi khoảng trống** của Memcached, **cộng thêm rất nhiều tính năng**.
- Vì vậy Redis **làm được gần như mọi thứ Memcached làm**, và **làm được nhiều hơn hẳn**.
- → Nếu **bắt đầu dự án mới**, **dùng Redis**. **Không có lý do** gì để chọn Memcached.

> **Mọi điều đã học về Memcached** **vẫn đúng với Redis**. Bài này chỉ **tập trung vào các tính năng thêm** của Redis.

---

## 2. Tính năng ①: Key → DATA STRUCTURE (không chỉ key → value)

- Điểm **rất nổi bật** đầu tiên: Redis **không chỉ là cache key-value**, mà là **cache key → cấu trúc dữ liệu (key-data structure)**.
- Thực ra **nó là một data store** (sẽ nói ở mục sau).

| | Memcached | Redis |
|---|---|---|
| **Value** | **Blob**, thường lưu **string** | **Cấu trúc dữ liệu**: **list**, **sorted set**, **map**, và **nhiều cấu trúc khác** |
| **Hiểu nội dung value?** | **Không**, chỉ là blob | **Có**, biết đó là list, set, map… |

### Vì sao cần lưu cấu trúc dữ liệu? Ví dụ: append vào list 10.000 phần tử

```
   MEMCACHED (value là blob, không biết đó là list):
   ① GET  toàn bộ list (10.000 phần tử) ──► về memory của client     ⏳ nhiều dữ liệu
   ② client thêm 1 phần tử
   ③ SET  toàn bộ list (10.001 phần tử) ──► ghi lại vào Memcached     ⏳ nhiều dữ liệu
      → LATENCY CAO

   REDIS (biết đó là list):
   ① RPUSH key "phần tử mới"  ──► Redis tự append 1 phần tử            ⚡ rất ít dữ liệu
```

- Giả sử có **một list** lưu trong cache, **10.000 phần tử**, và muốn **thêm một phần tử**.
- **Với Memcached**:
  - Phải **lấy toàn bộ list** về. Thật ra **Memcached còn không biết đó là list**.
  - Khi list đã nằm trong **memory của client**, client **thêm một phần tử**.
  - Rồi **đưa toàn bộ list** trở lại **memory của Memcached**.
  - → Thao tác kiểu này **latency cao**, vì **lấy về rất nhiều dữ liệu** rồi lại **ghi ngược rất nhiều dữ liệu** vào cache.
- **Cách tốt hơn, với Redis**:
  - **Không lấy toàn bộ list**, chỉ **thêm một phần tử** vào list.
  - Với Redis, đó **không chỉ là blob** mà là **cấu trúc dữ liệu**. Ta đã lưu **một list** bên trong, và Redis **biết cách append thêm một phần tử** vào list đó.
- **Tương tự**, Redis còn **nhiều cấu trúc dữ liệu khác** để **tận dụng**.

---

## 3. Tính năng ②: Dùng làm DATA STORE (lưu xuống đĩa)

```
   Client ──ghi──► REDIS (memory) ──► cũng ghi xuống DISK
                                         │
                       ┌─────────────────┼─────────────────────┐
                       ▼                 ▼                     ▼
                   BACKUP         restart NODE:          restart CẢ CLUSTER:
                                  nạp lại từ disk/       nạp lại từ disk/backup
                                  backup                 → KHÔNG phải warm-up lại
```

- Redis **không chỉ dùng làm cache**, mà **còn dùng được làm data store**.
- Có được vì Redis **lưu được dữ liệu xuống đĩa**: những gì **ghi vào cache** cũng **được ghi xuống đĩa**.

| Lợi ích | Chi tiết |
|---|---|
| **Backup** | Cho phép **tạo bản sao lưu** |
| **Restart node** | Restart cache node thì node **được nạp sẵn (pre-populated)** từ **backup** hoặc **dữ liệu lưu trên đĩa** |
| **Restart cả cluster** | **Restart toàn bộ cluster**, cluster **được nạp sẵn** từ **backup** hoặc **dữ liệu trên đĩa** |

> Đây chính là cách **khắc phục nhược điểm lớn nhất của Memcached**: **mất dữ liệu khi crash/restart** ([bài 20](20-memcached-architecture.md)).

---

## 4. Tính năng ③: Scalability: partitioning + MASTER–SLAVE replication

### Partitioning: giống Memcached

```
          ┌─────────────────────┐            ┌─────────────────────┐
          │      MASTER 1       │            │      MASTER 2       │
          │   key1, key3        │            │   key2, key4        │
          └──────────┬──────────┘            └──────────┬──────────┘
                     │ replicate (async)                │ replicate (async)
          ┌──────────▼──────────┐            ┌──────────▼──────────┐
          │      SLAVE 1a       │            │      SLAVE 2a       │
          │   key1, key3        │            │   key2, key4        │
          └─────────────────────┘            └─────────────────────┘
               (+ có thể thêm nhiều slave cho mỗi master)
```

- Như Memcached, có thể **chia cluster thành nhiều node**. Các node **master** ở đây **giống các node Memcached**, nơi **dữ liệu được phân vùng**.
- Ví dụ có **4 key**: key 1, key 2, key 3, key 4, được phân vùng:
  - **Master 1** phụ trách **key 1** và **key 3**,
  - **Master 2** phụ trách **key 2** và **key 4**.
- **Giống hệt Memcached**: cho phép **thao tác song song**. Key 1 thì tới **master 1**, key 2 thì tới **master 2**. Redis **cũng làm được như vậy**.
- Muốn **sửa** hay **đọc** gì, **luôn có thể tới các master** này.

### Redis THÊM: slave cho master

- Để **chịu thêm tải đọc**, có thể **thêm slave cho master**. Ví dụ ở đây mỗi master **có một slave**, nhưng thực tế **có thể có nhiều slave**.
- Mỗi khi **có thay đổi** hoặc **thêm key** ở master, thay đổi / key mới đó **cũng được thêm vào các slave**.

### Replication BẤT ĐỒNG BỘ

| Kiểu replication | Đánh giá |
|---|---|
| **Bất đồng bộ (asynchronous)** | **Thường dùng** |
| **Đồng bộ (synchronous)** | **Làm được**, nhưng **giảm performance** |

- **Nhớ rằng** đây là **giải pháp caching**, ta **không dùng nó làm database**.
- Thường dùng Redis **làm cache**, và bật **chế độ data store** chỉ vì:
  - **không muốn mất toàn bộ dữ liệu**,
  - **không muốn warm-up cache lại**,
  - **không muốn xây lại cache** khi **một node sập** hay phải **restart toàn cluster**.
- → Từ góc độ đó, **replication bất đồng bộ là đủ**. Nó **đảm bảo latency tốt**.

### Lợi ích của replication

```
   MASTER 1 sập ❌
        │
        ▼
   BẦU một SLAVE làm MASTER mới (mất rất ít thời gian) ──► HIGH AVAILABILITY

   Tải ĐỌC: không chỉ tới MASTER, mà tới cả các SLAVE ──► PHÂN TẢI ĐỌC
```

| Lợi ích | Cơ chế |
|---|---|
| **High availability** | Mỗi master **replicate** dữ liệu sang **một hoặc nhiều slave**. **Master sập** → **bầu một slave làm master**, việc này **mất rất ít thời gian**, slave **bắt đầu đóng vai master** |
| **Phân tải đọc** (read load distribution) | Tải đọc **không chỉ tới master**, mà **còn tới các slave** |

> → Redis **scale khá tốt**. Xem thêm: [database replication](../scalability/11-database-replication.md), [stateful failover](../reliability/26-stateful-failover-mechanisms.md).

---

## 5. Tính năng ④: Dùng làm MESSAGING QUEUE

- Redis có **một tính năng thú vị nữa**: **dùng được làm messaging queue**.
- Sẽ **bàn sau** (xem "trường hợp đặc biệt" ở [bài 18](18-services-platform-products-roadmap.md)).

---

## 6. Hạn chế: chế độ data store thì SỐ NODE gần như CỐ ĐỊNH

| Chế độ | Số node |
|---|---|
| **Cache mode** | **Linh hoạt**: **thêm / bớt node** được |
| **Data store mode** | Redis **cần biết đang làm việc với bao nhiêu node** → số node **gần như cố định** |

- Redis dùng được ở **cache mode** hoặc **data store mode**.
- Ở **data store mode**, Redis **cần biết số node** đang làm việc, nên **số node gần như cố định**.
- Ở **cache mode** thì **linh hoạt** thêm/bớt node.
- → Đây là **một nhược điểm nhỏ** của Redis.

---

## 7. Kết luận

| | Redis so với Memcached |
|---|---|
| **Cài đặt, dựng cluster…** | **Phức tạp hơn một chút** |
| **Sau khi dựng xong** | **Tốt hơn Memcached về mọi mặt** |

> 🎯 Xét **mọi tính năng** của Redis, đó là **lựa chọn đúng** **bất cứ khi nào có yêu cầu caching**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Các cấu trúc dữ liệu của Redis:**
>
> | Kiểu | Lệnh ví dụ | Use case |
> |---|---|---|
> | **String** | `SET`, `GET`, `INCR` | Cache object, **bộ đếm** (atomic) |
> | **List** | `LPUSH`, `RPUSH`, `LRANGE` | Hàng đợi, timeline mới nhất |
> | **Hash** (map) | `HSET`, `HGET` | Lưu object theo field (vd giỏ hàng), sửa từng field |
> | **Set** | `SADD`, `SISMEMBER` | Tập duy nhất (vd user đã like) |
> | **Sorted Set** | `ZADD`, `ZRANGE` | **Bảng xếp hạng (leaderboard)**, rate limiting theo thời gian |
> | **Stream** | `XADD`, `XREADGROUP` | Log sự kiện, messaging |
> | Khác | Bitmap, HyperLogLog, Geo, JSON, Vector set | Đếm unique xấp xỉ, vị trí, vector search |
>
> **Persistence thực tế:**
> - **RDB**: snapshot định kỳ.
> - **AOF** (Append Only File): ghi log mọi lệnh. Mặc định `appendfsync everysec`, tức **fsync mỗi giây**: nhanh, nhưng **có thể mất tối đa ~1 giây** dữ liệu khi crash. `always` thì an toàn hơn nhưng chậm.
> - → Việc ghi xuống đĩa **thường là bất đồng bộ** so với phản hồi cho client.
>
> **Replication & failover:**
> - Redis đã **đổi thuật ngữ** "slave" thành **"replica"** từ bản **5.0**.
> - **Bầu master mới** được thực hiện tự động bởi **Redis Sentinel** (khi không dùng cluster) hoặc cơ chế failover của **Redis Cluster**.
> - Vì replication **bất đồng bộ**, khi failover **có thể mất các write vừa được xác nhận**. Lệnh `WAIT` giảm rủi ro nhưng không biến Redis thành hệ nhất quán mạnh.
> - Đọc từ replica có thể thấy **dữ liệu hơi cũ** (replication lag).
>
> **Về hạn chế "số node cố định":** **Redis Cluster** chia key thành **16.384 hash slot**, và hỗ trợ **resharding online**: thêm node rồi **di chuyển slot** sang (`redis-cli --cluster reshard`), không cần dừng hệ thống. Các dịch vụ managed (ElastiCache, Memorystore, Azure Cache) cũng hỗ trợ scale shard online. Hạn chế trong bài giảng đúng với kiểu **sharding phía client** (hash mod N) kèm persistence: đổi N thì dữ liệu đã lưu nằm sai node, phải **di chuyển dữ liệu**.
>
> **Memcached vẫn có chỗ đứng:** Memcached **đa luồng**, đơn giản, rất hiệu quả cho cache **string thuần** với tải cực lớn. Redis thực thi lệnh trên **một luồng chính** (từ 6.0 có **I/O threads** cho mạng), nên thường scale bằng **nhiều shard**. Vì vậy "không có lý do chọn Memcached" là nhận định **hơi mạnh**, nhưng với đa số dự án mới thì Redis (hoặc **Valkey**) đúng là lựa chọn mặc định. Lưu ý về giấy phép Redis: xem [bài 18](18-services-platform-products-roadmap.md).

---

## 💡 Ý chính

> - **Redis ra đời sau Memcached**, **lấp mọi khoảng trống** và **thêm nhiều tính năng**, làm được mọi thứ Memcached làm **và hơn thế**. Dự án mới → **dùng Redis**. **Mọi điều đã học về Memcached vẫn đúng** với Redis.
> - **① Key → cấu trúc dữ liệu**: value có thể là **list, sorted set, map…** (Memcached chỉ là **blob**). Ví dụ append vào list 10.000 phần tử: Memcached phải **lấy cả list về, thêm, ghi lại cả list** (latency cao); Redis **chỉ append một phần tử**.
> - **② Data store**: Redis **ghi dữ liệu xuống đĩa** → **backup** được, **restart node hay cả cluster** thì **nạp sẵn** từ đĩa/backup, **không phải warm-up lại**.
> - **③ Scalability**: **phân vùng** key giữa các **master** như Memcached (thao tác song song), **thêm** **slave** cho mỗi master. Replication **bất đồng bộ** (đồng bộ thì giảm performance; vì là **cache** nên async **là đủ**, latency tốt). Master sập → **bầu slave làm master** nhanh → **high availability**; đọc từ slave → **phân tải đọc**.
> - **④ Messaging queue**: sẽ bàn sau.
> - **Hạn chế**: ở **data store mode**, số node **gần như cố định**; **cache mode** thì thêm/bớt node **linh hoạt**.
> - **Kết luận**: cài đặt **phức tạp hơn một chút**, nhưng **tốt hơn Memcached về mọi mặt** → **lựa chọn đúng cho mọi yêu cầu caching**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "If you have an **(indistinct)** caching requirement" | If you have an **object** caching requirement | Đoạn nghe không rõ; theo ngữ cảnh chuỗi bài là **object caching** |
| "**Memcache**" (xuyên suốt) | **Memcached** | Tên sản phẩm đúng |
| "**many mode** features" / "one **mode** element" / "**many mode** slaves" / "**mode** read load" / "slightly **mode** complex"… | **more** | Nghe nhầm "more" thành "mode" (lặp lại nhiều lần) |
| "So, it does fill all the gaps, **that** were there" | it fills all the gaps **that** were there | Thừa dấu phẩy |
| "**and it does and it does** much more" | and it does much more | Lặp |
| "So, in Memcache data structures **could have been strings**" | In Memcached, values **would typically be** strings | Dùng sai thì |
| "But, here **you store, you can store** lists" | Here you can store lists | Nói vấp |
| "**these kind** of operations" | **these kinds** of operations | Sai số ít/nhiều |
| "**A better way to do this is how we can do it in Redis, that** instead of…" | A better way is **the Redis way**: instead of… | Câu lủng củng |
| "store data on a **disc**" | on **disk** | Chính tả |
| "**whatever is being whatever we** are writing on cache, it also gets **return** on disc **as well as synchronously**" | whatever we write to the cache **also gets written to disk** | Nói vấp; nghe nhầm "return" → "written"; cụm "as well as synchronously" không rõ nghĩa, thực tế Redis ghi đĩa **bất đồng bộ** (xem phần Bổ sung) |
| "**Now we compare it** with Memcache" | **If we compare it** with Memcached | Thiếu liên từ |
| "**Well let's say**" | **Let's say** | Nghe nhầm |
| "Memcache will allow parallel operations **for key one. We can go to master one for key two. We can go to master two like that in Redis also we can do that.**" | Memcached allows parallel operations: **for key one we go to master one, for key two we go to master two**. Redis can do the same. | Ngắt câu sai làm lệch nghĩa |
| "**or we can read** something" | or **read** something | Thừa |
| "**what additionally Redis adds**" | **what Redis additionally adds** | Sai trật tự |
| "added to **it's** slaves" | added to **its** slaves | Sai chính tả sở hữu cách |
| "**remember**, this is a caching solution" | **Remember**, this is a caching solution | Thiếu viết hoa đầu câu |
| "**and we use it** in data store mode **because**" | and we use data store mode **only because** | Diễn đạt cho rõ ý |
| "**So coming back to the replication**, each master **whatever it has** gets replicated" | Coming back to replication, **whatever each master has** gets replicated | Sai trật tự |
| "go to one of these **slave**" | one of these **slaves** | Sai số ít/nhiều |
| "This is something that we **discuss** a little later" | we **will discuss** a little later | Sai thì |
| "**the number of nodes kind of become** fixed" | the number of nodes **kind of becomes** fixed | Sai chủ-vị |
| "**But when we are in cache, cache mode**" | But in cache mode | Lặp |
| "it is the right option to go for **Whenever** you have" | …to go for **whenever** you have… | Viết hoa sai giữa câu |
| "**installation setting up of cluster**" | **installation, setting up the cluster** | Thiếu dấu phẩy |
| "it is **every in every way** better than Memcache" | it is **in every way** better than Memcached | Nói vấp |
