# Performance là gì?

## Định nghĩa

> **Performance (hiệu năng)** của một hệ thống phần mềm là thước đo hệ thống **nhanh hay phản hồi tốt đến mức nào**, **với một mức tải (workload) cố định** và **một phần cứng (hardware) cố định**.

Khi đo hiệu năng, **phải giữ cố định 2 yếu tố**: **workload** và **hardware**. Nếu hai yếu tố này thay đổi thì hiệu năng cũng sẽ thay đổi theo, và kết quả đo không còn ý nghĩa để so sánh.

---

## Vì sao phải giữ cố định 2 yếu tố này?

### 1. Workload (tải công việc)

Workload gồm **lượng dữ liệu** và **lượng request**:

- **Dữ liệu lớn:** hệ thống chứa nhiều dữ liệu ở back-end thì dễ gặp vấn đề hiệu năng hơn so với khi dữ liệu ít.
- **Request nhiều:** lượng request lớn thì hệ thống cũng dễ gặp vấn đề hiệu năng hơn.

⚠️ Giữ workload cố định **không có nghĩa** là hệ thống không được phép nhận thêm request hay chứa thêm dữ liệu. Ta chỉ **cố định nó trong lúc đo** hiệu năng.

### 2. Hardware (phần cứng)

- Nếu dùng **phần cứng mạnh hơn** hoặc **tăng dung lượng/năng lực phần cứng**, vấn đề hiệu năng **thường biến mất** và hệ thống phản hồi tốt hơn.
- Điều này **chỉ đúng khi** nguyên nhân gây chậm nằm ở phần cứng.

---

## Đo performance bằng gì?

Khi **workload** và **hardware** đã cố định, hiệu năng được đo bằng:

| Loại xử lý | Thước đo |
|-----------|---------|
| **Request (xử lý trực tuyến)** | Hệ thống **trả response nhanh đến mức nào** cho mỗi request |
| **Batch processing (xử lý theo lô)** | Tiến trình batch **chạy xong nhanh đến mức nào** |

---

## Mục tiêu khi thiết kế performance

Thiết kế hiệu năng nhắm đến **2 mục tiêu**:

### 🎯 Mục tiêu 1: Ổn định khi workload tăng

- Khi **workload tăng**, hiệu năng phải **giữ ổn định**.
- Có thể **giảm nhẹ một chút** nhưng **không được giảm nghiêm trọng**.
- **Lý tưởng nhất** là hiệu năng **giữ nguyên**.

### 🎯 Mục tiêu 2: Cải thiện khi nâng cấp hardware

- Nếu hệ thống chậm **vì phần cứng không đủ năng lực hoặc không phù hợp**, thì khi **tăng năng lực** hoặc **dùng phần cứng tốt hơn**, hiệu năng **phải được cải thiện**.
- Nói cách khác, vấn đề hiệu năng do **thiếu năng lực phần cứng** phải **được giải quyết khi nâng cấp phần cứng**.

---

## Tóm tắt

```
Performance = Hệ thống nhanh/phản hồi tốt đến mức nào
              (với Workload cố định + Hardware cố định)

Đo bằng:
  ├── Request → thời gian nhận response
  └── Batch   → thời gian batch chạy xong

Mục tiêu thiết kế:
  ├── Workload ↑  → Performance giữ ổn định (không giảm mạnh)
  └── Hardware ↑  → Performance cải thiện (nếu trước đó chậm vì thiếu phần cứng)
```

> 💡 **Ý chính:** Hiệu năng chỉ có ý nghĩa khi **workload và hardware được cố định** lúc đo. Một hệ thống có hiệu năng tốt là hệ thống **giữ ổn định khi tải tăng**, và **nhanh hơn khi được nâng cấp phần cứng** nếu trước đó nó chậm vì thiếu phần cứng.
