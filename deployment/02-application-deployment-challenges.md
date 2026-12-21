# Bài 02: Thách thức khi triển khai ứng dụng (Application Deployment)

> Nhóm thách thức **đầu tiên** trong 3 nhóm ([bài 01](01-deployment-challenges-intro.md)): những thách thức **liên quan tới ứng dụng**.

---

## 1. Hệ thống đơn giản: deploy không phải vấn đề

```
   ┌──────────┐      ┌──────────┐
   │ Web App  │─────►│ Database │      Vài thành phần, KHÔNG cần replicate
   └──────────┘      └──────────┘      → deploy khá "tầm thường" (trivial)
```

- Hệ thống **rất đơn giản** hoặc **monolithic**: deploy **không đáng lo lắm**.
- Có **rất ít thành phần** và chúng **không cần replicate**, nên việc deploy **khá đơn giản**.

---

## 2. Thách thức ①: hệ thống lớn có **rất nhiều thành phần**, và **mỗi thành phần đều có replica**

Hệ thống lớn, loại mà ta **thường phải đối mặt**, có **rất nhiều thành phần**. Chúng **cần được replicate** vì lý do **scalability** và **reliability**, khiến **toàn bộ quá trình deploy trở nên phức tạp**.

```
                              HỆ THỐNG QUY MÔ LỚN
 ┌───────────────────────────────────────────────────────────────────────────────────┐
 │  Web Apps         [WebApp] [WebApp] [WebApp] ...                     (replicas)   │
 │                                                                                   │
 │  Services (SOA /  [Order]x3  [Catalog]x3  [Inventory]x3  [Payment]x3  ...         │
 │  Microservices)   [Auth]x3   [Search]x3   [Notification]x3 ...        (replicas)  │
 │                                                                                   │
 │  Databases        RDBMS (primary + replicas, partitions)                          │
 │                   NoSQL (cluster, replication, partitioning)                      │
 │                                                                                   │
 │  Message Queues   [Broker][Broker][Broker]   (partitioned + replicated)           │
 │  Caches           [Cache][Cache][Cache]                                           │
 │  Directory        [LDAP server][LDAP replica]                                     │
 │  Content storage  [Object / file storage]                                         │
 │  Logs             [Log storage] ──► [Log analytics & search]                      │
 └───────────────────────────────────────────────────────────────────────────────────┘
                 → hàng chục loại thành phần × nhiều replica = HÀNG TRĂM thứ phải deploy
```

| Thành phần | Yêu cầu khi deploy | Đã học ở |
|---|---|---|
| **Web apps** | Có **replica** | [scalability/09](../scalability/09-stateless-replication-web-app.md) |
| **Services**, nếu kiến trúc là **SOA** hoặc **microservices** | **Rất nhiều service**, mỗi service đều có **replica** | [scalability/33](../scalability/33-microservices-intro.md), [35](../scalability/35-service-oriented-architecture.md) |
| **Databases** | Không chỉ **RDBMS** mà cả **NoSQL**. Cần **phương pháp và hạ tầng** lo việc **replication** và **partitioning** | [scalability/11](../scalability/11-database-replication.md), [19](../scalability/19-database-partitioning.md), [41](../scalability/41-nosql-kafka-extreme-scalability.md) |
| **Message queues** | Cũng phải được **partition và replicate** | [scalability/15](../scalability/15-asynchronous-processing.md), [41](../scalability/41-nosql-kafka-extreme-scalability.md) |
| **Caches** | | [scalability/17](../scalability/17-caching-for-scalability.md) |
| **Directory servers** (LDAP) | | [security/19](../security/19-server-side-credential-storage.md) |
| **Content storage** | Lưu nội dung (ảnh, file, tài liệu…) | |
| **Log storage** | Nơi **lưu** và **chuyển** log files | |
| **Analytics & search** | Để **phân tích** log files | |

> → Hệ thống lớn **không chỉ có 2–3 thành phần**. Có **quá nhiều thành phần**, nên cần **một chiến lược deploy tự động (automated deployment)**.

---

## 3. Thách thức ②: deploy **không phải hoạt động một lần**

```
  v1.0 ──► v1.1 ──► v1.1.1 ──► v1.2 ──► v1.2.1 ──► v2.0 ──► ...
  (ra mắt) (tính năng (sửa lỗi)  (tính    (sửa lỗi)  (tính
           mới)                  năng mới)           năng lớn)
           ◄──────────── deploy LIÊN TỤC suốt vòng đời hệ thống ────────────►
```

Deploy là việc **làm liên tục**:
- **Nâng cấp** ứng dụng để thêm **tính năng mới**.
- Đồng thời **sửa** ứng dụng để **khắc phục lỗi**.

---

## 4. Kết luận

```
   Nhiều thành phần × nhiều replica   +   Deploy liên tục
              │                                 │
              └────────────────┬────────────────┘
                               ▼
              Application deployment RẤT PHỨC TẠP
                               ▼
         Cần CHIẾN LƯỢC (tự động hóa) để xử lý các thách thức này
```

> **📝 Bổ sung, ngoài bài giảng: những khó khăn cụ thể hơn của application deployment**
>
> | Khó khăn | Ví dụ |
> |---|---|
> | **"Chạy trên máy tôi mà!"** (works on my machine) | Máy dev dùng Java 17, server dùng Java 11; thiếu thư viện hệ điều hành; khác biến môi trường. Đây là động lực chính dẫn tới **container** (các bài sau) |
> | **Cấu hình theo môi trường** | Cùng một bản build nhưng dev/test/UAT/prod khác URL DB, khác secret. Không nên build lại cho từng môi trường |
> | **Thứ tự và phụ thuộc** | Service A phiên bản mới cần API mới của service B. Phải deploy B trước, hoặc giữ **tương thích ngược** |
> | **Thay đổi schema DB** | Bản mới thêm/xóa cột. Phải dùng **migration** có version (Flyway, Liquibase) và mẫu **expand–contract** để bản cũ và mới **cùng chạy được** trong lúc nâng cấp |
> | **Zero downtime** | Người dùng không được thấy gián đoạn khi deploy, nên cần các chiến lược rolling, blue-green, canary ([bài 00](00-overview.md)) |
> | **Rollback** | Bản mới lỗi thì phải quay lại bản cũ **nhanh và an toàn** |
> | **Tần suất cao** | Nhiều tổ chức deploy **nhiều lần mỗi ngày**. Làm tay là bất khả thi |
>
> **Đo hiệu quả deploy:** bộ chỉ số **DORA** gồm:
> - **Deployment frequency**: tần suất deploy;
> - **Lead time for changes**: thời gian từ commit tới production;
> - **Change failure rate**: tỉ lệ deploy gây lỗi;
> - **Time to restore service**: thời gian khôi phục khi có sự cố.
>
> **Về log:** ngăn xếp phổ biến để **thu thập, lưu trữ, tìm kiếm** log là **ELK/EFK** (Elasticsearch/OpenSearch + Logstash/Fluentd/Fluent Bit + Kibana), hoặc **Grafana Loki**. Log được **chuyển (ship)** từ từng instance về kho tập trung, vì instance có thể bị xóa bất cứ lúc nào.

---

## 💡 Ý chính

> - **Hệ thống đơn giản / monolithic**, ít thành phần, không replicate: deploy **khá đơn giản**.
> - **Hệ thống lớn** có **rất nhiều thành phần**, **mỗi thành phần có replica** (vì scalability và reliability):
>   - web apps, services (SOA/microservices);
>   - DB **RDBMS + NoSQL** (replication, partitioning);
>   - **message queues** (partition + replicate);
>   - **caches**, **LDAP**, **content storage**;
>   - **log storage** + **analytics & search**.
>
>   → Cần **chiến lược deploy tự động**.
> - **Deploy không phải việc một lần**: liên tục **nâng cấp tính năng** và **sửa lỗi**.
> - Hai lý do trên khiến **application deployment rất phức tạp**, và cần **chiến lược** để xử lý.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "The first set of **challenge**" | The first set of **challenges** | Thiếu số nhiều |
| "any large scale system **which generally what you're going to deal with**" | any large-scale system, **which is generally what you're going to deal with** | Thiếu "is" |
| "you will have services **and your** architecture is service-oriented architecture" | you will have services, **and if your** architecture is SOA or microservices… | Thiếu "if" |
| "storage for your log files **for moving them**" | storage for your log files **and a way of moving (shipping) them** | Câu lủng củng |
