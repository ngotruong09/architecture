# 27. Khôi phục Load Balancer (Load Balancer Recovery)

> Đã hiểu cơ chế stateful failover ở [bài 26](26-stateful-failover-mechanisms.md), giờ ta có thể thấy rất nhanh cách khôi phục một Load Balancer khi nó gặp sự cố. LB dùng cơ chế **Virtual IP (Floating IP)**.

---

## 1. Thiết lập High Availability cho Load Balancer

Cấu hình redundancy này đã học ở [bài 15: Redundancy cho Load Balancer](15-redundancy-load-balancers.md):

```
                 Client
                    │  gọi Floating IP (VIP) 10.0.0.100
                    ▼
   ┌─────────────────────────┐  heartbeat  ┌─────────────────────────┐
   │   LB #1 – ACTIVE        │◄───────────►│   LB #2 – STANDBY       │
   │   (Primary)             │             │   (sẵn sàng, không      │
   │   + Floating IP         │             │    nhận tải)            │
   └───────────┬─────────────┘             └───────────┬─────────────┘
               │ route                                  ┆ (có khả năng route
     ┌─────────┼─────────┐                              ┆  nhưng chưa làm)
     ▼         ▼         ▼                              ┆
 ┌───────┐ ┌───────┐ ┌───────┐ ◄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┘
 │ App 1 │ │ App 2 │ │ App 3 │
 └───────┘ └───────┘ └───────┘
```

| Đặc điểm | Mô tả |
|----------|-------|
| Số instance | **2 Load Balancer** |
| Khả năng | **Cả hai** đều có thể route request tới các instance phía dưới (downstream) |
| Ai phục vụ tải? | **Chỉ một**, là LB đang **giữ Floating IP** (Active/Primary) |
| Giám sát | Hai LB **giám sát lẫn nhau bằng heartbeat** |

> "Active" và "Primary" ở đây là **cùng một nghĩa**. Giảng viên dùng thay thế cho nhau.

---

## 2. Quy trình khôi phục khi LB Active sập

```
  BƯỚC 1: LB Active sập           BƯỚC 2: Standby phát hiện       BƯỚC 3: Chuyển VIP
  ┌──────────┐  ┌──────────┐       ┌──────────┐ ✗✗✗ ┌──────────┐    ┌──────────┐  ┌──────────────┐
  │ LB1  ✗   │  │ LB2      │       │ LB1  ✗   │     │ LB2      │    │ LB1  ✗   │  │ LB2 = ACTIVE │
  │ +VIP     │  │ standby  │  ──►  │ +VIP     │     │ mất HB!  │ ─► │          │  │ + VIP        │
  └──────────┘  └──────────┘       └──────────┘     └──────────┘    └──────────┘  └──────────────┘
```

1. **LB Active (Primary) sập.**
2. LB Standby **không nhận được heartbeat** nên biết LB Active đã chết.
3. Standby **khởi động giao thức khôi phục (recovery protocol)** và bắt đầu **chuyển Floating IP**.
4. Floating IP được **gán cho LB Standby cũ**.
5. LB Standby cũ trở thành **Active/Primary mới**.
6. Client vẫn gọi **đúng VIP cũ**, nên request tự động đi tới LB mới.

✅ Kết quả: Load Balancer được **khôi phục sau sự cố**, tức là ta đạt được **High Availability** cho tầng Load Balancer.

---

## 3. Vì sao LB recovery "đơn giản" hơn DB recovery?

| Load Balancer | Database |
|---------------|----------|
| State **ít** và chủ yếu là **cấu hình** (backend pool, rule). Hai LB có thể dùng chung cấu hình giống hệt nhau. | State là **dữ liệu**, thay đổi liên tục và phải **replicate** |
| Chuyển VIP là xong | Còn phải lo **mất dữ liệu** (async replication), **đồng bộ**, **split-brain** khi ghi |

> Đây là suy luận bổ sung, giải thích vì sao giảng viên nói "we can very quickly see" với LB.

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Công cụ phổ biến:** **Keepalived** (giao thức **VRRP**) chạy cùng **HAProxy** hoặc **Nginx**. Mỗi node có một `priority`. Node có priority cao nhất sẽ giữ VIP.
>   ```
>   vrrp_instance VI_1 {
>       state MASTER            # node kia: BACKUP
>       interface eth0
>       virtual_router_id 51
>       priority 101            # node kia: 100
>       advert_int 1            # gửi heartbeat (advertisement) mỗi 1 giây
>       virtual_ipaddress { 10.0.0.100 }
>   }
>   ```
> - **Preempt vs nopreempt:** khi LB cũ sống lại, nó có **giành lại VIP** không? Preempt thì có (gây thêm một lần gián đoạn). Nopreempt thì để LB mới tiếp tục giữ VIP. Thường chọn nopreempt cho ổn định.
> - **Kết nối đang dở dang:** các TCP connection đang đi qua LB cũ thường **bị đứt**, và client phải retry. Muốn giữ chúng thì cần đồng bộ bảng connection (ví dụ `conntrackd`), nhưng ít khi dùng.
> - **Trên cloud:** các LB managed (AWS ELB/ALB/NLB, Azure Load Balancer, GCP LB) đã **tự lo HA** phía sau một DNS name hoặc anycast IP, nên ta không phải tự dựng cặp Active/Standby.

---

## 💡 Ý chính

> - LB HA = **2 LB**. Cả hai đều có thể route, nhưng chỉ **LB giữ Floating IP** mới phục vụ tải.
> - Hai LB **giám sát nhau bằng heartbeat**.
> - Active sập thì Standby chạy **recovery protocol**, **chiếm Floating IP** và trở thành **Active mới**.
> - Client không phải thay đổi gì, LB đạt **High Availability**.
> - Đây chính là ứng dụng trực tiếp của **Virtual IP-based failover** ([bài 26](26-stateful-failover-mechanisms.md)).

---

### Ghi chú sửa lỗi transcript

Transcript bài này **không có lỗi nhận dạng đáng kể**. Chỉ có hai điểm nhỏ:
- "Both of them are **capable to route** requests": đúng ngữ pháp là "capable **of routing**". Không ảnh hưởng nghĩa.
- Giảng viên dùng lẫn "**primary / active**" và "**standby / old standby**". "Primary" và "Active" là một.
