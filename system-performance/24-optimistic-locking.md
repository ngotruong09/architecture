# Optimistic Locking (Khóa lạc quan)

Tiếp nối bài [23-pessimistic-locking.md](23-pessimistic-locking.md), bài này dùng **cùng ví dụ đặt hàng sản phẩm**, nhưng xử lý contention bằng **Optimistic Locking**.

---

## Các bước của Optimistic Locking

```
┌──────────────────────────────────────────────────────────────────┐
│ 1. FETCH            Lấy dữ liệu, KHÔNG LẤY LOCK                  │  🔓 chạy SONG SONG
│ 2. PROCESS          Xử lý dữ liệu, vẫn KHÔNG LOCK                │  🔓 chạy SONG SONG
│ 3. UPDATE + VERIFY  Cập nhật DB + KIỂM TRA dữ liệu có bị cũ?     │  🔒 bắt đầu lock
│      ├── Dữ liệu CŨ (stale) → BACK OFF → quay lại bước 1         │
│      └── Dữ liệu OK         → tiếp bước 4                        │
│ 4. COMMIT           Nhả lock (lock lấy ở bước UPDATE)            │  🔓
└──────────────────────────────────────────────────────────────────┘
                                   ◀─── giữ lock RẤT NGẮN ───▶
```

1. **Fetch** dữ liệu **không lấy lock nào**.
2. **Process** dữ liệu, **vẫn chưa lấy lock nào**.
3. **Update** dữ liệu đã xử lý vào database, **kèm bước kiểm tra (verification)**: dữ liệu ta đang làm việc **có còn hợp lệ không**, hay **đã cũ (stale)**?
   - **Dữ liệu đã cũ** thì **cho thread lùi lại (back off)** về **bước 1** và **chạy lại từ đầu**.
   - **Dữ liệu không cũ** thì đi tiếp.
4. **Commit**, nhả các lock **lấy ở bước update**.

### So sánh thời gian giữ lock

```
Pessimistic: [🔒 FETCH ── PROCESS ── UPDATE ── COMMIT 🔓]   ← lock RẤT DÀI
Optimistic:  [   FETCH ── PROCESS ──][🔒 UPDATE ── COMMIT 🔓] ← lock RẤT NGẮN
              ◀─── chạy song song ──▶◀─── tuần tự ───▶
```

- **Phần lớn thời gian** nằm ở **fetch** và **process**, và **cả hai đã được đưa ra ngoài lock**.
- Nên **thời gian giữ lock ngắn hơn nhiều** so với pessimistic locking.
- **Mọi thread** đều **chạy phần fetch + process song song**.
- **Chỉ phần update + commit** mới **chạy tuần tự**.
- 👉 **Tốt cho hiệu năng.**

---

## Code ví dụ

```sql
RETRY:
BEGIN TRANSACTION;

-- (1) FETCH: KHÔNG có "FOR UPDATE" → không lock
SELECT quantity FROM inventory WHERE product_id = 'XYZ';
-- ... lấy inventory cho các sản phẩm khác trong giỏ hàng

-- (2) PROCESS: KHÔNG lock → nhiều thread chạy SONG SONG
--   • Kiểm tra có giao được không, giao ngày nào
--   • Tính giá và giảm giá cho mọi sản phẩm trong giỏ
--   (phần chiếm PHẦN LỚN thời gian)

-- (3) UPDATE + VERIFY: phải lấy lock → từ đây chạy TUẦN TỰ
UPDATE inventory
SET    quantity = quantity - 1          -- 1 = số lượng muốn đặt
WHERE  product_id = 'XYZ'
  AND  quantity - 1 >= 0;               -- ← VERIFICATION (tối ưu theo nghiệp vụ)

IF (rows_updated == 0) THEN             -- success = false
    ROLLBACK;
    GOTO RETRY;                         -- ↩️ BACK OFF, chạy lại từ đầu
END IF;

-- (4) COMMIT → nhả lock
COMMIT;
```

### Luồng thực thi

- **Đến trước câu UPDATE**: nhiều thread **chạy song song**.
- **Từ câu UPDATE trở đi**: thread **chạy tuần tự**, vì muốn chạy UPDATE **phải lấy lock** trên bản ghi.
  - **Mọi thread** đều **bị block tại câu UPDATE**.
  - **Chỉ một thread** lấy được lock và **đi tiếp**.
  - **Các thread khác** **chờ** thread đầu tiên nhả lock.

---

## Verification: chống Lost Update

### Câu UPDATE làm gì?

- `SET quantity = quantity - 1`: lấy **số lượng hiện tại trong DB**, **trừ đi 1** (số lượng đang đặt).
- **Kèm kiểm tra (verification)** để **không làm việc trên dữ liệu cũ (stale data)**.

### Cách verification chuẩn của Optimistic Locking

**Kiểm tra giá trị đang sửa có còn đúng như lúc đọc ra không:**

```sql
-- Lúc FETCH đọc được: quantity = 500
UPDATE inventory
SET    quantity = 499            -- 500 - 1
WHERE  product_id = 'XYZ'
  AND  quantity = 500;           -- ← còn đúng 500 như lúc đọc không?
```

**Vì sao cần kiểm tra?** Để tránh **Lost Update (mất cập nhật)**:

```
Thread A đọc: quantity = 500
Thread B đọc: quantity = 500
Thread B ghi: quantity = 499   ✅
Thread A ghi: quantity = 499   ❌ GHI ĐÈ thay đổi của B!
                                  Đúng ra phải là 498 → MẤT 1 cập nhật (lost update)
```

- Nếu **quantity bây giờ là 499**, nghĩa là **thread khác đã lấy đi 1 đơn vị**.
- Nếu ta vẫn ghi **500 − 1 = 499** thì **ghi đè thay đổi trước đó**.
- Thay đổi trước đó cho ra **499**, lần này **lẽ ra phải là 498**, nhưng **lại thành 499**. Đây chính là **lost update**.
- 👉 **Verification** kiểm tra xem **ta có đang giữ dữ liệu hiện tại không**, bằng cách so **thứ đang sửa** với **giá trị đã thấy lúc fetch**.

### Tối ưu theo nghiệp vụ (trong ví dụ)

Ví dụ trong bài dùng **một biến thể tối ưu**. Đây **không phải phần chuẩn** của optimistic locking, nhưng **giúp nó hoạt động tốt hơn**:

```sql
AND quantity - 1 >= 0      -- chỉ cần kiểm tra KHÔNG BỊ ÂM
```

- Thay vì kiểm tra `quantity = 500` (giá trị chính xác lúc đọc), chỉ **kiểm tra số lượng ghi vào DB không bị âm**.
- 👉 Có thể **tiếp tục trừ tồn kho** **chừng nào nó chưa âm**.
- Kết hợp với `SET quantity = quantity - 1` (tính trên **giá trị hiện tại trong DB**, không phải giá trị đã đọc), cách này **vẫn tránh được lost update** mà **ít bị back off hơn**.

> ✏️ **Đính chính của giảng viên:** trên slide ban đầu ghi `> 0`, đúng ra phải là **`>= 0`**.

---

## Ví dụ chạy từng bước: tồn kho = 2 đơn vị, 3 thread

| Thread | Quantity trước | Tính | Kiểm tra `>= 0` | Kết quả |
|:-----:|:-------------:|:---:|:--------------:|--------|
| **Thread 1** | 2 | 2 − 1 = **1** | 1 ≥ 0 ✅ | UPDATE **thành công**, trả **true**. **Commit**, xong |
| **Thread 2** | 1 | 1 − 1 = **0** | 0 ≥ 0 ✅ | UPDATE **thành công**. **Commit**, xong |
| **Thread 3** | 0 | 0 − 1 = **−1** | −1 ≥ 0 ❌ | UPDATE **không cập nhật dòng nào**, trả **false**. ↩️ **Back off về bước 1, chạy lại toàn bộ** |

```
Thread 1: [fetch][process][🔒 UPDATE 2→1 ✅ COMMIT]
Thread 2: [fetch][process]  ⏳ [🔒 UPDATE 1→0 ✅ COMMIT]
Thread 3: [fetch][process]  ⏳  ⏳ [🔒 UPDATE 0→-1 ❌] ↩️ [fetch][process][...] ← LÀM LẠI TẤT CẢ
```

- Thread 3 **phải làm lại mọi thứ** đã làm trước đó (fetch, process...).

---

## Chi phí của Back off và khi nào dùng Optimistic Locking

### Vấn đề

- Nếu thread **không update được vì race condition**, nó **phải back off** và **chạy lại transaction**.
- **Ít thread** phải chạy lại thì **không sao**.
- **Race condition nhiều** đến mức **rất nhiều thread** phải back off và chạy lại thì **rất tốn kém**: các thread **bị kẹt trong vòng lặp retry rất lâu**.

### So sánh khi contention cao

| | **Pessimistic Locking** | **Optimistic Locking** |
|-|----------------------|----------------------|
| Thread bị chặn ở đâu | **Ngay bước đầu tiên** (SELECT FOR UPDATE) | **Ở bước UPDATE** (cuối) |
| Cách chạy | **Toàn bộ code chạy tuần tự** | Fetch + process **song song**, update **tuần tự** |
| Thread có thể **thất bại** không? | ❌ **Không bao giờ**, vì đã chạy tuần tự từ đầu | ✅ **Có**, nên phải back off và **làm lại toàn bộ** |
| Contention cao | ✅ **Phù hợp** | ❌ **Rất tệ**, thread lặp retry mãi |

### Quy tắc chọn

| Mức contention | Chọn | Lý do |
|---------------|-----|------|
| **Thấp đến trung bình** | ✅ **Optimistic Locking** | **Ít thread phải back off**. Phần lớn code **chạy không cần lock**, và **thời gian giữ lock rất ngắn**, nên **hiệu năng rất tốt** |
| **Cao** | ✅ **Pessimistic Locking** | **Quá nhiều thread phải back off** với optimistic. Pessimistic **chặn ngay từ đầu** nên **không thread nào thất bại** |

---

## So sánh tổng hợp: Pessimistic và Optimistic

| Tiêu chí | **Pessimistic Locking** | **Optimistic Locking** |
|---------|----------------------|----------------------|
| **Giả định** | Sẽ **có** người khác sửa cùng dữ liệu | **Hiếm khi** có người khác sửa cùng lúc |
| **Lấy lock khi nào** | **Ngay khi đọc** (`SELECT ... FOR UPDATE`) | **Chỉ khi update** |
| **Thời gian giữ lock** | 🔴 **Rất dài** (cả transaction) | 🟢 **Rất ngắn** (chỉ update + commit) |
| **Fetch + Process** | **Tuần tự** | **Song song** |
| **Phát hiện xung đột** | Không cần, vì đã ngăn từ đầu | **Verification** khi update (so giá trị cũ, hoặc kiểm tra điều kiện nghiệp vụ) |
| **Khi xung đột** | Thread khác **chờ** | Thread **back off và chạy lại toàn bộ** |
| **Thread có thể fail?** | Không | Có |
| **Phù hợp khi** | **Contention CAO** | **Contention THẤP đến TRUNG BÌNH** |

---

## Tóm tắt

```
Optimistic Locking
│
├── Các bước
│     1. Fetch    (KHÔNG lock)  ┐
│     2. Process  (KHÔNG lock)  ┘→ chạy SONG SONG, chiếm phần lớn thời gian
│     3. Update + VERIFY (lấy lock) → chạy TUẦN TỰ
│          ├── Stale → BACK OFF → quay lại bước 1
│          └── OK    → bước 4
│     4. Commit (nhả lock)
│
├── Verification → chống LOST UPDATE
│     ├── Chuẩn: WHERE quantity = <giá trị lúc đọc>
│     └── Tối ưu nghiệp vụ: WHERE quantity - 1 >= 0 (chỉ cần không âm)
│
├── Ví dụ tồn kho 2, 3 thread: T1 ✅ (2→1), T2 ✅ (1→0), T3 ❌ (0→-1) → back off
│
└── Khi nào dùng?
      ├── Contention THẤP → TRUNG BÌNH → Optimistic ✅ (lock ngắn, chạy song song)
      └── Contention CAO → Pessimistic ✅ (tránh back off liên tục)
```

> 💡 **Ý chính:** **Optimistic Locking** "lạc quan" vì **giả định hiếm khi có xung đột**: nó **fetch và xử lý mà không lock** (chạy song song), **chỉ lấy lock khi update**, và **kiểm tra (verify)** để **tránh lost update**. Nếu dữ liệu đã cũ, thread **back off và làm lại từ đầu**. Nhờ **thời gian giữ lock rất ngắn**, optimistic locking cho **hiệu năng rất tốt khi contention thấp đến trung bình**. Nhưng khi **contention cao**, quá nhiều thread phải retry, nên khi đó hãy **chuyển sang Pessimistic Locking**.
