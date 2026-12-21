# Bài 22: Single Sign-On (SSO) với Stateless Authentication

> Sau [bài 21: Stateless Authentication](21-stateless-authentication.md), ta có thể hiểu cách làm **Single Sign-On**: **đăng nhập một lần**, sau đó **dùng cùng một token** để truy cập **mọi** ứng dụng và service trong hệ thống.

---

## 1. Ý tưởng

```
                         ┌──────────────────────┐
   ① lần đầu kết nối ───►│     Auth Service      │
      (chưa có token)    │  cấp token: "xYz123"  │
   ◄──── token ──────────└──────────────────────┘
                                                        ┌───────────────┐
  ┌───────────────┐                                ┌──►│ Order Service │
  │ Mobile client │── Bearer xYz123 ─► Gateway ────┤   └───────────────┘
  └───────────────┘                    Service     │   ┌───────────────┐
                                                   ├──►│Product Service│
  ┌───────────────┐                                │   └───────────────┘
  │ Browser       │── cookie ──► Web App ──────────┤          ...
  │               │── AJAX: Bearer ─► Gateway ─────┤   ┌───────────────┐
  └───────────────┘                                └──►│ Service N     │
  ┌───────────────┐                                    └───────────────┘
  │ Ứng dụng nội  │── Bearer xYz123 ── (gọi thẳng) ─────────────▲
  │ bộ (internal) │                                  Mỗi service TỰ VERIFY token
  └───────────────┘
```

1. Bất kỳ client nào (**web** hoặc **mobile**), khi **kết nối lần đầu**, sẽ được **chuyển tới Auth service** và **nhận một token**. Ở đây `xYz123` là giá trị tùy ý. Bên trong token chứa gì sẽ được bàn sau.
2. Sau đó client dùng **chính token này** để truy cập **bất kỳ service nào**. Các service **tự xác minh** token và **trích xuất thông tin xác thực (authentication) và phân quyền (authorization)** từ đó.

---

## 2. Mỗi loại client đi vào hệ thống thế nào?

| Client | Điểm truy cập | Cách mang token |
|---|---|---|
| **Mobile client** | Đi **thẳng tới Gateway service**, **không cần** đi qua web app như stateful | Header `Authorization: Bearer ...` |
| **Browser**, điều hướng thông thường (bấm **hyperlink**, tải trang) | **Web application** là điểm truy cập hợp lý, vì đây là browser client | **Cookie** |
| **Browser**, gọi **AJAX / JavaScript** | Có thể gọi **thẳng Gateway** (REST call) | Header `Authorization: Bearer ...` |
| **Ứng dụng nội bộ** | Có thể **gọi thẳng service** | Header `Authorization: Bearer ...` |

> Về nguyên tắc, trình duyệt **có thể** vào hệ thống qua **bất kỳ điểm truy cập nào**. Chỉ vì nó là browser client nên **dùng web app làm điểm truy cập** là hợp lý nhất.

**So với stateful** ([bài 20](20-stateful-authentication.md)): ở stateful, **mọi** request bắt buộc qua web app, nơi giữ session. Ở stateless, **có token là vào thẳng được**.

---

## 3. Cách truyền token: **Bearer token**

Giữa các **REST client và REST service**, token được truyền trong **header `Authorization`** của HTTP request, với scheme **`Bearer`**:

```http
GET /api/orders/42 HTTP/1.1
Host: gateway.shop.example.com
Authorization: Bearer xYz123
              ──────  ──────
              scheme   token
```

**"Bearer"** nghĩa là **"người cầm"**: **ai đang giữ token này** thì **được truy cập** ứng dụng **theo role ghi trong token**. Bearer là loại token **phổ biến nhất**. Các loại token khác sẽ được bàn sau.

So sánh với HTTP Basic ở [bài 18](18-credential-transfer-methods.md):

```
  Authorization: Basic  YWxpY2U6c2VjcmV0MTIz    ← gửi username:password mỗi lần
  Authorization: Bearer xYz123                  ← gửi token, KHÔNG gửi password
```

### Tóm tắt cách mang token theo kiểu truy cập

```
  Truy cập RESTful service ──────────────► header Authorization: Bearer <token>
  Web app + JavaScript/AJAX ─────────────► header Authorization: Bearer <token>
  Web app qua hyperlink (tải trang) ─────► Cookie
```

> 🎯 **Kết luận:** **dù truyền token bằng cách nào**, miễn là token tới được **một service có khả năng xác thực stateless**, ta **đạt được Single Sign-On**.

---

> **📝 Bổ sung, ngoài bài giảng: "Bearer" = ai cầm cũng dùng được**
> - Bearer token giống **tiền mặt**: ai nhặt được cũng tiêu được. Vì vậy:
>   - **Luôn** truyền qua **TLS**.
>   - **Không** đặt token trên URL (`?token=...`), vì URL bị ghi vào log, lịch sử trình duyệt và header Referer.
>   - Để **thời hạn ngắn** ([bài 21](21-stateless-authentication.md)).
> - Chuẩn: **RFC 6750** (OAuth 2.0 Bearer Token Usage).
> - Hướng hiện đại là **sender-constrained token**: token **gắn với một khóa** của client, nên lấy cắp token thôi là chưa đủ để dùng. Hai cơ chế:
>   - **DPoP** (RFC 9449): client ký mỗi request bằng khóa riêng.
>   - **mTLS-bound token** (RFC 8705): token gắn với chứng chỉ client, giống ý tưởng certificate-based auth ở [bài 18](18-credential-transfer-methods.md).

> **📝 Bổ sung, ngoài bài giảng: SSO thực tế giữa nhiều ứng dụng/domain**
> - Bài giảng mô tả SSO **trong một hệ thống**: các service cùng tin một Auth service.
> - Với SSO giữa **nhiều ứng dụng khác nhau** (ví dụ đăng nhập Microsoft 365 một lần rồi vào được Teams, Outlook, SharePoint), cơ chế phổ biến là **OpenID Connect (OIDC)** hoặc **SAML** với một **Identity Provider (IdP)**:
>   ```
>   App A ──redirect──► IdP (đăng nhập 1 lần, IdP giữ SESSION cookie của nó)
>   App B ──redirect──► IdP: "đã có session rồi" → cấp token ngay, không hỏi password
>   ```
> - Lưu ý **cookie bị giới hạn theo domain**: cookie của `shop.example.com` **không** tự gửi sang `pay.other.com`. Vì vậy SSO giữa các domain khác nhau cần cơ chế **redirect qua IdP** như trên.
> - Nghịch lý thú vị: **IdP thường giữ một session stateful**, còn các app/service nhận **token stateless**. Đây lại là sự **kết hợp** hai kiểu ([bài 20](20-stateful-authentication.md), [bài 21](21-stateless-authentication.md)).

> **📝 Bổ sung, ngoài bài giảng: lưu ý khi gọi thẳng service**
> - AJAX từ trình duyệt gọi sang **domain khác** (vd: `gateway.shop...` khác `www.shop...`) cần cấu hình **CORS** ở gateway.
> - "Gọi thẳng service" **không** có nghĩa là mở service ra Internet. Theo [bài 14: Firewall zones](14-firewall-network-zones.md), service vẫn nằm trong subnet nội bộ. Client bên ngoài đi qua **gateway/LB**, còn "gọi thẳng" chủ yếu dành cho **ứng dụng nội bộ**.
> - Gateway vẫn có thể **kiểm tra token sơ bộ** (chữ ký, hết hạn, danh sách bị revoke) theo kiểu **defense in depth**, còn service kiểm tra **quyền chi tiết**.
> - Lưu token ở đâu trên trình duyệt (cookie HttpOnly hay localStorage) là một bài toán riêng: rủi ro **XSS** so với **CSRF**. Đây là chủ đề ⑤ trong [lộ trình](17-authentication-topics-overview.md).

---

## 💡 Ý chính

> - **SSO với stateless auth**: client (web, mobile, nội bộ) kết nối lần đầu thì được chuyển tới **Auth service** để **nhận token**. Sau đó dùng **cùng token** cho **mọi service**.
> - **Không bắt buộc đi qua web app** như stateful:
>   - Mobile đi thẳng **Gateway**.
>   - Browser dùng **web app** khi điều hướng trang, gọi thẳng Gateway khi dùng **AJAX**.
>   - Ứng dụng nội bộ có thể **gọi thẳng service**.
> - Mỗi service **tự verify token** và **trích xuất thông tin authentication và authorization** (role).
> - Cách mang token:
>   - REST / AJAX: header **`Authorization: Bearer <token>`**. "Bearer" nghĩa là **ai cầm token thì có quyền theo role trong token**.
>   - **Hyperlink / tải trang**: **cookie**.
> - **Truyền bằng cách nào cũng được**, miễn token tới được **service biết xác thực stateless**, là có **Single Sign-On**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "-: **[Instructor}**" | Instructor: | Lỗi định dạng nhãn người nói |
| "I mean, it **can't** have any access point to our system just that it is a browser client" | it **can** have any access point… just that, as it is a browser client, it makes sense to have the web application as the access point | Nghe nhầm can → can't. Ý đúng: browser **có thể** vào bất kỳ điểm nào, nhưng hợp lý nhất là web app |
| "routed to the **authorization** service, and **authorization** service will provide them a token" | **authentication** (Auth) service | Giảng viên tiếp tục dùng "authorization service" cho service cấp token |
| "among **REST application or rest clients**" | among **REST applications or REST clients** | Viết hoa / số nhiều |
