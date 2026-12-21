# 15. Giới thiệu phần Identity Management (Quản lý định danh)

> Bài chuyển tiếp ngắn: bắt đầu **chủ đề mới**, **Identity Management**. Đây là phần ② trong lộ trình module Security ([bài 00](00-overview.md)).

---

## 1. Vị trí trong module

```
  ① NETWORK SECURITY  ✅ (đã xong: mã hóa, hashing, chữ ký số, certificate, TLS, firewall)
        │
        ▼
  ② IDENTITY MANAGEMENT  ◄── bắt đầu từ bài này
        │   "Hệ thống XÁC THỰC (authenticate) user như thế nào?"
        ▼
  ③ AUTHORIZATION (RBAC, OAuth 2.0, JWT)
        ▼
  ④ COMMON VULNERABILITIES (SQL Injection, XSS, CSRF)
```

---

## 2. Chủ đề này học gì?

> **Hệ thống xác thực (authenticate) người dùng của mình như thế nào.**

Theo lộ trình ở [bài 00](00-overview.md) và các mối quan tâm ở [bài 01](01-security-concerns.md), phần này liên quan tới:

| Mối quan tâm ([bài 01](01-security-concerns.md)) | Câu hỏi |
|-------------------|---------|
| ② Định danh client | Client chứng minh **"tôi là ai"** bằng cách nào? |
| — | Credentials được **truyền đi**, **xác minh**, **lưu trữ an toàn** ra sao? |
| ⑩ Lưu credentials | Password được lưu thế nào? (liên hệ **hashing** ở [bài 07](07-hashing.md)) |
| ⑫ Single Sign-On | Đăng nhập **một lần** cho nhiều service? |

> Nhắc lại: ở [bài 06](06-ssl-tls-progress-recap.md) và [bài 11](11-tls-handshake-revisited.md), **user thường không xác thực trong TLS**, mà xác thực ở **tầng ứng dụng** (ví dụ username/password) sau khi kênh an toàn đã được tạo. **Đó chính là phạm vi của phần này.**

---

> 📝 **Bổ sung, ngoài bài giảng:** **Authentication (AuthN)** trả lời câu hỏi **"Bạn là ai?"**. **Authorization (AuthZ)**, phần ③, trả lời **"Bạn được làm gì?"**. Các yếu tố xác thực thường chia làm 3 nhóm:
> - **Something you know:** password, PIN.
> - **Something you have:** điện thoại nhận OTP, USB token, passkey.
> - **Something you are:** vân tay, khuôn mặt.
>
> Kết hợp từ 2 nhóm trở lên gọi là **MFA (Multi-Factor Authentication)**.

---

## 💡 Ý chính

> - Bắt đầu chủ đề **Identity Management**: học cách **hệ thống xác thực người dùng**.
> - Đây là bước **sau** khi đã có kênh an toàn (TLS), và **trước** khi phân quyền (Authorization).

---

### Ghi chú sửa lỗi transcript

Bài chuyển tiếp ngắn, **không có lỗi nhận dạng**.
