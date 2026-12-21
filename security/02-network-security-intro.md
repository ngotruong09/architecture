# 02. Giới thiệu phần Network Security (Bảo mật mạng)

> Bài chuyển tiếp ngắn: bắt đầu **phần ① Network Security** của module Security (xem lộ trình ở [bài 00](00-overview.md)).

---

## 1. Vì sao bắt đầu từ Network Security?

- Network Security có lẽ là **phần nền tảng nhất** của bảo mật cho **bất kỳ hệ thống phần mềm nào**.
- Mọi tương tác giữa **client và hệ thống**, và giữa **service với service**, đều đi qua **mạng**. Nếu mạng không an toàn thì các lớp bảo mật phía trên (định danh, phân quyền...) đều có thể bị vô hiệu hóa.

```
  ┌───────────────────────────────────────────────┐
  │  ④ Phòng chống lỗ hổng (SQLi, XSS, CSRF)      │
  ├───────────────────────────────────────────────┤
  │  ③ Authorization (RBAC, OAuth 2.0, JWT)       │
  ├───────────────────────────────────────────────┤
  │  ② Identity Management (credentials)          │
  ├───────────────────────────────────────────────┤
  │  ① NETWORK SECURITY  ◄── nền móng (bắt đầu)   │
  └───────────────────────────────────────────────┘
```

> Ví dụ: nếu password đăng nhập (②) đi qua mạng **không mã hóa**, kẻ **Man-in-the-Middle** có thể đọc trộm. Khi đó cơ chế xác thực tốt đến đâu cũng vô nghĩa.

---

## 2. Các mối quan tâm mà phần này giải quyết

Từ [bài 01 – Security Concerns](01-security-concerns.md), phần Network Security tập trung vào:

| # | Mối quan tâm | Công cụ sẽ học |
|---|--------------|----------------|
| ③ | Client có đang kết nối **đúng hệ thống thật** không? | **Digital certificate**, chữ ký số |
| ④ | Dữ liệu trên đường truyền có bị **MITM** đọc được không? | **Public key cryptography**, **HTTPS** |
| ①, ⑥ | Chặn truy cập mạng **không hợp lệ** | **Firewall** |

---

## 💡 Ý chính

> - **Network Security** là phần **nền tảng nhất** của bảo mật hệ thống, nên được học **đầu tiên**.
> - Các bài tiếp theo sẽ đi qua: **public key cryptography**, **chứng chỉ số và chữ ký số**, **HTTPS**, **firewall**.

---

### Ghi chú sửa lỗi transcript

Bài chuyển tiếp ngắn, **không có lỗi nhận dạng**.
