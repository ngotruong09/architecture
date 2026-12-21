# Tổng kết: các phương pháp Horizontal Scaling

Bài này **liệt kê lại** các phương pháp đã học để **scale ngang** hệ thống.

---

## 1. Tách monolith thành services

- **Chia monolith thành các service** để **scale từng service độc lập**.
- 🔗 Bài [13](13-monolith-scalability-issue.md), [14](14-services-and-gateway.md)

## 2. Replication (nhân bản)

- **Services**, và cả **web applications**, đều **nhân bản được**, nhờ vậy **có thêm nhiều worker**.
- **Lựa chọn khi nhân bản**: **stateful** hay **stateless**?

| Thành phần | Lựa chọn |
|---|---|
| **Database** | **Không có lựa chọn**: **stateful theo định nghĩa**, vì nó quản lý dữ liệu, nên **phải dùng stateful replication** |
| **Web application, Services** | **Có lựa chọn**: stateful hoặc stateless. 👉 **Stateless scale tốt hơn rất nhiều**, nên **là cách được ưu tiên** |

- 🔗 Bài [07](07-replication.md) → [12](12-database-replication-configurations.md)

## 3. Partitioning chức năng: Microservices

- **Microservices** **phân vùng toàn bộ chức năng** hệ thống (theo domain), và **scale hệ thống theo cách đó**.
- 🔗 Bài [18](18-vertical-partitioning-microservices.md)

## 4. Asynchronous processing (xử lý bất đồng bộ)

- **Cải thiện khả năng xử lý tải ghi (write load).**
- **Xử lý được tải đỉnh (peak load)**, **dù năng lực hệ thống chỉ đủ cho tải trung bình (average load)**.
- 🔗 Bài [15](15-asynchronous-processing.md), [16](16-async-processing-scalability.md)

## 5. Caching

- Không chỉ **giảm latency**, mà còn **tăng scalability** nhờ **giảm tải cho backend**.
- 🔗 Bài [17](17-caching-for-scalability.md)

## 6. Database partitioning

- **Biện pháp cuối cùng (last resort)** để scale ứng dụng.
- Dùng khi **bản thân database bắt đầu thành bottleneck**: **một instance không chứa nổi hoặc không xử lý nổi** lượng dữ liệu.
- 👉 Khi đó phải **phân vùng chính dữ liệu** (range hoặc hash partitioning).
- 🔗 Bài [19](19-database-partitioning.md) → [21](21-partitioned-db-request-routing.md)

---

## Bảng tổng hợp

| # | Phương pháp | Giải quyết vấn đề gì | Cái giá / Lưu ý |
|---|---|---|---|
| 1 | **Services** | Scale **từng chức năng độc lập** | Tăng độ phức tạp tương tác, cần gateway |
| 2 | **Replication** | **Thêm worker** cho web, service, DB (đọc) | Stateful khó scale. DB chỉ scale được **tải đọc** |
| 3 | **Microservices** (vertical partitioning) | Chia **DB theo domain**, giúp phân tán **tải ghi** | Mất **ACID xuyên domain** |
| 4 | **Async processing** | **Làm phẳng tải ghi** lúc peak | Kết quả có độ trễ, chỉ dùng cho thao tác write-oriented |
| 5 | **Caching** | **Giảm tải đọc** cho backend và DB | Phải xử lý tính nhất quán của cache |
| 6 | **DB partitioning** (horizontal) | Scale **dữ liệu** khi một DB không chịu nổi | Mất **ACID ngay trong domain**, vận hành phức tạp |

```
  Monolith
     │  tách
     ▼
  Services ──► Replication (ưu tiên stateless) ──► Caching (giảm READ)
     │                                               │
     ▼                                               ▼
  Async processing (làm phẳng WRITE) ──► Microservices (chia DB theo domain)
                                                     │
                                                     ▼
                                    DB Partitioning (last resort: chia data)
```

> 💡 **Ý chính:** Scale ngang hệ thống bằng **6 kỹ thuật**: **tách services**, **replication** (ưu tiên stateless), **microservices** (partition theo domain), **async processing** (xử lý peak tải ghi), **caching** (giảm tải backend) và **database partitioning** (biện pháp cuối cùng khi bản thân DB thành bottleneck).
>
> 🔗 Tất cả đều phục vụ hai nguyên tắc **Decentralization** và **Independence** ([bài 05](05-scalability-principles.md)).

Bài tiếp theo: chuyển sang **chủ đề mới**.

---

### Ghi chú sửa lỗi transcript
- "that way we can **help** more workers" → "that way we can **have** more workers".
- "go for stateful **application**" (ở đoạn database) → "go for stateful **replication**".
- "handling of **right** load" → "handling of **write** load".
