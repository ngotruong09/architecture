# Ba bước thiết kế hệ thống Fault Tolerant

Để **thực sự tạo ra một thiết kế chịu lỗi (fault tolerant design)**, có **3 bước**:

| Bước | Tên | Nội dung |
|---|---|---|
| **1** | **Provision Redundancy** (chuẩn bị dự phòng) | Học **redundancy là gì** và **các cách cung cấp redundancy** |
| **2** | **Detect Faults** (phát hiện lỗi) | Xây dựng hệ thống **tự động (automated) phát hiện lỗi** đang xảy ra |
| **3** | **Recover** (khôi phục) | Phát hiện lỗi xong thì **khôi phục** bằng cách **dùng redundancy đã chuẩn bị** |

```
   ┌──────────────────────┐      ┌──────────────────────┐      ┌──────────────────────┐
   │ 1. PROVISION         │      │ 2. DETECT            │      │ 3. RECOVER           │
   │    REDUNDANCY        │ ───► │    FAULTS            │ ───► │    using the         │
   │ (chuẩn bị dự phòng)  │      │ (tự động phát hiện)  │      │    redundancy        │
   └──────────────────────┘      └──────────────────────┘      └──────────────────────┘
            ▲                                                             │
            └───────────────── recovery DÙNG redundancy đã có ─────────────┘
```

---

## Mối liên hệ giữa ba bước

- **Redundancy** là **nền tảng**. Không có dự phòng thì **không có gì để chuyển sang** khi lỗi xảy ra.
- **Detect** phải **tự động**, để biết **khi nào** cần khôi phục.
- **Recover** **sử dụng chính redundancy** đã chuẩn bị ở bước 1.

> 🔗 Khớp với 3 khả năng cốt lõi ở [bài 07](07-fault-tolerance.md) (**Detect → Handle → Recover**), cộng thêm bước nền tảng là **Redundancy**.

---

## Bước tiếp theo

Bắt đầu với **bước 1**: hiểu **redundancy là gì** và **các cách khác nhau** để chuẩn bị redundancy trong hệ thống, sao cho khi **phát hiện lỗi** thì có thể **khôi phục hệ thống**.

> 💡 **Ý chính:** Thiết kế fault tolerance = **(1) Provision redundancy → (2) Tự động detect fault → (3) Recover bằng redundancy**.
