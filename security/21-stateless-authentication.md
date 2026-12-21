# Bài 21: Stateless Authentication (Xác thực không trạng thái)

> Tiếp nối [bài 20: Stateful Authentication](20-stateful-authentication.md). Cùng ví dụ đó, nhưng **server không lưu session**. Thay vào đó, client giữ một **token tự chứa thông tin** và **có chữ ký số**.

---

## 1. Cùng ví dụ, khác ở đâu?

| | Stateful ([bài 20](20-stateful-authentication.md)) | **Stateless** |
|---|---|---|
| Gửi & kiểm tra credentials | HTML form → web app → HTTP Basic → Auth service → DB/LDAP | **Giống hệt** |
| Auth service trả về | Kết quả OK/fail, web app tự tạo **Session ID** | Auth service **tạo một TOKEN** |
| Client giữ | **Session ID** (chỉ là một chuỗi tham chiếu) | **Token** (chứa luôn thông tin user) |
| Server lưu | **Session** trong session cache | **Không lưu gì**, nên **không cần session cache** |

---

## 2. Token là gì?

**Token** là **một tập thông tin** về người dùng: **user ID, name, role**, v.v. Tập thông tin này có thể được:
- **Ký (signed)**: ai cầm token cũng **đọc được** nội dung, nhưng **nếu sửa** thì **chữ ký không còn hợp lệ**, và hệ thống phát hiện ngay.
- **Mã hóa (encrypted)**: nội dung bị **giấu**, chỉ bên có khóa mới đọc được.

Sẽ bàn chi tiết khi học về **token**. Trong bài này **giả định token được ký**.

```
  ┌────────────────────────────────────────────────────┐
  │                     TOKEN                          │
  │  ┌──────────────────────────────┐  ┌────────────┐  │
  │  │ user id : u-1001             │  │  Chữ ký số │  │
  │  │ name    : alice              │ +│ (ký bằng   │  │
  │  │ role    : CUSTOMER           │  │ PRIVATE key│  │
  │  │ expiry  : 15 phút            │  │ của Auth   │  │
  │  └──────────────────────────────┘  │ service)   │  │
  │       ai cũng đọc được             └────────────┘  │
  │       sửa 1 ký tự → chữ ký sai ❌                    │
  └────────────────────────────────────────────────────┘
```

Đây chính là **chữ ký số** ở [bài 08](08-digital-signatures.md): **thông tin + chữ ký** đi cùng nhau.
- **Auth service** ký bằng **private key**.
- **Bất kỳ ai** có **public key** tương ứng đều **xác minh** được.

---

## 3. Luồng hoạt động

### 3.1. Đăng nhập: nhận token

```
 Browser             Web Application            Auth Service          DB / LDAP
    │ POST /login        │                           │                    │
    │ (username,password)│                           │                    │
    │───────────────────►│ Authorization: Basic ...  │                    │
    │                    │──────────────────────────►│ kiểm tra password  │
    │                    │                           │───────────────────►│
    │                    │                           │◄───────────────────│
    │                    │                           │ TẠO TOKEN          │
    │                    │                           │ {id,name,role,exp} │
    │                    │      token (đã ký)        │ + ký bằng PRIVATE  │
    │                    │◄──────────────────────────│   key              │
    │ Set-Cookie: token  │                           │                    │
    │◄───────────────────│                           │                    │
```

1. Gửi và kiểm tra credentials **giống hệt** stateful.
2. **Auth service tạo token** và đưa cho **web app**.
3. Web app trả token cho trình duyệt **dưới dạng cookie**.

### 3.2. Các request sau: service **tự xác minh** token

```
 Browser            Web Application          Business Service (Order, Product...)
    │ GET /orders        │                              │
    │ Cookie: token=...  │                              │
    │───────────────────►│ lấy token từ cookie          │
    │                    │ chuyển tiếp request          │
    │                    │ Authorization: Bearer <token>│
    │                    │─────────────────────────────►│
    │                    │                              │ ① VERIFY chữ ký bằng
    │                    │                              │    PUBLIC key của Auth service
    │                    │                              │ ② chữ ký đúng → tin nội dung
    │                    │                              │ ③ cho phép theo ROLE
    │                    │◄─────────────────────────────│
    │◄───────────────────│                              │
```

1. Client gửi request, **token nằm trong cookie**.
2. Web app **lấy token** ra và chuyển tiếp request tới **business service**, đặt token trong **header `Authorization`**.
3. **Web app không tham gia vào việc xác thực**: nó chỉ **chuyển tiếp** token.
4. **Điểm mấu chốt:** **business service tự xác minh được token**:
   - Kiểm tra chữ ký bằng **public key**, tức public key ứng với **private key đã dùng để ký**.
   - Chữ ký **hợp lệ** → thông tin trong token **đúng**, và **do Auth service cấp**.
   - Service **chấp nhận** danh tính client và cho phép dùng những chức năng **mà role của client được phép**.

> **📝 Bổ sung, ngoài bài giảng:** service lấy **public key** của Auth service thường qua endpoint **JWKS** (`/.well-known/jwks.json`) rồi **cache** lại. Nhờ vậy việc xác minh **không cần gọi Auth service** cho mỗi request. Đây chính là lý do gọi là "stateless".

---

## 4. Đạt được gì? **Phi tập trung hóa** việc xác thực

```
                 Auth Service (tạo token MỘT LẦN)
                         │
                         ▼ token
                      Client
          ┌──────────┬───┴──────┬──────────┬───────────┐
          ▼          ▼          ▼          ▼           ▼
      Service 1  Service 2  Service 3   ...      Service 100
      (tự verify)(tự verify)(tự verify)        (tự verify)
            Không cần đi qua một điểm xác thực trung tâm
```

- Token được **tạo một lần** ở Auth service rồi giao cho client.
- Client dùng token đó để truy cập **bất kỳ service nào**. Kể cả khi có **hàng trăm service**, client **có thể gọi trực tiếp**.
- Mỗi service **tự xác minh độc lập**.

So với stateful: nếu cả trăm service đều **phụ thuộc vào một web app hoặc gateway** để xác thực, đó là **tập trung hoàn toàn**, và sẽ gây **vấn đề scalability**.

| Hạn chế của stateful | Stateless giải quyết thế nào |
|---|---|
| Phải có **session cache** đắt tiền | ✅ **Bỏ hẳn** session cache |
| Xác thực **tập trung** ở web app/gateway, gây quá tải | ✅ **Phi tập trung hoàn toàn**: mỗi service tự verify |
| Không gọi thẳng service được | ✅ Client gọi **trực tiếp** service nào cũng được |

---

## 5. Nhược điểm: **thu hồi (revoke) token khó**

**Tình huống:** token **bị lộ**, có người **khác** đang giữ nó. Người đó có thể **truy cập mọi service** với **toàn bộ quyền mà role** trong token cho phép. Server **không lưu gì**, nên **không có chỗ nào để "xóa"** token như xóa session.

### Cách 1: **Thời hạn token ngắn (short expiry)**

```
  Token 1 ──────┤ hết hạn        Token 2 ──────┤ hết hạn       Token 3 ...
  [  15 phút   ]                 [  15 phút   ]
                ▲ client phải lấy token mới    ▲
```

- **Thời điểm hết hạn** (expiry) **nằm ngay trong token**. Đặt nó **ngắn** để client phải **lấy token mới thường xuyên**.
- Token **không thể dùng lại** trong nhiều ngày hay khoảng thời gian dài.
- Đây là **cách lách (workaround)**, **không phải giải pháp hay**: token lộ vẫn dùng được **cho tới khi hết hạn**.

> Nếu **thu hồi token là vấn đề chính**, nên cân nhắc **stateful authentication**. Xét riêng ở khía cạnh này, stateful bắt đầu trông **hấp dẫn** hơn.

### Cách 2: **Kho lưu token đã bị thu hồi (revocation list)**

```
  Client ──token──► Web App / Gateway ──── token còn hợp lệ? ───► Business Service
                          │                                       (verify chữ ký)
                          ▼
                  ┌──────────────────┐
                  │ Cache/Registry   │   chỉ chứa các token
                  │ token đã REVOKE  │   ĐÃ BỊ THU HỒI (nhỏ)
                  └──────────────────┘
                   có trong danh sách → từ chối ❌
```

- Thêm **một cache/registry nhỏ** lưu **các token đã bị thu hồi**.
- Khi client tới **web app hoặc gateway** (điểm trung tâm), chỗ này kiểm tra token **có bị thu hồi không**:
  - **Đã revoke** → trả request về (từ chối).
  - **Hợp lệ** → mới chuyển token và request tới business service, rồi **service tự verify** token.
- Đây là cách **lách** vấn đề revoke.

> **📝 Bổ sung, ngoài bài giảng: cách 2 khác gì session cache?**
> - Session cache lưu **mọi** session đang hoạt động (rất lớn). Revocation list chỉ lưu **những token đã bị thu hồi**, thường **rất ít**. Có thể đặt TTL cho mỗi mục **bằng thời gian sống còn lại** của token, nên danh sách **tự co lại**.
> - Đổi lại, việc kiểm tra revoke lại **tập trung một phần** ở gateway. Đây là sự đánh đổi giữa phi tập trung và khả năng thu hồi.

### Kết luận của bài giảng

> Nếu **revoke token không phải vấn đề chính** của hệ thống, thì **Stateless Authentication tốt hơn nhiều**: **phi tập trung hoàn toàn** và **scale cao hơn**.

---

## 6. So sánh Stateful vs Stateless

| Tiêu chí | Stateful | Stateless |
|---|---|---|
| Client giữ | Session ID (tham chiếu) | **Token tự chứa** (id, name, role, expiry + chữ ký) |
| Server lưu | Session trong cache | **Không lưu** (tùy chọn: danh sách token bị revoke) |
| Ai xác thực request? | **Web app/gateway** (tập trung) | **Từng service tự verify** (phi tập trung) |
| Thành phần thêm | **Session cache** (đắt) | Không cần |
| Scalability | Hạn chế | **Cao** |
| Gọi thẳng service | ❌ | ✅ |
| **Revoke** | ✅ **Dễ, tức thì** | ❌ **Khó**: dùng expiry ngắn hoặc revocation list |

---

> **📝 Bổ sung, ngoài bài giảng: JWT, token stateless phổ biến nhất**
>
> **JWT (JSON Web Token)** gồm **3 phần Base64url**, nối bằng dấu chấm: `header.payload.signature`.
> ```
> eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9                                   ← header
> .eyJzdWIiOiJ1LTEwMDEiLCJuYW1lIjoiYWxpY2UiLCJyb2xlIjoiQ1VTVE9NRVIiLCJpYXQiOjE3NjYzMDAwMDAsImV4cCI6MTc2NjMwMDkwMH0   ← payload
> .<chữ ký RS256>                                                         ← signature
>
> header  = {"alg":"RS256","typ":"JWT"}
> payload = {"sub":"u-1001","name":"alice","role":"CUSTOMER",
>            "iat":1766300000,"exp":1766300900}     ← sống 15 phút
> ```
> (Header và payload Base64url ở trên được tính thật. Phần chữ ký để trống vì cần private key.)
>
> - **JWS** = token **ký** (trường hợp của bài này). **JWE** = token **mã hóa**.
> - Payload chỉ là **Base64url**, **ai cũng giải được**. Vì vậy **không** đặt password, số CCCD hay dữ liệu nhạy cảm vào JWT dạng ký.
> - **Nên dùng thuật toán bất đối xứng** (RS256, **ES256**, EdDSA): Auth service giữ private key, các service chỉ cần public key. Nếu dùng **HS256** (HMAC, khóa chung, [bài 07](07-hashing.md)), **mọi service giữ khóa đều có thể giả mạo token**.
> - Khi verify phải kiểm tra **chữ ký**, **`exp`** (hết hạn), **`iss`** (ai cấp), **`aud`** (token dành cho service nào). Cần **cố định thuật toán chấp nhận được**, và **không** tin trường `alg` trong header, để tránh tấn công `alg: none` hoặc nhầm thuật toán.
> - **Cách làm phổ biến cho vấn đề revoke:**
>   - **Access token ngắn** (5–15 phút), stateless.
>   - **Refresh token dài** (ngày/tuần), được **lưu phía server**, nên **revoke được**. Có thể **xoay vòng (rotation)** mỗi lần dùng.
>   - Khi access token hết hạn, client dùng refresh token để lấy token mới. Muốn khóa user thì revoke refresh token: tối đa sau vài phút họ mất quyền.
>   - Nếu cần thu hồi tức thì, dùng **deny-list theo `jti`** (ID của token) giống cách 2 ở trên.
> - Đây chính là cơ chế của **OAuth 2.0 / OIDC** ([bài 16](16-authentication-vs-authorization.md)).

---

## 💡 Ý chính

> - **Stateless authentication**: gửi và kiểm tra credentials **giống stateful**, nhưng **Auth service tạo token** chứa **user id, name, role, expiry…** được **ký số** (hoặc mã hóa), thay vì tạo session ID.
> - Token **ai cũng đọc được**, nhưng **sửa là chữ ký sai**. Token được gửi cho trình duyệt **trong cookie**, rồi web app chuyển tiếp nó trong **header `Authorization`** tới service.
> - **Business service tự verify** chữ ký bằng **public key** của Auth service. Web app **không tham gia** xác thực.
> - **Lợi ích:** xác thực **phi tập trung hoàn toàn**, client gọi **trực tiếp** cả trăm service, **không cần session cache**, **scale cao**.
> - **Nhược điểm:** **khó revoke** token bị lộ.
>   - Workaround 1: **expiry ngắn**, client phải lấy token mới thường xuyên.
>   - Workaround 2: **cache nhỏ chứa token đã bị revoke**, kiểm tra tại web app/gateway.
> - Nếu revoke là **vấn đề chính**, cân nhắc **stateful**. Nếu không, **stateless tốt hơn nhiều**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "the session **cash**" / "the **cash** component" / "a little **cash**" | session **cache** / **cache** component | Nghe nhầm cache → cash (3 lần) |
| "so that **web business service** will receive the token" | so that **the business service** will receive… | Thừa "web" |
| "the token is verified, the **signature are** verified" | the **signature is** verified | Sai ngữ pháp |
| "whatever access that the **rule** provides" | whatever access that the **role** provides | Nghe nhầm role → rule |
| "the expiry time of token, which **is actually comes** along with the token" | which actually **comes** along with the token | Sai ngữ pháp |
| "a much better way to **authentic it**" | a much better way to **authenticate** | Nghe nhầm |
| "**authorization** service generates a token" | **authentication** service (Auth service) | Giảng viên dùng lẫn lộn, có lúc tự nói "authorization or authentication service" |
