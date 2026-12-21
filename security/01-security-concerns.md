# 01. Các mối quan tâm bảo mật trong hệ thống (Security Concerns)

> Trước khi học **cách** bảo mật hệ thống, ta cần biết hệ thống có **những mối lo bảo mật nào**. Bài giảng dùng **hệ thống E-commerce tham chiếu** (Catalog, Order, Inventory, User Auth service...) để xác định **các khu vực cần thiết kế bảo mật**. Thứ tự liệt kê không theo mức độ ưu tiên.

---

## 1. Bức tranh tổng thể

```
                            INTERNET / MẠNG
   ┌────────┐   ②③ "Bạn là ai?" / "Tôi có     ┌─────────────────────── HỆ THỐNG E-COMMERCE ──────────────────────┐
   │ CLIENT │      đúng hệ thống không?"     │                                                                  │
   │        │◄──────────────────────────────►│  ①  Kiểm soát truy cập (chỉ user hợp lệ)                         │
   │ 🔑 ⑪   │   ④ dữ liệu MÃ HÓA             │  ⑤  Authorization cho client                                     │
   │ token  │      (chống Man-in-the-Middle) │                                                                  │
   └────────┘          👤 MITM ✗             │   ┌──────────┐  ⑥ ✗ không được gọi  ┌──────────┐                 │
       │                                     │   │ Catalog  │ ─────────────────────►│  Order   │                 │
       │  ⑫ Single Sign-On                   │   │ Service  │                       │ Service  │                 │
       │     (đăng nhập 1 lần)               │   └──────────┘                       └──────────┘                 │
       │                                     │        │ ⑧ ✗                                                      │
       │                                     │        ▼                                                          │
       │                                     │   ┌──────────┐ ⑩ password  ┌─────────────────┐                    │
       │                                     │   │User Auth │────────────►│ User Auth DB    │ ⑦ dữ liệu lưu trữ  │
       │                                     │   │ Service  │  lưu ở đâu? │ (dữ liệu at rest)│   phải bảo vệ      │
       │                                     │   └──────────┘             └─────────────────┘                    │
       │                                     │                                                                  │
       │                                     │  ⑨ Privacy: không lộ dữ liệu nhạy cảm qua LOG / REPORT / UI       │
       │                                     │  ⑬ Lỗ hổng phổ biến: SQL Injection, XSS, CSRF...                  │
       │                                     └──────────────────────────────────────────────────────────────────┘
```

---

## 2. Chi tiết từng mối quan tâm

### ① Kiểm soát truy cập vào hệ thống (Access Control)
- **Không phải ai cũng được** truy cập hệ thống.
- Chỉ **những user là đối tượng sử dụng dự kiến** mới được cấp quyền truy cập.
- 👉 Truy cập phải là **riêng tư / hạn chế (private / restricted)**.

### ② Định danh client (Client Identity)
- Muốn hạn chế truy cập thì **trước hết phải nhận diện được client**.
- Khi kết nối, client phải **khai báo được danh tính**: "Đây là tôi."

### ③ Định danh hệ thống với client (Server Identity)
- **Ngược lại**, client cũng phải **chắc chắn mình đang kết nối tới đúng hệ thống**.
- Hệ thống phải **chứng minh danh tính một cách an toàn** cho client.
- Không để client kết nối nhầm tới **một hệ thống giả mạo** đang **đóng giả** hệ thống của ta.

```
  ② Client → Server:  "Tôi là An, đây là bằng chứng."
  ③ Server → Client:  "Tôi đúng là shop.example.com thật, đây là bằng chứng."  (không phải site giả)
       ⇒ xác thực HAI CHIỀU
```

### ④ Bảo mật dữ liệu trên đường truyền (Data in Transit)
- Client và server **trao đổi dữ liệu**, và dữ liệu đó **nhiều khi là bí mật**.
- Phải đảm bảo **bất kỳ ai trên Internet**, hoặc **bất kỳ ai có quyền truy cập vào đường mạng** giữa client và hệ thống:
  - **không truy cập được** dữ liệu,
  - và **kể cả nếu truy cập được** thì cũng **không hiểu được** dữ liệu đó.
- 👉 Dữ liệu phải được **mã hóa (encrypted)**.
- Đây là chống tấn công **Man-in-the-Middle (MITM)**: kẻ đứng giữa **không được đọc hoặc diễn giải** dữ liệu của ta.

```
  Client ──── "a8F#k2!x9@..." (đã mã hóa) ────► Server
                     ▲
                 👤 MITM: chặn được gói tin nhưng KHÔNG hiểu nội dung
```

### ⑤ Phân quyền cho client (Client Authorization)
- Sau khi cho client vào hệ thống, phải đảm bảo client **chỉ làm những hoạt động** và **chỉ truy cập những service** **được phép**.
- 👉 Cần **authorization** cho từng **hoạt động** và từng **tài nguyên**.

### ⑥ Phân quyền giữa các service (Service-to-Service Authorization)
- **Không phải client nào** cũng truy cập được mọi service. Tương tự, **không phải service nào** cũng được truy cập **mọi service khác**.
- Ví dụ: **Catalog Service** **không có use case nào** cần gọi **Order Service**.
- Nếu Catalog gọi Order, điều đó chỉ xảy ra khi **host chứa Catalog Service đã bị xâm nhập (compromised)** và đang cố truy cập host chứa Order Service.
- 👉 Hệ thống phải **phát hiện và chặn** mọi truy cập service **không hợp lệ** như vậy.

### ⑦ Bảo mật dữ liệu lưu trữ (Data at Rest)
- Không chỉ dữ liệu **đang di chuyển trên mạng** (trong hoặc ngoài hệ thống), mà dữ liệu **đang nằm trong hệ thống** cũng phải được bảo vệ:
  - **Database**,
  - **File storage**.

### ⑧ Kiểm soát ai được truy cập dữ liệu nào (Data Access Control)
- Dữ liệu chỉ được truy cập bởi **client hợp lệ** hoặc **service hợp lệ**.
- Ví dụ:
  - Dữ liệu của **User Auth Service** **không được** để Catalog Service truy cập. **Chỉ User Auth Service** mới được truy cập **User Auth Database**.
  - **Không client nào** được truy cập **dữ liệu phân quyền của client khác**.

| Truy cập | Hợp lệ? |
|----------|---------|
| User Auth Service → User Auth DB | ✅ |
| Catalog Service → User Auth DB | ❌ |
| Client A → dữ liệu authorization của Client B | ❌ |

### ⑨ Quyền riêng tư dữ liệu (Data Privacy)
- Client có thể lưu **nhiều dữ liệu riêng tư** trên hệ thống.
- Khi phát triển hoặc thiết kế, phải cẩn thận **không làm rò rỉ** dữ liệu đó qua:

| Kênh rò rỉ | Ví dụ |
|------------|-------|
| 📄 **Log** hệ thống sinh ra | Log in nguyên request có password |
| 📊 **Report** hệ thống sinh ra | Báo cáo xuất đầy đủ số thẻ |
| 🖥️ **Giao diện người dùng (UI)** | Hiển thị đầy đủ thông tin nhạy cảm không cần thiết |

- **Dữ liệu nhạy cảm** gồm:
  - **thông tin đăng nhập (credentials)** của user,
  - **dữ liệu sức khỏe**,
  - **dữ liệu tài chính**...
- 👉 Hệ thống phải **xây dựng sẵn cơ chế kiểm tra** để **chống rò rỉ** những dữ liệu này.

### ⑩ Lưu trữ credentials của service (Secrets Storage)
- Ví dụ: User Auth Service truy cập User Auth DB thì **cần password**.
- Câu hỏi: **password đó lưu ở đâu? Loại lưu trữ nào?**
- 👉 Phải quan tâm cách **lưu credentials** của **user** và **service**.

### ⑪ Lưu trữ token phía client (Client-side Token Storage)
- Client được hệ thống **xác thực**, rồi hệ thống **cấp token** cho client.
- Câu hỏi: client **lưu token đó an toàn** như thế nào?
- 👉 Phải quan tâm cả việc **lưu token phía client**.

### ⑫ Single Sign-On (SSO): đăng nhập một lần
- Hệ thống **phân tán** thì client có thể cần truy cập **nhiều service hoặc nhiều phần** khác nhau.
- Khi chuyển giữa các phần, client **không nên phải xác thực lại liên tục**, nếu không sẽ thành **vấn đề về trải nghiệm (usability)**.
- 👉 Cần cung cấp **Single Sign-On** theo cách **vừa tiện lợi vừa an toàn**.

### ⑬ Các lỗ hổng bảo mật phổ biến (Common Vulnerabilities)
- Có những lỗ hổng **đã được biết đến**, **được tài liệu hóa đầy đủ**, và **có giải pháp đã được tài liệu hóa**.
- **Architect phải nắm** tất cả các lỗ hổng này, và khi **kiến trúc, thiết kế, phát triển** hệ thống phải **phòng chống** chúng.

---

## 3. Bảng tổng hợp và giải pháp sẽ học

| # | Mối quan tâm | Câu hỏi then chốt | Hướng giải pháp (dự kiến các bài sau) |
|---|--------------|-------------------|----------------------------------------|
| ① | Kiểm soát truy cập | Ai được vào? | Authentication, firewall |
| ② | Định danh client | Client là ai? | Credentials, Identity Management |
| ③ | Định danh server | Có đúng hệ thống thật không? | **Digital certificate**, HTTPS/TLS |
| ④ | Dữ liệu truyền đi | MITM có đọc được không? | **Mã hóa**, HTTPS/TLS |
| ⑤ | Phân quyền client | Client được làm gì? | **RBAC**, **OAuth 2.0**, **JWT** |
| ⑥ | Phân quyền service | Service nào được gọi service nào? | Service identity, mTLS, token |
| ⑦ | Dữ liệu lưu trữ | DB/file có được bảo vệ? | Mã hóa at rest |
| ⑧ | Truy cập dữ liệu | Ai được đọc DB nào? | Phân quyền DB, cô lập dữ liệu |
| ⑨ | Privacy | Có lộ qua log/report/UI không? | Masking, kiểm tra rò rỉ |
| ⑩ | Credentials của service | Password DB lưu ở đâu? | Lưu trữ an toàn (secret store) |
| ⑪ | Token phía client | Client giữ token ra sao? | Lưu trữ token an toàn |
| ⑫ | SSO | Đăng nhập lại liên tục? | **Single Sign-On** |
| ⑬ | Lỗ hổng phổ biến | Có bị khai thác không? | Phòng chống **SQL Injection, XSS, CSRF** |

> Còn **nhiều mối quan tâm khác** nữa, nhưng danh sách này **đủ để hình dung** các loại vấn đề bảo mật. Các bài tiếp theo sẽ học **cách giải quyết** chúng.

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Phân loại theo trạng thái dữ liệu:** **Data in Transit** (④) và **Data at Rest** (⑦). Thường thêm **Data in Use** (dữ liệu đang được xử lý trong bộ nhớ), liên quan đến confidential computing.
> - **Principle of Least Privilege** (đặc quyền tối thiểu): ⑤, ⑥, ⑧ đều là ứng dụng của nguyên tắc này. Mỗi user hoặc service **chỉ có đúng quyền tối thiểu** cần thiết. Ví dụ Catalog → Order bị chặn: nếu Catalog bị xâm nhập thì **thiệt hại bị khoanh vùng** (giảm "blast radius" và **lateral movement**).
> - **⑨ Privacy trong thực tế:**
>   - **Mask hoặc redact** dữ liệu trong log, ví dụ `card: ****-****-****-1234`.
>   - **Không log** password, token, OTP.
>   - Khung pháp lý tiêu biểu: **GDPR** (EU). Ở **Việt Nam** có **Nghị định 13/2023/NĐ-CP** về bảo vệ dữ liệu cá nhân. **PCI DSS** áp dụng cho dữ liệu thẻ thanh toán. **HIPAA** (Mỹ) áp dụng cho dữ liệu y tế.
> - **⑩ Secret Management:** **không hard-code** password trong code hay file cấu hình commit lên Git. Dùng **HashiCorp Vault**, **AWS Secrets Manager**, **Azure Key Vault**, **Kubernetes Secrets** (kèm mã hóa), có **rotation** (xoay vòng định kỳ).
> - **⑪ Lưu token trên trình duyệt:**
>   - `localStorage` dễ bị đánh cắp nếu trang dính **XSS**.
>   - **Cookie `HttpOnly` + `Secure` + `SameSite`** an toàn hơn trước XSS, nhưng phải chống **CSRF**.
>   - Đây là đánh đổi kinh điển, sẽ liên quan tới phần vulnerabilities.
> - **⑫ SSO:** các chuẩn phổ biến là **OpenID Connect** (xây trên OAuth 2.0) và **SAML 2.0**. Ví dụ nhà cung cấp: Keycloak, Okta, Microsoft Entra ID (Azure AD).

---

## 💡 Ý chính

> Các mối quan tâm bảo mật chính của một hệ thống, lấy ví dụ e-commerce:
> - **Truy cập và định danh:** chỉ user hợp lệ mới được vào (①). Client chứng minh **mình là ai** (②). Server chứng minh **mình là thật**, không phải hệ thống giả (③).
> - **Dữ liệu truyền đi:** **mã hóa** để kẻ **Man-in-the-Middle** không đọc hay hiểu được (④).
> - **Phân quyền:** client chỉ làm đúng việc được phép (⑤). Service chỉ gọi đúng service được phép, ví dụ Catalog không được gọi Order (⑥).
> - **Dữ liệu lưu trữ:** bảo vệ DB và file (⑦). Chỉ service hoặc client hợp lệ được truy cập (⑧). **Không rò rỉ dữ liệu nhạy cảm** qua log, report, UI (⑨).
> - **Credentials và token:** lưu **password của service** an toàn (⑩). Client lưu **token** an toàn (⑪).
> - **SSO:** đăng nhập một lần, vừa tiện vừa an toàn (⑫).
> - **Lỗ hổng phổ biến:** architect phải nắm và phòng chống (⑬).

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "In order to **provided** restricted access" | to **provide** | Lỗi chia động từ |
| "So **let's have data and user auth service** should not be accessed by catalog service" | So **let's say data in user auth service** should not be accessed by catalog service | Lỗi nhận dạng ("let's say" thành "let's have", "in" thành "and") |
| "clients get authenticated by our system and **again** provides a token" | ...and **it then** provides a token | Ý: hệ thống **sau đó** cấp token cho client |
| "we need to worry about those **token grants**" | ...about **token storage** | Ngữ cảnh đang nói về **lưu trữ token** phía client |
| "those kind of access **safeguard** should be there" | access **safeguards** | Số nhiều |
| "we are not writing any sensitive data **over that**" | ...sensitive data **in them** (log, report, UI) | Lỗi diễn đạt |
| "When client **access**" | When clients **access** | Chia động từ |
