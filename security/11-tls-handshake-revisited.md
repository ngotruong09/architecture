# 11. Ôn lại TLS/SSL Handshake (bức tranh hoàn chỉnh)

> Ta đã biết:
> - Client tạo **kết nối TLS/SSL an toàn** với server như thế nào ([bài 05](05-secure-communication-ssl-tls.md)).
> - Server **chia sẻ public key** cho client qua **certificate** ([bài 09](09-digital-certificates.md), [bài 10](10-certificate-chain-of-trust.md)).
>
> Bài này **ghép hai phần** lại để có cái nhìn **đầy đủ** về giao thức. Quá trình tạo kết nối TLS/SSL được gọi là **TLS/SSL Handshake** (bắt tay TLS/SSL).

---

## 1. Toàn bộ quy trình Handshake

```
        CLIENT                                                           SERVER
          │                                                                │
          │ ① CLIENT HELLO                                                 │
          │   "Tôi muốn kết nối an toàn. Tôi hỗ trợ các thuật toán          │
          │    mã hóa: A, B, C..."                                         │
          │ ─────────────────────────────────────────────────────────────► │
          │                                                                │
          │                                          ② SERVER HELLO        │
          │   • 📜 CERTIFICATE (chứa 🔓 public key của server)             │
          │   • Thuật toán được chọn (trong số client đề xuất)            │
          │   • (Tùy chọn) "Client hãy trình certificate của bạn"         │
          │ ◄───────────────────────────────────────────────────────────── │
          │                                                                │
   ③ XÁC MINH certificate (chain of trust)                                │
      ⇒ trích xuất 🔓 public key server                                    │
   ④ SINH 🔑 SYMMETRIC KEY                                                 │
      ⇒ mã hóa bằng 🔓 public key server                                   │
          │ ─────────────── [🔑 symmetric key đã mã hóa] ─────────────────► │
          │                                                ⑤ Giải mã bằng   │
          │                                                   🔐 private key  │
          │                                                   ⇒ có 🔑         │
          │                                                                │
          │ ════════ ⑥ HANDSHAKE HOÀN TẤT: cả hai cùng có 🔑 ═══════════════ │
          │ ◄═════════════ giao tiếp qua KÊNH MÃ HÓA (symmetric) ═════════► │
```

### Bước ①: **Client Hello**
- Client **khởi tạo** kết nối an toàn và gửi request **Client Hello**.
- Kèm theo thông tin về **năng lực của client**: client **hỗ trợ những thuật toán mã hóa nào**.

### Bước ②: **Server Hello**
Server nhận request và làm **hai việc**:
1. Gửi **public key** qua **digital certificate**.
2. Cho client biết **thuật toán mã hóa** mà server **hỗ trợ**, chọn **trong số những gì client đề xuất**.

### Bước ③: Client **xác minh certificate**
- Việc **đầu tiên** khi nhận certificate: **xác minh** nó (theo chain of trust ở [bài 10](10-certificate-chain-of-trust.md)).
- **Trích xuất public key** của server từ certificate.

### Bước ④: Client **sinh symmetric key** và gửi đi
- Client **sinh symmetric key**.
- **Mã hóa** nó bằng **public key** vừa trích xuất.
- Gửi **symmetric key đã mã hóa** tới server.

### Bước ⑤: Server **giải mã** symmetric key
- Server dùng **private key** của mình để **lấy symmetric key** ra.

### Bước ⑥: Handshake **hoàn tất**
- Server và client đã **thống nhất** và **cùng chia sẻ** symmetric key.
- Hai bên **sẵn sàng giao tiếp** qua **kênh an toàn** vừa tạo.
- 👉 Đánh dấu **TLS/SSL handshake hoàn tất**. Từ đây mọi giao tiếp đi qua **kênh mã hóa**.

---

## 2. Tùy chọn: Server yêu cầu **Client Certificate**

- Trong **Server Hello**, server **cũng có thể** yêu cầu client **trình certificate của mình**.
- Tức là: server chứng minh danh tính bằng certificate, và **ngược lại** cũng **có thể** yêu cầu client chứng minh.

### Nhưng việc này là **TÙY CHỌN**

| Loại client | Trình certificate trong TLS? | Xác thực bằng cách nào |
|-------------|------------------------------|------------------------|
| **User** (người dùng, ví dụ mua hàng e-commerce) | ❌ Thường **không** (không khả thi cho mọi user) | **Tầng ứng dụng**: **username + password**, gửi sau khi kênh an toàn đã tạo |
| **Ứng dụng / service** (client là một application) | ✅ **Có thể** | Server **yêu cầu** client trình certificate ngay trong TLS |

- Không phải lúc nào client cũng trình được certificate. Ví dụ e-commerce: user **không có** certificate, nên sẽ **xác thực ở tầng ứng dụng** sau khi kênh an toàn được tạo.
- 👉 Tính năng này **có sẵn** trong giao thức TLS/SSL, nhưng **chỉ được dùng** khi **client là một ứng dụng chứ không phải người dùng**.

```
  ┌─ User ↔ Web ─────────────────────────────┐   ┌─ Service ↔ Service ──────────────────────┐
  │ Server: 📜 cert   ✅                      │   │ Server: 📜 cert   ✅                      │
  │ Client: (không cert)                      │   │ Client: 📜 cert   ✅  (mutual TLS)        │
  │ ⇒ sau handshake: user gửi username/pass   │   │ ⇒ hai bên xác thực nhau ngay trong TLS   │
  └───────────────────────────────────────────┘   └──────────────────────────────────────────┘
```

---

## 3. Tổng hợp handshake

| Bước | Thông điệp / Hành động | Ai | Loại mã hóa |
|------|-----------------------|----|-------------|
| ① | **Client Hello**: danh sách thuật toán hỗ trợ | Client | |
| ② | **Server Hello**: certificate (public key), thuật toán được chọn, *(tùy chọn)* yêu cầu client cert | Server | |
| ③ | Xác minh certificate, trích xuất public key | Client | Chữ ký số / hash |
| ④ | Sinh symmetric key, mã hóa bằng public key server, gửi đi | Client | **Asymmetric** |
| ⑤ | Giải mã symmetric key bằng private key | Server | **Asymmetric** |
| ⑥ | **Handshake hoàn tất**, giao tiếp mã hóa | Cả hai | **Symmetric** |

> Đến đây ta đã hoàn tất phần **TLS/SSL**. Bài sau chuyển sang chủ đề tiếp theo.

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **"Thuật toán" client đề xuất** thực tế là **cipher suite**: một **bộ** thuật toán gồm trao đổi khóa, xác thực, mã hóa đối xứng và hash. Ví dụ TLS 1.2: `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`. Ví dụ TLS 1.3: `TLS_AES_256_GCM_SHA384`. Server chọn **một** bộ chung, thường là bộ mạnh nhất cả hai đều hỗ trợ.
> - **Client Hello còn mang:**
>   - **Client random**.
>   - **Phiên bản TLS** hỗ trợ.
>   - **SNI (Server Name Indication)**: tên miền muốn truy cập, giúp một IP phục vụ nhiều website với certificate khác nhau.
>   - **ALPN**: chọn HTTP/1.1 hay HTTP/2.
> - **Thông điệp `Finished`:** cuối handshake, hai bên gửi bản **hash của toàn bộ các thông điệp handshake**, đã mã hóa bằng key mới. Mục đích là chống kẻ đứng giữa **sửa** Client/Server Hello, ví dụ ép dùng thuật toán yếu (**downgrade attack**).
> - **Như đã lưu ý ở [bài 05](05-secure-communication-ssl-tls.md):** bước "client sinh symmetric key rồi mã hóa bằng RSA" là mô hình của **TLS 1.2 RSA key exchange**, cách này **đã bị loại bỏ trong TLS 1.3**. TLS 1.3 dùng **(EC)DHE**: hai bên **cùng tính ra** key, kèm **Forward Secrecy**. Handshake TLS 1.3 chỉ mất **1 round-trip**.
> - **Yêu cầu client certificate** thực tế là thông điệp **`CertificateRequest`**. Client gửi lại `Certificate` và **`CertificateVerify`** (ký bằng private key của client để chứng minh sở hữu). Đây là **mTLS**, dùng nhiều trong **service mesh** (Istio, Linkerd tự động cấp cert cho mỗi service), API B2B, ngân hàng và cổng thanh toán. Nó trực tiếp giải quyết mối quan tâm ⑥ "service nào được gọi service nào" ở [bài 01](01-security-concerns.md).
> - **Ngoại lệ "user cũng có certificate":** một số hệ thống cho **người dùng** xác thực bằng certificate, ví dụ **chữ ký số USB token** khi kê khai thuế hay giao dịch ngân hàng doanh nghiệp, hoặc **smart card** nhân viên. Không phổ biến cho người dùng đại chúng.
> - **HSTS** (HTTP Strict Transport Security): header bắt browser **luôn dùng HTTPS** với domain đó, chống tấn công hạ cấp từ HTTPS xuống HTTP (SSL stripping).

---

## 💡 Ý chính

> **TLS/SSL Handshake:**
> 1. **Client Hello:** client gửi các thuật toán mã hóa mình hỗ trợ.
> 2. **Server Hello:** server gửi **certificate (public key)** và **thuật toán được chọn**.
> 3. Client **xác minh certificate** và **trích public key**.
> 4. Client **sinh symmetric key**, **mã hóa bằng public key** rồi gửi đi.
> 5. Server **giải mã bằng private key**.
> 6. Handshake **hoàn tất**, giao tiếp qua **kênh mã hóa đối xứng**.
>
> **Server có thể yêu cầu client trình certificate**, nhưng đây là **tùy chọn**. Nó chỉ dùng khi **client là ứng dụng**. Người dùng thì xác thực ở **tầng ứng dụng** (username/password) sau khi kênh an toàn đã tạo.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "the client generates a **symmetry** key" (nhiều chỗ) | **symmetric** key | Lỗi nhận dạng |
| "they agree on **symmetry and** it is shared between them" | agree on **a symmetric key** and it is shared | Lỗi nhận dạng |
| "**So once the server, once the client** gets the certificate" | Once the client gets the certificate | Giảng viên tự sửa |
| "we will kind of combine these **two information**" | these **two pieces of information** | "Information" không đếm được |
