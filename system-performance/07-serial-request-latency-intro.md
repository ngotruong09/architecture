# Mở đầu phần Serial Request Latency

## Nhắc lại

- Muốn **cải thiện hiệu năng** hệ thống thì phải **giảm latency** của nó.
- Ở bài **Performance Principles** (xem [04-performance-principles.md](04-performance-principles.md)), ta đã biết có **2 loại latency**:
  1. **Serial request latency**: latency khi xử lý **từng request một (tuần tự)**
  2. **Parallel / Concurrent request latency**: latency khi xử lý **nhiều request đồng thời**

## Liên kết nguyên tắc với loại latency

| Loại latency | Nguyên tắc tương ứng | Khi nào học |
|-------------|---------------------|-------------|
| **Serial request latency** | **Efficiency** (hiệu quả) | ▶️ **Bắt đầu ngay ở phần này** |
| **Parallel / Concurrent request latency** | **Concurrency** (đồng thời) | ⏭️ Học **sau** |

## Lộ trình

```
Giảm Latency
│
├── 1. Serial request latency      ◀── BẮT ĐẦU TỪ ĐÂY
│      └── Nguyên tắc: Efficiency
│
└── 2. Concurrent request latency  (học sau)
       └── Nguyên tắc: Concurrency
```

> 💡 **Ý chính:** Phần tiếp theo của khóa học tập trung vào **Serial request latency**, tức là **cách làm từng request riêng lẻ chạy nhanh hơn** bằng nguyên tắc **Efficiency**. Phần **Concurrent request latency** với nguyên tắc **Concurrency** sẽ học sau.
