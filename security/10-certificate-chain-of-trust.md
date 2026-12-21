# 10. Phân cấp CA và Chuỗi tin cậy (Certificate Chain of Trust)

> Ở [bài 09](09-digital-certificates.md) ta giả định certificate được **Root CA ký trực tiếp**. Điều đó **có thể xảy ra**, nhưng **thực tế thì không**: certificate thường được ký bởi **CA cấp 2, cấp 3 hoặc cấp 4**. Bài này học **phân cấp CA** là gì và nó **ảnh hưởng thế nào** đến việc **xác minh certificate**.

---

## 1. Phân cấp CA (Certifying Authority Hierarchy)

```
                        ┌───────────────────────┐
                        │       ROOT CA         │   ví dụ: VeriSign
                        │ (public key CÀI SẴN    │
                        │  trong máy client)    │
                        └───────────┬───────────┘
                     ủy quyền       │       ủy quyền
               ┌────────────────────┼────────────────────┐
               ▼                    ▼                    ▼
        ┌─────────────┐      ┌─────────────┐      ┌─────────────┐
        │  TIER 2 CA  │      │  TIER 2 CA  │      │  TIER 2 CA  │   (Intermediate CA)
        └──────┬──────┘      └─────────────┘      └─────────────┘
               │ ủy quyền
         ┌─────┴──────┐
         ▼            ▼
   ┌───────────┐ ┌───────────┐
   │ TIER 3 CA │ │ TIER 3 CA │                                      (Intermediate CA)
   └───────────┘ └───────────┘
```

| Cấp | Vai trò |
|-----|---------|
| **Root CA** | Đứng **đầu**, ví dụ một công ty như **VeriSign** |
| **Tier 2 CA** | Được **Root CA ủy quyền** cấp certificate |
| **Tier 3 CA** | Được **Tier 2 CA ủy quyền** cấp certificate |
| ... | Tạo thành **cây phân cấp** các CA |

> Các CA nằm giữa Root và certificate cuối được gọi chung là **Intermediate CA** (CA trung gian).

---

## 2. Ta nhận được gì khi xin certificate từ Tier 2 CA?

Ta muốn host một website và cần certificate mà client xác minh được. Ta xin certificate từ một **Tier 2 CA**, và Tier 2 CA cấp cho ta **cả một chuỗi certificate**:

```
  ┌───────────────────────────────────┐
  │ ① END-ENTITY CERTIFICATE (của ta) │
  │   • Tên tổ chức của ta            │
  │   • 🔓 Public key của ta           │
  │   • ✍️ Chữ ký của TIER 2 CA         │
  │   • ↗ tham chiếu tới cert ②       │
  └─────────────────┬─────────────────┘
                    ▼
  ┌───────────────────────────────────┐
  │ ② INTERMEDIATE CERTIFICATE         │
  │   • Tên Tier 2 CA                 │
  │   • 🔓 Public key của Tier 2 CA     │  ← chưa tin được (lúc đầu)
  │   • ✍️ Chữ ký của ROOT CA           │  ← xác minh được
  │   • ↗ tham chiếu tới cert ③       │
  └─────────────────┬─────────────────┘
                    ▼
  ┌───────────────────────────────────┐
  │ ③ ROOT CA CERTIFICATE              │
  │   • Tên Root CA                   │
  │   • 🔓 Public key của Root CA       │
  │   • ✍️ Chữ ký của chính ROOT CA     │  ← SELF-SIGNED (tự ký)
  └───────────────────────────────────┘
```

| Certificate | Chủ thể | Public key | Ai ký |
|-------------|---------|-----------|-------|
| **① End-entity** | Tổ chức hoặc website của ta | Của **ta** | **Tier 2 CA** |
| **② Intermediate** | Tier 2 CA | Của **Tier 2 CA** | **Root CA** |
| **③ Root** | Root CA | Của **Root CA** | **Chính Root CA** (**self-signed**) |

- Ta **cài cả chuỗi certificate** này lên **web server**, vì đó là nơi client kết nối tới.
- Client kết nối qua **SSL/TLS**, và việc đầu tiên là **tải về toàn bộ chuỗi certificate**.

---

## 3. Vấn đề: client **không có** public key của Tier 2 CA

- Client bắt đầu từ **End-entity certificate** và phải xác minh **chữ ký do Tier 2 CA** tạo ra.
- Nhưng client **không có public key của Tier 2 CA**. Public key cài sẵn trên máy chỉ có của **Root CA**.
- 👉 Client phải **đi ngược lên chuỗi** để lấy được public key của Tier 2 CA **một cách đáng tin cậy**.

---

## 4. Quy trình xác minh: **đi lên** rồi **đi xuống**

```
  PHA 1 – ĐI LÊN (lần theo tham chiếu)            PHA 2 – ĐI XUỐNG (xác minh từng chữ ký)

  ① End-entity ──tham chiếu──► ② Intermediate      ③ Root CA cert:  tên = "VeriSign"
                                    │                  │ Lấy 🔓 public key VeriSign TỪ MÁY CLIENT (OS)
                                    ▼                  │ Xác minh chữ ký Root ✅
                               ③ Root CA cert          ▼
                               "Tên: VeriSign"     ② Intermediate cert:
                                                       │ Dùng 🔓 Root public key xác minh chữ ký Root ✅
                                                       │ ⇒ TIN 🔓 public key của Tier 2 CA
                                                       ▼
                                                   ① End-entity cert:
                                                       │ Dùng 🔓 Tier 2 public key xác minh chữ ký Tier 2 ✅
                                                       │ ⇒ TIN 🔓 public key của WEBSITE
                                                       ▼
                                                   ✅ Bắt đầu các bước tiếp theo của SSL/TLS
```

### Pha 1: Đi lên chuỗi
1. Bắt đầu từ **End-entity certificate**. Nó **tham chiếu** tới certificate được cấp cho **Tier 2 CA (Intermediate)**.
2. **Intermediate certificate** chứa:
   - **tên** Tier 2 CA,
   - **public key của Tier 2 CA**, mà **lúc này chưa tin được**,
   - **chữ ký của Root CA**, thứ **có thể xác minh được**,
   - **tham chiếu** tới **Root CA certificate**.
3. **Root CA certificate** chứa:
   - **tên** Root CA,
   - **public key** Root CA,
   - **chữ ký của chính Root CA**, tức **self-signed**.
4. Tới **cuối chuỗi**, điều **quan trọng nhất** là có được **tên của Root CA**.

### Pha 2: Đi xuống, xác minh từng mắt xích

| Bước | Certificate | Dùng public key nào | Kết quả |
|------|-------------|---------------------|---------|
| **a** | **③ Root** | Browser xem **tên Root CA**, rồi tìm **public key của Root CA** trên **máy đang chạy browser** (do **hệ điều hành** cung cấp). Ví dụ Root CA là VeriSign thì lấy public key của VeriSign | Xác minh chữ ký Root CA. Public key **đã có trên máy** phải **khớp** với public key trong cert ✅ |
| **b** | **② Intermediate** | **Public key của Root CA** | Xác minh chữ ký Root CA trên **toàn bộ tài liệu**. Thành công thì **public key của Tier 2 CA là thật** ✅ |
| **c** | **① End-entity** | **Public key của Tier 2 CA** (vừa tin được) | Xác minh chữ ký Tier 2 trên toàn bộ tài liệu. Thành công thì **lấy và tin public key của website** ✅ |

### Kết quả
- Browser **có public key của website** và **tin** nó.
- Browser **biết website là ai**, **biết đang kết nối tới website nào**, và **đối chiếu** thông tin website với **thông tin trong certificate**.
- Có public key của website rồi thì client **tiếp tục các bước tiếp theo** của giao thức **SSL/TLS** (như [bài 05](05-secure-communication-ssl-tls.md)).

---

## 5. Bản chất của Chain of Trust

```
   🔓 Root CA public key (CÀI SẴN, tin tuyệt đối)
        │ xác minh
        ▼
   🔓 Tier 2 CA public key (giờ đã tin)
        │ xác minh
        ▼
   🔓 Website public key (giờ đã tin)  ⇒  SSL/TLS tiếp tục
```

> Client **không có** public key của CA đã ký End-entity certificate. Vì vậy nó **lần theo chuỗi certificate** **lên tận Root CA certificate**, lấy **public key của Root CA** (đã tin sẵn), rồi **đi ngược xuống** từng mắt xích cho đến khi **có được public key của website**.

👉 **Niềm tin được "truyền" từ Root xuống từng cấp**: mỗi mắt xích **được bảo lãnh** bởi mắt xích phía trên.

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Vì sao cần Intermediate CA?**
>   - **Bảo vệ Root private key:** Root key là thứ **quý giá nhất**, nếu lộ thì cả hệ sinh thái sụp. Vì vậy Root private key được giữ **offline** trong **HSM**, cất ở nơi bảo mật vật lý, và **hiếm khi dùng**. Intermediate CA mới là thứ **ký hằng ngày**.
>   - **Giảm thiệt hại:** nếu một Intermediate bị xâm nhập, chỉ cần **thu hồi Intermediate đó**, không phải thay Root đã cài trên hàng tỷ thiết bị.
>   - **Root certificate có thời hạn rất dài** (20–25 năm). Intermediate ngắn hơn, website thì ngắn nhất.
> - **Thực tế máy chủ gửi gì?** Server nên gửi **End-entity + các Intermediate**. **Root certificate thường không cần gửi**, vì client **dùng Root trong kho tin cậy của chính nó**. Root do server gửi (nếu có) **không được tin** chỉ vì nó có mặt trong chuỗi: niềm tin phải đến từ **kho cài sẵn**. Ý "public key đã có phải khớp" trong bài giảng chính là điểm này.
> - **"Tham chiếu tới certificate cấp trên"** thực tế là trường **Issuer** (tên CA cấp) kèm **Authority Key Identifier (AKI)**, khớp với **Subject** và **Subject Key Identifier (SKI)** của cert cấp trên. Extension **AIA** (Authority Information Access) còn chứa **URL để tải Intermediate** nếu thiếu.
> - ⚠️ **Lỗi cấu hình kinh điển: thiếu Intermediate.** Nếu server chỉ gửi End-entity:
>   - Browser desktop **có thể vẫn chạy**, vì nó tự tải qua AIA hoặc đã cache Intermediate.
>   - Nhưng **Android cũ, `curl`, Java, Python, mobile app** sẽ **báo lỗi** "unable to get local issuer certificate".
>
>   👉 Luôn cấu hình **full chain** (`fullchain.pem`). Kiểm tra bằng:
>   ```bash
>   openssl s_client -connect example.com:443 -showcerts
>   ```
> - **Basic Constraints:** certificate của CA có cờ `CA:TRUE`, và có thể có `pathLenConstraint` giới hạn số cấp bên dưới. Certificate website có `CA:FALSE`, nên **không thể** dùng nó để ký cho site khác.
> - **Cập nhật thông tin:** mảng CA của **VeriSign** đã được bán cho **Symantec** (2010), rồi **DigiCert** (2017). Ví dụ chuỗi thực tế hiện nay: Let's Encrypt dùng Root **ISRG Root X1**, ký cho các Intermediate, rồi Intermediate ký cho certificate website.
> - **Ở doanh nghiệp:** nhiều tổ chức tự vận hành **Private/Internal CA** (ví dụ Microsoft AD CS, HashiCorp Vault PKI) để cấp certificate cho hệ thống nội bộ và mTLS. Root của CA nội bộ được **đẩy vào kho tin cậy** của máy nhân viên qua chính sách quản trị.

---

## 💡 Ý chính

> - Thực tế certificate **hiếm khi** được Root CA ký trực tiếp. Nó được ký bởi **Intermediate CA** (Tier 2/3/4). Root CA **ủy quyền** cho Tier 2, Tier 2 **ủy quyền** cho Tier 3..., tạo thành **phân cấp CA**.
> - Website nhận được **chuỗi certificate**:
>   - **End-entity** (public key của ta, Tier 2 ký),
>   - **Intermediate** (public key của Tier 2, Root ký),
>   - **Root** (self-signed).
> - Client chỉ có **public key Root CA** (cài sẵn trong OS), nên:
>   - **Đi lên** chuỗi để tìm **tên Root CA**.
>   - **Đi xuống:** dùng Root public key xác minh Intermediate, được **Tier 2 public key**. Dùng nó xác minh End-entity, được **public key website** đáng tin.
> - Có public key website rồi thì **tiếp tục SSL/TLS**. Đó là **Chain of Trust** trong thực tế.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "It's a **self sign** certificate by Root CA" | **self-signed** certificate | Thiếu "-ed" |
| "And other thing that it has **is, it has is,**" | And the other thing that it has is | Ngập ngừng, lặp từ |
| "it will **go, go back** to this intermediate certificate" | it will **go back** | Lặp từ |
| "In this case, **whatever public key already had** will match with this public key" | **the public key the browser already had** will match the public key in the root certificate | Thiếu chủ ngữ. Ý: public key Root có sẵn trên máy phải khớp |
| "Once website's public key **is client gets hold of that**" | Once the **client gets hold of** the website's public key | Ngập ngừng |
| "Root **signing** authority" | Root **certifying** authority (Root CA) | Giảng viên dùng lẫn từ |
| "this can be a company like **Verisign**" | VeriSign (nay thuộc **DigiCert**) | Thông tin lịch sử. Xem phần bổ sung |
