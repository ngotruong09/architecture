# Bài 38: Ôn tập module Security

> 🎉 **Chúc mừng đã hoàn thành chủ đề Security!** Đây là phần ôn nhanh **những gì đã học**. Sơ đồ áp dụng vào hệ thống, mục lục đầy đủ và mind map nằm ở [bài 34: Tổng hợp](34-security-recap-system.md).

---

## 1. Lộ trình đã đi qua

```
  ① MẬT MÃ HỌC          ② TRUYỀN DỮ LIỆU AN TOÀN    ③ AUTHENTICATION &         ④ LỖ HỔNG PHỔ BIẾN
  (encryption works)    (SSL/TLS, HTTPS)            AUTHORIZATION
  ────────────────      ──────────────────────      ──────────────────────      ──────────────────
  Đối xứng              Vai trò của mã hóa          Truyền credentials          SQL Injection
  Khóa công khai   ──►  và chứng chỉ số       ──►   Lưu credentials (server) ──► XSS
  Hashing               TLS handshake               Lưu token (client)          CSRF
  Chữ ký số             HTTPS                       Xác minh credentials/token
  Chứng chỉ số          (+ Firewall, DMZ)           RBAC, OAuth2 (microservices)
```

---

## 2. Chi tiết từng phần

### ① Mật mã học: cách mã hóa hoạt động

| Câu hỏi đã trả lời | Bài |
|---|---|
| **Mã hóa khóa đối xứng** là gì? | [03](03-symmetric-key-encryption.md) |
| **Mã hóa khóa công khai** là gì? | [04](04-public-key-encryption.md) |
| **Hashing** là gì? Dùng hashing cho **chữ ký số** và **chứng chỉ** thế nào? | [07](07-hashing.md), [08](08-digital-signatures.md), [09](09-digital-certificates.md), [10](10-certificate-chain-of-trust.md) |

### ② Truyền dữ liệu an toàn qua mạng

| Câu hỏi đã trả lời | Bài |
|---|---|
| **Mã hóa** và **chứng chỉ số** đóng vai trò gì khi truyền dữ liệu? | [05](05-secure-communication-ssl-tls.md), [06](06-ssl-tls-progress-recap.md) |
| **SSL/TLS** hoạt động thế nào, dùng qua **HTTPS** ra sao? | [11](11-tls-handshake-revisited.md), [12](12-tls-termination-in-practice.md) |
| *(Bổ sung)* Firewall và vùng mạng | [13](13-firewall-basics.md), [14](14-firewall-network-zones.md) |

### ③ Client kết nối an toàn: authentication và authorization

**Authentication:**

| Câu hỏi đã trả lời | Bài |
|---|---|
| Client **truyền credentials** lên server thế nào? | [18](18-credential-transfer-methods.md) |
| Lưu credentials **phía server** ở đâu? | [19](19-server-side-credential-storage.md) |
| Có token rồi thì lưu **phía client** ở đâu? | [32](32-client-side-token-storage.md) |
| Server **xác minh** token/credentials (password) thế nào? | [20](20-stateful-authentication.md), [21](21-stateless-authentication.md), [22](22-single-sign-on-stateless.md), [31](31-token-formats-jwt-vs-saml.md) |

**Authorization:**

| Câu hỏi đã trả lời | Bài |
|---|---|
| **Role-based authorization** (RBAC) | [23](23-role-based-access-control.md), [24](24-rbac-system-model.md) |
| **OAuth2**, và cách dùng trong hệ thống **microservices** nhiều service | [25](25-authorization-large-scale-oauth2-api-key.md)–[31](31-token-formats-jwt-vs-saml.md) |

*(Thêm: **bảo mật data at rest**: hash password, TDE, client encryption, xem [bài 33](33-data-at-rest-security.md).)*

### ④ Lỗ hổng phổ biến và cách phòng chống

| Lỗ hổng | Phòng chống chính | Bài |
|---|---|---|
| **SQL Injection** | Prepared statement | [35](35-sql-injection.md) |
| **XSS** | Validate input + output encoding, CSP, HttpOnly | [36](36-cross-site-scripting-xss.md) |
| **CSRF** | CSRF token, SameSite cookie | [37](37-cross-site-request-forgery-csrf.md) |

---

## 3. Câu hỏi tự kiểm tra

> Thử trả lời không nhìn tài liệu. Bấm link để xem lại bài.

1. Vì sao TLS dùng **cả** mã hóa bất đối xứng **lẫn** đối xứng? → [05](05-secure-communication-ssl-tls.md)
2. Chữ ký số đảm bảo những gì mà HMAC **không** đảm bảo được? → [07](07-hashing.md), [08](08-digital-signatures.md)
3. Trình duyệt kiểm tra chứng chỉ của `bank.com` theo chuỗi tin cậy thế nào? → [10](10-certificate-chain-of-trust.md)
4. **401** và **403** khác nhau ra sao? → [16](16-authentication-vs-authorization.md)
5. Stateful và stateless authentication: ưu nhược điểm chính, nhất là chuyện **revoke**? → [20](20-stateful-authentication.md), [21](21-stateless-authentication.md)
6. Vì sao Auth Code Flow trả **code** chứ không trả **token** ngay? → [27](27-oauth2-authorization-code-flow.md)
7. Vì sao **RS256** an toàn hơn **HS256** khi có nhiều resource server? → [31](31-token-formats-jwt-vs-saml.md)
8. TDE **không** bảo vệ được trước ai? → [33](33-data-at-rest-security.md)
9. Vì sao cookie `HttpOnly` chống được XSS **đánh cắp** token nhưng lại **cần thêm** biện pháp chống CSRF? → [32](32-client-side-token-storage.md), [36](36-cross-site-scripting-xss.md), [37](37-cross-site-request-forgery-csrf.md)

---

## 💡 Ý chính

> Module Security gồm **4 mảng lớn**:
> 1. **Mật mã:** đối xứng, khóa công khai, hashing, chữ ký số, chứng chỉ số.
> 2. **Truyền dữ liệu an toàn:** SSL/TLS và HTTPS, cùng vai trò của mã hóa và chứng chỉ.
> 3. **Authentication & Authorization:**
>    - Truyền, lưu (server/client) và xác minh credentials/token.
>    - **RBAC** và **OAuth2** cho hệ thống nhiều microservice.
> 4. **Lỗ hổng phổ biến:** SQL Injection, XSS, CSRF, và cách phòng chống.
>
> ➡️ Hoàn thành chủ đề Security, sẵn sàng sang **chủ đề tiếp theo**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**symmetry** key cryptography / **symmetry** key encryption" | **symmetric** key | Sai từ (lỗi lặp lại từ các bài trước) |
| "Congratulations **for** finishing" | Congratulations **on** finishing | Sai giới từ |
| "as part of authentication, we **learn** how" | we **learned** how | Sai thì |
| "Once it **reaches to** the server" | Once it **reaches** the server | Thừa giới từ |
