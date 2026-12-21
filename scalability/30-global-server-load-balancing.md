# Global Server Load Balancing (GSLB): cân bằng tải toàn cầu bằng DNS

---

## 1. Tại sao lại bàn về DNS như một load balancer?

- Đã biết: **DNS không được dùng làm load balancer**, vì nó **cache dữ liệu tên miền**, nên có thể trả về **IP đã cũ (stale)**.
- **Nhưng có một trường hợp rất cụ thể** mà DNS **được dùng làm load balancer**: **Global Server Load Balancing (GSLB)**.
- **Ngoài trường hợp này, DNS không được dùng làm load balancer.**

---

## 2. Mức region (trong một vùng) vs Mức global (toàn cầu)

### Trong một region hoặc zone: rất động (dynamic)

- Ứng dụng chạy **trong một region hoặc zone**, đứng **sau một load balancer**.
- Có **hàng trăm, hàng nghìn server** web app phía sau LB, và **LB giữ IP của tất cả instance**.
- Vì **có quá nhiều instance**, **rất có thể hằng ngày đều có instance bị sập**:
  - Danh sách IP của LB phải được **cập nhật với tần suất rất cao**.
  - Nếu **không cập nhật nhanh và thường xuyên**, một số request **đi vào instance đã chết** và **không được phục vụ**, dẫn tới **tỷ lệ lỗi request rất cao**.
- 👉 Cần **cập nhật dữ liệu thường xuyên** và **chuyển sang dữ liệu mới thật nhanh**. **DNS không làm được điều này.**

### Ở mức global: khá tĩnh (static)

- Ở mức toàn cầu chỉ có **3–4 region**, ví dụ **North America**, **Asia-Pacific (APAC)**…
- Tình hình **không động như vậy**, vì:
  - **Số region ít.**
  - Mỗi region đã **được xây dựng với rất nhiều dự phòng (redundancy)** bên trong, nên **cả một region sập là chuyện không dễ xảy ra**.
  - **Region sập là sự kiện hiếm**, và số region **không nhiều** đến mức sự kiện đó trở nên thường xuyên.
  - 👉 **Độ tin cậy của region rất cao.**
- 👉 Ở mức global, **dữ liệu về region và trạng thái sống của region** **khá tĩnh trong thời gian dài**.

| | **Trong region** (instance) | **Mức global** (region) |
|---|---|---|
| Số lượng | Hàng trăm, hàng nghìn instance | **3–4 region** |
| Tần suất sập | **Hằng ngày** | **Rất hiếm** |
| Tính chất | **Rất động** | **Khá tĩnh** |
| Dùng | **Load balancer** | ✅ **DNS** dùng được |

### Vì sao DNS dùng được ở mức global?

- Trước đây **không dùng DNS** vì **rủi ro dữ liệu cũ (stale)**.
- Ở mức global, dữ liệu **khá tĩnh trong thời gian dài**, nên **không có rủi ro đó**.
- Nếu một region **sập** hoặc **không khả dụng do quá tải nặng**:
  - DNS **phát hiện được**, dù **không nhanh lắm**.
  - Rồi **định tuyến traffic sang nơi khác**.
- Việc chuyển hướng **mất một khoảng thời gian**, nhưng vì sự kiện này **rất hiếm**, nên **độ trễ đó chấp nhận được**.

---

## 3. GSLB hoạt động như thế nào?

### Ví dụ

- **2 data center**: một ở **North America**, một ở **Asia-Pacific**. Thực tế có thể nhiều hơn.
- **User ở North America** (hoặc gần North America) truy cập hệ thống qua **domain name**:
  1. Browser **query DNS** để phân giải domain name thành IP.
  2. DNS **xem vị trí địa lý (geographic location)** của user.
  3. DNS biết có **data center ở North America**, nên **trả về IP của data center North America**.
  4. User **kết nối tới data center North America**.
- **User ở APAC** nhận **IP của data center APAC**, nên **kết nối tới data center APAC**.

```
                          ┌───────────────┐
   User (North America) ─►│     DNS       │◄─ User (Asia-Pacific)
           │              │ (geo-aware)   │            │
           │  IP NA DC    └───────────────┘   IP APAC DC │
           ▼                                           ▼
   ┌──────────────────────┐   data sync    ┌──────────────────────┐
   │ North America DC     │ ◄────────────► │ Asia-Pacific DC      │
   │ [LB] → Web/Svc/DB    │                │ [LB] → Web/Svc/DB    │
   └──────────────────────┘                └──────────────────────┘
```

### DNS không phải load balancer điển hình mà là routing

- User North America **không bị chuyển qua lại (to and fro)** giữa North America và APAC **tùy theo tải** của mỗi region.
- User North America **luôn được đưa tới North America**.
- **Chỉ trong trường hợp hiếm**, khi North America **quá tải đến mức không khả dụng** hoặc **sập hoàn toàn**, user mới **bị chuyển sang APAC**.
- 👉 **Không giống load balancer điển hình** (chia request qua lại giữa nhiều server). **Nó giống định tuyến (routing) hơn**.
- 👉 **DNS đóng vai load balancer bằng cách định tuyến giữa nhiều region.**

---

## 4. Lợi ích của GSLB

### a. Scalability

- **Trước đây**: hệ thống **chỉ chạy ở một region**, và **mọi user toàn cầu** phải kết nối tới **một region duy nhất**.
- **Bây giờ**: nhờ DNS, có thể **host hệ thống ở nhiều region** và **phục vụ user từ nhiều vị trí địa lý**.
- 👉 Theo một nghĩa nào đó, ta đã **scale hệ thống** để phục vụ user nhiều region.

### b. Performance (nhờ locality, tức là tính cục bộ)

- **Locality**: user North America **không cần kết nối tới data center ở APAC**, mà **kết nối tới data center ở North America** (nếu khả dụng).
- 👉 **Cải thiện hiệu năng cho user toàn cầu.**

**Các tiêu chí DNS có thể dùng để định tuyến:**

| Tiêu chí | Mô tả |
|---|---|
| **Latency** | DNS có **dữ liệu latency** từ vị trí user tới từng region, và chọn region **latency thấp nhất** |
| **Proximity** (khoảng cách) | Chọn data center **gần user nhất về khoảng cách** |
| **Geography** (địa lý, quốc gia) | Các quốc gia **nằm sát nhau** có thể khiến **data center gần nhất lại ở quốc gia khác**. DNS **nhận diện quốc gia của user** và đưa user tới **data center dành riêng cho quốc gia đó** (ví dụ vì yêu cầu lưu trữ dữ liệu trong nước) |

### c. High Availability

- **Nhiều data center ở nhiều region**, nên **availability của ứng dụng tăng**.
- Nếu **North America sập** hoặc **quá tải đến mức không khả dụng**:
  - DNS **phát hiện sau một khoảng thời gian**.
  - **Chuyển user North America sang APAC.**

#### Việc chuyển đổi không nhanh, và cũng không nên quá nhanh

- Nếu **chuyển qua lại (to and fro) quá nhiều và quá nhanh**, ta **có thể làm hỏng dữ liệu (corrupt data)**:
  - Có **dữ liệu ở North America** và **dữ liệu ở APAC**, và chúng **liên tục đồng bộ (sync) với nhau**.
  - Chuyển qua lại quá nhanh thì **dữ liệu bị hỏng**. Ít nhất là **với hầu hết hệ thống**.
- 👉 **DNS mất thời gian để chuyển đổi là điều tốt**: ta chỉ muốn chuyển **khi chắc chắn tuyệt đối** region đó **không khả dụng**, và việc xác nhận đó **cần thời gian**.
- 👉 **Dù sao thì độ trễ của DNS ở đây cũng là điều mong muốn.**

### d. Disaster Recovery (khôi phục sau thảm họa)

- **Giống high availability**: nếu **một region sập hoàn toàn**, user **được chuyển sang region khác**.
- **Khác biệt**: việc chuyển đổi **có thể không nhanh**, vì:
  - **Region dự phòng (fallback region)** thường **không phải region đang hoạt động (not active)**.
  - Phải **khởi động ứng dụng** ở region dự phòng.
  - Thậm chí phải **làm mới và nạp dữ liệu (refresh & load data)** ở region đó.
  - Xong hết thì region mới **bắt đầu hoạt động**.
- Kiểu chuyển đổi này **cũng hoạt động qua DNS load balancing**. Thực chất **không phải load balancing**, mà là **định tuyến request sang region khác**.
- Chi tiết về disaster recovery sẽ học ở phần **Reliability**.

| | **High Availability** | **Disaster Recovery** |
|---|---|---|
| Region dự phòng | **Đang hoạt động (active)**, dữ liệu đã đồng bộ | **Không hoạt động**, phải khởi động |
| Tốc độ chuyển đổi | Mất một khoảng thời gian (có chủ đích) | **Chậm hơn nhiều**: khởi động app, nạp dữ liệu |
| Cơ chế | DNS routing | DNS routing |

---

## 5. Điều kiện tiên quyết: đồng bộ dữ liệu giữa các region

- **GSLB = DNS làm load balancer, hay đúng hơn là làm router.**
- Nhưng cần hiểu **làm sao giữ dữ liệu đồng bộ giữa hai region**.
- 👉 **Nếu không đồng bộ được dữ liệu, toàn bộ cơ chế DNS load balancing này sẽ không hoạt động.**
- Đó là chủ đề của bài tiếp theo.

> 🔗 Liên hệ **bài 12**: **master–master replication** là cấu hình dùng cho **database toàn cầu**, khi user mỗi vùng ghi vào DB gần mình.

---

## 6. Tóm lại

> 💡 **Ý chính:**
> - **DNS chỉ được dùng làm load balancer trong một trường hợp: Global Server Load Balancing.** Ở mức global chỉ có **ít region**, và region **rất hiếm khi sập**, nên dữ liệu **khá tĩnh**. Vì vậy **cache hay TTL của DNS không còn là vấn đề**.
> - DNS **định tuyến user tới region phù hợp** dựa trên **latency, khoảng cách hoặc quốc gia**. Đây là **routing** chứ không phải cân bằng tải qua lại.
> - Lợi ích: **scalability** (phục vụ user nhiều region), **performance** (nhờ locality), **high availability** (chuyển region khi region sập) và **disaster recovery** (chuyển sang region dự phòng, chậm hơn).
> - Việc **chuyển đổi chậm là điều mong muốn**, để tránh **làm hỏng dữ liệu** đang đồng bộ giữa các region.
> - **Điều kiện tiên quyết**: phải **đồng bộ được dữ liệu giữa các region** (bài sau).

---

### Ghi chú sửa lỗi transcript
- "because it **CAEs** naming data" → "because it **caches** naming data".
- "the list of IP addresses that **are** load balancer holds" → "that **our** load balancer holds".
- "the use of **TNS** as a load balancer" → "the use of **DNS** as a load balancer".
- "to **and from**" → "to **and fro**" (qua lại).
- "it's **anywhere** desirable" → "it's **in any case** desirable".
- "terribly overloaded **to** then DNS" → "terribly overloaded, **then** DNS".
