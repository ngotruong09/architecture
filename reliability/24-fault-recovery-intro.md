# Fault Recovery (Khôi phục từ lỗi): giới thiệu

---

## Nhìn lại: đang ở đâu?

| Bước | Nội dung | Trạng thái | Bài |
|---|---|---|---|
| **1. Redundancy** | Redundancy là gì, các loại (hot/warm/cold), cách provision cho từng thành phần | ✅ Xong | [10](10-redundancy.md) → [17](17-datacenter-redundancy.md) |
| **2. Detect** | Phát hiện lỗi **khi chúng xảy ra** (external monitoring, heartbeat) | ✅ Xong | [18](18-fault-detection-intro.md) → [23](23-fault-detection-recap.md) |
| **3. Recover** | **Khôi phục hệ thống** từ các lỗi đã phát hiện | ⏭️ **Tiếp theo** | |

---

## Bước 3: Recovery

- Học **cách khôi phục hệ thống** từ **các lỗi đã phát hiện**.
- **Dùng chính redundancy đã provision** để **khôi phục** từ những lỗi đang được phát hiện.

```
   ✅ 1. PROVISION REDUNDANCY ──► ✅ 2. DETECT FAULTS ──► ⏭️ 3. RECOVER
            │                                                 ▲
            └──────── redundancy được DÙNG để recover ────────┘
```

> 💡 **Ý chính:** Đã xong **redundancy** và **detection**. Tiếp theo là **recovery**: **dùng redundancy đã chuẩn bị** để **khôi phục hệ thống** khi phát hiện lỗi. Theo tổng quan module, cách khôi phục sẽ **khác nhau** cho **stateless** và **stateful**.
