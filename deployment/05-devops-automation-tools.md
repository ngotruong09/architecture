# Bài 05: Công cụ tự động hóa DevOps và hướng tiếp cận của khóa học

> Bài chuyển tiếp ngắn. Đã bàn xong **3 nhóm thách thức** của deployment: **application** ([bài 02](02-application-deployment-challenges.md)), **infrastructure** ([bài 03](03-infrastructure-deployment-challenges.md)), **operations** ([bài 04](04-operations-challenges.md)). Giờ chuyển sang **cách giải quyết**.

---

## 1. Deployment = tự động hóa các bước thủ công

> Mọi quy trình deployment **về bản chất** là **tự động hóa các bước thủ công**.

Để làm việc đó, ta dùng **công cụ tự động hóa DevOps**. Phổ biến nhất là:

| Công cụ | Vai trò chính *(bổ sung)* | Cách hoạt động *(bổ sung)* |
|---|---|---|
| **Vagrant** | Dựng **môi trường máy ảo** (thường cho dev/test) từ một file cấu hình (`Vagrantfile`) | Điều khiển VirtualBox, VMware, Hyper-V… |
| **Ansible** | **Quản lý cấu hình** và triển khai: cài gói, sửa file cấu hình, deploy ứng dụng trên nhiều máy | **Không cần agent** (agentless), kết nối qua **SSH**, kịch bản viết bằng **YAML** (playbook), mô hình **push** |
| **Chef** | Quản lý cấu hình | **Có agent** trên mỗi máy, viết "recipe" bằng **Ruby DSL**, mô hình **pull** |
| **Puppet** | Quản lý cấu hình | **Có agent**, ngôn ngữ khai báo riêng, mô hình **pull** |

---

## 2. Hướng tiếp cận của khóa học

```
     CÁCH 1: tự viết nhiều kịch bản tự động hóa        CÁCH 2 (khóa học chọn) ✅
     ──────────────────────────────────────────        ─────────────────────────
     Vagrant / Ansible / Chef / Puppet                 Docker · Cloud · Kubernetes
     → tự viết script cho TỪNG bước                     → dùng TỐI ĐA tự động hóa
       provision, cài đặt, deploy, scale, failover…       CÓ SẴN (out-of-the-box)
                                                       → GIẢM THIỂU phần phải tự viết
                                                         bằng công cụ DevOps
```

- Khóa học sẽ học về **containers**, **cloud** và **Kubernetes**, xem chúng giúp **vượt qua các thách thức** của application deployment, infrastructure deployment và operations thế nào.
- **Mục tiêu:**
  - **Giảm thiểu** phần tự động hóa **phải tự làm bằng công cụ DevOps**.
  - **Tận dụng tối đa** tự động hóa **có sẵn (out-of-the-box)** đi kèm **Docker, Cloud và Kubernetes**.

| Thách thức | Thứ có sẵn trong Docker / Cloud / Kubernetes *(bổ sung, sẽ học chi tiết)* |
|---|---|
| Đóng gói ứng dụng, "chạy trên máy tôi mà!" | **Docker image**: gói ứng dụng cùng toàn bộ phụ thuộc |
| Cấp phát hạ tầng, nhiều môi trường | **Cloud**: tạo máy, mạng, LB, storage bằng API |
| Replicate, LB nội bộ, discovery | **Kubernetes**: `Deployment` (replica), `Service` (LB + DNS) |
| Scaling, failover, health check | Kubernetes: **HPA**, tự khởi động lại container lỗi, liveness/readiness probe |
| Rolling upgrade, rollback | Kubernetes: rolling update và `kubectl rollout undo` có sẵn |

---

> **📝 Bổ sung, ngoài bài giảng: các công cụ DevOps hiện nay**
> - **Công cụ trong bài vẫn có chỗ đứng**, nhưng vai trò đã thay đổi:
>   - **Ansible** vẫn **rất phổ biến**, nhất là để cấu hình máy chủ on-premises, thiết bị mạng, và hệ thống chưa container hóa.
>   - **Chef** và **Puppet** giảm dần ở dự án mới vì phải cài agent và viết DSL riêng. Cả hai đã được các công ty khác mua lại (Chef thuộc Progress, Puppet thuộc Perforce).
>   - **Vagrant** ít dùng hơn khi môi trường dev chuyển sang container (Docker Compose, Dev Containers).
> - **Những công cụ quan trọng hơn hiện nay:**
>   - **Terraform / OpenTofu**: tạo **hạ tầng** (cloud, mạng, LB, DB) bằng code. Thường đi cặp với Ansible (Terraform dựng máy, Ansible cấu hình máy).
>   - **Packer**: build **VM image** đồng nhất (immutable).
>   - **Helm, Kustomize**: đóng gói ứng dụng cho Kubernetes.
>   - **Argo CD, Flux** (GitOps): Kubernetes tự đồng bộ theo Git.
> - **Hai cách tiếp cận:**
>   - **Imperative** (mệnh lệnh): "chạy lệnh A, rồi B, rồi C", như script shell hay một phần Ansible.
>   - **Declarative** (khai báo): "trạng thái mong muốn là X", hệ thống **tự tìm cách** đạt tới X và **tự sửa** khi bị lệch. Ví dụ Terraform, Kubernetes.
>
>   Hướng của khóa học ("dùng tự động hóa có sẵn") chính là chuyển sang **declarative**.

---

## 💡 Ý chính

> - **Deployment = tự động hóa các bước thủ công.** Công cụ DevOps phổ biến: **Vagrant, Ansible, Chef, Puppet**.
> - Khóa học sẽ học **containers (Docker), cloud và Kubernetes**, và cách chúng giải quyết các thách thức của **application deployment, infrastructure deployment, operations**.
> - **Mục tiêu:**
>   - **Giảm thiểu** phần phải tự tự động hóa bằng công cụ DevOps.
>   - **Tận dụng tối đa** tự động hóa **có sẵn** của **Docker, Cloud, Kubernetes**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "how these tools can help us **overcoming** the challenges" | help us **overcome** the challenges | Sai ngữ pháp |
| "the out-of-box automation" | the **out-of-the-box** automation | Thành ngữ chuẩn |
| "and we specifically discussed what are the challenges related to application deployment infrastructure deployment, and operations" | …application deployment, infrastructure deployment and operations | Thiếu dấu phẩy |
