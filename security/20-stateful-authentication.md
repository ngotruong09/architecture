# Bài 20: Stateful Authentication (Xác thực có trạng thái)

> Chủ đề ① trong lộ trình Authentication ([bài 17](17-authentication-topics-overview.md)): có **hai cách** xác thực là **stateful** và **stateless**. Bài này nói về **stateful**: server **lưu lại trạng thái đăng nhập (session)** của từng người dùng.

---

## 1. Ví dụ: luồng đăng nhập stateful

Ngữ cảnh: một **client** dùng **trình duyệt** để đăng nhập vào hệ thống e-commerce.

```
 Browser               Web Application              Auth Service           DB / LDAP
    │                        │                           │                     │
 ①  │ POST /login            │                           │                     │
    │ (HTML form:            │                           │                     │
    │  username, password)   │                           │                     │
    │───────────────────────►│                           │                     │
    │                        │ ② HTTP + header           │                     │
    │                        │ Authorization: Basic ...  │                     │
    │                        │──────────────────────────►│ ③ lấy thông tin user │
    │                        │                           │────────────────────►│
    │                        │                           │◄────────────────────│
    │                        │                           │ ④ so khớp password, │
    │                        │                           │    xác định role    │
    │                        │◄──────────────────────────│                     │
    │                        │  ⑤ kết quả: OK / thất bại  │                     │
    │                        │                           │                     │
    │                        │ ⑥ nếu OK: tạo SESSION ID   │                     │
    │                        │   và lưu session object   │                     │
    │ ⑦ Set-Cookie:          │                           │                     │
    │   SESSIONID=abc123     │                           │                     │
    │◄───────────────────────│                           │                     │
```

**Từng bước:**

| Bước | Diễn giải |
|---|---|
| ① | Web app hiện **form đăng nhập**. Người dùng nhập username/password, gửi bằng **HTTP POST**. Đây là cách **HTML Form** ở [bài 18](18-credential-transfer-methods.md). |
| ② | Web app cần **kiểm tra** credentials nên chuyển tiếp chúng tới **Auth service** qua **HTTP**, đặt trong **header `Authorization`**. Đây là **HTTP Basic**, dùng cho truy cập bằng chương trình ([bài 18](18-credential-transfer-methods.md)). |
| ③ | Auth service lấy **thông tin xác thực/phân quyền** của user từ **database hoặc LDAP**, tức nơi lưu credentials ([bài 19](19-server-side-credential-storage.md)). |
| ④ | So khớp **password** và xác định **role** của user. |
| ⑤ | Gửi **kết quả** xác thực về web app. |
| ⑥ | **Thất bại**: web app trả lời "access forbidden". **Thành công**: web app **tạo một Session ID**. |
| ⑦ | Web app trả Session ID cho trình duyệt, đặt trong **cookie**. Từ đó, **mỗi request sau** trình duyệt sẽ **tự động** gửi kèm cookie này. |

> **📝 Bổ sung, ngoài bài giảng**
> - **Sai credentials** thì nên trả **401** hoặc **hiện lại form đăng nhập kèm thông báo lỗi**, không phải 403 (xem [bài 18](18-credential-transfer-methods.md), mục 3.4).
> - Thông báo lỗi nên **chung chung** ("Sai username hoặc password"), **không** nói rõ "username không tồn tại", để tránh lộ thông tin tài khoản (**user enumeration**).
> - Cookie chứa session ID cần các thuộc tính **`HttpOnly`** (JavaScript không đọc được, chống đánh cắp qua XSS), **`Secure`** (chỉ gửi qua HTTPS), **`SameSite`** (giảm CSRF). Phải **tạo session ID mới sau khi đăng nhập** để chống **session fixation**. Session ID phải **ngẫu nhiên, đủ dài** (≥128 bit entropy). Chi tiết hơn ở chủ đề ⑤ (lưu token phía client).

---

## 2. Vấn đề: session nằm trong bộ nhớ web app

Mỗi người dùng đăng nhập sẽ tạo **một session trong bộ nhớ (memory)** của web app.

```
  Web App instance 1             Web App instance 2
 ┌───────────────────┐          ┌───────────────────┐
 │ session alice     │          │ session carol     │
 │ session bob       │          │ session dave      │
 │ session ...       │          │ session ...       │
 │ ▓▓▓▓▓▓▓▓▓▓▓▓ RAM! │          │                   │
 └───────────────────┘          └───────────────────┘
        ▲                                ▲
        │ alice phải luôn được route     │
        │ về đúng instance 1             │
```

Khi có **quá nhiều người dùng**:
1. **Phình bộ nhớ (memory bloating)**: web app sẽ sớm **hết RAM**, nên phải thêm instance.
2. **Bài toán định tuyến (routing)**: request của một user phải được đưa về **đúng instance đang giữ session** của họ (**sticky session**).

→ Hệ thống **không còn scale tốt**. Chúng ta đã thảo luận vấn đề này ở module Scalability: [scalability/08: Stateful replication](../scalability/08-stateful-replication-web-app.md) và [scalability/09: Stateless replication](../scalability/09-stateless-replication-web-app.md).

---

## 3. Giải pháp khi chạy ở quy mô lớn: Session Cache dùng chung

```
                    ┌──────────────────────┐
  Browser ─cookie──►│   Load Balancer      │   (không cần sticky session)
  SESSIONID=abc123  └───┬──────────┬───────┘
                        ▼          ▼
                 ┌──────────┐ ┌──────────┐
                 │ Web App 1│ │ Web App 2│  ... N instances (stateless)
                 └────┬─────┘ └────┬─────┘
                      │  get/put   │
                      ▼            ▼
                 ┌─────────────────────────┐
                 │   SESSION CACHE (chung) │   ← scale riêng
                 │   abc123 → {alice, role}│     (vd: Redis cluster)
                 │   def456 → {bob,   role}│
                 └─────────────────────────┘
```

- **Mọi instance** web app dùng **chung một cache** để lưu **session object**.
- Không còn phải **route request về đúng instance**, vì instance nào cũng đọc được session.
- **Session cache được scale riêng** (độc lập với web app).

**Đổi lại:**
- Thêm **một thành phần mới**, và đó là **thành phần đắt tiền**: phải giữ **toàn bộ session trong bộ nhớ**. Quy mô càng lớn thì số session càng nhiều.
- Tuy vậy, cách này **hoàn toàn khả thi**.

> **📝 Bổ sung, ngoài bài giảng:** session cache thường dùng **Redis** (hoặc Memcached, Hazelcast…), đặt **TTL** cho mỗi session để tự hết hạn khi không hoạt động (idle timeout). Session cache trở thành **thành phần stateful quan trọng**: nếu nó sập thì **mọi người dùng bị đăng xuất**. Vì vậy nó cần **replication/HA** như các thành phần stateful ở [reliability/14](../reliability/14-redundancy-stateful-components.md).

---

## 4. Các request tiếp theo

```
 Browser              Web App              Session Cache        Business Service
    │                    │                       │               (Product, Order...)
    │ GET /orders        │                       │                       │
    │ Cookie: SESSIONID= │                       │                       │
    │         abc123     │                       │                       │
    │───────────────────►│ get(abc123)           │                       │
    │                    │──────────────────────►│                       │
    │                    │◄──────────────────────│                       │
    │                    │ có session → user đã   │                       │
    │                    │ được xác thực ✅        │                       │
    │                    │ chuyển tiếp request ──────────────────────────►│
    │                    │◄───────────────────────────────────────────────│
    │◄───────────────────│                       │                       │
```

1. Client gửi request kèm **session ID trong cookie**.
2. Web app dùng session ID để **lấy session** từ **session cache**.
3. **Có session** → web app biết user **đã được xác thực**.
4. Nếu request cần gọi **business service** (Product, Order…), web app **chuyển tiếp** request đi.

→ **Web app đứng giữa (mediate)** client và các service để làm nhiệm vụ xác thực.

---

## 5. Hạn chế và ưu điểm

### ❌ Hạn chế 1: Scalability, phải thêm cache đắt tiền

- Quản lý session **trong bộ nhớ web app** thì **không scale được**.
- Muốn scale thì **bắt buộc** thêm thành phần **session cache**, vốn **tốn kém**.

### ❌ Hạn chế 2: Xác thực bị **tập trung hoàn toàn**

```
                  ┌──────────────────────────┐
  Client ────────►│ Web App (giữ session)    │────► Product Service
                  │  = CỬA DUY NHẤT để        │────► Order Service
                  │    xác thực              │────► ...
                  └──────────────────────────┘
                              ▲
  Client ──── X ──────────────┼────────────────────► Order Service (gọi trực tiếp)
            không được!       │
                       Service không tự xác thực được
                       vì không có session
```

- **Mọi request** tới **bất kỳ service nào** đều phải **đi qua web app**, nơi giữ session.
- Nếu muốn **gọi thẳng một service** (vì lý do nào đó) thì **không được**, vì cách **duy nhất** để xác thực request là đi qua web app.
- Có thể đặt việc xác thực ở **gateway service** thay vì web app, nhưng **bản chất như nhau**: phải làm ở **một chỗ duy nhất**, nơi quản lý session. Web app là chỗ **tiện** để quản lý session.
- Thành phần quản lý session sẽ bị **quá tải nặng**, vì **gần như mọi thứ** đều phải qua xác thực trước.

### ✅ Ưu điểm: **thu hồi (revoke) session rất dễ**

```
  Session ID abc123 bị lộ!
           │
           ▼
   Session Cache: DELETE abc123   →  ngay lập tức, request với abc123 bị từ chối ✅
```

- Nếu **session ID bị lộ** (compromised) và cần **thu hồi quyền** của client đó, chỉ cần **xóa session** khỏi cache.
- Rất tốt khi cần **revoke session vì bất kỳ lý do gì**: đăng xuất, đổi password, khóa tài khoản, nghi bị tấn công…

### Tổng kết

| | Stateful Authentication |
|---|---|
| **Độ đơn giản** | ✅ **Rất đơn giản**, dễ triển khai |
| **Thu hồi quyền** | ✅ **Dễ, tức thì**: xóa session trong cache |
| **Scalability** | ❌ Hạn chế. Cách duy nhất để scale là thêm **session cache** (đắt) |
| **Kiến trúc** | ❌ Xác thực **tập trung hoàn toàn** ở thành phần giữ session, khiến nó **quá tải** và service **không gọi trực tiếp được** |

> ➡️ Bài tiếp theo: **Stateless Authentication** khắc phục những hạn chế này như thế nào.

> **📝 Bổ sung, ngoài bài giảng: stateful vẫn rất phổ biến**
> - Hạn chế về scale thường bị phóng đại. Một cụm Redis xử lý được **hàng trăm nghìn lượt tra cứu/giây** với độ trễ dưới mili-giây, đủ cho phần lớn hệ thống.
> - Mô hình **BFF (Backend for Frontend)** hiện được khuyến nghị cho SPA:
>   - Trình duyệt chỉ giữ **session cookie HttpOnly** (stateful).
>   - BFF/gateway giữ token và **gắn token stateless (JWT)** khi gọi các service phía sau.
>   - Như vậy **kết hợp cả hai**: dễ revoke ở phía trình duyệt, còn service nội bộ vẫn tự xác minh được token. Cách này giải quyết luôn hạn chế "tập trung hoàn toàn".

---

## 💡 Ý chính

> - **Stateful authentication**: sau khi đăng nhập thành công, server **tạo Session ID**, **lưu session** phía server, và gửi Session ID cho trình duyệt **trong cookie**. Các request sau, cookie được gửi **tự động**.
> - Luồng: **HTML form (POST)** → web app → **HTTP Basic** → Auth service → so khớp với **DB/LDAP**, xác định **role** → web app tạo session.
> - Lưu session **trong bộ nhớ web app** gây **phình RAM** và phải **route về đúng instance**, nên không scale.
> - Ở quy mô lớn: dùng **session cache dùng chung**, scale riêng. Khả thi nhưng **tốn kém**.
> - **Hạn chế:**
>   - Cần **cache đắt tiền**.
>   - Xác thực **tập trung hoàn toàn** ở web app/gateway, nên thành phần này **quá tải** và không **gọi thẳng service** được.
> - **Ưu điểm:**
>   - **Đơn giản**.
>   - **Revoke session cực dễ**: chỉ cần xóa session khỏi cache.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "pass those credentials to our service using **SGTP** method" | using **HTTP** (Basic) method | Nghe nhầm. Ý là HTTP Basic + header Authorization |
| "send those credentials to **authorization** service" (nhiều lần) | **authentication** service (Auth service) | Service này **kiểm tra password** nên đúng ra là xác thực. Giảng viên dùng "authorization" theo nghĩa rộng |
| "**client** will respond back saying access is forbidden" | **web application** will respond back… | Người trả lời là web app, không phải client |
| "If the **session cache** is available... If the **session** is available" | If the session is available in the session cache | Giảng viên tự sửa |
| "so we can... So web application can put this session ID in a cookie" | Web application can put this session ID in a cookie | Câu bị ngắt giữa chừng |
