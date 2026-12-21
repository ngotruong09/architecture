# Bài 32: Amazon DynamoDB: key-value store, primary key, partition key & sort key

> Database đầu tiên trong [lộ trình distributed database](28-datastore-products-roadmap.md): **Amazon DynamoDB**, đại diện cho loại **key-value**. Bài này xem **mô hình dữ liệu**, **vì sao dùng DynamoDB**, **API**, và **primary key** gồm **partition key + sort key**. Kiến trúc chi tiết để bài sau.

---

## 1. DynamoDB là gì?

| Đặc điểm | Chi tiết |
|---|---|
| **Loại** | **NoSQL database** có trên **AWS cloud** |
| **Mô hình** | **Key-value data store** |
| **Record** | Mỗi record trong bảng DynamoDB **được định danh bằng một key**, và **có một value gắn với key đó** |
| **Value** | Là **hộp đen (black box)** với DynamoDB → vì vậy gọi là **key-value data store** |
| **Định dạng value** | **JSON**, **XML**, **bất cứ thứ gì** muốn đưa vào bảng làm value |
| **Schema** | **Tự do (free schema)** |

---

## 2. Lý do ① dùng DynamoDB: lưu THẲNG object, không chuyển đổi định dạng

```
   Java object (cấu trúc lồng nhau phức tạp)
        │
        │  JSON library
        ▼
   { "id": 1001, "name": "...", "variants": [ {...}, {...} ], ... }
        │
        │  ID của object ──► KEY
        │  TOÀN BỘ object ──► VALUE (dạng JSON / XML)
        ▼
   DynamoDB

   ✗ KHÔNG cần chuyển object ──► dạng bảng/cột CHUẨN HÓA của RDBMS
   ✓ Schema tiến hóa TỰ DO: đổi Java object KHÔNG cần đổi database
```

- Ví dụ có **Java object** với **cấu trúc lồng nhau phức tạp**:
  - **chuyển thành JSON**, rồi **đưa thẳng vào** làm key-value,
  - **ID của object** trở thành **key**, **toàn bộ object** trở thành **value**,
  - value ở dạng **biểu diễn JSON** hoặc **XML**. **JSON** **phổ biến** và **nhẹ nhất**, nên là **lựa chọn phù hợp nhất**.
- **Được gì** với kiểu schema này:
  - **Không phải chuyển** Java object sang **dạng bảng–cột chuẩn hóa của RDBMS**.
  - Lấy **toàn bộ object**, dùng **thư viện JSON** chuyển sang JSON, rồi **đưa vào DynamoDB**.
  - **Không phải lo schema**. Schema **tiến hóa tự do**: **sửa Java object** thì **không phải sửa database**.
- → **Một động lực** dùng DynamoDB: **đưa thẳng Java object vào database**, **tránh được** việc **chuyển định dạng** từ object sang RDBMS.

---

## 3. Lý do ② (quan trọng hơn): SCALABILITY rất cao + AVAILABILITY rất cao

- **Đó có phải lý do duy nhất không?** **Không**.
- Lý do khiến DynamoDB **đặc biệt**: **scalability rất cao**, **đi kèm availability**. **Availability cực kỳ cao**.
- **Điểm mấu chốt**: DynamoDB đem lại **availability rất cao cùng với scalability cao**. Hai điều này sẽ bàn khi xem **kiến trúc** (bài sau).

---

## 4. Hình dung bảng DynamoDB như HASH MAP

```
   Java HashMap                          DynamoDB table
   ────────────                          ──────────────
   • trong MEMORY                        • PERSISTENT (lưu đĩa, đọc lại được)
   • trên 1 máy                          • PHÂN TÁN (distributed):

                                           ┌─────── HASH TABLE lớn ───────┐
                                           │ k1:v1  k2:v2  k3:v3  k4:v4 … │
                                           └──────────────┬───────────────┘
                                                 chia thành nhiều phần
                                     ┌────────────────┼────────────────┐
                                     ▼                ▼                ▼
                                  Node A           Node B           Node C
                                  k1:v1, k4:v4     k2:v2            k3:v3, ...
```

- Có thể hình dung **bảng DynamoDB** **giống hash map**, **y hệt hash map trong Java**.

| Khác biệt | Java HashMap | DynamoDB |
|---|---|---|
| **Lưu ở đâu** | **Trong memory** | **Persistent**: **lưu trên đĩa**, sau đó **đọc lại từ đĩa** được |
| **Phân tán?** | Không | **Có**: toàn bộ cặp key-value (hình dung như **một hash table**) được **chia thành nhiều phần**. **Một số cặp key-value** nằm trên **một số node**, **các cặp khác** nằm trên **node khác** |

---

## 5. API

| API | Ghi chú |
|---|---|
| **put** | Vì là hash table nên API **rất đơn giản**, **hiển nhiên** |
| **get** | |
| **update** | |
| **delete** | |
| **query** | **Truy vấn hạn chế**: chỉ truy vấn dựa trên **các cột primary key**, thứ DynamoDB **biết tới** |

---

## 6. Primary key = PARTITION KEY + SORT KEY

### Ví dụ bảng

| **product_id** (partition key) | **size** (sort key) | ...value... |
|---|---|---|
| 1001 | L | {...} |
| 1001 | XL | {...} |
| 1002 | M | {...} |
| ... | ... | ... |

- Primary key của bảng DynamoDB **gồm hai phần**:

| Phần | Bắt buộc? | Ví dụ |
|---|---|---|
| **Partition key** | **Bắt buộc** | **product_id** (cột đầu tiên) |
| **Sort key** | **Tùy chọn**. Bảng **có thể có** hoặc **bỏ** sort key. Nhưng **nếu đã chọn có sort key** thì **phải chỉ định sort key cho mọi row** | **size** (cột thứ hai) |

- → **product_id + size** **cùng nhau** tạo thành **primary key**.

### Partition key: quyết định row nằm ở PARTITION nào

```
   product_id = 1001 ──hash──► Node X   ◄── MỌI row có partition key 1001
   product_id = 1001 ──hash──► Node X       đều về CÙNG node này,
   product_id = 1001 ──hash──► Node X       BAO NHIÊU row cũng vậy
   product_id = 1002 ──hash──► Node Y
```

- **Partition key** (product_id) **quyết định** một **row** sẽ **nằm ở partition nào**.
- Trong ví dụ, **hai row đầu** có **cùng partition key** → **cùng về một node**.
- **Mọi primary key** có partition key là **1001** đều **về node này**, **bao nhiêu row cũng vậy**.
- Partition key **chỉ có một attribute**.
- Partition key **được hash** để **xác định partition**. Thực tế dùng **consistent hashing**, một **cách hash nâng cao hơn một chút**. Nhưng **hình dung hashing là cách phân phối key** là **đủ để hiểu** chuyện gì đang diễn ra (xem [bài 20](20-memcached-architecture.md)).

### Sort key: SẮP XẾP các row trong một partition

```
   Node X (partition key = 1001), giả sử có 1.000 hay HÀNG TRIỆU row:
   ┌───────────────────────────────────────────────┐
   │ 1001 | A  │ 1001 | B  │ 1001 | C  │ ... │ 1001 | Z │   ◄── SẮP XẾP theo SORT KEY (size)
   └───────────────────────────────────────────────┘
                      ▲
            tìm 1 row cụ thể ──► BINARY SEARCH ──► NHANH
```

- **Sort key** làm gì? Với các record **cùng về một node**, chúng được **sắp xếp theo thứ tự sort key**, và điều này **rất hữu ích**.
- Ví dụ trên chưa thấy rõ, nhưng hãy **hình dung 1.000 row** có **cùng partition key** (cùng **product_id**). Chúng được **lưu trên cùng node**, **theo thứ tự của sort key** (ở đây là **size**).
- → **Dễ lấy một row cụ thể** khi có **nhiều row cùng partition key**.
- Nếu có **hàng triệu row** cùng partition key trên node đó, muốn **lấy một row hiệu quả** thì **sort key đóng vai trò**: vì các row **được giữ theo thứ tự sort key**, ta **dễ dàng tìm tới row cần** bằng **binary search**.
- → Đó là **lý do có sort key**. Sort key **xác định thứ tự** của một **item trong một partition**.

---

## 7. Range query trên sort key

```
   product_id = 1001  AND  size > 'C'  AND  size < 'L'
   ─────────────────       ─────────────────────────────
   chọn PARTITION          quét ĐOẠN LIÊN TIẾP đã sắp xếp
```

- Sort key còn cho phép **range query** trên **sort key**.
- Ví dụ: muốn lấy **sản phẩm ID 1001** với **mọi size từ A tới D**.
- Ví dụ có **L, XL**, nhưng giả sử size là **A, B, C, D… tới Z**, thì có thể nói: **product_id = 1001** và **size lớn hơn C, nhỏ hơn L**.
- → **Làm được range query**.

---

## 8. Thay đổi theo primary key là ATOMIC

- **Như mọi NoSQL database khác**, thay đổi trong DynamoDB **theo một primary key** (partition key + sort key) là **atomic**.
- Ví dụ **cập nhật sản phẩm** **product_id 1001, size L**: thay đổi **atomic**, **hoặc toàn bộ thay đổi thành công**, **hoặc toàn bộ thất bại**.

> Bài tiếp theo: **kiến trúc chi tiết** của Amazon DynamoDB.

---

> **📝 Bổ sung, ngoài bài giảng: chính xác hơn về DynamoDB**
>
> **Value không hoàn toàn là "hộp đen".** Một **item** trong DynamoDB gồm các **attribute có kiểu**: String, Number, Binary, Boolean, Null, **Map**, **List**, String/Number Set. Ngoài **key attribute** bắt buộc, các attribute khác **không cần khai báo trước** (schemaless).
> - Nên lưu object dưới dạng **Map** (DynamoDB tự chuyển JSON sang Map) thay vì **một chuỗi JSON**. Có Map thì mới **update từng field lồng nhau** (`SET address.city = :c`) và **lọc / chiếu (projection)** theo field được.
> - Giới hạn: **mỗi item tối đa 400 KB**.
> - Java có sẵn **DynamoDB Enhanced Client** (annotation `@DynamoDbBean`) để map object ↔ item tự động.
>
> **"Partition" không phải "node".**
> - Partition là **đơn vị lưu trữ** của DynamoDB, mỗi partition được **replicate sang 3 Availability Zone**.
> - Một partition chứa tối đa khoảng **10 GB** và chịu khoảng **3.000 RCU / 1.000 WCU**.
> - Một partition key **nóng (hot key)** có thể gây **throttling**. DynamoDB có **adaptive capacity** và tự **tách partition** theo tải ("split for heat"), nhưng vẫn nên chọn partition key có **độ phân tán cao** (vd user_id, không nên chọn `status`).
> - Các item cùng partition key gọi là **item collection**.
>
> **Query vs Scan:**
>
> | | **Query** | **Scan** |
> |---|---|---|
> | Điều kiện | **Bắt buộc** `partition key = ...`, sort key có thể dùng `=, <, <=, >, >=, BETWEEN, begins_with` | Không cần key |
> | Chi phí | Đọc **đúng một đoạn** đã sắp xếp → **rẻ, nhanh** | Đọc **toàn bộ bảng** → **đắt, chậm**. Tránh dùng trong luồng chính |
>
> Muốn truy vấn theo thuộc tính khác key: dùng **Global Secondary Index (GSI)** hoặc **Local Secondary Index (LSI)**.
>
> **Atomic và transaction:**
> - Mỗi thao tác ghi **một item** là atomic.
> - Có **conditional write** (`ConditionExpression`, vd chỉ ghi nếu `version = 5`, tức optimistic locking).
> - Có **atomic counter** (`ADD`).
> - Muốn atomic **nhiều item**: **`TransactWriteItems`**, tối đa **100 item**, ACID trong phạm vi một region.
>
> **Hiệu năng:** latency **một chữ số mili giây** ở mọi quy mô. Có **DAX** (cache in-memory) nếu cần **micro giây**. Hai chế độ tính tiền: **on-demand** và **provisioned** (+ auto scaling).

---

## 💡 Ý chính

> - **DynamoDB**: **NoSQL** trên **AWS**, **key-value store**. Mỗi record có **key** và **value**; value là **hộp đen** (JSON, XML…) → **schema tự do**.
> - **Lý do ①**: chuyển **Java object lồng nhau** thành **JSON**, **ID → key**, **cả object → value**. **Không phải chuyển** sang dạng bảng–cột chuẩn hóa của RDBMS; schema **tiến hóa tự do**.
> - **Lý do ② (quan trọng hơn)**: **scalability rất cao** cùng **availability cực kỳ cao** (bàn ở phần kiến trúc).
> - Hình dung bảng như **hash map Java**, nhưng **persistent** (lưu đĩa) và **phân tán** (các cặp key-value nằm trên nhiều node).
> - **API**: **put, get, update, delete**, và **query hạn chế** trên **cột primary key**.
> - **Primary key = partition key (bắt buộc, một attribute) + sort key (tùy chọn; nếu có thì mọi row phải có)**.
>   - **Partition key** được **hash** (thực tế **consistent hashing**) → quyết định **partition / node**. Mọi row **cùng partition key** về **cùng node**.
>   - **Sort key** **sắp xếp** các row trong partition → lấy row cụ thể bằng **binary search** dù có hàng triệu row; cho phép **range query** (vd product_id = 1001 và size > C, < L).
> - Thay đổi theo **một primary key** là **atomic**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "a **no sequel** database" (nhiều lần) | a **NoSQL** database | Nghe nhầm |
| "it has a value associated with **this**" | associated with **it** | Sai đại từ |
| "it is **called as** key value pair data store" | it is **called a key-value** data store | "called as" là văn nói Ấn Độ |
| "So it's **a free schema**" | It has **a free schema** | Dùng sai động từ |
| "**So Id will idea of the object** will become the key" | **The ID of the object** will become the key | Nghe nhầm |
| "RDBMS normalized format table column format" | RDBMS's normalized **table-and-column format** | Lặp |
| "one of the **motivation**" | one of the **motivations** | Sai số ít/nhiều |
| "**the way we can think of Amazon DB table says that** they're like hash maps" | **we can think of Amazon DynamoDB tables as** hash maps | Nghe nhầm |
| "**which can be, which we can think of** as a hash table. **This whole thing can be think of**" | which we can think of as a hash table | Nói vấp; "be think" sai |
| "gets split into **multiple values. Some values multiple key value pairs**" | gets split into **multiple parts** | Nói vấp |
| "other key value pairs **goes** on" | other key-value pairs **go** on | Sai chủ-vị |
| "The API of **Amazon DB**" | The API of **DynamoDB** | Nói tắt sai |
| "**dynamo DB**" | **DynamoDB** | Viết đúng tên |
| "**that is** the partition key. The second column **size column is** sort key" | product_id is the partition key; the second column, **size**, is the sort key | Văn nói |
| "in which partition a particular **goal**, a particular row" | a particular **row** | Nghe nhầm / tự sửa |
| "first two **row**, they have **same** partition key" | the first two **rows** have **the same** partition key | Sai số ít/nhiều; thiếu mạo từ |
| "**note**" (xuất hiện rất nhiều lần) | **node** | Nghe nhầm |
| "**On the hand.**" | **On the other hand,** | Thiếu từ |
| "**so let's have all these two records**" | **take these two records** | Nghe nhầm |
| "**role / roles**" (xuất hiện nhiều lần) | **row / rows** | Nghe nhầm |
| "**they can be the, we can easily get** to our role" | we can easily get to the row | Nói vấp |
| "Partition key **is hash** to determine" | Partition key **is hashed** | Sai dạng bị động |
| "then **that that that's** good enough" | that's good enough | Lặp |
| "Now here we have **L Excel**" | we have **L, XL** | Nghe nhầm "XL" thành "Excel" |
| "if they were like **sizes were like** A, B, C" | if the sizes were A, B, C… | Lặp |
| "Either complete change **we'll** go through" | Either the complete change **will** go through | Nghe nhầm |
