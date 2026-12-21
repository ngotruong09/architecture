# Bài 19: Lưu trữ Credentials phía Server

> Chủ đề ④ trong lộ trình Authentication ([bài 17](17-authentication-topics-overview.md)): muốn **xác minh** credentials mà client gửi lên ([bài 18](18-credential-transfer-methods.md)), hệ thống phải **lưu** thông tin người dùng ở đâu đó. Lưu **cái gì** và lưu **ở đâu**?

---

## 1. Lưu cái gì? Hai nhóm thông tin

```
                      THÔNG TIN NGƯỜI DÙNG
                               │
         ┌─────────────────────┴─────────────────────┐
         ▼                                           ▼
 ① Liên quan Authorization                  ② Thông tin hồ sơ (Profile)
   (để xác định quyền)                        (thông tin khác về user)
   • User ID                                  • Thuộc tổ chức nào
   • Tên người dùng                             (nếu là user doanh nghiệp)
   • Role (vai trò)                           • Địa chỉ
   • Group (nhóm) user thuộc về               • Tùy chọn liên lạc
                                              • ... và nhiều thông tin khác
```

| Nhóm | Dùng để làm gì | Ví dụ |
|---|---|---|
| **① Authorization-related** | Sau khi xác thực, biết user **là ai** và **được làm gì** | ID, name, **role**, **group**, từ đó suy ra **permissions** |
| **② User profile** | Thông tin bổ sung gắn với user | Tổ chức, địa chỉ, contact preferences… |

> **📝 Bổ sung, ngoài bài giảng: đừng quên credentials thật sự**
> Bài giảng chỉ liệt kê hai nhóm trên, nhưng để **xác thực** thì phải lưu thêm **bằng chứng xác thực**, thường là **password hash**:
> - **Không bao giờ** lưu password dạng rõ, hoặc dạng mã hóa có thể giải ngược.
> - Lưu **hash có salt**, dùng thuật toán chậm chuyên cho password: **Argon2id** (khuyến nghị), **bcrypt**, **scrypt**, PBKDF2. Xem [bài 07: Hashing](07-hashing.md).
> - Các thông tin bảo mật đi kèm: trạng thái khóa tài khoản, số lần đăng nhập sai, secret MFA/TOTP, ngày đổi password…
>
> ```
> users
> ┌────────┬───────┬──────────────────────────────────┬─────────┬──────────┐
> │ id     │ name  │ password_hash                    │ role    │ groups   │
> ├────────┼───────┼──────────────────────────────────┼─────────┼──────────┤
> │ u-1001 │ alice │ $argon2id$v=19$m=65536,t=3,p=4$… │ CUSTOMER│ [vip]    │
> └────────┴───────┴──────────────────────────────────┴─────────┴──────────┘
> ```

---

## 2. Lưu ở đâu? Ba lựa chọn

```
  Đơn giản ◄──────────────────────────────────────────────────► Môi trường doanh nghiệp
     │                          │                                       │
 ① File storage          ② Database (RDBMS/NoSQL)            ③ Directory Server (LDAP)
  "có thể, nhưng          ✅ LỰA CHỌN MẶC ĐỊNH                 ✅ khi ở môi trường
   hiếm khi nên dùng"       của khóa học                         enterprise
```

### 2.1. ① File storage

- Dùng được cho **hệ thống nhỏ**, ít người dùng.
- Nhưng **hiếm khi là lựa chọn tốt**, kể cả lúc mới bắt đầu, vì:
  - **Không scale** được, và sẽ sớm nhận ra điều đó.
  - **Khó bảo trì**.
- Giảng viên liệt kê nó chỉ vì đây là **một khả năng**. Có thể cân nhắc khi xây thứ **rất đơn giản** và muốn **ít thành phần** nhất có thể.

> **📝 Bổ sung, ngoài bài giảng:** ví dụ thực tế là file `.htpasswd` của Apache/Nginx, dùng cho HTTP Basic auth ở [bài 18](18-credential-transfer-methods.md). Trên Linux có `/etc/passwd` + `/etc/shadow`. Thường chỉ dùng để bảo vệ trang quản trị nội bộ, không dùng cho ứng dụng có nhiều người dùng.

### 2.2. ② Database: RDBMS hoặc NoSQL

```
  Client ──credentials──► Authentication Service ──query──► ┌──────────────┐
                                 │                          │ RDBMS/NoSQL  │
                                 ◄──── user info ───────────│  users table │
                          so sánh, xác thực                 └──────────────┘
```

- Dùng **RDBMS** hoặc **NoSQL** để lưu thông tin user.
- **Authentication service** lấy thông tin từ DB rồi xác thực người dùng.
- Đây là **database đa dụng**:
  - **Scale rất tốt**. **NoSQL** scale **cực kỳ** tốt (xem [scalability/41-nosql-kafka-extreme-scalability](../scalability/41-nosql-kafka-extreme-scalability.md)).
  - Nếu **quy mô không quá lớn**, **RDBMS** là đủ.
- **Đặc biệt phù hợp** khi xây **ứng dụng mới**, ví dụ một **web application** mà gần như **toàn bộ người dùng là người ngoài (external users)**. Khi đó chỉ cần mô hình hóa thông tin authorization và profile trong RDBMS/NoSQL.

> 🎯 **Từ đây trở đi**, mỗi khi nói về **lưu trữ credentials**, khóa học **giả định dùng database** (RDBMS hoặc NoSQL).

### 2.3. ③ Directory Server / LDAP

**Directory server** là một **cơ sở dữ liệu phân cấp (hierarchical)**, được thiết kế để **đọc, duyệt (browse), tìm kiếm** dữ liệu tổ chức. Thông tin user, cả phần authorization lẫn profile, được lưu dạng **cây**.

**LDAP** (Lightweight Directory Access Protocol) là **giao thức** để truy cập dữ liệu trong các directory server lưu dạng cây như vậy.

```
                        dc=example,dc=com            (tổ chức)
                       ┌────────┴────────┐
                 ou=Sales              ou=IT           (phòng ban)
              ┌─────┴─────┐               │
          cn=alice     cn=bob         cn=carol        (người dùng)
          title=...    mail=...       memberOf=cn=Admins,...

  DN của alice:  cn=alice,ou=Sales,dc=example,dc=com
```

#### Ưu điểm kỹ thuật

| Đặc điểm | Giải thích |
|---|---|
| **Tối ưu cho đọc** | Dữ liệu user **rất ít khi thay đổi** nhưng được **đọc rất, rất thường xuyên**, đúng kiểu tải mà directory server được thiết kế cho |
| **Tìm kiếm tốt** | Thiết kế chuyên để **search** trên loại dữ liệu này |
| **Scale tốt, hiệu năng cao** | LDAP là giao thức **nhẹ (lightweight)** |
| **Dễ mã hóa** | Mã hóa toàn bộ kết nối LDAP khá hiệu quả |

> ⚠️ Nhưng **chỉ những lý do kỹ thuật này thì chưa đủ thuyết phục** để chọn LDAP thay vì RDBMS/NoSQL.

#### Yếu tố quyết định: **môi trường doanh nghiệp (enterprise)**

Hình dung bạn ở một công ty có:
- **Rất nhiều người dùng** (nhân viên).
- **Rất nhiều ứng dụng** nội bộ mà nhân viên phải dùng.
- Nhân viên còn có **máy trạm (workstation)**, và đăng nhập máy cũng cần xác thực.

Khi đó, bạn **không muốn mỗi ứng dụng tự mô hình hóa user riêng**. Giải pháp là một **directory server tập trung**:

```
                   ┌──────────────────────────────┐
                   │  Directory Server tập trung   │
                   │  (vd: Windows Active Directory)│
                   └──────────────┬───────────────┘
                                  │ LDAP (giao thức chuẩn)
        ┌──────────────┬──────────┼──────────────┬──────────────┐
        ▼              ▼          ▼              ▼              ▼
     App HR       App CRM     App Kế toán    Máy trạm      Máy chủ...
  (đăng nhập)   (đăng nhập)  (đăng nhập)   (login Windows)
```

**Lợi ích:**
1. **Một nơi duy nhất** xác thực cho **cả ứng dụng lẫn máy tính**. Ví dụ điển hình: **Windows Active Directory**.
2. **Truy cập qua giao thức chuẩn LDAP**. Nếu sau này muốn **đổi sản phẩm directory server** thì vẫn làm được, **miễn là vẫn truy cập qua LDAP**.
3. **Hoạt động như CSDL phân tán (distributed database)**:

```
                ┌───────────────────────────────┐
                │  Directory Server tổng (view  │
                │  thống nhất cho cả tổ chức)    │
                └──────┬─────────┬─────────┬────┘
                       ▼         ▼         ▼
                 ┌─────────┐ ┌─────────┐ ┌─────────┐
                 │ DS phòng│ │ DS phòng│ │ DS phòng│
                 │ Sales   │ │ IT      │ │ HR      │
                 └─────────┘ └─────────┘ └─────────┘
            Mỗi phòng ban tự quản lý directory server của mình
```

- Dưới một tổ chức có nhiều phòng ban, **mỗi phòng ban có directory server riêng**.
- Toàn tổ chức vẫn thấy **một bức tranh thống nhất** thông qua một directory server.
- Có hai cách (bài giảng không đi sâu cơ chế):
  - **Client phải tự biết** cần truy cập directory server khác khi được yêu cầu.
  - **Directory server tự trình bày** một view hợp nhất của tất cả.

> **📝 Bổ sung, ngoài bài giảng: tên kỹ thuật của hai cách trên**
> - **Referral**: server trả lời "dữ liệu nằm ở server X", và **client tự đi hỏi** X.
> - **Chaining**: server **tự đi hỏi** server X thay cho client rồi trả kết quả. Client thấy một view thống nhất.
>
> Ngoài ra còn **replication** giữa các directory server (multi-master) để tăng sẵn sàng, đúng như các kỹ thuật ở phần Reliability.

#### Khi nào **không** cần LDAP?

Nếu **không** ở môi trường enterprise, ví dụ đang xây **một hệ thống e-commerce** phục vụ **người dùng bên ngoài**, thì **chỉ cần RDBMS hoặc NoSQL**. **Không cần** thêm độ phức tạp của LDAP/directory server. Nó **chỉ hữu ích khi có use case phù hợp**.

---

## 3. Bảng so sánh tổng hợp

| Tiêu chí | ① File | ② RDBMS / NoSQL | ③ Directory Server (LDAP) |
|---|---|---|---|
| Quy mô | Rất nhỏ | Nhỏ → rất lớn (NoSQL) | Lớn, tối ưu tải đọc |
| Bảo trì | Khó | Dễ, công cụ phổ biến | Cần chuyên môn riêng |
| Mô hình dữ liệu | Phẳng | Bảng / document | **Cây phân cấp** |
| Truy cập | Đọc file | SQL / API của DB | **LDAP (chuẩn)** |
| Phù hợp | Prototype, công cụ nhỏ | **Ứng dụng mới, user bên ngoài (e-commerce)** | **Doanh nghiệp: nhiều nhân viên, nhiều app, cả máy trạm** |
| Khóa học dùng? | ❌ | ✅ **Mặc định** | Chỉ khi có use case |

---

> **📝 Bổ sung, ngoài bài giảng: bức tranh thực tế hiện nay**
> - **Active Directory ≠ chỉ LDAP**: AD dùng LDAP để truy vấn thư mục, nhưng đăng nhập Windows trong domain chủ yếu dùng **Kerberos**. LDAP dùng cổng **389**, có thể nâng lên TLS bằng **StartTLS**. **LDAPS** dùng cổng **636**.
> - **Đừng "tự đăng nhập" bằng LDAP trong mọi app**: xu hướng hiện nay là đặt một **Identity Provider (IdP)** ở giữa, ví dụ **Keycloak**, **Microsoft Entra ID** (tên mới của Azure AD), **Okta**, **Auth0**, **AWS Cognito**.
>   - IdP có thể **đọc user từ LDAP/AD** (federation) hoặc từ DB riêng.
>   - Các ứng dụng chỉ cần nói chuyện với IdP qua **OIDC/SAML**. Nhờ vậy có **Single Sign-On (SSO)**, MFA tập trung, và app không bao giờ chạm tới password. Xem phân biệt OAuth/OIDC ở [bài 16](16-authentication-vs-authorization.md).
> - **Với ứng dụng cho khách hàng (CIAM)**: ngoài việc tự lưu trong RDBMS/NoSQL như bài giảng, nhiều hệ thống dùng dịch vụ IdP có sẵn để khỏi tự xử lý password hashing, reset password, MFA, social login…
> - **Bảo vệ kho credentials**: DB/LDAP chứa credentials phải nằm ở **subnet trong cùng**, chỉ authentication service truy cập được (xem [bài 14: Firewall zones](14-firewall-network-zones.md)). Ngoài ra cần **mã hóa at-rest** và **audit** truy cập.

---

## 💡 Ý chính

> - Cần lưu hai nhóm thông tin: **authorization-related** (ID, name, **role, group**, để suy ra quyền) và **user profile** (tổ chức, địa chỉ, contact preferences…). Thực tế còn phải lưu **password hash** (Argon2id/bcrypt).
> - **File storage**: có thể dùng, nhưng **khó scale, khó bảo trì**, hiếm khi là lựa chọn tốt.
> - **RDBMS / NoSQL**: đa dụng, **scale tốt**, là **lựa chọn mặc định**, đặc biệt cho **ứng dụng mới với người dùng bên ngoài** như e-commerce. Khóa học **giả định dùng database** từ đây trở đi.
> - **Directory server / LDAP**: CSDL **phân cấp dạng cây**, tối ưu **đọc nhiều, ít sửa**, tìm kiếm tốt, giao thức nhẹ.
>   - Yếu tố **quyết định** là **môi trường doanh nghiệp**: nhiều nhân viên, nhiều app, cả máy trạm, tất cả xác thực qua **một server tập trung** (vd: **Windows Active Directory**).
>   - Truy cập bằng **giao thức chuẩn LDAP**, nên có thể **đổi sản phẩm** mà không ảnh hưởng ứng dụng.
>   - Có thể **phân tán theo phòng ban** nhưng vẫn cho **view thống nhất**.
> - Không ở môi trường enterprise thì **không cần LDAP**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "even **our DBMS** will do the job" | even **RDBMS** will do the job | Nghe nhầm "RDBMS" thành "our DBMS" |
| "store information in this **three** kind of format" | **tree** kind of format | Nghe nhầm tree → three |
| "all user **authorization, authorization** related information" | user **authentication, authorization** related information | Lặp từ, có thể ý là authentication |
| "you have several **labs** that the people… are going to use" | several **apps** (applications) | Nghe nhầm apps → labs |
| "present a unified view of all these directory **server**" | directory **servers** | Thiếu số nhiều |
| "So they can, we can model each department" | We can model each department | Giảng viên tự sửa câu |
