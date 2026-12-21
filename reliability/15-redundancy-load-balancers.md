# Redundancy cho Load Balancer

---

## 1. Từ application component sang infrastructure component

- Đã bàn cách tạo redundancy cho **application component**:
  - **Stateless**: replication vượt trên nhu cầu scale ([bài 13](13-redundancy-stateless-components.md)).
  - **Stateful**: replication có đồng bộ dữ liệu ([bài 14](14-redundancy-stateful-components.md)).
- Giờ chuyển sang **infrastructure component** (thành phần hạ tầng).
  - **Bài này**: một thành phần hạ tầng là **load balancer**.
  - **Bài sau**: các thành phần hạ tầng khác.

---

## 2. Load balancer có thể là Single Point of Failure

- **Không có redundancy** thì load balancer **rất dễ trở thành SPOF**.
- **Ví dụ**: **LB phục vụ external client** (nằm ngoài cùng) **sập**, thì **không request nào từ bên ngoài vào được hệ thống**.
- 👉 **Rất quan trọng** phải cung cấp redundancy cho load balancer.

```
   External Clients ──► [ LB ] ✘ SẬP ──► (không gì đi qua được)
                         ⇒ TOÀN BỘ hệ thống không truy cập được
```

> 🔗 Khớp với [bài 01](01-failures-in-large-scale-systems.md): load balancer duy nhất sập thì **sập toàn bộ hệ thống** (complete unavailability).

---

## 3. Cách làm: Primary + Secondary Load Balancer

- Ngoài **primary load balancer**, cung cấp thêm **secondary load balancer**.
- **Primary sập** thì **secondary tiếp quản**.

```
                       ┌──────────────────┐
   External Clients ──►│  PRIMARY LB      │──► Web App instances
                       └──────────────────┘
                              ✘ sập
                       ┌──────────────────┐
                       │  SECONDARY LB    │──► Web App instances   (tiếp quản)
                       └──────────────────┘
```

- **Quy trình khôi phục (recovery)**, tức là **secondary tiếp quản như thế nào**, sẽ được bàn ở **phần Recovery**.

> 📝 **Bổ sung, ngoài bài giảng:** cách phổ biến là dùng **Virtual IP (VIP)** dùng chung giữa hai LB, với giao thức **VRRP** (ví dụ **keepalived**). Primary giữ VIP, và khi primary chết thì secondary **nhận VIP**, nên client không cần đổi địa chỉ. Trên cloud, LB managed (AWS ELB/ALB, GCP LB) **đã tích hợp sẵn redundancy** qua nhiều zone.

---

## 4. Tóm lại

> 💡 **Ý chính:**
> - **Load balancer** là thành phần hạ tầng **rất dễ thành SPOF**. LB ngoài cùng sập thì **không request nào vào được hệ thống**.
> - Giải pháp: có **primary + secondary load balancer**. Primary sập thì **secondary tiếp quản**.
> - Chi tiết **quy trình chuyển đổi** sẽ học ở **phần Recovery**.
