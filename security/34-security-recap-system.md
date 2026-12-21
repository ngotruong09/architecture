# Bài 34: Tổng hợp: Áp dụng mọi biện pháp bảo mật vào hệ thống ví dụ

> Gom **mọi thứ đã học** trong module Security ([bài 00](00-overview.md)–[33](33-data-at-rest-security.md)) và **áp dụng vào hệ thống e-commerce** của khóa học. File này cũng là **mục lục** để ôn lại cả module.

---

## 1. Bức tranh toàn cảnh

```
                                   INTERNET
     ┌──────────────────┐                         ┌──────────────────┐
     │ Web client       │                         │ Mobile client    │
     │ (browser)        │                         │ iOS / Android    │
     │ token trong      │                         │ token trong      │
     │ cookie HttpOnly ④│                         │ Keychain/Keystore│
     └────────┬─────────┘                         └────────┬─────────┘
              │ HTTPS (TLS) ①                              │ HTTPS (TLS) ①
══════════════╪════════════════ FIREWALL ⑤ ════════════════╪═══════════════════
              ▼                                            ▼
  ┌─────────────────────── DMZ (chỉ mở port 443) ⑤ ───────────────────────────┐
  │   ┌──────────────────────┐                ┌──────────────────────┐        │
  │   │ External LB          │                │ External LB          │        │
  │   │ 🔒 cert + private key │ ← TLS kết thúc │ 🔒 cert + private key │        │
  │   └──────────┬───────────┘   tại đây ①    └──────────┬───────────┘        │
  │              ▼ HTTP (hoặc TLS nội bộ)                ▼                     │
  │   ┌──────────────────────┐                ┌──────────────────────┐        │
  │   │ Web Application      │                │ Gateway Service      │        │
  │   └──────────┬───────────┘                └──────────┬───────────┘        │
  └──────────────┼───────────────────────────────────────┼────────────────────┘
═════════════════╪═══════════════ FIREWALL ⑤ ═════════════╪════════════════════
                 ▼   Authorization: Bearer <JWT> ②③      ▼
  ┌──────────────────────── SERVICES SUBNET ──────────────────────────────────┐
  │  ┌─────────────┐   ┌───────────────┐  ┌───────────────┐  ┌──────────────┐ │
  │  │ Auth Service│   │ Order Service │  │Catalog Service│  │Inventory Svc │ │
  │  │ cấp JWT ②   │   │ verify JWT    │  │ verify JWT    │  │ verify JWT   │ │
  │  │ (OAuth2)    │   │ + RBAC ③      │  │ + RBAC ③      │  │ + RBAC ③     │ │
  │  └──────┬──────┘   └──────┬────────┘  └──────┬────────┘  └──────┬───────┘ │
  └─────────┼─────────────────┼──────────────────┼──────────────────┼─────────┘
═══════════╪════════════════ FIREWALL ⑤ (chỉ từ services subnet) ══╪══════════
            ▼                 ▼                  ▼                  ▼
  ┌──────────────────────────── DB SUBNET ────────────────────────────────────┐
  │  Users DB (hashed password ⑥)   Order DB   Catalog DB   Inventory DB      │
  │  🔐 TDE ⑥: data files + backup được mã hóa, master key trong KMS/HSM       │
  └───────────────────────────────────────────────────────────────────────────┘
```

| # | Lớp bảo vệ | Áp dụng thế nào | Bài liên quan |
|---|---|---|---|
| ① | **TLS cho kết nối bên ngoài** | Mọi kết nối từ Internet dùng **HTTPS** | [05](05-secure-communication-ssl-tls.md), [09](09-digital-certificates.md)–[12](12-tls-termination-in-practice.md) |
| ② | **Stateless authentication** | Auth service cấp **JWT** | [20](20-stateful-authentication.md)–[22](22-single-sign-on-stateless.md), [31](31-token-formats-jwt-vs-saml.md) |
| ③ | **Authorization: OAuth2 + RBAC** | Service đọc **role** trong JWT và đối chiếu mô hình RBAC | [23](23-role-based-access-control.md)–[30](30-oauth2-bearer-vs-mac-tokens.md) |
| ④ | **Lưu token an toàn phía client** | Web: cookie `HttpOnly`. Mobile: Keychain/Keystore | [32](32-client-side-token-storage.md) |
| ⑤ | **Firewall và vùng mạng (DMZ)** | Chỉ web app/gateway nhận kết nối ngoài, trên **port nhất định** | [13](13-firewall-basics.md), [14](14-firewall-network-zones.md) |
| ⑥ | **Bảo vệ dữ liệu lưu trữ** | **Hashed password** + **TDE** (kể cả backup) | [07](07-hashing.md), [33](33-data-at-rest-security.md) |

---

## 2. Chi tiết từng lớp

### ① TLS: bảo vệ dữ liệu đang truyền

- **Mọi kết nối từ Internet** phải được bảo vệ bằng **TLS**: dùng **HTTPS** thay vì HTTP.
- Để TLS hoạt động giữa **client và load balancer**, ta đặt **chứng chỉ số và private key** lên **load balancer**. Đây là nơi **kết thúc (terminate) TLS**.
- **Từ LB trở vào intranet**: giao tiếp **không dùng TLS**, chỉ **HTTP**.
- Môi trường cần **bảo mật cao**: dùng **TLS cả trong intranet**. Khi đó phải đặt **chứng chỉ nội bộ** lên **mọi ứng dụng** mà client nội bộ kết nối tới.

### ② Authentication: stateless và JWT

- Hệ thống **quy mô lớn**, có **rất nhiều service**, nên chọn **xác thực phi tập trung**, tức **stateless authentication**.
- Token cấp cho client là **JWT**.

### ④ Lưu token phía client

| Client | Nơi lưu an toàn | ❌ Không dùng |
|---|---|---|
| **Web** | **Cookie**, đánh dấu **`HttpOnly`** | **Local storage** |
| **Mobile iOS** | **Keychain** | Local storage |
| **Mobile Android** | **KeyStore** | Local storage |

### ⑤ Firewall và DMZ

- Firewall **chặn mọi kết nối từ bên ngoài** vào **ứng dụng nội bộ** (services, databases). Client bên ngoài **không có use case** để truy cập trực tiếp chúng.
- Client bên ngoài **được phép** kết nối tới **gateway service** hoặc **web application**.
- Các ứng dụng này nằm trong **vùng phi quân sự (DMZ)**, nơi truy cập từ bên ngoài **chỉ được phép vào một số port nhất định**.

### ③ Authorization: OAuth2 và RBAC

```
  Client ──JWT {sub, roles:["CUSTOMER"], ...}──► Order Service
                                                   │ ① verify chữ ký JWT
                                                   │ ② đọc role
                                                   │ ③ đối chiếu mô hình RBAC: role có quyền với service/API này?
                                                   │ ④ kiểm tra quyền với DỮ LIỆU cụ thể (vd: đơn của chính user)
                                                   ▼
                                              cho phép ✅ / từ chối 403 ❌
```

- Client **đã xác thực** thì được **cấp quyền vào service**. Giờ là lúc **điều tiết quyền truy cập**, thông qua **OAuth2 authorization**.
- **JWT mang role**. Mỗi khi gọi service, client **cho service biết role** của mình qua token.
- Service xem role, đối chiếu **mô hình RBAC** đã xây cho hệ thống ([bài 24](24-rbac-system-model.md)), rồi **quyết định** user **có được truy cập service hay không**.
- Qua đó cũng xác định được **user có được truy cập một dữ liệu cụ thể** hay không.
- → **API access control** quyết định **service nào** và **dữ liệu nào** một **role** được dùng.

### ⑥ Dữ liệu lưu trữ

- **Password**: lưu **dạng hash**.
- **Dữ liệu**: mã hóa bằng **TDE**, tính năng **nhà cung cấp DB có sẵn**, **dễ triển khai** để mã hóa **toàn bộ** dữ liệu.
- **Backup** cũng được mã hóa nên **được bảo vệ**.

> 🎯 Đây là **những điều cơ bản** cần làm để xây một **hệ thống phần mềm an toàn**.

---

> **📝 Bổ sung, ngoài bài giảng: checklist "phiên bản hiện đại" cho cùng hệ thống**
>
> | Lớp | Bài giảng | Nên cân nhắc thêm hiện nay |
> |---|---|---|
> | ① TLS | TLS ở LB, HTTP bên trong | **TLS 1.2+/1.3**, HSTS. **Zero trust / mTLS nội bộ** bằng service mesh ([bài 12](12-tls-termination-in-practice.md)). Chứng chỉ **tự động gia hạn** (ACME, cert-manager) |
> | ② AuthN | Stateless JWT, Password grant | **Auth Code + PKCE**, MFA/passkey, IdP chuyên dụng (Keycloak, Entra ID…) ([bài 29](29-oauth2-flow-choice-for-system.md)) |
> | ③ AuthZ | OAuth2 + RBAC | JWT **RS256/ES256** + JWKS, kiểm tra `iss`/`aud`/`exp` ([bài 31](31-token-formats-jwt-vs-saml.md)). **Ownership check** chống IDOR ([bài 23](23-role-based-access-control.md)). **Client Credentials** cho service-to-service |
> | ④ Token client | Cookie HttpOnly / memory / Keychain | Mẫu **BFF** cho SPA. Cookie `Secure; SameSite`. Chống **CSRF** ([bài 32](32-client-side-token-storage.md)) |
> | ⑤ Network | Firewall + DMZ | **WAF**, rate limiting/chống DDoS ở edge, **egress filtering** ([bài 13](13-firewall-basics.md)) |
> | ⑥ Data at rest | Hash + TDE | **Argon2id**, **client-side encryption** cho cột nhạy cảm, **KMS/HSM**, xoay vòng khóa ([bài 33](33-data-at-rest-security.md)) |
> | ➕ Secrets | (chưa nhắc) | **Secrets manager**, workload identity, không hard-code ([bài 24](24-rbac-system-model.md)) |
> | ➕ Phát hiện | (chưa nhắc) | **Audit log** tập trung, giám sát bất thường (SIEM), cảnh báo đăng nhập lạ |
> | ➕ Lỗ hổng ứng dụng | ([bài 00](00-overview.md) có nhắc) | **SQL injection, XSS, CSRF**: OWASP Top 10, quét phụ thuộc (SCA), SAST/DAST |
>
> Nguyên lý xuyên suốt: **Defense in depth**. Không lớp nào hoàn hảo, nên **nhiều lớp độc lập** chồng lên nhau. Một lớp bị vượt qua thì các lớp khác vẫn còn.

---

## 3. Mục lục module Security

### Phần A: Tổng quan

| Bài | Nội dung |
|---|---|
| [00](00-overview.md) | Tổng quan module Security |
| [01](01-security-concerns.md) | 13 mối quan tâm bảo mật trong hệ thống e-commerce |

### Phần B: Network Security (mật mã, TLS, firewall)

| Bài | Nội dung |
|---|---|
| [02](02-network-security-intro.md) | Giới thiệu bảo mật mạng |
| [03](03-symmetric-key-encryption.md) | Mã hóa khóa đối xứng (AES), bài toán phân phối khóa |
| [04](04-public-key-encryption.md) | Mã hóa khóa công khai (RSA/ECC) |
| [05](05-secure-communication-ssl-tls.md) | Giao tiếp an toàn với SSL/TLS (hybrid encryption) |
| [06](06-ssl-tls-progress-recap.md) | Ôn tập SSL/TLS, vấn đề định danh server |
| [07](07-hashing.md) | Hashing, password hashing, HMAC |
| [08](08-digital-signatures.md) | Chữ ký số |
| [09](09-digital-certificates.md) | Chứng chỉ số (X.509, CA) |
| [10](10-certificate-chain-of-trust.md) | Chuỗi tin cậy chứng chỉ (Root/Intermediate CA) |
| [11](11-tls-handshake-revisited.md) | TLS handshake chi tiết, mTLS |
| [12](12-tls-termination-in-practice.md) | TLS termination tại load balancer |
| [13](13-firewall-basics.md) | Firewall cơ bản |
| [14](14-firewall-network-zones.md) | Firewall và vùng mạng (DMZ, subnet) |

### Phần C: Identity Management (Authentication)

| Bài | Nội dung |
|---|---|
| [15](15-identity-management-intro.md) | Giới thiệu Identity Management |
| [16](16-authentication-vs-authorization.md) | Authentication và Authorization (401 / 403) |
| [17](17-authentication-topics-overview.md) | Lộ trình 5 chủ đề authentication |
| [18](18-credential-transfer-methods.md) | Truyền credentials: HTML form, Basic, Digest, Certificate |
| [19](19-server-side-credential-storage.md) | Lưu credentials phía server: file, DB, LDAP |
| [20](20-stateful-authentication.md) | Stateful authentication (session) |
| [21](21-stateless-authentication.md) | Stateless authentication (token có chữ ký) |
| [22](22-single-sign-on-stateless.md) | Single Sign-On với stateless auth, Bearer token |

### Phần D: Authorization (RBAC, OAuth2, token)

| Bài | Nội dung |
|---|---|
| [23](23-role-based-access-control.md) | Mô hình RBAC + code Java |
| [24](24-rbac-system-model.md) | Áp dụng RBAC vào hệ thống ví dụ |
| [25](25-authorization-large-scale-oauth2-api-key.md) | Authorization quy mô lớn: OAuth2 và API Key |
| [26](26-oauth2-roles-and-grant-concept.md) | OAuth2: 5 vai trò và khái niệm Grant |
| [27](27-oauth2-authorization-code-flow.md) | Authorization Code Flow |
| [28](28-oauth2-password-flow.md) | Password Flow |
| [29](29-oauth2-flow-choice-for-system.md) | Chọn flow cho hệ thống ví dụ |
| [30](30-oauth2-bearer-vs-mac-tokens.md) | Bearer token và MAC token |
| [31](31-token-formats-jwt-vs-saml.md) | Token format: JWT và SAML, HS256 và RS256 |
| [32](32-client-side-token-storage.md) | Lưu token phía client: cookie, memory, Keychain/Keystore |

### Phần E: Data Security & tổng hợp

| Bài | Nội dung |
|---|---|
| [33](33-data-at-rest-security.md) | Bảo mật data at rest: hashed password, TDE, client encryption |
| [34](34-security-recap-system.md) | **Tổng hợp: áp dụng vào hệ thống** (bài này) |

### Phần F: Common Vulnerabilities

| Bài | Nội dung |
|---|---|
| [35](35-sql-injection.md) | SQL Injection và prepared statement |
| [36](36-cross-site-scripting-xss.md) | Cross-Site Scripting (XSS) |
| [37](37-cross-site-request-forgery-csrf.md) | Cross-Site Request Forgery (CSRF) và CSRF token |
| [38](38-security-module-review.md) | **Ôn tập module Security** + câu hỏi tự kiểm tra |

---

## 🧠 Mind map module Security

```
                                        SECURITY
                                           │
   ┌──────────────────┬───────────────────┼───────────────────┬───────────────────┐
   ▼                  ▼                   ▼                   ▼                   ▼
 NETWORK          IDENTITY (AuthN)    AUTHORIZATION        CLIENT TOKEN       DATA AT REST
 • Đối xứng/      • Truyền cred:      • RBAC: User→Group   • Web: cookie      • Hash password
   bất đối xứng     Form, Basic,        →Role→Permission     HttpOnly           (Argon2id/bcrypt)
 • Hash, HMAC       Digest, Cert        →Resource          • SPA: memory      • TDE: DEK +
 • Chữ ký số      • Lưu cred: DB,     • OAuth2: 5 vai trò    (BFF tốt hơn)      master key (HSM)
 • Cert, CA,        LDAP              • Grant: Auth Code,  • Mobile: Keychain • Client-side
   chain of trust • Stateful (session)  Password             / Keystore         column encryption
 • TLS handshake,   vs Stateless (JWT)• Token: Bearer/MAC  • ❌ local storage
   termination    • SSO               • Format: JWT/SAML
 • Firewall, DMZ                        HS256 vs RS256
```

---

## 💡 Ý chính

> Áp dụng vào hệ thống e-commerce, **6 lớp bảo vệ cơ bản**:
> 1. **TLS** cho mọi kết nối từ Internet. **Chứng chỉ + private key đặt tại load balancer**, nơi TLS kết thúc. Bên trong dùng HTTP, hoặc **TLS nội bộ** nếu cần bảo mật cao (cần **chứng chỉ nội bộ**).
> 2. **Stateless authentication** (phi tập trung, hợp với hệ thống nhiều service), token là **JWT**.
> 3. **Lưu token an toàn**: web dùng **cookie `HttpOnly`**, iOS dùng **Keychain**, Android dùng **KeyStore**. **Không dùng local storage.**
> 4. **Firewall + DMZ**: client ngoài chỉ vào được **web app / gateway** trên **port nhất định**. **Services và DB** bị chặn.
> 5. **OAuth2 + RBAC**: JWT mang **role**. Service đối chiếu mô hình RBAC để quyết định **được dùng service nào, dữ liệu nào**.
> 6. **Data at rest**: **hash password**, **TDE** cho toàn bộ dữ liệu **và backup**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "for iOS platform, we can store these **cookies** in the key chain" | store these **tokens** in the **Keychain** | Nhầm từ. Mobile lưu token, không phải cookie |
| "We do not use **token storage**" | We do not use **local storage** | Nghe nhầm. Ý là không dùng local storage ([bài 32](32-client-side-token-storage.md)) |
| "where external accesses **allow two** certain ports" | where external access **is allowed to** certain ports | Nghe nhầm "allowed to" → "allow two" |
| "what data can be used by a particular user **rule**" | user **role** | Nghe nhầm role → rule |
| "they carry the roles **and in** these tokens" | **these tokens carry the roles** | Nói vấp |
