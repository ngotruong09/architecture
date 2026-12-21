# Bài 21: Kubernetes: hệ thống cung cấp đủ mọi khả năng deploy cần có

> Ở các bài trước ([16](16-container-lifecycle-management.md)–[20](20-rolling-upgrades.md)) ta đã liệt kê những khả năng mong muốn ở một hệ thống deploy. **Kubernetes** là một hệ thống **cung cấp đúng những khả năng đó**, và đó cũng chính là **lý do** ta bàn tới chúng.

---

## 1. Vì sao Kubernetes phổ biến

| Đặc điểm | Ý nghĩa |
|---|---|
| **Mã nguồn mở** (open source) | Ai cũng dùng được, không bị khóa vào một hãng |
| **Có đà phát triển mạnh** (momentum) | Cộng đồng lớn, hệ sinh thái lớn |
| **Được nhiều tổ chức hỗ trợ** | Có nhiều nhà cung cấp và đóng góp |
| → **Kết quả** | Là hệ thống **rất phổ biến** để **quản lý cluster** hiện nay |

---

## 2. Tóm tắt các khả năng mà Kubernetes cung cấp

```
                        ┌──────────────────── KUBERNETES ────────────────────┐
                        │                                                     │
  ① Naming & Discovery ─┤  DNS nội bộ: gọi service bằng tên                   │
  ② Lifecycle           ─┤  start / restart instance                           │
  ③ Health check        ─┤  kiểm tra sức khỏe instance                         │
  ④ Self-healing        ─┤  phát hiện + thay container unhealthy               │
  ⑤ Load balancing      ─┤  phân phối tải tới các instance                     │
  ⑥ Rollout / Rollback  ─┤  tự động upgrade; lỗi thì quay lại bản cũ           │
  ⑦ Resource limits     ─┤  giới hạn CPU / memory của mỗi container            │
  ⑧ Storage             ─┤  gắn (mount) ổ đĩa từ xa cho container              │
                        └─────────────────────────────────────────────────────┘
```

| # | Khả năng | Kubernetes làm gì |
|---|---|---|
| ① | **Đặt tên & khám phá service** | Dùng **DNS nội bộ** |
| ② | **Quản lý vòng đời** | **Start** và **restart** instance |
| ③ | **Health check** | Kiểm tra sức khỏe instance |
| ④ | **Self-healing** | **Phát hiện** và **thay** container unhealthy |
| ⑤ | **Load balancing** | Phân phối tải |
| ⑥ | **Tự động rollout** khi upgrade, **rollback** nếu upgrade lỗi | |
| ⑦ | **Giới hạn tài nguyên** | Ấn định mức **CPU tối đa** và **memory tối đa** của container. Khai báo cả **mức sử dụng mong đợi** để Kubernetes **phân bổ tài nguyên cluster** phù hợp (sẽ nói kỹ ở bài sau) |
| ⑧ | **Gắn storage** | **Mount ổ đĩa từ xa** vào container (xem mục 3) |

---

## 3. Storage: gắn ổ đĩa từ xa

Ví dụ: chạy một **database** trên cloud.

```
   ┌──────────── Máy (node) ────────────┐
   │  ┌──────────────────────┐          │
   │  │ Container: Database  │          │
   │  │   /var/lib/data ─────┼──── mount ───────┐
   │  └──────────────────────┘          │       │
   └────────────────────────────────────┘       ▼
                                   ┌────────────────────────────────┐
                                   │  HỆ THỐNG STORAGE MẠNH (remote) │
                                   │  • tự replicate                 │
                                   │  • tự backup                    │
                                   │  • nhiều tính năng storage khác │
                                   └────────────────────────────────┘
```

- Ổ đĩa **không gắn trực tiếp vào máy**, mà nằm trên **một hệ thống storage bền vững hơn**.
- Hệ thống đó **tự replicate**, **tự backup**, và có đủ tính năng của một storage mạnh.
- Nếu đã **cấp sẵn dung lượng** ở đó, Kubernetes có thể **gắn phần dung lượng ấy vào container**.

---

## 4. Kết luận

> Tất cả các tính năng trên làm Kubernetes trở thành **giải pháp rất hấp dẫn** cho **mọi hệ thống phân tán**. Nó **giúp ta khỏi phải tự viết rất nhiều automation** mà lẽ ra phải làm để dựng một hệ thống phân tán.

---

> **📝 Bổ sung, ngoài bài giảng: nguồn gốc và ánh xạ sang các đối tượng Kubernetes**
>
> - Kubernetes ("K8s") do **Google** phát hành mã nguồn mở năm **2014**, dựa trên kinh nghiệm từ hệ thống nội bộ **Borg**. Năm **2015**, Google trao dự án cho **CNCF** (Cloud Native Computing Foundation). Hiện nay mọi cloud lớn đều có **managed Kubernetes**: **EKS** (AWS), **AKS** (Azure), **GKE** (Google).
>
> | Khả năng | Đối tượng Kubernetes | Đã nói ở |
> |---|---|---|
> | Naming & Discovery | **Service** + **CoreDNS** | [17](17-addressing-naming-components.md) |
> | Lifecycle, Self-healing | **Pod**, **Deployment / ReplicaSet**, `restartPolicy` | [16](16-container-lifecycle-management.md), [19](19-self-healing-instances.md) |
> | Health check | **liveness / readiness / startup probe** | [19](19-self-healing-instances.md) |
> | Load balancing | **Service** (ClusterIP, kube-proxy), **Ingress / Gateway API** cho traffic từ ngoài | [17](17-addressing-naming-components.md) |
> | Scaling | `replicas`, **HPA**, Cluster Autoscaler | [18](18-scaling-instances.md) |
> | Rollout / Rollback | **Deployment** `strategy: RollingUpdate`, `kubectl rollout undo` | [20](20-rolling-upgrades.md) |
> | Resource limits | `resources.requests` / `resources.limits` | mục dưới |
> | Storage | **PersistentVolume (PV)**, **PersistentVolumeClaim (PVC)**, **StorageClass**, driver **CSI** | mục dưới |
> | *(bài chưa nói tới)* Cấu hình & bí mật | **ConfigMap**, **Secret** | |
> | *(bài chưa nói tới)* Tác vụ chạy một lần hoặc theo lịch | **Job**, **CronJob** | |

> **📝 Bổ sung, ngoài bài giảng: `requests` và `limits`**
>
> Cái giảng viên gọi là "**mức sử dụng mong đợi**" (ideal utilization) chính là **`requests`**. "**Mức tối đa**" là **`limits`**:
>
> ```yaml
> resources:
>   requests:          # mức "mong đợi": scheduler dùng để CHỌN node còn đủ chỗ
>     cpu: "500m"      # 0.5 core
>     memory: "512Mi"
>   limits:            # mức TỐI ĐA: không được vượt
>     cpu: "1"
>     memory: "1Gi"
> ```
>
> | | Vượt `limits` CPU | Vượt `limits` memory |
> |---|---|---|
> | Hậu quả | Bị **throttle** (chạy chậm lại), **không** bị kill | Bị **OOMKilled** (kill), rồi restart |
>
> - Đây chính là giải pháp Kubernetes cho bài toán **noisy neighbor** đã nói ở [09](09-vm-resource-sharing-isolation.md), áp dụng cho container thông qua **cgroups** ([10](10-containers-vs-virtual-machines.md)).
> - **Lưu ý cho Java:** JVM từ bản 10 trở đi (và 8u191 trở đi) **tự nhận biết container limits**. Nên đặt `-XX:MaxRAMPercentage=75` để **heap** không chiếm hết `limits.memory`. Phần còn lại dành cho metaspace, thread stack, off-heap.

> **📝 Bổ sung, ngoài bài giảng: storage trong Kubernetes**
>
> ```
>  Pod ──dùng──► PVC ("tôi cần 100Gi, loại gp3") ──bind──► PV ◄──tạo động── StorageClass ──CSI──► AWS EBS / Azure Disk / GCE PD / NFS / Ceph…
> ```
>
> - **PVC** là "**phiếu yêu cầu**" ổ đĩa. **StorageClass** + **CSI driver** sẽ **tự tạo** ổ đĩa trên cloud (dynamic provisioning).
> - Khi Pod chết và **được tạo lại trên node khác**, ổ đĩa được **gỡ ra và gắn lại** vào node mới, nên **dữ liệu vẫn còn**. Đây là điều kiện để chạy **stateful** (StatefulSet, [18](18-scaling-instances.md)).
> - **Chú ý:**
>   - Ổ block như **AWS EBS** chỉ replicate **trong một Availability Zone**, và **chỉ gắn được vào node cùng AZ**.
>   - "Tự backup" thường **không tự động**: phải bật snapshot policy, hoặc dùng công cụ như **Velero**.
>   - Với DB production trên cloud, nhiều team vẫn chọn **dịch vụ managed** (RDS…) thay vì tự chạy DB trong Kubernetes.

> **📝 Bổ sung, ngoài bài giảng: mặt trái**
>
> - Kubernetes **phức tạp**: networking, RBAC, nâng version cluster, quan sát hệ thống… Nó tiết kiệm automation, nhưng **đổi lại** cần **kiến thức vận hành** đáng kể.
> - Hệ thống nhỏ (vài service) có thể chọn giải pháp đơn giản hơn: **ECS/Fargate**, **Cloud Run**, **Azure Container Apps**, hoặc PaaS ([15](15-aws-full-system-deployment.md)).

---

## 💡 Ý chính

> - **Kubernetes** là hệ thống **cung cấp đủ** các khả năng deploy đã bàn. Nó **mã nguồn mở**, **rất phổ biến**, **được nhiều tổ chức hỗ trợ**.
> - Các khả năng:
>   - **naming + discovery** (DNS nội bộ);
>   - **lifecycle**, **health check**, **thay container unhealthy**;
>   - **load balancing**;
>   - **rollout tự động** và **rollback**;
>   - **giới hạn CPU/memory** và khai báo **mức sử dụng mong đợi** để phân bổ tài nguyên;
>   - **mount ổ đĩa từ xa** trên hệ thống storage bền vững (tự replicate, backup).
> - Kubernetes **giúp ta khỏi phải tự viết rất nhiều automation** khi dựng hệ thống phân tán.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "So it has gained **lot of** momentum" | "It has gained **a lot of** momentum" | Thiếu mạo từ |
| "we should be able to **restart, start** the instances" | "…**start and restart** the instances" | Đảo thứ tự cho tự nhiên |
| "the **ideal utilization** that we are expecting" | "the **expected utilization**" | Nghĩa là mức mong đợi (= `requests`), không phải "lý tưởng" |
| "Kubernetes can also mount **these** storage systems" | "…can also mount **storage** (volumes)" | Thừa từ "these" |
| "a disc which is attached to a more robust storage system. **Which can** replicate itself" | "…a more robust storage system, **which can** replicate itself…" | Câu bị ngắt |
| "very compelling solution for any **distribution solution**" | "…for any **distributed system**" | Nghe nhầm *distributed* |
| "to make a **distribution system**" | "to build a **distributed system**" | Nghe nhầm |
| "**it saves us from lot of** automation that otherwise **we'll** have to do" | "It saves us from **a lot of** automation that we **would** otherwise have to do" | Thiếu mạo từ, sai thì |
