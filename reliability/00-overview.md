# Tổng quan module System Reliability (Độ tin cậy hệ thống)

---

## 1. Bối cảnh: hệ thống phân tán và lỗi cục bộ

- Đã học: muốn hệ thống **thực sự scalable** thì phải **scale ngang (horizontally scalable)**.
- Hệ thống scale ngang chính là **hệ thống phân tán (distributed system)** có **rất nhiều thành phần**.
- Khi hệ thống có **nhiều thành phần**, và **mỗi thành phần có nhiều instance**, thì **luôn có khả năng xảy ra lỗi cục bộ (partial failure)**: một phần hệ thống hỏng trong khi phần còn lại vẫn chạy.
- Trong hệ thống có partial failure, các thuộc tính sau trở nên **cực kỳ quan trọng**:
  - **Reliability** (độ tin cậy)
  - **Availability** (tính sẵn sàng)
  - **Fault tolerance** (khả năng chịu lỗi)

> 🎯 **Mục tiêu chính của module:** **làm cho hệ thống chịu lỗi tốt hơn (more fault-tolerant)**, tức là **thiết kế và kiến trúc các thuộc tính này vào hệ thống**.

---

## 2. Nội dung module

### Phần A: Thiết kế khả năng chịu lỗi (Fault Tolerance)

| # | Chủ đề | Nội dung |
|---|---|---|
| 1 | **Partial failures** | Lỗi cục bộ là gì |
| 2 | **Redundancy** (dự phòng) | Cách **kiến trúc dự phòng** vào hệ thống: **Hot**, **Warm**, **Cold redundancy** là gì và thiết kế thế nào |
| 3 | **Fault detection** (phát hiện lỗi) | Qua **health check** và **monitoring** |
| 4 | **Recovery** (khôi phục) | Khôi phục hệ thống khi có lỗi, với cách làm **khác nhau** cho **stateless system** và **stateful system** |

### Phần B: Tính ổn định hệ thống (System Stability)

- Nhìn hệ thống **đang vận hành (under operations)**: **làm gì thêm để nó ổn định hơn**?
- Các **design pattern** giúp hệ thống **ổn định và tin cậy hơn**:

| Pattern | Ý nghĩa ngắn gọn |
|---|---|
| **Timeout** | Không chờ vô hạn một lời gọi |
| **Circuit Breaker** | Ngắt lời gọi tới thành phần đang lỗi để tránh lỗi lan truyền |
| **Fail Fast** | Phát hiện và báo lỗi sớm thay vì để request treo |
| **Shed Load** | Chủ động từ chối bớt tải khi quá tải để bảo vệ hệ thống |

---

## Sơ đồ tóm tắt

```
System Reliability
├── Bối cảnh: distributed system ⇒ partial failures
│   └── Reliability, Availability, Fault tolerance
├── A. Fault Tolerance (thiết kế)
│   ├── Partial failures
│   ├── Redundancy: Hot / Warm / Cold
│   ├── Fault detection: Health check + Monitoring
│   └── Recovery: Stateless vs Stateful
└── B. System Stability (vận hành)
    ├── Timeout
    ├── Circuit Breaker
    ├── Fail Fast
    └── Shed Load
```

> 💡 **Ý chính:** Hệ thống scale ngang là hệ thống phân tán, nên **partial failure là điều tất yếu**. Module này dạy cách **chịu lỗi** (redundancy, phát hiện lỗi, khôi phục) và **giữ hệ thống ổn định** (timeout, circuit breaker, fail fast, shed load).

---

### Ghi chú sửa lỗi transcript
- "**fall** tolerance" → "**fault** tolerance".
