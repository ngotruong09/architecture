# Giới thiệu: các thành phần khác của hệ thống quy mô lớn

Đến giờ ta đã học **cách scale ngang (horizontally scale)** một hệ thống.

Khi xây dựng **hệ thống quy mô lớn (large scale system)** cần horizontal scalability, ta **còn cần thêm một số thành phần khác**:

| Thành phần | Vai trò |
|---|---|
| **Load Balancing** (cân bằng tải) | Phân phối request cho nhiều instance |
| **Discovery Service** (dịch vụ khám phá) | Tìm ra các instance hoặc service đang hoạt động |
| **DNS** | Phân giải tên miền, hỗ trợ cân bằng tải ở mức toàn cầu |
| **Auto Scaling** (tự động co giãn) | Tự động thêm hoặc bớt instance theo tải |

![Tổng quan load balancing](images/23-01-load-balancing-overview.png)

<sub>Nguồn Mermaid: [images/23-01-load-balancing-overview.mmd](images/23-01-load-balancing-overview.mmd)</sub>

> 💡 Phần tiếp theo sẽ đi vào **các khía cạnh này** của hệ thống quy mô lớn.
