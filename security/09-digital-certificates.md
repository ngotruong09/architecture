# 09. Chứng chỉ số (Digital Certificates)

> Ở các bài trước ([bài 05](05-secure-communication-ssl-tls.md), [bài 06](06-ssl-tls-progress-recap.md)), mỗi khi cần **giao public key cho client** để client kết nối an toàn qua SSL/TLS, ta đều nói "dùng **certificate**". Bài này giải thích **certificate là gì** và **hoạt động thế nào**. Nó được xây trên [chữ ký số (bài 08)](08-digital-signatures.md).

---

## 1. Vấn đề cần giải quyết

- Không chỉ **giao public key** cho client, mà phải giao **một cách đáng tin cậy (trusted)**.
- Nghĩa là: client phải **xác minh được ai là chủ sở hữu** của public key đó.

```
  ❓ Client nhận được một public key. Câu hỏi:
     "Public key này có THẬT SỰ là của bank.com không, hay của kẻ mạo danh?"
```

> ⚠️ **Lưu ý:** certificate **không phải** cơ chế **vận chuyển**. Certificate được **chở đi** bởi giao thức **SSL/TLS trên TCP**. Bản chất certificate là **một tài liệu (document) có chứa public key**.

---

## 2. Certificate chứa những gì?

```
  ┌──────────────────────────────────────────────────────────────────┐
  │                    📜 DIGITAL CERTIFICATE                        │
  ├──────────────────────────────────────────────────────────────────┤
  │ ① THÔNG TIN ĐỊNH DANH CHỦ SỞ HỮU                                  │
  │    Tên: Mario Rossi   Tổ chức: ...   Địa chỉ: ...   Quốc gia: ... │
  │ ② THỜI HẠN HIỆU LỰC                                               │
  │    Có hiệu lực từ: 01/01/2026   Đến: 31/12/2026                   │
  │ ③ 🔓 PUBLIC KEY của chủ sở hữu                                    │
  ├──────────────────────────────────────────────────────────────────┤
  │ ④ ✍️ CHỮ KÝ SỐ CỦA CA (Certifying Authority)                       │
  │    = hash(① + ② + ③) được mã hóa bằng 🔐 PRIVATE KEY CỦA CA         │
  └──────────────────────────────────────────────────────────────────┘
```

| # | Thành phần | Ai cung cấp |
|---|-----------|-------------|
| ① | **Thông tin định danh** chủ sở hữu public key (tên, tổ chức, địa chỉ, quốc gia) | Người xin cấp |
| ② | **Thời hạn hiệu lực** (valid from... to...) | CA thêm vào |
| ③ | **Public key** của chủ sở hữu | Người xin cấp (tự sinh cặp key) |
| ④ | **Chữ ký số của CA** (Certifying Authority, tổ chức chứng thực) | CA ký |

---

## 3. Quy trình CẤP certificate (ví dụ Mario Rossi)

Một tổ chức thuộc sở hữu của **Mario Rossi** muốn có certificate để **giao public key cho client**.

```
   MARIO ROSSI                                              CA (Certifying Authority)
   ① Tự sinh cặp key:                                       🔐 CA private key
      🔐 private key (GIỮ LẠI)                              🔓 CA public key (phát rộng rãi)
      🔓 public key
        │
        │ ② Gửi: thông tin định danh (tên, tổ chức,
        │        địa chỉ, quốc gia) + 🔓 public key
        └──────────────────────────────────────────────────►│
                                                             │ ③ CA XÁC MINH thông tin
                                                             │ ④ Tạo tài liệu certificate:
                                                             │    định danh + thời hạn + public key
                                                             │ ⑤ hash(tài liệu) ⇒ mã hóa bằng
                                                             │    🔐 CA private key ⇒ chữ ký CA
        ┌────────────────── 📜 CERTIFICATE ─────────────────┘
        ▼
   ⑥ Mario cài certificate lên web server / application server
```

1. Mario Rossi **tự sinh cặp key** ở phía mình. **Private key giữ lại**, **public key** dùng để xin cấp.
2. Mario cung cấp cho **CA** hai thông tin:
   - **Thông tin định danh**: tên, tổ chức, địa chỉ, quốc gia.
   - **Public key** của mình.
3. CA **xác minh** các thông tin này.
4. CA tạo **tài liệu certificate** gồm:
   - thông tin định danh,
   - **thời hạn hiệu lực** do CA thêm vào,
   - **public key** của Mario.
5. CA **ký số** tài liệu:
   - Tính **hash** của toàn bộ thông tin (định danh, thời hạn, public key).
   - **Mã hóa hash bằng private key của CA**.
   - Đặt hash đã mã hóa vào tài liệu làm **chữ ký số**.
6. Toàn bộ tài liệu đó **chính là certificate**. Mario **cài nó lên web server hoặc application server**.

> 💡 **Certificate rất giống tài liệu có chữ ký số** ở [bài 08](08-digital-signatures.md). **Khác biệt quan trọng duy nhất:** nội dung tài liệu **có chứa public key**.

---

## 4. Quy trình XÁC MINH certificate phía client

```
   CLIENT (browser)                                                      WEBSITE của Mario
        │ ── kết nối an toàn (HTTPS) ──────────────────────────────────────►│
        │ ◄── 📜 CERTIFICATE (tải về máy client) ──────────────────────────│
        │
   ① Xem certificate do CA nào ký
   ② Lấy 🔓 PUBLIC KEY của CA đó ── từ kho Root CA cài sẵn trong HỆ ĐIỀU HÀNH
   ③ Giải mã chữ ký CA ⇒ HASH B
   ④ Tự tính hash(định danh + thời hạn + public key) ⇒ HASH A
   ⑤ HASH A == HASH B ?
        ├─ ✅ Khớp     ⇒ thông tin trong certificate ĐÚNG như CA đã xác nhận
        │               ⇒ TIN CA ⇒ TIN certificate ⇒ TIN public key thuộc về Mario
        │               ⇒ kiểm tra thêm: website đang kết nối có KHỚP thông tin trong cert?
        └─ ❌ Không khớp ⇒ certificate bị giả mạo/sửa đổi ⇒ ⚠️ CẢNH BÁO
```

### Bước 1: Tải certificate
- Client kết nối tới website và muốn tạo **kết nối an toàn**.
- **Việc đầu tiên:** certificate được **tải về máy client**.

### Bước 2: Xác minh chữ ký của CA
- Muốn xác minh chữ ký số thì **cần public key của người ký**. Ở đây người ký là **CA**, nên cần **public key của CA**.
- **May mắn:** với tất cả **CA nổi tiếng**, gọi là **Root CA** (CA gốc), **public key của chúng đã được cài sẵn trong hệ điều hành**.
  - **Browser** dùng được.
  - **Client khác** muốn kết nối an toàn cũng dùng được.
- Client:
  1. Xem certificate do **CA nào ký**.
  2. Lấy **public key của CA** đó.
  3. **Giải mã chữ ký** và thu được **hash** mà CA đã mã hóa.
  4. **Tự tính hash** toàn bộ thông tin trong certificate.
  5. **So sánh** hai hash.

### Bước 3: Kết luận

| Hai hash | Kết luận |
|----------|----------|
| ✅ **Khớp** | Thông tin trong certificate **đúng như CA đã ký** |
| ❌ **Không khớp** | Certificate đã bị **sửa đổi hoặc giả mạo** |

### Chuỗi niềm tin (Trust)

```
  Client TIN CA  ──►  CA đã XÁC MINH thông tin của Mario (tên, tổ chức, địa chỉ...) rồi mới ký
                 ──►  chữ ký CA HỢP LỆ trên certificate
                 ──►  Client TIN certificate
                 ──►  Client TIN public key trong certificate thuộc về Mario ✅
```

- **CA đã làm công việc xác minh** các chi tiết (tên, tổ chức, địa chỉ, quốc gia...). Chỉ khi đó CA mới đưa chúng vào certificate và ký.
- Client **tin CA**, nên cũng **tin certificate** do CA ký, sau khi đã **xác minh chữ ký khớp nội dung**.
- 👉 Public key được **giao cho client**, và client **xác minh được ai là chủ sở hữu**.
- Client cũng kiểm tra **website hoặc hệ thống đang kết nối** có **khớp với thông tin trong certificate** hay không.

---

## 5. Cảnh báo trên browser

Browser hiển thị **cảnh báo** "trang web không an toàn" khi:

| Tình huống | Ví dụ |
|------------|-------|
| Certificate **không hợp lệ** | Chữ ký không khớp, CA không được tin cậy, tên miền không khớp |
| Certificate **đã hết hạn** | Quá ngày "valid to" |
| **Không có certificate** | Trang chỉ dùng HTTP |

```
  ┌─────────────────────────────────────────────────────┐
  │ ⚠️  Your connection is not private                  │
  │     Kết nối của bạn không phải là kết nối riêng tư   │
  │     NET::ERR_CERT_DATE_INVALID                      │
  └─────────────────────────────────────────────────────┘
```

---

## 6. Vai trò của certificate

> **Certificate là cơ chế quan trọng để public key encryption hoạt động được trong thực tế**, và là **xương sống** của việc tạo **kết nối an toàn với SSL/TLS**.

| Vấn đề ở [bài 06](06-ssl-tls-progress-recap.md) | Certificate giải quyết |
|----------------------------|------------------------|
| ❓ Server chứng minh mình là thật bằng cách nào? | Certificate được **CA đáng tin** ký, xác nhận **danh tính** server |
| ❓ Server chuyển public key an toàn ra sao? | Public key **nằm trong certificate**, được **bảo vệ bởi chữ ký CA**. Sửa đổi sẽ bị phát hiện |

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Chuẩn X.509:** certificate trên web theo chuẩn **X.509 v3**. Các trường chính:
>   - `Subject`: chủ sở hữu. `Issuer`: CA cấp.
>   - `Serial Number`.
>   - `Validity` (`Not Before` / `Not After`).
>   - `Subject Public Key Info`.
>   - `Signature Algorithm` (ví dụ `sha256WithRSAEncryption`).
>   - Phần **Extensions**, quan trọng nhất là **SAN (Subject Alternative Name)**: danh sách **tên miền** mà certificate hợp lệ, ví dụ `example.com`, `*.example.com`. Browser kiểm tra **tên miền đang truy cập có nằm trong SAN** không. Đây chính là bước "website có khớp thông tin trong certificate" của bài giảng.
> - **CSR (Certificate Signing Request):** thực tế Mario không gửi "thông tin + public key" rời rạc. Mario tạo một **CSR** chứa thông tin và public key, **ký CSR bằng private key** của mình để chứng minh **thật sự sở hữu** private key. ⚠️ **Private key không bao giờ gửi cho CA.**
>   ```bash
>   openssl req -new -newkey rsa:2048 -nodes -keyout mario.key -out mario.csr
>   ```
> - **Ba mức xác minh:**
>
>   | Mức | CA xác minh | Ghi chú |
>   |-----|-------------|---------|
>   | **DV** (Domain Validation) | Chỉ **quyền kiểm soát tên miền** | Nhanh, rẻ hoặc miễn phí, ví dụ **Let's Encrypt** qua giao thức ACME |
>   | **OV** (Organization Validation) | Thêm **thông tin tổ chức** | |
>   | **EV** (Extended Validation) | Xác minh **pháp lý chặt chẽ** | |
>
>   Bài giảng mô tả gần với OV/EV, vì CA xác minh tên, tổ chức, địa chỉ.
> - **Kho Root CA:** ngoài hệ điều hành (Windows Certificate Store, macOS Keychain), một số browser có **kho riêng**: Firefox dùng NSS, Chrome dùng Chrome Root Store. **Java** cũng có kho riêng (`cacerts`). Đây là nguồn lỗi kinh điển "PKIX path building failed" khi gọi HTTPS từ app Java.
> - **Root CA thường không ký trực tiếp certificate cho website.** Nó ký cho **Intermediate CA** (CA trung gian), và Intermediate CA mới ký cho website. Đây là **chuỗi certificate (certificate chain)**, có lẽ sẽ học ở bài sau.
> - **Thu hồi certificate (Revocation):** nếu private key bị lộ trước khi hết hạn, CA **thu hồi** certificate qua **CRL** (danh sách thu hồi) hoặc **OCSP** (truy vấn trạng thái trực tuyến).
> - **Thời hạn certificate ngày càng ngắn:** hiện tối đa khoảng **398 ngày**. Let's Encrypt cấp **90 ngày**. CA/Browser Forum đã thông qua lộ trình giảm dần xuống **47 ngày** (đến 2029). 👉 Phải **tự động gia hạn** (ACME, cert-manager trên Kubernetes). Certificate hết hạn là một trong những **nguyên nhân sự cố production phổ biến nhất**.
> - **Self-signed certificate:** tự ký bằng private key của chính mình, không qua CA. Dùng cho môi trường dev/test hoặc nội bộ (kèm CA nội bộ). Browser sẽ cảnh báo vì không có trong kho tin cậy.
> - **Xem certificate thật:** bấm biểu tượng 🔒 trên thanh địa chỉ browser và chọn xem certificate. Hoặc dùng lệnh `openssl s_client -connect example.com:443 -showcerts`.

---

## 💡 Ý chính

> - **Certificate** là **tài liệu chứa public key**, giúp giao public key **một cách đáng tin cậy**. Nó **không phải** cơ chế vận chuyển: SSL/TLS mới là thứ chở nó đi.
> - **Nội dung certificate:** **thông tin định danh** chủ sở hữu, **thời hạn hiệu lực**, **public key**, và **chữ ký số của CA**.
> - **Cấp:**
>   1. Chủ sở hữu **tự sinh cặp key** và gửi **thông tin định danh cùng public key** cho **CA**.
>   2. CA **xác minh**, thêm thời hạn, **hash rồi ký bằng private key của CA**.
> - **Xác minh:**
>   1. Client tải certificate.
>   2. Lấy **public key của Root CA** (cài sẵn trong hệ điều hành).
>   3. Giải mã chữ ký và **so hash**. Khớp thì tin certificate, và tin public key thuộc về đúng chủ.
>   4. Kiểm tra website có **khớp** thông tin trong certificate.
> - Certificate **không hợp lệ, hết hạn, hoặc không có** thì browser **cảnh báo**.
> - Certificate là **xương sống** của kết nối an toàn **SSL/TLS**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "they are called as **route** certifying authorities" | **root** certifying authorities (**Root CA**) | Đồng âm route/root |
| "that hash will be encrypted by **CS** private key" | by **CA's** private key | Lỗi nhận dạng |
| "owned by a person **call** Mario Rossi" | **called** | Thiếu "-ed" |
| "the information identifying information of its owner **of public keys owner**" | identifying information of the **public key's owner** | Ngập ngừng |
| "the person who has signed the **digital this** certificate" | signed **this digital** certificate | Đảo trật tự |
| "or **is there no** certificates" | or **there is no** certificate | Đảo trật tự |
| "Mario Rossi has provided **two information**" | **two pieces of information** | "Information" không đếm được |
| "public keys **pre-installed in our operating system**" | trong **hệ điều hành** **hoặc kho riêng của browser/runtime** | Chưa đầy đủ. Xem phần bổ sung |
| "**certifying** authority" | thường gọi là **Certificate Authority** (CA) | Cả hai cách gọi đều gặp. "Certificate Authority" phổ biến hơn |
