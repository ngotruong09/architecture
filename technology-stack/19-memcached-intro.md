# Bài 19: Memcached: object caching

> Sản phẩm đầu tiên cho **object caching** trong [lộ trình lớp services](18-services-platform-products-roadmap.md): **Memcached**, một giải pháp **rất phổ biến** để **cache object**. Bài này xem **khi nào cần cache object**, **vì sao cache trong memory của service không scale**, Memcached **lưu gì**, **TTL** và **cơ chế eviction**.

---

## 1. Nhu cầu cache object có thể xuất hiện ở BẤT CỨ ĐÂU

| Lớp | Cache gì? |
|---|---|
| **Web application layer** | **Session object** |
| **Service layer** | Object **đã tạo ra**, hoặc **sau một phép tính lâu**, hoặc **sau khi lấy dữ liệu từ database** |

### Khi nào NÊN cache một object?

| Điều kiện | |
|---|---|
| Object **được cần / truy cập thường xuyên** | ✓ |
| Dữ liệu của nó **không bị sửa thường xuyên**, tức **không nhanh bị cũ (stale)** | ✓ |

> Xem thêm: [caching cho scalability](../scalability/17-caching-for-scalability.md), [cache dữ liệu động](../system-performance/32-dynamic-data-caching.md).

---

## 2. Cách KÉM scale: cache ngay trong memory của service

```
   Request (key K) ──► Node 1: tính object (đắt, lấy từ DB) ──► cache K trong RAM Node 1
   Request (key K) ──► Node 2: KHÔNG có K ──► TÍNH LẠI  ──► cache K trong RAM Node 2
   Request (key K) ──► Node 3: KHÔNG có K ──► TÍNH LẠI  ──► cache K trong RAM Node 3

   ┌──────────┐   ┌──────────┐   ┌──────────┐
   │  Node 1  │   │  Node 2  │   │  Node 3  │
   │ cache: K │   │ cache: K │   │ cache: K │   ◄── CÙNG key K lưu 3 LẦN
   └──────────┘   └──────────┘   └──────────┘
```

- Một trong những cách **kém scale** để cache dữ liệu là **cache ngay trong memory của service**.
- Giả sử service có **3 node**. Khi một node **tính ra một object** (tốn kém vì phải **lấy từ database**), nó **cache object đó trong memory của nó**, để **lần sau** request đến **node này** thì **trả object thẳng từ cache**.
- Cách này **ổn nếu chỉ có một node**. Nhưng khi có **nhiều node**, cách này **có vấn đề**:

| # | Vấn đề | Giải thích |
|---|---|---|
| ① | **Ít cache hit hơn** | Nếu request cho **cùng dữ liệu** đi tới **node khác**, node đó **phải tính lại object** |
| ② | **Trùng lặp dữ liệu theo key** (key-data duplication) | **Cùng một key** được lưu ở **nhiều node**, **tốn kém** so với cách Memcached lưu dữ liệu |

---

## 3. Memcached: CACHE TẬP TRUNG

```
   ┌──────────┐   ┌──────────┐   ┌──────────┐
   │  Node 1  │   │  Node 2  │   │  Node 3  │
   └────┬─────┘   └────┬─────┘   └────┬─────┘
        └──────────────┼──────────────┘
                       ▼
             ┌───────────────────┐
             │     MEMCACHED     │   ◄── CACHE TẬP TRUNG: key K lưu 1 LẦN,
             │  key → value      │       mọi node đều đọc được
             └───────────────────┘
```

- **Memcached là cache tập trung (centralized cache)**.
- **Mọi node đều kết nối tới Memcached** và **lưu dữ liệu ở đó** **như thể đó là cache của chính nó**.

---

## 4. Memcached lưu gì?

| Đặc điểm | Chi tiết |
|---|---|
| **Dạng lưu** | **Cặp key-value** |
| **Value** | Lưu dạng **blob**. Memcached **không quan tâm** chính xác ta lưu gì, **lưu gần như mọi thứ** |
| **Thường dùng để lưu** | **String** |
| **Kích thước value** | **Lưu được dữ liệu kích thước bất kỳ**, không giới hạn. **Trước đây** có **giới hạn 1 MB**, **giờ cấu hình được** |

### Không nên lưu object LỚN vào cache

```
   Cache có dung lượng cố định:

   value NHỎ:  [k1][k2][k3][k4][k5][k6][k7][k8][k9][k10]...  ──► NHIỀU key ──► cache hit CAO
   value LỚN:  [   k1   ][   k2   ][   k3   ]                ──► ÍT key    ──► cache hit THẤP
```

- **Không nên dùng bất kỳ cache nào** cho **object lớn**, vì cache sẽ **nhanh chóng đầy** các object **rất lớn**, và ta chỉ **lưu được rất ít object**.
- **Thông thường**, yêu cầu với cache **không phải như vậy**: ta muốn **lưu càng nhiều key càng tốt**.
- Value **lớn** → **không lưu được nhiều key** → **cache hit giảm**.
- **Ngoại lệ**: nếu **use case** là **lưu rất ít key** mà **value lớn**, thì **cứ lưu value rất lớn**.

---

## 5. TTL (Time-To-Live)

- Có thể **đặt TTL** cho **từng mục dữ liệu**.
- Khi **đưa một cặp key-value** vào Memcached, ta **quyết định** dữ liệu này **sống bao lâu** trong Memcached.
- **Nói chính xác**, TTL cho Memcached biết **sau bao lâu** thì nên **coi dữ liệu là cũ (stale)**.

---

## 6. Eviction: khi Memcached HẾT MEMORY

```
   Memcached hết memory
          │
          ▼
   ① Loại bỏ dữ liệu ĐÃ HẾT HẠN (biết nhờ TTL)
          │  vẫn chưa đủ chỗ?
          ▼
   ② Loại bỏ dữ liệu ÍT ĐƯỢC DÙNG GẦN ĐÂY NHẤT (LRU: Least Recently Used)
```

- **Khi hết memory**, Memcached **loại bỏ (evict)** một số dữ liệu. Thứ tự:

| Thứ tự | Loại bỏ | Cách biết |
|---|---|---|
| ① | **Dữ liệu đã hết hạn** (expired) | Nhờ **giá trị TTL** |
| ② | **Dữ liệu ít được dùng gần đây nhất** | Phương pháp **LRU** (Least Recently Used) |

> Bài tiếp theo sẽ đi sâu hơn vào **kiến trúc Memcached**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Giới hạn thực tế của Memcached:**
>
> | Thông số | Giá trị |
> |---|---|
> | **Kích thước key** | Tối đa **250 byte** |
> | **Kích thước item** | Mặc định **1 MB**, chỉnh bằng tham số **`-I`** (vd `-I 5m`), tối đa **1 GB**. Item lớn tốn bộ nhớ không hiệu quả, nên giữ nhỏ |
> | **TTL** | Tính bằng giây. Giá trị **≤ 30 ngày** được hiểu là **thời gian tương đối**; lớn hơn thì hiểu là **Unix timestamp tuyệt đối**. `0` = không hết hạn (chỉ bị LRU đẩy ra) |
>
> **Cơ chế eviction chi tiết hơn:**
> - Memcached dùng **slab allocator**: bộ nhớ chia theo **slab class**, mỗi class chứa item cùng cỡ.
> - **LRU được tính riêng cho từng slab class**, từ bản 1.5 là **segmented LRU** (HOT/WARM/COLD).
> - Item hết hạn bị dọn theo kiểu **lười (lazy)**: khi có `get` trúng item đó, hoặc khi **LRU crawler** chạy nền quét tới.
>
> **"Cache tập trung" không có nghĩa là một máy.** Memcached thường chạy **nhiều node**. **Client** dùng **consistent hashing** để biết key nào nằm ở node nào; các node Memcached **không biết nhau** và **không replicate**.
>
> **Pattern dùng phổ biến: cache-aside**
>
> ```
>  value = cache.get(key)
>  if value is None:                 # cache miss
>      value = db.query(...)         # tính toán / lấy từ DB
>      cache.set(key, value, ttl=300)
>  return value
> ```
>
> **Cẩn thận:**
> - **Cache stampede**: nhiều request cùng miss một key "nóng" và cùng đập vào DB một lúc.
> - **Invalidation** khi dữ liệu đổi (xem [thách thức của caching](../system-performance/33-caching-challenges.md)).
> - **Session object**: Memcached **không lưu bền** và **không replicate**, nên node sập là **mất session**. Nhiều hệ thống chọn **Redis** cho session.

---

## 💡 Ý chính

> - **Memcached**: giải pháp **rất phổ biến** để **cache object**. Nhu cầu cache có ở **mọi nơi**: **web app** (session object), **service** (object tính lâu hoặc lấy từ DB). Nên cache object **truy cập thường xuyên** mà **ít bị sửa** (không nhanh stale).
> - **Cache trong memory của service** **kém scale** khi có nhiều node: **① ít cache hit** (request sang node khác phải tính lại), **② trùng lặp dữ liệu** (cùng key lưu ở nhiều node).
> - **Memcached là cache tập trung**: mọi node kết nối tới và dùng **như cache của chính mình**.
> - Lưu **key-value**, value là **blob** (lưu gì cũng được, thường là **string**). **Kích thước value không giới hạn** (trước kia 1 MB, nay cấu hình được), **nhưng** không nên lưu object lớn: **ít key → cache hit giảm**. Trừ khi use case là **ít key, value lớn**.
> - **TTL** cho từng mục dữ liệu: sau bao lâu thì coi dữ liệu là **stale**.
> - **Hết memory** → evict **dữ liệu hết hạn** (theo TTL) trước, rồi tới **dữ liệu LRU**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**either** after long computation **or we have created them** after fetching data" | either after a long computation or after fetching data from the database | Lặp cấu trúc |
| "**and** their data is not modified very frequently" | **and if** their data is not modified frequently | Thiếu liên từ điều kiện |
| "**Now this problem works** if this is a single node" | **This approach works** if there is a single node | Dùng sai từ |
| "**One, we will have less cached**" | **First, we will have fewer cache hits** | Nghe nhầm / nói thiếu |
| "**now this node** will have to recompute" | **that node** will have to recompute | Sai đại từ chỉ định |
| "if we **compared** it to how Memcached stores" | if we **compare** it to… | Sai thì |
| "**So like we said, that** we can store objects" | **As we said,** we can store objects | Văn nói |
| "**And the value that is stored in Memcached, it is** stored as a blob" | The value is stored as a blob | Thừa đại từ |
| "**There used to be actually, 1 MB limit**" | There **actually used to be a** 1 MB limit | Sai trật tự, thiếu mạo từ |
| "we'll not be able to store **large number** of keys" | **a large number** of keys | Thiếu mạo từ |
| "But if our **use cache** is such" | if our **use case** is such | Nghe nhầm |
| "**So let me add those points.**" | (bỏ) | Lời thao tác trên slide |
| "TTL values, **for each data**" | for **each data item** | "data" không đếm được |
| "**this will tell in how much time** Memcached should consider" | this tells Memcached **after how much time** it should consider… | Sai cấu trúc |
| "**Now what data it evicts?**" | **Which data does it evict?** | Sai trật tự câu hỏi |
| "**Expired data, it will know** through TTL values" | It **identifies** expired data through TTL values | Câu đảo |
| "which is **called as** LRU method" | which is **called the** LRU method | "called as" là văn nói Ấn Độ |
| "**look into a little bit more into**" | look **a little more into** | Lặp "into" |
