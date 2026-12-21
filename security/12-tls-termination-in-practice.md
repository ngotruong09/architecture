# 12. Áp dụng TLS vào kiến trúc thực tế: TLS Termination tại Load Balancer

> Bài này **áp dụng** những gì đã học về TLS ([bài 05](05-secure-communication-ssl-tls.md) đến [bài 11](11-tls-handshake-revisited.md)) vào **kiến trúc hệ thống thực tế**. Câu hỏi chính: **đặt certificate và private key ở đâu**, và **kết thúc TLS ở đâu**?

---

## 1. Nguyên tắc: dùng TLS cho **mọi giao tiếp bên ngoài**

| Giao tiếp qua Internet | Ai cũng truy cập được dữ liệu? | Có hiểu được nội dung? |
|------------------------|--------------------------------|------------------------|
| **Không TLS** | Có (gần như ai cũng có Internet) | ✅ **Hiểu được**: nguy hiểm |
| **Có TLS** | Có, nhưng chỉ thấy **dạng mã hóa** | ❌ **Không hiểu được** |

👉 **Dùng TLS ở bất cứ đâu có giao tiếp với bên ngoài.**

Để làm vậy, cần **upload certificate TLS** (digital certificate) và **private key** lên **những máy tạo kết nối TLS**.

---

## 2. Đặt certificate và private key ở đâu?

### ❌ Phương án 1: Đặt trên từng instance Web Application

```
                              ┌────────────────┐
                         ┌───►│ Web App #1 📜🔐 │
  Client ══HTTPS══► LB ──┼───►│ Web App #2 📜🔐 │
                         ├───►│ Web App #3 📜🔐 │
                         │    │     ...        │
                         └───►│ Web App #100📜🔐│
                              └────────────────┘
        ⚠️ Scale-out lên HÀNG TRĂM instance ⇒ quản lý cert/key trên TỪNG máy = quá tải
```

- Có thể đặt certificate và key lên **web application**.
- Nhưng khi **scale out**, có thể có **hàng trăm instance**, và việc quản lý trở nên **quá nặng nề**.

### ✅ Phương án 2: Đặt trên **Load Balancer bên ngoài** (cách thường làm)

```
   INTERNET                    │                 INTRANET (sau firewall)
                               │
  Client ══════ HTTPS ════════►│ 📜🔐 EXTERNAL LB ──── HTTP ────► Web App #1
          (TLS, mã hóa)        │   ▲                ──── HTTP ────► Web App #2
                               │   │                ──── HTTP ────► Web App #N
                               │   TLS TERMINATION       (không mã hóa, nhanh hơn)
                               │   (kết thúc TLS tại đây)
```

- **Load Balancer bên ngoài** là thành phần **hướng ra Internet** và là **proxy** đứng trước web application.
- Đặt certificate và private key **tại LB** là **chỗ thuận tiện hơn nhiều**: chỉ quản lý ở **một nơi** (hoặc vài nơi).
- **Kết nối TLS được kết thúc (terminated) tại External LB.**
- Phần giao tiếp còn lại **bên trong intranet, sau firewall** dùng **HTTP** thường:
  - **không còn mã hóa**,
  - đổi lại **nhanh hơn một chút**, vì giao tiếp không mã hóa nhanh hơn.

> Liên hệ: tính năng **SSL termination** của L7 Load Balancer đã học ở [scalability/28](../scalability/28-l7-load-balancer-features.md).

---

## 3. Khi cần bảo mật cao hơn: TLS **cả trong intranet**

- Có những môi trường **yêu cầu bảo mật cao hơn**: **không tin** cả giao tiếp **trong intranet**.
- Khi đó dùng **HTTPS / SSL / TLS ngay trong intranet**, với **quy trình y hệt**:
  - Dùng **certificate nội bộ (internal certificates)** trên **từng máy**.
  - Việc quản lý **phức tạp hơn một chút**, vì có **rất nhiều service** cần chăm sóc.
- Việc này **làm được**, và **trong một số trường hợp là bắt buộc**.

```
  Client ══HTTPS══► 📜🔐 LB ══HTTPS══► 📜🔐 Service A ══HTTPS══► 📜🔐 Service B ══HTTPS══► 📜🔐 DB
                         (TLS ở MỌI chặng – internal certificates trên từng máy)
```

---

## 4. So sánh hai mô hình

| Tiêu chí | **TLS kết thúc tại External LB** (phổ biến) | **TLS cả trong intranet** |
|----------|--------------------------------------------|---------------------------|
| Certificate và key đặt ở | **External LB** | LB **và từng máy/service** (cert nội bộ) |
| Giao tiếp trong intranet | **HTTP** (không mã hóa) | **HTTPS** (mã hóa) |
| Hiệu năng | **Nhanh hơn** | Chậm hơn một chút |
| Quản lý | **Đơn giản** | **Phức tạp hơn** (nhiều service) |
| Bảo vệ intranet bằng | **Firewall** (bài sau) | TLS cộng firewall |
| Khi nào dùng | **Đa số trường hợp** là đủ | Môi trường **yêu cầu bảo mật cao**, **không tin intranet** |

👉 **Kết luận của bài giảng:**
- Trong **phần lớn trường hợp**, chỉ cần đặt private key và certificate trên **External LB** và **kết thúc TLS tại đó**.
- Giao tiếp giữa các service bằng **HTTP thường** (hoặc giao tiếp không mã hóa khác) để **tăng hiệu năng**.
- **Bảo vệ intranet theo cách khác**: dùng **firewall** (bài tiếp theo).

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Ba kiểu xử lý TLS tại Load Balancer:**
>
>   | Kiểu | Mô tả |
>   |------|-------|
>   | **TLS Termination (Offloading)** | LB giải mã, gửi **HTTP** về backend. Đây là mô hình chính của bài |
>   | **TLS Re-encryption (Bridging)** | LB giải mã (để làm routing L7, WAF...), rồi **mã hóa lại** bằng TLS khi gửi về backend |
>   | **TLS Passthrough** | LB (L4) **không giải mã**, chuyển nguyên gói TLS về backend. Backend giữ cert. LB không đọc được nội dung HTTP |
>
> - **Xu hướng hiện nay nghiêng về mã hóa cả bên trong (Zero Trust):**
>   - Mô hình "**vỏ cứng, ruột mềm**" (chỉ có firewall bao ngoài, bên trong không mã hóa) rất nguy hiểm. Kẻ tấn công **lọt vào được một máy** là **nghe lén** được toàn bộ traffic nội bộ (lateral movement).
>   - **Service mesh** (Istio, Linkerd) giải quyết đúng cái "**quản lý phức tạp**" mà giảng viên nói: tự động cấp, xoay vòng certificate và bật **mTLS** giữa mọi service mà **không cần sửa code**.
> - **Chi phí hiệu năng của TLS ngày nay khá nhỏ:**
>   - CPU có lệnh tăng tốc AES (AES-NI).
>   - TLS 1.3 handshake chỉ mất 1 RTT.
>   - Có **session resumption** và **connection pooling / keep-alive** giữa các service.
>
>   Lý do "tắt TLS trong intranet để nhanh hơn" **yếu hơn nhiều** so với trước đây.
> - **Yêu cầu tuân thủ:**
>   - **PCI DSS** (dữ liệu thẻ thanh toán) bắt buộc mã hóa khi truyền qua mạng công cộng, và thực tế thường yêu cầu cả nội bộ khi có dữ liệu thẻ.
>   - Các ngành **tài chính, ngân hàng, bảo hiểm** thường có quy định nội bộ hoặc của cơ quan quản lý yêu cầu **mã hóa dữ liệu nhạy cảm trên mọi chặng**.
>   - Nên kiểm tra với bộ phận an ninh thông tin của tổ chức.
> - **Bảo vệ private key tại LB:** trên cloud, có thể để **cloud quản lý certificate** (ví dụ **AWS Certificate Manager** gắn vào ALB/NLB, Azure Key Vault cho Application Gateway). Private key **không bao giờ lộ** ra cho người vận hành, và được **tự động gia hạn**. Trên Kubernetes thì dùng **Ingress Controller + cert-manager** (tự xin cert Let's Encrypt).
> - **Thông tin client sau khi kết thúc TLS:** backend không còn thấy IP gốc của client hay biết request ban đầu là HTTPS. LB thường chèn header **`X-Forwarded-For`**, **`X-Forwarded-Proto: https`** để backend biết. Ứng dụng cần **tin** các header này **chỉ khi đến từ LB**.

---

## 💡 Ý chính

> - **Mọi giao tiếp ra bên ngoài phải dùng TLS.** Không có TLS thì ai trên Internet cũng **đọc và hiểu** được dữ liệu.
> - Cần đặt **certificate và private key** lên máy tạo kết nối TLS:
>   - Đặt trên **hàng trăm instance web app** thì **quản lý quá nặng**.
>   - ✅ Đặt trên **External Load Balancer** (proxy hướng ra Internet) và **kết thúc TLS tại LB**.
> - **Trong intranet** (sau firewall) thường dùng **HTTP** để **nhanh hơn**, và bảo vệ bằng **firewall**.
> - Môi trường **bảo mật cao** (không tin intranet) thì dùng **TLS cả bên trong** với **certificate nội bộ**. Quản lý phức tạp hơn nhưng **làm được**, và đôi khi **bắt buộc**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "a proxy to our **web obligation**" | **web application** | Lỗi nhận dạng |
| "it happens over **STTP**" (nhiều chỗ) | **HTTP** | Lỗi nhận dạng |
| "we can also use **STTPS**" | **HTTPS** | Lỗi nhận dạng |
| "**that represents, and that is** a proxy" | that **is** a proxy | Giảng viên tự sửa |
| "So no more secure communication **to gain little bit on the speed**" | ...để **tăng tốc độ một chút** | Ý: bỏ mã hóa nội bộ để được nhanh hơn |
| "**in whichever environment, we require** more security" | **in environments where we require** more security | Lỗi diễn đạt |
