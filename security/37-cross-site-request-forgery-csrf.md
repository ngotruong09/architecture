# Bài 37: Cross-Site Request Forgery (CSRF)

> Lỗ hổng thứ ba trong phần **Common Vulnerabilities**, sau [SQL Injection](35-sql-injection.md) và [XSS](36-cross-site-scripting-xss.md). **CSRF (Cross-Site Request Forgery)**: một website độc hại **lừa trình duyệt của nạn nhân** gửi request tới một website **mà nạn nhân đang đăng nhập**. Trình duyệt **tự động gửi kèm cookie đăng nhập**, nên server tưởng đó là **request thật của user**.
>
> (Giảng viên gọi nhầm là "Cross Site **Resource** Forgery". Tên đúng là **Request** Forgery, cùng lỗi đã gặp ở [bài 01](01-security-concerns.md).)

---

## 1. Kịch bản tấn công

### Bước 1: User đăng nhập vào ngân hàng

```
  User ──username + password──► bank.com
  User ◄──Set-Cookie: login_token=abc123; HttpOnly──── bank.com
```

- User đăng nhập **`bank.com`** bằng **username và password**.
- Ngân hàng trả về **cookie chứa login token**, để lần sau user **không phải nhập lại credentials** mà được xác thực bằng **token** ([bài 20](20-stateful-authentication.md)–[21](21-stateless-authentication.md)).

### Bước 2: User vô tình vào trang độc hại

User truy cập **`attacker.com`** mà **không biết** đó là trang độc hại. Trang này trả về một **trang HTML độc hại**, trong đó có **một ảnh** mà **địa chỉ (src)** trỏ tới **API chuyển tiền** của `bank.com`, chuyển **về tài khoản kẻ tấn công**, kèm **số tiền**:

```html
<!-- Trang của attacker.com -->
<h1>Bạn đã trúng thưởng! 🎁</h1>
<img src="https://bank.com/api/transfer?to=ATTACKER_ACCOUNT&amount=10000">
```

### Bước 3: Trình duyệt gửi request tới bank.com, kèm cookie

```
                ┌───────────────── TRÌNH DUYỆT CỦA USER ──────────────────┐
                │                                                         │
                │   Tab: attacker.com                                     │
                │   <img src="https://bank.com/api/transfer?to=...">      │
                │            │                                            │
                │            │  trình duyệt tự gửi request tới bank.com   │
                │            │  + TỰ ĐỘNG ĐÍNH KÈM mọi cookie của bank.com │
                │            ▼                                            │
                │   GET https://bank.com/api/transfer?to=ATTACKER&amount=10000
                │   Cookie: login_token=abc123   ◄── cookie thật của user │
                └────────────┬────────────────────────────────────────────┘
                             ▼
                        bank.com: "có login token hợp lệ → đúng là user"
                             → THỰC HIỆN CHUYỂN TIỀN 💸
```

1. User **bấm vào ảnh** và bị đưa tới **website ngân hàng**, chạy **API chuyển tiền** do kẻ tấn công soạn sẵn.
2. Để API chạy được, user **phải đăng nhập**: bằng **username/password**, **hoặc bằng token**.
3. Vì request đi tới **`bank.com`**, **mọi cookie thuộc `bank.com`** đều **được gửi kèm**, trong đó có **login token** đã nhận từ lần tương tác đầu.
4. User **được xác thực**, API chạy, và **tiền bị chuyển** dù user **không hề muốn**.

> **Bản chất của CSRF:** user **bị ép** truy cập website `bank.com` **thông qua `attacker.com`** mà **không hay biết**, dẫn tới một giao dịch ngoài ý muốn.

---

## 2. Cách phòng chống: **CSRF Token**

### 2.1. Server cấp thêm một cookie CSRF token, **không** `HttpOnly`

`bank.com` gửi thêm một **CSRF token** trong response. Có nhiều cách, nhưng ở đây dùng **cookie**, giống cách login token được gửi:

```http
Set-Cookie: login_token=abc123;      HttpOnly; Secure     ← JavaScript KHÔNG đọc được
Set-Cookie: XSRF-TOKEN=k9f2x7q1;              Secure     ← JavaScript (của bank.com) ĐỌC ĐƯỢC
```

| | Login token cookie | CSRF token cookie |
|---|---|---|
| `HttpOnly` | ✅ **Có**, JavaScript không đọc được | ❌ **Không**, JavaScript **đọc được** |
| Ai đọc được bằng JavaScript? | Không ai | Chỉ **JavaScript thuộc domain `bank.com`** |

- Bất kỳ trang nào **tải từ domain `bank.com`** đều chạy được JavaScript để **đọc cookie CSRF token**, nhưng **không** đọc được **login cookie** (HttpOnly).

### 2.2. Request thật: JavaScript đọc cookie rồi **gửi lại trong header**

Với mọi request sau đó, ngân hàng **yêu cầu** trang gửi request chuyển tiền (trang thật của `bank.com`) phải:
1. **Dùng JavaScript đọc** CSRF token **từ cookie**.
2. **Gửi kèm** nó trong **một header riêng**, ví dụ **`X-XSRF-TOKEN`**. Tên header **khác nhau tùy web framework**.

```javascript
// Chạy trên trang https://bank.com (cùng domain → đọc được cookie XSRF-TOKEN)
const csrf = document.cookie.match(/XSRF-TOKEN=([^;]+)/)[1];

fetch("https://bank.com/api/transfer", {
  method: "POST",
  headers: { "X-XSRF-TOKEN": csrf, "Content-Type": "application/json" },
  body: JSON.stringify({ to: "FRIEND", amount: 100 })
});
```

→ Request **có kèm header này** chứng tỏ nó **thật sự xuất phát từ trang `bank.com`**, nên **được cho phép**.

### 2.3. Request từ attacker.com: **không có header**, bị từ chối

```
  TRANG THẬT bank.com                              TRANG GIẢ attacker.com
  ───────────────────                              ──────────────────────
  JS đọc được cookie XSRF-TOKEN ✅                  JS KHÔNG đọc được cookie của bank.com ❌
  (cùng domain bank.com)                           (khác domain: Same-Origin Policy)
            │                                                │
            ▼                                                ▼
  Cookie: login_token=…; XSRF-TOKEN=k9f2x7q1       Cookie: login_token=…; XSRF-TOKEN=k9f2x7q1
  X-XSRF-TOKEN: k9f2x7q1   ◄── có header           (KHÔNG có header X-XSRF-TOKEN)
            │                                                │
            ▼                                                ▼
  Server: header khớp cookie → ✅ CHO PHÉP           Server: thiếu header → ❌ TỪ CHỐI
```

- Trang của `attacker.com` **vẫn hướng được** user tới `bank.com`.
- Nhưng nó **không thể đọc** CSRF token trong **cookie của domain `bank.com`**, vì domain của trang là **`attacker.com`**. Cookie của `bank.com` **không truy cập được** từ đó.
- Dù user **bấm vào ảnh**, request chỉ mang theo cookie, **không có header CSRF token**. Request **không được thực thi**.

### 2.4. "Nhưng cookie CSRF vẫn tự động đi theo request mà?"

**Đúng.** Cookie CSRF token **đi theo request y như** login cookie, **không có gì khác**. Nhưng:
- **Server không tìm CSRF token trong cookie.**
- **Server chỉ tìm CSRF token trong request header.**

Điểm khác biệt là: với request **thật**, CSRF token phải được **lấy ra từ cookie bằng JavaScript** rồi đặt vào header, và **chỉ trang của website thật** mới làm được việc đó.

> 🎯 **Tóm lại:** ta thêm một lớp kiểm tra. Request phải **chứng minh khả năng đọc thông tin từ cookie**, mà **chỉ trang và script tải từ `bank.com`** mới làm được.

---

> **📝 Bổ sung, ngoài bài giảng: chính xác hóa kịch bản**
> - **Không cần "bấm vào ảnh".** Thẻ `<img src="...">` khiến trình duyệt **tự gửi GET ngay khi tải trang**. Nạn nhân chỉ cần **mở trang** là đủ.
> - Bài học từ đây: **không bao giờ dùng GET để thay đổi dữ liệu** (chuyển tiền, xóa, cập nhật). GET phải **an toàn (safe)** theo chuẩn HTTP.
> - Ngân hàng thật dùng **POST**, nên kẻ tấn công dùng **form tự submit**:
>   ```html
>   <form action="https://bank.com/api/transfer" method="POST" id="f">
>     <input type="hidden" name="to" value="ATTACKER_ACCOUNT">
>     <input type="hidden" name="amount" value="10000">
>   </form>
>   <script>document.getElementById("f").submit();</script>
>   ```
>   CSRF token vẫn chặn được cách này, vì form HTML **không thể đặt header tùy ý**.

> **📝 Bổ sung, ngoài bài giảng: tên kỹ thuật và các biện pháp khác**
>
> Cách trong bài là mẫu **Double-Submit Cookie** (token vừa nằm trong cookie vừa được gửi lại trong header). Đây chính là cách **Spring Security** (`CookieCsrfTokenRepository.withHttpOnlyFalse()`) kết hợp với **Angular** (đọc cookie `XSRF-TOKEN`, gửi header `X-XSRF-TOKEN`) làm sẵn.
>
> | Biện pháp | Cách hoạt động | Ghi chú |
> |---|---|---|
> | **SameSite cookie** | `Set-Cookie: login_token=...; SameSite=Lax` (hoặc `Strict`). Trình duyệt **không gửi cookie** trong request **khởi tạo từ site khác** | **Tuyến phòng thủ đầu tiên**. Chrome mặc định `Lax`. Với `Lax`, cả `<img>` lẫn form POST từ attacker.com đều **không mang cookie** ([bài 32](32-client-side-token-storage.md)) |
> | **Synchronizer Token** | Server sinh token ngẫu nhiên **lưu trong session**, nhúng vào form (`<input type="hidden" name="_csrf">`), so khớp khi nhận | Mạnh nhất cho ứng dụng **stateful** ([bài 20](20-stateful-authentication.md)) |
> | **Double-Submit Cookie** (bài giảng) | Token trong cookie + header, server so khớp hai giá trị | Hợp với **stateless**. Nên dùng **token có ký (HMAC)** gắn với session, cookie có tiền tố **`__Host-`**, để chống kẻ tấn công **ghi đè cookie từ subdomain** |
> | **Kiểm tra `Origin` / `Referer`** | Từ chối request thay đổi dữ liệu nếu `Origin` không phải `https://bank.com` | Đơn giản, hiệu quả, nên làm thêm |
> | **Fetch Metadata** | Trình duyệt gửi `Sec-Fetch-Site: cross-site`, server chặn | Hỗ trợ trên trình duyệt hiện đại |
> | **Xác thực lại cho thao tác nhạy cảm** | **OTP / Smart OTP / sinh trắc** khi chuyển tiền | Ngân hàng thật luôn làm. Kể cả CSRF thành công cũng **không qua được bước này** |
>
> **Ai không bị CSRF?** API dùng **Bearer token trong header `Authorization`** ([bài 22](22-single-sign-on-stateless.md)) **không bị CSRF**, vì trình duyệt **không tự đính kèm** header này. Đổi lại, token phải nằm ở chỗ JavaScript đọc được, nên **dễ bị XSS**. Đây là **sự đánh đổi** đã bàn ở [bài 32](32-client-side-token-storage.md).

> **📝 Bổ sung, ngoài bài giảng: XSS phá vỡ mọi biện pháp chống CSRF**
> Nếu website **dính XSS** ([bài 36](36-cross-site-scripting-xss.md)), script độc hại **chạy trong domain `bank.com`**. Nó **đọc được** cookie `XSRF-TOKEN` và gửi request kèm header hợp lệ. Vì vậy **chống XSS là điều kiện tiên quyết**. CSRF token chỉ chống được tấn công **từ site khác**.

---

## 3. So sánh 3 lỗ hổng phổ biến

| | SQL Injection ([35](35-sql-injection.md)) | XSS ([36](36-cross-site-scripting-xss.md)) | CSRF (bài này) |
|---|---|---|---|
| Kẻ tấn công lợi dụng | Server **ghép đầu vào vào câu SQL** | Server **hiển thị đầu vào như HTML/JS** | Trình duyệt **tự gửi cookie** |
| Mã độc chạy ở đâu | **Database** | **Trình duyệt nạn nhân** (trong domain của site) | Không chạy mã trên site. Chỉ **mượn danh** user |
| Phòng chống chính | **Prepared statement** | **Validate input + output encoding**, CSP, HttpOnly | **CSRF token**, SameSite, kiểm tra Origin |

---

## 💡 Ý chính

> - **CSRF:**
>   - User đã đăng nhập `bank.com`, login token nằm trong **cookie**.
>   - User vào **`attacker.com`**. Trang này chứa ảnh/link trỏ tới **API chuyển tiền** của `bank.com`.
>   - Trình duyệt gửi request tới `bank.com` và **tự động đính kèm mọi cookie của `bank.com`**, kể cả **login token**.
>   - Server tưởng là user thật, nên **tiền bị chuyển** ngoài ý muốn.
> - **Phòng chống bằng CSRF token:**
>   - `bank.com` cấp thêm cookie **CSRF token**, **không `HttpOnly`**. Login cookie thì **`HttpOnly`**.
>   - Trang **thật** của `bank.com` dùng **JavaScript đọc** token từ cookie, rồi gửi lại trong **header** (vd: `X-XSRF-TOKEN`).
>   - **Server chỉ kiểm tra token trong header**, không kiểm tra trong cookie.
>   - `attacker.com` **không đọc được** cookie của `bank.com` (khác domain), nên request **thiếu header** và **bị từ chối**.
> - **Bổ sung:** không dùng **GET** để thay đổi dữ liệu. **SameSite cookie** là tuyến đầu. Kiểm tra **Origin**. **OTP** cho giao dịch nhạy cảm. **XSS phá vỡ CSRF token**, nên phải chống XSS trước.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "Cross Site **Resource** Forgery" (2 lần) | Cross-Site **Request** Forgery | **Giảng viên nói sai tên**, giống lỗi ở bài 01 |
| "a website for a bank **or** bank.com" | a website for a bank, **say** bank.com | Nghe nhầm |
| "user can **log in** using the token itself" | user can **be authenticated** using the token | Dùng từ chưa chính xác |
| "**it's** location", "**it's** bank's website", "in **it's** response/request" | **its** | Sai chính tả (nhiều lần) |
| "attacker is now the user is going to the bank's website" | **the user** is now going to the bank's website | Nói vấp |
| "can access this cookie, with a CSRF token, **but cannot access this cookie**" | can access the CSRF token cookie, but cannot access **the login cookie** (HttpOnly) | Đại từ mơ hồ |
| "**than** that page will be able to extract" | **then** that page… | Sai chính tả |
| "called **XXSRF token**" | called **`X-XSRF-TOKEN`** | Tên header (Angular/Spring) |
| "the user will be able to direct, **I'm sorry**. The script, this response will be able to direct user" | The response (page) will be able to direct the user to the bank's website | Giảng viên tự sửa |
| "**does cookie will any way go** with the request?" | **won't the cookie go** with the request **anyway**? | Sai ngữ pháp |
| "the server is not looking for **CRF**" | **CSRF** token | Nói vấp |
| "and that will **enter into** this transfer" | and that **resulted in** this transfer | Dùng từ sai |
| "**If a user clicks** on that image" | (giữ nguyên) | Thực tế `<img>` tự gửi request khi tải trang, **không cần bấm** (xem bổ sung) |
