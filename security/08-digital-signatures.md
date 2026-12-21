# 08. Chữ ký số (Digital Signatures)

> Đã hiểu [Hashing (bài 07)](07-hashing.md), giờ ta đủ nền tảng để hiểu **chữ ký số**. Hiểu chữ ký số xong thì sẽ hiểu được **chứng chỉ số (certificate)**, vì bên trong certificate **dùng chữ ký số**.

---

## 1. Chữ ký số là gì?

> **Chữ ký số** là cách **xác minh tính xác thực (authenticity)** và **tính toàn vẹn (integrity)** của một **thông điệp hoặc tài liệu**.

### So sánh với chữ ký tay

| | Chữ ký tay trên giấy | Chữ ký số |
|---|---|---|
| Ký trên | Tài liệu **giấy** | Tài liệu **số** (PDF, email, file, message...) |
| Cho biết **ai đã ký** | ✅ | ✅ |
| Cho biết nội dung **không bị sửa sau khi ký** | ✅ | ✅ |

👉 Chữ ký số phục vụ **đúng mục đích** như chữ ký tay, chỉ khác là dùng cho **tài liệu số**.

### Người ký muốn gửi kèm hai cam kết

Người ký muốn gửi tài liệu cho người khác **kèm theo hai cam kết**:
1. **Ai** là người đã ký tài liệu này.
2. Nội dung **không bị sửa đổi (tamper)** **sau khi ký**:
   - Mọi chỉnh sửa (nếu có) đều diễn ra **trước** khi ký.
   - **Sau khi ký**, tài liệu **không hề thay đổi**.

---

## 2. Quy trình KÝ (Signing)

```
  NGƯỜI KÝ (Signer) – giữ 🔐 PRIVATE KEY
  ┌──────────────────────┐
  │  📄 TÀI LIỆU GỐC     │──────────────────────────────────────────────┐
  │  (plain, KHÔNG mã    │                                              │
  │   hóa)               │                                              │
  └──────────┬───────────┘                                              │
             │ ① hash (ví dụ SHA-256)                                   │
             ▼                                                          │
      #️⃣ HASH CODE                                                      │
             │ ② mã hóa bằng 🔐 PRIVATE KEY của người ký                 │
             ▼                                                          ▼
      ✍️ CHỮ KÝ SỐ (= hash đã mã hóa)  ──────③ ghép lại──────►  ┌────────────────────────────┐
                                                               │ 📦 TÀI LIỆU ĐÃ KÝ           │
                                                               │  • Nội dung gốc (plain)    │
                                                               │  • Chữ ký số (hash mã hóa) │
                                                               │  • (Certificate – tạm bỏ   │
                                                               │     qua, chứa public key)  │
                                                               └────────────────────────────┘
                                                                         │ ④ gửi
                                                                         ▼
                                                                   NGƯỜI NHẬN
```

| Bước | Hành động |
|------|-----------|
| **①** | Người ký **tạo hash** của **toàn bộ** tài liệu hoặc thông điệp |
| **②** | Người ký dùng **private key** của mình để **mã hóa hash code** đó. Kết quả chính là **chữ ký số** |
| **③** | **Ghép** tài liệu gốc và chữ ký thành **một tài liệu duy nhất**, ví dụ một **file PDF** chứa nội dung gốc cùng chữ ký đã mã hóa |
| **④** | **Gửi** cho người nhận |

### ⚠️ Lưu ý quan trọng: **nội dung KHÔNG được mã hóa**

- Nội dung tài liệu vẫn là **văn bản thường (plain)**. Nó **không phải bí mật** cần giấu ai.
- Mục đích **duy nhất** của chữ ký là cho người nhận biết:
  - tài liệu **không bị sửa** sau khi ký,
  - **ai** là người gửi, người khởi tạo hay người ký.
- 👉 Ta **chỉ ký (mã hóa) hash code**, **không** mã hóa nội dung.

> 💡 Chữ ký số giải quyết **Integrity + Authenticity**, **không** giải quyết **Confidentiality**. Muốn giữ bí mật thì phải **mã hóa riêng** (như [bài 05](05-secure-communication-ssl-tls.md)).

### Về Certificate trong tài liệu đã ký (tạm bỏ qua)

- Tài liệu đã ký thường kèm thêm một **certificate**.
- Khi xác minh, người nhận **cần public key** của người ký để giải mã chữ ký. **Certificate là cách cung cấp public key đó**. Sẽ học ở bài sau.
- **Tạm thời** giả định người nhận **đã có sẵn public key** của người ký. Khi đó tài liệu đã ký chỉ gồm **hai thứ**:
  1. **Nội dung** tài liệu.
  2. **Hash đã mã hóa** của tài liệu (chữ ký).

---

## 3. Quy trình XÁC MINH (Verification)

```
  NGƯỜI NHẬN (Receiver) – có 🔓 PUBLIC KEY của người ký
                         📦 TÀI LIỆU ĐÃ KÝ
                                │ ① tách ra
               ┌────────────────┴─────────────────┐
               ▼                                  ▼
       📄 NỘI DUNG                         ✍️ CHỮ KÝ (hash đã mã hóa)
               │ ② TỰ TÍNH hash                  │ ③ giải mã bằng 🔓 PUBLIC KEY của người ký
               │   (dùng hàm hash ghi trong       │    ├─ giải mã ĐƯỢC  ⇒ ✅ đúng người đó đã ký
               │    header của chữ ký)            │    └─ KHÔNG được    ⇒ ❌ không phải người đó ký
               ▼                                  ▼
          #️⃣ HASH A                           #️⃣ HASH B
               └───────────────┬──────────────────┘
                               ▼
                      ④ SO SÁNH:  HASH A == HASH B ?
                       ├─ KHỚP      ⇒ ✅ nội dung KHÔNG bị sửa sau khi ký
                       └─ KHÔNG KHỚP ⇒ ❌ tài liệu ĐÃ BỊ SỬA sau khi ký
```

### Bước ①: Tách tài liệu đã ký thành hai phần
- **Nội dung** tài liệu.
- **Hash đã mã hóa** (chữ ký).

### Bước ②: **Tự tính** hash của nội dung (độc lập)
- Nếu tài liệu **không bị sửa**, hash này **phải giống** hash người ký đã tính.
- Nếu tài liệu **đã bị sửa**, người nhận **không thể** ra cùng hash.
- **Dùng hàm hash nào?** Thông tin này **đi kèm trong chữ ký**, nằm ở **header của chữ ký**, và **không bị mã hóa**.

### Bước ③: Giải mã chữ ký bằng **public key của người ký**
- Public key có thể lấy:
  - từ **certificate** gửi kèm tài liệu, hoặc
  - từ **một kênh độc lập** khác.
- Dù lấy từ đâu, **chỉ đúng public key đó** mới giải mã được chữ ký:
  - **Không giải mã được** nghĩa là người sở hữu public key này **không phải** người đã ký.
  - **Giải mã được** nghĩa là người ký **chính là chủ sở hữu** public key này. 👉 **Xác lập được ai đã ký.**
- Giải mã xong thì thu được **một giá trị hash**.

### Bước ④: So sánh hai giá trị hash
- Giờ có **hai hash**:
  - **Hash A:** tự tính từ nội dung tài liệu.
  - **Hash B:** thu được khi giải mã chữ ký.

| Kết quả | Kết luận |
|---------|----------|
| **A == B** | ✅ Nội dung **không bị sửa**, vẫn **y như lúc ký** |
| **A ≠ B** | ❌ Tài liệu **đã bị sửa sau khi ký** |

---

## 4. Các mục tiêu bảo mật mà chữ ký số đạt được

| Mục tiêu | Vì sao đạt được |
|----------|-----------------|
| 🛡️ **Integrity** (toàn vẹn) | Hash tự tính **khớp** hash trong chữ ký, nên nội dung không bị sửa |
| 🪪 **Authenticity** (xác thực) | Public key của người X **giải mã được** chữ ký, nên **X đã ký** |
| ✋ **Non-repudiation** (chống chối bỏ) | Người ký **không thể nói** "tôi không ký", vì chữ ký **chỉ mở được bằng public key của họ**, tức chỉ private key của họ mới tạo ra được |

> Ở bài này, **non-repudiation** được định nghĩa **đúng nghĩa**: người ký **không thể chối bỏ**. So sánh với [bài 04](04-public-key-encryption.md), nơi khái niệm này bị gộp với integrity.

---

## 5. Đặt cạnh các khái niệm trước

```
  Hashing (bài 07)              ──►  phát hiện SỬA ĐỔI           (integrity)
  Private key mã hóa (bài 04)   ──►  chứng minh AI tạo ra        (authenticity, non-repudiation)
  ─────────────────────────────────────────────────────────────────────────────
  CHỮ KÝ SỐ = hash(tài liệu) + mã hóa hash bằng private key
            ⇒ vừa nhẹ (chỉ ký vài chục byte hash thay vì cả file lớn)
            ⇒ vừa đạt cả integrity + authenticity + non-repudiation
```

**Vì sao ký hash mà không ký cả tài liệu?** Thuật toán bất đối xứng **chậm** và **giới hạn kích thước** dữ liệu (xem [bài 04](04-public-key-encryption.md)). Hash thì **nhỏ và cố định** (ví dụ 32 byte với SHA-256), dù tài liệu có lớn đến đâu.

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **"Mã hóa hash bằng private key" là mô hình trực quan.** Nó gần đúng với **RSA** (PKCS#1 v1.5). Các thuật toán khác như **ECDSA** và **Ed25519** **không hề "mã hóa"** gì cả: chúng dùng phép toán ký và xác minh riêng. Nên hiểu chính xác là **"Sign"** (ký) và **"Verify"** (xác minh), không phải encrypt/decrypt. Thuật toán ký phổ biến: **RSA-PSS**, **ECDSA**, **Ed25519**.
> - **Non-repudiation chỉ vững khi private key thật sự chỉ người ký nắm giữ.** Vì vậy chữ ký số pháp lý thường lưu private key trong **USB token, smart card hoặc HSM**: key **không xuất ra được**, phải có PIN mới ký được. Lộ private key thì bất kỳ ai cũng "ký thay" được.
> - **Dấu thời gian (Timestamping):** để chứng minh tài liệu **được ký vào thời điểm nào**, và để chữ ký vẫn hợp lệ cả sau khi certificate hết hạn, người ta dùng **TSA (Time Stamping Authority)** đóng dấu thời gian lên chữ ký.
> - **Ứng dụng thực tế:**
>   - **Ký PDF:** chuẩn PAdES.
>   - **Email:** S/MIME, PGP.
>   - **Code signing:** ký file cài đặt và ứng dụng, để Windows hay macOS biết phần mềm từ đâu và chưa bị sửa.
>   - **Git commit signing.**
>   - **JWT** ký bằng RS256/ES256 (sẽ học sau).
>   - **Hóa đơn điện tử, kê khai thuế, hợp đồng điện tử.**
> - **Tại Việt Nam:** chữ ký số có giá trị pháp lý theo **Luật Giao dịch điện tử 2023**, sử dụng certificate do các **tổ chức cung cấp dịch vụ chứng thực chữ ký số** được cấp phép phát hành. Phần **"tổ chức chứng thực" (CA)** chính là nội dung bài sau.

---

## 💡 Ý chính

> - **Chữ ký số** là phiên bản số của chữ ký tay: xác minh **ai đã ký** và **nội dung không bị sửa sau khi ký**.
> - **Ký:**
>   1. **Hash** tài liệu.
>   2. **Mã hóa hash bằng private key** của người ký, được **chữ ký**.
>   3. **Ghép** nội dung gốc (**không mã hóa**) với chữ ký (và certificate), rồi gửi đi.
> - **Xác minh:**
>   1. Tách ra nội dung và chữ ký.
>   2. **Tự tính hash** nội dung (hàm hash lấy từ header chữ ký).
>   3. **Giải mã chữ ký bằng public key** người ký. Giải mã được thì đúng người ký.
>   4. **So sánh hai hash.** Khớp thì không bị sửa.
> - Đạt được **Integrity, Authenticity, Non-repudiation**. Chữ ký số **không** đảm bảo bí mật nội dung.
> - **Public key** của người ký được cung cấp qua **certificate**, chủ đề của bài tiếp theo.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "**tempered**" (nhiều chỗ) | **tampered** | Đồng âm temper/tamper. "Tamper" là sửa trái phép |
| "physical signatures that **established** the validity" | that **establish** | Thì hiện tại |
| "They **established** these properties" | They **establish** | Thì hiện tại |
| Nhiều câu **bị lặp hai lần** ("its private key to encrypt this hash code", "and the encrypted hash of the document", "So if this key is able to open this signature"...) | | Lỗi lặp dòng của transcript, đã bỏ |
| "So there is **one this additional thing**" | So there is **this one additional thing** | Đảo trật tự từ |
| "the person who has signed this document is the person **who has to whom** this public key belongs" | ...is the person **to whom** this public key belongs | Ngập ngừng |
| "it will split **these two information**" | split **these two pieces of information** | "Information" không đếm được |
