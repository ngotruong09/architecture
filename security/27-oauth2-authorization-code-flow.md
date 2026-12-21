# Bài 27: OAuth2 Grant Types: Authorization Code Flow

> Tiếp nối [bài 26](26-oauth2-roles-and-grant-concept.md). OAuth2 có **4 cách cấp quyền (grant)**, khóa học chỉ chọn **2** để học. Bài này đi sâu vào **Authorization Code Flow**, đúng như sơ đồ trong **RFC 6749**.

---

## 1. Bốn "flavor" của OAuth2 Grant

| # | Grant type | Khóa học học? | Dùng cho |
|---|---|---|---|
| 1 | **Authorization Code** (Auth Code Flow) | ✅ | **Internet**: dùng **identity của bên ngoài** (Google, Facebook) |
| 2 | **Resource Owner Password Credentials** (Password Flow) | ✅ | **Intranet**: microservices nội bộ. User **authorize một lần** với Authorization Server rồi **mang token** đi vào mọi service |
| 3 | Implicit | ❌ | (không học) |
| 4 | Client Credentials | ❌ | (không học) |

> Lý do chỉ học 2 cách: học hết cả 4 thì **quá nhiều**.

> **📝 Bổ sung, ngoài bài giảng: tình trạng các grant type hiện nay (quan trọng!)**
>
> | Grant type | Trạng thái hiện nay |
> |---|---|
> | **Authorization Code + PKCE** | ✅ **Khuyến nghị cho MỌI ứng dụng có người dùng**: web, SPA, mobile, cả **first-party nội bộ** |
> | **Client Credentials** | ✅ Chuẩn cho **service-to-service** (máy gọi máy, không có user) |
> | **Password (ROPC)** | ⛔ **Không còn được khuyến nghị**. **OAuth 2.0 Security BCP (RFC 9700, 01/2025)** nói **MUST NOT** dùng. **OAuth 2.1 đã loại bỏ** |
> | **Implicit** | ⛔ **Không còn được khuyến nghị**, vì token đi qua URL. OAuth 2.1 đã loại bỏ |
>
> Khóa học (quay từ vài năm trước) chọn **Password Flow** cho intranet. Bài sau sẽ học nó để hiểu ý tưởng, nhưng khi **thiết kế hệ thống mới**, nên dùng **Authorization Code + PKCE** cho người dùng và **Client Credentials** cho service-to-service.

---

## 2. Các thành phần trong Auth Code Flow

Giống hệt ví dụ ở [bài 26](26-oauth2-roles-and-grant-concept.md):

| Vai trò | Trong ví dụ |
|---|---|
| **Resource Owner** | End user (bạn) |
| **User Agent** | Trình duyệt |
| **Client** | **Stack Overflow** |
| **Authorization Server** | **Google** Authorization Server |
| **Resource Server** | Google Resource Server, nơi chứa **identity, ảnh** của bạn. Không vẽ trên sơ đồ |

---

## 3. Sơ đồ Authorization Code Flow (theo RFC 6749, Figure 3)

```
 +----------+
 | Resource |
 |  Owner   |   (bạn)
 +----------+
      ^
      |
     (B) đăng nhập + đồng ý cấp quyền
 +----|-----+          Client Identifier      +---------------+
 |          |--(A)-- & Redirection URI ------>|               |
 |  User-   |                                 | Authorization |
 |  Agent  -+--(B)-- User authenticates ----->|     Server    |
 | (Browser)|                                 |   (Google)    |
 |          |<-(C)-- Authorization Code ------|               |
 +-|----|---+                                 +---------------+
   |    |                                         ^      v
  (A)  (C)                                        |      |
   |    |                                         |      |
   ^    v                                         |      |
 +---------+                                      |      |
 |         |>---(D)-- Authorization Code ---------'      |
 |  Client |          & Redirection URI                  |
 | (Stack  |                                             |
 | Overflow|<---(E)----- Access Token -------------------'
 +---------+       (w/ Optional Refresh Token)
```

> Giảng viên lưu ý: các bước này lấy **nguyên văn từ RFC của OAuth2**. Có thời gian thì nên đọc thêm.

### Diễn giải từng bước

| Bước | Chuyện gì xảy ra |
|---|---|
| **(A)** | Resource owner dùng **trình duyệt** vào website của **client** (Stack Overflow), muốn đăng nhập bằng **Google identity**. Ở đây **identity của Google là resource** cần truy cập. Client **redirect** user agent tới **Authorization Server**. Kèm theo redirect, Authorization Server nhận được **danh sách các resource cần được cấp quyền**. |
| **(B)** | Authorization Server gửi về trình duyệt **form username/password**. Đồng thời nó cho user biết: **"Stack Overflow đang muốn truy cập các tài nguyên X, Y, Z và xin phép bạn"**. User điền form và gửi đi: username và password tới **Authorization Server**, server **xác thực**. Khi gửi username/password, **bạn đồng thời đang cấp quyền** (authorizing). |
| **(C)** | Thông tin đúng thì Authorization Server **tạo authorization code** và đưa cho user agent. Thực chất, **user agent được redirect về client**, mang theo code. |
| **(D)** | Client mang **authorization code** tới Authorization Server, dùng **cơ chế đăng nhập riêng của client** (client credentials) để truy cập. Kèm theo đó là **redirection URI**. |
| **(E)** | Authorization Server xem code và **nhớ ra** mình vừa cấp nó **vài giây trước** cho một user cụ thể. Nó trả về **access token**, cho phép client truy cập **các resource đã liệt kê** trong request. |

**Kết quả:** client được phép truy cập các tài nguyên đó **thay mặt user (resource owner)**.

### Mọi bước "chuyển tay" đều bằng **HTTP Redirect**

```
  Client ──redirect──► Authorization Server ──redirect──► Client
          (bước A)                           (bước C)
```

Việc **chuyển giao** từ client sang Authorization Server, rồi từ Authorization Server **về lại client**, đều được xử lý bằng **HTTP redirect** (mã 302) thông qua trình duyệt.

### Client và Authorization Server đã "quen nhau" từ trước

Trước khi luồng bắt đầu, giữa hai bên đã có **thỏa thuận (understanding)**:
- **Stack Overflow biết Google**.
- **Google hiểu rằng Stack Overflow được phép gửi loại request này**.

> **📝 Bổ sung, ngoài bài giảng:** "thỏa thuận" này chính là **client registration**. Stack Overflow đăng ký với Google trước, nhận về **`client_id`** và **`client_secret`**, đồng thời khai báo các **redirect URI hợp lệ**. Ở bước (E), Google kiểm tra ba điều: (1) **xác thực client** bằng client_secret, (2) **code hợp lệ**, chưa dùng, chưa hết hạn, và được cấp **cho đúng client này**, (3) **redirect URI khớp** với lúc xin code.

---

## 4. Vì sao cấp **authorization code** mà không cấp **token** ngay?

```
  Bước (C): mọi thứ đi qua TRÌNH DUYỆT (HTTP redirect)
            → bị ghi vào lịch sử/log trình duyệt
                      │
     Kẻ xấu lấy được log (sau 2 phút hay 2 ngày)
                      │
         ┌────────────┴─────────────┐
         ▼                          ▼
  Nếu là AUTHORIZATION CODE    Nếu là ACCESS TOKEN
  • sống RẤT NGẮN              • sống LÂU HƠN
  • đã hết hạn / đã dùng       • vẫn dùng được
  → "we are just fine" ✅       → bị lộ token ❌
```

- Mọi thứ ở bước (C) **đi qua user agent bằng HTTP** và **bị ghi vào log của trình duyệt**.
- Sẽ có **khoảng trễ** nào đó, 2 phút hay 2 ngày, trước khi ai đó lấy được log.
- Nếu thứ bị lộ là **authorization code**, vốn **sống rất ngắn**, thì **không sao**.
- Nếu gửi **token** theo đường này thì **token bị lộ**, nghiêm trọng hơn nhiều.
- Vì vậy client **đổi code lấy token sau đó**, qua kênh riêng (bước D, E).

> **📝 Bổ sung, ngoài bài giảng: lý do sâu hơn**
> - Giảng viên nói token "long lived". Chính xác hơn: **access token** thường **ngắn hạn** (phút đến giờ), nhưng vẫn **dài hơn rất nhiều** so với code (thường ≤ 1 phút đến 10 phút, **dùng một lần**). **Refresh token** mới thật sự sống lâu.
> - Ngay cả khi code bị lộ **chưa hết hạn**, kẻ tấn công vẫn **không đổi được lấy token**, vì bước (D) cần **`client_secret`** (chỉ server của client biết) và/hoặc **`code_verifier`** của **PKCE**.
>   - **PKCE (RFC 7636)**: client tạo chuỗi ngẫu nhiên `code_verifier`, gửi **hash** của nó (`code_challenge`) ở bước (A), rồi gửi **giá trị gốc** ở bước (D). Ai chỉ có code mà không có `code_verifier` thì vô dụng.
>   - PKCE **bắt buộc** cho SPA và mobile app, vì chúng không giữ được client_secret, và **khuyến nghị cho mọi client**.
> - Token **không bao giờ đi qua trình duyệt**: bước (D), (E) là **back channel**, tức server-to-server qua TLS.
> - Khi một code bị dùng **lần thứ hai**, Authorization Server nên **thu hồi mọi token** đã cấp từ code đó, vì đây là dấu hiệu bị tấn công.

> **📝 Bổ sung, ngoài bài giảng: đăng nhập và đồng ý là hai việc khác nhau**
> Giảng viên nói "gửi username/password là bạn đang authorizing". Thực tế thường tách **2 màn hình**:
> 1. **Đăng nhập** (authentication): nếu bạn **đã đăng nhập Google từ trước** thì **bỏ qua** luôn bước này, nhờ **session SSO** của Google ([bài 22](22-single-sign-on-stateless.md)).
> 2. **Màn hình đồng ý (consent)**: *"Stack Overflow muốn xem email, ảnh hồ sơ của bạn. [Cho phép] [Từ chối]"*. Đây mới thực sự là bước **cấp quyền**.

---

## 5. Tổng kết Auth Code Flow

| Đặc điểm | Giải thích |
|---|---|
| **Phạm vi** | Hoạt động qua **Internet**, **vượt ranh giới domain**, giữa các hệ thống **không liên quan** (Stack Overflow ↔ Google) |
| **Kết quả** | Stack Overflow được authorize để truy cập **tài nguyên của chính bạn** lưu trên Google |
| **Cơ chế chuyển giao** | **HTTP redirect** qua trình duyệt |
| **Bảo mật** | Chỉ **code ngắn hạn** đi qua trình duyệt. **Token** được đổi qua kênh riêng có **xác thực client** |
| **Password** | **Chỉ Google thấy**, client không bao giờ thấy |

---

## 💡 Ý chính

> - OAuth2 có **4 grant type**. Khóa học chọn hai cái:
>   - **Auth Code Flow**: Internet, dùng identity bên ngoài như Google, Facebook.
>   - **Password Flow**: intranet, microservices.
> - **Auth Code Flow (RFC 6749):**
>   - **(A)** Client **redirect** trình duyệt tới Authorization Server, kèm danh sách resource cần cấp quyền.
>   - **(B)** User **đăng nhập** và **đồng ý** cho client truy cập.
>   - **(C)** Authorization Server cấp **authorization code** và **redirect** về client.
>   - **(D)** Client gửi **code + redirect URI** cùng **credentials của chính nó**.
>   - **(E)** Nhận **access token** (có thể kèm refresh token).
> - Mọi bước chuyển giao đều qua **HTTP redirect**. Client và Authorization Server **đã có thỏa thuận từ trước** (client registration).
> - **Vì sao dùng code?** Thứ đi qua trình duyệt **bị ghi log**. **Code sống rất ngắn** nên lộ cũng không sao, còn **token lộ** thì nguy hiểm.
> - Hoạt động **qua Internet, vượt domain**, giữa các hệ thống không liên quan.
> - ⚠️ Ngày nay: **Auth Code + PKCE** cho mọi ứng dụng có user. **Password và Implicit grant đã bị loại** trong OAuth 2.1.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "It'll redirect User agent **two**, authorization server" | redirect the user agent **to** the authorization server | Nghe nhầm to → two |
| "what client will do is client will **hear**" | client will, **here**… | Nghe nhầm |
| "resource owner using **resource using user agent using browser X**" | resource owner, using the **user agent (browser)**… | Giảng viên nói vấp, tự sửa nhiều lần |
| "when **user authorization server** has asked user agent" | when the **authorization server** has asked the user agent | Thừa "user" |
| "once the authorization **services** that username and password are correct" | once the authorization server **sees** that… | Nghe nhầm |
| "from client to authorization server and **authorization to back** to client" | …and from the **authorization server back** to the client | Nói vấp |
| "everything is getting **past** here" | getting **passed** here | Nghe nhầm |
| "it'll also provide a **redirection you write**" | a **redirection URI** | Nghe nhầm URI → "you write" |
| "respond back to client **within** access token" | respond back to the client **with an** access token | Nghe nhầm |
| "In this case **it'll** Stack Overflow and Google" | In this case **it is** Stack Overflow and Google | Nghe nhầm |
| "And within because there are so many services" | (câu bị cắt) Ý: within the intranet, vì có rất nhiều service | Câu không trọn |
| "if we send the token, which is **long lived**" | (giữ nguyên) | Xem bổ sung mục 4: access token thường ngắn hạn, chỉ "dài" so với code |
