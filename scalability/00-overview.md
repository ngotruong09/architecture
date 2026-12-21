# Tổng quan module System Scalability (Khả năng mở rộng hệ thống)

Module này học về **khả năng mở rộng (scalability)** của hệ thống và **các cách làm cho hệ thống mở rộng được**. Nội dung chia thành **4 phần lớn**:

---

## 1. Hiểu về Scalability

Phần nền tảng, gồm các khái niệm:

- **Scalability là gì?**
- **Vertical scalability** (mở rộng theo chiều dọc): nâng cấp sức mạnh của một máy.
- **Horizontal scalability** (mở rộng theo chiều ngang): thêm nhiều máy.

---

## 2. Các kỹ thuật để mở rộng theo chiều ngang (Horizontal Scalability)

Đây là **một trong những trọng tâm của module**. Các kỹ thuật gồm:

| # | Kỹ thuật | Ý nghĩa ngắn gọn |
|---|----------|------------------|
| 1 | **Replication** (nhân bản) | Chạy nhiều bản sao của thành phần hoặc dữ liệu |
| 2 | **Services** (tách dịch vụ) | Chia hệ thống thành nhiều service độc lập |
| 3 | **Caching** (bộ nhớ đệm) | Giảm tải cho các thành phần phía sau |
| 4 | **Asynchronous processing** (xử lý bất đồng bộ) | Không bắt người dùng chờ, xử lý dần ở phía sau |
| 5 | **Partitioning** (phân vùng) | Chia nhỏ hệ thống hoặc dữ liệu thành nhiều phần |

---

## 3. Cân bằng tải (Load Balancing)

Khi đã biết cách scale hệ thống, câu hỏi tiếp theo là **phân phối request cho hệ thống đã scale như thế nào**:

- **Các loại load balancer** khác nhau.
- **Discovery service** (dịch vụ khám phá): cách tìm ra các instance và các load balancer.
- **DNS**: vai trò của DNS trong cân bằng tải.
- **Cân bằng tải cho giải pháp toàn cầu (global)**: hệ thống chạy ở nhiều vùng địa lý.

---

## 4. Microservices

Microservices giúp đạt **mức độ scalability cao nhất**, nên module xem xét **mọi khía cạnh quan trọng của microservices mà một kiến trúc sư cần biết**:

- **Kiến trúc microservices** (microservices architecture).
- **Thách thức khi thực hiện transaction** (giao dịch) trên nhiều microservice.
- **SAGA pattern**: cách SAGA giúp vượt qua các thách thức đó.
- **Compensating transactions** (giao dịch bù trừ) dùng SAGA pattern, tức là "hoàn tác" các bước đã làm khi một bước sau bị lỗi.
- **NoSQL databases**: NoSQL giúp đạt mức scalability cao nhất như thế nào.

---

## Sơ đồ tóm tắt

```
System Scalability
├── 1. Hiểu Scalability
│   ├── Scalability là gì
│   ├── Vertical scalability (scale up)
│   └── Horizontal scalability (scale out)
├── 2. Kỹ thuật Horizontal Scalability  ← trọng tâm
│   ├── Replication
│   ├── Services
│   ├── Caching
│   ├── Asynchronous processing
│   └── Partitioning
├── 3. Load Balancing
│   ├── Các loại load balancer
│   ├── Discovery service
│   ├── DNS
│   └── Load balancing cho hệ thống global
└── 4. Microservices
    ├── Kiến trúc microservices
    ├── Thách thức transaction
    ├── SAGA pattern & compensating transactions
    └── NoSQL databases
```

> 💡 **Ý chính:** Module đi từ **hiểu scalability** (dọc và ngang), sang **các kỹ thuật scale ngang** (replication, services, caching, async, partitioning), rồi **cân bằng tải** cho hệ thống đã scale, và cuối cùng là **microservices** (kiến trúc, transaction, SAGA, NoSQL) để đạt mức scalability cao nhất.
