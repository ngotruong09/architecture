# Replication (nhân bản): bắt đầu scale out hệ thống

---

## 1. Từ một instance lên nhiều instance

### Trước đây

Mỗi tầng chỉ có **một instance**:
- Web application: **1 instance**
- Service layer: **1 instance**
- Database: **1 instance**

### Bây giờ

| Tầng | Số instance | Đặc điểm |
|---|---|---|
| **Web application** | **3 instance** | Chạy **cùng một code** |
| **Service layer** | **3 instance** | Chạy **cùng một code** |
| **Database** | **2 database** | Chứa **cùng một dữ liệu** |

```
                 ┌─ Web App #1 ─┐     ┌─ Service #1 ─┐     ┌─ DB #1 ─┐
   Browser ──►  ─┼─ Web App #2 ─┼──► ─┼─ Service #2 ─┼──► ─┤ (same   │
                 └─ Web App #3 ─┘     └─ Service #3 ─┘     └─ DB #2 ─┘  data)
```

👉 Cách làm này gọi là **Replication (nhân bản)**.

> Theo quy ước ở bài Reverse Proxy, khi client truy cập nhiều instance thì **ngầm hiểu có reverse proxy hoặc load balancer ở giữa**.

---

## 2. Tại sao cần replication?

- Khi **tải tăng** và **một máy không còn chịu nổi**, ta có hai lựa chọn:
  - **Vertical scaling**: như đã bàn, đây **không phải hướng đi cho khả năng scale rất cao**.
  - **Horizontal scaling**: đây là lựa chọn của ta, tức là **tạo thêm instance của ứng dụng**.

### Chia tải ở từng tầng

- **Web application**: tải người dùng được **chia đều cho 3 instance**.
- **Service layer**: tương tự, tải được **phân phối cho 3 instance** thay vì 1.
- **Database**: chi tiết **hơi khác một chút**, vì nó **phụ thuộc vào kiểu replication được chọn**:
  - **Tải đọc (read load)** **chắc chắn được chia** giữa hai instance.
  - **Tải ghi (write load)** **có thể được chia hoặc không**, tùy kiểu replication (sẽ học sau).

---

## 3. Hai loại replication

### a. Stateless replication (nhân bản không trạng thái)

- **Chỉ nhân bản code**, **không có dữ liệu** đi kèm.
- **Ví dụ: Service layer**
  - 3 instance dùng **chung một code**.
  - **Không lưu dữ liệu trong bộ nhớ** của instance.
  - Khi một request đến, **mọi dữ liệu mà request tạo ra đều là tạm thời (transient)** và **biến mất khi request xử lý xong**.
  - Dữ liệu **không sống lâu hơn phạm vi của một request (request scope)**.
  - 👉 Thực tế là **không có dữ liệu nào được lưu ở tầng này**.

### b. Stateful replication (nhân bản có trạng thái)

- **Nhân bản cả code lẫn dữ liệu**.
- **Ví dụ: Database**
  - Cả hai instance phải chạy **cùng phần mềm database**.
  - **Dữ liệu ở instance này cũng phải được nhân bản sang instance kia.**
  - **Mọi thao tác ghi (write)** trên một instance **cũng phải được nhân bản sang instance còn lại**.
  - Phần này sẽ được bàn chi tiết sau.

| | **Stateless** | **Stateful** |
|---|---|---|
| **Nhân bản gì** | Chỉ **code** | **Code + dữ liệu** |
| **Dữ liệu trong instance** | Chỉ tồn tại trong phạm vi request (transient) | Tồn tại lâu dài, phải đồng bộ giữa các instance |
| **Độ khó** | Dễ: instance nào cũng như nhau | Khó: phải đảm bảo các bản sao dữ liệu khớp nhau |
| **Ví dụ** | Service layer, web app (ưu tiên) | Database |

---

## 4. Chọn loại replication cho từng tầng

| Tầng | Lựa chọn | Sẽ bàn trong khóa học |
|---|---|---|
| **Web application** | Có thể chọn **stateless hoặc stateful**. **Ưu tiên stateless**, nhưng **một số trường hợp stateful hợp lý hơn** | **Cả hai kiểu** |
| **Service layer** | **Ưu tiên stateless** | **Stateless replication** |
| **Database** | **Bắt buộc stateful**, vì có dữ liệu | **Stateful replication** và cách thực hiện |

> 💡 **Ý chính:** **Replication** là chạy nhiều instance giống nhau để **chia tải**. Có hai loại: **stateless** (chỉ code, dễ scale) và **stateful** (code + dữ liệu, phải đồng bộ dữ liệu). Web app và service **ưu tiên stateless**, còn database thì **stateful**.

Các bài tiếp theo sẽ bàn chi tiết từng loại.

---

### Ghi chú sửa lỗi transcript
- "create more instances of our **replication**" → "create more instances of our **application**".
- "**one-one** instance in each layer" → "**one** instance in each layer".
