# 03. Mã hóa khóa đối xứng (Symmetric Key Encryption)

> Muốn hiểu **network security**, trước hết phải hiểu **mã hóa (encryption)** hoạt động thế nào và đóng vai trò gì. Bài này học kiểu mã hóa đầu tiên: **mã hóa khóa đối xứng**, kèm **ưu điểm** và **giới hạn** của nó.

---

## 1. Bối cảnh: giao tiếp qua mạng công cộng

```
  ┌──────────┐                 PUBLIC INTERNET                 ┌─────────────────┐
  │ Browser  │ ◄─────────────────────────────────────────────► │ Web Application │
  │(external │          👤 👤 👤  ai có quyền truy cập          │ (của ta)        │
  │ client)  │              đường mạng đều đọc được dữ liệu     │                 │
  └──────────┘                                                 └─────────────────┘
```

- Một component của hệ thống (ở đây là **Web Application**) giao tiếp với một **client bên ngoài** (**Browser**).
  - Tình huống này cũng có thể xảy ra giữa **hai component nội bộ** (private) bất kỳ.
- Browser kết nối qua **Internet công cộng**:
  - **Bất kỳ ai** có quyền truy cập vào đường mạng giữa hai máy đều **có thể truy cập dữ liệu**.
  - Vì là mạng công cộng nên **gần như ai cũng** truy cập được.
- 👉 **Nhiệm vụ:** đảm bảo giao tiếp giữa browser và web application **luôn an toàn**.

---

## 2. Các khái niệm cơ bản

### 2.1. Key (Khóa) là gì?

- **Key** đơn giản là **một chuỗi ký tự**.
- Chuỗi này được **sinh ra (derive)** từ một số thông tin do **người tạo khóa** cung cấp.
- Key được dùng **cùng với một thuật toán mã hóa** để:
  - biến **plain text** (văn bản gốc) thành **encrypted text** (văn bản đã mã hóa),
  - và **ngược lại**.

### 2.2. Mã hóa và giải mã

```
                 ┌──────────────────────┐
  PLAIN TEXT ──► │ Thuật toán mã hóa     │ ──► CIPHER TEXT
  "password123"  │ (cipher algorithm)   │     "x9#Lq2@vR8..."
                 │        + 🔑 KEY       │     (encrypted text)
                 └──────────────────────┘

                 ┌──────────────────────┐
  CIPHER TEXT ─► │ Thuật toán giải mã    │ ──► PLAIN TEXT
  "x9#Lq2@vR8..."│        + 🔑 KEY       │     "password123"
                 └──────────────────────┘
```

| Thuật ngữ | Nghĩa |
|-----------|-------|
| **Plain text** | Văn bản gốc, đọc được |
| **Cipher text / Encrypted text** | Văn bản đã mã hóa, không đọc được |
| **Encryption / Cipher algorithm** | Thuật toán mã hóa |
| **Encrypt** | Mã hóa: plain text thành cipher text |
| **Decrypt** | Giải mã: cipher text thành plain text |

- Muốn **đọc** cipher text thì phải **giải mã (decrypt)** trước, và việc giải mã cũng **cần một key (cipher key)**.

### 2.3. Symmetric Key (Khóa đối xứng)

> Nếu dùng **CÙNG MỘT KEY** để **mã hóa** và **giải mã**, key đó gọi là **Symmetric Key** (khóa đối xứng).

```
        🔑 KEY A                         🔑 KEY A  (cùng một khóa)
           │                                │
  plain ──[mã hóa]──► cipher ──────► [giải mã]──► plain
```

---

## 3. Dùng Symmetric Key để bảo mật giao tiếp Client ↔ Server

```
  ┌──────────┐                                                   ┌─────────────────┐
  │ Browser  │   🔑 giữ KEY A                     🔑 giữ KEY A    │ Web Application │
  │          │                                                   │                 │
  │ "pass123"│──mã hóa──► "x9#Lq2@..." ──────────────────────────►│──giải mã──►     │
  │          │                  ▲                                │   "pass123" ✅  │
  │          │                  │ 👤 MITM chặn được,             │                 │
  │          │                  │    nhưng KHÔNG hiểu            │                 │
  │          │                                                   │                 │
  │ "OK" ✅  │◄──giải mã── "7Fk!pQ..." ◄────────────────mã hóa───│ "OK"            │
  └──────────┘                                                   └─────────────────┘
```

**Client gửi lên Server:**
1. Browser gửi thông tin bí mật, ví dụ **password**.
2. Browser **mã hóa** thông tin đó bằng symmetric key rồi gửi qua mạng.
3. **Kẻ đứng giữa** có thể lấy được thông tin **đã mã hóa**, nhưng **không hiểu được** vì nó đã được mã hóa.
4. Server **cũng giữ cùng key đó**, dùng nó để **giải mã** và **đọc thông tin một cách an toàn**.

**Server trả về Client:** làm tương tự. Server **mã hóa** bằng cùng key, client **giải mã** bằng cùng key.

### Ưu điểm

| ✅ | |
|---|---|
| **Đơn giản** | Cách làm rất trực tiếp |
| **Hiệu quả và nhanh** | Mã hóa và giải mã tốn ít tài nguyên |
| **Có ứng dụng thực tế** | Sẽ thấy được dùng ở đâu sau khi học public key |

---

## 4. Giới hạn: vấn đề chia sẻ khóa (Key Distribution Problem)

### Kịch bản

- Web application muốn giao tiếp an toàn với **nhiều client**.
- Các client **không phải client quen biết**: **bất kỳ ai** cũng có thể kết nối tới web application.
- 👉 Đây là **client không đáng tin (untrusted clients)**.

### Vấn đề

```
                                        ┌──────────────────┐
  👤 Client 1 (lạ) ◄── 🔑 KEY A ─────────│                  │
  👤 Client 2 (lạ) ◄── 🔑 KEY A ─────────│ Web Application  │
  😈 Kẻ xấu (cũng là "client") ◄─ 🔑 KEY A│  (bí mật = KEY A)│
  👤 Client N (lạ) ◄── 🔑 KEY A ─────────│                  │
                                        └──────────────────┘
        ⚠️ Bí mật đã phát cho TẤT CẢ mọi người ⇒ không còn là bí mật!
```

- Dùng symmetric key nghĩa là phải **chia sẻ key** (bí mật) cho **client không đáng tin**.
- Trường hợp ứng dụng chỉ có **rất ít client** và **tất cả đều đáng tin**: **có thể** chia sẻ key.
- Nhưng với **web application** có **rất nhiều client**, phần lớn **không đáng tin**:
  - **Không thể** chia sẻ bí mật cho client,
  - vì bí mật đó **có thể rơi vào tay bất kỳ ai**.

| Tình huống | Chia sẻ symmetric key? |
|------------|------------------------|
| Ít client, tất cả **đáng tin** | ✅ Được |
| Rất nhiều client, phần lớn **không đáng tin** (web app công khai) | ❌ **Không được** |

👉 Đây là **giới hạn** của symmetric key encryption. Giới hạn này sẽ được khắc phục bằng **Public Key Encryption** ở bài sau.

---

## 5. Symmetric key đã đạt được gì?

Dù có giới hạn, symmetric key encryption **đã đạt được một điều quan trọng**:

> ✅ **Privacy / Confidentiality** (tính riêng tư / bí mật) trong giao tiếp mạng an toàn.

- Ta đã có **cách trao đổi dữ liệu an toàn** giữa client và server.
- **Giới hạn duy nhất** còn lại: **làm sao chia sẻ key cho client**?

```
  Symmetric Key:   ✅ Bí mật dữ liệu (confidentiality)
                   ✅ Nhanh, hiệu quả
                   ❌ Chia sẻ key cho client lạ ⇒  ➜ cần PUBLIC KEY ENCRYPTION (bài sau)
```

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Thuật toán đối xứng phổ biến:**
>   - **AES** (Advanced Encryption Standard, khóa 128/256 bit) là chuẩn hiện nay. Nên dùng chế độ **AES-GCM**.
>   - **ChaCha20-Poly1305** hiệu quả trên thiết bị không có tăng tốc phần cứng AES.
>   - **DES / 3DES** đã **lỗi thời**, không nên dùng.
> - **Key thường được sinh ngẫu nhiên.** Bài giảng nói "derive từ thông tin người tạo cung cấp". Điều đó đúng khi key được **suy ra từ mật khẩu** qua hàm **KDF** (PBKDF2, scrypt, Argon2). Nhưng key mã hóa thực tế thường được sinh bằng **bộ sinh số ngẫu nhiên an toàn mật mã** (CSPRNG).
> - **Nguyên lý Kerckhoffs:** **thuật toán công khai**, chỉ có **key là bí mật**. An toàn phải nằm ở key, không phải ở việc giấu thuật toán.
> - **Thêm một vấn đề khi dùng chung key:** nếu mọi client dùng **cùng một key**, thì client này **giải mã được dữ liệu của client khác**. Còn nếu mỗi client một key riêng, thì với N client phải quản lý N key và **vẫn phải trao key qua kênh an toàn**. Bài toán gà và trứng.
> - **Mã hóa chỉ đảm bảo bí mật, không đảm bảo toàn vẹn.** Kẻ đứng giữa vẫn có thể **sửa** cipher text. Vì thế dùng **AEAD** (như AES-GCM), vừa mã hóa vừa kèm **mã xác thực (MAC)**.
> - **Spoiler:** trong **HTTPS/TLS**, dữ liệu thực tế vẫn được mã hóa bằng **symmetric key** (vì nhanh). Public key chỉ dùng để **trao đổi hoặc thỏa thuận symmetric key** một cách an toàn lúc bắt đầu kết nối. Symmetric key cũng là lựa chọn chính cho **mã hóa dữ liệu lưu trữ** (data at rest).

---

## 💡 Ý chính

> - **Key** là chuỗi ký tự, dùng cùng **thuật toán mã hóa** để biến plain text thành cipher text và ngược lại.
> - **Symmetric key** là **cùng một key** để **mã hóa và giải mã**.
> - Client và server cùng giữ key: dữ liệu trên mạng đã được mã hóa, nên **kẻ đứng giữa không hiểu được**. Ta đạt được **confidentiality**.
> - **Ưu điểm:** đơn giản, **nhanh, hiệu quả**.
> - **Giới hạn:** phải **chia sẻ key** cho client. Với web app có **rất nhiều client không đáng tin**, chia sẻ bí mật là **không thể**, vì bí mật sẽ lọt ra ngoài. Giải pháp là **Public Key Encryption** (bài sau).

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "in case of **symmetry** key" | **symmetric** key | Lỗi nhận dạng |
| "we can use same key to encrypt the **task**" | encrypt the **text** | Lỗi nhận dạng |
| "these are not trusted **lines**" | not trusted **clients** | Lỗi nhận dạng (lines/clients) |
| "we will again need a key **a** cipher key" | a key, **i.e.** a cipher key | Giảng viên nói lại cho rõ |
| "an application **where which** has very few clients" | an application **which** has... | Thừa "where" |
| "Key is ... derived from some information provided by the person who has created the key" | | Không sai, nhưng chưa đầy đủ: key thường được sinh **ngẫu nhiên**. Xem phần bổ sung |
