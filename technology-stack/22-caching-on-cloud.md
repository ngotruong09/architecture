# Bài 22: Caching trên Cloud (AWS ElastiCache & Google Memorystore)

> Đến đây ta đã xem **mọi giải pháp caching** có thể **deploy trong môi trường on-premises**: **Memcached** ([bài 19](19-memcached-intro.md), [bài 20](20-memcached-architecture.md)) và **Redis** ([bài 21](21-redis-cache.md)). Vậy **lên cloud** thì giải pháp caching là gì?

---

## 1. Với caching, cloud và on-premises GẦN NHƯ GIỐNG NHAU

- **Gì dùng được ở on-premises** thì **cũng dùng được trên cloud**.
- Có **hai cách** dùng trên cloud:

```
                         CACHING TRÊN CLOUD
                                 │
             ┌───────────────────┴────────────────────┐
             ▼                                        ▼
   ① TỰ DEPLOY (IaaS)                       ② DỊCH VỤ FULLY MANAGED
   Tự cài Redis / Memcached                  Cloud cung cấp sẵn,
   trên hạ tầng cloud cung cấp               KHÔNG phải deploy Redis / Memcached,
   → TỰ QUẢN LÝ giải pháp                    dùng TRỰC TIẾP
```

| # | Cách | Mô tả |
|---|---|---|
| ① | **Infrastructure as a Service (IaaS)** | **Tự deploy** giải pháp **trên hạ tầng do cloud cung cấp** → **phải tự quản lý** giải pháp caching |
| ② | **Giải pháp do cloud cung cấp, fully managed** | **Không phải deploy** Redis hay Memcached, **dùng trực tiếp** |

---

## 2. Dịch vụ caching của AWS và Google Cloud

| Cloud | Dịch vụ | Biến thể |
|---|---|---|
| **AWS** | **Amazon ElastiCache** | **Memcached** và **Redis** |
| **Google Cloud** | **Google Memorystore** | **Memcached** và **Redis** |

- **Cả hai** đều có **hai biến thể**: **một cho Memcached**, **một cho Redis**.
- → **Mọi điều đã bàn** về Memcached và Redis **đều áp dụng** cho giải pháp cloud.

---

## 3. Khác biệt DUY NHẤT: fully managed

```
   ON-PREMISES / TỰ DEPLOY                      CLOUD FULLY MANAGED
   ─────────────────────────                    ─────────────────────────────
   • Tự cài Redis / Memcached                   • KHÔNG phải cài đặt / deploy
   • Tự dựng cluster                            • SẴN SÀNG dùng ngay
   • Tự vận hành                                • Chỉ CẤU HÌNH: chọn loại phần cứng
                                                  → cloud LO PHẦN CÒN LẠI
```

- **Khác biệt duy nhất**: giải pháp cloud là **fully managed**.
  - **Không phải deploy hay cài** Redis / Memcached trên cloud.
  - Chúng **có sẵn dạng fully managed**, **sẵn sàng dùng**.
  - Chỉ cần **cấu hình**: cho biết **cần loại phần cứng nào**, **cloud lo phần còn lại**.
- **Lựa chọn còn lại** là **tự deploy**, khi đó **phải tự quản lý** giải pháp caching.

> 🎯 Với caching, **giải pháp on-premises và cloud không khác nhau nhiều**.

> So sánh với lợi ích chung của dịch vụ managed ở [bài 14](14-web-front-end-on-cloud.md).

---

> **📝 Bổ sung, ngoài bài giảng: tình hình dịch vụ caching trên cloud hiện nay**
>
> | Cloud | Dịch vụ | Engine / biến thể |
> |---|---|---|
> | **AWS** | **Amazon ElastiCache** | **Valkey**, **Redis OSS**, **Memcached**. Có bản **node-based** (tự chọn loại node, số shard/replica) và **ElastiCache Serverless** (từ 2023, tự scale, trả theo dung lượng và request) |
> | **AWS** | **Amazon MemoryDB** | Tương thích Redis/Valkey nhưng là **database bền vững** (transaction log đa AZ), dùng khi cần **Redis làm nguồn dữ liệu chính** chứ không chỉ cache |
> | **Google Cloud** | **Memorystore** | **for Valkey**, **for Redis Cluster**, **for Redis** (instance đơn), **for Memcached** |
> | **Azure** | **Azure Cache for Redis**, **Azure Managed Redis** | Azure Managed Redis là dòng mới hơn, dựa trên Redis Enterprise |
>
> **Fully managed lo những gì cho ta?** Cài đặt, **vá lỗi và nâng cấp phiên bản**, **failover tự động** (Multi-AZ), **backup/snapshot**, **giám sát** (CloudWatch / Cloud Monitoring), **mã hóa** in-transit/at-rest, **scale** số shard/replica online.
>
> **Đánh đổi khi dùng managed:**
> - **Chi phí** cao hơn tự chạy trên VM (đổi lại không tốn công vận hành).
> - **Ít quyền tùy biến**: một số lệnh quản trị bị chặn (vd `CONFIG`, `DEBUG`), phiên bản mới có thể ra chậm hơn.
> - **Mạng**: thường chỉ truy cập được **trong VPC**, không mở ra internet.
> - **Lock-in thấp**: vì dùng **giao thức Redis/Memcached chuẩn**, chuyển sang tự host hoặc cloud khác tương đối dễ.
>
> **Phân biệt IaaS và PaaS:** "tự cài Redis lên VM rồi tự quản lý" là **IaaS**. Còn ElastiCache / Memorystore mới là dịch vụ **managed (PaaS)**. Câu cuối bài giảng nói "deploy as a platform as a service, tự quản lý" là **nói nhầm** IaaS thành PaaS (xem bảng sửa lỗi).

---

## 💡 Ý chính

> - Với caching, **cloud gần như giống on-premises**: **gì dùng được on-premises thì dùng được trên cloud**.
> - **Hai cách** trên cloud: **① tự deploy** Redis/Memcached trên hạ tầng cloud (**IaaS**, **tự quản lý**), hoặc **② dùng dịch vụ fully managed** của cloud (**không phải deploy**, **dùng trực tiếp**).
> - **AWS ElastiCache** và **Google Memorystore**: **mỗi dịch vụ có hai biến thể**, **Memcached** và **Redis**. **Mọi điều đã bàn** về Memcached và Redis **đều áp dụng**.
> - **Khác biệt duy nhất**: **fully managed**. Không phải cài đặt, **sẵn sàng dùng**, chỉ cần **cấu hình loại phần cứng**, **cloud lo phần còn lại**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "what are the solutions for caching if we go **on cloud**" | if we go **to the cloud** | Sai giới từ, thiếu mạo từ |
| "**In case of** caching" / "**in case of** cloud" | **In the case of** caching | Thiếu mạo từ |
| "Whatever we can use in on-premises environment **that** can be used in cloud also" | Whatever we can use in **an** on-premises environment can **also** be used in the cloud | Thừa "that", thiếu mạo từ |
| "We can use it as **an infrastructure as a service**" | We can use it **in an Infrastructure-as-a-Service model** | Diễn đạt cho rõ |
| "**the cloud's provided solution**" | **the solution provided by the cloud** | Sai cấu trúc |
| "**So, both AWS and Google Cloud, they provide**" | Both AWS and Google Cloud provide | Thừa đại từ |
| "it is **called as AWS Elastic Cache**" | it is **called Amazon ElastiCache** | "called as" là văn nói Ấn Độ; tên đúng là **ElastiCache** |
| "it is **called as** Google Memorystore" | it is **called** Google Memorystore | Văn nói Ấn Độ |
| "everything applies **in case of** cloud solutions as well" | everything applies **to** cloud solutions as well | Sai giới từ |
| "You just need to **tell what kind of hardware you need**" | You just need to **specify the kind of hardware** you need | Diễn đạt tự nhiên hơn |
| "you deploy this **as a platform, as a service** where you'll have to manage your solution" | you deploy this **on Infrastructure as a Service**, where you'll have to manage the caching solution yourself | **Nói nhầm**: tự deploy và tự quản lý là **IaaS** (đúng như đầu bài), không phải PaaS |
