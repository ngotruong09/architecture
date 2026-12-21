# Compare-and-Swap (CAS)

## Nhắc lại

- Ở bài [22-lock-contention-approaches.md](22-lock-contention-approaches.md) đã nhắc đến **Compare-and-Swap**: một cách **không lấy exclusive lock**. Thực chất nó là một **cơ chế phối hợp (coordination mechanism)** hơn là một lock.
- Giờ đã hiểu **Pessimistic** và **Optimistic Locking** (bài 23, 24), ta tìm hiểu CAS **chi tiết hơn**.

---

## CAS là gì?

> 🔑 **Compare-and-Swap là một cơ chế Optimistic Locking được hỗ trợ ngay từ tầng phần cứng.**

### Các tầng hỗ trợ CAS

```
┌─────────────────────────────────────────────────────────────┐
│  Ngôn ngữ lập trình                                          │
│  vd: Java → các Atomic class trong java.util.concurrent.atomic│
│      (AtomicInteger, AtomicLong, ...)                        │
├─────────────────────────────────────────────────────────────┤
│  Hệ điều hành (OS) → xây dựng trên tính năng của phần cứng   │
├─────────────────────────────────────────────────────────────┤
│  Phần cứng (CPU) → PHẢI hỗ trợ lệnh CAS                      │
└─────────────────────────────────────────────────────────────┘
```

| Tầng | Vai trò |
|-----|--------|
| **CPU (phần cứng)** | **Phải hỗ trợ** CAS |
| **Hệ điều hành** | **Xây dựng trên** tính năng của phần cứng |
| **Ngôn ngữ** (vd: Java) | Tiếp tục **xây dựng trên đó** và cung cấp CAS qua các **Atomic class** trong package **`java.util.concurrent.atomic`** |

- CAS **không phải độc quyền của Java**: **mọi ngôn ngữ hiện đại** đều **hỗ trợ CAS** qua một cơ chế nào đó.
- CAS quan trọng vì nó là **một cách để tránh lấy exclusive lock**.

---

## Ví dụ 1: Java với `AtomicInteger`

### Vì sao dùng AtomicInteger?

- Thường dùng để **duy trì bộ đếm (counter)** cần **tăng/giảm một cách nguyên tử (atomically)**.
- Java còn có **`AtomicLong`** và các atomic class cho kiểu dữ liệu khác.

### Code

```java
import java.util.concurrent.atomic.AtomicInteger;

// Khai báo và gán giá trị ban đầu
AtomicInteger ai = new AtomicInteger(10);

// Cập nhật: compareAndSet(giá_trị_mình_biết, giá_trị_mới)
boolean success = ai.compareAndSet(10, 20);
```

`compareAndSet` nhận **2 tham số quan trọng**:

| Tham số | Ý nghĩa |
|--------|--------|
| **Expected value** (giá trị mình biết) | Giá trị **ta đã đọc được** khi biến được tạo hoặc khi đọc nó |
| **New value** (giá trị mới) | Giá trị **muốn ghi vào** |

### Cơ chế hoạt động

Khi gọi hàm, **phần cứng kiểm tra** giá trị hiện tại **có đúng bằng expected value không**:
- **Đúng** thì **ghi giá trị mới**, và hàm **trả về `true`**.
- **Sai** thì **không cập nhật gì**, và hàm **trả về `false`**.

> 📌 Việc truy cập biến **tại đúng thời điểm sửa** được **tuần tự hóa (serialize) chỉ cho câu lệnh đó**, ở **mức phần cứng**.

### Kịch bản: 2 thread cùng sửa

```
Giá trị ban đầu: ai = 10
Thread 1 và Thread 2 đều đọc được: 10

Thread 1: ai.compareAndSet(10, 20)
          → Phần cứng kiểm tra: hiện tại = 10? ✅ ĐÚNG
          → Ghi 20, trả về TRUE                       ai = 20

Thread 2: ai.compareAndSet(10, 30)
          → Phần cứng kiểm tra: hiện tại = 10? ❌ SAI (đang là 20)
          → KHÔNG cập nhật, trả về FALSE              ai = 20

Thread 2: (đọc lại giá trị mới = 20)
          ai.compareAndSet(20, 30)
          → Phần cứng kiểm tra: hiện tại = 20? ✅ ĐÚNG
          → Ghi 30, trả về TRUE                       ai = 30
```

| Bước | Thread | Gọi | Giá trị hiện tại | Kết quả | Giá trị sau |
|:---:|:-----:|-----|:---------------:|:------:|:----------:|
| 1 | T1 | `compareAndSet(10, 20)` | 10 | ✅ `true` | **20** |
| 2 | T2 | `compareAndSet(10, 30)` | 20 | ❌ `false` | 20 |
| 3 | T2 | **đọc lại** được 20 | | | |
| 4 | T2 | `compareAndSet(20, 30)` | 20 | ✅ `true` | **30** |

👉 Đây **chính xác là Optimistic Locking**: **không lấy exclusive lock**, và **rất hữu ích để duy trì counter**.

### Mẫu dùng thực tế: vòng lặp retry

```java
// Tăng counter an toàn, không cần synchronized
int oldValue, newValue;
do {
    oldValue = ai.get();             // đọc giá trị hiện tại
    newValue = oldValue + 1;         // tính giá trị mới
} while (!ai.compareAndSet(oldValue, newValue));   // thất bại → thử lại
```

---

## Ví dụ 2: Database (NoSQL, Cassandra)

### Vì sao CAS phổ biến trong NoSQL?

- Cách tiếp cận CAS **rất phổ biến trong NoSQL database**.
- NoSQL database **phần lớn không hỗ trợ transaction**.
- 👉 Nên **cách duy nhất để đảm bảo tính nguyên tử (atomicity)** là **Optimistic Locking**, tức **CAS**.

### Database hỗ trợ

| Database | Loại |
|---------|-----|
| **Cassandra** | NoSQL **mã nguồn mở** *(dùng trong ví dụ)* |
| **HBase** | Có tính năng **tương tự** |
| Các NoSQL **thương mại (proprietary)** khác | Cũng hỗ trợ |

### Bảng ví dụ

**Bảng `inventory`** chỉ có **2 cột**:

| product_id | quantity |
|-----------|---------:|
| P001 | **100** |

### Bước 1: Đọc dữ liệu

```sql
SELECT * FROM inventory WHERE product_id = 'P001';
-- → quantity = 100
```

- **Nhiều thread** có thể **đọc giá trị này**.
- Khi **cập nhật**, chúng **kiểm tra giá trị có còn đúng là 100 không**.

### Bước 2a: Cập nhật với giá trị kỳ vọng SAI, nên thất bại ❌

```sql
UPDATE inventory
SET    quantity = 200
WHERE  product_id = 'P001'
IF     quantity = 0;           -- ← CAS: chỉ cập nhật NẾU quantity đang là 0
```

**Kết quả:**
```
 [applied] | quantity
-----------+----------
     False |      100
```

- Thread này **lúc đọc** thấy quantity là **0**, và **tin rằng nó vẫn là 0**, nên muốn **cập nhật thành 200**.
- Nhưng **trong bảng hiện đang là 100**.
- 👉 Query **thất bại**: **trả về `False`**, và **cho biết luôn giá trị hiện tại là 100**.
- Database đang nói: *"Bạn nghĩ quantity là 0 và muốn đổi thành 200, nhưng thực tế nó **không phải 0** mà là **100**, nên **không cho cập nhật lên 200**."*

### Bước 2b: Cập nhật với giá trị kỳ vọng ĐÚNG, nên thành công ✅

```sql
UPDATE inventory
SET    quantity = 200
WHERE  product_id = 'P001'
IF     quantity = 100;         -- ← hiểu biết của thread KHỚP với DB
```

**Kết quả:**
```
 [applied]
-----------
      True
```

- Thread này **hiểu đúng giá trị hiện tại** (100), và trong DB **đúng là 100**.
- 👉 Query **thành công**, **trả về `True`**. Code chạy query **biết cập nhật đã thành công**.

### Lợi ích

| Lợi ích | Giải thích |
|--------|-----------|
| **Lock rất ngắn** | Các lock được lấy **tồn tại rất ngắn (short-lived)** |
| **Hiệu năng cao** | Nhờ lock ngắn |
| **Không làm việc trên dữ liệu cũ** | **Đảm bảo** ta làm việc trên **giá trị hiện tại**, **không phải giá trị đã cũ (stale)** |

---

## So sánh 2 ví dụ

| | **Java (AtomicInteger)** | **Database (Cassandra)** |
|-|------------------------|------------------------|
| Cú pháp | `ai.compareAndSet(expected, new)` | `UPDATE ... SET ... WHERE ... IF col = expected` |
| Thành công | Trả về `true` | `[applied] = True` |
| Thất bại | Trả về `false` | `[applied] = False` **+ giá trị hiện tại** |
| Dùng cho | **Counter** trong memory | **Cập nhật nguyên tử** trong NoSQL (không có transaction) |

---

## Kết luận

> 🔑 **Ở đâu phù hợp để dùng Optimistic Locking**, ta **có thể hiện thực nó bằng Compare-and-Swap**, cơ chế **được cung cấp ngay ở tầng phần cứng**.

- Vì **được hiện thực ở mức phần cứng**, nên **hiệu năng rất tốt**.
- CAS **không lấy exclusive lock**, nên **tránh được lock contention**.

> 📌 *Ghi chú bổ sung:* CAS có một hạn chế kinh điển là **vấn đề ABA**: giá trị đổi từ A sang B rồi lại về A, và CAS **không phát hiện được** là đã có thay đổi. Java xử lý vấn đề này bằng **`AtomicStampedReference`** (kèm số phiên bản). Ở database, cách thường dùng là **cột `version`** tăng dần thay vì so sánh trực tiếp giá trị nghiệp vụ.

---

## Tóm tắt

```
Compare-and-Swap (CAS)
│
├── Là gì: Optimistic Locking ở TẦNG PHẦN CỨNG
│     CPU hỗ trợ → OS xây trên đó → Ngôn ngữ cung cấp (Java: java.util.concurrent.atomic)
│
├── Cơ chế: compareAndSet(expected, new)
│     ├── Hiện tại == expected → ghi new, trả TRUE
│     └── Hiện tại != expected → không ghi, trả FALSE → đọc lại và thử lại
│
├── Ví dụ Java (AtomicInteger, dùng cho counter)
│     ai = 10 → T1: CAS(10,20) ✅ → T2: CAS(10,30) ❌ → T2 đọc lại: CAS(20,30) ✅
│
├── Ví dụ Database (Cassandra, HBase...)
│     ├── NoSQL thường không có transaction → CAS là cách đảm bảo atomicity
│     ├── UPDATE ... IF quantity = 0    → False (thực tế 100)
│     └── UPDATE ... IF quantity = 100  → True
│
└── Lợi ích: không exclusive lock, lock rất ngắn, không làm việc trên dữ liệu cũ,
             hiệu năng RẤT TỐT (vì ở mức phần cứng)
```

> 💡 **Ý chính:** **Compare-and-Swap** là **Optimistic Locking được hiện thực ngay ở phần cứng**: "chỉ ghi giá trị mới **nếu** giá trị hiện tại vẫn đúng như mình đã đọc, nếu không thì báo thất bại để đọc lại và thử lại". Trong **Java** nó có qua các **Atomic class** (rất hợp cho **counter**). Trong **NoSQL** như **Cassandra hay HBase**, vốn thường **không có transaction**, nó là **cách chính để cập nhật nguyên tử** (`UPDATE ... IF ...`). CAS **không cần exclusive lock**, giữ lock **rất ngắn**, và **cho hiệu năng rất tốt**.
