# 16. Authentication và Authorization: Khác nhau thế nào?

> Trước khi đi vào **xác thực (authentication)**, ta cần phân biệt rõ **Authentication** và **Authorization**. Thứ tự học: **Authentication trước**, **Authorization sau**.

---

## 1. Authentication (Xác thực): **"Bạn là ai?"**

> **Authentication** là việc **chứng minh danh tính (proving an identity)**.

- Khi ai đó **đăng nhập** vào hệ thống, người đó (hoặc client đó) phải **chứng minh danh tính** của mình.
- **Danh tính (identity)** gồm:
  - **ID** do **hệ thống cấp** cho user,
  - **tên** của user hoặc client,
  - **tổ chức** mà họ thuộc về,
  - và **các chi tiết khác**.
- 👉 Nói gọn: **biết người hoặc client đang cố truy cập hệ thống là ai.**

---

## 2. Authorization (Phân quyền): **"Bạn được làm gì?"**

> Sau khi **đã xác thực** một client hoặc người dùng, việc tiếp theo là xác định **người đó có những quyền gì** trên hệ thống. Quá trình này gọi là **Authorization**.

Hệ thống xác định client này **được truy cập**:
- **những chức năng (functions)** nào,
- **những service** nào,
- **những dữ liệu (data)** nào.

👉 Nói gọn: **client được phép làm gì?**

---

## 3. So sánh

```
   👤 User ──► ① AUTHENTICATION ──────────────► ② AUTHORIZATION ─────────────► Truy cập
                "Bạn là ai?"                     "Bạn được làm gì?"
                • ID do hệ thống cấp             • Chức năng nào?
                • Tên, tổ chức, ...              • Service nào?
                ✅ "Đây là An, phòng Kế toán"     • Dữ liệu nào?
                                                 ✅ "An được XEM báo cáo,
                                                     KHÔNG được SỬA lương"
```

| | **Authentication** (AuthN) | **Authorization** (AuthZ) |
|---|---|---|
| Câu hỏi | **Bạn là ai?** | **Bạn được làm gì?** |
| Mục đích | **Chứng minh danh tính** | Xác định **quyền (rights)** |
| Đối tượng xác định | ID, tên, tổ chức... | Chức năng, service, dữ liệu được phép |
| Thứ tự | **Trước** | **Sau** (phải biết là ai rồi mới biết được làm gì) |
| Ví dụ | Đăng nhập bằng username/password | User "Viewer" chỉ được xem, không được sửa |

### Ví dụ đời thường (bổ sung)

| Tình huống | Authentication | Authorization |
|------------|----------------|---------------|
| ✈️ **Sân bay** | Trình **hộ chiếu/CCCD** để chứng minh bạn là ai | **Thẻ lên máy bay** cho biết bạn được lên **chuyến nào, ghế nào**, có vào **phòng chờ thương gia** không |
| 🏨 **Khách sạn** | **Check-in** ở lễ tân và xuất trình giấy tờ | **Thẻ từ** chỉ mở **đúng phòng của bạn**, phòng gym, nhưng **không** mở phòng người khác |
| 🏢 **Công ty** | Quẹt **thẻ nhân viên** ở cổng | Thẻ chỉ mở **tầng/phòng** của bộ phận bạn |

---

## 4. Lộ trình tiếp theo

1. **Authentication** trước: nó **là gì** và **được thực hiện thế nào** trong hệ thống phần mềm, **đặc biệt là hệ thống quy mô lớn**.
2. Sau đó mới đến **Authorization**.

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Mã HTTP tương ứng:**
>   - **401 Unauthorized:** thực chất nghĩa là **chưa xác thực** (unauthenticated). Server không biết bạn là ai, hoặc credential sai hoặc thiếu.
>   - **403 Forbidden:** **đã xác thực** (biết bạn là ai) nhưng **không có quyền** làm việc này. Đây mới đúng là lỗi **authorization**.
>
>   Tên "401 Unauthorized" là một **sự đặt tên lịch sử gây nhầm lẫn** trong chuẩn HTTP.
> - **Viết tắt thường gặp:** **AuthN** = Authentication, **AuthZ** = Authorization.
> - **Chuẩn tương ứng (sẽ học sau):**
>   - **OpenID Connect (OIDC)** là chuẩn cho **Authentication** (trả về **ID Token**: bạn là ai).
>   - **OAuth 2.0** là chuẩn cho **Authorization / ủy quyền** (trả về **Access Token**: được làm gì).
>   - Nhầm lẫn "dùng OAuth 2.0 để đăng nhập" là rất phổ biến. Đúng ra phải dùng **OIDC** (xây trên OAuth 2.0).
> - **Identity của service:** không chỉ người dùng, mà **service, ứng dụng, thiết bị** cũng có danh tính, gọi là **machine identity / workload identity**. Ví dụ certificate mTLS hay service account.

---

## 💡 Ý chính

> - **Authentication (xác thực)** là **chứng minh danh tính**: **"Bạn là ai?"** (ID do hệ thống cấp, tên, tổ chức...).
> - **Authorization (phân quyền)** diễn ra **sau khi xác thực**: **"Bạn được làm gì?"** (được truy cập **chức năng, service, dữ liệu** nào).
> - Học **Authentication trước** (đặc biệt cho hệ thống quy mô lớn), rồi mới đến **Authorization**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "if someone is **logging in into** a system" | **logging into** a system | Thừa "in" |
| "the client needs to prove **its** identity" (với "that person") | his/her/their/its identity | Giảng viên gộp "người" và "client" nên dùng "its". Không ảnh hưởng nghĩa |
