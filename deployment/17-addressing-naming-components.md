# Bài 17: Những gì còn thiếu: ② Addressing & Naming (địa chỉ và tên của các thành phần)

> Khả năng **tiếp theo** cần có từ deployment, sau [① Lifecycle Management](16-container-lifecycle-management.md): **địa chỉ (addressing)** và **tên (naming)** cho **các thành phần** và **từng instance** của chúng.

---

## 1. Ai cũng cần **địa chỉ IP**

```
                Client ngoài
                     │ (qua DNS) → cần IP của Web App
                     ▼
              ┌─────────────┐
              │ Web App     │  instance 1: 10.0.1.11
              │ instances   │  instance 2: 10.0.1.12
              └──────┬──────┘
                     │ gọi service → cần IP (của LB đại diện cho service)
                     ▼
              ┌─────────────┐
              │ Load Balancer│ ── cũng cần biết IP của TỪNG instance ──┐
              └──────┬──────┘                                          │
                     ▼                                                 ▼
              ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
              │ Order Svc #1│  │ Order Svc #2│  │ Order Svc #3│
              │ 10.0.2.21   │  │ 10.0.2.22   │  │ 10.0.2.23   │
              └─────────────┘  └─────────────┘  └─────────────┘
```

| Ai cần biết IP | Của ai | Ghi chú |
|---|---|---|
| **Client** | **Web application** instance | Tất nhiên client đi **qua DNS**, nhưng **rốt cuộc** vẫn cần **một IP** để thông báo cho client |
| **Web application** | **Service** instances | Tất nhiên cuộc gọi đi **qua load balancer**, nhưng **rốt cuộc** vẫn cần IP: IP của **LB đại diện cho service**, hoặc (đơn giản hóa) IP của service |
| **Load balancer** | **Từng service instance** | Trong mọi trường hợp, LB phải **biết IP của từng instance** |

> **Tóm lại:** **mỗi instance** của **mỗi thành phần ứng dụng** đang chạy đều phải **được nhận diện bằng địa chỉ IP**. Ta cần biết **IP mà instance đó đang chạy**.

---

## 2. Tốt hơn nữa: gọi nhau bằng **tên**

Sẽ **dễ hơn nhiều** nếu ta **gọi các instance bằng tên**:

```
   ❌ Code phụ thuộc IP                           ✅ Code dùng TÊN
   http://10.0.2.21:8080/orders                   http://order-service:8080/orders
         │                                               │
         │ IP thay đổi (instance mới, máy mới)           │  DNS nội bộ resolve
         ▼                                               ▼
       HỎNG 💥                                    order-service → 10.0.2.xx (IP hiện tại) ✅
```

- Tên giúp **tách (abstract) địa chỉ IP khỏi code** của dự án.
- **IP có thể thay đổi**, còn **tên** thường **giữ nguyên**.

---

## 3. Yêu cầu đối với framework / deployment

| # | Yêu cầu | Mức độ |
|---|---|---|
| ① | **Cơ chế cấp địa chỉ IP** cho từng instance | Bắt buộc |
| ② | **Gán tên** cho từng thành phần ứng dụng | Tốt hơn nhiều |
| ③ | **DNS nội bộ** để **resolve tên ra IP** khi cần | Tốt hơn nhiều |

> Framework hoặc deployment lý tưởng sẽ: **trước hết gán tên**, rồi khi cần thì **resolve tên ra địa chỉ IP** bằng **một DNS nội bộ**.

---

> **📝 Bổ sung, ngoài bài giảng: liên hệ với bài cũ và cách Kubernetes giải quyết**
>
> - Đây chính là bài toán **service discovery** đã học ở [scalability/25](../scalability/25-discovery-service-client-side-lb.md) và [26](../scalability/26-discovering-load-balancers.md) (discovery service, client-side LB, DNS). Trong thế giới container, nó **gay gắt hơn**: container **được tạo và hủy liên tục** (scale, restart, deploy bản mới), **mỗi lần một IP mới**.
> - **Kubernetes giải quyết ngay trong nền tảng:**
>
> | Nhu cầu | Cơ chế Kubernetes |
> |---|---|
> | IP cho mỗi instance | **Mỗi Pod có một IP riêng** (do plugin mạng **CNI** cấp). IP này **tạm thời**: Pod mới thì IP mới |
> | Tên ổn định + LB nội bộ | **Service**: một **tên** và một **IP ảo ổn định (ClusterIP)** đại diện cho **nhóm Pod**, tự cân bằng tải tới các Pod phía sau |
> | DNS nội bộ | **CoreDNS**: tự tạo bản ghi `order-service.shop.svc.cluster.local`. Trong cùng namespace chỉ cần gọi `order-service` |
> | LB biết IP từng instance | **EndpointSlice**: Kubernetes **tự cập nhật** danh sách IP các Pod **đang sẵn sàng** (readiness probe đạt) |
> | Tên riêng cho **từng** instance (DB, Kafka…) | **StatefulSet** + **headless Service**: `db-0.db`, `db-1.db`… tên **ổn định** dù Pod được tạo lại |
>
> ```yaml
> apiVersion: v1
> kind: Service
> metadata:
>   name: order-service          # ← TÊN mà các thành phần khác dùng
> spec:
>   selector:
>     app: order                 # ← chọn mọi Pod có nhãn app=order
>   ports:
>     - port: 8080
> ```
>
> - **Lưu ý về DNS caching:** client hoặc JVM **cache kết quả DNS quá lâu** sẽ tiếp tục gọi **IP cũ** ([reliability/26](../reliability/26-stateful-failover-mechanisms.md)). Kubernetes Service tránh vấn đề này vì **ClusterIP không đổi**, còn việc đổi IP Pod được xử lý **bên dưới** (kube-proxy / eBPF).

---

## 💡 Ý chính

> - Mỗi **instance** của mỗi **thành phần ứng dụng** phải có **địa chỉ IP**:
>   - **client** cần IP của web app (qua DNS);
>   - **web app** cần IP của service (hoặc của LB đại diện);
>   - **LB** cần IP của **từng service instance**.
> - **Tốt hơn:** gọi nhau bằng **tên**, để **tách IP khỏi code**. **IP thay đổi, tên giữ nguyên.**
> - Framework/deployment lý tưởng phải:
>   1. **cấp IP**;
>   2. **gán tên** cho từng thành phần;
>   3. có **DNS nội bộ** để **resolve tên ra IP**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "The next capability that we are **looking from** our deployment" | that we are **looking for in** our deployment | Sai giới từ |
| "it makes our job **much more easier**" | it makes our job **much easier** | Thừa "more" |
| "it abstracts away the IP address from **a project** code" | from **our project** code | Nghe nhầm |
| "So **net, net**, what we are talking about" | So, **in short (net-net)**, what we are talking about | Thành ngữ: *net-net* = tóm lại |
| "a DNS which can resolve the names of each **application**" | …names of each **application component** | Thiếu từ |
