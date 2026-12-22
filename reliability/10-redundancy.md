# Redundancy (Dự phòng) là gì?

---

## 1. Định nghĩa

> **Redundancy** (dự phòng), đúng như tên gọi, là **giữ năng lực dư thừa (redundant capacity) trong hệ thống**.

---

## 2. Ví dụ: lốp dự phòng của xe hơi

- Khi lái xe đi xa, ta **luôn mang theo lốp dự phòng (backup/spare tire)**.
- Nếu **lốp chính** (lốp đang dùng) **bị xẹp**, ta **thay bằng lốp dự phòng**.
- **Lốp dự phòng không hoạt động** khi xe đang chạy bình thường. Nó **chỉ được dùng khi lốp chính gặp sự cố**.
- **Không có lốp dự phòng vẫn lái xe được**. Lốp dự phòng **chỉ cần khi lốp chính hỏng**.

👉 **Khái niệm redundancy trong phần mềm giống hệt như vậy.**

---

## 3. Áp dụng vào hệ thống phần mềm

### Hệ thống 3 tầng không có dự phòng

![Chuỗi một instance: business app sập làm cả hệ thống không sẵn sàng](images/10-01-single-instance-chain.png)

<sub>Nguồn Mermaid: [images/10-01-single-instance-chain.mmd](images/10-01-single-instance-chain.mmd)</sub>

- Mỗi tầng có **một instance**, và **đủ để xử lý toàn bộ tải** hiện tại.
- Nếu **Business application sập**, thì **toàn bộ ứng dụng không sẵn sàng**, đặc biệt với **những request cần business app xử lý**.

### Giải pháp: giữ dự phòng cho mọi thành phần

- Không chỉ business app có thể sập, mà **web app** và **database** **cũng có thể sập**.
- 👉 **Giữ dự phòng cho tất cả các thành phần.**

![Primary và Secondary redundancy](images/10-02-primary-secondary.png)

<sub>Nguồn Mermaid: [images/10-02-primary-secondary.mmd](images/10-02-primary-secondary.mmd)</sub>

- Khi **primary instance** của **bất kỳ thành phần nào** sập, thì **secondary instance tiếp quản (take over)**.
- ⚠️ **Không đơn giản như "cứ thế tiếp quản"**. Có nhiều chi tiết cần hiểu (các bài sau).
- **Hiệu quả cuối cùng**: primary không sẵn sàng thì secondary tiếp quản.
- 👉 Muốn vậy, phải **chuẩn bị (provision) redundancy** từ trước.

---

## 4. Điểm quan trọng: redundancy nằm NGOÀI năng lực chính

> 💡 **Redundancy là phần năng lực VƯỢT TRÊN (over and above) năng lực chính (primary capacity).**

| | Lốp xe | Hệ thống phần mềm |
|---|---|---|
| **Năng lực chính** | Lốp đang dùng: **đủ để xe chạy** | **Primary instance**: **đủ để xử lý toàn bộ tải** |
| **Dự phòng** | Lốp dự phòng: **chỉ cần khi lốp chính hỏng** | **Redundant instance**: **chỉ cần khi primary hỏng** |

> 📝 **Bổ sung, ngoài bài giảng:** cần phân biệt **redundancy** với **replication để scale** (module Scalability). Replicate để scale nhằm **tăng năng lực xử lý tải**. Redundancy là **năng lực dư ra ngoài mức cần thiết**, dùng để **chịu lỗi**. Ví dụ, tải cần 3 instance mà chạy 4 instance thì instance thứ 4 là redundancy (gọi là mô hình **N+1**).

---

## 5. Tóm lại

> 💡 **Ý chính:**
> - **Redundancy** = **giữ năng lực dư thừa** trong hệ thống, **giống lốp dự phòng**.
> - Cần **dự phòng cho mọi thành phần** (web, business, database), vì **thành phần nào cũng có thể sập**.
> - Primary sập thì **secondary tiếp quản**. Chi tiết cách tiếp quản sẽ học ở các bài sau.
> - Redundancy là năng lực **vượt trên năng lực chính**, và **chỉ cần đến khi primary hỏng**.
