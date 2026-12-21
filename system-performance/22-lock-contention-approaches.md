# Các cách giảm Lock Contention

Tiếp nối bài trước ([21-contention-approaches.md](21-contention-approaches.md)), bài này bàn **cách giảm contention do lock gây ra**.

> 📌 Chủ đề này **thiên về lập trình**, nên chỉ được **bàn ngắn gọn**.

## 2 hướng tiếp cận chính

| # | Hướng | Kỹ thuật |
|---|------|---------|
| **A** | **Giảm thời gian giữ exclusive lock** (giảm phạm vi lock) | 1. Đưa code không cần thiết ra khỏi lock<br>2. **Lock Splitting**<br>3. **Lock Striping** |
| **B** | **Dùng cơ chế phối hợp thay cho exclusive lock** | 4. **Compare-and-Swap (CAS)** *(bài sau)*<br>5. **Read-Write Lock** |

---

# A. GIẢM THỜI GIAN GIỮ LOCK

## 1. Đưa code không cần thiết ra khỏi vùng lock

- Trong **code block đang giữ lock** (trong Java gọi là **synchronized code**), **không được có câu lệnh nào không thực sự cần nằm trong đó**.

### Ví dụ cực đoan nhưng rất thực tế: ghi log trong vùng lock

```java
// ❌ TỆ
synchronized (lock) {
    updateSharedState();
    logger.info("Updated state");   // ← I/O → context switch TRONG KHI ĐANG GIỮ LOCK!
}

// ✅ TỐT
synchronized (lock) {
    updateSharedState();
}
logger.info("Updated state");       // ← đưa ra ngoài lock
```

- Đặt **lệnh ghi log** **bên trong** đoạn code bị lock sẽ **tăng thời gian giữ lock**.
- Vì lệnh log **gây ra context switch** để **làm I/O**, **trong khi vẫn đang giữ lock**.
- Các thread khác phải **chờ lâu hơn**, nên **hiệu năng lock bị ảnh hưởng nghiêm trọng**.
- 🚫 Đây là điều **tuyệt đối phải tránh**.

> 🔑 **Nguyên tắc chung:** **bất cứ thứ gì đưa ra ngoài vùng lock được thì hãy đưa ra.**

---

## 2. Lock Splitting (tách lock)

- **Giảm phạm vi (scope) của lock** bằng cách **chia vùng lock thành nhiều phần nhỏ hơn**.
- Việc này **mở ra cơ hội lấy lock trên các object khác nhau**.

```
❌ TRƯỚC: 1 lock thô (coarse-grained)
synchronized (bigObject) {
    [ Code phần A ]
    [ Code phần B ]
}
→ mọi thread tranh nhau 1 object

✅ SAU: Lock Splitting, nhiều lock mịn (fine-grained)
synchronized (objectA) { [ Code phần A ] }
synchronized (objectB) { [ Code phần B ] }
→ thread tranh nhau 2 object khác nhau
```

**Lợi ích:**

| Lợi ích | Giải thích |
|--------|-----------|
| **Giảm contention** | Thay vì lock trên **object thô (coarse granularity)**, ta lock trên **object mịn hơn (lower granularity)**. Giờ thread **tranh nhau 2 object** thay vì **1 object** |
| **Giảm thời gian giữ lock** | Mỗi lock **chỉ bảo vệ một phần code nhỏ hơn**, nên **được giữ ngắn hơn** |

---

## 3. Lock Striping (chia lock theo phân vùng)

- Đây là kỹ thuật **giảm phạm vi lock** được dùng trong các **concurrent data structure**.

### Ví dụ: ConcurrentHashMap trong Java

```
HashMap thường (không concurrent):
┌─────────────────────────────────────────────────┐
│ 🔒 MỘT GLOBAL LOCK cho toàn bộ                  │
│ [b0][b1][b2][b3][b4][b5][b6][b7] ... [bN]       │
└─────────────────────────────────────────────────┘
→ Mọi thao tác ghi đều tranh nhau 1 lock

ConcurrentHashMap (Lock Striping):
┌──────────────┬──────────────┬─────┬──────────────┐
│ Partition 0  │ Partition 1  │ ... │ Partition 15 │
│ 🔒 lock 0    │ 🔒 lock 1    │     │ 🔒 lock 15   │
│ [b][b][b]... │ [b][b][b]... │     │ [b][b][b]... │
└──────────────┴──────────────┴─────┴──────────────┘
→ 16 lock nhỏ, thao tác ở partition khác nhau KHÔNG chặn nhau
```

**Cơ chế:**
1. ConcurrentHashMap có **rất nhiều bucket** (lớn có, nhỏ có).
2. Java runtime **chia các bucket thành nhiều partition**, **thường là 16 partition**, và mỗi partition chứa **một số bucket bất kỳ**.
3. **Mỗi partition có một lock object riêng** gắn với nó.
4. Khi **sửa một hash key**:
   - ConcurrentHashMap **tìm bucket** chứa key đó,
   - **tìm lock object** phụ trách **partition** chứa bucket đó,
   - và **chỉ lock object đó**.
5. Thao tác nào **sửa key khác trong cùng partition** thì **phải chờ lock này**. Nhưng thao tác ở **partition khác** thì **không bị chặn**.

**So sánh:**

| | **HashMap thường** | **ConcurrentHashMap** |
|-|------------------|---------------------|
| Lock | **Không có lựa chọn nào khác** ngoài **một global lock** | **16 lock nhỏ** |
| Hiệu năng kỳ vọng | 1× | **Tối đa ~16×**, nếu các thao tác **chia đều** giữa các partition |

- Thực tế tăng **16 lần hay 10 lần** là **chuyện khác**, nhưng **chắc chắn sẽ tăng**.

> 🔑 **Lock Striping:** thay vì **lock toàn bộ data structure**, chỉ **lock một partition nhỏ hơn**.

> 📌 *Ghi chú bổ sung:* mô hình **16 partition (segment)** là cách **ConcurrentHashMap làm đến Java 7**. Từ **Java 8**, nó chuyển sang **lock theo từng bucket kết hợp CAS**, tức **lock còn mịn hơn nữa**, nhưng **ý tưởng lock striping vẫn giữ nguyên**.

---

# B. DÙNG CƠ CHẾ KHÔNG CẦN EXCLUSIVE LOCK

## 4. Compare-and-Swap (CAS)

- Là cơ chế **không lấy exclusive lock**.
- Hoạt động như một **optimistic lock** (khóa lạc quan).
- 📌 Sẽ được bàn ở **bài sau**, **sau khi tìm hiểu Pessimistic Locking và Optimistic Locking**.

---

## 5. Read-Write Lock (khóa đọc/ghi)

### Bối cảnh

Một **data structure dùng chung giữa nhiều thread**, có **2 loại thread**:
- **Reader thread:** chỉ **đọc** data structure
- **Writer thread:** **ghi/sửa** data structure

### Vấn đề với lock truyền thống

- Lock truyền thống như **Java `synchronized`** tạo **exclusive lock cho CẢ reader LẪN writer**.
- Nghĩa là **reader cũng chặn reader khác**, dù đọc đồng thời **hoàn toàn an toàn**.

### Cơ chế Read-Write Lock

Có **2 loại lock khác nhau**:

| Loại lock | Ai lấy | Mục đích | Tính độc quyền |
|----------|-------|---------|---------------|
| **Read Lock** | **Reader** | Đảm bảo **trong lúc đang đọc** thì **không ai sửa** data structure | **Không độc quyền**: **nhiều reader cùng lấy được** |
| **Write Lock** | **Writer** | Sửa data structure | **Độc quyền**: khi writer giữ lock thì **không reader hay writer nào khác lấy được** |

**Luồng hoạt động:**

```
Thời gian ─────────────────────────────────────────────────────▶

Reader 1:  [══ đọc ══════]
Reader 2:     [══ đọc ═══════]         ← nhiều reader ĐỒNG THỜI ✅
Reader 3:        [══ đọc ═══]
Writer 1:  chờ............chờ..........[██ ghi ██]   ← chờ TẤT CẢ reader xong
Reader 4:                               chờ.......[══ đọc ══]  ← bị writer chặn
```

1. **Reader lấy read lock**, và **reader khác cũng lấy được** cùng lúc, nên **nhiều reader đọc đồng thời**.
2. **Writer muốn lấy write lock** thì **phải chờ các reader đọc xong**.
3. Khi **writer đang giữ lock**, **không reader hay writer nào khác** lấy được lock.

### Vì sao cải thiện hiệu năng?

| | Exclusive lock (`synchronized`) | Read-Write Lock |
|-|-------------------------------|----------------|
| Reader chặn Reader? | ✅ Có | ❌ **Không** |
| Writer chặn Reader? | ✅ Có | ✅ Có |
| Writer chặn Writer? | ✅ Có | ✅ Có |

- Giờ **chỉ writer chặn reader**, còn **reader không chặn reader**.
- 👉 Khi có **nhiều reader thread** và **ít writer thread**, **contention giảm đáng kể**, nên **hiệu năng tăng**.

> 🔑 **Read-Write Lock phù hợp nhất với kịch bản đọc nhiều, ghi ít (read-heavy).**

---

## Bảng tổng hợp

| # | Kỹ thuật | Cách làm | Lợi ích |
|---|---------|---------|--------|
| 1 | **Đưa code ra ngoài lock** | Không đặt code thừa trong vùng lock, **đặc biệt là log/I/O** | Giảm thời gian giữ lock, tránh context switch khi đang giữ lock |
| 2 | **Lock Splitting** | Chia 1 lock thô thành nhiều lock mịn trên **object khác nhau** | Giảm contention + giảm thời gian giữ lock |
| 3 | **Lock Striping** | Chia data structure thành **partition**, mỗi partition 1 lock (vd: ConcurrentHashMap với 16 partition) | Tối đa ~N lần hiệu năng nếu thao tác chia đều |
| 4 | **Compare-and-Swap** | Optimistic, không exclusive lock | *Bài sau* |
| 5 | **Read-Write Lock** | Read lock dùng chung, write lock độc quyền | Reader không chặn reader, **tốt cho read-heavy** |

---

## Tóm tắt

```
Giảm Lock Contention
│
├── A. Giảm thời gian / phạm vi giữ lock
│     ├── 1. Đưa code thừa ra khỏi lock (đặc biệt: KHÔNG log/I/O trong lock)
│     ├── 2. Lock Splitting → 1 lock thô → nhiều lock mịn trên object khác nhau
│     └── 3. Lock Striping  → chia data structure thành partition, mỗi partition 1 lock
│                             (ConcurrentHashMap: 16 partition → tối đa ~16×)
│
└── B. Cơ chế không cần exclusive lock
      ├── 4. Compare-and-Swap (optimistic) → bài sau
      └── 5. Read-Write Lock
              ├── Read lock: chia sẻ, nhiều reader cùng lúc
              ├── Write lock: độc quyền, chờ reader xong
              └── Tốt cho: nhiều reader, ít writer
```

> 💡 **Ý chính:** Muốn giảm contention do lock thì **giảm độ thô (granularity) của lock**. Lượng code mà lock bảo vệ **càng nhỏ càng tốt**: đưa code thừa ra ngoài (**tuyệt đối không ghi log hay làm I/O trong lock**), **tách lock** (lock splitting), **chia lock theo phân vùng** (lock striping như ConcurrentHashMap). Đồng thời, **ưu tiên các cơ chế không cần exclusive lock**: **Read-Write Lock** cho kịch bản đọc nhiều ghi ít, và **Compare-and-Swap** (sẽ học sau khi tìm hiểu pessimistic và optimistic locking).
