# 04. Mã hóa khóa công khai (Public Key Encryption)

> Bài này giải thích **Public Key Encryption là gì**. Các bài sau sẽ dùng nó để **trao đổi thông điệp an toàn** và **khắc phục giới hạn** của [Symmetric Key Encryption (bài 03)](03-symmetric-key-encryption.md), tức là bài toán chia sẻ khóa.

---

## 1. Tên gọi và ý tưởng cốt lõi

Public Key Encryption còn được gọi là:
- **Asymmetric Key Encryption** (mã hóa khóa **bất đối xứng**)
- **Public-Private Key Encryption** (mã hóa khóa công khai và bí mật)

**Vì sao "bất đối xứng"?** Vì không dùng **một** key cho cả mã hóa và giải mã, mà dùng **hai key khác nhau**:

| Key | Vai trò |
|-----|---------|
| 🔓 **Public Key** (khóa công khai) | **Chia sẻ cho cả thế giới** |
| 🔐 **Private Key** (khóa bí mật) | **Không chia sẻ với ai**, chỉ chủ sở hữu giữ |

- Hai key này **rất giống symmetric key** ở bài trước.
- **Khác biệt duy nhất:** chúng được **tạo ra từ cùng một thông tin**, và **tạo thành một cặp (key pair)**.

---

## 2. Ví dụ trực quan: tờ tiền bị xé đôi

```
           TỜ TIỀN GỐC                    XÉ ĐÔI                       GHÉP LẠI
      ┌──────────────────┐         ┌────────┐ ┌─────────┐         ┌──────────────────┐
      │   💵  100.000     │   ──►   │  💵 10 │ │ 0.000   │   ──►   │   💵  100.000  ✅ │
      │   Serial: AB123  │         │  AB1   │ │   23    │         │   Serial: AB123  │
      └──────────────────┘         └────────┘ └─────────┘         └──────────────────┘
                                    Mảnh 1      Mảnh 2
                                   (Public)   (Private)

      Mảnh 1 (tờ AB123) + Mảnh từ tờ KHÁC (XY999)  ──►  ❌ KHÔNG ghép được
```

- Xé đôi một tờ tiền thì được **hai mảnh**.
- **Ghép hai mảnh đó lại** thì được tờ tiền ban đầu.
- Nếu lấy một mảnh từ **tờ tiền khác** thì **không ghép được**.
- 👉 Hai mảnh phải đến từ **cùng một tờ gốc** thì mới **tạo thành cặp**.

**Public key và private key cũng y như vậy:** chúng **xuất phát từ cùng một thông tin** và **tạo thành một cặp**.

---

## 3. Lưu ý: key nào là "public", key nào là "private"?

- Về bản chất, **không có gì đặc biệt** ở public key hay private key.
- Khi tạo hai key từ cùng một thông tin, **key nào cũng có thể được chỉ định** làm public hoặc private.
- Nhưng **một khi đã chỉ định** thì phải dùng đúng vai trò:

| Đã chỉ định là | Cách dùng |
|----------------|-----------|
| **Private key** | **Không bao giờ chia sẻ** với bất kỳ ai |
| **Public key** | **Chia sẻ với cả thế giới** |

> ⚠️ Xem phần bổ sung: trong các thuật toán thực tế (RSA, ECC), hai key **không hoàn toàn hoán đổi được** như lời giảng.

---

## 4. Tính chất 1: Mã hóa bằng **Public Key**, giải mã bằng **Private Key** → **Bí mật (Confidentiality)**

```
   AI CŨNG ĐƯỢC (có public key của An)                          CHỈ AN (giữ private key)
  ┌─────────────────┐                                         ┌─────────────────┐
  │ "Lương: 50tr"   │──mã hóa bằng──► "k#8Lp!2x..." ─────────►│──giải mã bằng──►│ "Lương: 50tr" ✅
  │                 │  🔓 PUBLIC KEY                           │  🔐 PRIVATE KEY │
  └─────────────────┘  của An                  ▲              │  của An         │
                                               │              └─────────────────┘
                              👤 Kẻ khác có PUBLIC KEY của An cũng
                                 KHÔNG giải mã được ❌ (public key không giải mã
                                 được thứ do chính nó mã hóa)
```

1. Lấy **plain text**, **mã hóa bằng public key** và được **encrypted text**.
2. Encrypted text này **chỉ giải mã được bằng private key tương ứng**:
   - private key phải **đúng cặp** với public key đã dùng;
   - **không thể** giải mã bằng **chính public key** đã dùng để mã hóa. Nếu làm được thì đó lại là mã hóa đối xứng.
3. 👉 **Chỉ người giữ private key** mới giải mã được.

**Ý nghĩa:**
- **Bất kỳ ai** cũng có thể lấy public key của một người để mã hóa thông điệp.
- **Chỉ chủ sở hữu** public key đó (người **giữ private key tương ứng**) mới giải mã được.
- 👉 Đảm bảo **chỉ người nhận đích thực** truy cập được dữ liệu.

---

## 5. Tính chất 2: Mã hóa bằng **Private Key**, giải mã bằng **Public Key** → **Xác thực và Toàn vẹn**

Giờ **đảo ngược** cách dùng key:

```
   CHỈ AN (giữ private key)                                   AI CŨNG ĐƯỢC (có public key của An)
  ┌─────────────────┐                                         ┌──────────────────────────────┐
  │ "Tôi đồng ý     │──mã hóa bằng──► "Zq7!mR..." ───────────►│──giải mã bằng 🔓 PUBLIC KEY──►│
  │  hợp đồng"      │  🔐 PRIVATE KEY                          │  của An                       │
  └─────────────────┘  của An                                 │  ⇒ "Tôi đồng ý hợp đồng" ✅   │
                                                              │  ⇒ CHẮC CHẮN do An gửi        │
                                                              │  ⇒ nội dung KHÔNG bị sửa      │
                                                              └──────────────────────────────┘
```

1. **Mã hóa plain text bằng private key**.
2. Encrypted text **chỉ giải mã được bằng public key tương ứng**.

**Ý nghĩa:**
- **Chỉ người giữ private key** mới **tạo** được thông điệp này.
- **Bất kỳ ai có public key** đều **giải mã được**.
- Ví dụ: mọi người dùng **public key của tôi** để giải mã thông điệp. Họ biết rằng **chỉ tôi** mới có thể tạo ra thông điệp này bằng private key của tôi. Từ đó suy ra:
  - ✅ **Chính tôi** là người gửi, tức **danh tính người gửi được xác lập**.
  - ✅ **Thông điệp không bị sửa đổi**, tức **toàn vẹn dữ liệu được đảm bảo**. Nếu ai đó **sửa (tamper)** thông điệp thì sẽ **không giải mã đúng** được bằng public key của tôi.

---

## 6. Tổng kết: các mục tiêu bảo mật đạt được

| Mục tiêu | Cách đạt được | Ghi chú |
|----------|---------------|---------|
| 🔒 **Privacy / Confidentiality** (bí mật) | Mã hóa bằng **public key** của người nhận, chỉ **private key** của người nhận giải được | Symmetric key **cũng làm được**, nhưng **khó chia sẻ bí mật** với người không đáng tin. Public key thì **chia sẻ cho bất kỳ ai** được, kể cả người không đáng tin ✅ |
| 🪪 **Authentication** (xác thực) | Mã hóa bằng **private key** của người gửi, ai cũng giải được bằng **public key** | **Chứng minh danh tính người gửi** |
| 🛡️ **Integrity / Non-repudiation** (toàn vẹn / chống chối bỏ) | Như trên | Dữ liệu **nhận được đúng như người gửi đã gửi**, không bị sửa |

```
  Tính chất 1:  mã hóa bằng PUBLIC key (người NHẬN)  →  giải mã bằng PRIVATE key (người NHẬN)  ⇒ 🔒 Confidentiality
  Tính chất 2:  mã hóa bằng PRIVATE key (người GỬI)  →  giải mã bằng PUBLIC key (người GỬI)    ⇒ 🪪 Authentication + 🛡️ Integrity
```

> 💡 **Điểm mấu chốt so với symmetric key:** **Public key có thể phát cho cả thế giới**, cả người đáng tin lẫn không đáng tin, mà **không làm lộ bí mật**. Bí mật (private key) **không bao giờ rời khỏi chủ sở hữu**. Bài toán chia sẻ khóa của [bài 03](03-symmetric-key-encryption.md) được giải quyết.

Bài tiếp theo sẽ học cách dùng public key encryption để **trao đổi thông điệp** giữa các hệ thống phần mềm, hoặc giữa hệ thống với user.

---

> 📝 **Bổ sung, ngoài bài giảng:** Một số điểm cần **chính xác hóa** so với lời giảng.
> - **"Non-repudiation" (chống chối bỏ)** đúng nghĩa là **người gửi không thể chối** rằng mình đã gửi thông điệp, vì chỉ họ có private key. Bài giảng gộp nó với "dữ liệu không bị sửa". Cái đó thực ra là **Integrity** (toàn vẹn). Hai khái niệm liên quan nhưng **khác nhau**.
> - **"Mã hóa bằng private key" trong thực tế là ký số (digital signature).** Người ta **không mã hóa toàn bộ thông điệp** bằng private key. Thay vào đó:
>   1. Tính **hash** của thông điệp.
>   2. **Ký** hash đó bằng private key.
>   3. Người nhận dùng public key để **xác minh chữ ký** với hash tự tính.
>
>   Việc phát hiện sửa đổi đến từ **hash không khớp**. RSA thuần "giải mã được hay không" **không tự đảm bảo** phát hiện sửa đổi. Phần **chữ ký số** có lẽ sẽ được học ở bài sau.
> - **Hai key không hoàn toàn hoán đổi được:**
>   - Với **RSA**, về toán học gần như đối xứng. Nhưng public exponent thường là số nhỏ cố định (65537), và từ private key **suy ra được** public key, không có chiều ngược lại.
>   - Với **ECC** (Elliptic Curve), private key là **một số**, public key là **một điểm trên đường cong**. Hai thứ **hoàn toàn khác loại**, nên không hoán đổi được.
> - **"Tạo từ cùng một thông tin":** ví dụ RSA sinh cặp key từ **hai số nguyên tố lớn bí mật** p và q. Độ an toàn dựa trên việc **phân tích thừa số** số rất lớn là cực khó.
> - **Thuật toán bất đối xứng phổ biến:**
>   - **RSA** (2048–4096 bit).
>   - **ECC**: ECDSA, **Ed25519** (để ký), **ECDH / X25519** (để trao đổi khóa).
>   - **Diffie–Hellman** (thỏa thuận khóa).
> - **Nhược điểm của public key:**
>   - **Chậm hơn symmetric hàng trăm đến hàng nghìn lần**.
>   - **Giới hạn kích thước** dữ liệu mã hóa được, ví dụ RSA 2048-bit chỉ mã hóa được khoảng 245 byte.
>
>   👉 Thực tế dùng **mã hóa lai (hybrid encryption)**: dùng public key để trao **symmetric key**, rồi dùng symmetric key mã hóa dữ liệu. Đây chính là cách **HTTPS/TLS** hoạt động.

---

## 💡 Ý chính

> - **Public Key Encryption** (Asymmetric) dùng **cặp key**: **public key** (chia sẻ cho mọi người) và **private key** (giữ bí mật). Hai key **sinh ra từ cùng một thông tin**, giống **hai nửa của một tờ tiền**.
> - **Public key mã hóa, private key giải mã:** chỉ người nhận đích thực đọc được, đạt **Confidentiality**.
> - **Private key mã hóa, public key giải mã:** chứng minh **ai là người gửi** (**Authentication**) và **dữ liệu không bị sửa** (**Integrity / Non-repudiation**).
> - **Ưu thế so với symmetric:** public key **chia sẻ thoải mái** cho cả người không đáng tin, nên giải quyết được **bài toán chia sẻ khóa**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "The only **different** being" | The only **difference** being | Lỗi từ loại |
| "nobody could have **tempered** with this message" (nhiều chỗ) | **tampered** | Đồng âm temper/tamper. "Tamper" là can thiệp, sửa trái phép |
| "**integrity** of the sender and the integrity of the data" | **identity** of the sender and the integrity of the data | Ngữ cảnh: xác lập **danh tính** người gửi |
| "how do we share **that secret's a bit tricky**" | **sharing that secret is a bit tricky** | Lỗi nhận dạng |
| "The data that we have **caught**" | the data that we have **got / received** | Lỗi nhận dạng |
| "only the intended recipient **have** access" | recipient **has** access | Chia động từ |
| "non-repudiation is that the data has not been tempered" | Đó là định nghĩa của **integrity**. **Non-repudiation** = người gửi **không thể chối bỏ** đã gửi | Giảng viên gộp hai khái niệm, xem phần bổ sung |
