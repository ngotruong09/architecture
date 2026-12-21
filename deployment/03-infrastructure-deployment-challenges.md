# Bài 03: Thách thức khi triển khai hạ tầng (Infrastructure Deployment)

> Nhóm thách thức **thứ hai** ([bài 01](01-deployment-challenges-intro.md)). Trước khi deploy ứng dụng ([bài 02](02-application-deployment-challenges.md)), cần có **hạ tầng** để deploy lên. Vì vậy, **trước khi lo application deployment**, phải lo **infrastructure deployment**.

---

## 1. Toàn cảnh hạ tầng cần chuẩn bị

```
                              HẠ TẦNG (INFRASTRUCTURE)
 ┌───────────────────────────────────────────────────────────────────────────────────────┐
 │ ① COMPUTE        CPU · RAM · DISK cho mọi tài nguyên tính toán                          │
 │ ② NETWORK        Định tuyến traffic ngoài · Firewall · Chứng chỉ TLS ·                  │
 │                  Internet access (egress) · Kết nối giữa các datacenter                │
 │ ③ LOAD BALANCER  Hardware LB (phía ngoài) · Software LB / client-side LB (nội bộ)      │
 │ ④ DISCOVERY      DNS · Discovery service                                               │
 │ ⑤ STORAGE        Image (container/VM) · Content · DB backup · Log files                │
 │ ⑥ KHÁC           Mail server (thông báo) · CDN (khách hàng toàn cầu)                    │
 └───────────────────────────────────────────────────────────────────────────────────────┘
       ▲ Tất cả KHÔNG liên quan tới chức năng ứng dụng, nhưng ứng dụng CẦN chúng để chạy
       ▲ Phải nhân lên cho NHIỀU MÔI TRƯỜNG: Dev · Test · Staging · Production
```

---

## 2. Chi tiết từng hạng mục

### ① Compute: năng lực máy chủ

Phải tính **năng lực (capacity)** và **cấu hình (configuration)** của máy chủ sẽ host hệ thống:

| Tài nguyên | Câu hỏi |
|---|---|
| **CPU** | Bao nhiêu core, loại gì? |
| **RAM** | Bao nhiêu GB? |
| **Disk** | Dung lượng, tốc độ (SSD/HDD), IOPS? |

Áp dụng cho **mọi tài nguyên tính toán (compute resources)** cần để host hệ thống.

### ② Network

| Vấn đề | Giải thích | Đã học ở |
|---|---|---|
| **Định tuyến traffic từ bên ngoài** | Traffic từ Internet đi vào hệ thống thế nào? | [scalability/29: DNS LB](../scalability/29-dns-load-balancing.md) |
| **Bảo vệ bằng firewall** | Bảo mật ứng dụng qua firewall | [security/13](../security/13-firewall-basics.md), [14](../security/14-firewall-network-zones.md) |
| **Chứng chỉ** | Đặt **chứng chỉ** để bật **TLS** | [security/12: TLS termination](../security/12-tls-termination-in-practice.md) |
| **Internet access** | **Cấp quyền ra Internet** cho những ứng dụng **cần nó** | |
| **Kết nối giữa các datacenter** | Mạng giữa các datacenter được duy trì thế nào? | [reliability/17](../reliability/17-datacenter-redundancy.md), [scalability/31](../scalability/31-active-active-multi-region-data-sync.md) |

→ Phải có **kế hoạch** cho tất cả.

### ③ Load balancers

Phải nghĩ tới **năng lực** và **loại** load balancer sẽ dùng ([scalability/27](../scalability/27-hardware-vs-software-load-balancers.md)):

```
   Internet ─── traffic CAO NHẤT ───► [ HARDWARE LB ]  ← ứng dụng hướng ra ngoài
                                            │
                    ┌───────────────────────┼────────────────────────┐
                    ▼                       ▼                        ▼
             [SW LB] Service A       [SW LB] Service B        client-side LB  Service C
             (nhiều SW LB — mỗi service một cái → SỐ LƯỢNG RẤT LỚN, cần chiến lược quản lý)
```

| Loại | Thường dùng cho |
|---|---|
| **Hardware load balancer** | **Ứng dụng hướng ra ngoài (externally facing)**, nơi **traffic từ Internet lớn nhất** |
| **Software load balancer** hoặc **client-side load balancing** | Cân bằng tải **giữa các thành phần service** riêng lẻ bên trong ([scalability/25](../scalability/25-discovery-service-client-side-lb.md)) |

- Khi dùng software LB và có **nhiều service**, **số lượng LB sẽ rất lớn**.
- → Cũng cần **chiến lược** cho software LB.

### ④ Discovery

| Câu hỏi | Cơ chế |
|---|---|
| **Hệ thống** được tìm thấy từ bên ngoài thế nào? | **DNS** |
| **Các ứng dụng** tìm thấy nhau thế nào? | **DNS** hoặc **discovery service** ([scalability/25](../scalability/25-discovery-service-client-side-lb.md), [26](../scalability/26-discovering-load-balancers.md)) |

### ⑤ Storage

| Lưu cái gì | Câu hỏi |
|---|---|
| **Image** của **container** và **virtual machine** | Lưu ở đâu? *(Bổ sung: container registry như Harbor, Docker Hub, ECR, ACR; kho VM image)* |
| **Content** của ứng dụng | Ảnh, tài liệu, file người dùng… lưu ở đâu? *(Bổ sung: object storage như S3, MinIO, Azure Blob)* |
| **Backup** của database | Đặt ở đâu? ([reliability/30](../reliability/30-database-recovery-cold-backup.md)) |
| **Log files** để phân tích | Đặt ở đâu? ([bài 02](02-application-deployment-challenges.md)) |

### ⑥ Các thành phần khác

| Thành phần | Dùng để |
|---|---|
| **Mail server** | Gửi **thông báo** tới khách hàng |
| **CDN** (Content Delivery Network) | Nếu có **khách hàng toàn cầu** và cần **phân phối nội dung khắp thế giới** ([system-performance/30](../system-performance/30-caching-architecture.md)) |

> 🎯 Có **rất nhiều thứ** thuộc về hạ tầng, **không liên quan gì tới chức năng ứng dụng**, nhưng **bắt buộc phải có** để ứng dụng deploy được **lên trên** hạ tầng đó.

---

## 3. Hai yêu cầu chung

### 3.1. Đủ năng lực, và scale được

Phải **cấp phát (provision) đủ năng lực hạ tầng**, để hệ thống:
- **hoạt động đầy đủ**;
- **scale được** khi cần.

### 3.2. Nhiều môi trường khác nhau

Phải **phân bổ** năng lực hạ tầng cho **nhiều loại môi trường**:

```
   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
   │ DEVELOPMENT  │──►│   TESTING    │──►│   STAGING    │──►│  PRODUCTION  │
   │ phát triển   │   │  kiểm thử    │   │ chuẩn bị     │   │ chạy thật    │
   │              │   │              │   │ bàn giao     │   │              │
   └──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘
        mỗi môi trường cần MỘT BỘ HẠ TẦNG riêng (quy mô có thể khác nhau)
```

- **Mỗi môi trường** cần **một bộ hạ tầng riêng**.
- → Cần **chiến lược** giúp **dễ dàng cấp phát** các môi trường khác nhau này.

---

> **📝 Bổ sung, ngoài bài giảng: "chiến lược" ngày nay là gì?**
>
> | Vấn đề trong bài | Giải pháp hiện đại |
> |---|---|
> | Dựng hạ tầng cho nhiều môi trường một cách **nhất quán, lặp lại được** | **Infrastructure as Code**: **Terraform/OpenTofu**, Pulumi, CloudFormation, Bicep. Cùng một mã, chỉ khác **biến** theo môi trường. Tránh **configuration drift** (các môi trường dần lệch nhau do sửa tay) |
> | Cấu hình bên trong máy (cài gói, cấu hình OS) | **Ansible**, Chef, Puppet, hoặc **immutable image** (Packer build VM image, Dockerfile build container image) |
> | Hàng trăm software LB, discovery, chứng chỉ nội bộ | **Kubernetes** lo sẵn: `Service` (LB nội bộ + DNS discovery), `Ingress`/Gateway API, **cert-manager** (tự cấp và gia hạn chứng chỉ). Đây là lý do module này **dồn trọng tâm vào Kubernetes** ([bài 00](00-overview.md)) |
> | Năng lực đủ dùng và scale được | **Cloud** + **auto scaling** ([scalability/32](../scalability/32-auto-scaling.md)). Trên Kubernetes có HPA và cluster autoscaler |
> | Hardware LB phía ngoài | Trên cloud thường thay bằng **LB được quản lý** (AWS ALB/NLB, Azure Load Balancer/Application Gateway). On-premises vẫn dùng F5, Citrix ADC… hoặc software như HAProxy, NGINX, Envoy |
> | Mail server tự vận hành | Thường dùng **dịch vụ gửi email** (Amazon SES, SendGrid…) để đảm bảo khả năng gửi tới hộp thư (SPF, DKIM, DMARC) |
> | Môi trường dev/test tốn chi phí | **Môi trường tạm thời (ephemeral environments)**: dựng tự động cho mỗi pull request rồi xóa. Có thể **tắt** môi trường không-production ngoài giờ |
>
> **Lưu ý về staging:** staging nên **giống production nhất có thể** (cùng IaC, cùng phiên bản, cấu hình tương tự). Dữ liệu dùng ở đây thì **không được** là dữ liệu thật chưa che giấu (masking), nhất là dữ liệu cá nhân khách hàng ([security/33](../security/33-data-at-rest-security.md)).

---

## 💡 Ý chính

> - **Trước khi deploy ứng dụng, phải có hạ tầng.** Infrastructure deployment gồm:
>   - **Compute**: năng lực và cấu hình **CPU, RAM, disk**.
>   - **Network**: định tuyến traffic ngoài, **firewall**, **chứng chỉ TLS**, cấp **Internet access** cho ứng dụng cần, kết nối **giữa các datacenter**.
>   - **Load balancer**:
>     - **hardware LB** cho ứng dụng **hướng ra ngoài** (traffic lớn nhất);
>     - **software LB / client-side LB** cho service **nội bộ**, với số lượng rất lớn nên cần chiến lược.
>   - **Discovery**: **DNS** hoặc **discovery service**.
>   - **Storage**: **image** container/VM, **content**, **backup DB**, **log files**.
>   - **Mail server**, **CDN** (khách hàng toàn cầu).
> - Những thứ này **không liên quan tới chức năng** nhưng **bắt buộc** để ứng dụng chạy.
> - Phải **cấp đủ năng lực** để hệ thống hoạt động và **scale** khi cần.
> - Phải **nhân bản** hạ tầng cho **Dev, Test, Staging, Production**, và cần **chiến lược** để cấp phát các môi trường này **dễ dàng**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**DISC** is going to have" | **disk** | Viết sai chính tả |
| "where the traffic is highest **within our internet**" | where the traffic **from the internet** is highest | Dùng từ sai |
| "**For our applications to load balance our** individual service components" | **To load balance our** individual service components | Nói vấp |
| "Before we can deploy our application on our system, we need an infrastructure on which we can deploy our system" | Before we can deploy our **application**, we need an infrastructure on which to deploy it | Lặp "system" gây khó hiểu |
| "**Where** we are going to host the content" | **Where are** we going to host the content? | Thiếu đảo ngữ câu hỏi |
