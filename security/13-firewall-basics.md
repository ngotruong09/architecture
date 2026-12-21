# 13. Firewall (Tường lửa): Khái niệm và Cấu hình

> Bài trước ([bài 12](12-tls-termination-in-practice.md)) kết luận rằng **intranet** sẽ được bảo vệ bằng **firewall**. Bài này học firewall **là gì** và **cấu hình ra sao**. Bài sau sẽ xem **áp dụng firewall vào toàn hệ thống** thế nào.

---

## 1. Vì sao cần Firewall?

- **Không muốn** bất kỳ **thực thể bên ngoài** nào truy cập vào **intranet** của ta.
- Nói chung, cần **bảo mật tốt hơn cho hạ tầng**, vì ta **không muốn ai cũng** truy cập được ứng dụng.
- Đôi khi cần **chặn** một số **người** hoặc **nguồn (origin)** cụ thể.

👉 Đó là việc của **firewall**.

---

## 2. Firewall là gì?

> **Firewall** là một **bộ lọc (filter)**: một **thành phần mạng** đứng **giữa hệ thống của ta** và **client**.

```
                          ┌──────────────┐
  Client 1 ──────────────►│              │──── ✅ được phép ────► ┌──────────────┐
  Client 2 ──────────────►│   FIREWALL   │                        │  HỆ THỐNG     │
  😈 Hacker ─────────────►│  (bộ lọc)    │──── ❌ bị chặn          │  CỦA TA       │
                          │              │                        └──────────────┘
                          └──────────────┘
```

Firewall kiểm tra:
- Request đến từ client có **được phép** không?
- Client đó **có được phép gửi request** này không?

---

## 3. Hai chức năng và hai chiều giao tiếp

### Hai chức năng
| Chức năng | Ý nghĩa |
|-----------|---------|
| ✅ **Allow** | **Cho phép** giao tiếp mạng |
| ❌ **Deny** | **Chặn** giao tiếp mạng |

### Hai chiều giao tiếp

```
                       ┌───────────────── HỆ THỐNG CỦA TA ─────────────────┐
   INTERNET            │                                                   │
                       │                                                   │
   Client ──INGRESS───►│──► Web App   (giao tiếp ĐI VÀO)                    │
                       │                                                   │
   API bên ngoài ◄─────│◄── Service   (giao tiếp ĐI RA – EGRESS)            │
                       │    (ví dụ gọi cổng thanh toán, API bên thứ 3)      │
                       └───────────────────────────────────────────────────┘
```

| Chiều | Tên | Ví dụ |
|-------|-----|-------|
| ⬇️ **Đi vào** | **Ingress** (incoming) | Client từ Internet gọi vào web application |
| ⬆️ **Đi ra** | **Egress** (outgoing) | Một ứng dụng trong hệ thống **truy cập Internet**, hoặc gọi **hệ thống khác ngoài mạng** của ta |

👉 Ta **thiết lập các rule (luật)** trong firewall để **cho phép hoặc chặn** từng loại giao tiếp.

---

## 4. Ingress Rules (Luật cho chiều đi vào)

Cấu trúc: **Source** (nguồn, phía client) → **Target** (đích, component của ta, ví dụ web application).

| Trường | Ý nghĩa | Ví dụ / mục đích |
|--------|---------|------------------|
| **Source IP (range)** | **Dải IP nguồn** được phép truy cập | Thấy **hacker từ một số quốc gia** đang tấn công, mà khách hàng **không ở quốc gia đó** thì **chặn** dải IP đó |
| **Target IP (range)** | **Component nào** của ta được phép truy cập từ bên ngoài | Hệ thống có **nhiều component**, nhưng **không muốn tất cả** lộ ra ngoài. Chỉ mở **LB / web app** |
| **Port** | **Cổng nào** trên Target được dùng | Chỉ mở 443 (HTTPS) |
| **Protocol** | **Giao thức nào** được phép | Chỉ HTTP? TCP nói chung? UDP? FTP? |

**Ví dụ bảng Ingress rules:**

| # | Source IP | Target IP | Port | Protocol | Action |
|---|-----------|-----------|------|----------|--------|
| 1 | `0.0.0.0/0` (mọi nơi) | `10.0.1.10` (External LB) | 443 | TCP | ✅ Allow |
| 2 | `203.0.113.0/24` (dải IP đang tấn công) | Bất kỳ | Bất kỳ | Bất kỳ | ❌ Deny |
| 3 | `0.0.0.0/0` | `10.0.2.0/24` (dải DB) | Bất kỳ | Bất kỳ | ❌ Deny |

---

## 5. Egress Rules (Luật cho chiều đi ra)

Cấu trúc: **Target** (ứng dụng **của ta**) → **Destination** (đích **bên ngoài**).

| Trường | Ý nghĩa | Ví dụ |
|--------|---------|-------|
| **Target IP (range)** | **Ứng dụng nào của ta** được phép giao tiếp ra ngoài | Chỉ Payment Service được gọi ra ngoài |
| **Destination IP (range)** | **Đích bên ngoài** được phép gọi tới: Internet, hoặc một ứng dụng có IP cụ thể trên Internet | IP của cổng thanh toán đối tác |
| **Port** | Qua **cổng nào** | 443 |
| **Protocol** | Qua **giao thức nào** | TCP |

**Ví dụ bảng Egress rules:**

| # | Target IP (của ta) | Destination IP | Port | Protocol | Action |
|---|--------------------|----------------|------|----------|--------|
| 1 | `10.0.3.5` (Payment Service) | `198.51.100.20` (cổng thanh toán) | 443 | TCP | ✅ Allow |
| 2 | `10.0.0.0/16` (mọi thứ khác) | `0.0.0.0/0` (Internet) | Bất kỳ | Bất kỳ | ❌ Deny |

> 📌 **Ở mọi trường IP đều chỉ định được dải IP (range)**, thường viết theo dạng **CIDR**, ví dụ `10.0.1.0/24` là 256 địa chỉ từ 10.0.1.0 đến 10.0.1.255.

---

## 6. Tổng hợp

| | Ingress | Egress |
|---|---------|--------|
| Chiều | Bên ngoài **vào** hệ thống | Hệ thống **ra** bên ngoài |
| Phía bên ngoài | **Source IP** | **Destination IP** |
| Phía của ta | **Target IP** | **Target IP** |
| Kiểm soát thêm | Port, Protocol | Port, Protocol |
| Hành động | Allow / Deny | Allow / Deny |

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Nguyên tắc vàng: Default Deny.** **Chặn tất cả theo mặc định**, chỉ **mở đúng những gì cần** (allowlist). Đây là **least privilege** ở tầng mạng. Ngược lại, mặc định mở rồi chặn từng thứ (denylist) rất dễ sót.
> - **Chính xác hóa về "Protocol":** firewall mạng truyền thống (L3/L4) lọc theo **IP, port và giao thức tầng transport** (**TCP / UDP / ICMP**). **HTTP và FTP** là giao thức **tầng ứng dụng**: firewall thường nhận diện chúng **qua port** (80/443 cho HTTP/HTTPS, 21 cho FTP). Muốn lọc theo **nội dung HTTP** (URL, header, payload) thì cần **WAF** hoặc **Next-Gen Firewall (L7)**.
> - **Stateful và Stateless:**
>   - **Stateful firewall** nhớ trạng thái kết nối: đã cho request **đi vào** thì **tự động** cho response **đi ra**. Ví dụ **AWS Security Group**.
>   - **Stateless firewall** đánh giá **từng gói tin** độc lập, nên phải mở **cả hai chiều**, kể cả dải **ephemeral port** (1024–65535) cho response. Ví dụ **AWS Network ACL**.
> - **Các loại firewall:**
>
>   | Loại | Ví dụ |
>   |------|-------|
>   | **Network firewall** (thiết bị hoặc dịch vụ mạng) | Palo Alto, Fortinet, Check Point, AWS Network Firewall |
>   | **Host-based firewall** (trên từng máy) | `iptables` / `nftables`, `firewalld`, Windows Defender Firewall |
>   | **Cloud firewall** | AWS Security Group / NACL, Azure NSG, GCP VPC firewall rules |
>   | **WAF** (Web Application Firewall, L7) | Chống SQL Injection, XSS ở tầng HTTP (AWS WAF, Cloudflare, ModSecurity) |
>   | **Kubernetes NetworkPolicy** | Firewall giữa các Pod |
>
> - **Cloud Security Group có thể tham chiếu Security Group khác** thay vì IP. Ví dụ "DB chỉ nhận kết nối từ **SG của App tier**". Cách này rất tiện khi IP thay đổi liên tục do autoscaling.
> - **Vì sao Egress quan trọng (hay bị bỏ quên):** nếu một server **bị xâm nhập**, kẻ tấn công cần **gọi ra ngoài** để:
>   - tải mã độc về,
>   - kết nối máy chủ điều khiển (**C2**),
>   - **tuồn dữ liệu ra ngoài (data exfiltration)**.
>
>   Chặn egress chặt sẽ **cắt đứt** những đường này.
> - **Chặn theo quốc gia (Geo-blocking) có giới hạn:** kẻ tấn công dễ dàng dùng **VPN / proxy** ở quốc gia khác. Đây chỉ là **một lớp** phòng thủ, không phải giải pháp đầy đủ.
> - **Thứ tự rule:** nhiều firewall đánh giá rule **theo thứ tự hoặc độ ưu tiên**, và **rule khớp đầu tiên thắng**. Đặt sai thứ tự có thể vô tình mở toang hệ thống.

---

## 💡 Ý chính

> - **Firewall** là **bộ lọc mạng** đứng giữa hệ thống và client, nhằm **chặn thực thể bên ngoài** vào intranet và **chặn nguồn không mong muốn**.
> - **Hai chức năng:** **Allow** và **Deny**. **Hai chiều:** **Ingress** (đi vào) và **Egress** (đi ra).
> - **Ingress rule:** **Source IP** (ai được vào, ví dụ chặn dải IP của hacker), **Target IP** (component nào được lộ ra ngoài), **Port**, **Protocol**.
> - **Egress rule:** **Target IP** (ứng dụng nào của ta được gọi ra), **Destination IP** (được gọi tới đâu), **Port**, **Protocol**.
> - Mọi trường IP đều chỉ định được **dải IP**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "So that's called **less egress** communication" | that's called **egress** communication | Lỗi nhận dạng, thừa "less" |
| "Similarly for egress **conflict**" | for egress **configuration / communication** | Lỗi nhận dạng |
| "**through work quotes and through work protocol**" | **through which ports and through which protocol** | Lỗi nhận dạng nặng ("which ports" thành "work quotes") |
| "So which IPs **can actually allowed** to make external communication" | which IPs **are actually allowed** | Ngữ pháp |
| "then we can **put use** this kind of filter" | then we can **use** this kind of filter | Giảng viên tự sửa |
| "sit between our system and **our, and our** clients" | between our system and our clients | Lặp từ |
| "Do we allow only HTTP or we generally allow TCP... UDP, FTP" | | Gộp lẫn giao thức tầng ứng dụng (HTTP, FTP) với tầng transport (TCP, UDP). Xem phần bổ sung |
| "**then, and then** target talks about our own applications" | **then** target... | Lặp từ |
