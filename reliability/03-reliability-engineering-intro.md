# Giới thiệu Reliability Engineering

- Đã biết: hệ thống **có thể phát sinh lỗi hoặc partial failure** **ở bất kỳ đâu** và **bất kỳ lúc nào**.
- 👉 **Phải làm gì đó**, và việc đó gọi là **Reliability Engineering** (kỹ thuật độ tin cậy).

---

## Ba thuộc tính cốt lõi

Reliability engineering xoay quanh **3 thuật ngữ**, cũng là **3 thuộc tính hệ thống** cần xây dựng để **bảo vệ hệ thống khỏi partial failure** trong hệ thống phân tán:

| # | Thuộc tính | Tiếng Việt |
|---|---|---|
| 1 | **Reliability** | Độ tin cậy |
| 2 | **Availability** | Tính sẵn sàng |
| 3 | **Fault Tolerance** | Khả năng chịu lỗi |

```
                 RELIABILITY ENGINEERING
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
   Reliability       Availability     Fault Tolerance
        └─────────────────┴─────────────────┘
          ⇒ bảo vệ hệ thống trước partial failures
```

---

## Lộ trình

1. **Hiểu rõ từng thuật ngữ**: đây là **mục tiêu** cần đạt khi xây dựng phần mềm tin cậy.
2. **Cách kiến trúc (architect)** các thuộc tính này vào hệ thống.

> 💡 **Ý chính:** **Reliability engineering** = xây dựng **3 thuộc tính** **Reliability, Availability, Fault Tolerance** để hệ thống **chịu được partial failure**. Bài sau sẽ định nghĩa từng thuật ngữ.
