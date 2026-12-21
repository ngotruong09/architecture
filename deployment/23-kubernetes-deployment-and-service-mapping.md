# Bài 23: Ánh xạ ứng dụng vào Kubernetes: nhiều Pod + Service (load balancer)

> Đây là **phiên bản chi tiết hơn** của sơ đồ ở [bài 22](22-kubernetes-pods-and-network.md). Ở bài trước, **mỗi thành phần chỉ có một Pod**. Bài này có **nhiều Pod** cho mỗi thành phần, cộng thêm **Service** đóng vai trò **load balancer**.

---

## 1. Đổi tên: "RESTful service"

- Trong Kubernetes, các thành phần kiểu **load balancer** thấy trên sơ đồ **được gọi là "Service"**.
- Để **tránh trùng tên**, từ giờ thành phần nghiệp vụ "service" của ta được gọi là **RESTful service**.

| Từ | Nghĩa trong các bài tiếp theo |
|---|---|
| **RESTful service** | Thành phần ứng dụng của ta (business logic, API) |
| **Service** (Kubernetes) | **Load balancer** đứng trước các Pod. Giảng viên sẽ dùng **lẫn** hai từ *service* và *load balancer* |

---

## 2. Sơ đồ chi tiết

```
            Người dùng (Internet)
                    │
                    ▼
        ┌───────────────────────────┐
        │ Service "web"  (EXTERNAL) │  ← load balancer HƯỚNG RA NGOÀI
        └─────────┬────────┬────────┘
                  ▼        ▼
            ┌────────┐ ┌────────┐
            │Pod web │ │Pod web │   replicas = 2, image = web-app:1.0
            └───┬────┘ └───┬────┘
                └────┬─────┘
                     ▼
        ┌───────────────────────────┐
        │ Service "rest" (INTERNAL) │  ← load balancer NỘI BỘ
        └──┬───────┬───────┬────────┘
           ▼       ▼       ▼
       ┌──────┐┌──────┐┌──────┐
       │ Pod  ││ Pod  ││ Pod  │ …    replicas = N (có thể 1000), image = rest-svc:1.0
       │ REST ││ REST ││ REST │
       └──┬───┘└──┬───┘└──┬───┘
          └───────┼───────┘
                  ▼
           ┌────────────┐
           │  Database  │
           └────────────┘
```

---

## 3. Ta cấu hình gì cho mỗi thành phần?

| # | Thông tin khai báo | Ví dụ với web application |
|---|---|---|
| ① | **Docker image** của thành phần, kèm **vị trí** của image | Image web app trong registry |
| ② | **Số Pod** (số instance) | **2 Pod** |
| ③ | **Có cần Service không**, và **loại Service** nào | **External** (hướng ra ngoài) |

### Vì sao phải nói rõ loại Service?

| Loại | Dùng cho | Trong ví dụ |
|---|---|---|
| **External-facing** | Nhận traffic **từ bên ngoài** (Internet) | Service trước **web app** |
| **Internal-facing** | Chỉ phục vụ **bên trong cluster** | Service trước **RESTful service** |

---

## 4. Service là gì về mặt logic?

- Có thể **coi Service như một load balancer**: **ít nhất** nó **làm đúng việc của load balancer**.
- **Cài đặt bên dưới** có thể là **LB vật lý** hoặc **LB bằng phần mềm**. Điều đó **không quan trọng**.
- Giảng viên so sánh: cũng như Pod **"bên dưới" là một VM**, Service "bên dưới" có thể là một load balancer. Nhưng **về logic**, Service **chính là load balancer**.

---

## 5. Kubernetes tự dựng cấu trúc

- Sau khi có cấu hình, Kubernetes **tự động tạo** toàn bộ **cấu trúc logic** của hệ thống như sơ đồ trên.
- Nó **khởi chạy đúng số Pod** đã cấu hình. Cấu hình **1000 Pod** cho RESTful service thì sẽ có **1000 Pod**.
- **Điều duy nhất cần đảm bảo:** **năng lực** của **VM hoặc máy vật lý bên dưới** phải **đủ** để chạy chừng đó Pod.

---

> **📝 Bổ sung, ngoài bài giảng: cấu hình thật trông thế nào**
>
> Ba thông tin ①②③ tương ứng với hai đối tượng **Deployment** (① image + ② replicas) và **Service** (③):
>
> ```yaml
> # ── Web application: Deployment (image + số Pod) ──
> apiVersion: apps/v1
> kind: Deployment
> metadata:
>   name: web
> spec:
>   replicas: 2                                   # ② số Pod
>   selector:
>     matchLabels: { app: web }
>   template:
>     metadata:
>       labels: { app: web }                       # nhãn để Service tìm Pod
>     spec:
>       containers:
>         - name: web
>           image: 123456789012.dkr.ecr.ap-southeast-1.amazonaws.com/web-app:1.0   # ① image + vị trí
>           ports: [{ containerPort: 8080 }]
> ---
> # ── Web application: Service EXTERNAL ──
> apiVersion: v1
> kind: Service
> metadata:
>   name: web
> spec:
>   type: LoadBalancer                             # ③ hướng ra ngoài → cloud tạo LB thật (AWS NLB/ELB…)
>   selector: { app: web }
>   ports: [{ port: 80, targetPort: 8080 }]
> ---
> # ── RESTful service: Service INTERNAL ──
> apiVersion: v1
> kind: Service
> metadata:
>   name: rest
> spec:
>   type: ClusterIP                                # ③ nội bộ (mặc định) → chỉ gọi được trong cluster
>   selector: { app: rest }
>   ports: [{ port: 80, targetPort: 8080 }]
> ```
>
> - Web app gọi RESTful service qua tên **`http://rest`**, nhờ DNS nội bộ ([17](17-addressing-naming-components.md)).
> - Service **không trỏ cứng** tới Pod nào. Nó tìm Pod qua **nhãn** (`selector: app=rest`), nên Pod mới tạo ra **tự được thêm vào** LB.

> **📝 Bổ sung, ngoài bài giảng: các loại Service**
>
> | `type` | Phạm vi | Cài đặt bên dưới |
> |---|---|---|
> | **ClusterIP** (mặc định) | **Nội bộ** cluster | **Không có LB vật lý**. **kube-proxy** (iptables/IPVS) hoặc **eBPF** (Cilium) trên **mỗi node** chuyển tiếp traffic tới Pod |
> | **NodePort** | Mở một port (30000–32767) trên **mọi node** | Thường làm nền cho LoadBalancer |
> | **LoadBalancer** | **Bên ngoài** | Cloud **tự tạo LB thật** (AWS NLB/CLB, Azure LB, GCP LB) trỏ vào các node/Pod |
> | **ExternalName** | Bí danh DNS tới dịch vụ **ngoài** cluster | Chỉ là bản ghi CNAME (ví dụ trỏ tới RDS) |
>
> - Với HTTP thường dùng **Ingress** hoặc **Gateway API** (một LB L7 cho **nhiều** service, có routing theo path/host, TLS) thay vì mỗi service một `LoadBalancer`. Lý do: **tiết kiệm chi phí** LB và **tập trung** TLS/WAF. Liên hệ [scalability/26](../scalability/26-discovering-load-balancers.md).

> **📝 Bổ sung, ngoài bài giảng: chính xác hơn vài so sánh trong bài**
>
> - "Pod bên dưới là VM": **không hẳn**. Pod là **container chạy trên một node**, và node có thể là VM hoặc máy vật lý. **Nhiều Pod** chạy chung **một node**. Pod chỉ **giống** VM ở chỗ **có IP riêng** ([22](22-kubernetes-pods-and-network.md)).
> - **"Năng lực bên dưới phải đủ"**: nếu không đủ CPU/memory (theo `requests`, [21](21-kubernetes-capabilities-overview.md)), Pod nằm ở trạng thái **`Pending`**. Giải pháp: **Cluster Autoscaler / Karpenter** tự **thêm node** ([18](18-scaling-instances.md)). Cần lưu ý thêm:
>   - **giới hạn số Pod trên mỗi node** (mặc định 110; trên EKS còn phụ thuộc số IP mà ENI cấp được);
>   - **dải IP** của subnet hoặc Pod CIDR.

---

## 💡 Ý chính

> - Trong Kubernetes, **"Service"** là thành phần làm việc của **load balancer**. Vì vậy thành phần nghiệp vụ của ta được đổi tên thành **RESTful service**.
> - Với mỗi thành phần, ta khai báo:
>   1. **Docker image**, kèm vị trí;
>   2. **số Pod**;
>   3. **loại Service**: **external** (hướng ra ngoài, như web) hay **internal** (nội bộ, như RESTful service).
> - Về logic, **Service = load balancer**. Cài đặt bên dưới là gì (LB vật lý hay phần mềm) **không quan trọng**.
> - Kubernetes **tự dựng** toàn bộ cấu trúc và **chạy đúng số Pod** (kể cả 1000). Chỉ cần **hạ tầng bên dưới đủ năng lực**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "where we had just one **part** for each component" | "…just one **pod** for each component" | Nghe nhầm |
| "they are **caller service and** Kubernetes" | "they are **called Services in** Kubernetes" | Nghe nhầm |
| "**Then, okay, so** we have web application" | "So we have the web application" | Từ đệm |
| "So we have given **two information**" | "So we have given **two pieces of information**" | *information* là danh từ không đếm được |
| "That is the **docker application**" | "That is the **Docker image**" | Nhầm thuật ngữ |
| "how many **ports** have to be created", "launch the number of **ports**", "configured thousand **ports**, … create thousand **ports**", "underlying implementation of a **port**" | **pods** | Nghe nhầm *pod* → *port* |
| "it can be **a sole software based** load balancer" | "it can be **a software-based** load balancer" | Nghe nhầm |
| "**Similarly for, and** the underlying implementation of service" | "**Similarly,** the underlying implementation of a Service" | Câu bị ngắt |
| "we will use this word **called** load balancer for services" | "we will use the **term** load balancer **interchangeably with** Service" | Diễn đạt lại |
| "this logical structure **of our application of our system**" | "this logical structure of our system" | Lặp từ |
| "that we **need to know, we need to** tell Kubernetes" | "that we need to tell Kubernetes" | Lặp từ |
