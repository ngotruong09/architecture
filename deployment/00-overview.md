# 00. Tổng quan module Deployment (Triển khai hệ thống)

> Bắt đầu **module mới: System Deployment**. Bài này giải thích **vì sao kiến trúc sư phải quan tâm tới deployment**, và giới thiệu **lộ trình** các chủ đề sẽ học.

---

## 1. Deployment không còn là "việc riêng của đội vận hành"

Triển khai hệ thống (deployment) **thuộc phạm vi của đội vận hành (operations team)**, nhưng **kiến trúc sư cũng phải quan tâm**, vì **2 lý do**:

### Lý do 1: DevOps

```
   ┌──────────────────┐   phối hợp nhịp nhàng    ┌──────────────────┐
   │ DEVELOPMENT team │◄────────────────────────►│ OPERATIONS team  │
   │ (viết code)      │        = DevOps          │ (vận hành)       │
   └──────────────────┘                          └──────────────────┘
     phải HIỂU hệ thống được deploy            
     và vận hành THẾ NÀO                       
```

- Muốn **phát triển và triển khai linh hoạt (agile)**, cần **phối hợp** giữa **đội phát triển** và **đội vận hành**. Đó là **DevOps**.
- Khi đó, **đội phát triển phải biết** hệ thống **được deploy và vận hành ra sao**.

### Lý do 2: Kiến trúc hệ thống lớn phụ thuộc vào cách deploy

Khi phát triển hay **thiết kế kiến trúc** một hệ thống lớn, kiến trúc sư **phải biết** hệ thống sẽ được **deploy lên production thế nào**. Mọi cân nhắc **phụ thuộc rất lớn** vào cách deploy:

| Cân nhắc kiến trúc | Phụ thuộc vào deployment thế nào? | Module đã học |
|---|---|---|
| **Scalability** | Thêm instance thế nào, auto-scaling, load balancer đặt ở đâu | [scalability](../scalability/00-overview.md), vd [32: Auto scaling](../scalability/32-auto-scaling.md) |
| **Reliability** | Redundancy, phân bổ qua nhiều zone/datacenter, failover, health check | [reliability](../reliability/00-overview.md), vd [16: Redundancy hạ tầng](../reliability/16-redundancy-infrastructure.md) |
| **Performance** | Tài nguyên cấp cho mỗi instance, vị trí đặt service gần nhau hay xa | [system-performance](../system-performance/00-overview.md) |
| **Security** | Vùng mạng, firewall, nơi đặt chứng chỉ và secret | [security](../security/00-overview.md), vd [14: Firewall zones](../security/14-firewall-network-zones.md) |

→ Kiến trúc sư phải **hiểu những chi tiết phức tạp và thách thức** của việc triển khai.

> 🎯 Deployment **không còn là thứ chỉ đội vận hành phải lo**. **Mọi đội**, dù là phát triển hay vận hành, **đều phải quan tâm**.

---

## 2. Lộ trình module

```
                                 SYSTEM DEPLOYMENT
                                         │
        ┌────────────────────────────────┼──────────────────────────────────┐
        ▼                                ▼                                  ▼
 ① THÁCH THỨC (Challenges)        ② GIẢI PHÁP (Solutions)          ③ NÂNG CẤP (Upgrades)
 • Triển khai ứng dụng            • Virtual Machines                • Rolling upgrade
   (application deployment)       • Docker containers               • Blue-Green deployment
 • Triển khai hạ tầng               (cải tiến so với VM)            • Recreate deployment
   (cloud / on-premises)          • Kubernetes ⭐                    • Canary deployment
 • Vận hành production              (trọng tâm lớn)
   (operations)
```

### ① Thách thức của deployment quy mô lớn

| Chủ đề | Nội dung |
|---|---|
| **Application deployment** | Những thách thức khi **triển khai ứng dụng** |
| **Infrastructure deployment** | Phải **triển khai cả hạ tầng**, dù là **cloud** hay **on-premises**: các thành phần hạ tầng mà **ứng dụng sẽ chạy trên đó** |
| **Operations** | Khi deploy xong, **vận hành hệ thống production** thế nào, và kiến trúc sư phải lo những thách thức gì |

### ② Giải pháp

Hiểu xong các thách thức của deployment quy mô lớn, ta xem **giải pháp**:

```
   Virtual Machines  ──►  Docker Containers  ──►  Kubernetes
   (deploy dễ hơn)        (cải tiến so với VM)    (xử lý deploy QUY MÔ LỚN)
```

- **Virtual Machines**: giúp deploy **dễ dàng hơn** thế nào.
- **Docker containers**: **cải tiến** so với VM ra sao.
- **Kubernetes**: dùng để xử lý **deploy quy mô lớn**.
  - Kubernetes đã trở nên **rất phổ biến** cho hệ thống lớn, vì nó **tích hợp rất nhiều chức năng** cần thiết cho một quá trình deploy **dễ cấu hình** và **đáng tin cậy**.
  - → Khóa học sẽ **dành sự chú ý đáng kể** cho Kubernetes.

### ③ Chiến lược nâng cấp hệ thống (upgrade)

Khi đã chạy production, ta **liên tục cải tiến** ứng dụng và **phát hành phiên bản mới**. Vì vậy phải biết **quản lý các bản release**:

| Chiến lược | Ý tưởng sơ bộ *(bổ sung, chi tiết ở các bài sau)* |
|---|---|
| **Rolling upgrade** | Thay **dần từng instance** sang phiên bản mới |
| **Blue-Green deployment** | Dựng **môi trường mới (green)** song song với **môi trường cũ (blue)**, rồi **chuyển toàn bộ traffic** sang |
| **Recreate deployment** | **Tắt hết bản cũ**, rồi **bật bản mới** (có downtime) |
| **Canary deployment** | Cho **một phần nhỏ người dùng** dùng bản mới trước, theo dõi rồi mới mở rộng |

> Tất cả đều là những khía cạnh **quan trọng với kiến trúc sư** trong việc xử lý deployment.

---

> **📝 Bổ sung, ngoài bài giảng: bức tranh deployment hiện đại**
>
> Ngoài VM → Container → Kubernetes, hệ sinh thái deployment ngày nay còn có:
>
> | Khái niệm | Ý nghĩa |
> |---|---|
> | **CI/CD** | **Continuous Integration / Continuous Delivery (Deployment)**: tự động build, test, đóng gói và deploy mỗi khi code thay đổi (Jenkins, GitLab CI, GitHub Actions, Azure DevOps…) |
> | **Infrastructure as Code (IaC)** | Mô tả hạ tầng bằng **code** có version, review được (**Terraform/OpenTofu**, Pulumi, CloudFormation, Ansible), thay cho cấu hình tay |
> | **Immutable infrastructure** | **Không sửa** server đang chạy. Muốn thay đổi thì **dựng bản mới** từ image rồi thay thế. VM image và container image đều theo tinh thần này |
> | **GitOps** | Git là **nguồn sự thật duy nhất**. Công cụ như **Argo CD**, Flux tự đồng bộ cluster Kubernetes theo trạng thái khai báo trong Git |
> | **Helm / Kustomize** | Đóng gói và tham số hóa manifest Kubernetes cho nhiều môi trường |
> | **Observability** | Metrics, logs, traces (Prometheus, Grafana, OpenTelemetry), nền tảng của "operations" và của canary deployment |
> | **Platform Engineering** | Đội nền tảng xây **Internal Developer Platform**, để đội phát triển tự deploy theo "đường mòn chuẩn" (golden path) |
> | **Serverless** | Không quản lý server/container (AWS Lambda, Azure Functions, Cloud Run). Nhà cung cấp lo deploy và scale |
>
> Một số mốc đáng biết:
> - Kubernetes đã **bỏ dockershim** từ **v1.24 (2022)**, và hiện dùng runtime theo chuẩn **CRI** như **containerd**, CRI-O.
> - Image build bằng Docker **vẫn chạy bình thường**, vì đều theo chuẩn **OCI**.

---

## 💡 Ý chính

> - Deployment **thuộc phạm vi đội vận hành**, nhưng **kiến trúc sư cũng phải quan tâm**:
>   1. **DevOps**: muốn phát triển và triển khai linh hoạt, đội phát triển phải hiểu hệ thống **được deploy và vận hành thế nào**.
>   2. Các cân nhắc **scalability, reliability, performance** **phụ thuộc rất lớn** vào cách deploy trên production.
> - **Lộ trình module:**
>   - **Thách thức**: triển khai **ứng dụng**, triển khai **hạ tầng** (cloud/on-premises), **vận hành** production.
>   - **Giải pháp**: **Virtual Machines**, rồi **Docker containers**, rồi **Kubernetes** (trọng tâm, vì tích hợp nhiều chức năng cho deploy dễ cấu hình và tin cậy).
>   - **Chiến lược nâng cấp**: **Rolling**, **Blue-Green**, **Recreate**, **Canary**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "which is what we call **is** Devops" | which is what we call **DevOps** | Thừa "is". Viết đúng là DevOps |
| "architects **needs** to know" / "All teams **needs** to worry about" | architects **need** / all teams **need** | Sai ngữ pháp |
| "There is something about which everyone, **be development team or it is operations team**" | It is something **everyone, be it the development team or the operations team, needs to worry about** | Câu bị đảo, lủng củng |
| "infrastructure components … on which application components **can be done**" | on which application components **can be deployed** | Thiếu từ |
| "how virtual machines **makes** our deployment easier" | virtual machines **make** | Sai ngữ pháp |
| "we will look at **certain system of upgrades**" | we will look at **certain strategies for system upgrades** | Nói vấp |
| "because if we are improving our application **we'll continue to release**" | …we'll continue to **release new versions** | Thiếu tân ngữ |
