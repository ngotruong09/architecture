# Pessimistic Locking (Khóa bi quan)

## Bối cảnh

- Khi làm việc với **dữ liệu dùng chung (shared data)**, ta thường **lấy lock** để **tránh cập nhật đồng thời (concurrent updates)**.
- Nếu không, sẽ dẫn đến **hỏng dữ liệu (data corruption)**.

### 2 cách khóa tài nguyên dùng chung

| | **Pessimistic Locking** (khóa bi quan) | **Optimistic Locking** (khóa lạc quan) |
|-|-----------------------------------|--------------------------------------|
| Học | ▶️ **Bài này** | ⏭️ Bài sau |

Sau khi học cả hai, ta sẽ biết **khi nào nên dùng loại nào**.

---

## Ví dụ: Hệ thống eCommerce

- **Người dùng đặt hàng** để mua sản phẩm.
- Kết quả là có **nhiều thread chạy đồng thời**, **tranh nhau cùng một lượng tồn kho (inventory)** của các sản phẩm đó.
- Câu hỏi: **viết code xử lý contention này như thế nào?**

> 📌 Ở ví dụ này, **shared data là các bản ghi trong database**. Nếu shared data là **object trong memory** thì **cách làm hoàn toàn giống vậy**.

---

## Các bước của Pessimistic Locking

```
┌──────────────────────────────────────────────────────────────┐
│ 1. FETCH + LOCK     Lấy dữ liệu và KHÓA NGAY                 │  🔒 bắt đầu giữ lock
│ 2. PROCESS          Xử lý dữ liệu                            │  🔒
│ 3. UPDATE           Cập nhật DB với dữ liệu mới              │  🔒
│ 4. COMMIT           Commit transaction → NHẢ LOCK            │  🔓
└──────────────────────────────────────────────────────────────┘
        ◀──────────── Lock được giữ SUỐT transaction ────────────▶
                          (thời gian RẤT DÀI)
```

1. **Fetch và lock ngay** dữ liệu dùng chung, để **không ai khác sửa được**.
2. **Xử lý** dữ liệu.
3. **Cập nhật database** với dữ liệu mới nhất.
4. **Nhả lock** bằng cách **commit transaction**.

👉 **Transaction kéo dài rất lâu**: **lấy lock ngay từ đầu** và **giữ đến tận cuối** transaction. *(So với optimistic locking, thời gian giữ lock ở đây **dài hơn nhiều**.)*

---

## Code ví dụ

```sql
BEGIN TRANSACTION;

-- (1) FETCH + LOCK: "FOR UPDATE" → khóa bản ghi ngay khi đọc
SELECT inventory
FROM   products
WHERE  product_id = 'XYZ'
FOR UPDATE;                     -- 🔒 Chỉ MỘT thread qua được đây
                                --    Các thread khác bị BLOCK tại dòng này

-- (2) PROCESS: xử lý dữ liệu (vẫn đang giữ lock)
--   • Lấy inventory cho các sản phẩm khác trong giỏ hàng (cũng FOR UPDATE)
--   • Xác định có giao hàng được không
--   • Tính giá (pricing) và giảm giá (discounts)

-- (3) UPDATE: cập nhật tồn kho (vd: 500 → 499)
UPDATE products
SET    inventory = inventory - 1
WHERE  product_id = 'XYZ';
-- ... tương tự cho các sản phẩm khác trong giỏ

-- (4) COMMIT → nhả lock
COMMIT;                         -- 🔓 Thread tiếp theo được vào
```

### Giải thích chi tiết

| Bước | Diễn giải |
|-----|----------|
| **Bắt đầu transaction** | Thread **muốn mua một sản phẩm** |
| **`SELECT ... FOR UPDATE`** | Lấy **tồn kho** của sản phẩm. Đây là **chỗ cần bảo vệ** vì **nhiều thread đang cùng chạy đoạn code này**. Mệnh đề **`FOR UPDATE`** khiến câu SELECT **lấy lock** trên bản ghi. 👉 **Chỉ MỘT thread lấy được lock**. **Mọi thread khác bị block ngay tại đây** |
| **Xử lý** | Đã có inventory và **đã khóa bản ghi**. Tiếp theo: **lấy inventory cho các sản phẩm khác** (tương tự), **xác định có giao được không**, **tính giá và giảm giá**, cho **tất cả sản phẩm trong giỏ hàng** |
| **`UPDATE`** | Ví dụ inventory của sản phẩm XYZ là **500 đơn vị**, thì **trừ 1** (số lượng đơn hàng này mua). Làm **tương tự cho mọi sản phẩm** khác trong transaction |
| **`COMMIT`** | **Nhả lock** |

---

## Điều gì xảy ra với các thread khác?

```
Thời gian ───────────────────────────────────────────────────────────▶

Thread 1:  [🔒 SELECT FOR UPDATE ── process ── UPDATE ── COMMIT 🔓]
Thread 2:  ⏳ BLOCKED ...........................................[🔒 ... COMMIT 🔓]
Thread 3:  ⏳ BLOCKED ............................................................[🔒 ...
```

1. **Thread 1** xong và commit, nên **nhả lock**.
2. **Thread 2** **lấy được lock** và bắt đầu chạy. **Thread 3 vẫn phải chờ**.
3. **Thread 2** xong transaction, thì **Thread 3 được bỏ chặn** và **chạy cùng đoạn code**.

👉 Đây là cách pessimistic locking **bảo vệ tài nguyên dùng chung**: các thread **lần lượt từng cái một**.

---

## Tóm tắt đặc điểm Pessimistic Locking

| Đặc điểm | Mô tả |
|---------|------|
| **Lấy lock khi nào?** | **Trước khi** vào xử lý transaction, ngay khi đọc dữ liệu |
| **Giữ lock bao lâu?** | **Rất lâu**: **đến khi transaction kết thúc** |
| **Cơ chế (SQL)** | `SELECT ... FOR UPDATE` |
| **Thread khác** | **Bị block**, chờ lần lượt |
| **Khi nào dùng?** | Khi **contention rất cao** |

> 📌 **Vì sao** nên dùng pessimistic locking khi **contention rất cao**? Điều này sẽ rõ khi **học Optimistic Locking** ở bài sau.

---

## Tóm tắt

```
Pessimistic Locking
│
├── Mục đích: tránh concurrent update → tránh data corruption
│
├── Các bước
│     1. Fetch + LOCK ngay (SELECT ... FOR UPDATE)   🔒
│     2. Process (kiểm tra giao hàng, giá, giảm giá...)
│     3. Update (vd: inventory 500 → 499)
│     4. Commit → nhả lock                            🔓
│
├── Đặc điểm
│     ├── Lock TRƯỚC khi vào transaction
│     ├── Giữ lock RẤT LÂU (đến hết transaction)
│     └── Chỉ 1 thread chạy; các thread khác BLOCKED, chờ lần lượt
│
└── Dùng khi: contention RẤT CAO (lý do → xem bài Optimistic Locking)
```

> 💡 **Ý chính:** **Pessimistic Locking** "bi quan" theo nghĩa **luôn giả định sẽ có người khác sửa cùng dữ liệu**, nên **khóa ngay từ lúc đọc** (`SELECT ... FOR UPDATE`) và **giữ khóa suốt transaction** cho đến khi commit. Cách này **an toàn**, nhưng các thread khác **phải chờ lần lượt**, và **thời gian giữ lock rất dài**. Nó phù hợp khi **contention rất cao**. Lý do sẽ rõ khi so sánh với Optimistic Locking ở bài sau.
