# Bài 18: Các cách truyền Credentials từ Client tới Server

> Phần **Identity Management → Authentication**: chủ đề ② trong lộ trình ở [bài 17](17-authentication-topics-overview.md): **client gửi credentials (thông tin đăng nhập) lên server như thế nào?**

---

## 1. Tổng quan 4 phương pháp

```
                    CÁCH TRUYỀN CREDENTIALS
                              │
   ┌──────────────┬───────────┴────────┬──────────────────────┐
   ▼              ▼                    ▼                      ▼
① HTML Form   ② HTTP Basic        ③ HTTP Digest        ④ Certificate-based
(người dùng)  (máy + trình duyệt)  (giống Basic,        (client có chứng chỉ,
                                    gửi hash)            không gửi mật khẩu)
```

| # | Phương pháp | Ai dùng? | Gửi gì qua mạng? | Bắt buộc TLS? | Độ an toàn | Độ phức tạp |
|---|---|---|---|---|---|---|
| ① | **HTML Form** | **Người dùng** qua trình duyệt | username + password (POST body) | ✅ Có | Phụ thuộc TLS | Thấp |
| ② | **HTTP Basic** | **Client lập trình** + trình duyệt | `Base64(user:password)` trong header `Authorization` | ✅ Có | Phụ thuộc TLS | Thấp |
| ③ | **HTTP Digest** | Như Basic | **Hash** của username/password (không gửi password gốc) | Nên có | Nhỉnh hơn Basic **nếu không có TLS** | Trung bình |
| ④ | **Certificate-based** | Client có chứng chỉ (thường là máy) | **Chứng chỉ** + bằng chứng sở hữu private key | Là một phần của TLS (mTLS) | **Cao nhất** | **Cao** |

> 🎯 **Lựa chọn của khóa học** cho hệ thống ví dụ từ đây trở đi:
> - **HTML Form**: khi có **người dùng** tương tác.
> - **HTTP Basic**: khi cần truyền credentials **bằng chương trình** (programmatic).
> - Digest: **không dùng**. Certificate-based: **không thực tế** cho e-commerce.

---

## 2. ① HTML Form: cách đơn giản nhất

Bạn vào một trang web, ví dụ hệ thống e-commerce, và gặp **trang đăng nhập**. Trang đó chính là **HTML form**.

```
 ┌──────────────────────────────┐
 │  🔒 https://shop.example.com  │      ← trang được bảo vệ bằng HTTPS
 │                              │
 │   Username: [ alice       ]  │
 │   Password: [ ••••••••    ]  │
 │                              │
 │          [  Submit  ]        │
 └──────────────┬───────────────┘
                │  HTTP POST /login     (đi bên trong TLS)
                │  username=alice&password=...
                ▼
           ┌─────────┐
           │ Server  │
           └─────────┘
```

**Cách hoạt động:**
1. Người dùng nhập **username** và **password** vào form.
2. Bấm **Submit** → trình duyệt gửi credentials lên server bằng **HTTP POST**.
3. Trang form luôn được phục vụ qua **HTTPS**, tức HTTP chạy trên **SSL/TLS** (xem [bài 05](05-secure-communication-ssl-tls.md)). Nhờ vậy password được mã hóa trên đường truyền.

**⚠️ Cần nhớ:**
- Đây là cách **rất phổ biến**, nhưng **chỉ dùng khi có người dùng (human user)** tương tác với hệ thống.
- **Không dùng** cho **truy cập bằng chương trình** (một service gọi một service khác). Ba phương pháp còn lại chủ yếu phục vụ **programmatic client**.

> **📝 Bổ sung, ngoài bài giảng**
> - Form dùng **POST** (không dùng GET) để password **không** nằm trên URL, vì URL dễ bị lưu vào lịch sử trình duyệt, log của proxy/server, header Referer.
> - Sau khi đăng nhập thành công, server thường cấp một **session ID** hoặc **token** để những request sau không phải gửi lại password. Đây là các chủ đề stateful/stateless ở những bài tiếp theo.
> - Form đăng nhập cần chống **CSRF** và **brute-force**, ví dụ rate limit, khóa tạm tài khoản, CAPTCHA. Xem [bài 01](01-security-concerns.md).

---

## 3. ② HTTP Basic Authentication

Dùng được cho **cả hai**: **client lập trình** và **trình duyệt** (người dùng).

### 3.1. Luôn phải đi qua SSL/TLS

Bản thân Basic **không có cơ chế bảo mật nào**. Nếu không có TLS, credentials sẽ đi qua **mạng không an toàn** dưới dạng gần như rõ (plaintext). Vì vậy **luôn** dùng Basic **bên trong TLS**.

### 3.2. Cách đóng gói credentials

```
  Bước 1: ghép chuỗi           userId : password
                               "alice:secret123"
                                      │
  Bước 2: mã hóa Base64               ▼
                               "YWxpY2U6c2VjcmV0MTIz"
                                      │
  Bước 3: đặt vào header              ▼
          Authorization: Basic YWxpY2U6c2VjcmV0MTIz
                         ─────  ────────────────────
                         scheme   credentials (Base64)
```

Ví dụ HTTP request:

```http
GET /api/orders HTTP/1.1
Host: shop.example.com
Authorization: Basic YWxpY2U6c2VjcmV0MTIz
```

> **📝 Bổ sung, ngoài bài giảng: Base64 KHÔNG phải mã hóa bảo mật**
> Base64 chỉ là **encoding** (đổi cách biểu diễn), **không có khóa**. Ai bắt được header đều giải ngược được ngay:
> ```
> echo YWxpY2U6c2VjcmV0MTIz | base64 -d   →   alice:secret123
> ```
> Đó là lý do TLS là **bắt buộc**, không phải "nên có". (Giá trị Base64 trên được tính thật.)

### 3.3. Luồng cho Programmatic client

Client lập trình **đã biết trước** resource cần Basic auth. Nó lấy username/password từ **cấu hình** rồi gửi ngay trong request đầu tiên:

```
 Programmatic Client                                  Server
        │                                               │
        │  GET /resource                                │
        │  Authorization: Basic <Base64(user:pass)>     │
        │──────────────────────────────────────────────►│
        │                                               │ kiểm tra credentials
        │◄──────────────────────────────────────────────│
        │  ✅ 200 OK + resource        (đúng)            │
        │  ❌ 401 Unauthorized         (sai, xem ghi chú) │
```

### 3.4. Luồng cho Trình duyệt (người dùng)

Trình duyệt **không biết trước** resource có được bảo vệ hay không, nên thực hiện theo kiểu **challenge-response**:

```
 Browser (người dùng)                                 Server
        │                                               │
   ①    │  GET /page                (chưa có credentials)│
        │──────────────────────────────────────────────►│
        │                                               │ resource được bảo vệ!
   ②    │  401 Unauthorized                             │
        │  WWW-Authenticate: Basic realm="Shop"         │
        │◄──────────────────────────────────────────────│
        │                                               │
   ③  ┌─┴──────────────────────┐                        │
      │ Hộp thoại đăng nhập     │  trình duyệt tự hiện   │
      │ Username: [       ]    │  form cho người dùng   │
      │ Password: [       ]    │                        │
      └─┬──────────────────────┘                        │
   ④    │  GET /page                                    │
        │  Authorization: Basic <Base64(user:pass)>     │
        │──────────────────────────────────────────────►│
        │                                               │
   ⑤    │  ✅ 200 OK + page    hoặc   ❌ 401 (sai)        │
        │◄──────────────────────────────────────────────│
```

**Ý nghĩa của mã 401 ở bước ②:**
- **Không** có nghĩa là người dùng **bị cấm** vào hệ thống.
- Chỉ có nghĩa là: **"Bạn cần cung cấp credentials"**.
- Kèm theo đó, server cho biết **scheme** cần dùng, ở đây là **Basic**.

Khi nhận phản hồi này:
- **Programmatic client** sẽ biết phải lấy username/password **từ cấu hình** rồi gửi lại.
- **Trình duyệt** sẽ **hiện hộp thoại** để người dùng nhập, sau đó gửi lại request kèm header `Authorization` dạng Base64.

> **📝 Bổ sung, ngoài bài giảng: sai credentials thì trả 401, không phải 403**
> Giảng viên nói nếu username/password sai, server trả **"403 Forbidden"** (transcript ghi "4034"). Theo chuẩn HTTP (RFC 9110), điều này **chưa chính xác**:
>
> | Tình huống | Mã đúng |
> |---|---|
> | Chưa gửi credentials, **hoặc credentials sai** | **401 Unauthorized** (kèm `WWW-Authenticate`), nghĩa là "chưa xác thực được bạn" |
> | Credentials **đúng** nhưng **không có quyền** với resource | **403 Forbidden**, nghĩa là "biết bạn là ai, nhưng bạn không được phép" |
>
> Điều này khớp với phân biệt **authentication (401)** và **authorization (403)** ở [bài 16](16-authentication-vs-authorization.md).

> **📝 Bổ sung, ngoài bài giảng: hạn chế của Basic**
> - Password được gửi **trong mọi request**, nên càng nhiều request thì càng nhiều cơ hội lộ (ví dụ qua log).
> - Trình duyệt **cache** credentials Basic suốt phiên, nên **không có cách "logout" chuẩn**.
> - Thực tế, Basic thường dùng cho **service-to-service nội bộ**, **API key/secret**, hoặc công cụ nội bộ. Ứng dụng web cho người dùng cuối hiếm khi dùng hộp thoại Basic.

---

## 4. ③ HTTP Digest Authentication

**Rất giống Basic**, chỉ khác một điểm: **không gửi password gốc** qua mạng, mà gửi **giá trị hash** (xem [bài 07: Hashing](07-hashing.md)).

```
  Basic :  Authorization: Basic  Base64(user:password)       ← giải ngược được
  Digest:  Authorization: Digest username="alice", ...,
                                 response="<hash>"           ← không giải ngược được
```

- Ngoài hash, request còn có **một số thông tin khác**. Thông tin quan trọng nhất vẫn là **username và password đã được hash**.
- Server biết đây là **Digest**, nên sẽ **so sánh với hash** chứ không so sánh với password gốc.

**Đánh giá của giảng viên:**
- **An toàn hơn Basic một chút**, vì password không đi trên mạng.
- **Nhưng nếu đã dùng TLS**, thì **gần như không khác biệt** so với Basic.
- → Khóa học **sẽ không dùng Digest** trong hệ thống ví dụ.

> **📝 Bổ sung, ngoài bài giảng: Digest thực sự hoạt động thế nào**
> Digest không chỉ hash "username + password". Đây là cơ chế **challenge-response** có **nonce**, một giá trị ngẫu nhiên do server cấp để chống **replay attack**:
> ```
> HA1      = H(username : realm : password)
> HA2      = H(method : URI)
> response = H(HA1 : nonce : nc : cnonce : qop : HA2)
> ```
> (H ban đầu là **MD5**. RFC 7616 bổ sung SHA-256, nhưng hỗ trợ thực tế còn hạn chế.)
>
> **Điểm yếu lớn:** server phải lưu **password gốc** hoặc **HA1**. HA1 tương đương password (ai có HA1 thì đăng nhập được), và **không thể** lưu bằng bcrypt/Argon2 như khuyến nghị ở [bài 07](07-hashing.md). Ngày nay Digest **hầu như không còn được dùng**. **Basic + TLS** cộng với lưu password bằng Argon2/bcrypt ở server là lựa chọn tốt hơn.

---

## 5. ④ Certificate-based Authentication

Ở đây **không truyền username/password**. Thứ được truyền là:
1. **Chứng chỉ số (certificate)** của client, chứa **public key** của client và có chữ ký của **CA** (xem [bài 09](09-digital-certificates.md), [bài 10](10-certificate-chain-of-trust.md)).
2. **Một mẩu dữ liệu** mà client đã xử lý bằng **private key** của mình, để **chứng minh** nó thực sự **sở hữu private key** ứng với chứng chỉ đó.

```
 Client (có cert + private key)                       Server
        │                                               │
        │  ① Certificate (public key, CA ký)            │
        │──────────────────────────────────────────────►│ kiểm tra: CA có đáng tin?
        │                                               │
        │  ② Dữ liệu được KÝ bằng private key của client  │
        │──────────────────────────────────────────────►│ dùng public key trong cert
        │                                               │ để kiểm tra chữ ký
        │                                               │
        │                       ✅ Server biết được 2 điều:│
        │      (a) Client có cert do CA mà server tin cấp │
        │      (b) Client đang giữ private key tương ứng   │
```

**Server biết được 2 điều:**
- **(a)** Client trình ra một chứng chỉ có public key cụ thể, được **CA mà server tin tưởng** xác nhận.
- **(b)** Client đã **chứng minh** nó đang **sở hữu private key** tương ứng với public key trong chứng chỉ.

Đây chính là phần **client certificate (tùy chọn)** trong TLS handshake ở [bài 11](11-tls-handshake-revisited.md), còn gọi là **mTLS (mutual TLS)**.

| Ưu điểm | Nhược điểm |
|---|---|
| **An toàn hơn nhiều**: không có password nào đi trên mạng | **Phức tạp hơn nhiều** so với HTML form và Basic |
| Private key **không bao giờ rời khỏi client** | Client **phải có chứng chỉ**: cấp phát, gia hạn, thu hồi |
| Không có password để bị đoán hay phishing | **Không thực tế** cho e-commerce, vì khách hàng không có chứng chỉ |

> **📝 Bổ sung, ngoài bài giảng: "ký" chứ không phải "mã hóa bằng public key"**
> Giảng viên lúc đầu nói dữ liệu được "**encrypted by using the public key** in the certificate", sau đó lại nói "client **encrypting it with its private key**", còn server **giải mã bằng public key**. Cách mô tả **đúng** là:
> - Client **ký (sign)** dữ liệu bằng **private key** của mình.
> - Server **xác minh chữ ký (verify)** bằng **public key** trong chứng chỉ.
>
> Đây là **chữ ký số** ([bài 08](08-digital-signatures.md)), không phải mã hóa. Trong TLS 1.3, client ký toàn bộ transcript handshake trong message **`CertificateVerify`**. Nếu thật sự "mã hóa bằng public key" thì chỉ người có private key mới giải mã được, và server **không làm được** việc đó.

> **📝 Bổ sung, ngoài bài giảng: certificate-based auth dùng ở đâu trong thực tế?**
> - **Service-to-service** trong hệ thống nội bộ, **zero trust**, **service mesh** (Istio/Linkerd tự động cấp và xoay vòng chứng chỉ, xem [bài 12](12-tls-termination-in-practice.md)).
> - **Thiết bị IoT**, **API ngân hàng / Open Banking**, kết nối B2B giữa đối tác.
> - Thẻ thông minh hoặc chữ ký số trong doanh nghiệp, chính phủ.
> - Phía **người dùng cuối**, ý tưởng "dùng cặp khóa thay password" nay đã phổ biến qua **Passkeys/WebAuthn (FIDO2)**: thiết bị giữ private key và ký challenge của server, nhưng **không cần CA cấp chứng chỉ** cho từng người dùng.

---

## 6. So sánh nhanh 4 cách

```
 Độ an toàn   ▲
              │                                   ④ Certificate
              │
              │                 ③ Digest
              │   ① Form  ② Basic   (khi KHÔNG có TLS; có TLS thì ≈ Basic)
              └──────────────────────────────────────────────►  Độ phức tạp
```

| Tiêu chí | Form | Basic | Digest | Certificate |
|---|---|---|---|---|
| Đối tượng | Người dùng | Máy + người dùng | Máy + người dùng | Chủ yếu máy |
| Password đi trên mạng? | Có (trong TLS) | Có (Base64, trong TLS) | Không (hash) | **Không có password** |
| Khóa học dùng? | ✅ (người dùng) | ✅ (programmatic) | ❌ | ❌ (không thực tế cho e-commerce) |

---

## 💡 Ý chính

> - **HTML Form**: người dùng nhập username/password, gửi bằng **HTTP POST** qua **HTTPS**. Chỉ dành cho **người dùng**, không dùng cho truy cập bằng chương trình.
> - **HTTP Basic**: `Authorization: Basic Base64(user:password)`. Dùng được cho **cả client lập trình lẫn trình duyệt**. Base64 **không phải mã hóa**, nên **bắt buộc TLS**.
>   - Programmatic client gửi credentials ngay từ request đầu.
>   - Trình duyệt nhận **401 + `WWW-Authenticate: Basic`**, hiện hộp thoại, rồi gửi lại.
> - **401** = "cần (hoặc sai) credentials". **403** = "đã biết bạn là ai nhưng không có quyền".
> - **HTTP Digest**: gửi **hash** thay vì password. Hơn Basic một chút nếu không có TLS, **có TLS thì gần như như nhau**, nên không dùng.
> - **Certificate-based**: gửi **chứng chỉ** + **chữ ký bằng private key** để chứng minh sở hữu khóa. **An toàn nhất** nhưng **phức tạp**, không thực tế cho e-commerce.
> - **Khóa học chọn**: **HTML Form** cho người dùng, **HTTP Basic** cho truy cập bằng chương trình.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "we **base encode** this string" | **Base64** encode | Thiếu "64" |
| "**4034** Forbidden" (2 lần) | **403** Forbidden | Lỗi chép số. Về nội dung, sai credentials nên trả **401** (xem mục 3.4) |
| "So **it it** can do both" | So **it** can do both | Lặp từ |
| "encrypted by using the **public key**… encrypting it with **it's** private key" | Client **ký** bằng **its** private key, server **xác minh** bằng public key | Giảng viên tự mâu thuẫn và dùng sai thuật ngữ. "it's" → "its" |
| "**credentialed** transfer" | **credential** transfer | Sai từ |
| "the **the** client has shown this ability" | the client… | Lặp từ |
