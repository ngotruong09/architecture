# Internal Cluster Monitoring (Giám sát nội bộ cluster bằng Heartbeat)

---

## 1. Ý tưởng

- **Không cần** monitoring service **bên ngoài**.
- **Các instance của cùng một thành phần tự giám sát lẫn nhau.**
- **Ví dụ áp dụng điển hình**: **load balancer**.
  - **Primary LB** **gửi heartbeat đều đặn** tới **Secondary LB**.
  - **Secondary LB** cũng **gửi heartbeat** tới **Primary LB**.
- **Heartbeat** chỉ là **message báo cho bên nhận** rằng **người gửi (sender) còn sống**.

```
   ┌──────────────┐   heartbeat ("tôi còn sống")   ┌────────────────┐
   │ PRIMARY LB   │ ─────────────────────────────► │ SECONDARY LB   │
   │              │ ◄───────────────────────────── │                │
   └──────────────┘   heartbeat ("tôi còn sống")   └────────────────┘
```

---

## 2. Khác gì External Monitoring? Đảo chiều quan hệ

### External monitoring

- **Monitor gửi message tới service instance**, rồi **xem response** để biết instance còn sống không.
- **Service instance không hề biết mình đang bị giám sát.**
- Nếu **monitor sập**, service instance **hoàn toàn không biết** mình **không còn được giám sát**.
- Lúc đó **service instance sập** thì **không ai biết**.

### Heartbeat (internal cluster)

- **Đảo ngược quan hệ**: **service instance gửi message tới monitor** (hoặc tới node khác).
- Nếu **không gửi được** heartbeat (bên kia sập), service instance **biết** rằng **không còn ai giám sát nó**, hay nói cách khác là **bên kia đã sập**.
- 👉 **Cải tiến**: thành phần **được giám sát** **có nhận thức (awareness)** về việc **mình không còn được giám sát**.

| | **External Monitoring** | **Heartbeat (Internal Cluster)** |
|---|---|---|
| **Chiều message** | **Monitor → Instance** | **Instance → Monitor / node khác** (đảo chiều) |
| **Instance biết mình bị giám sát?** | ❌ Không | ✅ Có |
| **Monitor sập thì sao** | Instance **không biết**. Instance sập sau đó cũng **không ai biết** | Instance **biết ngay** (không gửi được heartbeat) |
| **Cần monitor bên ngoài?** | ✅ Cần | ❌ **Không cần** |

❓ Câu hỏi còn lại: **khi phát hiện node khác sập thì làm gì?**

---

## 3. Hành động khi phát hiện node sập

### Ví dụ 1: Cluster dữ liệu phân vùng (partitioned database)

- Cluster có **Node 1, Node 2, Node 3**.
- **Node 2 và Node 3** phát hiện **không gửi được heartbeat** tới **Node 1**, tức là Node 1 **có thể đã sập**.
- Node 2 và Node 3 **giao tiếp với nhau** và **cùng đồng ý (agree)** rằng **Node 1 thực sự đã sập**.
- Đồng ý xong, chúng **quyết định phục vụ dữ liệu** mà **trước đây Node 1 phục vụ**:
  - Node 1 **đã tạo replica** dữ liệu của nó trên **Node 2 và Node 3**. Đó là các **secondary replica** của những partition đó.
  - Giờ Node 2 và Node 3 **chuyển sang active** và **bắt đầu phục vụ dữ liệu đó**.

```
   ┌────────┐   ✘ heartbeat   ┌────────┐
   │ Node 1 │ ◄──── ✘ ─────── │ Node 2 │ ─┐
   │ (P: A) │                 │ (S: A) │  │ "Node 1 sập thật?" ⇒ ĐỒNG Ý
   └────────┘ ◄──── ✘ ─────── └────────┘  │
       💥                     ┌────────┐  │
                              │ Node 3 │ ─┘
                              │ (S: A) │
                              └────────┘
   ⇒ Replica của partition A trên Node 2/3 chuyển sang ACTIVE, phục vụ dữ liệu của Node 1
```

👉 Nhờ heartbeat, **các node khác phát hiện** một node sập và **xử lý**.

### Ví dụ 2: Load Balancer (Primary / Secondary)

1. **Primary không gửi được heartbeat** tới **Secondary**, nên Secondary **biết primary đã sập**.
2. Secondary **chắc chắn** primary đã sập thì **khởi động recovery protocol**:
   - **Virtual IP (VIP)** trước đây **gắn với primary**,
   - Secondary **khởi động giao thức chuyển VIP sang chính nó**.
3. Chuyển VIP xong, **Secondary đảm nhận vai trò Primary**, tức là **trở thành primary**.
4. Sau đó **primary cũ sống lại** thì **trở thành secondary**.

```
   TRƯỚC:   Clients ──► VIP 10.0.0.100 ──► [PRIMARY LB]      [SECONDARY LB]
                                               💥 sập  ── ✘ heartbeat ──►
   SAU:     Clients ──► VIP 10.0.0.100 ──────────────────► [SECONDARY ⇒ PRIMARY mới]
                         (VIP được chuyển sang)
   Primary cũ sống lại ⇒ trở thành SECONDARY
```

> 🔗 Bổ sung cho [bài 15](15-redundancy-load-balancers.md): đây chính là cơ chế **VIP + heartbeat** (ví dụ **VRRP / keepalived**).

👉 **Không dùng monitoring service bên ngoài**: hai instance **gửi heartbeat cho nhau**, và **hành động ngay khi không nhận được heartbeat**.

---

## 4. Nhược điểm: phức tạp về kỹ thuật

- **Khó thực hiện về mặt kỹ thuật (technically complicated).**
- **Không làm cho mọi thành phần.**
- **Chỉ dùng ở những chỗ đặc biệt**, nơi **không có lựa chọn khác**:
  - **Load balancer**
  - **Partitioned database**
- **Ở đâu có lựa chọn**, thì **vì sự đơn giản**, **ưu tiên external monitoring service**.

| Thành phần | Cách giám sát |
|---|---|
| **Stateless service instance** | **External monitoring** (đơn giản) |
| **Load balancer**, **partitioned database** | **Internal cluster monitoring** (heartbeat, phức tạp, nhưng không có lựa chọn khác) |

> 📝 **Bổ sung, ngoài bài giảng:** bước **"các node cùng đồng ý node X đã sập"** chính là bài toán **đồng thuận (consensus)**, thường dùng **quorum** (đa số đồng ý). Nó giúp tránh **split-brain**: mạng bị chia cắt khiến hai nhóm node **đều tưởng nhóm kia chết** và **cùng nhận vai trò primary**. Các thuật toán phổ biến là **Raft** và **Paxos**, với công cụ như **ZooKeeper** và **etcd**.

---

## 5. Áp dụng ngược lại: làm Monitoring Service highly available

- Quay lại câu hỏi ở [bài 21](21-external-monitoring-service.md): **monitoring service sập thì ai báo?**
- **Ý tưởng từ bài này**: tạo **một cluster cho monitoring service**:
  - Monitoring service **không phải single instance**, mà **có nhiều node trong cluster**.
  - Các node **giám sát lẫn nhau** bằng heartbeat.
  - **Một node sập** thì **các node còn lại** **khởi động recovery** cho node đó.
- 👉 **Monitoring service tự nó trở thành high availability service.**
- 👉 Từ đó nó **giám sát các service khác một cách tin cậy**.

```
   ┌────────── MONITORING SERVICE CLUSTER (HA) ──────────┐
   │   Mon #1 ◄──heartbeat──► Mon #2 ◄──heartbeat──► Mon #3 │
   └─────────────────────────────┬────────────────────────┘
                                 │ external monitoring (ping)
                                 ▼
                    Service instances (stateless)
```

---

## 6. Tóm lại

> 💡 **Ý chính:**
> - **Internal cluster monitoring**: các instance của **cùng một thành phần** **gửi heartbeat cho nhau**, và **không cần monitor bên ngoài**.
> - **Khác external monitoring** ở chỗ **đảo chiều message**: instance **gửi** heartbeat, nên **biết ngay** khi bên kia sập (external thì instance **không biết** monitor đã chết).
> - Khi phát hiện node sập:
>   - **Partitioned DB**: các node còn lại **đồng ý** node X sập, rồi **replica chuyển sang active**.
>   - **Load balancer**: secondary **chuyển Virtual IP sang mình** và **trở thành primary**. Primary cũ sống lại thì thành secondary.
> - **Nhược điểm**: **phức tạp**, nên **chỉ dùng cho LB và partitioned DB**. Nơi khác thì **ưu tiên external monitoring** vì đơn giản.
> - **Ứng dụng**: chạy **monitoring service thành cluster tự giám sát** để nó **highly available**, giải quyết bài toán "ai giám sát người giám sát".

---

### Ghi chú sửa lỗi transcript
- "indicate to the recipient that the **center** of the message is alive" → "that the **sender** of the message is alive".
- "the **note** number one is indeed down" → "the **node** number one…".
- "monitoring service is not a single **instant** service" → "a single **instance** service".
