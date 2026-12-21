# Bài 26: OAuth2: Các vai trò và khái niệm cấp token (Grant)

> Tiếp nối [bài 25](25-authorization-large-scale-oauth2-api-key.md). Trước khi xem **OAuth2 token được cấp như thế nào**, cần hiểu **các thuật ngữ** của OAuth2 qua một ví dụ quen thuộc: **đăng nhập Stack Overflow bằng tài khoản Google**.

---

## 1. Ví dụ: "Log in with Google" trên Stack Overflow

```
                    ┌──────────────────────────────┐
                    │     Stack Overflow — Log in   │
                    │                              │
                    │   [ G  Log in with Google  ] │ ◄── bạn bấm nút này
                    │   [ f  Log in with Facebook] │
                    └──────────────────────────────┘
```

### Luồng từng bước

```
 User + Browser          Stack Overflow              Google                    Google
 (Resource Owner +       (Client)                    Authorization Server      Resource Server
  User Agent)                                                                  (identity, mail, ảnh…)
      │                        │                            │                         │
 ①    │ bấm "Login with Google"│                            │                         │
      │───────────────────────►│                            │                         │
 ②    │◄── REDIRECT tới Google (kèm tham số: "do Stack Overflow gửi tới")             │
      │──────────────────────────────────────────────────────►│                         │
 ③    │◄────────────── form đăng nhập ───────────────────────│                         │
      │ nhập username + password (gửi cho GOOGLE, không phải SO)                        │
      │──────────────────────────────────────────────────────►│ kiểm tra OK             │
 ④    │◄── REDIRECT về Stack Overflow + AUTHORIZATION CODE ───│                         │
      │───────────────────────►│                            │                         │
 ⑤    │                        │ đổi CODE lấy TOKEN          │                         │
      │                        │───────────────────────────►│                         │
      │                        │◄────────── TOKEN ──────────│                         │
 ⑥    │                        │ dùng TOKEN truy cập tài nguyên của user ─────────────►│
      │                        │◄─────────────────────────────────────────────────────│
```

| Bước | Diễn giải |
|---|---|
| ① | Bạn vào **Stack Overflow** bằng trình duyệt, bấm **Log in with Google**. Stack Overflow có hai lựa chọn đăng nhập: Google hoặc Facebook. |
| ② | Stack Overflow **chuyển hướng (redirect)** bạn tới **server của Google**. Thông điệp redirect **kèm tham số**, nhờ đó Google **biết** bạn được **Stack Overflow** gửi tới. |
| ③ | **Google Authorization Server** thấy bạn cần được **authorize** để cho phép truy cập **identity** của bạn. Coi identity là một **resource**: Google đang **cấp quyền truy cập identity của bạn**. Google hiện **form đăng nhập**, bạn điền **username + password** và gửi **cho Google**. |
| ④ | Đăng nhập (**challenge**) thành công thì Google đặt **thông tin authorization** vào response và **redirect** bạn **về lại Stack Overflow**. Trong nhiều trường hợp, thứ Google trả về **chỉ là authorization code**. |
| ⑤ | Có **authorization code**, Stack Overflow **kết nối tới Google Server** và **đổi code lấy token**. Token này mang ý nghĩa: **được Google Authorization Server cấp cho Stack Overflow, thay mặt người dùng**. |
| ⑥ | Qua token, Stack Overflow có quyền truy cập **Google identity** của bạn, cùng **những gì đã được cho phép**. |

**Về phạm vi (scope):**
- Thông thường ta chỉ cần **identity** làm resource.
- Nhưng phạm vi có thể **mở rộng**: nếu bạn cho phép, client có thể truy cập **thêm tài nguyên khác** mà Google lưu trữ (mail, ảnh…).

---

## 2. Năm thuật ngữ cốt lõi

```
        ┌─────────────────────┐   dùng    ┌──────────────┐
        │   RESOURCE OWNER    │──────────►│  USER AGENT  │
        │   (User: bạn)       │           │  (Browser)   │
        └──────────┬──────────┘           └──────┬───────┘
                   │ sở hữu                      │ truy cập gián tiếp qua
                   ▼                             ▼
        ┌─────────────────────┐           ┌──────────────┐
        │   RESOURCE SERVER   │◄──token───│    CLIENT    │
        │ (Google: identity,  │           │(Stack Overflow│
        │  mail, ảnh…)        │           │ = bên thứ 3) │
        └─────────────────────┘           └──────┬───────┘
                   ▲                             │ xin authorize
                   │ tin token do                ▼
                   │ AS cấp               ┌──────────────────────┐
                   └──────────────────────│ AUTHORIZATION SERVER │
                                          │ (Google, = Identity  │
                                          │  Provider)           │
                                          └──────────────────────┘
```

| Thuật ngữ | Trong ví dụ | Ý nghĩa |
|---|---|---|
| **Resource Owner** | **Bạn** (user) | **Chủ sở hữu** tài nguyên: identity, mail, ảnh… **thuộc về chính user**. User đang **gián tiếp** truy cập **tài nguyên của chính mình** thông qua client |
| **User Agent** | **Trình duyệt** | Công cụ mà Resource Owner dùng |
| **Client** | **Stack Overflow** | **Bên thứ ba** muốn truy cập tài nguyên **thay mặt user**. Vì truy cập thay mặt người khác nên **client phải được authorize** |
| **Authorization Server** | **Google** (Identity Provider) | **Xác minh danh tính** user, xem client **đang xin quyền gì**, và khi **user cho phép** thì **tạo authorization token** ghi rõ các quyền đó, rồi **giao cho client** |
| **Resource Server** | **Google** (nơi chứa identity, mail…) | Nơi chứa tài nguyên. User truy cập nó **thông qua client** |

> 🔑 **Vì sao gọi user là "Resource Owner"?** Vì mọi tài nguyên (identity, mail, ảnh…) **đều thuộc về user**. Chỉ là **client muốn truy cập chúng thay mặt user**, nên **client cần được authorize**.

---

## 3. Bản chất của **OAuth2 Grant**

> **Resource Owner** dùng **User Agent** để **gián tiếp** truy cập **tài nguyên của chính mình** thông qua **Client**. Nhưng **Resource Server không biết Client này**, nên client trước hết phải **được authorize bởi Authorization Server**.
>
> → Quá trình đó chính là **OAuth2 Grant** (cấp quyền / cấp token).

Các bài tiếp theo sẽ xem **hai cách cấp OAuth2 token** khác nhau.

---

> **📝 Bổ sung, ngoài bài giảng: chi tiết kỹ thuật của luồng Authorization Code**
>
> Luồng trong ví dụ là **Authorization Code Grant** (RFC 6749 §4.1). Các request thực tế:
>
> **② Redirect tới Authorization Server** (đi qua trình duyệt, gọi là **front channel**):
> ```
> GET https://accounts.google.com/o/oauth2/v2/auth
>     ?response_type=code
>     &client_id=<ID của Stack Overflow>          ← "do Stack Overflow gửi tới"
>     &redirect_uri=https://stackoverflow.com/callback
>     &scope=openid email profile                 ← xin quyền gì
>     &state=<giá trị ngẫu nhiên>                   ← chống CSRF
>     &code_challenge=<hash của code_verifier>      ← PKCE
>     &code_challenge_method=S256
> ```
> Ngoài form đăng nhập, Google còn hiện **màn hình đồng ý (consent)**: *"Stack Overflow muốn xem email và hồ sơ của bạn. Cho phép?"*. Đây là bước **"by user's permission"** mà giảng viên nhắc tới.
>
> **④ Redirect về client:**
> ```
> https://stackoverflow.com/callback?code=4/0Ab...&state=<giá trị cũ>
> ```
>
> **⑤ Đổi code lấy token** (server Stack Overflow gọi thẳng Google, gọi là **back channel**, không qua trình duyệt):
> ```http
> POST https://oauth2.googleapis.com/token
> Content-Type: application/x-www-form-urlencoded
>
> grant_type=authorization_code&code=4/0Ab...&redirect_uri=...
> &client_id=...&client_secret=...&code_verifier=<giá trị gốc>
> ```
> → nhận về `access_token`, có thể kèm `refresh_token` và (với OIDC) `id_token`.
>
> **Vì sao không trả token ngay ở bước ④ mà phải qua code?**
> - Mọi thứ đi qua trình duyệt (URL, lịch sử, log, extension) đều **dễ lộ**. **Code** thì **ngắn hạn** (vài phút), **dùng một lần**, và **vô dụng nếu không có `client_secret` hoặc `code_verifier`** (PKCE).
> - Token thật chỉ đi qua **back channel** an toàn, server-to-server qua TLS.
>
> **Lợi ích lớn nhất:** **Stack Overflow không bao giờ thấy password Google của bạn.** Trước OAuth, nhiều ứng dụng bắt người dùng **đưa luôn password** của dịch vụ khác (password anti-pattern).

> **📝 Bổ sung, ngoài bài giảng: "Login with Google" thực chất là OIDC**
> Ví dụ này là **đăng nhập**, tức **authentication**, trong khi OAuth2 **chỉ dành cho authorization** ([bài 25](25-authorization-large-scale-oauth2-api-key.md)). Thực tế, Google dùng **OpenID Connect**:
> - scope có **`openid`**;
> - ngoài access token còn trả về **ID Token** (JWT chứa `sub`, `email`, `name`…), cho Stack Overflow biết **ai** vừa đăng nhập.
>
> Giảng viên coi "identity là một resource" để giải thích bằng OAuth2. Đó là cách hiểu **trực quan**, nhưng chuẩn chính xác là **OIDC** ([bài 16](16-authentication-vs-authorization.md)).

> **📝 Bổ sung, ngoài bài giảng: ánh xạ vào hệ thống của khóa học**
>
> | Vai trò OAuth2 | Ví dụ Stack Overflow | Hệ thống e-commerce của khóa học |
> |---|---|---|
> | Resource Owner | Bạn | Khách hàng Alice, Bob… ([bài 24](24-rbac-system-model.md)) |
> | User Agent | Trình duyệt | Trình duyệt / mobile app |
> | Client | Stack Overflow | Web application / mobile app |
> | Authorization Server | Google | **Auth service** ([bài 21](21-stateless-authentication.md)) |
> | Resource Server | Google (mail, ảnh…) | **Order, Catalog, Inventory service** |
>
> Trong hệ thống nội bộ, Client và Authorization Server **cùng một tổ chức** (first-party), nên thường **bỏ qua màn hình consent**.

---

## 💡 Ý chính

> - Ví dụ **Stack Overflow + Google**:
>   1. Bấm "Login with Google" → **redirect** tới Google.
>   2. Đăng nhập **tại Google**.
>   3. Google redirect về kèm **authorization code**.
>   4. Stack Overflow **đổi code lấy token**.
>   5. Dùng token truy cập tài nguyên của user **trong phạm vi được cho phép (scope)**.
> - **5 vai trò:**
>   - **Resource Owner**: user, chủ tài nguyên.
>   - **User Agent**: trình duyệt.
>   - **Client**: ứng dụng bên thứ ba, truy cập **thay mặt user**.
>   - **Authorization Server**: Identity Provider. Xác minh user, xem client xin quyền gì, rồi **cấp token** theo sự cho phép của user.
>   - **Resource Server**: nơi chứa tài nguyên.
> - **OAuth2 Grant:** vì **Resource Server không biết Client**, client phải **được Authorization Server authorize** trước khi truy cập tài nguyên của Resource Owner.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "fill that login form with username and password and which will go to **user**" | …which will go to **Google** | Credentials gửi cho Google Authorization Server |
| "Google will put **all the Authorization Server and** in the response" | Google will put **the authorization (code)** in the response | Câu bị nói vấp |
| "once **it Google** Authorization Server sees" | once **the Google** Authorization Server sees | Nói vấp |
| "authorizing you for **its** identity" | authorizing **access to your** identity | Sai đại từ |
| "this scope can be **widen**" | can be **widened** | Sai ngữ pháp |
| "The only thing **Resource Authorization Server** does" | The only thing the **Authorization Server** does | Thừa "Resource" |
| "a Resource Owner is using **Resource Agent**" | using the **User Agent** | Giảng viên nói nhầm thuật ngữ |
| "So **use, if** you say that this particular user is authorized" | So **if** you say… | Nói vấp |
| "I don't know if I was clear… I can repeat that again" | (giữ nguyên ý) | Giảng viên tự nhận chưa rõ và giải thích lại. File đã gộp phần giải thích vào mục 3 |
