# Thiết kế Fault Tolerance: giới thiệu

- Đã hiểu **fault tolerance là gì** ([bài 07](07-fault-tolerance.md)).
- Giờ là lúc xem **cách thiết kế fault tolerance vào hệ thống**.

Theo tổng quan module ([bài 00](00-overview.md)), phần thiết kế sẽ bao gồm:

| Bước | Nội dung |
|---|---|
| **Redundancy** | Kiến trúc **dự phòng**: **Hot / Warm / Cold** |
| **Detect** | **Phát hiện lỗi** qua **health check** và **monitoring** |
| **Recover** | **Khôi phục**: cách khác nhau cho **stateless** và **stateful** |

> 💡 Chuyển từ **"fault tolerance là gì"** sang **"làm thế nào để thiết kế fault tolerance"**.
