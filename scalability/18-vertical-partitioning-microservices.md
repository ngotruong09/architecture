# Vertical Partitioning: tách database theo domain (Microservices)

---

## 1. Nhìn lại chặng đường đã đi

Đến giờ ta đã **tiến hóa hệ thống** để scale cao hơn:

| # | Kỹ thuật | Tác dụng |
|---|---|---|
| 1 | **Stateless architecture** | Instance nào cũng như nhau, dễ nhân bản |
| 2 | **Replication** | Nhân bản web, service, DB (read replica) |
| 3 | **Specialized services** | Tách monolith thành service chuyên biệt, scale độc lập |
| 4 | **Asynchronous processing** | **Giảm tải ghi** cho DB, bằng cách phân tán theo thời gian |
| 5 | **Caching** | **Giảm tải đọc** cho DB |

❓ **Nếu phải chịu tải cao hơn nhiều so với mức kiến trúc hiện tại xử lý được thì sao?**

---

## 2. Vấn đề còn lại: tải ghi trên RDBMS

Khi tải tăng thêm, **tải tăng ở mọi nơi**: database, services, message queue, cache, web application.

| Thành phần | Scale được không? |
|---|---|
| Services, message queue, cache, web app | ✅ **Nhân bản được**, chỉ cần thêm máy để chia tải |
| **Tải đọc** của database | ✅ Chia được (read replica, cache) |
| **Tải ghi** của database | ❌ **Không chia được với RDBMS** |

👉 **Phải làm gì?**

---

## 3. Ý tưởng: nhìn vào dữ liệu mà database đang lưu

Database hiện đang lưu dữ liệu cho **Inventory service**, **Order service**, **Catalog service** và **User service**.

Nhìn kỹ thì **mỗi service đại diện cho một domain (miền nghiệp vụ)** trong business logic:

| Business domain | Các service thuộc domain |
|---|---|
| **Inventory domain** | Inventory service |
| **Order domain** | Order service, Order processing server |
| **Catalog domain** | Catalog service |
| **User domain** | User service, có thể thêm user authentication, user profile… |

👉 Các domain này **khác nhau** và **có service độc lập riêng**.

### Tách database theo domain

Nếu **tách được dữ liệu trong database** và có **ranh giới rõ ràng (clear-cut separation)** giữa chúng, thì **có thể đặt mỗi phần dữ liệu trên một database riêng**.

```
   TRƯỚC                                   SAU
                                    ┌─────────────────┐   ┌──────────────┐
  Inventory Svc ─┐                  │ Inventory Svc   │──►│ Inventory DB │
  Order Svc     ─┤                  ├─────────────────┤   ├──────────────┤
  Order Proc.   ─┼──► [ 1 DB ]      │ Order Svc +     │──►│  Order DB    │
  Catalog Svc   ─┤                  │ Order Processing│   │              │
  User Svc      ─┘                  ├─────────────────┤   ├──────────────┤
                                    │ Catalog Svc     │──►│ Catalog DB   │
                                    ├─────────────────┤   ├──────────────┤
                                    │ User Svc(s)     │──►│  User DB     │
                                    └─────────────────┘   └──────────────┘
```

- **Một database** được tách (refactor) thành **bốn database**.
- 👉 Hệ thống **scale tốt hơn khoảng 4 lần**, **có thể còn hơn nữa**.

---

## 4. Thách thức phải vượt qua: bỏ bảng dùng chung

- Nếu có **bảng chung (common tables) giữa các domain**, thì **phải loại bỏ chúng**.
- **Không còn bảng dùng chung nữa.**
- **Mỗi database chỉ chịu trách nhiệm cho dữ liệu của domain nghiệp vụ mà nó thuộc về.**

### Ví dụ

- **Trước đây**: Order service **đọc trực tiếp dữ liệu của catalog** trong DB chung.
- **Bây giờ**: **không còn làm vậy được**:
  - Order service **chỉ được truy cập order data**.
  - Muốn lấy dữ liệu catalog thì **phải gọi qua Catalog service**.
  - **Không truy cập trực tiếp** dữ liệu catalog được nữa, vì dữ liệu **đã được tách riêng**.

```
  ❌ Order Service ──────────────────► Catalog DB   (truy cập trực tiếp: KHÔNG được)
  ✅ Order Service ──► Catalog Service ──► Catalog DB (đi qua service sở hữu dữ liệu)
```

👉 **Phân tách trách nhiệm về dữ liệu (separation of responsibilities in terms of data).**

---

## 5. Lợi ích đạt được

- **Các database độc lập** với nhau:
  - **Scale khác nhau** tùy theo nhu cầu.
  - **Triển khai (deploy) độc lập.**
  - **Mỗi DB chịu tải khác nhau.**
- **Tải ghi** không còn dồn vào **một máy** mà được **phân tán qua nhiều database**, tức là **nhiều máy**.
- 👉 Không chỉ xử lý được **tải đọc**, mà **tình hình tải ghi cũng được cải thiện**.

---

## 6. Cái giá phải trả: mất ACID transaction

- **Trước đây**: Order service có thể làm **transaction trên nhiều bảng** trong cùng một DB.
- **Bây giờ**: các bảng đó **nằm ở các database khác nhau**, nên **không làm ACID transaction được nữa**.
- 👉 Phải **chấp nhận eventual consistency** (nhất quán sau một khoảng thời gian).
- Sự **đánh đổi với ACID transaction** sẽ được bàn ở phần **Microservices** (SAGA pattern, compensating transaction).

---

## 7. Đây chính là Microservices

Thứ ta vừa làm **thực chất là microservices**, tức là **phân vùng dọc (vertical partitioning) cả service lẫn dữ liệu**:

| Partition | Service | Database |
|---|---|---|
| 1 | Inventory service | Inventory DB |
| 2 | Order service + Order processing | Order DB |
| 3 | Catalog service | Catalog DB |
| 4 | User service(s) | User DB |

- Các partition **hoàn toàn độc lập** với nhau.
- Đây gọi là **kiến trúc microservices (microservices architecture)**.
- Dùng cho **mức scalability rất cao**, khi **không còn cách nào khác** để scale hệ thống.
- Nó hữu ích vì **chia database thành các database độc lập**, nhờ vậy **chịu được tải ghi cao hơn nữa**.

> 💡 **Ý chính:**
> - **Tải ghi trên RDBMS không chia được** bằng replication. Giải pháp là **vertical partitioning**: **tách database theo business domain** (inventory, order, catalog, user).
> - Điều kiện là **không còn bảng chung**. Mỗi service **chỉ truy cập dữ liệu của domain mình**, còn dữ liệu domain khác thì **phải gọi qua service sở hữu nó**.
> - Lợi ích: DB **độc lập**, **scale và deploy riêng**, **tải ghi được phân tán qua nhiều máy**.
> - Cái giá: **mất ACID transaction xuyên domain** và phải dùng **eventual consistency**.
> - Đây chính là **microservices** (sẽ học chi tiết sau).
