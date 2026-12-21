# Bài 25: Authorization cho hệ thống quy mô lớn: OAuth2 và API Key

> Sau khi có mô hình RBAC ([bài 23](23-role-based-access-control.md), [bài 24](24-rbac-system-model.md)), câu hỏi tiếp theo là: **làm sao authorize client trong hệ thống lớn, phân tán, dùng stateless authentication?** Bài này giới thiệu **OAuth2**, trọng tâm của các bài sau, và **API Key** để tham khảo.

---

## 1. Monolith dễ, hệ thống lớn khó

```
  MONOLITH                                   HỆ THỐNG LỚN (microservices)
  ────────                                   ────────────────────────────
  Client ──session ID──► [ Ứng dụng ]          Client ──token──► Service A
                          │                                  ├─► Service B
                          ▼ tra user + role                  ├─► Service C
                       [ DB / session ]                      └─► ... Service N
  Stateful auth + RBAC là ĐỦ                 Mỗi service phải TỰ authorize client
                                             → cần stateless auth + một chuẩn chung
```

- **Monolith:** chỉ cần **stateful authentication** ([bài 20](20-stateful-authentication.md)) + **RBAC**.
  - Client được xác thực thì nhận **session ID**. Từ đó trở đi, client dùng session ID cho việc phân quyền.
  - Server luôn **tra được thông tin user và role** từ session, nên biết client được dùng chức năng nào.
- **Hệ thống lớn:** cần cách authorize client khi dùng **stateless authentication** ([bài 21](21-stateless-authentication.md)).

| Cơ chế | Vai trò trong khóa học |
|---|---|
| **OAuth2** | 🎯 **Trọng tâm** từ đây trở đi |
| **API Key** | Chỉ để **biết thêm**, có use case riêng, **không dùng rộng rãi** |

---

## 2. OAuth2 Authorization

### 2.1. Thiết kế cho hệ thống phân tán

OAuth2 có **sự tách biệt rõ ràng** giữa:

```
  ┌──────────────────────┐                 ┌──────────────────────┐
  │ Authorization Server │                 │   Resource Server    │
  │  (cấp token)          │                 │  (giữ tài nguyên,     │
  │  vd: Google           │                 │   kiểm tra token)     │
  └──────────────────────┘                 └──────────────────────┘
       Có thể ở DOMAIN KHÁC NHAU, là các ứng dụng KHÔNG LIÊN QUAN gì tới nhau
```

**Ví dụ:** bạn dùng **Stack Overflow**, và Stack Overflow muốn truy cập **Google ID** của bạn, tức thông tin nằm ở **authorization server của Google**.
- Stack Overflow và Google **chẳng liên quan gì tới nhau**, nhưng vẫn dùng **OAuth2** được.
- Đó là lý do OAuth2 **cực kỳ phổ biến**.

**Hai kiểu sử dụng:**
1. **Kịch bản gốc** như trên: một ứng dụng bên thứ ba truy cập dữ liệu của người dùng ở một hệ thống khác.
2. **Hệ thống lớn với nhiều microservice**, nơi client cần được **mỗi service authorize độc lập**.

### 2.2. Những điểm chính về OAuth2 (chi tiết ở các bài sau)

| # | Điểm chính |
|---|---|
| ① | **OAuth2 KHÔNG dùng cho authentication**. Nó **chỉ hỗ trợ authorization** |
| ② | OAuth2 cho phép **client** truy cập **tài nguyên được bảo vệ** **thay mặt (on behalf of)** **chủ sở hữu tài nguyên (resource owner)** |
| ③ | **Hai loại token (token type):** **Bearer** và **MAC** |
| ④ | **Hai định dạng token (token format):** **JWT** (JSON Web Token) và **SAML** (dựa trên **XML**) |

```
              TOKEN
         ┌──────┴──────┐
     TYPE (cách dùng)   FORMAT (cách đóng gói)
     • Bearer           • JWT   (JSON, nhẹ → ƯU TIÊN ngày nay)
     • MAC              • SAML  (XML)
```

### 2.3. Gửi token qua HTTP

Khi authorize qua **HTTP**, thông tin phân quyền được gửi trong **header `Authorization`**. Với **Bearer token**, kiểu mà OAuth2 dùng, request trông như sau:

```http
GET /api/orders HTTP/1.1
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
              ──────  ───────────────────
              type     token: JWT hoặc SAML,
                       thường là JWT
```

- **JWT** **nhẹ**, và là **lựa chọn được ưa chuộng** ngày nay.
- Xem thêm cấu trúc JWT ở phần bổ sung của [bài 21](21-stateless-authentication.md) và Bearer ở [bài 22](22-single-sign-on-stateless.md).

> **📝 Bổ sung, ngoài bài giảng: chính xác hóa một số điểm**
> - **JWT = JSON Web Token**, **không phải** "Java Web Token" như giảng viên nói. JWT **không liên quan tới Java**. Nó là chuẩn **RFC 7519**, dùng được với mọi ngôn ngữ.
> - **"OAuth2 không dùng cho authentication"** là **đúng**, và đó là lý do có **OpenID Connect (OIDC)**: một lớp **xây trên OAuth2** để làm authentication, bổ sung **ID Token** (JWT chứa thông tin "ai đã đăng nhập"). Nút **"Đăng nhập bằng Google"** trên Stack Overflow thực chất là **OIDC**, không phải OAuth2 thuần. Xem [bài 16](16-authentication-vs-authorization.md).
> - **MAC token** chỉ dừng ở **bản nháp IETF**, chưa bao giờ thành chuẩn và **hầu như không ai dùng**. Mục tiêu của nó (token bị lấy cắp cũng không dùng được) ngày nay được giải quyết bằng **DPoP** (RFC 9449) hoặc **mTLS-bound token** (RFC 8705), xem [bài 22](22-single-sign-on-stateless.md).
> - **SAML token trong OAuth2** có chuẩn (RFC 7522, dùng SAML assertion để đổi lấy access token), nhưng **ít gặp**. SAML chủ yếu dùng cho **SSO doanh nghiệp** (SAML 2.0 Web SSO), tách biệt với OAuth2.
> - **OAuth 2.1** (đang hoàn thiện) gom các thực hành tốt nhất: bắt buộc **PKCE**, **bỏ** Implicit grant và Password grant.

---

## 3. API Key Authorization

### 3.1. Use case: hệ thống của bạn gọi dịch vụ bên ngoài

**Ví dụ:** hệ thống của bạn cần dùng **Google Maps**.

```
  ① Đăng ký: "Cho tôi API key cho domain shop.example.com / IP 203.0.113.10"
     Bạn ──────────────────────────────────────────────────────► Google
     Bạn ◄─────────────────────── API key: AIza...xyz ─────────── Google

  ② Sử dụng:
     User ──"tìm địa điểm"──► Hệ thống của bạn ──request + API key──► Google Maps
     User ◄──── bản đồ ────── Hệ thống của bạn ◄──── bản đồ ────────── Google Maps
```

1. Bạn tới Google Maps và **xin API key** cho **domain** (FQDN, fully qualified domain name) hoặc **địa chỉ IP** nơi server của bạn chạy. Google **cấp API key**.
2. Khi user của bạn muốn **xem một địa điểm trên bản đồ**, hệ thống của bạn **thay mặt user** gửi request tới Google Maps, kèm **API key** trong HTTP request (bài giảng nói đặt trong header `Authorization`).

### 3.2. Đặc điểm

| Đặc điểm | Giải thích |
|---|---|
| **Gắn với domain/IP** | Ai cũng **nhìn thấy được** key, và **có thể thử dùng**, nhưng **không hoạt động**, vì key chỉ gắn với domain/IP của bạn |
| **Xác thực HỆ THỐNG, không phải USER** | Mục đích là Google nhận diện **hệ thống của bạn**, **không** phải từng người dùng của bạn |
| **Theo dõi và kiểm soát** | Bạn gửi **quá nhiều request** so với hạn mức, hoặc làm điều **không được phép** gây **mối đe dọa bảo mật**? Google **lần theo API key** và **xử lý tương ứng** (chặn, giới hạn, tính phí) |

> API key ở đây chủ yếu để **tham khảo**. Khi **tự xây hệ thống lớn** và cần **authorize client** với **stateless authentication**, câu trả lời là **OAuth2**.

> **📝 Bổ sung, ngoài bài giảng: API key thực tế**
> - **Cách gửi key** khác nhau tùy dịch vụ. Google Maps dùng **tham số URL** `?key=...`. Nhiều API khác dùng header riêng như `X-API-Key: ...`, hoặc `Authorization: Bearer <key>` (OpenAI, Stripe…). Không có một chuẩn chung.
> - **Giới hạn theo domain/IP chỉ là một lớp phụ:**
>   - Key dùng **trên trình duyệt** (Maps JavaScript) **buộc phải lộ** trong mã nguồn trang. Google giới hạn theo **HTTP Referrer**, nhưng header này **giả mạo được** từ client không phải trình duyệt.
>   - Key dùng **phía server** nên giới hạn theo **IP** và **phải giữ bí mật** như password.
> - **Thực hành tốt:**
>   - **Không commit** key vào Git, vì có bot quét GitHub liên tục để tìm key.
>   - Lưu trong **secrets manager** ([bài 24](24-rbac-system-model.md)).
>   - Giới hạn **API nào** key được gọi.
>   - Đặt **quota/budget alert**.
>   - **Xoay vòng** định kỳ.
> - **So sánh với OAuth2:**
>
> | | API Key | OAuth2 Access Token |
> |---|---|---|
> | Đại diện cho | **Ứng dụng/hệ thống** | **User** (hoặc ứng dụng, với client credentials) |
> | Thời hạn | Thường **dài**, tới khi bị thu hồi | **Ngắn** (phút/giờ) |
> | Phân quyền | Thô (theo API, quota) | Chi tiết (**scope**, role) |
> | Dùng khi | Gọi API công khai, đo lường, tính phí | Truy cập dữ liệu **thay mặt user**, hệ thống phân tán |

---

## 💡 Ý chính

> - **Monolith:** **stateful auth + RBAC** là đủ, vì server tra session để biết user và role.
> - **Hệ thống lớn** (stateless auth, nhiều microservice): dùng **OAuth2**, trọng tâm của các bài sau.
> - **OAuth2:**
>   - Thiết kế cho **hệ thống phân tán**: **Authorization Server** và **Resource Server** tách biệt, có thể ở **domain khác nhau, không liên quan** (Stack Overflow ↔ Google).
>   - Cũng dùng được cho **microservices**, nơi mỗi service authorize client **độc lập**.
>   - **Chỉ dùng cho authorization**, **không** dùng cho authentication. Client truy cập tài nguyên **thay mặt resource owner**.
>   - **Token type:** **Bearer**, MAC. **Token format:** **JWT** (nhẹ, ưu tiên), SAML (XML).
>   - Gửi bằng header **`Authorization: Bearer <token>`**.
> - **API Key:** để **hệ thống của bạn** (không phải user) tự xác thực với **dịch vụ bên ngoài**, ví dụ Google Maps.
>   - Key **gắn với domain/IP**, nên người khác thấy cũng không dùng được.
>   - Nhà cung cấp dùng key để **theo dõi**, **giới hạn** lạm dụng.
>   - **Use case hẹp**, chỉ để tham khảo.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**JWT, which is Java Web Token**" | JWT = **JSON Web Token** | **Giảng viên nói sai.** JWT không liên quan tới Java |
| "**STTP** protocol" / "authorization header of **STTP**" / "in the **STTP** request" | **HTTP** | Nghe nhầm (lỗi đã gặp ở các bài trước) |
| "and **hence for** the client can use the session ID" | and **henceforth** the client can use… | Nghe nhầm |
| "between resource server **and then** authorization server" | between resource server **and** authorization server | Thừa "then" |
| "with **API key message** that it is trying to send" | with the **API key scheme** / with the API key | Lời giảng lủng củng. Ý là gửi API key trong header |
| "our other **authorizations** scheme" | other **authorization** scheme | Sai số nhiều |
| "**Here idea** is not to authenticate your users **but to** your system" | **The idea** is not to authenticate your users but **your system** | Sai ngữ pháp |
