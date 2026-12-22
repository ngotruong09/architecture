# Bài 12: Hệ thống 3 tầng: chuyển từ application sang infrastructure

> Bài chuyển tiếp ngắn. Phần **application deployment** (VM, container, Dockerfile, [bài 06](06-single-component-deployment.md)–[11](11-dockerfile-layers-build.md)) đã bàn xong. Giờ chuyển sự chú ý sang **phần hạ tầng (infrastructure)** ([bài 03](03-infrastructure-deployment-challenges.md)).

---

## 1. Ví dụ: deploy một hệ thống 3 tầng (three-tier)

![Hạ tầng cho hệ thống ba tầng](images/12-01-three-tier-infrastructure.png)

<sub>Nguồn Mermaid: [images/12-01-three-tier-infrastructure.mmd](images/12-01-three-tier-infrastructure.mmd)</sub>

Hệ thống 3 tầng gồm **web application**, **service** và **database**. Các thành phần trong khung là **phần application deployment** đã thảo luận.

---

## 2. Các yêu cầu hạ tầng

| # | Yêu cầu | Giải thích |
|---|---|---|
| ① | **Host machines** | Phải có **máy chủ** để **chạy các thành phần ứng dụng** |
| ② | **Network** | **Kết nối các máy bằng mạng**, để **client bên ngoài** truy cập hệ thống **qua Internet**, và **các thành phần nội bộ** giao tiếp **với nhau** |
| ③ | **IP addresses** | Khi nối máy vào mạng, phải **cấp địa chỉ IP** cho **từng máy** |
| ④ | **Load balancers** | Có thể cần cho ứng dụng ([scalability/24](../scalability/24-load-balancer-basics.md)) |
| ⑤ | **Firewalls** | Có thể cần cho hệ thống ([security/13](../security/13-firewall-basics.md), [14](../security/14-firewall-network-zones.md)) |
| … | **Còn nhiều thứ khác** | Sẽ bàn **dần** trong các bài sau |

> Tạm thời dùng **hệ thống 3 tầng đơn giản** này làm điểm xuất phát để bàn về **yêu cầu hạ tầng**.

> **📝 Bổ sung, ngoài bài giảng:** trên cloud, các yêu cầu này ứng với những khối quen thuộc:
>
> | Yêu cầu | AWS | Azure | Kubernetes (bàn ở các bài sau) |
> |---|---|---|---|
> | Host machines | EC2 | Virtual Machines | **Node** |
> | Network + IP | **VPC**, subnet | **VNet**, subnet | Pod network (CNI), mỗi Pod một IP |
> | Load balancer | ELB (ALB/NLB) | Load Balancer / App Gateway | **Service**, **Ingress** |
> | Firewall | Security Group, NACL | NSG | **NetworkPolicy** |
>
> Cách chia subnet theo tầng (web, service, DB) chính là **network zones** ở [security/14](../security/14-firewall-network-zones.md).

---

## 💡 Ý chính

> - Hệ thống 3 tầng gồm **web app, service, database**. Phần này là **application deployment**, đã học.
> - **Infrastructure** cần:
>   - **host machines** để chạy các thành phần;
>   - **network** cho client ngoài (qua Internet) và các thành phần nội bộ;
>   - **IP address** cho từng máy;
>   - có thể cần **load balancer** và **firewall**;
>   - cùng nhiều thứ khác sẽ bàn dần.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**it's** deployment may look like this" | **its** deployment | Chính tả |
| "We may need **load balances**" | We may need **load balancers** | Nghe nhầm |
| "internal clients can communicate with each other" | internal **components** can communicate with each other | Dùng từ: ý là các thành phần nội bộ |
