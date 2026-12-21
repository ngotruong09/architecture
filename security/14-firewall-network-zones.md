# 14. Áp dụng Firewall cho hệ thống: Phân vùng mạng (Subnets, DMZ)

> Đã biết firewall **là gì** và **cấu hình rule** ra sao ([bài 13](13-firewall-basics.md)). Bài này xem cách **dùng firewall cho toàn bộ hệ thống**: chia hệ thống thành **các vùng mạng (subnet / zone)** và chỉ mở **đúng những kênh cần thiết**.

---

## 1. Chia hệ thống thành 4 Subnet (Zone)

> **Subnet** (mạng con): tạm hiểu là **một dải địa chỉ IP bên trong một mạng**. Toàn bộ hệ thống nằm trong **một mạng (domain)**, và trong đó ta tạo ra **4 subnet**, tức 4 dải IP.

```
                      INTERNET (bên ngoài)
                            │
                            │  ✅ CHỈ port 443 (HTTPS/TLS)
                            │  ❌ mọi port khác (kể cả HTTP 80)
  ╔═════════════════════════▼═══════════════════════════════════════════════════════╗
  ║ RANH GIỚI HỆ THỐNG (intranet / domain)                                           ║
  ║                                                                                  ║
  ║   ┌─────────────────────────────────────────────────────────────────────────┐    ║
  ║   │  🟡 DMZ – Demilitarized Zones (truy cập được từ Internet)                 │    ║
  ║   │   ┌───────────────────────┐        ┌───────────────────────┐            │    ║
  ║   │   │ SUBNET 1              │        │ SUBNET 2              │            │    ║
  ║   │   │ (ví dụ: Load Balancer)│        │ (ví dụ: Web Apps)     │            │    ║
  ║   │   └───────────────────────┘        └───────────────────────┘            │    ║
  ║   └───────────────────────────────────────┬─────────────────────────────────┘    ║
  ║                                           │ ✅ CHỈ port 8080                      ║
  ║                                           ▼                                      ║
  ║   ┌─────────────────────────────────────────────────────────────────────────┐    ║
  ║   │  🔵 SERVICES SUBNET (chỉ nội bộ)   Catalog │ Order │ Inventory │ ...   :8080 │    ║
  ║   └───────────────────────────────────────┬─────────────────────────────────┘    ║
  ║                                           │ ✅ CHỈ port 1522                      ║
  ║                                           │ (CHỈ từ Services subnet)              ║
  ║                                           ▼                                      ║
  ║   ┌─────────────────────────────────────────────────────────────────────────┐    ║
  ║   │  🔴 DB SUBNET (chỉ nội bộ)          Database                       :1522 │    ║
  ║   └─────────────────────────────────────────────────────────────────────────┘    ║
  ║                                                                                  ║
  ║   ❌ Web Apps (DMZ) ──X──► DB subnet  (không cần ⇒ không cho)                     ║
  ║   ❌ Internet ────────X──► Services subnet / DB subnet                            ║
  ╚══════════════════════════════════════════════════════════════════════════════════╝
```

| Subnet | Loại vùng | Ai được truy cập | Port mở |
|--------|-----------|------------------|---------|
| **Subnet 1, Subnet 2** | 🟡 **DMZ** (Demilitarized Zone, vùng phi quân sự) | **Internet / bên ngoài** | **Chỉ 443** |
| **Services subnet** | 🔵 **Nội bộ hoàn toàn** | Chỉ **ứng dụng trong intranet** | **Chỉ 8080** |
| **DB subnet** | 🔴 **Nội bộ hoàn toàn** | **Chỉ Services subnet** | **Chỉ 1522** |

> Giảng viên không nói rõ subnet 1 và subnet 2 chứa gì. Ví dụ "Load Balancer" và "Web Apps" trong sơ đồ là **giả định hợp lý** dựa trên ngữ cảnh: web app nằm ở vùng truy cập được từ ngoài.

---

## 2. Quy tắc truy cập giữa các vùng

### 2.1. DMZ: vùng cho phép truy cập từ bên ngoài
- **Subnet 1 và Subnet 2** là **Demilitarized Zones (DMZ)**.
- Chứa **các ứng dụng được phép truy cập từ Internet** hoặc từ bên ngoài mạng.

### 2.2. Vùng nội bộ: Services và DB
- **Services subnet** và **DB subnet** là vùng **hoàn toàn nội bộ**.
- **Chỉ** các ứng dụng **thuộc intranet** (toàn bộ domain của ta) mới truy cập được.
- **Không** ứng dụng hay host **bên ngoài** nào truy cập được hai subnet này.

### 2.3. DB subnet: chỉ Services subnet được truy cập
- **Chỉ Services subnet** được truy cập **DB subnet**.
- **Ngay cả Web Applications** (trong DMZ) **cũng không** được truy cập DB subnet.
- **Lý do:** **truy cập đó không cần thiết**.

> 🔑 **Nguyên tắc:** **Không cần thì không cho.** Quyền truy cập phải **hạn chế tối đa** và chỉ **cấp khi thực sự cần (need basis)**. Các **nguyên tắc bảo mật** liên quan sẽ học sau.

---

## 3. Tinh chỉnh thêm: chỉ mở đúng Port

### 🟡 DMZ: chỉ port **443**
- Ứng dụng bên ngoài **chỉ được** truy cập vào DMZ qua **port 443**, là **port bảo mật** của **TLS/SSL**.
- **Mọi port khác bị chặn** với host bên ngoài.
- Nghĩa là bên ngoài **không thể** giao tiếp bằng **HTTP**, mà **bắt buộc dùng HTTPS**.

### 🔵 Services subnet: chỉ port **8080**
- Giả sử mọi service nội bộ chạy trên **port 8080**.
- Chỉ **mở port 8080** cho services. **Không mở port nào khác.**

### 🔴 DB subnet: chỉ port **1522**
- Giả sử **1522** là port của database.
- Ứng dụng trong Services **chỉ kết nối được** tới DB host qua **port 1522**, nơi DB service đang chạy.

---

## 4. Tóm tắt dạng bảng Firewall Rules

| # | Source | Target | Port | Action |
|---|--------|--------|------|--------|
| 1 | Internet | DMZ (Subnet 1, 2) | **443** | ✅ Allow |
| 2 | Internet | DMZ | Mọi port khác (kể cả 80) | ❌ Deny |
| 3 | Internet | Services subnet, DB subnet | Bất kỳ | ❌ Deny |
| 4 | Intranet (DMZ…) | Services subnet | **8080** | ✅ Allow |
| 5 | Intranet | Services subnet | Port khác | ❌ Deny |
| 6 | **Services subnet** | DB subnet | **1522** | ✅ Allow |
| 7 | DMZ (Web Apps) / nơi khác | DB subnet | Bất kỳ | ❌ Deny |

---

## 5. Kết quả đạt được

Bằng cách dùng firewall như vậy:
- **Không có truy cập trái phép.**
- **Không có loại truy cập nào** mà ta **không hiểu** hoặc **không lường trước**.
- **Chỉ những kênh giao tiếp** mà ta **mong đợi và dự tính** mới được mở, và mở **một cách có chọn lọc**.

👉 Theo bài giảng, cách làm này cho ta **bảo mật mạng đầy đủ**. Xem phần bổ sung để có góc nhìn thận trọng hơn.

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Firewall không phải "bảo mật mạng đầy đủ".** Firewall chỉ kiểm soát **ai nói chuyện với ai qua port nào**. Nó **không** chặn được:
>   - **tấn công qua chính port 443 đã mở**, ví dụ SQL Injection hay XSS trong request HTTPS hợp lệ (cần **WAF** và code an toàn);
>   - **credential bị đánh cắp**;
>   - **service nội bộ bị xâm nhập** rồi dùng kênh 8080 hoặc 1522 hợp lệ.
>
>   👉 Cần **Defense in Depth**: firewall, TLS, xác thực, phân quyền, và phòng chống lỗ hổng. Đây chính là các phần còn lại của module.
> - **Port 80 thực tế:** nhiều hệ thống vẫn **mở port 80** nhưng **chỉ để redirect 301 sang HTTPS** (người dùng gõ `example.com` không có `https://`), kết hợp **HSTS**. Đóng hẳn port 80 như bài giảng cũng là một lựa chọn hợp lệ.
> - **Port 1522:** port mặc định của **Oracle Listener** là **1521**. Port 1522 thường dùng cho listener thứ hai hoặc **TCPS** (Oracle qua TLS). Các port mặc định khác: PostgreSQL **5432**, MySQL **3306**, SQL Server **1433**, MongoDB **27017**, Redis **6379**.
> - **Kiến trúc trên cloud (ví dụ AWS VPC):**
>   - **Public subnet**: thường **chỉ đặt Load Balancer** (và NAT Gateway). Web app/API đặt ở **private subnet** phía sau LB. Như vậy **DMZ càng nhỏ càng tốt**.
>   - **Private subnet**: services và DB, **không có IP public**.
>   - Egress từ private subnet ra Internet (nếu cần) đi qua **NAT Gateway** hoặc **egress proxy**, kèm rule kiểm soát.
>   - Dùng **Security Group tham chiếu Security Group**, ví dụ "DB-SG chỉ nhận 5432 **từ App-SG**", thay vì dải IP.
> - **Rule nên chặt cả về nguồn:** Services subnet chỉ nên nhận 8080 **từ DMZ** (nơi gọi thật sự), không phải "từ mọi nơi trong intranet". Với các service gọi nhau, có thể siết tới **từng cặp service**, gọi là **micro-segmentation**. Đây chính là mối quan tâm ⑥ "Catalog không được gọi Order" ở [bài 01](01-security-concerns.md).
> - **Truy cập quản trị (SSH/RDP):** **không mở** port 22/3389 ra Internet. Dùng **Bastion / Jump host** trong DMZ quản trị riêng, **VPN**, hoặc dịch vụ như **AWS Systems Manager Session Manager** (không cần mở port).
> - **Nguyên tắc "need basis"** mà giảng viên nhắc chính là **Principle of Least Privilege**, áp dụng ở tầng mạng.

---

## 💡 Ý chính

> - Chia hệ thống thành **các subnet (dải IP)**, mỗi subnet có **quy tắc truy cập riêng**:
>   - 🟡 **DMZ** (Subnet 1, 2): **Internet truy cập được**, nhưng **chỉ qua port 443**. Bắt buộc HTTPS, chặn HTTP.
>   - 🔵 **Services subnet**: **chỉ nội bộ**, **chỉ port 8080**.
>   - 🔴 **DB subnet**: **chỉ Services subnet** truy cập được, **chỉ port 1522**. **Kể cả Web Apps cũng bị chặn** vì không cần.
> - **Nguyên tắc:** quyền truy cập **hạn chế tối đa**, **chỉ cấp khi cần**.
> - Chỉ mở **đúng những kênh mong đợi**, **có chọn lọc**, để không có truy cập trái phép hay ngoài dự kiến.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "So let's say **this the boundary** of our system" | let's say **this is the boundary** | Thiếu "is" |
| "only those channels are open **and that to selectively**" | **and that too, selectively** | "too" bị nhận thành "to" |
| "So any application **can from services** can connect to a DB" | any application **from services** can connect to a DB | Lặp/đảo từ |
| "**They are- they will have** those applications" | They will have those applications | Ngập ngừng |
| "that provides us **full network security**" | | Phát biểu hơi quá. Firewall chỉ là **một lớp**. Xem phần bổ sung |
| "port 1522, let's say it's the port of our database" | | Chỉ là ví dụ. Oracle mặc định là **1521** |
