# 07. Hashing (Băm)

> Giống [symmetric encryption](03-symmetric-key-encryption.md) và [public/private key encryption](04-public-key-encryption.md), **hashing** cũng là một **thuật toán nền tảng (basic building block)** của mật mã học. Hashing được dùng **rất rộng rãi** trong **chữ ký số (digital signature)** và **chứng chỉ số (digital certificate)**, hai thứ ta sắp học.

---

## 1. Hashing là gì?

> **Hashing** là thuật toán nhận **một đoạn văn bản (text)** làm **đầu vào**, rồi biến nó thành một **mã băm (hash code)**.

```
  "The red fox jumps over the blue dog"
                 │
                 ▼
       ┌───────────────────┐
       │ Thuật toán HASH   │   (ví dụ SHA-256)
       └───────────────────┘
                 │
                 ▼
  12d6ae1b4a5c1c99ba6e4d60c22c42abe56d0e08b3111222880606a12a9b5aab   (256 bit = 64 ký tự hex)
```

> Các giá trị hash của câu "The red fox..." trong bài được **tính thật** bằng SHA-256.

- **Độ dài mã hash** tùy thuật toán: **128 bit, 160 bit, 256 bit, 512 bit**...
- **Đầu vào có thể dài tùy ý**: có thể là **file rất lớn**, mà vẫn sinh ra **một giá trị hash nhỏ**.
- Giá trị hash đóng vai trò như **"chữ ký" (signature / dấu vân tay) đại diện cho toàn bộ nội dung**.

---

## 2. Các tính chất đặc biệt của Hashing

### Tính chất 1: **Tất định (Deterministic)**: cùng đầu vào thì luôn cùng hash

- Băm **cùng một text** thì **luôn** ra **cùng một hash code**, miễn là **không đổi thuật toán**.

```
  "The red fox jumps over the blue dog"  ──SHA-256──►  12d6ae1b...9b5aab
  "The red fox jumps over the blue dog"  ──SHA-256──►  12d6ae1b...9b5aab   (lần nào cũng vậy)
```

### Tính chất 2: **Một chiều (One-way)**: không thể đảo ngược

```
  Text  ──────── hash ────────►  Hash code      ✅ dễ
  Text  ◄─────── ??? ──────────  Hash code      ❌ KHÔNG THỂ quay lại
```

- Từ **text** tính ra **hash code** được.
- Nhưng **biết hash code** thì **không thể suy ngược** ra nội dung gốc.

**Ứng dụng quan trọng: lưu password**

```
  User đăng ký password: "MatKhau@123"
        │ hash
        ▼
  DB lưu:  user=an, password_hash=<chuỗi hash>...   (KHÔNG lưu "MatKhau@123")

  Kẻ xấu đánh cắp DB ⇒ chỉ thấy hash ⇒ KHÔNG biết password gốc
  Đăng nhập: hash(password nhập vào) == password_hash trong DB?  ⇒ đúng thì cho vào
```

- Password được **chuyển thành hash code**, và **hash code được lưu** thay cho password.
- Nhìn vào hash code **không ai biết** password thật là gì.
- Phần này sẽ học kỹ hơn **sau** (Identity Management).

### Tính chất 3: **Hiệu ứng tuyết lở (Avalanche effect)**: thay đổi nhỏ thì hash hoàn toàn khác

- Chỉ **sửa một chút xíu** văn bản gốc, ví dụ đổi chính tả **"over" thành "ouer"** (V thành U):

```
  "The red fox jumps over the blue dog"  ──SHA-256──►  12d6ae1b4a5c1c99ba6e4d60c22c42abe56d0e08b3111222880606a12a9b5aab
  "The red fox jumps ouer the blue dog"  ──SHA-256──►  145fc9ac382dd6b4e7c012f6c9ec3dd03bdb0565f65d6c0c59f83b166c4f1c98
                     ▲                                  ▲
                 đổi 1 ký tự                       HOÀN TOÀN KHÁC
```

- Hash mới **hoàn toàn khác** hash cũ.
- Điều này **đúng cả với file rất lớn**: sửa **một ký tự** trong file nhiều GB cũng ra hash **khác hẳn**.

### Tổng hợp 3 tính chất

| # | Tính chất | Ý nghĩa |
|---|-----------|---------|
| 1 | **Thông điệp lớn thành digest nhỏ** (cố định, tất định) | Hash như "dấu vân tay" ngắn gọn của nội dung |
| 2 | **Một chiều** | Không suy ngược được nội dung gốc, nên hợp để **lưu password** |
| 3 | **Thay đổi nhỏ nhất thì hash hoàn toàn khác** | **Phát hiện mọi sửa đổi**, đảm bảo **toàn vẹn (integrity)** |

👉 Tiếp theo sẽ xem cách dùng hashing **trong chữ ký số và chứng chỉ số** để **đảm bảo toàn vẹn thông điệp**.

---

## 3. Các thuật toán Hashing

| Thuật toán | Độ dài | Tình trạng |
|------------|--------|-----------|
| **MD5** | 128 bit | ❌ **Có va chạm (collision)**: hai chuỗi **khác nhau** có thể ra **cùng hash**. Giảng viên nói "rất hiếm", nhưng lỗ hổng tồn tại, nên **hiện không còn dùng phổ biến** |
| **SHA-1** | 160 bit | ❌ **Cũng không còn dùng** |
| **SHA-2** (SHA-256, SHA-512) | 256 / 512 bit | ✅ **Được dùng phổ biến nhất hiện nay**. Có thể chọn 256 hoặc 512 bit |
| **SHA-3** | 224–512 bit | 🆕 Mới hơn, **chưa phổ biến lắm**, thế giới **đang dần chuyển sang** |

**Đánh đổi khi chọn số bit (theo bài giảng):** tăng số bit thì **hiệu năng thuật toán giảm** (xem phần bổ sung để biết sắc thái).

```
  Va chạm (collision) – vì sao nguy hiểm?
  "Hợp đồng chuyển 1 triệu"   ──MD5──►  abc123...
  "Hợp đồng chuyển 1 tỷ"      ──MD5──►  abc123...   ⚠️ CÙNG HASH!
  ⇒ Kẻ xấu có thể tráo văn bản mà chữ ký số (dựa trên hash) vẫn "hợp lệ"
```

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Tính chất thứ 4 quan trọng: Collision resistance (chống va chạm).** Phải **cực khó** tìm ra hai đầu vào khác nhau có cùng hash. Đây chính là thứ **MD5 và SHA-1 đã mất**.
> - **MD5 và SHA-1 hiện bị phá đến mức nào:**
>   - **MD5:** tạo va chạm **dễ dàng trong vài giây** trên máy thường, không phải "rất hiếm" như lời giảng. Năm 2008, các nhà nghiên cứu đã dùng va chạm MD5 để **làm giả một CA certificate**.
>   - **SHA-1:** Google và CWI công bố va chạm thực tế đầu tiên năm 2017 (**SHAttered**, hai file PDF khác nhau có cùng SHA-1). Các browser đã **ngừng chấp nhận certificate SHA-1** từ 2017.
>   - MD5 vẫn dùng được cho mục đích **không bảo mật**, ví dụ checksum phát hiện file hỏng do lỗi truyền.
> - **Về hiệu năng SHA-256 và SHA-512:** trên **CPU 64-bit**, **SHA-512 thường nhanh hơn SHA-256** (tính theo byte), vì nó xử lý khối 64-bit. Ngoài ra nhiều CPU có **lệnh tăng tốc phần cứng** cho SHA-256 (Intel SHA-NI, ARMv8). "Nhiều bit hơn thì chậm hơn" **không phải lúc nào cũng đúng**.
> - **SHA-3 không phải "bản thay thế bắt buộc":** SHA-2 **vẫn an toàn**. SHA-3 (thuật toán Keccak) được chuẩn hóa năm 2015 như một **phương án dự phòng** với cấu trúc khác hẳn, phòng khi SHA-2 bị phá. Ngoài ra còn **BLAKE2/BLAKE3**: rất nhanh và an toàn.
> - ⚠️ **Lưu password: KHÔNG dùng SHA-256 trần.** Hash nhanh nghĩa là kẻ tấn công **thử hàng tỷ password mỗi giây** (brute force), và có thể tra **rainbow table** (bảng hash dựng sẵn). Cách đúng:
>   - Dùng **salt**: chuỗi ngẫu nhiên riêng cho từng user, ghép vào password trước khi hash.
>   - Dùng **thuật toán hash chậm có chủ đích**: **Argon2** (khuyến nghị hàng đầu), **bcrypt**, **scrypt**, **PBKDF2**.
> - **Hashing khác Encryption:**
>
>   | | Hashing | Encryption |
>   |---|---------|-----------|
>   | Đảo ngược được? | ❌ Một chiều | ✅ Giải mã được (khi có key) |
>   | Cần key? | Không | Có |
>   | Độ dài output | Cố định | Tỷ lệ với đầu vào |
>   | Mục đích | Toàn vẹn, dấu vân tay, lưu password | Bí mật |
>
> - **HMAC** (Hash-based Message Authentication Code): hash **kèm một secret key**, ví dụ HMAC-SHA256. Dùng để vừa kiểm tra toàn vẹn vừa xác thực nguồn gửi giữa hai bên **cùng chia sẻ key**. Sẽ gặp lại khi học **JWT** (thuật toán HS256).
> - **Ứng dụng khác của hash:** kiểm tra file tải về (checksum), Git commit ID (SHA-1, đang chuyển sang SHA-256), blockchain, deduplication dữ liệu, và chính **hash partitioning / consistent hashing** đã học ở [scalability/20](../scalability/20-range-vs-hash-partitioning.md) (dùng hash không cần tính bảo mật).

---

## 💡 Ý chính

> - **Hashing** biến **text dài tùy ý** thành **hash code ngắn, cố định** (128/160/256/512 bit), giống "dấu vân tay" của nội dung.
> - **3 tính chất:**
>   1. **Cùng đầu vào thì luôn cùng hash.**
>   2. **Một chiều**, không suy ngược được, nên dùng để **lưu password**.
>   3. **Thay đổi một ký tự thì hash khác hoàn toàn**, nên **phát hiện mọi sửa đổi**.
> - **Thuật toán:**
>   - **MD5** có collision, đã bỏ.
>   - **SHA-1** đã bỏ.
>   - **SHA-2 (256/512)** là chuẩn hiện nay.
>   - **SHA-3** mới hơn, chưa phổ biến.
> - Hashing là nền tảng của **chữ ký số** và **chứng chỉ số** (bài sau), dùng để **đảm bảo toàn vẹn thông điệp**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "this hash **count**" / "this **hash count**" | hash **code** | Lỗi nhận dạng (count/code) |
| "if we make a **slight test** of change" | the **slightest** change | Lỗi nhận dạng |
| "a small digest, a small **cord**" | a small **code** | Lỗi nhận dạng |
| "So there is something which **is interest, which is of interest** to us" | which is of interest to us | Giảng viên tự sửa lời |
| "how we use hashing **and** digital signatures" | how we use hashing **in** digital signatures | Ngữ cảnh: dùng hashing **trong** chữ ký số |
| "these hash codes are used as passwords" | hash code được **lưu thay cho** password | Hash **không dùng làm** password, mà là thứ **được lưu** để so khớp |
| "MD5... collision... **although it is very rare**" | Va chạm MD5 hiện **tạo được dễ dàng** | Thông tin đã lỗi thời. Xem phần bổ sung |
| "If we increase the number of bits..., the performance goes down" | Không phải lúc nào cũng đúng | SHA-512 thường nhanh hơn SHA-256 trên CPU 64-bit. Xem phần bổ sung |
