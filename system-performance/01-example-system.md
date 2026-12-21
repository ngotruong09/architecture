# Hệ thống ví dụ dùng cho bài học về Performance

Để học **cách cải thiện hiệu năng** hoặc **cách thiết kế hệ thống có hiệu năng tốt ngay từ đầu**, khóa học dùng **một hệ thống mẫu**. Ta sẽ xem hệ thống này gặp vấn đề hiệu năng gì và cải thiện nó ra sao.

Hệ thống mẫu này **khá điển hình**: nó giống phần lớn các hệ thống phần mềm ta gặp hằng ngày.

---

## Các thành phần của hệ thống

| # | Thành phần | Vai trò |
|---|-----------|---------|
| 1 | **Web Browser** | Nơi người dùng truy cập vào hệ thống |
| 2 | **Web Application** | Ứng dụng web, người dùng mở qua trình duyệt. Nó **lấy dữ liệu từ service** |
| 3 | **Service (Business Application)** | Ứng dụng xử lý nghiệp vụ. Nó **lấy dữ liệu từ database** |
| 4 | **Database (RDBMS)** | Nơi lưu dữ liệu. Trong bài này, database được **giả định là cơ sở dữ liệu quan hệ (RDBMS)** |
| 5 | **Reporting component** | Thành phần làm báo cáo, chạy **batch processing** (xử lý theo lô) |

### Ghi chú

- **Về Service:** thực tế có thể có **nhiều service**, như trong kiến trúc **SOA (Service Oriented Architecture)** hoặc **Microservices**. Nhưng để bàn về hiệu năng cho đơn giản, bài học **chỉ dùng một service**.
- **Về Reporting:** thành phần này làm 3 việc:
  1. **Đọc** dữ liệu từ database
  2. **Xử lý** dữ liệu đó
  3. **Ghi** kết quả trở lại database

---

## Sơ đồ kiến trúc

```
┌─────────────┐      ┌─────────────────┐      ┌──────────────────────┐      ┌──────────────┐
│ Web Browser │ ───▶ │ Web Application │ ───▶ │ Service              │ ───▶ │  Database    │
└─────────────┘      └─────────────────┘      │ (Business App)       │      │  (RDBMS)     │
                                              └──────────────────────┘      └──────┬───────┘
                                                                                   │ ▲
                                                                           đọc dữ  │ │ ghi kết
                                                                           liệu    ▼ │ quả
                                                                            ┌──────────────────┐
                                                                            │ Reporting        │
                                                                            │ (Batch process)  │
                                                                            └──────────────────┘
```

Luồng dữ liệu chính: **Browser → Web App → Service → Database**

Luồng phụ: **Reporting ⇄ Database** (đọc dữ liệu, xử lý theo lô, rồi ghi lại)

---

## Bước tiếp theo

Dựa trên hệ thống này, khóa học sẽ đi theo 2 bước:

1. Xác định **hệ thống có thể gặp những vấn đề hiệu năng nào**
2. Tìm **cách giải quyết** từng vấn đề đó

> 💡 **Ý chính:** Hệ thống mẫu gồm **Browser → Web App → Service → RDBMS**, cộng thêm một thành phần **Reporting** chạy batch đọc và ghi vào database. Hệ thống này được giữ đơn giản có chủ đích (chỉ một service) để tập trung vào chuyện hiệu năng.
