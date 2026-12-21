# Disk Latency (Độ trễ ổ đĩa)

Nguồn tiếp theo có thể làm giảm hiệu năng hệ thống là **Disk latency**.

## Vì sao Disk latency cực kỳ quan trọng?

> 🔑 **Disk I/O là một trong những loại I/O chậm nhất.**

---

## Disk I/O xảy ra ở đâu trong hệ thống?

Dựa trên hệ thống mẫu (xem [01-example-system.md](01-example-system.md)):

```
Browser ──▶ Web App ──▶ Service ──▶ Database
               │           │            │
               ▼           ▼            ▼
            [Disk]      [Disk]       [Disk]
         • Logging    • Logging    • Logging
         • Static     •            • Đọc/ghi
           content                   DỮ LIỆU
         (JS/CSS/img)

         🔴 penalty CAO           🔴 penalty CAO
```

### 1. Logging: ở mọi thành phần

- **Hầu như mọi thành phần** trong hệ thống **đều phải làm disk I/O**, vì chúng **cần ghi log**.
- **Logging là một trường hợp I/O đặc biệt**.
- Penalty khi truy cập disk cho logging **không quá cao**. *(Sẽ bàn ở bài sau.)*

### 2. Web Application: 🔴 penalty cao

- Web App phải **đọc nội dung web từ ổ cứng**:
  - **File JavaScript**
  - **File CSS**
  - **File hình ảnh**
- Việc này **gây latency rất lớn**, nên **luôn phải tính đến**.

### 3. Database: 🔴 penalty cao

- **Mọi dữ liệu được đọc hoặc ghi** trên database, xét cho cùng, **đều đi ra từ ổ cứng** hoặc **được ghi trở lại ổ cứng**.
- 👉 Database là **một nơi mà disk latency đặc biệt quan trọng**.

---

## Bảng tổng hợp

| Nơi xảy ra Disk I/O | Loại I/O | Mức penalty |
|--------------------|---------|:-----------:|
| **Mọi thành phần** | **Logging** (trường hợp đặc biệt) | 🟡 Không quá cao |
| **Web Application** | Đọc **static content** (JS, CSS, image) | 🔴 **Rất cao** |
| **Database** | **Đọc/ghi dữ liệu** (dữ liệu xét cho cùng đều đến từ hoặc về ổ cứng) | 🔴 **Rất cao** |

---

## Tóm tắt

```
Disk Latency
│
├── Disk I/O = một trong những loại I/O CHẬM NHẤT
│
└── Xảy ra ở đâu?
      ├── Logging     → mọi thành phần; penalty KHÔNG quá cao (I/O đặc biệt)
      ├── Web App     → đọc JS, CSS, image từ disk → penalty RẤT CAO
      └── Database    → mọi dữ liệu đọc/ghi đều đến từ hoặc về disk → penalty RẤT CAO
```

> 💡 **Ý chính:** **Disk I/O là một trong những loại I/O chậm nhất.** Mọi thành phần đều ghi **log** xuống disk, nhưng penalty của việc này không lớn. **Disk latency thực sự đáng lo ở 2 nơi**: **Web Application** (đọc static content như JS, CSS, ảnh) và **Database** (mọi dữ liệu đều đi qua disk). Bài tiếp theo sẽ bàn **các cách giảm disk latency**.
