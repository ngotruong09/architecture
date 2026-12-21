# Database Partitioning (phân vùng cơ sở dữ liệu): Horizontal Partitioning

**Database partitioning** được dùng để đạt **khả năng scale cực cao (extreme scalability)**.

Bài này đi theo thứ tự:
1. **Bối cảnh**: khi nào cần database partitioning?
2. **Database partitioning là gì** và **làm như thế nào**?

---

## 1. Bối cảnh: giới hạn của Vertical Partitioning

### Nhắc lại Vertical Partitioning (bài Microservices)

- Ta đã **phân vùng dọc (vertical partitioning)** hệ thống thành **các domain**, và **tách cả database** theo domain.
- Đó **cũng là một kiểu database partitioning**, nhưng **dựa trên domain hoặc chức năng** của hệ thống.
- Mỗi domain có **service và database hoàn toàn độc lập** với domain khác.

### Vertical partitioning có giới hạn

- Nếu business logic chia được thành **10 domain**, thì hệ thống chỉ scale được khoảng **10 lần**, ít hơn hoặc nhiều hơn một chút.
- 👉 **Khả năng scale nhờ vertical partitioning bị giới hạn** bởi **số domain**.

### Khi vertical partitioning không đủ

- Hệ thống **trở nên phổ biến** và **tải cực lớn**.
- **Database vẫn bị quá tải nghiêm trọng** dù **đã vertical partitioning**.
- 👉 Lúc này **Horizontal partitioning** (phân vùng ngang) của database **mới vào cuộc**.

---

## 2. Horizontal Partitioning là gì?

- Bắt đầu từ **một database cụ thể**, ví dụ **Order database**.
- Giả sử **đã vertical partitioning**, nhưng **Order DB vẫn quá tải** nên cần phân vùng tiếp.
- **Chia dữ liệu của order domain thành các tập dữ liệu nhỏ hơn (smaller data sets)**, đặt trên **các node khác nhau**.
- **Node 1, Node 2, Node 3 gộp lại** chính là **toàn bộ dữ liệu** trước đây nằm trên **một máy**.

```
                     ┌─────────────────────┐
   TRƯỚC:            │   Order DB (1 máy)  │   ← quá tải
                     └─────────────────────┘

   SAU:   ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
          │ Node 1       │ │ Node 2       │ │ Node 3       │
          │ (1 phần data)│ │ (1 phần data)│ │ (1 phần data)│
          └──────────────┘ └──────────────┘ └──────────────┘
           └────────── gộp lại = toàn bộ Order data ─────────┘
```

> 📝 Vertical partitioning **tách theo domain** (các bảng khác nhau sang DB khác nhau). Horizontal partitioning **tách các dòng (row) của cùng một bảng** sang nhiều node. Horizontal partitioning còn gọi là **sharding**.

Có **hai cách** phân vùng ngang:
1. **Range partitioning** (phân vùng theo khoảng)
2. **Hash partitioning** (phân vùng theo hàm băm)

---

## 3. Range Partitioning (phân vùng theo khoảng)

### Cách làm

- Ví dụ phân vùng bảng **order** (hoặc order line, customer order).
- **Dựa vào primary key**, giả sử là **số nguyên** từ **1 đến một số hữu hạn rất lớn**.
- **Chia theo khoảng ID**:

| Khoảng Order ID | Node |
|---|---|
| 1 – 100 | **Node 1** |
| 101 – 200 | **Node 2** |
| 201 – 300 | **Node 3** |

- Đây chỉ là số nhỏ để minh họa. Thực tế có thể là **1 – 1 triệu** ở Node 1, **1 triệu – 2 triệu** ở Node 2, v.v.

### Logic định tuyến (routing)

Khi **insert hoặc truy vấn** dữ liệu, cần **đặt logic này ở đâu đó** để biết request đi tới node nào:

| Thao tác | Order ID | Đi tới |
|---|---|---|
| Insert | **50** | **Node 1** |
| Insert | **256** | **Node 3** |
| Update | **193** | **Node 2** |

```
   Order ID ──► [ Routing logic: ID thuộc khoảng nào? ] ──┬──► Node 1 (1–100)
                                                          ├──► Node 2 (101–200)
                                                          └──► Node 3 (201–300)
```

### Khả năng scale

- Nếu chia Order DB thành **100 partition**, thì **có thể scale Order DB khoảng 100 lần**.

### Độ phức tạp

- **Ban đầu** trông **logic và dễ**.
- **Phức tạp** khi:
  - **Một node bị sập**, hoặc
  - **Tăng hay giảm số node**: khi đó **phải thay đổi cách chia khoảng** và **di chuyển dữ liệu**.
- Phần này **chưa đi sâu** ở đây. Trước hết cần hiểu **mục tiêu** của partitioning.

---

## 4. Cái giá: mất ACID transaction, kể cả trong cùng một domain

### So sánh các mức mất ACID

| Mức phân vùng | ACID transaction |
|---|---|
| **Một DB duy nhất** | ✅ Mọi transaction |
| **Vertical partitioning** (microservices) | ❌ Mất ACID **giữa các domain** (ví dụ order và inventory). ✅ **Trong cùng domain** thì vẫn ACID được |
| **Horizontal partitioning** | ❌ Mất ACID **ngay cả trong cùng domain**, giữa các record nằm trên **các node khác nhau** |

### Chi tiết

- **ACID trên một record ở Node 1**: ✅ được.
- **Sửa 10 order record trong một transaction**, và chúng **nằm trên các node khác nhau**: ❌ **không ACID được**.
- Dù vẫn dùng **RDBMS**, giờ đây là **RDBMS nhiều node (multi-node)**, nên **không còn ACID xuyên node**.
- Chỉ ACID được nếu **mọi record nằm trên cùng một node**, và **phải có đảm bảo** điều đó.

### Hệ quả

- Kiểu phân vùng này **thường không phổ biến với RDBMS**, vì RDBMS **nổi tiếng nhờ ACID transaction**, mà ở đây ta **từ bỏ ACID**.
- Phải **xử lý transaction trong logic ứng dụng** và **chấp nhận eventual consistency**.

---

## 5. NoSQL và RDBMS với partitioning

### NoSQL databases

- Loại database dùng phân vùng ngang **thường là NoSQL**.
- **NoSQL tự phân vùng dữ liệu cho bạn**: chỉ cần **chỉ định tiêu chí phân vùng (partition key)**, NoSQL **tự lo phần còn lại**.
- **NoSQL ra đời chính là để cung cấp kiểu phân vùng này.**

### RDBMS hiện đại

- **Gần đây**, RDBMS **cũng bắt đầu hỗ trợ auto-sharding hoặc auto-partitioning**.
- Cần **đọc tài liệu của RDBMS** để biết:
  - **Kiểu partitioning** mà nó hỗ trợ.
  - **Mức hỗ trợ** khi **tăng hoặc giảm số node**, hoặc khi **một node bị sập**.

> Với range partitioning, **phần lớn sẽ dùng NoSQL**. Đổi lại, database **scale tốt hơn rất, rất nhiều**, với cái giá là **mất ACID transaction**.

---

## 6. Hash Partitioning (phân vùng theo hàm băm)

### Cách làm

Vẫn phân vùng bảng order **dựa trên Order ID** (primary key), nhưng **thay vì theo khoảng** thì **dùng hàm băm**:

1. Lấy **ID**, ví dụ **36**.
2. **Tính hash(36)** bằng một thuật toán băm.
3. Áp dụng **phép chia lấy dư (modulo)** cho **số node**: `hash(36) mod 3`.
4. **Kết quả quyết định node** chứa dữ liệu.
   - Giả sử kết quả trỏ tới **Node 3**, thì **insert order vào Node 3**.

```
   node = hash(order_id) mod N        (N = số node)

   order_id = 36 ──► hash(36) ──► mod 3 ──► Node 3
```

- Áp dụng **cho mọi thao tác**: **get**, **update**, **delete** theo Order ID đều dùng **hash + modulo** để tìm node.
- Từ đây, nói **"hashing"** thì **ngầm hiểu có cả modulo**.

> 📝 Lưu ý kỹ thuật: `x mod 3` cho kết quả **0, 1, 2**, không phải 1, 2, 3 như giảng viên nói. Ba giá trị này ánh xạ vào 3 node.

### Thực tế: dùng Consistent Hashing

- **Modulo** ở đây **chỉ để dễ hiểu** rằng thuật toán băm có thể **phân phối dữ liệu lên nhiều node**.
- **Thực tế không dùng modulo trực tiếp như vậy**, mà dùng:
  - **Consistent hashing** (băm nhất quán), hoặc
  - **Biến thể nâng cao hơn** của consistent hashing.
- **Lý do**: khi **một node sập** hoặc **thêm node mới**, cần **cân bằng lại (rebalance) dữ liệu**, và consistent hashing giúp **giảm tối thiểu lượng dữ liệu phải di chuyển**.

> 📝 **Bổ sung, ngoài bài giảng:** với `hash mod N`, khi N đổi từ 3 thành 4 thì **hầu hết key đổi node** và phải di chuyển gần như toàn bộ dữ liệu. Với **consistent hashing**, chỉ khoảng **1/N** số key phải di chuyển.

---

## 7. So sánh Range và Hash Partitioning

| Tiêu chí | **Range partitioning** | **Hash partitioning** |
|---|---|---|
| **Cách chia** | Theo **khoảng giá trị** của key | Theo **hash(key)** (mod N hoặc consistent hashing) |
| **Độ đơn giản** | Dễ hiểu, dễ hình dung | Cần thuật toán băm |
| **Thêm/bớt node** | Phải **chia lại khoảng**, phức tạp | Consistent hashing giúp **giảm di chuyển dữ liệu** |
| **Khả năng scale** | Rất cao | Rất cao |
| **ACID xuyên node** | ❌ Mất | ❌ Mất |

> 📝 **Bổ sung, ngoài bài giảng:** range partitioning thuận tiện cho **truy vấn theo khoảng** (range query), nhưng dễ bị **hot spot**: ví dụ ID tăng dần thì mọi insert mới dồn vào node cuối. Hash partitioning **phân phối đều hơn**, nhưng range query phải hỏi mọi node.

---

## 8. Lợi ích và cái giá

### Lợi ích

- Dữ liệu được **chia trên nhiều node**, nên **update và insert đều rất scalable**, vì **không còn phụ thuộc vào một máy**.
- Có thể chia dữ liệu trên **bao nhiêu máy cũng được**. Ví dụ bảng order **cực lớn** thì có thể dùng **1.000 database node**.
- Áp dụng **như nhau** cho cả **range** và **hash partitioning**.

### Cái giá

1. **Mất ACID transaction** (riêng của database partitioning).
2. **Vận hành phức tạp hơn**. Điều này **không riêng gì partitioning**: **mọi kỹ thuật scale** đều **thêm phần cứng, thêm máy, thêm độ phức tạp cho kiến trúc**.
   - 👉 **Đây là cái giá không tránh được** nếu muốn scale hệ thống.

---

## 9. Khi nào dùng Database Partitioning?

> 💡 **Ý chính:**
> - Dùng **horizontal database partitioning** khi cần **khả năng scale cực cao** và **vertical partitioning một mình không giải quyết được** bài toán scale database.
> - Chia **các row của cùng một bảng** sang nhiều node, theo **range** (khoảng key) hoặc **hash** (thực tế dùng **consistent hashing** để giảm di chuyển dữ liệu khi thêm/bớt node).
> - Lợi ích: **tải ghi và đọc scale gần như không giới hạn** (100, thậm chí 1.000 node).
> - Cái giá: **mất ACID ngay trong cùng domain**, phải dùng **eventual consistency**, và **vận hành phức tạp hơn**.
> - Thường dùng **NoSQL** (vốn sinh ra cho việc này). Một số RDBMS hiện đại cũng hỗ trợ **auto-sharding**.

---

### Ghi chú sửa lỗi transcript
- "**asset** transaction" → "**ACID** transaction".
- "auto-**charting**" → "auto-**sharding**".
- "**ID BMS** documentation" → "**RDBMS** documentation".
- "hash **partnering**" → "hash **partitioning**".
- "**idea** of orders" → "**ID** of orders".
- "**module** operator" → "**modulo** operator".
- "modulo three … one of the three numbers out of **1, 2, 3**": về kỹ thuật, `mod 3` cho **0, 1, 2**.
- "1 to 100 → node 1, 100 to 200 → node 2": các khoảng nên **không chồng lấn**, ví dụ 1–100, 101–200, 201–300.
