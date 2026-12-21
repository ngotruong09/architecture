# 06. Điểm lại SSL/TLS: Đã biết gì, còn thiếu gì?

> Đã đi được một chặng khá dài về **giao tiếp mạng an toàn**. Bài này **nhìn lại**: điều gì **đã biết**, điều gì **còn phải học**.

---

## 1. ✅ Những gì đã biết

### 1.1. SSL/TLS là lớp bảo mật cho **nhiều** giao thức ứng dụng

- Để giao tiếp an toàn trên tầng **TCP**, ta dùng giao thức **SSL** hoặc **TLS**.
- **TLS** chỉ đơn giản là **phiên bản nâng cấp** của **SSL**.
- **HTTP chạy trên SSL/TLS** thì thành **HTTPS**, tức HTTP trên một **lớp giao tiếp mạng được bảo mật**.
- **Nhiều giao thức ứng dụng khác** cũng chạy được trên SSL/TLS:

```
  ┌──────────┬──────────┬──────────┬──────────┬──────────┐
  │   HTTP   │   POP    │   IMAP   │   LDAP   │   FTP    │   ◄── Giao thức ứng dụng
  └──────────┴──────────┴──────────┴──────────┴──────────┘
  ┌────────────────────────────────────────────────────────┐
  │                  SSL / TLS  (lớp bảo mật)              │   ◄── mã hóa, xác thực server
  └────────────────────────────────────────────────────────┘
  ┌────────────────────────────────────────────────────────┐
  │                          TCP                           │
  └────────────────────────────────────────────────────────┘
          ⇒ HTTPS, POP3S, IMAPS, LDAPS, FTPS
```

| Giao thức gốc | Dùng để | Chạy trên SSL/TLS thành |
|---------------|---------|-------------------------|
| **HTTP** | Web | **HTTPS** |
| **POP** | Nhận mail | **POP3S** |
| **IMAP** | Nhận/đồng bộ mail | **IMAPS** |
| **LDAP** | Thư mục người dùng, xác thực | **LDAPS** |
| **FTP** | Truyền file | **FTPS** |

### 1.2. Cách SSL tạo kênh an toàn giữa client và server

- Đã xem ở [bài 05](05-secure-communication-ssl-tls.md): giữa **browser** và **web application**, **HTTPS trên SSL** tạo thành **kênh giao tiếp an toàn**.
- 👉 **Bài toán mã hóa (encryption) đã được giải quyết.**

---

## 2. ❓ Những gì còn phải giải quyết: **danh tính của server**

### ❓ Vấn đề 1: Server **chứng minh** mình là **server thật** bằng cách nào?

- Khi client mở kết nối, việc **đầu tiên** server cần làm trong giao thức SSL/TLS là **chứng minh cho client** rằng client **đã kết nối đúng server**.
- Lý do: **ngay sau đó** server sẽ giao **public key** của mình. Client phải **chắc chắn trước** là mình đang nói chuyện với đúng server.

### ❓ Vấn đề 2: Server chuyển public key **bên trong certificate** như thế nào?

- Cơ chế này hoạt động thế nào?

```
  ⚠️ NẾU KHÔNG XÁC MINH DANH TÍNH SERVER:

  Browser ──"Tôi muốn vào bank.com"──►  😈 MITM (giả làm bank.com)  ──►  bank.com thật
          ◄── 🔓 public key CỦA KẺ XẤU ──┘
  Browser sinh symmetric key, mã hóa bằng public key của KẺ XẤU
          ──► 😈 mở được! ⇒ đọc hết dữ liệu, rồi chuyển tiếp cho bank.com thật (không ai hay biết)

  ⇒ Mã hóa hoàn hảo cũng VÔ NGHĨA nếu mã hóa cho NHẦM NGƯỜI.
```

👉 Cả hai vấn đề đều được giải quyết bằng **Certificate (chứng chỉ số)**. Các bài tiếp theo sẽ học **certificate là gì** và **dùng thế nào**.

---

## 3. 📌 Còn client thì sao? Client **thường không** phải chứng minh danh tính trong SSL/TLS

- Trong SSL/TLS, client **thường không cần** chứng minh danh tính. Đây là **tùy chọn (optional)**. Sẽ xem lại khi **ôn lại SSL/TLS** sau.

### Ví dụ: người dùng E-commerce

- Bạn vào một trang thương mại điện tử để mua hàng, dù là **user mới** hay **user cũ**.
- Bạn **không phải** chứng minh danh tính với server **trong giao thức SSL/TLS**.

### Client chứng minh danh tính ở **tầng ứng dụng**

```
  ┌─────────────────────────────────────────────────────────────────────────────┐
  │ TẦNG ỨNG DỤNG:  Client gửi USERNAME + PASSWORD  ──►  "Tôi là user An"        │  ◄── client chứng minh ở đây
  ├─────────────────────────────────────────────────────────────────────────────┤
  │ TẦNG SSL/TLS:   kênh đã mã hóa ✅ + server đã chứng minh mình là thật ✅       │  ◄── server chứng minh ở đây
  └─────────────────────────────────────────────────────────────────────────────┘
```

- Muốn chứng minh với server rằng "tôi là user này, đây là phương thức thanh toán, đây là thẻ, đây là phiên của tôi", client cung cấp **username và password** cho application server hoặc web server.
- Client **dám** gửi username/password vì:
  1. **Kênh an toàn đã được thiết lập**, dữ liệu được mã hóa.
  2. **Server đã chứng minh mình là server thật**. Phần này còn phải học, tạm giả định là đã làm được.
- 👉 Client xác lập danh tính ở **tầng ứng dụng**, **không liên quan** đến SSL/TLS (ít nhất trong kịch bản web e-commerce này).

### Nhưng client **cũng có thể** xác thực trong SSL/TLS

- Trong kết nối SSL/TLS, client **có thể có cặp private/public key riêng**.
- Client dùng cơ chế đó để chứng minh danh tính, **tương tự cách server chứng minh** với client.

| | Server | Client |
|---|--------|--------|
| Chứng minh danh tính trong SSL/TLS? | ✅ **Luôn luôn** (qua certificate) | ⚪ **Tùy chọn** (có thể dùng cặp key riêng) |
| Thường chứng minh danh tính ở đâu? | Tầng SSL/TLS | **Tầng ứng dụng** (username/password) |

---

## 4. Lộ trình tiếp theo

Các bài sau sẽ trả lời:
1. **Server chứng minh danh tính** như thế nào?
2. Server **chuyển public key an toàn** cho client như thế nào?
3. Làm sao client **tin** rằng:
   - mình đã kết nối **đúng server**, và
   - public key nhận được **thật sự thuộc về** server đó?

👉 Tất cả liên quan đến **Certificates**.

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Vị trí của TLS:** TLS nằm **giữa TCP và tầng ứng dụng**, không nằm "trong" tầng TCP. Ứng dụng nói chuyện với TLS, TLS nói chuyện với TCP. Biến thể **DTLS** chạy trên UDP. **HTTP/3 (QUIC)** tích hợp **TLS 1.3** trực tiếp vào QUIC trên UDP.
> - **Cổng mặc định:**
>
>   | Giao thức | Cổng |
>   |-----------|------|
>   | HTTPS | 443 |
>   | LDAPS | 636 |
>   | IMAPS | 993 |
>   | POP3S | 995 |
>   | FTPS (implicit) | 990 |
>   | SMTPS (submission) | 465 / 587 |
>
> - **Hai cách bật TLS:**
>   - **Implicit TLS:** TLS ngay từ đầu, trên cổng riêng như 443 hay 993.
>   - **STARTTLS:** bắt đầu bằng kết nối thường, rồi **nâng cấp** lên TLS trên cùng cổng. Phổ biến ở SMTP, IMAP, LDAP.
> - ⚠️ **FTPS ≠ SFTP:** **FTPS** là FTP chạy trên SSL/TLS. **SFTP** là SSH File Transfer Protocol, chạy trên **SSH** và **không** liên quan đến TLS.
> - **Tấn công ở hình minh họa** gọi là **MITM / impersonation** (mạo danh). Đây là lý do browser hiện cảnh báo đỏ "Your connection is not private" khi certificate không hợp lệ. **Đừng bao giờ bấm bỏ qua** cảnh báo này với trang nhạy cảm.
> - **Client xác thực bằng certificate** gọi là **mTLS (mutual TLS)**. Thường dùng cho **service-to-service**, API giữa doanh nghiệp (B2B), ngân hàng hay cổng thanh toán, và thiết bị IoT.
> - Password gửi lên ở tầng ứng dụng tuy đã được TLS mã hóa trên đường truyền, nhưng **phía server phải lưu dưới dạng hash** (bcrypt, Argon2...). Phần này thuộc **Identity Management**, sẽ học sau.

---

## 💡 Ý chính

> - **Đã biết:**
>   - **SSL/TLS** (TLS là bản nâng cấp của SSL) tạo lớp bảo mật trên TCP cho **nhiều giao thức**: HTTP thành **HTTPS**, và tương tự với POP, IMAP, LDAP, FTP.
>   - SSL/TLS tạo **kênh mã hóa** giữa client và server, nên **bài toán mã hóa đã giải quyết**.
> - **Còn thiếu:**
>   - **Server chứng minh mình là thật** bằng cách nào?
>   - Server **chuyển public key trong certificate** ra sao?
>   - Nếu không giải quyết, kẻ MITM có thể mạo danh server. Lời giải là **Certificates**.
> - **Client** **thường không** xác thực trong SSL/TLS (đây là tùy chọn). Client xác thực ở **tầng ứng dụng** bằng **username/password**, gửi qua kênh đã an toàn tới server đã được xác minh. Client **có thể** xác thực trong TLS bằng cặp key riêng.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "related to **servers** identity" | **server's** identity | Sở hữu cách |
| "to prove that the client **is has** connected to the right server" | the client **has** connected | Thừa "is" |
| "first thing that **needs to client needs** to be sure about" | first thing **the client needs** to be sure about | Ngập ngừng |
| "establish its identity in a very similar way. **The server proves it to the clients.**" | ...in a very similar way **to how the server proves it** to the clients | Bị ngắt câu sai |
| "**we still need to see that**" (về việc server đã xác lập danh tính) | | Giảng viên chèn ý: phần server chứng minh danh tính **vẫn chưa học**, tạm giả định |
| "secure communication **over TCP layer**" | secure communication **on top of the TCP layer** | TLS nằm **trên** TCP. Xem phần bổ sung |
