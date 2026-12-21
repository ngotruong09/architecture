# Tổng kết Fault Detection

Củng cố nhanh kiến thức về **phát hiện lỗi**. Có **hai cách giám sát**:
1. **External monitoring service**: health check từ bên ngoài.
2. **Heartbeat**: các node trong cluster **tự giám sát lẫn nhau (self-monitor)**.

---

## 1. Heartbeat (self-monitoring cluster): dùng ở đâu?

| Thành phần | Ví dụ |
|---|---|
| **Load balancers** | Primary/Secondary LB trao đổi heartbeat, chuyển Virtual IP |
| **Content servers** | Một số content server dùng cơ chế này |
| **Databases** | **Oracle RAC** (Real Application Clusters) dùng heartbeat để **giám sát các RAC node**. **NoSQL databases** cũng dùng heartbeat |

### Với database

- Có thể dùng **heartbeat** có sẵn của DB, **hoặc** dùng **monitoring service do database vendor cung cấp**.
- **Tùy database đang dùng**:
  - **Oracle RAC**: **có heartbeat**.
  - **NoSQL**: **cũng dùng heartbeat**.
- 👉 **Cơ chế do chính database cung cấp**, và **ta không phải làm gì**.

> Đây là **những nơi** thiết lập **high availability dựa trên heartbeat**.

---

## 2. External Monitoring Service: dùng ở đâu?

- **Gần như mọi nơi còn lại**, tức là **các thành phần stateless** giám sát được từ bên ngoài, thì **dùng external monitoring service**.
- **Lợi ích thêm**: dùng **chính service đó** cho **yêu cầu scalability**:
  - **Không chỉ giám sát lỗi (fault)**,
  - mà **còn giám sát tải (load)**, để **scale hệ thống tương ứng** (auto scaling).

---

## 3. Bảng tổng hợp

| | **Heartbeat / Self-monitoring cluster** | **External Monitoring Service** |
|---|---|---|
| **Dùng cho** | **Load balancer**, **content server**, **database** (Oracle RAC, NoSQL) | **Thành phần stateless** (web app, services), tức là gần như mọi nơi còn lại |
| **Ai cung cấp** | Thường **có sẵn trong sản phẩm** (DB, LB vendor) | **Cloud có sẵn**, hoặc tool hay tự viết |
| **Độ phức tạp** | Cao, nhưng vendor đã lo | Đơn giản |
| **Phát hiện** | Node sập | Instance sập, **và cả tải** (CPU…) |
| **Hành động** | Cluster tự failover (chuyển VIP, promote replica) | **Alert** cho Recovery, **Event** cho Auto Scaling |

```
                        FAULT DETECTION
                              │
           ┌──────────────────┴───────────────────┐
           ▼                                      ▼
   HEARTBEAT (self-monitoring)            EXTERNAL MONITORING
   ├ Load balancers                       ├ Stateless web apps
   ├ Content servers                      ├ Stateless services
   └ Databases (Oracle RAC, NoSQL)        └ + giám sát LOAD ⇒ auto scaling
     (cơ chế có sẵn từ vendor)
```

> 💡 **Ý chính:**
> - **Heartbeat** dùng cho **LB, content server, database** (Oracle RAC, NoSQL), và **thường có sẵn từ vendor**, nên ta không phải làm gì.
> - **External monitoring** dùng cho **mọi thành phần stateless** còn lại. Nó còn **giám sát tải** để phục vụ **auto scaling**.

---

### Ghi chú sửa lỗi transcript
- "a cluster of **notes**" → "a cluster of **nodes**".
- "That's pretty much all of places where we have stateless components that we can monitor externally. We will use external monitoring service" → ý là "**Còn lại gần như mọi nơi** có thành phần stateless thì dùng external monitoring service".
