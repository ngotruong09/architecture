# Bài 30: Hai loại token của OAuth2: Bearer Token và MAC Token

> Ở [bài 25](25-authorization-large-scale-oauth2-api-key.md) đã nêu OAuth2 có **hai token type**: **Bearer** và **MAC**. Bài này giải thích chi tiết từng loại, so sánh, và cho biết khi nào dùng loại nào.

---

## 1. Bearer Token: "vé xem phim" 🎬

### 1.1. Authorization Server trả về gì?

Sau khi client được authorize (ví dụ qua [Password Flow](28-oauth2-password-flow.md)), Authorization Server trả về một **response đơn giản**:

```json
{
  "access_token":  "mF_9.B5f-4.1JqM",
  "token_type":    "Bearer",
  "expires_in":    3600,
  "refresh_token": "tGzv3JOkF0XG5Qx2TlKWIA"
}
```

| Trường | Ý nghĩa |
|---|---|
| `access_token` | **Token để truy cập** tài nguyên |
| `token_type` | Authorization Server **cho biết loại token**: **Bearer** |
| `expires_in` | **Thời gian hết hạn** (giây) |
| `refresh_token` | Khi access token **hết hạn**, client dùng **refresh token** để **lấy token mới**. Vì vậy mới gọi là *refresh* token |

### 1.2. Bản chất: vé **không ghi tên**

```
   ┌───────────────────────────┐
   │   🎬  VÉ XEM PHIM          │     • Không ghi tên ai
   │   Rạp 3 — Ghế G12          │     • AI cầm vé cũng vào được
   │   20:00                    │     • Mất vé = người nhặt được vào thay bạn
   └───────────────────────────┘
```

- Access token kiểu Bearer **giống một tấm vé không ghi tên** người hoặc thực thể sẽ dùng nó.
- Giống **vé xem phim**: **ai cũng mua được**, và **ai cầm vé** cũng **vào được rạp**.

| | Bearer Token |
|---|---|
| ❌ **Điểm yếu** | Nếu **người không được cấp** token **lấy được** nó, họ dùng được token **thay mặt client** đã nhận token |
| ✅ **Ưu điểm** | **Cài đặt rất đơn giản** |

### 1.3. Cách dùng: đơn giản

1. Đi **xin authorize** với Authorization Server.
2. Nhận response, **lấy access token** ra.
3. Lần sau gửi request tới **Resource Server**, đặt token vào **header `Authorization`**, **ghi rõ loại token** là `Bearer`, theo sau là **token**:

```http
GET /catalog/products HTTP/1.1
Host: gateway.shop.example.com
Authorization: Bearer mF_9.B5f-4.1JqM
```

---

## 2. MAC Token: "vé máy bay" ✈️

### 2.1. Holder-of-the-key: vé **ghi tên** người dùng

```
   ┌──────────────────────────────────┐
   │  ✈️  BOARDING PASS                │     • GHI TÊN hành khách
   │  Passenger: NGUYEN VAN A          │     • Lên máy bay phải XUẤT TRÌNH
   │  Flight VN123  HAN → SGN          │       giấy tờ tùy thân (hộ chiếu…)
   └──────────────────────────────────┘     • Người khác nhặt được vé cũng không dùng được
```

- MAC token còn được gọi là **holder-of-the-key token**: token **được cấp cho một đối tượng cụ thể**.
- Giống **vé máy bay**: vé **ghi tên hành khách**. Khi dùng vé, hành khách phải **chứng minh danh tính** (hộ chiếu hoặc giấy tờ khác), để cho thấy **vé thực sự được cấp cho chính người đang dùng nó**.

### 2.2. MAC token đảm bảo được gì?

| Thuộc tính | Ý nghĩa |
|---|---|
| **Integrity protection** (toàn vẹn) | Dữ liệu **không bị sửa** trên đường đi |
| **Data origin protection** (xác thực nguồn gốc) | **Chỉ** client hoặc người **được cấp** token mới dùng được nó |

### 2.3. Cách hoạt động

```
 ① Client ──TLS (BẮT BUỘC)──► Authorization Server: xin token
   Client ◄──TLS──────────── {
                                "access_token":  "<token MÃ HÓA, chứa MAC key bên trong>",
                                "token_type":    "mac",
                                "expires_in":    3600,
                                "refresh_token": "8xLOxBtZp8",
                                "mac_key":       "adijq39jdlaska9asud",   ← KHÓA ĐỐI XỨNG
                                "mac_algorithm": "hmac-sha-256"           ← thuật toán
                              }

 ② Client ──(có thể KHÔNG cần TLS)──► Resource Server
      gửi: access_token (đã mã hóa) + request + MAC(request, mac_key)

 ③ Resource Server:
      • GIẢI MÃ access_token bằng "token encryption key" (thỏa thuận với Auth Server)
        → lấy ra mac_key
      • tự tính MAC(request, mac_key), so với MAC client gửi
      • khớp → dữ liệu toàn vẹn ✅ + đúng client được cấp token ✅
```

**Bước ①: lấy token (bắt buộc TLS)**
- Authorization Server trả về: access token, **token type = MAC**, thời gian hết hạn, refresh token, và **MAC key**. **MAC key chính là một khóa đối xứng** ([bài 03](03-symmetric-key-encryption.md)) dành cho client.
- Kèm theo là **thuật toán** dùng để ký message khi client và resource server trao đổi.
- **Không được** để khóa đối xứng này rơi vào tay kẻ khác (man-in-the-middle). Vì vậy **bước đầu tiên phải được bảo vệ bằng TLS**.

**Bước ②: client gọi Resource Server (có thể không cần TLS)**
- Mọi message giữa client và resource server đều được **hash/ký** bằng **khóa đối xứng** đó. Ngoài hai bên này, **không ai có khóa**.
- Chỉ **client và resource server** tạo được các giá trị hash đó, nên:
  - **tính toàn vẹn** của dữ liệu được **đảm bảo**;
  - server **biết chắc nguồn gốc** là client, tức có **origin protection**.

**Bước ③: Resource Server lấy khóa đối xứng ở đâu?**
- Khóa đối xứng **không chỉ** nằm riêng trong trường `mac_key` của response, mà còn được **nhúng (đã mã hóa) bên trong access token**.
- Khi client **gọi resource server lần đầu**, nó gửi **token đã mã hóa**, bên trong **chứa khóa đối xứng**.
- Token được mã hóa bằng một **token encryption key** mà **Authorization Server và Resource Server đã thỏa thuận** từ trước:
  - có thể là **khóa đối xứng dùng chung**;
  - nhưng **thực tế hơn** là **cặp public/private key** giữa hai server ([bài 04](04-public-key-encryption.md)).
- Resource Server **giải mã token**, lấy ra **khóa đối xứng**.

```
            mac_key (trong response, qua TLS)
  Auth Server ─────────────────────────────────► Client
       │                                           │
       │ mac_key nhúng trong access_token          │ gửi access_token (mã hóa)
       │ (mã hóa bằng token encryption key)        ▼
       └───────────────────────────────────► Resource Server
                                              giải mã → lấy mac_key
  → Client và Resource Server cùng có mac_key để trao đổi với nhau
```

### 2.4. Vì sao MAC token "không cần TLS" còn Bearer thì bắt buộc?

| | Bearer | MAC |
|---|---|---|
| Kẻ man-in-the-middle **lấy được token** | **Dùng được ngay** ❌ | **Không dùng được**: không có `mac_key` để tạo MAC hợp lệ ✅ |
| Cần TLS khi **lấy token** | ✅ | ✅ (để bảo vệ `mac_key`) |
| Cần TLS khi **gọi Resource Server** | ✅ **Luôn luôn** | **Có thể không** |
| → Kết luận | **Luôn cần TLS** | **Không hoàn toàn thoát khỏi TLS**: vẫn cần ở bước đầu |

---

## 3. So sánh và lựa chọn

| Tiêu chí | Bearer Token 🎬 | MAC Token ✈️ |
|---|---|---|
| Ví von | Vé xem phim, **không tên** | Vé máy bay, **có tên** + giấy tờ |
| Ai dùng được | **Bất kỳ ai cầm token** | **Chỉ client được cấp** (holder-of-the-key) |
| Bảo vệ | Dựa hoàn toàn vào **TLS** | **Integrity + data origin** bằng khóa đối xứng |
| TLS | **Luôn bắt buộc** | Bắt buộc **bước đầu**, sau đó có thể bỏ |
| Độ phức tạp | **Rất đơn giản** | **Phức tạp**: phải thỏa thuận token encryption key giữa Auth Server và Resource Server, quản lý khóa… |

> 🎯 **Lựa chọn của khóa học:**
> - **Công việc thông thường** → **Bearer token**. Bearer token **khá tốt**.
> - **Trường hợp đặc biệt**: yêu cầu **bảo mật rất cao**, hoặc **bắt buộc dùng HTTP thường** (không TLS) giữa client và server, và chỉ cần **integrity + data origin protection** → **MAC token**.

---

> **📝 Bổ sung, ngoài bài giảng: chính xác hóa vài điểm về MAC token**
> - **"Không cần TLS" chỉ đúng một nửa.** MAC bảo vệ **toàn vẹn** và **nguồn gốc**, nhưng **không bảo vệ tính bí mật (confidentiality)**: kẻ nghe lén vẫn **đọc được toàn bộ dữ liệu** (đơn hàng, thông tin cá nhân…). Ngoài ra, **mọi lần gọi refresh token** cũng phải qua TLS. Trên thực tế **vẫn nên dùng TLS**.
> - **"Digitally signing" thực ra là MAC (HMAC)**, không phải chữ ký số. HMAC dùng **khóa đối xứng chung** ([bài 07](07-hashing.md)), nên **không có non-repudiation**: resource server cũng có khóa, nó cũng tạo được MAC y hệt ([bài 08](08-digital-signatures.md)).
> - **Chống replay:** MAC phải phủ cả **timestamp + nonce** và các thành phần của request (method, URI, host). Nếu không, kẻ tấn công chỉ cần **gửi lại nguyên request** đã bắt được. Header theo bản nháp trông như:
>   ```http
>   Authorization: MAC id="h480djs93hd8", ts="1336363200", nonce="dj83hs9s",
>                      mac="bhCQXTVyfj5cmA9uKkPFx1zeOXM="
>   ```
> - **MAC token chưa bao giờ trở thành chuẩn.** Bản nháp `draft-ietf-oauth-v2-http-mac` **đã hết hạn**, gần như **không thư viện hay sản phẩm nào hỗ trợ**. Trong thực tế, ~100% OAuth2 dùng **Bearer**.

> **📝 Bổ sung, ngoài bài giảng: "vé máy bay" thời hiện đại = sender-constrained token**
>
> Ý tưởng **holder-of-the-key** vẫn rất giá trị và đã được chuẩn hóa theo cách tốt hơn:
>
> | Cơ chế | Cách gắn token với client | Ưu điểm so với MAC token |
> |---|---|---|
> | **DPoP** (RFC 9449) | Client **tự sinh cặp khóa bất đối xứng**. Mỗi request kèm một **DPoP proof** (JWT ký bằng private key). Access token chứa **thumbprint** của public key (claim `cnf.jkt`) | Private key **không bao giờ rời client**, Auth Server cũng không biết. **Không cần chia sẻ khóa đối xứng**, không cần mã hóa token |
> | **mTLS-bound token** (RFC 8705) | Token gắn với **chứng chỉ client** (claim `cnf.x5t#S256`). Client phải trình đúng chứng chỉ khi gọi API | Dùng hạ tầng **mTLS** sẵn có ([bài 11](11-tls-handshake-revisited.md), [bài 18](18-credential-transfer-methods.md)) |
>
> Cả hai **vẫn chạy trên TLS**: mục tiêu không phải là bỏ TLS, mà là **token bị đánh cắp cũng vô dụng**. **FAPI 2.0** (chuẩn bảo mật cho **Open Banking**, tài chính, bảo hiểm) **bắt buộc** dùng một trong hai cơ chế này.

---

## 💡 Ý chính

> - **Bearer token** 🎬:
>   - Response gồm `access_token`, `token_type: Bearer`, `expires_in`, `refresh_token` (để lấy token mới khi hết hạn).
>   - Giống **vé xem phim**: **không ghi tên**, **ai cầm cũng dùng được**.
>   - **Đơn giản**: chỉ cần đặt `Authorization: Bearer <token>`.
>   - **Luôn cần TLS**, vì MITM lấy được token là dùng được ngay.
> - **MAC token** ✈️ (holder-of-the-key):
>   - Giống **vé máy bay**: **có tên**, phải chứng minh danh tính.
>   - Auth Server cấp thêm **`mac_key`** (khóa đối xứng) qua **TLS**. Khóa này cũng được **nhúng (mã hóa) trong access token**, nhờ **token encryption key** thỏa thuận giữa Auth Server và Resource Server (thực tế nên là cặp public/private key).
>   - Resource Server **giải mã token** để lấy khóa. Hai bên **MAC mọi message** bằng khóa đó, đảm bảo **integrity + data origin**.
>   - Sau bước đầu thì **có thể không cần TLS**, nhưng **phức tạp**.
> - **Lựa chọn:** **Bearer cho công việc thông thường**. **MAC chỉ cho trường hợp đặc biệt** (bảo mật rất cao, hoặc buộc dùng HTTP thường).
> - ⚠️ **Ngoài bài giảng:**
>   - MAC token **chưa bao giờ thành chuẩn** và **không bảo vệ tính bí mật**.
>   - Ý tưởng holder-of-the-key ngày nay được hiện thực bằng **DPoP** hoặc **mTLS-bound token**, **vẫn kèm TLS**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "what **better** tokens are" | what **bearer** tokens are | Nghe nhầm |
| "it also has a **refreshed** token" | a **refresh** token | Sai từ |
| "client can use **this token** to get a new token" | client can use **the refresh token** to get a new token | Đại từ mơ hồ |
| "the client that actually **receive** this token" | **received** | Sai thì |
| "the other kind of token that we have is, **is call this**, MAC token" | …is **called the** MAC token | Nói vấp |
| "MAC tokens not only **ensures**… it also **ensure**" | MAC tokens not only **ensure**… but also **ensure** | Sai ngữ pháp |
| "**men** in the middle" | **man** in the middle | Nghe nhầm |
| "without using **sttp** or TLS" | without using **HTTPS** or TLS | Nghe nhầm. Ý là kênh mã hóa |
| "**sttp** communication is required between client and server" | **plain HTTP** communication is required | Nghe nhầm. Ý là HTTP không mã hóa |
| "how does this client **proves**… It **has proved** by the virtue of" | how does this client **prove**… It **is proved** by virtue of | Sai ngữ pháp |
| "embedded in this **excess** token" | embedded in this **access** token | Nghe nhầm access → excess |
| "the integrity of the data is **insured**… it is **insured** that" | **ensured** | Sai từ (insure = bảo hiểm) |
| "symmetric key **is provided to the authorization server, is provided by** authorization server to the client" | symmetric key is provided **by** the authorization server **to** the client | Giảng viên tự sửa |
| "how does resource server **gets** hold" | how does the resource server **get** hold | Sai ngữ pháp |
| "the algorithm that is used for **digitally signing** the message" | the algorithm used for **computing the MAC (HMAC)** of the message | Thuật ngữ chưa chính xác, xem phần bổ sung |
