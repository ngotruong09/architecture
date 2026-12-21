# Khi nào dùng Range Partitioning, khi nào dùng Hash Partitioning?

Đã hiểu **hai kiểu horizontal partitioning** là **range** và **hash**. Bài này trả lời câu hỏi: **dùng kiểu nào ở đâu?**

> 💡 **Nhìn chung, lựa chọn phụ thuộc vào cách ta truy vấn (fetch) dữ liệu, tức là query pattern.**

Bài dùng **ví dụ đơn giản**. Chi tiết thực tế phức tạp hơn, nhưng ví dụ này đủ để hiểu ý chính.

- Ví dụ viết bằng **SQL** vì **dễ hiểu** và **phổ biến**.
- Với **NoSQL**, mỗi database có **ngôn ngữ truy vấn riêng**, nên câu query **sẽ khác** tùy database.

---

## 1. Range Partitioning: phù hợp với truy vấn theo khoảng

### Query pattern: tìm theo khoảng (range query)

```sql
SELECT * FROM order WHERE id > 150 AND id < 250;
```

- Giả sử dữ liệu nằm trên **1.000 node**.
- Dữ liệu có ID **từ 150 đến 250** nằm trên **2 node**: **Node 2** và **Node 3**.
- 👉 Để tìm khoảng **100 bản ghi** này, **chỉ cần ghé Node 2 và Node 3**.
- Nếu điều kiện là **150 đến 180**, có lẽ **chỉ cần ghé Node 2**.

```
   Range query: 150 < id < 250
   ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐       ┌──────────┐
   │ Node 1 │ │ Node 2 │ │ Node 3 │ │ Node 4 │  ...  │ Node 1000│
   │ 1–100  │ │101–200 │ │201–300 │ │301–400 │       │          │
   └────────┘ └───▲────┘ └───▲────┘ └────────┘       └──────────┘
                  └──── chỉ ghé 2 node ────┘
```

👉 **Khi tìm kiếm theo khoảng, nên chia dữ liệu theo range.**

### Range partitioning cũng hỗ trợ truy vấn theo key

```sql
SELECT * FROM order WHERE id = 150;
```

- **Vẫn làm được**, và **hiệu quả tương đương**.

---

## 2. Hash Partitioning: phù hợp với truy vấn theo key

### Query pattern: tìm theo key hoặc ID

```sql
SELECT * FROM order WHERE id = 150;
```

- Loại query này **làm được trên cả range và hash partitioning**.

### Nhưng hash partitioning không hỗ trợ tốt range query

- Muốn lấy bản ghi có **ID từ 150 đến 170**, phải chạy **khoảng 20 query riêng lẻ**:

```sql
SELECT * FROM order WHERE id = 150;
SELECT * FROM order WHERE id = 151;
SELECT * FROM order WHERE id = 152;
...
SELECT * FROM order WHERE id = 170;
```

- Database **có thể hỗ trợ hoặc không** việc **gộp (batch)** các query này, nhưng **về bản chất vẫn là các query riêng biệt**.
- **Mỗi query đi tới một node riêng**:
  - Có **1.000 node** thì **rất có thể 20 bản ghi nằm trên 20 node khác nhau**.
  - Vẫn có thể có vài ID **nằm chung một node**, nhưng **hash partitioning đảm bảo key được phân bố đều**, nên chúng thường bị tản ra.

```
   Range 150–170 trên hash partitioning:
   id=150 ──► hash ──► Node 742
   id=151 ──► hash ──► Node 18
   id=152 ──► hash ──► Node 503
   ...                          ← mỗi ID một node khác nhau, rất tốn kém
```

👉 **Không nên dùng range query trên hash partitioning**, vì nó **rất tốn kém (costly affair)**.

👉 Hash partitioning **chỉ phù hợp** khi **fetch, update, delete, insert dựa trên key**.

---

## 3. Range partitioning là "tập cha" của hash partitioning?

| Loại truy vấn | Range partitioning | Hash partitioning |
|---|---|---|
| **Theo key** (`id = 150`) | ✅ Được | ✅ Được |
| **Theo khoảng** (`id BETWEEN 150 AND 250`) | ✅ Được, hiệu quả | ❌ Rất tốn kém |

👉 **Về khả năng tìm kiếm**, range partitioning là **tập cha (superset)** của hash partitioning.

❓ **Vậy tại sao còn cần hash partitioning?**

---

## 4. Câu trả lời: truy vấn theo key trên hash nhanh hơn nhiều

> **Hiệu năng query theo ID trên hash partitioning nhanh hơn rất, rất nhiều so với query theo ID trên range partitioning.**

### Range partitioning: phải duyệt index dạng cây phân tán

- **Index** có cấu trúc **dạng cây (tree-based)**.
- Đây là **database phân tán**, nên **cây index cũng nằm rải trên nhiều node**.
- Khi tìm kiếm, phải **duyệt cây** mà các nút của nó **nằm trên các máy khác nhau**:
  - Giống **duyệt cây trong bộ nhớ**, chỉ khác là **mỗi nút cây có thể ở một máy khác**.
  - Phải **nhảy (hop) qua nhiều máy**, nên **bị phạt về latency (performance penalty)**.
- 👉 Query **vẫn nhanh**, nhưng **không nhanh bằng hash**.

```
   Range partitioning: duyệt cây index phân tán
          [root @ Máy A]
           /          \
   [nút @ Máy B]   [nút @ Máy C]
        |
   [lá @ Máy D] ──► dữ liệu      ← nhiều hop mạng, latency cao hơn
```

### Hash partitioning: tính thẳng ra node

- Chỉ cần **thực hiện phép hash** là **xác định trực tiếp node** chứa key.
- **Không cần duy trì cấu trúc cây** trên nhiều node.
- Việc **tính key nằm ở node nào** thậm chí **client cũng tự làm được**, **không cần server tham gia**.

```
   Hash partitioning:
   Client: node = hash(150) → Node 742 ──► gọi thẳng Node 742   ← 1 hop
```

👉 Hash partitioning **cực kỳ hữu ích** khi **kiểu truy cập dữ liệu (access pattern) chủ yếu dựa trên key hoặc ID**.

---

## 5. Tổng kết: chọn kiểu nào?

| Tiêu chí | **Range Partitioning** | **Hash Partitioning** |
|---|---|---|
| **Query theo khoảng** | ✅ **Hiệu quả**, chỉ ghé vài node | ❌ **Rất tốn kém**, phải hỏi nhiều node |
| **Query theo key** | ✅ Được, nhưng **chậm hơn** (duyệt cây index phân tán, nhiều hop) | ✅ **Cực nhanh** (hash ra node, 1 hop) |
| **Xác định node** | Duyệt **cây index** trên nhiều máy | **Tính hash**, client tự làm được |
| **Phân bố dữ liệu** | Theo khoảng | **Đều** giữa các node |
| **Dùng khi** | Access pattern có **range query** | Access pattern **chủ yếu theo key/ID** |

> 💡 **Ý chính:**
> - **Chọn kiểu partitioning theo query pattern.**
> - **Range partitioning**: hỗ trợ **cả range query lẫn key query**, nhưng key query **chậm hơn** vì phải duyệt **index dạng cây nằm rải trên nhiều máy**.
> - **Hash partitioning**: **chỉ tốt cho key query**, nhưng **nhanh hơn rất nhiều**, vì **hash ra thẳng node** (client cũng tự tính được) và **dữ liệu phân bố đều**. Range query trên hash thì **rất tốn kém**.

---

### Ghi chú sửa lỗi transcript
- "take **DBMS** query example" → "take **SQL/RDBMS** query example".
- "queries on **rage** partitioning" → "queries on **range** partitioning".
- "our **excess** pattern of data" → "our **access** pattern of data".
- "records between 150 and 170 … **20 queries**": nếu tính cả hai đầu thì là **21 query**. Giảng viên nói số gần đúng.
