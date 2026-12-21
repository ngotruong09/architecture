# Bài 28: OAuth2 Password Flow (Resource Owner Password Credentials)

> Grant type thứ hai mà khóa học chọn học (xem [bài 27](27-oauth2-authorization-code-flow.md)). Ở [Auth Code Flow](27-oauth2-authorization-code-flow.md), việc authorize có **một bên bên ngoài** (Google) tham gia. **Password flow thì khác.** Bài này xem password flow **là gì**, bài sau xem **cách dùng** nó trong hệ thống của khóa học.

---

## 1. Điểm khác biệt cốt lõi: **có sự tin tưởng giữa Resource Owner và Client**

| | Auth Code Flow | **Password Flow** |
|---|---|---|
| Quan hệ user ↔ client | User **không tin** client (Stack Overflow là bên thứ ba) | User **tin tưởng** client |
| User nhập password ở đâu? | **Tại Authorization Server** (sau khi bị redirect) | **Ngay tại client** |
| Client có thấy password? | ❌ Không bao giờ | ✅ **Có** |
| Redirect? | Có (A, C) | **Không** |
| Số bước | 5 (A–E) | **3** (A–C) |

Vì **user tin client**, nên:
- User **không cần bị redirect** tới Authorization Server.
- User **không cần nhập** username/password **ở đó**.
- Ngay **bước đầu tiên**, user **đưa thẳng credentials** của mình (vốn dành cho Authorization Server) **cho client**.

---

## 2. Sơ đồ Password Flow (theo RFC 6749, Figure 5)

```
 +----------+
 | Resource |
 |  Owner   |   (user)
 +----------+
      v
      |    Resource Owner
     (A) Password Credentials          ← user đưa username + password cho CLIENT
      |
      v
 +---------+                                  +---------------+
 |         |>--(B)---- Resource Owner ------->|               |
 |         |         Password Credentials     | Authorization |
 | Client  |                                  |     Server    |
 |         |<--(C)---- Access Token ---------<|               |
 |         |    (w/ Optional Refresh Token)   |               |
 +---------+                                  +---------------+
```

| Bước | Chuyện gì xảy ra |
|---|---|
| **(A)** | Resource owner **đưa username + password** trực tiếp cho **client** |
| **(B)** | Client **chuyển tiếp** credentials đó tới **Authorization Server** |
| **(C)** | Authorization Server kiểm tra **credentials hợp lệ** rồi **trả access token** cho client |

**Kết quả:** client được resource owner **authorize** để truy cập **mọi tài nguyên do Authorization Server kiểm soát**.

→ Một grant flow **khá đơn giản**. Bài sau sẽ xem cách dùng nó.

> **📝 Bổ sung, ngoài bài giảng: request thực tế ở bước (B)**
> ```http
> POST /oauth/token HTTP/1.1
> Host: auth.shop.example.com
> Authorization: Basic <Base64(client_id:client_secret)>     ← client tự xác thực
> Content-Type: application/x-www-form-urlencoded
>
> grant_type=password&username=alice&password=...&scope=orders
> ```
> Response:
> ```json
> {
>   "access_token": "eyJhbGciOiJSUzI1NiIs...",
>   "token_type": "Bearer",
>   "expires_in": 900,
>   "refresh_token": "8xLOxBtZp8..."
> }
> ```
> So với **luồng stateless authentication** ở [bài 21](21-stateless-authentication.md), cách này **gần như y hệt**: web app nhận username/password, gửi cho Auth service, nhận về token. Password flow chỉ là **phiên bản chuẩn hóa theo OAuth2** của mô hình đó.

---

> **📝 Bổ sung, ngoài bài giảng: ⚠️ Password Flow đã bị loại bỏ**
>
> Như đã nói ở [bài 27](27-oauth2-authorization-code-flow.md), **OAuth 2.0 Security BCP (RFC 9700)** quy định **MUST NOT** dùng grant này, và **OAuth 2.1 đã loại bỏ** nó. Lý do:
>
> | Vấn đề | Giải thích |
> |---|---|
> | **Client thấy password** | Trái với mục tiêu cốt lõi của OAuth: **không chia sẻ password** với client. Client bị hack thì password bị lộ |
> | **Không hỗ trợ MFA, passkey, SSO** | Flow chỉ có chỗ cho username + password. Muốn thêm **OTP, WebAuthn, đăng nhập qua IdP doanh nghiệp, captcha** đều không có chỗ |
> | **"Huấn luyện" user nhập password ở khắp nơi** | Người dùng quen gõ password vào bất kỳ form nào, dễ bị **phishing** |
> | **Không có bước consent** | User không thấy client đang xin những quyền gì |
>
> **Thay thế:**
> - **Ứng dụng có người dùng** (kể cả first-party, nội bộ): **Authorization Code + PKCE**. Màn hình đăng nhập do **Authorization Server** hiển thị, có thể **đặt thương hiệu** giống hệt app nên trải nghiệm không khác biệt.
> - **Service-to-service** (không có người dùng): **Client Credentials grant**.
> - **Thiết bị không có trình duyệt** (Smart TV, CLI): **Device Authorization Grant** (RFC 8628).
>
> Bài giảng vẫn đáng học vì **ý tưởng** (user tin client và client đổi credentials lấy token) giúp hiểu nhiều hệ thống cũ đang chạy. Nhưng **đừng chọn nó cho thiết kế mới**.

---

## 💡 Ý chính

> - **Password flow** khác Auth Code Flow ở chỗ **Resource Owner tin tưởng Client**. Không có redirect, user **đưa thẳng username + password cho client**.
> - **3 bước:**
>   - **(A)** user đưa credentials cho client;
>   - **(B)** client chuyển tiếp chúng tới **Authorization Server**;
>   - **(C)** credentials hợp lệ thì nhận **access token**.
> - Client được authorize truy cập **mọi tài nguyên do Authorization Server kiểm soát**.
> - **Đơn giản**, phù hợp khi client **đáng tin**, như ứng dụng nội bộ hoặc intranet. Bài sau sẽ áp dụng vào hệ thống.
> - ⚠️ **Ngày nay đã bị loại bỏ** (RFC 9700, OAuth 2.1). Thay bằng **Auth Code + PKCE** cho người dùng, **Client Credentials** cho service-to-service.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "it can provide its credentials **or authorization servers** to client itself" | it can provide its credentials **(meant for the authorization server)** to the client itself | Nói vấp. Ý: credentials vốn dành cho Authorization Server nay đưa cho client |
| "**and there** it doesn't need to provide username and password" | and **doesn't need to provide** username and password **there** | Trật tự từ |
