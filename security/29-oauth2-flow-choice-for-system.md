# Bài 29: Chọn OAuth2 flow cho hệ thống ví dụ: Code Flow hay Password Flow?

> Đã học [Auth Code Flow](27-oauth2-authorization-code-flow.md) và [Password Flow](28-oauth2-password-flow.md). Câu hỏi bây giờ: **hệ thống e-commerce của khóa học nên dùng biến thể nào?**

---

## 1. Ánh xạ vai trò OAuth2 vào hệ thống

| Vai trò OAuth2 | Trong hệ thống e-commerce |
|---|---|
| Resource Owner | **End user** (khách hàng) |
| User Agent | **Trình duyệt** |
| **Client** | **Web application**. ⚠️ "Client" theo nghĩa OAuth2 **là web app**, **không phải** end user |
| Authorization Server | **Auth service** |
| Resource Server | **Catalog, Inventory, Order service…** (có thể đứng sau **Gateway**) |

> Giảng viên lưu ý: ở đây chữ **"client" có nghĩa hơi khác** so với cách dùng thường ngày. Theo OAuth2, client là **ứng dụng** (web app) truy cập tài nguyên thay mặt user, **không phải người dùng cuối**.

---

## 2. Phương án 1: Authorization Code Flow ❌ *(theo giảng viên)*

```
 Browser            Web Application           Auth Server          Catalog Service
    │ ① vào web app      │                         │                      │
    │───────────────────►│                         │                      │
    │ ② REDIRECT ─────────────────────────────────►│                      │
    │ ③ form đăng nhập ◄───────────────────────────│                      │
    │ ④ username/password ────────────────────────►│ kiểm tra             │
    │ ⑤ REDIRECT về web app + code ◄───────────────│                      │
    │───────────────────►│                         │                      │
    │                    │ ⑥ đổi code lấy token ──►│                      │
    │                    │◄──────── token ─────────│                      │
    │                    │ ⑦ gọi với token ───────────────────────────────►│
```

1. Mở trình duyệt, vào **web app**.
2. Web app **redirect** sang **Auth server**.
3. Auth server bắt **đăng nhập**.
4. Xác minh xong, Auth server **redirect về web app**.
5. Web app có **token** để truy cập **Catalog service**.

**Nhận xét của giảng viên:** flow này **không được thiết kế cho kịch bản này**. Có **quá nhiều bước hoàn toàn không cần thiết**.

---

## 3. Phương án 2: Password Flow ✅ *(lựa chọn của khóa học)*

```
 Browser (end user)        Web Application (= OAuth2 Client)      Auth Service       Gateway → Catalog / Inventory / ...
    │ username/password         │                                     │                     │
    │──────────────────────────►│                                     │                     │
    │                           │ cần truy cập Catalog nhưng chưa có  │                     │
    │                           │ token → gửi username/password ──────►│                     │
    │                           │◄────────────── token ───────────────│                     │
    │                           │                                     │                     │
    │                           │ Authorization: Bearer <token> ─────────────────────────────►│
    │                           │◄───────────────────────────────────────────────────────────│
    │◄──────────────────────────│                                     │                     │
```

1. User dùng trình duyệt truy cập **web app** và nhập username/password.
2. Web app **cần truy cập Catalog service** nhưng **chưa có quyền**, nên đi tới **Auth service**.
3. Web app mang **username/password do end user cung cấp** tới Auth service và **nhận token** về.
4. **Không có bước thừa nào**: web app **nói chuyện trực tiếp** với Auth service.
5. Có token rồi, web app **truy cập Catalog service**, hoặc **bất kỳ service nào khác** (Gateway, Inventory…) **tùy cách thiết kế**.
6. Nếu **mọi service đều đứng sau Gateway**, token sẽ **đi qua Gateway service**.

**Kết luận của giảng viên:** Password flow **phù hợp hơn nhiều** cho ứng dụng này, và đây là flow **sẽ dùng trong hệ thống**.

---

## 4. So sánh nhanh (theo lập luận của bài giảng)

| Tiêu chí | Auth Code Flow | Password Flow |
|---|---|---|
| Số bước | Nhiều (2 lần redirect + đổi code) | **Ít** (web app ↔ Auth service trực tiếp) |
| Có bên thứ ba? | Được thiết kế cho bên thứ ba (Stack Overflow ↔ Google) | Web app và Auth service **cùng một hệ thống**, **tin nhau** |
| Phù hợp kịch bản này? | "Không được tạo ra cho kịch bản này" | ✅ **Phù hợp**, được chọn |

---

> **📝 Bổ sung, ngoài bài giảng: phản biện. Ngày nay nên chọn Auth Code + PKCE**
>
> Lập luận "quá nhiều bước không cần thiết" **đúng với thời điểm quay khóa học**, nhưng **không còn là khuyến nghị hiện nay**. Như [bài 27](27-oauth2-authorization-code-flow.md) và [bài 28](28-oauth2-password-flow.md) đã nói, Password grant **đã bị loại** (RFC 9700, OAuth 2.1). Những "bước thừa" của Code Flow thực ra **mang lại lợi ích thật**, kể cả khi mọi thứ thuộc cùng một công ty:
>
> | "Bước thừa" | Lợi ích thực tế |
> |---|---|
> | Redirect sang trang đăng nhập của Auth server | **Web app không bao giờ thấy password**. Web app bị tấn công (XSS, lỗi log) thì password vẫn an toàn |
> | Đăng nhập tập trung ở một chỗ | **SSO thật sự**: đăng nhập web shop rồi vào app admin, app support **không phải đăng nhập lại** ([bài 22](22-single-sign-on-stateless.md)) |
> | Auth server tự hiển thị UI đăng nhập | Thêm **MFA, passkey, captcha, "đăng nhập bằng Google"**, khóa tài khoản… **mà không sửa web app nào** |
> | Có code trung gian | Token không đi qua trình duyệt ([bài 27](27-oauth2-authorization-code-flow.md)) |
>
> Về trải nghiệm: redirect **diễn ra trong vài trăm mili-giây**. Trang đăng nhập có thể **đặt thương hiệu giống hệt** web app. Nếu đã có session SSO thì user **không thấy gì cả**.
>
> **Kiến trúc khuyến nghị cho hệ thống của khóa học hiện nay:**
> ```
>  Browser ──session cookie (HttpOnly)──► Web App / BFF ──Bearer token──► Gateway ──► Catalog / Order / Inventory
>     │                                       ▲   (OAuth2 client)                       (verify JWT, kiểm tra
>     └──── đăng nhập (redirect) ───► Auth Service (Authorization Server)                 scope / role / aud)
>                                     Auth Code + PKCE
>
>  Service ↔ Service (không có user): Client Credentials grant
>  Service gọi tiếp service khác thay user: Token Exchange (RFC 8693) hoặc chuyển tiếp token có aud phù hợp
> ```
> - Các sản phẩm Authorization Server phổ biến (**Keycloak**, **Microsoft Entra ID**, **Okta**, **Auth0**, **AWS Cognito**) đều được thiết kế quanh luồng này. Keycloak và Entra ID hiện đều **khuyến cáo tránh** Password grant. Một số sản phẩm mới không còn hỗ trợ nó.
> - Nếu **buộc phải** dùng Password flow (hệ thống cũ), hãy:
>   - giới hạn nó cho **client first-party** thật sự đáng tin;
>   - bắt buộc **TLS**;
>   - **không log** request body;
>   - lên **kế hoạch chuyển đổi** sang Auth Code + PKCE.

---

## 💡 Ý chính

> - Trong hệ thống e-commerce: **client (OAuth2) = web app**, không phải end user. **Authorization Server = Auth service**. **Resource Server = Catalog, Inventory…** (có thể sau Gateway).
> - **Auth Code Flow** (theo giảng viên): web app redirect sang Auth server, đăng nhập, redirect về, đổi lấy token. **Quá nhiều bước không cần thiết**, vì flow này không được thiết kế cho kịch bản này.
> - **Password Flow:**
>   - Web app nhận username/password từ user, **gửi thẳng** cho Auth service, nhận **token**.
>   - Dùng token gọi Catalog/Gateway/Inventory. Nếu có Gateway thì token đi qua Gateway.
>   - **Khóa học chọn flow này.**
> - ⚠️ **Ngoài bài giảng:** chuẩn hiện nay (RFC 9700, OAuth 2.1) **khuyến nghị Auth Code + PKCE** ngay cả cho ứng dụng nội bộ. Các "bước thừa" mang lại **an toàn password, SSO, MFA**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "Web application will redirect **ourselves** to Auth server" | will redirect **us** to the Auth server | Sai đại từ |
| "it can go to **excess** Catalog service" | go to **access** the Catalog service | Nghe nhầm access → excess |
| "go through **gated service** Gateway service" | go through the **Gateway service** | Giảng viên tự sửa |
| "**Here we can where web can** directly talk to Auth service" | Here the **web application can** directly talk to the Auth service | Nói vấp |
| "Auth service, it'll go to Auth service with the username and password" | It'll go to the Auth service with the username and password | Lặp ý |
| "provided by the client. So by the end user here, client is slightly different" | provided by the **end user**. Here "client" has a slightly different meaning (= web app) | Giảng viên tự sửa: client theo OAuth2 là web app |
| "**Password flow user** through browser tries to access" | **In password flow, the user**, through the browser, tries to access… | Thiếu từ |
