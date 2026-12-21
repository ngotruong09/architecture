# Bài 14: Web front-end trên Cloud (AWS & Google Cloud)

> Đến đây ta đã bàn cách **xây web front-end từ góc nhìn phía server**, cùng **mọi giải pháp/sản phẩm** cần cho việc đó (Apache, NGINX, Jetty, Spring, Node.js…). Bài này xem **các giải pháp tương ứng trên cloud**: những dịch vụ **có lợi thế so với sản phẩm on-premises**, của **hai nhà cung cấp phổ biến**: **AWS** và **Google Cloud**.

---

## 1. Sản phẩm on-premises vẫn chạy được trên cloud, nhưng…

- **Mọi giải pháp/sản phẩm** đã bàn **đều dùng được trên môi trường cloud**.
- Ta bàn chúng trong **bối cảnh on-premises**, nhưng chúng **cũng deploy được trên cloud**, **đặc biệt** nếu dùng cloud theo mô hình **Infrastructure as a Service (IaaS)**.
- Tuy nhiên, **một số giải pháp có sẵn trên cloud** mà ta **phải biết**, vì chúng **có lợi thế so với sản phẩm on-premises**.

---

## 2. Lợi ích chung của dịch vụ cloud (managed services)

Lên cloud, ta có **các dịch vụ được quản lý sẵn (managed services)**. Lợi ích chung:

| # | Lợi ích | Chi tiết |
|---|---|---|
| ① | **Giải pháp đã được "tôi luyện" (hardened)** | Ví dụ một dịch vụ **host static content**: vì dịch vụ đã **được dùng trên cloud rất lâu**, nó **thực sự vững chắc**. **Hầu như không còn lỗi**, và **đầy đủ tính năng** |
| ② | **Deploy tự động** | **Mọi việc deploy** đều **tự động**. Có trường hợp, ví dụ **giải pháp lưu trữ (storage)**, **chẳng có gì phải deploy**, chỉ cần **lưu nội dung lên đó** |
| ③ | **Xây để scale** (built for scale) | Mọi giải pháp cloud **được xây để scale** |
| ④ | **Độ tin cậy có sẵn** (inherent reliability) | Dù là **server host trên cloud** hay **giải pháp lưu trữ**, đều có **nhiều bản sao (replica)** đảm bảo **dữ liệu an toàn** |
| ⑤ | **Triển khai toàn cầu** (global deployment) | Xem mục dưới |

> Mỗi giải pháp cloud phải **bàn riêng**, nhưng đây là **những đặc điểm chung** của **bất kỳ giải pháp cloud nào**.

### Triển khai toàn cầu

```
        ┌──────── GLOBAL NETWORK của nhà cung cấp cloud ────────┐
        │                                                       │
   CHÂU MỸ ◄──────────────── CHÂU Á (region deploy) ──────────► CHÂU ÂU
   (khách hàng)                                                (khách hàng)
        │                                                       │
        └──── giải pháp cloud giúp phục vụ HIỆU QUẢ khách ở xa ──┘
```

- **Deploy ở bất cứ đâu** trên thế giới: **châu Á**, **châu Âu**, **châu Mỹ**, tùy ý. Thực tế còn **deploy được ở nhiều nơi cùng lúc**.
- Giả sử deploy ở **một region** (vd **châu Á**) nhưng **khách hàng toàn cầu**, cần **phục vụ hiệu quả** cả khách **ở châu Âu và châu Mỹ** → **trên cloud có sẵn giải pháp** làm được việc đó.
- **Không phải** on-premises **không xây được** giải pháp toàn cầu. Nhưng vì cloud **đã có sẵn global network** và **hiện diện toàn cầu**:

| Lợi thế của cloud | Lý do |
|---|---|
| **Rất hiệu quả về chi phí** khi làm giải pháp toàn cầu | Hạ tầng toàn cầu **đã có sẵn** |
| **Performance tốt hơn rất nhiều** | Nhờ **global network** của nhà cung cấp |

---

## 3. Kiến trúc web front-end trên cloud

```
                                   DNS
                       ┌────────────┴─────────────┐
                       ▼                          ▼  (dynamic data không cần cache:
                     CDN                             user kết nối THẲNG LB)
            ┌──────────┴────────────┐             │
            ▼ static                ▼ dynamic     │
  ┌──────────────────┐     ┌─────────────────────┐│
  │  CLOUD STORAGE   │     │  L7 LOAD BALANCER   │◄┘
  │  (S3 / GCS)      │     │  (AWS ALB /         │
  │  static content  │     │   Google external   │
  └──────────────────┘     │   HTTP LB)          │
            ▲              └──────────┬──────────┘
            │  (CDN có thể đi THẲNG   │ route theo URL
            │   tới storage, hoặc     ▼
            │   qua load balancer)  ┌──────────────────────────────────┐
                                    │  WEB APPLICATION                 │
                                    │  (Elastic Beanstalk / App Engine)│
                                    └──────────────┬───────────────────┘
                                                   ▼
                                    ┌──────────────────────────────────┐
                                    │  INTERNAL LB (ALB / NLB /        │
                                    │  Google internal HTTP LB / NLB)  │
                                    └──────────────┬───────────────────┘
                                                   ▼
                                           INTERNAL SERVICES
```

Bài này **điểm qua ngắn gọn** các giải pháp; **một số** sẽ được **bàn kỹ hơn** ở các bài sau.

| Thành phần | AWS | Google Cloud |
|---|---|---|
| **CDN** | CDN có sẵn (CloudFront) | CDN có sẵn (Cloud CDN) |
| **L7 load balancer** (route theo URL) | **Application Load Balancer** | **External HTTP Load Balancer** |
| **LB cho internal service**, route theo HTTP | **Application Load Balancer** | **Internal HTTP Load Balancer** |
| **LB cho internal service**, chỉ pass-through | **Network Load Balancer** | **Network Load Balancer** |
| **Cloud storage** | **Simple Storage Service (S3)** | Cloud Storage |
| **Managed service cho web container / app server** | **Elastic Beanstalk** | **App Engine** |

---

## 4. CDN

| Môi trường | Giải pháp CDN |
|---|---|
| **On-premises** | Các nhà cung cấp **chuyên về CDN** như **Akamai**, có **global network** |
| **AWS / Google Cloud** | Cung cấp **CDN có sẵn (out of the box)**, **sẵn sàng tích hợp với backend** |

- Với CDN của cloud, **phần tích hợp đã có sẵn**. Chỉ cần **cấu hình một chút**, **rất dễ deploy và vận hành**.
- → Làm giải pháp trên cloud thì **có sẵn CDN**.

---

## 5. Load balancer

### Tính năng hấp dẫn ①: Health check

```
                         ┌──► Backend A, instance 1  ✅ alive  ──► nhận request
   LOAD BALANCER ────────┼──► Backend A, instance 2  ❌ dead   ──► KHÔNG route tới
   (health check theo    ├──► Backend B, instance 1  ✅ alive  ──► nhận request
    tiêu chí ta đặt)     └──► Backend B, instance 2  ✅ alive  ──► nhận request
```

- Cloud có **nhiều loại load balancer**, đi kèm **rất nhiều tính năng hấp dẫn**.
- Có thể **cấu hình health check** tới backend, kiểm tra **backend còn sống (alive) hay không**:
  - backend **còn sống** → **route request** tới nó,
  - backend **không còn sống** → **không route** request tới nó.
- Có thể cấu hình **nhiều backend**, **mỗi backend nhiều instance**, và load balancer kiểm tra **từng backend còn sống không**.
- Có thể **đặt tiêu chí** để **định nghĩa thế nào là một backend còn sống**. Mọi cấu hình đó **đều làm được**.

> Xem thêm: [các phương pháp health check](../reliability/20-health-check-methods.md).

### Tính năng hấp dẫn ②: High availability có sẵn

| On-premises | Cloud |
|---|---|
| Thường phải **cài 2 load balancer**: **primary** và **secondary** | **High availability đã có sẵn** |
| Phải **tự thiết lập high availability** giữa chúng, để khi **primary sập** thì **secondary tiếp quản** | **Không phải làm gì cả**. **Tích hợp sẵn (built in)**, có **out of the box** |

> Đây là **những tiện lợi rất lớn** có sẵn khi dùng giải pháp cloud. Xem thêm: [redundancy cho load balancer](../reliability/15-redundancy-load-balancers.md), [phục hồi load balancer](../reliability/27-load-balancer-recovery.md).

### Các loại load balancer

#### L7: phân phối theo NỘI DUNG request

- Muốn **phân phối traffic theo bản chất của request**, ví dụ:
  - request **static content** → **cloud storage**,
  - request **dynamic content** → **web application**.
- Tức là **chia request theo loại nội dung** nó yêu cầu, **chính xác hơn** là **theo URL của request**.
- Khi đó dùng **Application Load Balancer** của **AWS** hoặc **External HTTP Load Balancer** của **Google**.
- Đây là **load balancer layer 7**: chúng **xem được nội dung request** và **route request dựa trên đó**.

> Xem thêm: [tính năng của L7 load balancer](../scalability/28-l7-load-balancer-features.md).

#### Load balancer cho internal service

| Nhu cầu | AWS | Google |
|---|---|---|
| **Route theo HTTP** (thông minh, theo URL) | **Application Load Balancer** | **Internal HTTP Load Balancer** |
| **Chỉ load balancing**, **không xem nội dung request**, request **đi xuyên qua (pass-through)**, **thậm chí không phải proxy**, cứ **đi thẳng** tới **một instance** của backend | **Network Load Balancer** | **Network Load Balancer** |

> → Cloud có **nhiều loại load balancer** khác nhau.

---

## 6. Cloud storage (AWS S3)

- Một giải pháp **rất hấp dẫn** khác trên cloud là **cloud storage**. Trên AWS gọi là **Simple Storage Service**, hay **S3**.

| Đặc điểm | Chi tiết |
|---|---|
| **Tự động replicate** | **Mọi static data** lưu trên cloud storage **được replicate tự động**. **Có thể replicate qua nhiều châu lục** nếu muốn |
| **Độ tin cậy rất cao** | Nội dung **thực sự không thể mất** |
| **Load balancing có sẵn** | Vì được replicate trên **rất nhiều instance**, khi **nhiều client** cần static data, họ có **nhiều instance** để kết nối và lấy nội dung. **Toàn bộ load balancing** đó **đã tích hợp sẵn** |
| **Tự nhân bản nội dung "nóng"** | Nếu **một ảnh JPEG** được **rất nhiều khách tải về**, dịch vụ có thể **tự động replicate nó lên nhiều server**. Tất cả **đã tích hợp sẵn** |

---

## 7. CDN lấy nội dung từ đâu?

| Loại nội dung | CDN trỏ tới | Ghi chú |
|---|---|---|
| **Static** (vd ảnh) | **Qua load balancer**, hoặc **trỏ thẳng tới cloud storage** | Sơ đồ minh họa CDN lấy ảnh **qua load balancer**, nhưng CDN **có thể trỏ thẳng** tới dịch vụ storage |
| **Dynamic** | **Load balancer đứng trước web application** | Thường **không lưu dynamic content trên CDN**, **vì nó động** |

### Khi nào cache dynamic content trên CDN?

- **Có một số dynamic content có "tuổi thọ" nhất định**: ví dụ nó **trở nên cũ (stale)** sau **2 phút, 5 phút**, hay thậm chí **30 giây**.
- Khi đó **vẫn đáng** lưu nó trên CDN, tức **cache nó ở đâu đó** → **lưu trên CDN**.
- **Nếu không muốn cache dynamic data ở đâu cả** → **user kết nối thẳng tới load balancer**.
- **Tất cả** được **điều phối qua DNS**.

> 🎯 Điểm chính: **CDN không nhất thiết phải kết nối tới load balancer**. Nó **có thể truy cập thẳng dịch vụ storage**. **Tất cả phụ thuộc vào cấu hình**.

---

## 8. Managed service cho application server / web container

| Cloud | Managed service |
|---|---|
| **AWS** | **Elastic Beanstalk** |
| **Google** | **App Engine** |

- Mọi nhà cung cấp cloud đều có **managed service** cho **application server / web container**.
- Đi kèm **rất nhiều tự động hóa**, giúp **deploy giải pháp lên cloud rất dễ**, dù **từ môi trường local tại chỗ** hay **môi trường trên cloud**, **không quan trọng**.

| Tính năng có sẵn | Chi tiết |
|---|---|
| **Auto scaling** | **Tùy tải**, số instance **tự tăng hoặc giảm** |
| **Reliability** | **Khi một instance sập**, **chính cloud** sẽ **dựng instance khác** thay thế |

### So với tự triển khai

| Tự triển khai (trên cloud dạng IaaS **hoặc** on-premises) | Managed service |
|---|---|
| Phải **tự lo** deploy **nhiều instance**, **auto scaling**, và mọi thứ cần cho **scalability và reliability cao** | **Có sẵn tất cả (out of the box)**, **không phải lo** |

> Những điều này **đã bàn** trong các module **scalability** và **reliability** của khóa học. Xem: [auto scaling](../scalability/32-auto-scaling.md), [phục hồi stateless](../reliability/25-stateless-recovery.md), [high availability cho kiến trúc lớn](../reliability/31-high-availability-large-scale-architecture.md).

> Bài tiếp theo sẽ bàn **một số tính năng này chi tiết hơn**.

---

> **📝 Bổ sung, ngoài bài giảng: tên gọi hiện tại và đối chiếu 3 cloud**
>
> | Vai trò | AWS | Google Cloud | Azure |
> |---|---|---|---|
> | CDN | **CloudFront** | **Cloud CDN** (+ Media CDN) | **Azure Front Door** |
> | L7 LB bên ngoài | **Application Load Balancer (ALB)** | **External Application Load Balancer** (tên cũ: *External HTTP(S) LB*) | **Application Gateway**, Front Door |
> | L7 LB nội bộ | ALB (internal) | **Internal Application Load Balancer** (tên cũ: *Internal HTTP(S) LB*) | Application Gateway |
> | L4 LB | **Network Load Balancer (NLB)** | **Network Load Balancer** (passthrough / proxy) | **Azure Load Balancer** |
> | Object storage | **S3** | **Cloud Storage (GCS)** | **Blob Storage** |
> | PaaS chạy web app | **Elastic Beanstalk**, ECS/Fargate | **App Engine**, **Cloud Run** | **App Service**, Container Apps |
>
> **Một vài điểm nên biết thêm:**
> - **"Managed" nghĩa là nhà cung cấp quản lý** (hạ tầng, vá lỗi, HA), chứ không phải ta tự quản lý.
> - **S3 replication:** mặc định S3 Standard lưu dữ liệu **trên nhiều Availability Zone trong cùng region**, với độ bền thiết kế **99.999999999% ("11 số 9")**. Muốn **replicate sang region / châu lục khác** phải **bật Cross-Region Replication**, không tự động. S3 cũng **tự tăng khả năng phục vụ** theo prefix khi tải tăng, nhưng cho file "nóng" trên toàn cầu thì nên đặt **CloudFront** phía trước.
> - **CDN trỏ thẳng vào storage:** nên dùng **Origin Access Control (OAC)** của CloudFront để **chặn truy cập trực tiếp** vào bucket, chỉ cho phép qua CDN.
> - **Cache dynamic content trên CDN:** điều khiển bằng `Cache-Control: s-maxage=30` (TTL cho cache dùng chung) và `stale-while-revalidate`.
> - **Xu hướng hiện nay:** với ứng dụng mới, nhiều đội chọn **container serverless** (**Cloud Run**, **AWS Fargate / ECS**, **Azure Container Apps**) hoặc **Kubernetes managed** (EKS, GKE, AKS) thay cho Elastic Beanstalk / App Engine. Trên GCP, Cloud Run hiện là hướng được khuyến nghị cho phần lớn workload mới.

---

## 💡 Ý chính

> - **Mọi sản phẩm on-premises** (Apache, NGINX, Jetty…) **đều chạy được trên cloud**, nhất là dùng cloud dạng **IaaS**. Nhưng cloud có **managed services** với **lợi thế** riêng.
> - **Lợi ích chung** của dịch vụ cloud: **đã được tôi luyện** (ít lỗi, nhiều tính năng), **deploy tự động** (storage thì chẳng cần deploy), **xây để scale**, **độ tin cậy sẵn có** (nhiều replica), **triển khai toàn cầu** (deploy ở đâu cũng được, phục vụ khách toàn cầu **rẻ hơn** và **nhanh hơn** nhờ **global network**).
> - **CDN**: on-premises dùng nhà cung cấp chuyên như **Akamai**; **AWS/Google có CDN sẵn**, **tích hợp sẵn với backend**, dễ cấu hình, deploy, vận hành.
> - **Load balancer**: **health check** (tiêu chí tùy chỉnh, chỉ route tới backend còn sống); **HA có sẵn** (on-premises phải tự dựng primary/secondary). **L7** route theo URL (static → storage, dynamic → web app): **AWS ALB / Google External HTTP LB**. **Nội bộ**: ALB / Google Internal HTTP LB khi cần route theo HTTP; **Network Load Balancer** khi chỉ cần **pass-through**.
> - **Cloud storage (S3)**: **tự replicate** (có thể qua nhiều châu lục), **gần như không thể mất dữ liệu**, **load balancing sẵn có**, tự nhân bản nội dung "nóng".
> - **CDN** có thể **trỏ thẳng tới storage** hoặc qua LB; **dynamic content** thường không cache trên CDN, **trừ** khi có **tuổi thọ** (30 giây đến vài phút). Không cache thì user **kết nối thẳng LB**. Tất cả **điều phối qua DNS**.
> - **Managed service cho web container**: **Elastic Beanstalk** (AWS), **App Engine** (Google). **Deploy dễ**, **auto scaling**, **tự thay instance sập**. Tự triển khai thì **phải tự lo** những điều này.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**in on premises** context" | in **an on-premises** context | Thiếu mạo từ, gạch nối |
| "**there are certain, some of these** solutions" | some of these solutions | Nói vấp |
| "which are **self-managed** services" | which are **fully managed** services | Ngữ cảnh là dịch vụ **do nhà cung cấp quản lý** |
| "they are all hardened **solution**" | hardened **solutions** | Sai số ít/nhiều |
| "**So (mumbles) service** you can imagine as a service for … hosting static content" | (một dịch vụ cloud, vd dịch vụ host static content) | Đoạn nói không rõ trong transcript |
| "**So one,** you can deploy… **Once you decide to deploy it in a particular location.**" | You can deploy anywhere… | Câu bỏ dở |
| "**so one it becomes** very cost effective **to do, to make** a global solution" | it becomes very cost-effective **to build** a global solution | Nói vấp |
| "**And the other thing is there that**" | The other thing is that | Thừa "there" |
| "different **kind of load balances**" / "**load balances** that are available" | different **kinds of load balancers** | Nghe nhầm; sai số ít/nhiều |
| "they come with **lot of**" / "it comes with **lot of** automation" | **a lot of** | Thiếu mạo từ |
| "**And depending upon,** they can route request" | **Depending on the result,** they route requests | Câu thiếu tân ngữ |
| "you can set **criterias**" | you can set **criteria** | "criteria" đã là số nhiều |
| "**the way we have shown it over here**" | (bỏ) | Lời chỉ vào hình |
| "**For internal routers** for internal services" | For **internal load balancing** of internal services | Nói nhầm "routers" |
| "one of the **instance** of a backend" | one of the **instances** | Sai số ít/nhiều |
| "**So there are multiple kind of routers, not routers, load balances**" | So there are **multiple kinds of load balancers** | Nói vấp, tự sửa |
| "it is called **a simple storage service**" | it is called **Simple Storage Service** | Tên riêng |
| "**your content actually, you simply cannot lose it**" | you simply cannot lose your content | Nói vấp |
| "**and the other thing that you get is because it is replicated** on so many instances. **So** if there are…" | The other benefit: because it is replicated on many instances, if there are… | Câu bị ngắt sai |
| "**is being used, is being downloaded**" | is being downloaded | Lặp |
| "**If we want all, what we have shown over here** is that CDN can get these images through the load balancer" | **What we have shown here** is that CDN gets these images through the load balancer | Nói vấp |
| "**If we decide to put network load balancer over here** we can actually direct CDN directly to cloud storage" | **Alternatively**, we can direct the CDN **straight to** cloud storage | Câu trong transcript mâu thuẫn với ý chính ("CDN không nhất thiết qua LB"), diễn giải theo ý chính |
| "**Load balancer, which is fronting** the web application" | (gộp): the load balancer **that fronts** the web application | Lặp |
| "the dynamic content will not be **storing** on CDN" | will not be **stored** on CDN | Sai dạng động từ |
| "it becomes **stall** in two minutes" | it becomes **stale** | Nghe nhầm |
| "it is **worth to store** it on CDN, basically **cash** it" / "to **cash** our dynamic data" | it is **worth storing** it on CDN, basically **caching** it | Sai ngữ pháp; nghe nhầm |
| "**So that all will be governed** through DNS" | **All of this is governed** through DNS | Văn nói |
| "there is a **minute service**" / "This is a **minute service**" | a **managed service** | Nghe nhầm |
| "on Google it is called **this** App Engine" | on Google it is called App Engine | Thừa "this" |
| "**These are certain things we have already discussed in performance, not in performance, in** scalability and reliability modules" | We already discussed these in the scalability and reliability modules | Nói nhầm rồi tự sửa |
