# Các cách kiểm tra sức khỏe (Health Check) hệ thống

- Một service có **nhiều instance**.
- Muốn biết:
  - Các instance **có khỏe (healthy) không**?
  - **Instance nào khỏe**, **instance nào không khỏe** và **cần thay thế (replacement)**?

👉 Có **hai cách**.

---

## 1. External Monitoring Service (giám sát từ bên ngoài)

- Có **một monitoring service bên ngoài**.
- Cấu hình nó **gửi ping request định kỳ (periodically)** tới **tất cả service instance**.
- Dựa vào **response nhận được**, nó **xác định instance nào khỏe, instance nào không**.

```
                          ping ──► Service Instance #1 ──► ✔ response (healthy)
   ┌──────────────────┐   ping ──► Service Instance #2 ──► ✔ response (healthy)
   │ EXTERNAL         │   ping ──► Service Instance #3 ──► ✘ không response (unhealthy)
   │ MONITORING SVC   │
   └──────────────────┘   ⇒ #3 cần được thay thế
```

---

## 2. Internal Cluster Monitoring (tự giám sát lẫn nhau, dựa trên heartbeat)

- Các service node **tạo thành một cluster** và **tự giám sát lẫn nhau (self-monitor)**.
- **Thường dùng cho**: **databases** và **load balancers**.

### Cách hoạt động

- **Mỗi node trao đổi heartbeat** với **các node khác** trong cluster.
- **Heartbeat** về cơ bản là thông điệp *"Tôi còn sống"*.
- **Ví dụ**: **Node 1** **định kỳ gửi heartbeat** tới **Node 2** và **Node 3**.
- Nếu **Node 3 không nhận được heartbeat** từ Node 1, Node 3 **biết** Node 1 **không khỏe** hoặc **đã sập**.
- 👉 Các node **tự quyết định cần làm gì** khi một node **không khỏe hoặc không sẵn sàng**.

```
            ┌────────── heartbeat ──────────┐
            ▼                               │
        ┌────────┐  heartbeat   ┌────────┐  │
        │ Node 1 │ ◄──────────► │ Node 2 │  │
        └────────┘              └────────┘  │
            ▲  ╲                    ▲       │
            │   ╲ heartbeat         │       │
            │    ╲                  │       │
            │     ▼                 │       │
            │   ┌────────┐ ◄────────┘       │
            └── │ Node 3 │ ─────────────────┘
                └────────┘
   Node 3 không nhận được heartbeat từ Node 1 ⇒ "Node 1 đã sập" ⇒ cluster xử lý
```

- Kiểu giám sát này gọi là **internal cluster monitoring**, và nó **dựa trên heartbeat (heartbeat-based)**.

---

## 3. So sánh

| | **External Monitoring** | **Internal Cluster Monitoring** |
|---|---|---|
| **Ai giám sát** | **Một service bên ngoài** | **Các node giám sát lẫn nhau** |
| **Cơ chế** | **Ping** định kỳ, xem response | **Heartbeat** giữa các node |
| **Chiều** | Monitor **chủ động hỏi** (pull) | Node **chủ động báo** (push) |
| **Thường dùng cho** | Service instance (stateless app) | **Database**, **load balancer** |

> 🔗 Liên hệ [Scalability bài 25](../scalability/25-discovery-service-client-side-lb.md): **Discovery service** cũng nhận **heartbeat** từ các instance để biết instance nào còn sống.

> 💡 **Ý chính:** Có **hai cách health check**:
> 1. **External monitoring**: một service bên ngoài **ping định kỳ** các instance và đánh giá theo response.
> 2. **Internal cluster monitoring**: các node trong cluster **trao đổi heartbeat** ("tôi còn sống"). Mất heartbeat nghĩa là node đó **đã sập**. Cách này **thường dùng cho database và load balancer**.
>
> Hai bài tiếp theo sẽ đi vào chi tiết từng cách.
