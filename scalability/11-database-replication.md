# Database Replication (nhân bản cơ sở dữ liệu)

---

## 1. Bối cảnh: database vẫn chưa được scale

- Đến giờ ta đã **scale out tầng web và tầng service**:
  - Có thể có **bao nhiêu instance cũng được**, tùy lượng tải.
  - Hai tầng này **chịu được mọi mức tải**.
- Nhưng **database thì chưa làm gì cả**:
  - Lựa chọn duy nhất đến giờ là **scale dọc (vertical scaling)**, và cách này **có giới hạn** như đã bàn.
  - Đến lúc scale dọc **không còn tác dụng**, ta phải **scale out cả database**.

---

## 2. Phạm vi: chỉ bàn về RDBMS

- Phần replication này được bàn trong bối cảnh **RDBMS** (Relational Database Management System, hệ quản trị CSDL quan hệ).
  - RDBMS là **database đa dụng (general purpose)** và **được dùng rộng rãi** trong mọi hệ thống.
- Còn có loại khác là **NoSQL databases**:
  - Dùng cho **các trường hợp sử dụng cụ thể (specific use cases)**.
  - Sẽ được **bàn riêng** ở phần sau.

---

## 3. Read Replica: scale tải đọc

### Vấn đề

- Ban đầu chỉ có **một RDBMS instance**.
- Instance này **bị quá tải**, vì **toàn bộ tải** đổ vào một instance duy nhất.

### Giải pháp: tạo Read Replica

- Dùng **cấu hình master–slave** (sẽ học kỹ ở bài sau).
- Tạo **thêm một database instance** được **nhân bản (replicated)**:
  - **Mọi thay đổi** trên database gốc **tự động được truyền (propagate) và nhân bản** sang instance kia.
- Nhờ vậy ta có **thêm instance để chuyển bớt tải đọc (read load)** sang.

| Instance | Vai trò | Nhận tải |
|---|---|---|
| **Master** | Database chính | **Cả đọc lẫn ghi (read + write)** |
| **Read Replica** | Bản sao chỉ đọc | **Chỉ đọc (read)**, chia sẻ tải đọc với master |

- Có thể tạo **thêm nhiều read replica nữa**, và thậm chí **xử lý toàn bộ tải đọc bằng read replica**.
- 👉 Cách này **scale được database** khi hệ thống có **lượng request đọc rất lớn**.

---

## 4. Backup: phục vụ High Availability

- Ta **cũng tạo một bản backup**.
- Backup **cũng dùng replication**, nhưng là **một kiểu replication hơi khác** so với read replica (sẽ học ở bài sau).

### Vai trò của backup

- Dùng cho **high availability (tính sẵn sàng cao)**.
- Nếu **master bị sập**:
  - **Đưa (promote) backup lên làm master mới.**
  - **Chuyển toàn bộ tải ghi**, và cả **tải đọc**, sang master mới.
  - Như trước, **tải đọc vẫn được chia sẻ** bởi các read replica.

---

## 5. Replication làm được hai việc

| Loại replica | Mục đích |
|---|---|
| **Read Replica** | **Tăng khả năng scale tải đọc (read scalability)** |
| **Backup** | **High availability**: thay thế master khi master sập |

---

## 6. Cấu hình điển hình

```
                         ┌───────────────┐
      Write + Read ────► │    MASTER     │
                         └───────┬───────┘
                 replication     │     replication
         ┌───────────────┬───────┴───────┬──────────────────┐
         ▼               ▼               ▼                  ▼
  ┌────────────┐  ┌────────────┐  ┌────────────┐     ┌────────────┐
  │ Read       │  │ Read       │  │ Read       │     │  BACKUP    │
  │ Replica 1  │  │ Replica 2  │  │ Replica N  │     │ (standby)  │
  └────────────┘  └────────────┘  └────────────┘     └────────────┘
     ▲  Read           ▲ Read         ▲ Read          master sập ⇒ promote
                                                       thành master mới
```

> 💡 **Cấu hình thường dùng:** **1 master**, **nhiều read replica** và **1 backup instance**.
>
> - Read replica giúp **scale tải đọc**.
> - Backup giúp **high availability**.
> - ⚠️ **Tải ghi vẫn dồn vào một master duy nhất**. Read replica **không giúp scale tải ghi**. Việc này cần kỹ thuật khác (ví dụ partitioning, sẽ học sau).

Bài tiếp theo: **chi tiết về database replication** (master–slave và các kiểu replication).
