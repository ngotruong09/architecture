# 30. Khôi phục Database – Cold Backup (Cold Recovery)

> Sau [Hot Standby (bài 28)](28-database-recovery-hot-standby.md) và [Warm Standby (bài 29)](29-database-recovery-warm-standby.md), bài này học **Cold Database Recovery**: nó là gì và **vì sao nó cực kỳ quan trọng**.

---

## 1. Cold Recovery là gì?

- Cold Recovery dựa trên **bản backup (sao lưu) của DB**.
- Ưu điểm và nhược điểm:

| | Mô tả |
|---|-------|
| ✅ **Tiết kiệm chi phí** | **Không cần máy dự phòng** (redundant machine) chạy sẵn như Hot hay Warm Standby |
| ❌ **Downtime lớn** | Phải **import DB từ backup** rồi mới **khởi động** DB, nên mất nhiều thời gian |

---

## 2. Vì sao Cold Backup **cực kỳ quan trọng**?

### Kịch bản: DB bị **hỏng dữ liệu (corrupted)**

- Vì một lý do nào đó, **dữ liệu trong DB bị hỏng**.
- **Không thể sửa** bằng cách chạy thêm vài câu lệnh SQL (overriding statements).
- 👉 Khi đó **replication không giúp được gì**, vì các replica **cũng bị hỏng theo**: mọi thay đổi sai đều được replicate sang!

```
   Câu lệnh sai / bug / xóa nhầm
              │
              ▼
   ┌──────────────┐  replicate  ┌──────────────┐  replicate  ┌──────────────┐
   │ PRIMARY  ☠️  │ ──────────► │ HOT STANDBY ☠️│ ──────────► │ WARM / DR ☠️ │
   └──────────────┘             └──────────────┘             └──────────────┘
          Tất cả đều hỏng! Redundancy KHÔNG bảo vệ khỏi dữ liệu sai.
```

- **Cách duy nhất** để sửa hệ thống: **lấy một bản backup cũ** (khi dữ liệu còn đúng) và **dựng lại DB** từ đó.

> 💡 Redundancy (hot/warm) bảo vệ khỏi **hỏng phần cứng hoặc máy chủ**. Backup bảo vệ khỏi **hỏng dữ liệu**, tức là lỗi logic của con người hoặc phần mềm.

---

## 3. Nền tảng: Redo Log và Backup định kỳ

### 3.1. Redo Log (Write-Ahead Log)

- DB đang chạy, phục vụ client, nên **liên tục bị thay đổi**.
- Mọi thay đổi, **trước khi đi vào file dữ liệu chính** (database files), đều được **ghi vào log file trước**.
- Các log này gọi là **Redo Log**, một dạng **Write-Ahead Log (WAL)**.
- Redo log được cập nhật **liên tục**, mỗi khi có thay đổi, **không phải theo chu kỳ**.

```
   Thay đổi (UPDATE/INSERT/DELETE)
           │
           ▼  ① ghi trước
   ┌────────────────┐
   │  REDO LOG      │  ← cập nhật liên tục, theo từng thay đổi
   └───────┬────────┘
           ▼  ② sau đó mới ghi vào
   ┌────────────────┐
   │ DATABASE FILES │
   └────────────────┘
```

### 3.2. Backup định kỳ

- Song song đó, ta **định kỳ chụp backup toàn bộ DB**: mỗi 2 giờ, 4 giờ, hoặc mỗi ngày, tùy chiến lược và yêu cầu.
- Ta giữ **nhiều bản backup**: bản mới nhất, bản cũ hơn, bản cũ hơn nữa...

```
 Thời gian ────────────────────────────────────────────────────────────►

 Backup:   [B1 cũ nhất]        [B2]             [B3 mới nhất]
               │                 │                   │
 Redo log: ──L1──L2──────────L3──L4──────────────L5──L6──────── (liên tục)
```

---

## 4. Quy trình Cold Recovery (ví dụ cụ thể)

### Giả định

- Ta phát hiện DB **bị hỏng**: một số thay đổi sai đã vào DB **từ một thời gian trước**.
- Không thể sửa bằng SQL.
- **Dữ liệu hiện tại trong DB instance:** ☠️ hỏng.
- **Bản backup mới nhất (B3):** ☠️ **cũng hỏng**, vì được chụp sau khi lỗi đã xảy ra.
- **Bản backup đúng gần nhất:** ✅ **B2** (bản thứ hai).

```
 Thời gian ──────────────────────────────────────────────────────────────►

 Backup:     [B1 ✅]            [B2 ✅]          ☠️ lỗi xảy ra    [B3 ☠️]     [DB hiện tại ☠️]
                                  │                  │
 Redo log:  ...L1...L2 (đã nằm   │── L3 ───────────── L4 (chứa câu lệnh sai) ──►
                   trong B2)      │
                                  └── cần apply L3, L4 (nhưng phải loại bỏ phần sai)
```

### Các bước khôi phục

| Bước | Hành động |
|------|-----------|
| **①** | Lấy **backup đúng gần nhất (B2)** |
| **②** | **Import** B2 vào một **DB instance trống** |
| **③** | Xác định redo log nào cần apply: log **trước B2** (L1, L2) đã có sẵn trong B2 nên **bỏ qua**. Log **sau B2** (L3, L4) là **phần đang thiếu**. |
| **④** | L3 và L4 **có thể chứa các câu lệnh gây hỏng**, nên phải **loại bỏ những câu lệnh sai** khỏi log |
| **⑤** | **Apply** các thay đổi còn lại (đã sạch) từ L3, L4 lên DB |
| **⑥** | ✅ DB được khôi phục với **dữ liệu đúng**, vì mọi câu lệnh lỗi đã bị loại bỏ |

```
 Instance trống ──import B2──► [DB = trạng thái B2] ──apply L3, L4 (đã lọc lệnh sai)──► [DB ĐÚNG ✅]
```

👉 Nhờ cách này, ta khôi phục được DB **ngay cả khi thay đổi sai đã xảy ra từ lâu**.

> **Cold database recovery KHÔNG phải là tùy chọn.** Đây là việc **luôn luôn phải làm**.

---

## 5. Lợi ích thứ hai: Disaster Recovery giá rẻ

- Giả sử ta **không muốn duy trì cả một data center đầy đủ** ở nước khác hoặc châu lục khác, vì quá tốn kém.
- Thay vào đó:
  1. Chụp **cold backup định kỳ**.
  2. **Chuyển backup** sang một **quốc gia hoặc châu lục khác** để lưu trữ.
  3. Khi **thảm họa** xảy ra, mang backup từ nơi xa về, **import** để **dựng DB mới**.

```
  Châu lục A (chính)                          Châu lục B (chỉ lưu trữ)
 ┌──────────────────┐   copy backup định kỳ   ┌──────────────────────┐
 │ DB  → [backup]   │ ──────────────────────► │ 📦 Backup storage    │
 └──────────────────┘                         └──────────┬───────────┘
        💥 thảm họa                                      │ import
                                                         ▼
                                               ┌──────────────────────┐
                                               │ DB mới dựng lại ✅   │
                                               └──────────────────────┘
```

> So với Warm Standby DR ([bài 29](29-database-recovery-warm-standby.md)): **rẻ hơn nhiều** (không cần máy chạy sẵn), nhưng **downtime lâu hơn** và có thể **mất nhiều dữ liệu hơn** (tính từ lần backup cuối, nếu log không được chuyển theo).

---

## 6. So sánh 3 kiểu khôi phục Database

| Tiêu chí | 🔥 Hot Standby | 🌡️ Warm Standby | 🧊 Cold Backup |
|----------|---------------|-----------------|----------------|
| Cơ chế | Sync replication | Async replication | Backup định kỳ + redo log |
| Máy dự phòng chạy sẵn | ✅ Có | ✅ Có | ❌ **Không** |
| Chi phí | Cao | Trung bình–cao | **Thấp** |
| Downtime | Rất thấp | Trung bình (catch-up) | **Lớn** (import + khởi động) |
| Mất dữ liệu | Không | Có thể (ít) | Tùy độ mới của backup và log |
| Chống **hỏng phần cứng** | ✅ | ✅ | ✅ (chậm) |
| Chống **hỏng dữ liệu / lệnh sai** | ❌ (replicate cả lỗi) | ❌ (replicate cả lỗi) | ✅ **Duy nhất làm được** |
| Use case chính | HA | DR, hiệu năng cao | **Corruption recovery**, DR giá rẻ |

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Point-in-Time Recovery (PITR):** tên gọi chính thức của kỹ thuật "restore backup rồi replay log". Thực tế, ta **hiếm khi sửa trực tiếp redo log** (định dạng nhị phân, khó chỉnh). Cách phổ biến là **replay tới ngay trước thời điểm câu lệnh sai** rồi dừng:
>   - **PostgreSQL**: base backup + WAL archive, đặt `recovery_target_time` / `recovery_target_lsn`.
>   - **MySQL**: restore backup rồi `mysqlbinlog --stop-datetime` / `--stop-position`. Có thể **bỏ qua** đúng sự kiện sai rồi chạy tiếp bằng `--start-position`. Cách này gần với ý "loại bỏ câu lệnh sai" của bài.
>   - **Oracle**: **RMAN** (`RECOVER ... UNTIL TIME/SCN`), cùng **Flashback Database / Flashback Table** để quay lui nhanh mà không cần restore toàn bộ.
>   - **Cloud**: AWS RDS automated backup + PITR (tới mức giây trong retention window), Azure SQL PITR.
> - **Các loại backup:** **Full** (toàn bộ), **Incremental** (thay đổi kể từ lần backup gần nhất), **Differential** (thay đổi kể từ lần full gần nhất).
> - **Quy tắc 3-2-1:** **3** bản sao, trên **2** loại phương tiện, **1** bản ở **ngoài site** (off-site). Ngày nay thường thêm **1 bản immutable/offline** để chống **ransomware**, vì ransomware cũng mã hóa luôn replica.
> - **Phải kiểm tra restore định kỳ:** một bản backup chưa từng được restore thử thì **chưa chắc dùng được**. Cũng phải đo thời gian restore thực tế để biết **RTO** thật.
> - **Lag replica (delayed replica):** một biến thể nằm giữa warm và cold. Replica cố ý **apply trễ** (ví dụ 1 giờ), để khi phát hiện lệnh sai kịp thì có thể dừng nó trước khi lỗi lan sang. Ví dụ MySQL `SOURCE_DELAY`, PostgreSQL `recovery_min_apply_delay`.

---

## 💡 Ý chính

> - **Cold Recovery = khôi phục từ backup.** Rẻ (không cần máy dự phòng) nhưng **downtime lớn**.
> - **Cực kỳ quan trọng** vì đây là cách **duy nhất** cứu DB khi **dữ liệu bị hỏng** (lệnh sai, bug). Replication **vô dụng** trong trường hợp này vì replica hỏng theo.
> - Quy trình:
>   1. Chọn **backup đúng gần nhất** và import vào **instance trống**.
>   2. Lấy các **redo log** sau thời điểm backup, **loại bỏ câu lệnh sai**.
>   3. **Apply** phần còn lại, được DB đúng.
> - **Redo log** là dạng **Write-Ahead Log**, ghi **liên tục** trước khi dữ liệu vào file chính. **Backup** thì chụp **định kỳ**.
> - Cold backup **không phải tùy chọn**, phải **luôn có**. Ngoài ra nó còn dùng cho **DR giá rẻ** bằng cách chuyển backup sang quốc gia hoặc châu lục khác.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "redundant machines... like we need in **active** recovery or warm recovery" | **hot** recovery | Bài trước gọi là hot standby. "Active" cũng hiểu được (hot = active), nhưng gọi "hot" cho nhất quán |
| "**They they** are not updated periodically" | **They** are not... | Lặp từ |
| "database cold recovery **is not an option**" | **is not optional** | Ý là cold backup **không phải tùy chọn** mà **bắt buộc phải có** ("It is something that is always done"). Không phải ý "không dùng được" |
| "So, we will look at these log files. So, this particular log file's data..." | | Giảng viên chỉ vào hình. Ý là log **trước** thời điểm backup đã có trong backup, còn log **sau** backup thì cần apply |
| Người giảng được ghi là "**Narrator**" | Instructor | Chỉ là nhãn transcript khác các bài trước |
