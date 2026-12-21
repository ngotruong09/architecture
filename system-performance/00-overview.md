# Tổng quan module System Performance (Hiệu năng hệ thống)

Bài giới thiệu này nói qua các chủ đề sẽ học trong module, theo **4 phần lớn**:

---

## 1. Hiểu về hiệu năng (Performance)

Phần đầu giúp nắm khái niệm nền tảng:

- **Hiệu năng là gì?**
- **Vấn đề hiệu năng trông như thế nào?** Tức là các dấu hiệu khi hệ thống chạy kém.
- **Đo hiệu năng bằng cách nào?**
- **Hiệu năng phụ thuộc vào những nguyên tắc nào?**

---

## 2. Giảm độ trễ (Minimize Latency)

Đây là phần chính: **thiết kế hoặc cải thiện hiệu năng hệ thống**, bắt đầu bằng việc giảm độ trễ. Có nhiều cách để giảm độ trễ, và chúng được gom vào **4 nhóm**:

| # | Nhóm | Ý nghĩa |
|---|------|---------|
| 1 | **CPU** | Tận dụng CPU tối đa |
| 2 | **Bộ nhớ (Memory)** | Giảm độ trễ do bộ nhớ gây ra |
| 3 | **Mạng (Network)** | Giảm độ trễ khi truyền dữ liệu qua mạng |
| 4 | **Ổ đĩa (Disk)** | Dùng ổ đĩa hiệu quả hơn và giảm độ trễ đọc/ghi đĩa |

---

## 3. Xử lý đồng thời (Concurrency): tăng throughput

Sau khi biết cách giảm độ trễ, phần tiếp theo là **làm sao tăng throughput**, tức là số lượng công việc hệ thống xử lý được trong một đơn vị thời gian.

Phần này có nhiều nội dung, nhưng **trọng tâm là Locking (khóa)**:

- **Locking** và **Coherence** (tính nhất quán dữ liệu) ảnh hưởng thế nào đến hiệu năng, theo cả hướng làm tốt lên lẫn làm tệ đi.
- Hai kiểu khóa:
  - **Pessimistic Locking** (khóa bi quan)
  - **Optimistic Locking** (khóa lạc quan)
- **Khi nào nên dùng kiểu nào** để cải thiện hiệu năng.

---

## 4. Caching (Bộ nhớ đệm)

Phần cuối của module:

- **Cache dữ liệu tĩnh (static data)** như thế nào?
- **Cache dữ liệu động (dynamic data)** như thế nào?
- **Những thách thức** khi cache dữ liệu.
- **Caching giúp cải thiện hiệu năng** ra sao.

---

## Sơ đồ tóm tắt

```
System Performance
├── 1. Hiểu Performance
│   ├── Performance là gì
│   ├── Vấn đề performance trông ra sao
│   ├── Cách đo lường
│   └── Các nguyên tắc chi phối
├── 2. Giảm Latency
│   ├── Tận dụng tối đa CPU
│   ├── Giảm độ trễ Memory
│   ├── Giảm độ trễ Network
│   └── Dùng Disk hiệu quả, giảm độ trễ Disk
├── 3. Concurrency (tăng Throughput)
│   ├── Vai trò của Locking & Coherence
│   └── Pessimistic Locking vs Optimistic Locking
└── 4. Caching
    ├── Cache dữ liệu tĩnh
    ├── Cache dữ liệu động
    ├── Thách thức khi cache
    └── Lợi ích với hiệu năng
```

> 💡 **Ý chính:** Module đi từ **hiểu và đo hiệu năng**, sang **giảm độ trễ** (CPU, bộ nhớ, mạng, đĩa), rồi **tăng throughput** (chủ yếu qua locking), và cuối cùng là **caching**.
