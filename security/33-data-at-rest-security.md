# Bài 33: Bảo mật dữ liệu lưu trữ (Data at Rest)

> Sang phần mới: **bảo mật dữ liệu**. **Data at rest** là dữ liệu **đang nằm yên** trong database, tức dữ liệu đã được **lưu (persist)** vào DB. Làm sao bảo vệ nó?
>
> (Đối lập với **data in transit**, dữ liệu đang di chuyển trên mạng, đã được bảo vệ bằng **TLS** ở [bài 05](05-secure-communication-ssl-tls.md)–[12](12-tls-termination-in-practice.md).)

Bài giảng đưa ra **3 lớp bảo vệ**, có thể **kết hợp** với nhau:

```
   ① Hashed Passwords                 → bảo vệ PASSWORD người dùng
   ② Transparent Data Encryption (TDE)→ bảo vệ FILE dữ liệu & BACKUP
   ③ Client (Application) Encryption  → bảo vệ CỘT nhạy cảm, kể cả trước ADMIN
```

---

## 1. ① Lưu password dưới dạng **hash**

**Không bao giờ lưu password dạng rõ (plain text).** Ở nơi lưu thông tin xác thực của user ([bài 19](19-server-side-credential-storage.md)), ta lưu **giá trị hash** của password ([bài 07](07-hashing.md)).

```
  TẠO TÀI KHOẢN                                   ĐĂNG NHẬP
  ─────────────                                   ─────────
  password "Secret@123"                           nhập "Secret@123"
        │ hash                                          │ hash
        ▼                                               ▼
  ┌──────────────────────────────┐                  so sánh với giá trị đã lưu
  │ users                         │                  khớp → cho đăng nhập ✅
  │ user_id │ password_hash       │◄─────────────────┘
  │ alice   │ $argon2id$v=19$...  │
  └──────────────────────────────┘
```

- **Khi tạo bản ghi:** hash password, rồi lưu **giá trị hash** vào trường password.
- **Khi đăng nhập:** **hash password người dùng nhập**, **so sánh** với hash đã lưu. Khớp nghĩa là cả hai lần dùng **cùng một password**, nên cho đăng nhập.

**Lợi ích khi bị lộ dữ liệu:**
- Hệ thống bị xâm nhập, kẻ tấn công lấy được dữ liệu và **công bố password**. Thứ bị công bố chỉ là **hash**, **không phải password thật**.
- Nhờ vậy, **những website khác** mà user **dùng chung password** vẫn được bảo vệ.

> **📝 Bổ sung, ngoài bài giảng: hash thôi là CHƯA ĐỦ**
> "Hash thì password vẫn an toàn" chỉ đúng khi hash **đúng cách**. Nếu dùng **SHA-256 trần, không salt**:
> - Kẻ tấn công tra **rainbow table** (bảng hash dựng sẵn), nên các password phổ biến lộ ngay.
> - Hai user cùng password thì có **cùng hash**, nên lộ một là lộ cả hai.
> - GPU hiện đại thử được **hàng chục tỷ** SHA-256 mỗi giây.
>
> **Làm đúng** (đã nói ở [bài 07](07-hashing.md)): dùng thuật toán **chậm, có salt, chuyên cho password**, như **Argon2id** (khuyến nghị), **bcrypt**, scrypt, PBKDF2. Tùy chọn thêm **pepper** (một khóa bí mật lưu **ngoài DB**, trong KMS/HSM). Định dạng `$argon2id$v=19$m=65536,t=3,p=4$<salt>$<hash>` đã chứa sẵn **thuật toán, tham số và salt**.

---

## 2. ② Transparent Data Encryption (TDE)

### 2.1. TDE là gì?

- Là **lớp bảo vệ tiếp theo** cho data at rest, một tính năng **hầu hết nhà cung cấp DB** đều có.
- **Mọi nội dung** ghi xuống **ổ cứng** của database đều được **mã hóa**, và **chính database** làm việc đó.
- Gọi là **"transparent" (trong suốt)** vì **người dùng không hề biết** dữ liệu đã được mã hóa:
  - Khi user **ghi** dữ liệu vào DB, dữ liệu được **mã hóa**.
  - Khi user **đọc** dữ liệu, dữ liệu được **giải mã**.
  - **Database tự làm tất cả.**

**Kết quả:**
- **Toàn bộ** dữ liệu trong **data files** của DB **luôn được mã hóa**.
- **Mọi bản backup** dù sao lưu bao nhiêu lần **cũng được bảo vệ**, vì chúng đều đã mã hóa.

### 2.2. Cơ chế: mã hóa khi ghi xuống đĩa, giải mã khi đọc lên RAM

```
                    ┌────────────────── DATABASE SERVER ──────────────────┐
   SQL: SELECT ...  │                                                     │
   ────────────────►│   MEMORY (RAM)                                      │
   ◄── dữ liệu rõ ──│   ┌────────────────────┐                            │
                    │   │ dữ liệu ĐÃ GIẢI MÃ │                            │
                    │   └───▲────────────┬───┘                            │
                    │       │ giải mã    │ mã hóa                         │
                    │       │ bằng DEK   │ bằng DEK (khi flush xuống đĩa) │
                    │   ┌───┴────────────▼───┐                            │
                    │   │ DATA FILES (đĩa)   │  ← luôn MÃ HÓA             │
                    │   │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ │                            │
                    │   └────────────────────┘                            │
                    └─────────────────────────────────────────────────────┘
```

- Database dùng một **Data Encryption Key (DEK)**, đặt **cùng chỗ với data files** nhưng ở **file riêng**.
- **Đọc** một bảng từ file: dùng DEK **giải mã** rồi đưa nội dung **lên memory**. **Trong memory, dữ liệu ở dạng rõ.**
- **Ghi (flush)** dữ liệu từ memory **xuống đĩa**: dùng DEK **mã hóa** trước.

### 2.3. Bài toán: DEK nằm cạnh dữ liệu thì sao? → **mã hóa luôn DEK** (Envelope Encryption)

Nếu ai đó lấy được **data files cùng với DEK**, họ **giải mã được toàn bộ**. Giải pháp:

```
   ┌────────────── Database server ─────────────┐        ┌──── Nơi an toàn KHÁC ────┐
   │  Data files ▓▓▓▓▓▓▓  (mã hóa bằng DEK)      │        │  Key storage system /     │
   │  DEK file   🔒[DEK đã MÃ HÓA bằng Master Key]│◄──────│  HSM                      │
   └────────────────────────────────────────────┘ lấy   │  🔑 MASTER KEY             │
                                                  master │  (Key Encryption Key)     │
     Khi khởi động / cần dùng:                    key    └───────────────────────────┘
     ① đọc DEK (đã mã hóa) từ file
     ② dùng MASTER KEY giải mã DEK
     ③ giữ DEK đã giải mã TRONG MEMORY
     ④ dùng DEK (trong memory) để mã hóa / giải mã data files
```

- **DEK được mã hóa** rồi mới đặt cạnh data files. Trong DB, DEK chỉ tồn tại ở **dạng đã mã hóa**.
- Khóa dùng để mã hóa DEK là **Master Key**. Master key được đặt ở **một nơi an toàn khác**: **hệ thống lưu trữ khóa (key storage system)**, có thể là **Hardware Security Module (HSM)**.
- Điểm mấu chốt: **master key không nằm trong database**.
- Khi cần mã hóa hoặc giải mã, DB **đọc DEK từ file**, **dùng master key giải mã DEK**, và **giữ DEK đã giải mã trong memory** suốt thời gian làm việc với dữ liệu.

### 2.4. TDE bảo vệ được gì và KHÔNG bảo vệ được gì?

| Kịch bản tấn công | TDE bảo vệ? |
|---|---|
| Ai đó **lấy được máy chủ / ổ cứng** của DB | ✅ Không giải mã được, vì cần DEK, mà khóa giải mã DEK nằm **ngoài hệ thống** |
| Ai đó lấy được **bản backup** | ✅ Không giải mã được |
| **Người có quyền query** DB, ví dụ **administrator**, chạy `SELECT` | ❌ **Thấy hết dữ liệu**, vì DB tự giải mã cho họ |

> ✅ Bài giảng gọi TDE là **"điều tốt nhất có thể làm"** cho data at rest, nhưng có **nhược điểm** ở dòng cuối.

**Ví dụ:** **hệ thống quản lý bệnh viện** có **hồ sơ sức khỏe**.
- Chỉ **bệnh nhân** hoặc **bác sĩ được phép** mới nên xem dữ liệu này.
- **Không muốn** **administrator** hệ thống, hay **bất kỳ user nào khác** có quyền truy cập bảng, nhìn thấy nó.
- **TDE không bảo vệ được** trường hợp này.

---

## 3. ③ Client Data Encryption: ứng dụng tự mã hóa trước khi ghi

**Ý tưởng:** để **client** (ở đây là **service** ghi dữ liệu vào DB) **tự mã hóa/giải mã** dữ liệu **trước khi** đưa vào database.

```
                    ┌─── Key Storage System (KMS / Vault / HSM) ───┐
                    │                 🔑 column key                 │
                    └───────────────────────┬──────────────────────┘
                                            │ lấy key
                                            ▼
   ┌──────────────┐  INSERT (SSN đã mã hóa) ┌───────────────────────────────────┐
   │   Service    │────────────────────────►│ Database                          │
   │ mã hóa SSN   │                         │ name   │ SSN                      │
   │ trước khi ghi│◄────────────────────────│ Alice  │ 9f8a7c2e1b... (mã hóa)   │
   │ giải mã sau  │  SELECT (SSN mã hóa)    │ Bob    │ 3d5e6f0a9c... (mã hóa)   │
   │ khi đọc      │                         └───────────────────────────────────┘
   └──────────────┘                              ▲
                                                 │ Admin query trực tiếp
                                                 └── chỉ thấy chuỗi mã hóa 🔒
```

**Ví dụ:** một bảng có cột **SSN** (số an sinh xã hội, ở Việt Nam tương đương **số CCCD**) mà **không muốn ai xem được**.
- Service chịu trách nhiệm ghi dữ liệu sẽ **mã hóa cột SSN trước**, rồi mới **insert các dòng** vào DB.
- **Bất kỳ ai truy cập trực tiếp DB** cũng chỉ thấy cột SSN **ở dạng mã hóa**.
- Khi service **đọc** dữ liệu, nó dùng **cùng khóa** để **giải mã** cột đó. Đây là **khóa đối xứng** ([bài 03](03-symmetric-key-encryption.md)).

**Khóa lấy từ đâu?**

| Cách | Đánh giá |
|---|---|
| Đặt khóa **trên máy local** của service | ❌ **Không an toàn lắm** |
| Đặt khóa trong **hệ thống lưu trữ khóa (key storage system)**, cho service truy cập để mã hóa/giải mã | ✅ **Cách an toàn** |

→ Thêm **một lớp bảo mật nữa**: dữ liệu **không thể xem được bằng query** dù có **quyền truy cập trực tiếp** DB.

### Hạn chế

| Hạn chế | Giải thích |
|---|---|
| **DB "không hiểu" cột đã mã hóa** | Không dùng cột đó để **lọc (WHERE)**, sắp xếp, hay để **tối ưu query plan** |
| **Hiệu năng** | Tốn thêm chi phí **mã hóa và giải mã** |

→ **Không dùng cho mọi thứ.** Chỉ dùng khi **TDE thôi chưa đủ** và cần **bảo vệ thêm**.

---

## 4. Khi nào dùng gì?

| Cách | Khi nào dùng |
|---|---|
| **① Hashed password** | **Luôn luôn** |
| **② TDE** | Ở **những nơi bảo mật quan trọng** |
| **③ Client data encryption** | Khi cần bảo vệ thêm trước **những người query trực tiếp và xem dữ liệu** trong DB. Dùng **chồng lên** các cách trên |

- **Kết hợp cả ba** được, hoặc **dùng riêng lẻ** cũng được: chỉ client data encryption mà không TDE, hoặc ngược lại.

```
   Mức bảo vệ ▲
              │  ③ Client encryption ── chống cả ADMIN / người có quyền query
              │  ② TDE ──────────────── chống mất ổ đĩa, máy chủ, backup
              │  ① Hashed password ──── chống lộ password khi rò rỉ dữ liệu
              └─────────────────────────────────────────────►
```

---

> **📝 Bổ sung, ngoài bài giảng: TDE trên các hệ quản trị phổ biến**
>
> | DB | TDE | Nơi giữ master key |
> |---|---|---|
> | **Oracle** (Advanced Security) | Mã hóa **tablespace** (khuyến nghị) hoặc **từng cột**. Redo log, undo, temp, backup RMAN cũng được mã hóa | **Keystore (wallet)**, **HSM**, hoặc Oracle Key Vault / OCI Vault |
> | **SQL Server** | TDE cấp database. DEK được bảo vệ bởi certificate trong `master` | Certificate, hoặc **EKM** (Azure Key Vault, HSM) |
> | **MySQL / MariaDB** | InnoDB tablespace encryption | Keyring plugin / component (file, Vault, KMS) |
> | **PostgreSQL** | Bản cộng đồng **chưa có TDE gốc**. Có ở bản thương mại (EDB, Percona…) hoặc dùng **mã hóa đĩa** | Tùy giải pháp |
> | **Cloud** (RDS, Azure SQL, Cloud SQL) | **Bật sẵn** mã hóa at rest | **KMS** của nhà cung cấp, có thể dùng **khóa do khách quản lý (CMK)** |
>
> Mô hình **DEK + Master Key** trong bài có tên chuẩn là **envelope encryption**. Lợi ích phụ: **đổi master key** chỉ cần **mã hóa lại DEK** (vài byte), **không phải** mã hóa lại toàn bộ dữ liệu.

> **📝 Bổ sung, ngoài bài giảng: TDE vẫn hở ở đâu?**
> - TDE **không** chống được **SQL injection**, **ứng dụng bị chiếm quyền**, hay **tài khoản DB bị lộ**. Những đường này đều đi qua DB "đã giải mã sẵn".
> - Dữ liệu ở **RAM** là **dạng rõ**, nên memory dump có thể lộ.
> - Dữ liệu **xuất ra ngoài** DB (file export CSV, log ứng dụng, môi trường test copy từ production) **không còn được TDE bảo vệ**.
> - Muốn hạn chế quyền xem của DBA mà không mã hóa phía ứng dụng, có các công cụ như **Oracle Database Vault** (chặn DBA truy cập dữ liệu nghiệp vụ), **Data Redaction**, **Dynamic Data Masking** (SQL Server), cùng với **audit** truy cập.

> **📝 Bổ sung, ngoài bài giảng: làm Client (Application-level) Encryption cho đúng**
> - **Thuật toán:** **AES-256-GCM** (mã hóa **có xác thực**, phát hiện bị sửa), mỗi giá trị một **IV/nonce ngẫu nhiên**. **Không** dùng ECB.
> - **Envelope encryption ở tầng ứng dụng:** service xin **KMS** (AWS KMS, Azure Key Vault, HashiCorp Vault Transit, Google Cloud KMS) cấp DEK. Master key **không bao giờ rời KMS**. Mọi lần dùng khóa đều được **audit**.
> - **Vẫn cần tìm kiếm theo cột đã mã hóa?**
>   - **Blind index**: lưu thêm cột `HMAC(key2, SSN)`, cho phép tìm **bằng (=)** mà không lộ giá trị.
>   - **Mã hóa xác định (deterministic)**: cùng đầu vào cho ra cùng bản mã. Cách này tìm được, nhưng **lộ tần suất** giá trị.
>   - Giải pháp có sẵn: **SQL Server Always Encrypted** (kể cả với secure enclave), **MongoDB Queryable Encryption**.
>   - **Tokenization**: thay giá trị thật bằng token vô nghĩa, giá trị thật nằm ở **token vault** riêng. Cách này phổ biến với **số thẻ (PCI DSS)**.
> - **Khóa quản lý theo nguyên tắc** least privilege ([bài 24](24-rbac-system-model.md)): chỉ service cần đọc SSN mới có quyền `decrypt` trên khóa đó.
> - Các quy định như **PCI DSS** (dữ liệu thẻ), **HIPAA** (y tế, Mỹ), **GDPR**, và ở Việt Nam là các văn bản về **bảo vệ dữ liệu cá nhân** (như **Nghị định 13/2023/NĐ-CP**) thường **yêu cầu hoặc khuyến nghị mã hóa** dữ liệu nhạy cảm. Áp dụng cụ thể cần tham vấn bộ phận **pháp chế / tuân thủ** của tổ chức.

---

## 💡 Ý chính

> - **Data at rest** là dữ liệu đã lưu trong DB. Có **3 lớp bảo vệ**, kết hợp được:
> - **① Hashed password:**
>   - Lưu **hash** thay vì password. Đăng nhập thì **hash password nhập vào** rồi **so sánh**.
>   - Bị lộ dữ liệu thì chỉ lộ hash, nên password user dùng ở site khác vẫn an toàn.
>   - *(Bổ sung: phải dùng **Argon2id/bcrypt + salt**.)*
> - **② Transparent Data Encryption (TDE):**
>   - **DB tự mã hóa** mọi thứ ghi xuống đĩa và giải mã khi đọc lên RAM. User **không hề biết**.
>   - **Data files và mọi backup** luôn được mã hóa.
>   - **DEK** được **mã hóa bằng master key**, và master key nằm ở **key storage / HSM**, **ngoài DB**.
>   - **Nhược điểm:** ai **query được** (kể cả **admin**) thì vẫn **thấy dữ liệu rõ**.
> - **③ Client data encryption:**
>   - **Service tự mã hóa** cột nhạy cảm (vd: SSN/CCCD) **trước khi ghi**, giải mã khi đọc. Khóa lấy từ **key storage system**, **không** để trên máy local.
>   - Admin query trực tiếp chỉ thấy **bản mã**.
>   - **Hạn chế:** DB **không lọc hay tối ưu query** được trên cột đó, cộng thêm **chi phí hiệu năng**. Chỉ dùng **khi TDE chưa đủ**.
> - **Thực hành:** **luôn** hash password, dùng **TDE** nơi bảo mật quan trọng, thêm **client encryption** cho dữ liệu cần giấu kể cả với người có quyền query.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "then only it'll insert those **roles** into the database" | insert those **rows** | Nghe nhầm rows → roles |
| "it's doing any operations on these **roles**" | operations on these **rows** | Như trên |
| "we put these keys in **keys storage** system" | **key storage** system | Thừa "s" |
| "And this scheme **do** not provide us protection" | this scheme **does** not provide | Sai ngữ pháp |
| "So **in generally**, we will always follow" | So **in general** | Sai từ |
| "we can just do client data encryption, and **not to** transparent data encryption" | and **not do** transparent data encryption | Nghe nhầm |
| "So when the data **puts**, when a user puts a data" | When a user puts data into the database | Giảng viên tự sửa |
| "the key which is, **and the key which is, which can decrypt this**" | the key which can decrypt it | Nói vấp |
| "it can encrypt it and while it is trying to view it" | it **encrypts** when **writing**, and while trying to view it, it **decrypts** | Nói thiếu ý |
| "those passwords are still protected" | (giữ nguyên) | Chỉ đúng khi hash **có salt và thuật toán chậm** (xem bổ sung mục 1) |
