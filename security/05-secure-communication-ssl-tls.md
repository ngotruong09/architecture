# 05. Giao tiếp mạng an toàn giữa Client và Server (SSL/TLS)

> Đã hiểu [Symmetric Encryption (bài 03)](03-symmetric-key-encryption.md) và [Asymmetric / Public Key Encryption (bài 04)](04-public-key-encryption.md), giờ ta có thể hiểu **giao tiếp mạng an toàn** giữa client và server được thực hiện thế nào. Câu trả lời là **kết hợp cả hai** kiểu mã hóa qua giao thức **SSL/TLS**.

---

## 1. Bối cảnh

```
  ┌──────────────┐            PUBLIC INTERNET (không an toàn)           ┌─────────────────┐
  │   Browser    │ ◄──────────────────────────────────────────────────► │ Web Application │
  │   (client)   │                     👤 MITM                          │    (server)     │
  └──────────────┘                                                      └─────────────────┘
```

- Ví dụ là **Web Application** và **Browser** giao tiếp qua **Internet công cộng**. Thực tế có thể là **bất kỳ ứng dụng và client nào**.
- 👉 **Bắt buộc** phải có cách giao tiếp **an toàn**.

---

## 2. Khởi tạo: client chọn HTTPS

- Browser gửi request tới server, có thể là **HTTP** hoặc **HTTPS**.
- Request **HTTPS** nghĩa là client **muốn giao tiếp an toàn**, qua giao thức **SSL** hoặc **TLS**.
- 👉 Bằng cách chọn **HTTPS**, client **khởi động giao thức SSL/TLS**.

---

## 3. Quy trình 3 bước

```
   BROWSER (client)                                                      WEB APP (server)
                                                                         🔓 Public key  (S_pub)
                                                                         🔐 Private key (S_priv)
        │                                                                       │
        │ ── ⓪ "Tôi muốn HTTPS" (khởi động SSL/TLS) ──────────────────────────►│
        │                                                                       │
        │ ◄── ① CERTIFICATE (chứa S_pub)  ─────────────────────────────────── │
        │      ⚠️ KHÔNG mã hóa, cũng KHÔNG cần: public key ai xem cũng được     │
        │                                                                       │
   ② Sinh 🔑 SYMMETRIC KEY (K)                                                  │
      Mã hóa K bằng S_pub ⇒ [K]enc                                              │
        │ ── ② [K]enc ─────────────────────────────────────────────────────────►│
        │          ▲                                                    Giải mã [K]enc
        │          │ 👤 MITM bắt được [K]enc                              bằng S_priv ⇒ 🔑 K
        │          │    nhưng KHÔNG có S_priv ⇒ không mở được ❌                │
        │                                                                       │
        │ ═══ ③ Cả hai cùng có 🔑 K ⇒ mã hóa/giải mã MỌI dữ liệu bằng K ═══════ │
        │ ◄═══════════════════ dữ liệu ứng dụng (đã mã hóa bằng K) ═══════════► │
```

### Bước ①: Server gửi **Public Key** (qua Certificate)

- Nhận request khởi động SSL, bước đầu tiên server **chuyển public key của mình** cho client.
- Public key được **đóng gói trong một certificate (chứng chỉ)**, để client **xác minh** được đó **thật sự là public key của server** này.
  - Phần certificate sẽ học **sau**. Tạm hiểu: **qua certificate, server chuyển được public key cho bất kỳ client nào** muốn giao tiếp an toàn.
- Giao tiếp ở bước này **không an toàn**, và **không cần an toàn**, vì chỉ truyền **public key**, thứ **gửi cho ai cũng được**.

### Bước ②: Client sinh **Symmetric Key**, mã hóa bằng **Public Key** của server, rồi gửi đi

1. Client **sinh ra một symmetric key**.
2. Symmetric key là **bí mật**, **không thể** gửi trần qua mạng.
3. Client **mã hóa symmetric key bằng public key của server**.
4. Gửi **symmetric key đã mã hóa** tới server.
5. Server dùng **private key** của mình để **giải mã** và lấy được **symmetric key** do client sinh ra.

**Vì sao an toàn?**
- **Chỉ server** mở được gói này, vì chỉ server **giữ private key** tương ứng với public key đã dùng để mã hóa (tính chất 1 ở [bài 04](04-public-key-encryption.md)).
- Kẻ đứng giữa **bắt được** symmetric key đã mã hóa cũng **không giải mã được**, vì **không có private key** của server.
- 👉 Symmetric key được **chuyển an toàn** từ client tới server.

> 🛠️ Mọi bước trên đều **thuộc giao thức SSL/TLS**, diễn ra **tự động**. **Developer ứng dụng không phải làm gì** cho phần này.

### Bước ③: Giao tiếp an toàn bằng **Symmetric Key**

- Giờ **cả client và server** đều có **cùng symmetric key**.
- Cả hai dùng nó để **mã hóa và giải mã** mọi thông điệp, nên giao tiếp **an toàn trên mạng không an toàn**.

---

## 4. Vì sao không dùng luôn Public Key cho mọi thông điệp?

> **Câu hỏi:** Sao phải sinh symmetric key rồi chuyền qua lại? Dùng luôn public/private key để mã hóa dữ liệu không được à?

| | Symmetric Encryption | Asymmetric (Public/Private) Encryption |
|---|---|---|
| **Tốc độ** | ⚡ **Nhanh và hiệu quả hơn rất nhiều** | 🐢 **Chậm hơn rất nhiều** |
| **Chia sẻ key** | ❌ Không có cách an toàn để trao key | ✅ Public key chia sẻ thoải mái |

👉 **Kết hợp ưu điểm của cả hai:**

```
   Asymmetric (chậm, nhưng chia sẻ key an toàn)  ──dùng để──►  TRAO symmetric key (1 lần, lúc đầu)
   Symmetric  (nhanh, nhưng khó chia sẻ key)    ──dùng để──►  MÃ HÓA TOÀN BỘ dữ liệu (suốt phiên)
```

- Symmetric key có nhược điểm **không có cách an toàn để trao đổi** giữa client và server.
- Ta khắc phục bằng **public/private key**, dùng nó để **chia sẻ symmetric key** một cách an toàn.
- Đây chính là cách **giao tiếp an toàn** diễn ra giữa **mọi client và server** dùng **SSL/TLS**.

---

## 5. Tóm tắt luồng

| Bước | Ai làm | Dùng loại mã hóa nào | Mục đích |
|------|--------|---------------------|----------|
| ⓪ | Client | | Chọn **HTTPS** để khởi động SSL/TLS |
| ① | Server | Không mã hóa | Gửi **public key** (trong **certificate**) |
| ② | Client, rồi Server | **Asymmetric** | Client sinh **symmetric key**, mã hóa bằng **public key** của server. Server giải mã bằng **private key** |
| ③ | Cả hai | **Symmetric** | Mã hóa và giải mã **toàn bộ dữ liệu** của phiên |

---

> 📝 **Bổ sung, ngoài bài giảng:** Mô tả trong bài là **mô hình đơn giản hóa** để dễ hiểu. Thực tế:
> - **SSL đã lỗi thời.** SSL 2.0 và 3.0 có lỗ hổng nghiêm trọng (ví dụ POODLE) và **đã bị cấm dùng**. TLS 1.0 và 1.1 cũng đã bị loại bỏ. Hiện nay dùng **TLS 1.2** và **TLS 1.3**. Người ta vẫn quen gọi chung là "SSL", ví dụ "SSL certificate".
> - **Client không gửi trực tiếp "symmetric key".**
>   - Trong **TLS 1.2 với RSA key exchange**, client gửi một **pre-master secret** đã mã hóa bằng public key của server.
>   - Sau đó **cả hai** dùng pre-master secret cùng **client random** và **server random** để **tự tính ra** các session key (symmetric).
> - **TLS 1.3 đã bỏ hẳn cách "mã hóa key bằng RSA"** ở trên. Thay vào đó dùng **(EC)DHE (Ephemeral Diffie–Hellman)**: hai bên **cùng thỏa thuận** ra symmetric key **mà không bao giờ gửi key qua mạng**.
>   - Public key trong certificate lúc này chỉ dùng để **ký**, chứng minh server là thật.
>   - **Lý do quan trọng là Forward Secrecy.** Với cách RSA cũ, nếu sau này **private key của server bị lộ**, kẻ tấn công đã ghi lại traffic có thể **giải mã toàn bộ traffic cũ**. Với ephemeral DH thì **không** giải mã được.
> - **Các bước handshake TLS 1.2** (rút gọn): `ClientHello` (danh sách cipher suite, random), `ServerHello`, `Certificate`, `ServerKeyExchange`, `ClientKeyExchange`, `ChangeCipherSpec`/`Finished`. TLS 1.2 mất **2 round-trip**, **TLS 1.3 chỉ cần 1 round-trip**, và có thể **0-RTT** khi kết nối lại.
> - **Mặc định chỉ server được xác thực** (qua certificate). Nếu **client cũng phải trình certificate** thì gọi là **mTLS (mutual TLS)**, thường dùng cho **service-to-service** (liên hệ mối quan tâm ⑥ ở [bài 01](01-security-concerns.md)).
> - **Kiến trúc thực tế:** TLS thường được **kết thúc (terminate)** tại **Load Balancer hoặc reverse proxy** để giảm tải cho app server. Xem [scalability/28 – SSL termination](../scalability/28-l7-load-balancer-features.md).

---

## 💡 Ý chính

> - Giao tiếp an toàn qua **SSL/TLS** (kích hoạt khi dùng **HTTPS**) **kết hợp** cả hai loại mã hóa:
>   1. Server gửi **public key** trong **certificate**. Không cần mã hóa.
>   2. Client sinh **symmetric key**, **mã hóa bằng public key của server** rồi gửi đi. Chỉ server (có **private key**) giải mã được, MITM chịu thua.
>   3. Hai bên dùng **symmetric key** để mã hóa toàn bộ dữ liệu.
> - **Lý do:** symmetric **nhanh** nhưng **khó trao key**, asymmetric **trao key an toàn** nhưng **chậm**. Dùng asymmetric để **trao** symmetric key, rồi dùng symmetric để **truyền dữ liệu**.
> - Tất cả diễn ra **tự động** trong giao thức, **developer không phải tự làm**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "server will respond back with its **private key, not private key, public key**" | server responds with its **public key** | Giảng viên **nói nhầm rồi tự sửa**. Server **không bao giờ** gửi private key |
| "**symmetry** encryption algorithms" | **symmetric** encryption | Lỗi nhận dạng |
| "allowed us to share **symmetries**" | share **symmetric keys** | Lỗi nhận dạng |
| "It's a secret key so **it cannot be done**. It cannot be just passed over the network" | ...so it **cannot be just passed** over the network without encryption | Giảng viên tự sửa câu |
| "which has been used **for and** encrypting this symmetric key" | used **for encrypting** | Thừa "and" |
| "as part of the second request **is it is,** and this request is all part of SSL" | as part of the second request, **which** is all part of SSL/TLS | Ngập ngừng |
| "**So this, once this** symmetric key" | **Once this** symmetric key | Ngập ngừng |
