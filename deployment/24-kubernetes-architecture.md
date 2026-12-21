# Bài 24: Kiến trúc Kubernetes: Kubernetes hoạt động thế nào

> Ở các bài trước ta đã thấy Kubernetes **làm gì**. Bài này trả lời câu hỏi Kubernetes **hoạt động thế nào**, thông qua **kiến trúc** của nó.

---

## 1. Bước 1: Dựng cluster (Cluster Setup)

### 1.1. Chuẩn bị máy

- **Chuẩn bị một số máy**: VM hay máy vật lý đều được, **số lượng tùy ý**. Ví dụ trong bài dùng **4 VM**.
- **Giao các máy đó cho Kubernetes** và báo rằng nó **được dùng chúng để deploy**, tức là **cài Kubernetes** lên các máy này.

### 1.2. Cài các thành phần

```
 ┌──────────────── KUBERNETES CLUSTER ────────────────────────────────────────┐
 │                                                                             │
 │  ┌──── VM 4: MASTER ─────────────────┐                                      │
 │  │  ┌────────────┐  ┌─────────────┐  │      kubectl / CI   ──REST──┐       │
 │  │  │ API Server │◄─┤  Database   │  │◄────────────────────────────┘       │
 │  │  │  (REST)    │─►│ (desired    │  │                                      │
 │  │  └─────┬──────┘  │  config)    │  │                                      │
 │  │        │         └─────────────┘  │                                      │
 │  │  ┌─────▼──────┐  ┌─────────────┐  │                                      │
 │  │  │ Controller │─►│  Scheduler  │  │                                      │
 │  │  └────────────┘  └─────────────┘  │                                      │
 │  └───────────────┬───────────────────┘                                      │
 │                  │ lệnh (theo bài giảng: qua Kube Proxy)                    │
 │     ┌────────────┼──────────────────┬──────────────────────┐                │
 │     ▼            ▼                  ▼                      │                │
 │  ┌─ VM 1 ─────┐ ┌─ VM 2 ─────┐ ┌─ VM 3 ─────┐              │                │
 │  │ Kube Proxy │ │ Kube Proxy │ │ Kube Proxy │              │                │
 │  │ [Pod][Pod] │ │ [Pod][Pod] │ │ [Pod]      │              │                │
 │  └────────────┘ └────────────┘ └────────────┘              │                │
 │  ════════════ Mạng LOGIC của Kubernetes (Pod ↔ Pod) ════════════            │
 └─────────────────────────────────────────────────────────────────────────────┘
          ▲ trên nền mạng vật lý / mạng ảo của cloud nối các VM
   ┌────────────────┐
   │ Docker Registry│ ◄── nơi lấy image để chạy Pod
   └────────────────┘
```

| Thành phần | Cài ở đâu | Vai trò (theo bài giảng) |
|---|---|---|
| **Master components** | **Một máy** (ví dụ VM 4). Thực tế cài trên **nhiều máy** để có **high availability** | "Bộ não" điều khiển cluster |
| **Kube Proxy** | **Mỗi VM** mà Kubernetes dùng | Master **gửi lệnh** tới máy thông qua Kube Proxy. Ví dụ: master ở VM 4 muốn **start Pod trên VM 2** thì gửi lệnh qua Kube Proxy đang chạy trên VM 2 ⚠️ *(xem phần bổ sung)* |
| **Mạng logic** | Trên toàn cluster | Để các **Pod nói chuyện với nhau**. Mạng này **xây trên** mạng vật lý hoặc mạng ảo của cloud nối các VM, nhưng **không phải** mạng đó |

- Các máy còn lại dùng để **chạy Pod (workload)**.
- **Có thể** chạy workload ngay trên máy master. Điều đó **không quan trọng**.

> **Cấp VM → cài master + proxy → tạo mạng** = **Tạo / dựng Kubernetes Cluster**.

---

## 2. Bước 2: Khai báo cấu hình ứng dụng và gửi cho Kubernetes

### 2.1. Ta khai báo gì

Báo cho Kubernetes biết:
- có **web component**, **service component** và **database component**;
- cần **load balancer** (tức **Service**) **đứng trước** các thành phần này. Kubernetes phải **cấu hình, tạo và khởi chạy** chúng.

### 2.2. Đường đi của cấu hình

```
  File cấu hình ──lệnh──► API Server (REST) ──lưu──► Database
                                                    = "DESIRED CONFIGURATION"
```

| Nội dung "desired configuration" | Ví dụ |
|---|---|
| **Số instance** mỗi thành phần | 5 web, 6 RESTful service, 2 database |
| **Port** mỗi thành phần chạy | 8080… |
| **Lấy image từ registry nào** | Docker registry của dự án |

---

## 3. Bước 3: Vòng lặp đối chiếu (desired và current)

```
           ┌─────────────────────────────────────────────────────┐
           │                                                     │
           ▼                                                     │
   Theo dõi các VM ──► CURRENT state ── so sánh ──► DESIRED state
   (qua Kube Proxy)                        │
                              ┌────────────┴────────────┐
                           KHỚP ✅                   LỆCH ❌
                     chỉ tiếp tục theo dõi    Controller xác định chênh lệch
                                                         │
                                                         ▼
                                              Scheduler chạy Pod trên VM
                                              (image lấy từ registry)
```

- Kubernetes **thường xuyên theo dõi** các VM (qua Kube Proxy) và **ghi nhận cấu hình hiện tại** (current configuration).
- **Hiện tại không khớp mong muốn** thì Kubernetes **xử lý**:
  - Cần **tạo Pod** thì **giao việc** cho **Scheduler**.
  - **Scheduler khởi chạy Pod** trên các VM của cluster. **Image** lấy từ **registry**, theo thông tin trong cấu hình.
- **Hiện tại = mong muốn** thì việc của Kubernetes **tạm xong**. Từ đó nó chỉ **giám sát** xem trạng thái cluster có **lệch khỏi** cấu hình mong muốn không.
  - Ví dụ **một Pod chết**: hiện tại ≠ mong muốn → Kubernetes tính **chênh lệch** → **chạy thêm Pod** cần thiết.

---

## 4. Các tình huống vận hành

### 4.1. Scale thủ công (ví dụ: web từ 20 lên 40 Pod)

```
 Sửa config (40) → API Server → Database (desired = 40)
                                     │  desired (40) ≠ current (20)
                                     ▼
          Controller (luôn chạy) phát hiện → xác định cần làm gì
                                     ▼
          Scheduler đặt 20 Pod mới vào chỗ còn đủ năng lực trên cluster
```

### 4.2. Hết năng lực → thêm VM

- Khi **hết năng lực**, ta có thể **thêm VM vào cluster**. Chi tiết thêm VM còn nhiều, nhưng điều quan trọng cần biết là **làm được**.
- Cluster **không cố định** về số máy.

### 4.3. Auto-scaling

- Nếu đã cấu hình **quy tắc** kiểu "**tải vượt ngưỡng** thì **scale**", Kubernetes sẽ **theo dõi** và **tự scale up** ứng dụng.

---

## 5. Vì sao nên dùng Kubernetes

| Lý do | |
|---|---|
| **Có sẵn (out of the box)** | Rất nhiều thao tác lẽ ra phải **làm tay** hoặc **tự viết automation** |
| **Đã được "tôi luyện"** (hardened) | **Không phải sản phẩm mới**: lỗi đã được sửa, rất mạnh |
| **Được nhiều tổ chức hỗ trợ** | Nhiều hãng cung cấp **bản Kubernetes riêng**, xây **trên nền** Kubernetes |

> Giảng viên khuyên: **dự án mới**, và cả **dự án cũ**, đều **nên cân nhắc** dùng Kubernetes.

---

## 6. Tổng kết phần deployment

| Thách thức ([bài 01](01-deployment-challenges-intro.md)) | Giải pháp | Bài |
|---|---|---|
| **Infrastructure deployment** | **Cloud** (+ IaC) | [14](14-cloud-infrastructure-as-code.md), [15](15-aws-full-system-deployment.md) |
| **Application deployment** | **Container** (Docker) | [10](10-containers-vs-virtual-machines.md), [11](11-dockerfile-layers-build.md) |
| **Operations** | **Kubernetes** | [16](16-container-lifecycle-management.md)–[24](24-kubernetes-architecture.md) |

> Làm **cả ba** thì **nhu cầu tự viết automation** **giảm tối thiểu**. Phần nào còn thiếu thì vẫn dùng automation như trước.

---

> **📝 Bổ sung, ngoài bài giảng: chỉnh lại vai trò các thành phần cho đúng**
>
> Bài giảng **gộp và gán nhầm** vài vai trò. Kiến trúc chính xác như sau:
>
> ```
>  ┌──────────── CONTROL PLANE (trước gọi là "master") ────────────┐
>  │  kube-apiserver ◄──► etcd                                     │
>  │       ▲   ▲                                                   │
>  │       │   └── kube-scheduler        (chọn NODE cho Pod mới)   │
>  │       └────── kube-controller-manager (reconcile: Deployment, │
>  │               ReplicaSet, Node, Endpoint… controllers)        │
>  │       (+ cloud-controller-manager: tạo LB, ổ đĩa trên cloud)  │
>  └───────────────────────────▲───────────────────────────────────┘
>                              │ MỌI thành phần đều nói chuyện qua API server
>  ┌──────────── WORKER NODE ──┴───────────────────────────────────┐
>  │  kubelet          → nhận Pod được gán, gọi runtime chạy        │
>  │                     container, báo cáo trạng thái, chạy probe  │
>  │  container runtime → containerd / CRI-O (kéo image, chạy)     │
>  │  kube-proxy       → lập luật iptables/IPVS cho Service (LB)   │
>  │  CNI plugin       → cấp IP Pod, dựng mạng Pod                 │
>  └───────────────────────────────────────────────────────────────┘
> ```
>
> | Bài giảng nói | Thực tế |
> |---|---|
> | Master gửi lệnh tới VM **qua Kube Proxy** | Là **kubelet**, agent trên mỗi node. kubelet **chủ động theo dõi (watch)** API server, thấy Pod được gán cho node mình thì **tự chạy**. **kube-proxy** chỉ lo **mạng cho Service** (load balancing tới Pod, [23](23-kubernetes-deployment-and-service-mapping.md)) |
> | Theo dõi VM **qua Kube Proxy** | **kubelet** báo cáo trạng thái node và Pod về API server |
> | **"Database"** | **etcd**: kho key-value phân tán, nhất quán mạnh (thuật toán **Raft**) |
> | **Scheduler khởi chạy Pod** | Scheduler **chỉ quyết định** Pod chạy **ở node nào** (dựa trên `requests`, affinity, taint…) rồi ghi vào API server. **kubelet** mới **thực sự chạy** container |
> | Master trên nhiều máy để HA | Đúng. Thường dùng **3 hoặc 5 node control plane** (số lẻ, để etcd có **quorum**, liên hệ [reliability](../reliability/22-internal-cluster-monitoring.md)) |
> | Chạy workload trên máy master "không quan trọng" | Mặc định master có **taint** `NoSchedule` để **không** nhận workload. Trong production **nên tách riêng** |
> | "20 **nodes** cho 20 Pod" | **Node** = máy. Ý giảng viên là **20 Pod** |
>
> - Mô hình này gọi là **declarative + reconciliation**: ta khai báo **trạng thái mong muốn**, còn các **controller** liên tục **đưa trạng thái thực về đúng mong muốn**. Đây là ý tưởng cốt lõi của Kubernetes, và cũng là ý tưởng của Terraform hay Ansible ([07](07-scripted-deployment-idempotency.md)).
> - **Managed Kubernetes** (EKS/AKS/GKE): cloud **lo hết control plane** (HA, nâng cấp, backup etcd). Ta chỉ quản lý **worker node**, hoặc không cần quản lý luôn nếu dùng **EKS Fargate / GKE Autopilot**.
> - "**Thêm VM vào cluster**": thủ công thì dùng `kubeadm join`; tự động thì dùng **Cluster Autoscaler / Karpenter** ([18](18-scaling-instances.md)).
> - **Auto-scaling** Pod: **HPA** cần **metrics-server** (hoặc Prometheus Adapter) để đọc metric.
> - Cách dựng cluster tự quản: **kubeadm**, **k3s** (nhẹ), **RKE2**, **kind/minikube** (máy dev).

---

## 💡 Ý chính

> - **Dựng cluster:**
>   1. cấp VM;
>   2. cài **master** (thực tế nhiều máy để HA) và **Kube Proxy** trên mỗi VM;
>   3. tạo **mạng logic** cho Pod.
> - **Deploy:** gửi **cấu hình** (số instance, port, image registry) qua **API Server (REST)**. Cấu hình được lưu vào **database** thành **desired configuration**.
> - **Vòng lặp đối chiếu:** Kubernetes so **trạng thái hiện tại** với **mong muốn**. Nếu lệch thì **Controller** xác định chênh lệch và **Scheduler** chạy Pod (image từ registry). Khi khớp thì chỉ **giám sát**: Pod chết hay scale đều xử lý cùng một cách.
> - Cluster **không cố định**: hết năng lực thì **thêm VM**. Có thể **auto-scale** theo ngưỡng tải.
> - **Tổng kết:** **Cloud** cho hạ tầng, **Container** cho ứng dụng, **Kubernetes** cho vận hành. Nhờ đó **giảm tối thiểu automation tự viết**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "we have to arrange four virtual machines" | "we have to arrange **some** virtual machines (four in this example)" | Câu sau nói rõ số lượng tùy ý |
| "**any machine in number, any virtual machine in number**" | "**any number** of machines" | Diễn đạt sai |
| "**actually for high availability. Master components** will be installed on more machines" | "Actually, for high availability, master components will be installed on **multiple** machines" | Câu bị ngắt sai chỗ |
| "**let's think of this way**" | "let's think of it **this** way" | Thiếu từ |
| "creating **ports**", "start a **port**", "its **ports** … interact", "for each of these **ports**", "starts **ports**", "some **ports** have to be created", "some **port** goes down", "launch the **ports**", "20 **ports**", "40 **ports**", "extra **ports**" | **pods** | Nghe nhầm *pod* → *port* |
| "a proxy **called as** Kube Proxy", "This is **called as** Creation…" | "**called** Kube Proxy", "This is **called**…" | Lỗi *called as* |
| "the physical network that is there **with joints. Virtual machines** by physical network" | "the physical network **that joins the virtual machines**. By physical network…" | Nghe nhầm và ngắt câu sai |
| "all those commands **goes** to API server" | "all those commands **go** to the API server" | Chia động từ |
| "or whatever that configuration **is in**" | "or whatever that configuration **is**" | Thừa từ |
| "through Kube Proxy **monitors them**" | "**monitors them** through Kube Proxy" | Đảo trật tự |
| "**does it matches**" | "**does it match**" | Chia động từ |
| "to have 20 **nodes** for our 20 ports" | "to have **20 pods**" | Nhầm *node* (máy) và *pod* |
| "And Kubernetes **can always will continue** to monitor" | "And Kubernetes **will always continue** to monitor" | Lặp động từ khuyết thiếu |
| "or for that matter, even **whole** project" | "or for that matter, even **old (existing)** projects" | Nghe nhầm *old* → *whole* |
| "there is **lot of** support" | "there is **a lot of** support" | Thiếu mạo từ |
| "we have seen how we, **what we can do**" | "we have seen what we can do" | Câu bị ngắt |
| "the need for automation **to develop our own automation**" | "the need **to develop our own** automation" | Lặp từ |
