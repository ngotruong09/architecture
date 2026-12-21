# 00. Tổng quan module Security (Bảo mật hệ thống)

> Bắt đầu **module mới: Security**. Bài này giới thiệu lộ trình các chủ đề sẽ học.

---

## 1. Bản đồ module

```
                                     SECURITY
                                        │
     ┌──────────────────┬───────────────┼────────────────────┬──────────────────────┐
     ▼                  ▼               ▼                    ▼                      │
 ① NETWORK         ② IDENTITY      ③ AUTHORIZATION     ④ COMMON                    │
    SECURITY          MANAGEMENT      (Phân quyền)        VULNERABILITIES          │
 (Bảo mật mạng)    (Định danh)                          (Lỗ hổng phổ biến)         │
 • Public key      • Quản lý danh  • Role-based access  • SQL Injection            │
   cryptography      tính user &     (RBAC)             • XSS (Cross-Site          │
 • Digital           service       • OAuth 2.0            Scripting)               │
   certificates    • Truyền        • JWT token          • CSRF (Cross-Site         │
   & signatures      credentials   • Xác minh token       Request Forgery)         │
 • HTTPS           • Xác minh                                                      │
 • Firewall        • Lưu trữ                                                       │
                     an toàn                                                       │
```

Thứ tự các chủ đề đi theo **hành trình của một request**:

```
  Kết nối qua mạng  ──►  Xác định "bạn là ai?"  ──►  "Bạn được làm gì?"  ──►  Chống khai thác lỗ hổng
  (Network Security)     (Identity / AuthN)          (Authorization / AuthZ)    (Vulnerabilities)
```

---

## 2. ① Network Security (Bảo mật mạng)

### Khi nào bảo mật mạng quan trọng?

| Tình huống | Mức độ quan trọng |
|------------|-------------------|
| User kết nối **từ xa qua Internet** | 🔴 **Cực kỳ quan trọng** |
| User kết nối **qua intranet** nhưng **từ xa** (ví dụ qua VPN, chi nhánh) | 🟠 Vẫn **đóng vai trò quan trọng** |
| **Service gọi service** **bên trong intranet** | 🟡 **Cũng cần được bảo vệ** |
| Có **giao dịch tài chính** hoặc **giao dịch nhạy cảm** | 🔴 **Cực kỳ quan trọng** |

> 💡 Ngay cả mạng nội bộ cũng **không mặc định là an toàn**. Lưu lượng service-to-service cũng phải được bảo vệ.

### Nội dung sẽ học
- **Public key cryptography** (mật mã khóa công khai): cách hoạt động và ý nghĩa thực sự.
- **Digital certificates** (chứng chỉ số) và **digital signatures** (chữ ký số).
- **Giao thức HTTPS**: là gì và hoạt động thế nào.
- **Firewall** (tường lửa): dùng để bảo vệ mạng ra sao.

---

## 3. ② Identity Management (Quản lý định danh)

Hệ thống quản lý **danh tính** của **user** và **service** như thế nào:
- **Credentials** (thông tin xác thực) được **truyền đi** ra sao.
- Credentials được **xác minh** ra sao.
- Credentials được **lưu trữ an toàn** ra sao.

---

## 4. ③ Authorization (Phân quyền)

Khi user hoặc service **đã truy cập được** vào hệ thống, ta cần **phân quyền** cho họ:
- Cấp **đúng loại quyền truy cập**, để họ:
  - **không thay đổi** những gì trong hệ thống mà họ **không được phép**,
  - **không truy cập hoặc sửa** dữ liệu mà họ **không được phép**.

### Nội dung sẽ học
- **Role-Based Access Control (RBAC)**: cách mô hình hóa phân quyền theo vai trò.
- **OAuth 2.0**: cách thực hiện ủy quyền.
- **JWT (JSON Web Token)**: là gì, giúp ích gì cho phân quyền.
- Cách **xác minh (verify) token**.

---

## 5. ④ Common Vulnerabilities (Các lỗ hổng phổ biến)

Tìm hiểu **hệ thống có thể bị khai thác** như thế nào, và **developer hoặc architect** cần lưu ý gì để bảo vệ hệ thống:

| Lỗ hổng | Tên đầy đủ | Ý tưởng ngắn (bổ sung) |
|---------|-----------|------------------------|
| **SQL Injection** | | Chèn mã SQL độc hại vào dữ liệu đầu vào |
| **XSS** | Cross-Site Scripting | Chèn script độc hại vào trang web để chạy trên trình duyệt nạn nhân |
| **CSRF** | Cross-Site Request Forgery | Lừa trình duyệt của user đã đăng nhập gửi request ngoài ý muốn |

---

## 6. Phân biệt AuthN và AuthZ (bổ sung)

| | **Authentication (AuthN)**: Xác thực | **Authorization (AuthZ)**: Phân quyền |
|---|---|---|
| Câu hỏi | **"Bạn là ai?"** | **"Bạn được phép làm gì?"** |
| Thuộc phần | ② Identity Management | ③ Authorization |
| Ví dụ | Đăng nhập bằng username/password, OTP | User role "Viewer" chỉ được đọc, không được sửa |
| Thứ tự | **Trước** | **Sau** (phải biết là ai rồi mới phân quyền) |

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Bộ ba CIA:** mục tiêu cốt lõi của bảo mật thông tin.
>   - **Confidentiality** (bí mật): chỉ người được phép mới đọc được. Liên quan mã hóa và HTTPS.
>   - **Integrity** (toàn vẹn): dữ liệu không bị sửa trái phép. Liên quan chữ ký số và hash.
>   - **Availability** (sẵn sàng): đã học ở [module Reliability](../reliability/00-overview.md).
> - **Zero Trust:** nguyên tắc "**không tin bất kỳ ai, kể cả trong mạng nội bộ**, luôn xác minh". Đây chính là lý do bài giảng nói service-to-service trong intranet cũng phải được bảo vệ, ví dụ bằng **mTLS** (mutual TLS).
> - **OWASP Top 10:** danh sách 10 rủi ro bảo mật web phổ biến nhất, cập nhật định kỳ. SQL Injection và XSS thuộc nhóm **Injection**. Đây là tài liệu tham khảo chuẩn cho developer và architect.
> - **Defense in Depth** (phòng thủ nhiều lớp): không dựa vào **một** lớp bảo vệ duy nhất. Network, identity, authorization và code an toàn bổ trợ cho nhau, đúng như cấu trúc module này.

---

## 💡 Ý chính

> Module Security gồm 4 phần:
> 1. **Network Security:** public key cryptography, chứng chỉ số và chữ ký số, HTTPS, firewall. Quan trọng với kết nối từ xa, Internet, service-to-service, và đặc biệt là **giao dịch tài chính hoặc nhạy cảm**.
> 2. **Identity Management:** quản lý danh tính user và service, cách **truyền**, **xác minh** và **lưu trữ an toàn** credentials.
> 3. **Authorization:** cấp **đúng quyền**, gồm RBAC, OAuth 2.0, JWT và xác minh token.
> 4. **Common Vulnerabilities:** SQL Injection, XSS, CSRF, và cách developer/architect phòng chống.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "**CSS** attacks" | **XSS** attacks (Cross-Site Scripting) | Lỗi nhận dạng. Viết tắt chuẩn là **XSS** để tránh nhầm với CSS (Cascading Style Sheets) |
| "cross-site **resource** forgery" | cross-site **request** forgery (**CSRF**) | Thuật ngữ chuẩn là "Request" |
| "what is **HTTPs** protocol" | **HTTPS** | Viết hoa đúng chuẩn |
| "especially **in when** there are financial transactions" | especially **when** | Thừa "in" |
| "and **for how** firewalls are used" | and **how** firewalls are used | Thừa "for" |
