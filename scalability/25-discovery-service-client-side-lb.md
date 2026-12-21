# Discovery Service và Embedded (Client-side) Load Balancer

Bài này bàn **hai việc**:
1. **Discovery service** (dịch vụ khám phá)
2. **Load balancing**, tiếp nối bài trước, theo **một cách khác**: **load balancer nhúng trong client**

---

## 1. Kiến trúc mới: bỏ load balancer trước mỗi service

### Bài trước

- Có **load balancer đứng trước mỗi service** (Catalog, Order, User, Inventory…).

### Bài này

- **Bỏ hết các load balancer** trước các service nội bộ.
- Thay bằng **load balancer nhúng bên trong Gateway service (embedded load balancer)**.
- **Phần còn lại giữ nguyên**:
  - **LB trước Web application**: vẫn còn.
  - **LB trước Gateway service**: vẫn còn.

### Hai thành phần mới

| Thành phần | Vai trò |
|---|---|
| **Discovery service** | Biết **có những service nào**, **instance nào**, **IP gì**, **instance nào còn khỏe** |
| **Embedded load balancer** | **Đoạn code hoặc thư viện (library)** nằm **trong Gateway service**. Gateway dùng nó mỗi khi gọi backend service |

```
                                  ┌──────────────────────┐
   Internet ──► [LB] ──► Web App ──► [LB] ──► │ Gateway Service       │
                                  │  ┌────────────────┐  │
                                  │  │ Embedded LB    │  │ ◄── (2) query danh sách
                                  │  │ (library)      │  │      instance còn sống
                                  │  └───────┬────────┘  │            │
                                  └──────────┼───────────┘   ┌────────┴─────────┐
                                             │ (3) gọi thẳng │ DISCOVERY SERVICE│
                                             ▼  instance đã  └────────▲─────────┘
                                   Order #1  Order #2 ... chọn       │ (1) register
                                   Catalog #1 Catalog #2 ...  ───────┘   + heartbeat
                                   User #1 ...  Inventory #1 ...
```

---

## 2. Discovery Service là gì?

### Vấn đề

Khi có **rất nhiều service**, và **mỗi service có rất nhiều instance**, rất khó theo dõi:
1. **Có những service nào** đang chạy?
2. **Có những instance nào**?
3. **Instance nào còn khỏe (healthy)**?

👉 **Discovery service** là cách **rất tiện** để biết tất cả những điều đó.

### Cách hoạt động

#### a. Đăng ký (Registration)

- Khi **Order service instance 1** khởi động, nó **đăng ký với Discovery service**: *"Tôi đã khởi động."*
- Khi **Order service instance 2** khởi động, nó cũng đăng ký:
  - *"Tôi phục vụ **Order service**."*
  - *"Tôi đã khởi động. Tôi là **instance 2**. Đây là **ID** và **IP address** của tôi."*
- **Mọi instance** của **mọi service** (Catalog, User…) đều làm như vậy.
- 👉 Discovery service **biết mọi instance** trong hệ thống.

#### b. Heartbeat (nhịp tim)

- Các instance **thường xuyên gửi heartbeat** tới Discovery service: *"Tôi vẫn còn sống."*
- 👉 Discovery service **biết instance nào còn khỏe**.

### Discovery service biết hai điều

1. **Có những service nào**, **những instance nào** đang có, kèm **IP address**.
2. **Instance nào còn sống (healthy)**.

👉 Đây là **thông tin rất có giá trị**.

---

## 3. Dùng thông tin từ Discovery Service: Embedded Load Balancer

### Bài toán

- Gateway service phải **gọi hoặc route rất nhiều request** tới các backend service: **Order, Catalog, User, Inventory** (các microservice).
- ❓ Order service **đang chạy ở IP nào**?

### Cách giải quyết

1. Gateway **hỏi Discovery service**: *"Những instance nào đang phục vụ Order service?"*
2. Nếu có **100 instance**, Discovery service **trả về danh sách 100 instance** đó.
3. Gateway giờ **biết IP của mọi instance còn sống** đang phục vụ Order service.
4. **Embedded load balancer** của Gateway **áp dụng một chiến lược** (cấu hình được) để **chọn một instance** trong 100 instance.
5. Gateway **gọi thẳng instance đã chọn**.

👉 **Load balancing được thực hiện bằng LB nhúng trong client**, và LB này **lấy cấu hình từ Discovery service**.

### Áp dụng cho giao tiếp giữa các microservice

- Ví dụ **Order service cần gọi Catalog service**:
  1. **Hỏi Discovery service** để lấy danh sách instance của Catalog.
  2. Chọn instance để gọi:
     - **Không cần LB phức tạp**: có thể **chọn ngẫu nhiên (random)** một instance.
     - Muốn **cân bằng tải tốt hơn** thì **nhúng thêm code load balancing**.
  3. Gọi Catalog service.
- 👉 Đây là cách **giao tiếp nội bộ giữa các microservice** hoạt động.

> Đây là **một phương án thay thế cho load balancer truyền thống**: **embedded LB + Discovery service**.

---

## 4. Discovery Service cũng hữu ích cho LB truyền thống

- Discovery service **không chỉ phục vụ embedded LB**.
- **Load balancer truyền thống** (đặt trước service) **cũng có thể query Discovery service** để lấy **trạng thái mới nhất**:
  - **Có những service nào**.
  - **IP của các instance** đang có.
  - **Instance nào còn khỏe**.

---

## 5. So sánh hai cách Load Balancing

| Tiêu chí | **LB truyền thống trước mỗi service** (bài 24) | **Embedded LB + Discovery service** (bài này) |
|---|---|---|
| **Vị trí LB** | Thành phần riêng, đứng trước service | **Thư viện nhúng trong client** (Gateway, các service) |
| **Số hop** | Client → LB → instance | Client → **thẳng instance** (ít hop hơn) |
| **Biết instance từ đâu** | Cấu hình, hoặc query Discovery | **Query Discovery service** |
| **Hạ tầng** | Nhiều LB phải vận hành | Ít LB hơn, nhưng cần **Discovery service** |
| **Ví dụ** | **Kubernetes Service** | Netflix **Eureka** + **Ribbon** / Spring Cloud LoadBalancer, **Consul** *(bổ sung)* |

---

## 6. Khi nào cần Discovery Service?

- **Trong mọi hệ thống quy mô lớn**, thường **sẽ có Discovery service**, vì:
  - Có **rất nhiều service** và **rất nhiều instance** cho mỗi service.
  - **Quản lý từng service bằng file cấu hình** sẽ **cực kỳ khó**.
- **Nếu dùng Kubernetes** (hệ thống quản lý cluster) thì **có thể không cần** Discovery service riêng, vì Kubernetes **đã tích hợp sẵn** service discovery.
- **Nếu không dùng Kubernetes**, thì **cần Discovery service** để quản lý quy mô số lượng service.

---

## 7. Tóm lại

> 💡 **Ý chính:**
> - **Discovery service** là **"danh bạ sống"** của hệ thống: mỗi instance **đăng ký** (service, ID, IP) khi khởi động và **gửi heartbeat** định kỳ. Nhờ vậy Discovery service **biết mọi instance** và **instance nào còn khỏe**.
> - **Embedded (client-side) load balancer**: client (Gateway hoặc service khác) **hỏi Discovery service** để lấy danh sách instance, **tự chọn instance** theo chiến lược (hoặc random), rồi **gọi thẳng**. Đây là **phương án thay thế** cho việc đặt LB trước mỗi service.
> - LB truyền thống **cũng có thể dùng Discovery service** để cập nhật danh sách instance.
> - Hệ thống lớn **hầu như luôn cần Discovery service**, trừ khi dùng **Kubernetes** (đã có sẵn).

---

### Ghi chú sửa lỗi transcript
- "we had load **balances**" / "traditional load **balances**" → "load **balancers**".
- "let's first look at **what Discovery services**?" → "let's first look at **what a Discovery service is**".
- "when **or** instance two comes up" → "when **order** instance two comes up".
- "and **which a part** of its microservices" → "**which are part** of its microservices".
