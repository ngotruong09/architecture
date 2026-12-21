# Mở đầu phần Caching

## Chuyển phần

| # | Phần | Câu hỏi | Trạng thái |
|---|-----|--------|-----------|
| 1 | **Serial request latency** | Làm sao **giảm latency của một request**? | ✅ Đã học (bài 07 → 16) |
| 2 | **Concurrent request latency** | Làm sao **giảm latency của các request đồng thời**? | ✅ Đã học (bài 17 → 27) |
| 3 | **Caching** | Một **khía cạnh khác** của performance | ▶️ **Bắt đầu từ đây** |

## Caching là gì trong bối cảnh này?

> 🔑 Làm request **hiệu quả hơn** bằng cách **cache một số dữ liệu**, rồi **phục vụ request từ cache**, **thay vì thực sự thực thi chúng**.

```
Không cache:   Request ──▶ [ Thực thi đầy đủ: xử lý, gọi service, truy vấn DB... ] ──▶ Response
                                         (tốn thời gian)

Có cache:      Request ──▶ [ Cache ] ──▶ Response   ⚡ (bỏ qua việc thực thi)
```

## Lộ trình toàn module

```
System Performance
│
├── Giảm Latency
│     ├── 1. Serial request latency     ✅ (Network, Memory, Disk, CPU)
│     └── 2. Concurrent request latency ✅ (Queuing, Locking, Deadlock, Coherence)
│
└── 3. CACHING                          ▶️ BẮT ĐẦU TỪ ĐÂY
       (theo bài tổng quan: cache dữ liệu tĩnh, cache dữ liệu động,
        thách thức khi cache, lợi ích cho hiệu năng)
```

> 💡 **Ý chính:** Sau khi học cách **giảm latency cho từng request** và **cho nhiều request đồng thời**, khóa học chuyển sang **Caching**: thay vì **thực thi request mỗi lần**, ta **lưu sẵn kết quả/dữ liệu** và **trả về trực tiếp từ cache**, khiến request **hiệu quả hơn rất nhiều**.
