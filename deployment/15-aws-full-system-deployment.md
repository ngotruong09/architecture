# Bài 15: Triển khai toàn bộ hệ thống trên AWS: vì sao nên dùng Cloud

> Sau [bài 14](14-cloud-infrastructure-as-code.md) (IaC trên cloud), bài này xem **toàn bộ hệ thống ví dụ** được deploy **trên AWS bằng các công nghệ của AWS**, đồng thời liệt kê **lý do** nên dùng cloud.
>
> - **Hệ thống mới**: có **mọi lý do** để **bắt đầu trên cloud**.
> - **Hệ thống đang có**: có **vô số lý do** để **chuyển (migrate)** lên cloud.

---

## 1. Kiến trúc hệ thống ví dụ trên AWS

```
                               Khách hàng toàn cầu
                                       │
               ┌───────────────────────┼─────────────────────────┐
               ▼                       ▼                         ▼
       Route 53 (DNS)        CloudFront (CDN: ảnh, video)   Internet
               │                       │
               ▼                       ▼
   ┌────────────────────────── VPC (virtual network) ─────────────────────────────┐
   │   Elastic Load Balancer (managed)                                            │
   │        │                                                                     │
   │        ▼                                                                     │
   │   Web App  [EC2]  (hoặc Elastic Beanstalk: PaaS)                              │
   │        │                                                                     │
   │        ▼                                                                     │
   │   Amazon API Gateway (gateway cho microservices)                             │
   │        │                                                                     │
   │   ┌────┴─────────────┬───────────────────┬──────────────────┐                │
   │   ▼                  ▼                   ▼                  ▼                │
   │ Order Svc [EC2]  Catalog Svc [EC2]  Inventory Svc [EC2]  (Lambda: serverless)│
   │   │   │               │                   │                                  │
   │   │   └──► Amazon SQS (queue) ──► ...     │                                  │
   │   ▼                   ▼                   ▼                                  │
   │ Amazon RDS        ElastiCache        DynamoDB (NoSQL)                        │
   │ (relational,      (cache)                                                    │
   │  managed backup,                                                             │
   │  read replicas)                                                              │
   │                                                                              │
   │ Amazon SNS (email / thông báo)      Amazon S3 (backup, content, file lớn)    │
   └──────────────────────────────────────────────────────────────────────────────┘
          Logging & Monitoring (CloudWatch) — tự động cho managed services, gắn thêm cho EC2
```

---

## 2. Lý do ①: **Compute capacity**, máy ảo theo nhu cầu

| Đặc điểm | Giải thích |
|---|---|
| **On-demand** | Lấy máy ảo **rất dễ**, **theo nhu cầu**, **không cần cam kết trước** |
| **Trả lại khi xong** | Dùng xong thì **trả lại**, nên **dùng bao nhiêu trả bấy nhiêu** (pay for what you use) |
| **Toàn cầu** | Khởi tạo VM ở **hầu như bất kỳ vị trí nào trên thế giới**. Có **nhiều vị trí**, nên **rất dễ** hỗ trợ ứng dụng ở **nhiều nơi** |

**Trong ví dụ:** các **service** và **web application** dùng **Amazon EC2** (**Elastic Compute Cloud**), dịch vụ để **khởi tạo máy ảo mới** khi cần. EC2 thuộc loại **Infrastructure as a Service (IaaS)**.

### Các mô hình dịch vụ cloud

```
  Bạn tự quản lý ▓   Cloud quản lý ░

                IaaS (EC2)      PaaS (Elastic Beanstalk)   Serverless / FaaS (Lambda)
  Ứng dụng      ▓▓▓▓▓▓▓▓        ▓▓▓▓▓▓▓▓                   ▓▓ (chỉ FUNCTION)
  Runtime       ▓▓▓▓▓▓▓▓        ░░░░░░░░                   ░░░░░░░░
  Scale, deploy ▓▓▓▓▓▓▓▓        ░░░░░░░░                   ░░░░░░░░
  OS            ▓▓▓▓▓▓▓▓        ░░░░░░░░                   ░░░░░░░░
  Máy ảo        ░░░░░░░░        ░░░░░░░░                   ░░░░░░░░
  Phần cứng     ░░░░░░░░        ░░░░░░░░                   ░░░░░░░░
```

| Mô hình | Ví dụ AWS | Bạn làm gì | Cloud làm gì |
|---|---|---|---|
| **IaaS** | **EC2** | **Thuê máy ảo**, tự deploy code web app lên | Cung cấp máy ảo |
| **PaaS** | **AWS Elastic Beanstalk** | **Không thuê máy**. Chỉ **giao file WAR / web application** cho AWS | **Host**, **scale**, **deploy**, **khởi động lại** khi sập, **giám sát**, **cung cấp log**. Đây là dịch vụ **fully managed** |
| **Serverless compute** | **AWS Lambda** *(bổ sung tên)* | **Không cần đóng gói** thành web app hay web service. Chỉ **giao các function** | **Thực thi function** mỗi khi **có request** tới |
| **SaaS** | (vd: Gmail, Salesforce, Microsoft 365) | Chỉ **dùng phần mềm** | Mọi thứ |

> → **Lý do lớn** để lên cloud: cloud cung cấp **dịch vụ được quản lý hoàn toàn (fully managed services)**.

---

## 3. Lý do ②: **Virtual network** và kết nối toàn cầu

| Tính năng | Giải thích |
|---|---|
| **Mạng ảo** | Chỉ cần **kiến thức mạng rất cơ bản**, **ai cũng tạo được mạng trong vài phút**. **Dễ và tiện** |
| **Mạng và kết nối toàn cầu** | Kết nối **Internet nhanh, tin cậy**, có **điểm truy cập toàn cầu** |
| **Firewall** | **Tạo trong vài phút** |
| **DNS** (**Route 53**) | Dùng được cho cả **client bên ngoài** lẫn **client nội bộ** ([scalability/29](../scalability/29-dns-load-balancing.md)) |
| **Load balancer** | Được cloud **quản lý hoàn toàn**, **tạo trong vài phút** |
| **CDN** (**Amazon CloudFront**) | Phân phối **nội dung tĩnh** (vd: catalog có **nhiều ảnh, video**) tới **khách hàng toàn cầu** |

---

## 4. Lý do ③: **Fully managed services**

**Một trong những lý do lớn nhất** để chuyển lên (hoặc bắt đầu trên) cloud: **bất kỳ cloud nào** cũng cung cấp **dịch vụ quản lý hoàn toàn**.

| Dịch vụ AWS | Vai trò trong hệ thống | Đã học ở |
|---|---|---|
| **Amazon SQS** (Simple Queue Service) | **Message queue** | [scalability/15](../scalability/15-asynchronous-processing.md) |
| **Amazon SNS** (Simple Notification Service) | Gửi **email** và **thông báo** khác tới khách hàng | |
| **Amazon S3** (Simple Storage Service) *(bổ sung tên)* | Lưu **file dữ liệu lớn** như **backup**, **content**. Quản lý hoàn toàn | [reliability/30](../reliability/30-database-recovery-cold-backup.md) |
| **Amazon API Gateway** | **Gateway** cho **microservices** | [scalability/14](../scalability/14-services-and-gateway.md) |
| **Amazon ElastiCache** | **Cache** đối tượng | [scalability/17](../scalability/17-caching-for-scalability.md) |
| **Amazon RDS** (Relational **Database** Service) | **Cơ sở dữ liệu quan hệ** | [scalability/11](../scalability/11-database-replication.md) |
| **Amazon DynamoDB** | **NoSQL** của Amazon | [scalability/41](../scalability/41-nosql-kafka-extreme-scalability.md) |

### Database được quản lý hoàn toàn

Dù là **RDBMS** hay **NoSQL**, Amazon **quản lý hoàn toàn**:
- **Không phải tự lo** **backup**.
- **Không phải tự dựng** **read replica** hay **bản sao dự phòng (secondary)**.
- → AWS **tự động làm**, ta chỉ cần **bật vài tùy chọn**.

### Logging & Monitoring

- **Mọi thành phần** của **mọi hệ thống** đều cần **giám sát** và **ghi log** ([bài 04](04-operations-challenges.md)).
- Cloud làm việc này **tự động** cho **mọi dịch vụ fully managed**.
- Có thể **dễ dàng gắn** dịch vụ logging và monitoring của cloud vào **cả dịch vụ không fully managed**, như **EC2**.

---

## 5. Kết luận

> Cloud có **rất nhiều lựa chọn** để dựng **một hệ thống hoàn chỉnh**:
> - **Bạn** tập trung vào **phát triển và xây dựng** hệ thống của mình.
> - **Cloud** lo **toàn bộ hạ tầng** cần thiết để hỗ trợ hệ thống.

---

> **📝 Bổ sung, ngoài bài giảng: bảng tương đương giữa các cloud**
>
> | Chức năng | AWS | Azure | Google Cloud |
> |---|---|---|---|
> | Máy ảo (IaaS) | EC2 | Virtual Machines | Compute Engine |
> | PaaS web app | Elastic Beanstalk | App Service | App Engine / Cloud Run |
> | Serverless function | Lambda | Azure Functions | Cloud Run functions |
> | Kubernetes managed | EKS | AKS | GKE |
> | Mạng ảo | VPC | VNet | VPC |
> | DNS | Route 53 | Azure DNS | Cloud DNS |
> | CDN | CloudFront | Azure Front Door / CDN | Cloud CDN |
> | Load balancer | ELB (ALB/NLB) | Load Balancer / App Gateway | Cloud Load Balancing |
> | Queue | SQS | Service Bus / Storage Queue | Pub/Sub |
> | Thông báo / email | SNS, **SES** | Notification Hubs, Communication Services | (bên thứ ba) |
> | Object storage | S3 | Blob Storage | Cloud Storage |
> | API gateway | API Gateway | API Management | API Gateway / Apigee |
> | Cache | ElastiCache | Azure Cache for Redis | Memorystore |
> | RDBMS managed | RDS, Aurora | Azure SQL, Database for PostgreSQL/MySQL | Cloud SQL, AlloyDB |
> | NoSQL | DynamoDB | Cosmos DB | Firestore, Bigtable |
> | Logging & Monitoring | **CloudWatch**, X-Ray | Azure Monitor, App Insights | Cloud Logging / Monitoring |
>
> *Lưu ý:* **SNS** gửi được email nhưng chủ yếu dùng cho **thông báo hệ thống / pub-sub**. Email **gửi tới khách hàng** (xác nhận đơn hàng, marketing) thường dùng **Amazon SES** (Simple Email Service).

> **📝 Bổ sung, ngoài bài giảng: cái giá của cloud, cân nhắc trước khi chuyển**
>
> | Cân nhắc | Giải thích |
> |---|---|
> | **Vendor lock-in** | Càng dùng nhiều dịch vụ **đặc thù** (DynamoDB, SQS, Lambda) thì càng **khó chuyển** sang cloud khác. Có thể giảm bằng: dùng chuẩn mở (PostgreSQL, Kafka, Kubernetes), lớp trừu tượng trong code |
> | **Chi phí ở quy mô lớn** | "Trả theo dùng" rẻ khi nhỏ hoặc biến động. Với tải **lớn và ổn định**, chi phí có thể **vượt** tự vận hành. Cần **Reserved Instances / Savings Plans**, rightsizing, **FinOps**. Chi phí **truyền dữ liệu ra ngoài (egress)** hay bị bỏ quên |
> | **Fully managed ≠ không còn trách nhiệm** | Vẫn phải tự lo **cấu hình đúng**, **phân quyền IAM**, **mã hóa**, **thiết kế HA** (vd: bật Multi-AZ cho RDS). Mô hình **shared responsibility** ([bài 14](14-cloud-infrastructure-as-code.md)) |
> | **Giới hạn của managed service** | Ít quyền tùy chỉnh (không SSH vào RDS, giới hạn phiên bản, tham số) |
> | **Tuân thủ và vị trí dữ liệu** | Một số ngành (tài chính, bảo hiểm, y tế) và quốc gia có quy định **dữ liệu phải lưu ở đâu**, **ai được truy cập**. Cần tham vấn bộ phận **pháp chế / tuân thủ** trước khi đưa dữ liệu lên cloud |
> | **Kỹ năng** | Cloud **đơn giản hóa phần cứng** nhưng thêm **độ phức tạp mới**: IAM, networking cloud, tối ưu chi phí, kiến trúc đa vùng |
>
> **Chiến lược migrate phổ biến (các chữ "R"):**
> - **Rehost** (lift-and-shift: chuyển nguyên VM lên EC2);
> - **Replatform** (đổi nhẹ, vd: tự quản DB sang RDS);
> - **Refactor** (viết lại theo cloud-native, vd: Lambda, container);
> - **Repurchase** (chuyển sang SaaS);
> - **Retain** (giữ on-prem);
> - **Retire** (bỏ).
>
> Nhiều tổ chức chọn **hybrid cloud** (on-prem + cloud) hoặc **multi-cloud**.

---

## 💡 Ý chính

> - **Hệ thống mới:** có mọi lý do để **bắt đầu trên cloud**. **Hệ thống cũ:** vô số lý do để **migrate**.
> - **Compute:**
>   - VM **theo nhu cầu**, **không cam kết**, **trả lại khi xong** (**trả theo dùng**), **ở khắp thế giới**.
>   - **EC2** là **IaaS**.
>   - Ngoài ra có **PaaS** (**Elastic Beanstalk**: chỉ giao WAR, AWS lo host/scale/deploy/khởi động lại/giám sát/log) và **Serverless** (chỉ giao **function**, cloud chạy khi có request).
> - **Network:**
>   - mạng ảo **tạo trong vài phút**, kiến thức cơ bản là đủ;
>   - **kết nối toàn cầu** nhanh, tin cậy;
>   - **firewall**, **DNS (Route 53)**, **load balancer** managed;
>   - **CDN (CloudFront)** cho nội dung tĩnh.
> - **Fully managed services:**
>   - **SQS** (queue), **SNS** (thông báo), **S3** (backup/content);
>   - **API Gateway**, **ElastiCache**;
>   - **RDS** và **DynamoDB**: backup, read replica tự động, chỉ cần bật tùy chọn;
>   - **Logging & Monitoring** tự động, gắn được cả cho EC2.
> - → **Bạn tập trung xây hệ thống, cloud lo toàn bộ hạ tầng.**

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "a **Full fledge** system" | a **full-fledged** system | Thành ngữ chuẩn |
| "we have deployed **out,** web application code on" | we have deployed **our** web application code on | Nghe nhầm |
| "**Amazon Beanstalk** service" | **AWS Elastic Beanstalk** | Tên dịch vụ đúng |
| "we just hand over our **web archival**" | we just hand over our **web archive (WAR)** | Nghe nhầm |
| "worry about packaging **and** application" | packaging **an** application | Nghe nhầm |
| "whenever **at aggress** comes" | whenever **a request** comes | Nghe nhầm |
| "**infrastructural service**, platform as a service… provided by **an E-cloud**" | **infrastructure as a service**, platform as a service… provided by **a cloud** | Nghe nhầm |
| "firewalls, we can **clear** on cloud" | firewalls, we can **create** on cloud | Nghe nhầm |
| "We get **load balances**" | We get **load balancers** | Nghe nhầm (lỗi lặp lại) |
| "it is **call** Amazon **Cloudfront**" | it is **called** Amazon **CloudFront** | Ngữ pháp + tên riêng |
| "this is for content management" | **Amazon S3** (Simple Storage Service), dùng cho content và backup | Giảng viên **không nêu tên** dịch vụ |
| "Amazon RDS, Relational **Data** Service" | Relational **Database** Service | Tên đúng |
| "which is **Amazon provider**, NoSQL databases" | which is **Amazon's** NoSQL database | Nghe nhầm |
| "whether they are **DBMS** or NoSQL" | **RDBMS** or NoSQL | Thiếu "R" |
| "for establishing **reader application**" | for establishing **read replicas** | Nghe nhầm |
| "fully **manage** service" | fully **managed** service | Thiếu "d" |
| "we can easily **hookup**" | we can easily **hook up** | Động từ viết rời |
| "Logging and Monitoring" | (bổ sung tên) **Amazon CloudWatch** | Giảng viên không nêu tên dịch vụ |
