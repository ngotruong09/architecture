# Bài 31: Bên trong token: JWT và SAML

> Đã biết **cách lấy token** ([bài 27](27-oauth2-authorization-code-flow.md)–[29](29-oauth2-flow-choice-for-system.md)), và **cách dùng token** để được xác minh rồi truy cập Resource Server ([bài 30](30-oauth2-bearer-vs-mac-tokens.md)). Giờ xem **bên trong token có gì**, tức **token format**.

---

## 1. Hai định dạng token dùng với OAuth2

| Tiêu chí | **SAML token** | **JSON Web Token (JWT)** |
|---|---|---|
| Nền tảng | **XML** | **JSON** |
| Tuổi đời | Cũ hơn | **Mới hơn** |
| Kích thước | **Dài, cồng kềnh** | **Rất gọn (compact)** |
| Dùng trên HTTP | Phải encode cẩn thận | **URL-safe**, dùng an toàn với HTTP |
| Chuyển thành object | Cần **parse XML**, cần **thư viện** | **Rất dễ**, nhất là trên **trình duyệt**, vì JSON là định dạng "bản địa" |
| Mức phổ biến với OAuth2 | Ít | ✅ **Cực kỳ phổ biến** |

→ Những lý do trên khiến **JWT trở nên cực kỳ phổ biến**.

---

## 2. Token chứa những thông tin gì?

Một token thường mang các **thông tin thông dụng** sau:

| Thông tin | Ghi chú | Claim chuẩn trong JWT *(bổ sung)* |
|---|---|---|
| **Tên của principal** (chủ thể) | Với **Bearer token** thì **không kiểm tra** tên principal. Với **MAC token** thì **có kiểm tra** ([bài 30](30-oauth2-bearer-vs-mac-tokens.md)) | `sub` (subject) |
| **Bên được cấp token** (party it was issued for) | | `aud` (audience), `azp` / `client_id` |
| **Thời điểm cấp** | | `iat` (issued at) |
| **Bên cấp token**, ví dụ Authorization Server | | `iss` (issuer) |
| **Thời hạn sử dụng** (lifetime) | Dùng được **khi nào** | `exp` (expiration), `nbf` (not before) |
| **Phạm vi (scope)** | Dùng được **ở đâu** | `scope` |
| **Role** | | `roles` (claim tự định nghĩa) |

> Thực tế, ta có thể **đặt bất kỳ thông tin nào** muốn vào token. Đó là **tùy ta**. Danh sách trên chỉ là **thông tin điển hình**.

---

## 3. Cấu trúc JWT: `header.payload.signature`

```
   eyJhbGciOiJIUzI1NiIs...  .  eyJpc3MiOiJodHRwczov...  .  lW8KFSoibdlCzRFiMHDh...
   └──────── HEADER ───────┘   └─────── PAYLOAD ───────┘   └─────── SIGNATURE ──────┘
     thuật toán ký               nội dung token              chữ ký trên
     (alg)                       (phần CỐT LÕI)              header + payload
```

| Phần | Nội dung |
|---|---|
| **Header** | Quan trọng nhất là **thuật toán dùng cho chữ ký số**. Ai **xác minh** chữ ký (phần 3) thì **cần biết thuật toán** nào đã được dùng |
| **Payload** | **Toàn bộ chi tiết** của token. Đây là **phần cốt lõi** |
| **Signature** | Chỉ là **chữ ký**. Header cho biết cần dùng thuật toán nào để **xác minh** chữ ký này |

### Ví dụ JWT thật (HS256)

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.eyJpc3MiOiJodHRwczovL2F1dGguc2hvcC5leGFtcGxlLmNvbSIsInN1YiI6InUtMTAwMSIsImF1ZCI6ImNhdGFsb2ctc2VydmljZSIsImlhdCI6MTc2NjMwMDAwMCwiZXhwIjoxNzY2MzAwOTAwLCJzY29wZSI6ImNhdGFsb2cucmVhZCIsInJvbGVzIjpbIkNVU1RPTUVSIl19
.lW8KFSoibdlCzRFiMHDhZExu8QkrqHkVdIFsCN4O7NU
```

Giải mã Base64url:

```json
// HEADER
{ "alg": "HS256", "typ": "JWT" }

// PAYLOAD
{
  "iss":   "https://auth.shop.example.com",   // ai cấp
  "sub":   "u-1001",                          // cấp cho ai (principal)
  "aud":   "catalog-service",                 // dùng cho service nào
  "iat":   1766300000,                        // cấp lúc 2025-12-21 06:53:20 UTC
  "exp":   1766300900,                        // hết hạn sau 15 phút
  "scope": "catalog.read",                    // phạm vi
  "roles": ["CUSTOMER"]                       // role (bài 24)
}
```

> *(Toàn bộ token trên được **tính thật** bằng OpenSSL, với khóa HMAC minh họa `demo-secret-do-not-use`. Có thể dán vào jwt.io để kiểm tra.)*

---

## 4. Hai thuật toán ký: HS256 và RS256

### 4.1. HS256 = HMAC + SHA-256 (khóa **đối xứng**)

```
   header.payload ──► HMAC-SHA256( header.payload , SECRET_KEY ) ──► signature
                                                    ▲
                                    khóa ĐỐI XỨNG: Identity Provider
                                    và MỌI Resource Server đều phải có
```

- **SHA-256** là **thuật toán băm** ([bài 07](07-hashing.md)).
- Bên tạo chữ ký **băm toàn bộ message** (header + payload), dùng **khóa đối xứng** theo cơ chế **HMAC**, và kết quả là **signature**.
- **Header và payload không bị mã hóa**. Chỉ phần signature mang giá trị **được tính từ hash của header + payload**.

### 4.2. RS256 = RSA + SHA-256 (khóa **bất đối xứng**)

```
   header.payload ──SHA-256──► hash ──ký bằng PRIVATE KEY của Identity Provider──► signature

   Resource Server: verify(signature, header.payload, PUBLIC KEY) ──► ✅ / ❌
```

- **RSA** là thuật toán **public key** ([bài 04](04-public-key-encryption.md)).
- **Băm** bằng **SHA-256** giống HS256: header + payload được hash.
- Chữ ký được tạo bằng **private key** của **Identity Provider**.

### 4.3. So sánh: vì sao RS256 thường tốt hơn?

```
 HS256 (đối xứng)                                RS256 (bất đối xứng)
 ────────────────                                ─────────────────────
      Identity Provider                               Identity Provider
       [SECRET KEY]                                    [PRIVATE KEY] 🔒 chỉ IdP giữ
      /     |      \                                  /      |       \
     ▼      ▼       ▼                                ▼       ▼        ▼
  [SECRET][SECRET][SECRET]                       [PUBLIC] [PUBLIC] [PUBLIC]
   RS 1    RS 2    RS 3                            RS 1     RS 2     RS 3
  ⚠️ khóa bí mật bị phân phối                     ✅ public key phân phối thoải mái
     ra nhiều nơi
```

| Tiêu chí | **HS256** (HMAC, đối xứng) | **RS256** (RSA, public key) |
|---|---|---|
| Resource Server cần gì để verify | **Chính khóa bí mật** | Chỉ **public key** |
| Phân phối khóa | Phải **giao khóa bí mật** cho **mọi** resource server **trước**. Đây là **thách thức bảo mật**: mỗi bên phải **giữ khóa an toàn**, và chỉ chia sẻ với **bên đáng tin** | **Public key an toàn để phân phối**, ai là resource server cũng được |
| **Đổi khóa** | Đổi ở Identity Provider thì **phải đổi trên TẤT CẢ resource server** | Chỉ cần **công bố public key mới** |
| Môi trường | **Chỉ dùng được trong môi trường tin cậy** | **Tiện hơn nhiều** trong môi trường **không tin cậy**, và ở đó là **lựa chọn duy nhất** |

> **📝 Bổ sung, ngoài bài giảng: rủi ro lớn nhất của HS256**
> Ai có khóa để **verify** thì cũng có khóa để **tạo** token. Nếu **bất kỳ** resource server nào bị hack, kẻ tấn công **giả mạo được token** cho **toàn hệ thống**, với role bất kỳ. RS256 không có vấn đề này: public key **chỉ verify được, không ký được**. Xem thêm [bài 21](21-stateless-authentication.md).

---

## 5. Nội dung token có bị mã hóa không?

- Nội dung JWT **thường không bị mã hóa**: ai cũng đọc được header và payload, giống ví dụ ở mục 3.
- Vẫn **có thể mã hóa**. Giảng viên cho rằng việc đó **nằm ngoài giao thức JSON Web Token** (xem phần chính xác hóa bên dưới).

---

## 6. Tổng kết quá trình authorization

```
  Grant (Auth Code / Password)  ──►  nhận Token (Bearer, JWT)  ──►  gửi tới Resource Server
       bài 27–29                           bài 30–31                 verify chữ ký + đọc role/scope
                                                                     → cho phép / từ chối (RBAC, bài 23–24)
```

> Đó là **cách authorization hoạt động**: **grant** được cấp, và được **xác minh bằng token**.

---

> **📝 Bổ sung, ngoài bài giảng: chính xác hóa các điểm kỹ thuật**
> - **HMAC không phải "băm rồi mã hóa bằng khóa đối xứng".** HMAC là **băm có khóa (keyed hash)**: `HMAC(K, m) = H((K ⊕ opad) ‖ H((K ⊕ ipad) ‖ m))`. Trong đó **không có bước mã hóa nào** ([bài 07](07-hashing.md)).
> - **Chữ ký RSA không phải "mã hóa bằng private key".** Cách nói đó chỉ là hình dung trực quan. Chuẩn RS256 dùng **RSASSA-PKCS1-v1_5**, còn PS256 dùng RSASSA-PSS. Với các thuật toán như **ES256** (ECDSA) hay **EdDSA**, **không hề có "mã hóa"** nào ([bài 08](08-digital-signatures.md)). Nên nói "**ký** bằng private key, **xác minh** bằng public key".
> - **Còn nhiều thuật toán khác** ngoài HS256 và RS256:
>
>   | Thuật toán | Loại | Ghi chú |
>   |---|---|---|
>   | HS256/384/512 | HMAC (đối xứng) | Chỉ khi bên ký và bên verify là **một** (hoặc tin nhau tuyệt đối) |
>   | RS256 | RSA PKCS#1 v1.5 | Phổ biến nhất, tương thích rộng |
>   | PS256 | RSA-PSS | An toàn hơn về lý thuyết so với RS256 |
>   | **ES256** | ECDSA P-256 | **Chữ ký ngắn hơn nhiều**, nhanh, được FAPI khuyến nghị |
>   | **EdDSA** (Ed25519) | Edwards curve | Hiện đại, nhanh, khó dùng sai |
>
> - **Mã hóa JWT không "nằm ngoài" chuẩn.** Nó thuộc **cùng họ chuẩn JOSE**:
>   - **JWS** (RFC 7515) là token **ký**, chính là loại trong bài này.
>   - **JWE** (RFC 7516) là token **mã hóa**.
>   - JWT (RFC 7519) có thể là JWS **hoặc** JWE, hoặc **lồng nhau** (ký rồi mã hóa).
>
>   Vì payload JWS **ai cũng đọc được**, **không** đặt dữ liệu nhạy cảm vào đó.
> - **"URL-safe"** là nhờ **Base64url**: thay `+` `/` bằng `-` `_` và bỏ `=`. Nhờ vậy token đặt được vào header, cookie, URL mà không cần escape.

> **📝 Bổ sung, ngoài bài giảng: xoay vòng khóa (key rotation) trong thực tế**
> - Header JWT thường có thêm **`kid`** (key ID), ví dụ `{"alg":"RS256","kid":"2025-12-key-A"}`.
> - Identity Provider công bố **tập public key** tại **JWKS endpoint**, ví dụ `https://auth.shop.example.com/.well-known/jwks.json`. Resource server **tải về và cache** tập khóa này.
> - **Đổi khóa:**
>   1. Thêm key mới vào JWKS.
>   2. Bắt đầu ký bằng key mới.
>   3. Đợi token cũ hết hạn.
>   4. Gỡ key cũ.
>
>   Resource server **không phải cấu hình lại gì**. Điều này giải quyết đúng vấn đề "đổi khóa trên tất cả resource server" mà giảng viên nêu.

> **📝 Bổ sung, ngoài bài giảng: các lỗi bảo mật JWT kinh điển**
> - **`alg: none`**: kẻ tấn công bỏ chữ ký và đặt `"alg":"none"`. Thư viện kém sẽ chấp nhận.
> - **Algorithm confusion (RS256 → HS256)**: kẻ tấn công đổi `alg` thành HS256 và **dùng public key (công khai!) làm khóa HMAC** để ký. Server nào "tin" trường `alg` trong header sẽ verify thành công.
> - **Cách phòng:**
>   - **Cố định danh sách thuật toán** được chấp nhận ở phía server. **Không bao giờ** để header quyết định.
>   - **Luôn kiểm tra** `exp`, `nbf`, `iss`, `aud`.
>   - Dùng **thư viện uy tín** (vd: Nimbus JOSE+JWT, jjwt, `jose` của Node, PyJWT với `algorithms=[...]`).

> **📝 Bổ sung, ngoài bài giảng: SAML ngày nay**
> SAML 2.0 vẫn **rất phổ biến** trong **SSO doanh nghiệp**: đăng nhập vào Salesforce, Workday, SAP… bằng tài khoản công ty qua Entra ID hoặc ADFS. Tuy nhiên vai trò của nó là **giao thức SSO** riêng, **không phải** "token format cho OAuth2". Với API và ứng dụng mới, **OIDC + JWT** là lựa chọn mặc định.

---

## 💡 Ý chính

> - **Hai định dạng token** dùng với OAuth2:
>   - **SAML**: XML, **dài**, cần parse.
>   - **JWT**: JSON, **gọn**, **URL-safe**, dễ chuyển thành object (nhất là trên trình duyệt). JWT **cực kỳ phổ biến**.
> - **Nội dung điển hình:** principal (`sub`), bên được cấp (`aud`), thời điểm cấp (`iat`), bên cấp (`iss`), thời hạn (`exp`), scope, role. **Thêm gì cũng được**.
> - **Cấu trúc JWT:**
>   - **header**: thuật toán ký;
>   - **payload**: nội dung cốt lõi;
>   - **signature**: chữ ký trên header + payload.
> - **HS256** (HMAC + SHA-256, khóa đối xứng):
>   - Phải **chia khóa bí mật** cho mọi resource server.
>   - **Đổi khóa** thì phải đổi **ở mọi nơi**.
>   - **Chỉ dùng trong môi trường tin cậy**.
> - **RS256** (RSA + SHA-256):
>   - IdP **ký bằng private key**, resource server **verify bằng public key** (phân phối thoải mái).
>   - **Tiện hơn**, và là **lựa chọn duy nhất** trong môi trường **không tin cậy**.
> - Nội dung JWT **thường không mã hóa**: ai cũng đọc được payload. Muốn mã hóa thì dùng **JWE**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "tokens that can be used with **or to**" / "**with or to** JSON tokens" | used with **OAuth2** | Nghe nhầm OAuth2 → "or to" (nhiều lần) |
| "And **their** are URL safe" | And **they** are URL safe | Sai từ |
| "name of the **principle**" | name of the **principal** | Sai chính tả (principal = chủ thể) |
| "in case of **URL token**" | in case of **bearer token** | Nghe nhầm. Đối lập với MAC token ([bài 30](30-oauth2-bearer-vs-mac-tokens.md)) |
| "So **let's** authorization server, **who we shoot it**" | So, **let's say**, the authorization server **who issued it** | Nghe nhầm |
| "**HMAC 256 with SCHA 256**" / "**SCHA** 256" | **HMAC with SHA-256 (HS256)** / **SHA-256** | Nghe nhầm SHA → SCHA |
| "**the same as HSA 256**" | the same as **HS256** (SHA-256) | Nghe nhầm |
| "**symmetry** key" (nhiều lần) | **symmetric** key | Sai từ |
| "an encrypted **hashoff**" | a keyed **hash of** | Nghe nhầm. Về kỹ thuật, HMAC không "mã hóa" hash |
| "what algorithm we need to **decrypt** this particular signature" | …to **verify** this signature | Thuật ngữ sai: chữ ký được **xác minh**, không phải giải mã |
| "**client meaning the resource server**" | the **resource server** | Giảng viên tự sửa |
| "in **a** untrusted environment" | in **an** untrusted environment | Sai mạo từ |
| "**this option** can be used **to only** in the trusted environment" | **the HS256 option** can be used **only** in a trusted environment | Đại từ mơ hồ, thừa "to" |
| "that's outside of the JSON web token protocol" | (giữ nguyên ý) | Chưa chính xác: mã hóa thuộc **JWE**, cùng họ chuẩn JOSE (xem bổ sung) |
