# Load Balancer: chức năng cơ bản

Trước giờ load balancing **được nhắc đến rải rác nhưng chưa bàn kỹ**. Bài này giải thích **load balancer làm gì**.

---

## 1. Vấn đề: một component có nhiều instance

- Mỗi component có thể có **nhiều instance**:
  - **Web application**: nhiều instance
  - **Gateway service**: nhiều instance
  - **Catalog service**: nhiều instance
- **Ví dụ**: Gateway service cần gọi Catalog service, và Catalog có **100 instance**.
  - ❓ Gọi **instance nào**?
  - Gateway có phải **biết IP của cả 100 instance** không?
  - Số instance **thay đổi liên tục**: lúc **90**, lúc **150**.
- 👉 **Ngay cả việc duy trì danh sách IP cũng khó**, và **client không phải nơi tốt nhất** để giữ một danh sách **lớn và thay đổi liên tục** như vậy.

👉 Trách nhiệm này được **giao cho load balancer**.

---

## 2. Load Balancer làm gì?

### a. Phân phối request (distribution of requests)

- Load balancer **đặt trước Catalog service**.
- Nó **định tuyến request tới đúng instance** Catalog, dựa trên **tải** hoặc **một chiến lược** bất kỳ:
  - **Round robin** (lần lượt xoay vòng)
  - **Random** (ngẫu nhiên)
  - … **chiến lược có thể cấu hình**
- Load balancer **gánh hộ việc phân phối request**.

### b. Cung cấp một IP duy nhất (single IP address) cho component

- Vì load balancer lo việc phân phối, client **không cần nhiều IP** nữa.
- Gateway **không cần biết 100 instance** của Catalog.
- Gateway **chỉ kết nối tới load balancer**, vốn **có một IP duy nhất**, và **load balancer route request** tới Catalog service.
- 👉 **Rất tiện cho client.**

```
                                         ┌─► Catalog #1
   Gateway ──► [ LB Catalog (1 IP) ] ────┼─► Catalog #2
                                         ├─► ...
                                         └─► Catalog #100
               round robin / random / least load...
```

### Cấu hình

- Trên các Gateway service có **cấu hình** cho biết: *"đây là load balancer của Catalog service"*.
- Việc này **sẽ được đơn giản hóa bằng discovery service** (bài sau). Tạm thời **giả định có sẵn cấu hình**.

---

## 3. Kiến trúc: đặt load balancer trước mỗi component

```
                    PUBLIC IP
   Internet ──► [ LB ngoài cùng ] ──► Web App × N
                (tải lớn nhất)            │
                                          ▼
                                    [ LB Gateway ] ──► Gateway × N
                                                          │
                       ┌──────────────────┬───────────────┼────────────────┐
                       ▼                  ▼               ▼                ▼
                 [ LB Catalog ]     [ LB Order ]    [ LB User ]     [ LB Inventory ]
                       │                  │               │                │
                 Catalog × N         Order × N       User × N        Inventory × N
```

### Các load balancer khác nhau ra sao?

| Load balancer | Đặc điểm |
|---|---|
| **LB ngoài cùng (outermost)** | Có **public IP**. **Chịu tải lớn nhất** |
| **LB phía sau** (gateway…) | Có thể **cũng chịu khá nhiều tải** |
| **LB của các service nội bộ** | **Không chịu nhiều tải bằng** |

❓ **Vậy sao vẫn cần các LB nội bộ?**
- Vì chúng **cung cấp một IP duy nhất** cho mỗi component.
- 👉 Việc **quản trị (administer) các service instance phía sau** trở nên **dễ dàng**.

### Khi nào kiến trúc này hợp lý?

- Với **microservices** có **rất, rất nhiều instance cho mỗi service**, kiến trúc **đặt LB trước mỗi service** là **hợp lý** và **làm được**.
- **Không có gì sai** với kiến trúc này. Nó chỉ là **một cách làm**.
- **Có một chiến lược khác** nếu **không muốn đặt LB trước mỗi service** (bài sau).

### Kubernetes

- Nếu chạy hệ thống trên **Kubernetes**, **Kubernetes làm đúng như vậy**.

> 📝 **Bổ sung, ngoài bài giảng:** trong Kubernetes, mỗi **Service** (kiểu `ClusterIP`) có **một IP ảo cố định** và **DNS name**, và nó **cân bằng tải tới các Pod** phía sau thông qua `kube-proxy`. Đó chính là mô hình "mỗi service có một LB, một IP" trong bài.

---

## 4. Tóm lại

> 💡 **Ý chính:**
> - Load balancer có **hai chức năng chính**:
>   1. **Phân phối request** tới các instance theo chiến lược (round robin, random, theo tải…).
>   2. **Cung cấp một IP duy nhất** cho một component có nhiều instance, để client **không phải giữ danh sách IP** lớn và thay đổi liên tục.
> - Có thể **đặt LB trước mỗi service**. LB ngoài cùng có **public IP** và chịu tải lớn nhất, còn LB nội bộ chủ yếu để **đơn giản hóa quản trị**. **Kubernetes** làm theo mô hình này.
> - Một **chiến lược thay thế** (không cần LB cho mỗi service) sẽ được bàn ở bài sau.

---

### Ghi chú sửa lỗi transcript
- "The other load **balances**" → "The other load **balancers**".
- "it takes that load **off job** of distribution" → "it takes **on the job** of distribution".
