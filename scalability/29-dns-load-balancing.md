# DNS và khả năng cân bằng tải (DNS as Load Balancer?)

Đến giờ ta biết **DNS dùng để chuyển URL**, chính xác hơn là **tên miền (domain name)**, **thành địa chỉ IP**.

❓ **Có thể dùng DNS cho việc gì khác không?** Để trả lời, cần hiểu **DNS được cấu hình như thế nào**.

---

## 1. Cấu hình DNS: A Records

- Cấu hình DNS có các **A record (Address record)**.
- A record cho biết: **với một domain name, những IP address nào đang phục vụ domain đó**.
- **Có thể có nhiều A record**, tức là **nhiều IP cùng phục vụ một domain name**.

```
   abc.com.   A   203.0.113.10
   abc.com.   A   203.0.113.11
   abc.com.   A   203.0.113.12
```

👉 Điều này **mở ra cơ hội làm một kiểu load balancing**.

---

## 2. Load balancing bằng DNS

### Hai cách DNS trả kết quả

| Cách | Mô tả | Hợp với client nào |
|---|---|---|
| **Trả về 1 IP** | Chọn **một IP** trong danh sách theo **round robin** hoặc **ngẫu nhiên** | **Browser**: cách này phù hợp nhất cho browser |
| **Trả về danh sách IP** | Trả **cả danh sách** để client tự chọn | **Thick client** (client có logic riêng): **tự cân bằng tải được** |

### Ví dụ

- Có **3 server** cùng phục vụ một ứng dụng.
- Mỗi lần gọi DNS, DNS trả về **một IP** (ngẫu nhiên hoặc round robin).
- 👉 Client **không còn luôn đi vào cùng một instance**, mà **vào bất kỳ instance nào**. **Đó chính là load balancing.**
- Nếu nhận được **danh sách IP**, client **tự cân bằng tải** được.
  - **Browser sẽ không làm việc đó**.
  - Nhưng **thick client có logic riêng** thì làm được.

```
   Client A ──► DNS ──► 203.0.113.10 ──► Server 1
   Client B ──► DNS ──► 203.0.113.11 ──► Server 2   (round robin)
   Client C ──► DNS ──► 203.0.113.12 ──► Server 3
```

---

## 3. DNS Health Check

- DNS **có thể được cấu hình health check**:
  - DNS **ping backend instance** để biết nó **có phản hồi không**.
  - **Không phản hồi** nghĩa là instance **không còn sống**, nên DNS **không trả IP của nó** trong response.
- 👉 Client **tránh được việc gửi request tới instance đã chết**.
- Tính năng này **chắc chắn có trên Cloud DNS** như **Amazon** (Route 53) và **Google** (Cloud DNS). **Các DNS khác cũng có thể có.**

---

## 4. Tại sao DNS vẫn không được dùng làm Load Balancer?

Dù DNS có **những tính năng hay** như vậy, **nó vẫn không được dùng làm load balancer**.

### Load balancer thật sự hoạt động chủ động (active)

- Load balancer là phần cứng hoặc phần mềm **rất chủ động**:
  - **Theo dõi liên tục** instance nào **bị sập**.
  - **Ngay khi phát hiện** instance sập, nó **ngừng gửi traffic** tới instance đó.

### DNS không làm được như vậy, vì caching

- DNS **cần một khoảng thời gian trễ (lead time)** để chuyển đổi.
- Lý do: để **scale**, DNS **dựa rất nhiều vào caching**.
  - Kết quả *"domain này ánh xạ tới các IP này"* **được cache** ở nhiều nơi (browser, OS, DNS resolver…).
  - Ta có thể nhận **response đã cache**, và nó **có thể đã cũ (stale)** xét về mặt cân bằng tải.
  - 👉 Kết quả là **gửi request tới instance không còn khỏe**.

### Kiểm soát bằng TTL, nhưng có giới hạn

- **TTL (Time To Live)**: cho biết response **chỉ có hiệu lực trong bao lâu**, ví dụ **1 giờ**, **1 ngày**, **1 phút**, **30 giây**… tùy cấu hình.
- Để DNS gần giống load balancer, ta **muốn TTL rất thấp**.
- **Nhưng**:
  - **TTL = 0** nghĩa là **không cache được** ở đâu cả, và **DNS server bị quá tải**.
  - Nên **phải đặt TTL ở một mức nhất định**.
  - Tùy **mức tải chịu được**, **mỗi DNS yêu cầu TTL khác nhau**, và **TTL có thể khá cao**.
  - 👉 Với TTL cao như vậy, **dùng DNS làm load balancer là không thực tế**.

```
   TTL thấp ──► thông tin mới, nhưng DNS bị QUÁ TẢI
   TTL cao  ──► DNS nhẹ tải, nhưng thông tin CŨ (gửi nhầm tới instance chết)
              ⇒ không có mức TTL nào vừa đủ để DNS thay được load balancer
```

> 🔗 Điều này **khớp với bài [03 Reverse Proxy](03-reverse-proxy.md)**: "không dùng DNS thay cho reverse proxy, vì DNS cache có thể bị cũ (stale) rất lâu, trong khi instance thay đổi liên tục".

---

## 5. So sánh DNS và Load Balancer

| Tiêu chí | **DNS** | **Load Balancer** |
|---|---|---|
| Phân phối tới nhiều IP | ✅ Nhiều A record, round robin hoặc random | ✅ |
| Health check | ✅ Có (cloud DNS) | ✅ |
| **Phản ứng khi instance sập** | ❌ **Chậm**, vì **cache và TTL** | ✅ **Ngay lập tức**, theo dõi chủ động |
| **Bản chất** | **Thụ động** (passive), dựa vào cache | **Chủ động** (active) |

---

## 6. Tóm lại

> 💡 **Ý chính:**
> - DNS có thể có **nhiều A record** cho một domain, nên làm được **load balancing đơn giản**: trả **1 IP** theo round robin hoặc random (cho browser), hoặc trả **danh sách IP** để thick client tự chọn.
> - Cloud DNS (Amazon, Google) còn có **health check** để không trả về IP của instance đã chết.
> - **Nhưng DNS không được dùng làm load balancer**, vì nó **dựa vào caching**. Response có thể **stale** và gửi nhầm tới instance chết. **TTL thấp** thì DNS **quá tải**, **TTL cao** thì **không thực tế**. DNS **không thể cân bằng tải một cách chủ động (active)**.
> - Tuy vậy, DNS vẫn có **một số ứng dụng gần giống load balancing** (bài sau).

---

### Ghi chú sửa lỗi transcript
- "list of **IEPs**" → "list of **IPs**".
- "that results in **two** load balancing" → "that results in load balancing".
- "for a **tech** client where there is some logic" → nhiều khả năng là "**thick** client" (client có logic riêng, không phải browser).
- "**DNS's**" → "**DNS servers**".
