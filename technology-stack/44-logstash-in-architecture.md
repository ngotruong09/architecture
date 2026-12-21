# Bài 44: Logstash trong kiến trúc tổng thể: pipeline log real-time

> Sau [kiến trúc bên trong Logstash](43-logstash-architecture.md), bài này xem **Logstash nằm ở đâu trong kiến trúc tổng thể**: một **kiến trúc data streaming**, đưa dữ liệu **từ nguồn tới analytical engine** để **rút ra thông tin có ý nghĩa** từ dữ liệu đó.

---

## 1. Bài toán: báo exception càng sớm càng tốt

- Có **các ứng dụng** **liên tục sinh log file**, và **một ứng dụng** đang **sinh exception** trong log.
- Ta muốn các **exception đó được báo cáo càng sớm càng tốt**. Làm thế nào?

### Trước đây: batch + FTP

```
   App ──► log file ──(chờ batch)──► FTP ──► Analytical engine ──► đọc log, báo lỗi
                                                                    (CHẬM, thủ công)
```

- **Trước khi có** các giải pháp như **Logstash**, ta phải **đưa log file qua một tiến trình batch** và **chuyển chúng** bằng các công cụ như **FTP** tới **analytical engine**, nơi **đọc log file và báo lỗi**.

### Bây giờ: mục tiêu

- Hệ thống phải **tự động chuyển (ship) message** **từ các ứng dụng** đang **sinh log message**.
- Message được ship phải **tới đích cuối**, **một analytical engine** có thể **phân tích và báo cáo** **một cách tự động** và **real-time**.
- → Đó là **mục tiêu**, và là nơi **Logstash đóng vai trò quan trọng**.

---

## 2. Kiến trúc tổng thể

```
   APPLICATION TIER (hàng trăm app, nhiều instance)
   ┌──────────────────┐ ┌──────────────────┐       ┌──────────────────┐
   │ App 1 → log file │ │ App 2 → log file │  ...  │ App N → log file │
   │ FILEBEAT (nhẹ)   │ │ FILEBEAT         │       │ FILEBEAT         │
   └────────┬─────────┘ └────────┬─────────┘       └────────┬─────────┘
            └────────────────────┼──────────────────────────┘
                                 ▼
          ┌───────────────────────────────────────────────┐
          │  BUFFER: KAFKA / REDIS / RABBITMQ             │  ◄── message queue đầy đủ,
          │  (mở rộng ngang, chịu tải đỉnh)               │      đệm tải lúc cao điểm
          └──────────────────────┬────────────────────────┘
                                 │ Logstash PULL theo tốc độ CỦA NÓ
                                 ▼
          ┌───────────────────────────────────────────────┐
          │  LOGSTASH CLUSTER (hàng trăm node, scale ngang)│  ◄── queue nội bộ trên
          │  node │ node │ node │ ... (disk RAID / cloud   │      ĐĨA TIN CẬY
          │                         persistent disk)       │
          └──────────────────────┬────────────────────────┘
                                 ▼
          ┌──────────────────────────┐      ┌─────────────────────────────┐
          │  ELASTICSEARCH            │ hoặc │ HADOOP HDFS (+ MapReduce)   │
          └────────────┬─────────────┘      └─────────────────────────────┘
                       ▼
               KIBANA / GRAFANA: phân tích, xem log, phát hiện exception
```

- Có **application 1**, và cũng có thể có **application 2, 3**, **hàng trăm ứng dụng** với **rất nhiều instance**.
- Chúng **làm cùng một việc**: **sinh log file**, **liên tục append log message** vào log file.

---

## 3. Tầng agent: Filebeat thay vì Logstash

### Vì sao không cài Logstash trên máy ứng dụng?

- **Có thể ship** log message bằng cách **cài Logstash trên cùng máy** đang chạy ứng dụng.
- **Nhưng Logstash là công cụ nặng** về **tiêu thụ bộ nhớ**, nên **ta không dùng Logstash** ở đây.

| Logstash nặng vì | |
|---|---|
| **1** | **Tốn nhiều bộ nhớ**, vì là **ứng dụng Java** |
| **2** | Có **rất nhiều logic xử lý** để **biến đổi dữ liệu** |

### Filebeat

| Đặc điểm | Chi tiết |
|---|---|
| **Ai tạo** | **Đội Logstash** (Elastic), tạo ra **chính vì Logstash nặng** |
| **Là gì** | **Phiên bản rất nhẹ của Logstash** |
| **Làm gì** | **Chỉ thu thập và ship dữ liệu**, khả năng **biến đổi rất tối thiểu** |
| **Hệ quả** | **Khá nhẹ**, **cài cùng ứng dụng** được, **ít ảnh hưởng** tới **ứng dụng chính** chạy trên máy đó |

---

## 4. Ba phương án, từ đơn giản tới mở rộng được

### Phương án A: Filebeat → Elasticsearch trực tiếp

```
   Filebeat ──────────────────────────────► Elasticsearch
```

- Filebeat **có thể gửi dữ liệu thẳng** tới analytical engine, vd **Elasticsearch**.
- **Nhưng** cách này **không mở rộng tốt** khi có **rất nhiều ứng dụng** **liên tục sinh log**.

### Phương án B: thêm cụm Logstash ở giữa

```
                     round-robin
   Filebeat ─────┬──► Logstash node 1 ──┐
                 ├──► Logstash node 2 ──┼──► Elasticsearch
                 └──► Logstash node N ──┘
                 (node chết → gửi sang node khác)
```

- **Cách mở rộng tốt hơn**: đặt **Logstash server ở giữa**, **scale ra rất nhiều node**, vd **hàng trăm node Logstash**.

| Thuộc tính | Nhờ đâu |
|---|---|
| **Mở rộng ngang** | Thêm node Logstash |
| **Sẵn sàng cao** | **Một node chết** thì Filebeat **luôn có thể gửi** cùng log message đó **tới node khác** |
| **Cân bằng tải** | Filebeat gửi log message **theo kiểu round-robin** tới **mọi node Logstash đang có** |

- Filebeat (hay Logstash, **agent nào** chạy cùng ứng dụng) **chọn bất kỳ node nào** để gửi. Logstash server **nhận** message rồi **chuyển tiếp tới Elasticsearch**.

> Xem thêm: [Load balancer basics](../scalability/24-load-balancer-basics.md), [Redundancy](../reliability/10-redundancy.md)

### Phương án C: thêm buffer Kafka / Redis / RabbitMQ (khuyến nghị)

```
   Filebeat ──► KAFKA (message nằm chờ) ──pull theo tốc độ Elasticsearch chịu được──► Logstash ──► Elasticsearch
```

- **Vì lý do scalability**, ta đặt **Kafka, Redis** hoặc **RabbitMQ** **ở giữa**.

#### Vì sao cần buffer ngoài?

| | Queue trong Logstash | Kafka / Redis / RabbitMQ |
|---|---|---|
| **Bản chất** | **Có queue**, nhưng **không chịu tải** như Kafka hay RabbitMQ | **Message queue đầy đủ**, làm **buffer message rất tốt** |
| **Mở rộng ngang** | **Mỗi instance chỉ có một queue**, **không scale ngang được**. Logstash **scale ngang được**, nhưng **queue bên trong một instance thì không** | **Scale ngang được** |

#### Luồng

- **Mọi ứng dụng** **gửi log message trước** tới **Kafka, Redis, RabbitMQ**, tùy buffer đang dùng. **Filebeat làm việc của nó**.
- Message **nằm chờ** trong Kafka. Logstash **pull message ra khỏi Kafka** **theo tốc độ của nó**, về cơ bản là **tốc độ Elasticsearch chịu được**.
- → **Toàn bộ hạ tầng streaming trở nên bền bỉ (resilient)**, **chịu được rất nhiều tải** có thể đến **lúc cao điểm** từ các ứng dụng.
- → Tải được chuyển dần: **Filebeat → Kafka → Logstash → Elasticsearch**.

> Xem thêm: [Async processing và scalability](../scalability/16-async-processing-scalability.md), [Back pressure](../reliability/37-fail-fast-shed-load-back-pressure.md)

---

## 5. Phân tích ở đích

- Khi message **tới Elasticsearch**, có thể **phân tích** bằng công cụ như **Kibana** hoặc **Grafana** để hiểu **bên trong log message có gì**.
- **Elasticsearch không phải engine duy nhất**:

| Engine | Dùng thế nào |
|---|---|
| **Elasticsearch** | Phân tích qua **Kibana / Grafana**. Bản thân Elasticsearch **cũng làm được nhiều việc phân tích**, nhưng **có giới hạn** |
| **Hadoop HDFS** | Chạy **MapReduce**, **báo lỗi** bằng **mọi kiểu xử lý** có thể làm |

- Phần này sẽ bàn **sau**, khi vào **Elasticsearch và Hadoop**.
- **Hiện tại**, mục tiêu là đưa **log message tới analytical engine real-time**, và ta đã thấy **Logstash giúp đạt được điều đó** thế nào.

---

## 6. Fault tolerance: queue của Logstash cần đĩa TIN CẬY

```
   Logstash node ── persistent queue ──► ĐĨA:
                                         • RAID, hoặc
                                         • persistent disk trên cloud (REPLICATE ở mức disk)
   → MẤT HẲN node Logstash vẫn KHÔNG mất message đã tới node đó
```

- **Queue bên trong Logstash** cần **lưu trữ đĩa tin cậy**, để **message không bị mất** nếu **có vấn đề với node Logstash nào**.
- Node đó nên dùng:
  - **RAID**, hoặc
  - **persistent disk bên ngoài**, như **trên cloud**, được **replicate ở mức đĩa**, nên **không mất message**.
- → Bất kỳ message nào **đã tới một node Logstash** sẽ **không bị mất** kể cả khi **mất hẳn node đó**.
- Mọi sắp xếp này là để đảm bảo **fault tolerance hoàn toàn** cho **pipeline streaming log**.

### Kafka làm buffer: hai lý do (nhắc lại)

| Lý do | |
|---|---|
| **Fault tolerance** | |
| **Chịu tải nặng** | Khi hệ thống **đang chịu tải rất lớn** |

- Đó là Logstash. Tiếp theo là **chủ đề kế**.

> Xem thêm: [Redundancy cho stateful component](../reliability/14-redundancy-stateful-components.md)

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Filebeat chi tiết:**
> - Viết bằng **Go**, ghi **offset đã đọc** của từng file vào **registry**. Khi restart, nó **đọc tiếp đúng chỗ**: **at-least-once**, xử lý được **log rotation**.
> - **Multiline**: stack trace của exception (Java, Python) trải nhiều dòng. Cần cấu hình gộp thành **một event**, đúng với bài toán "báo exception" của bài:
>
> ```yaml
> filebeat.inputs:
>   - type: filestream
>     id: app1-logs
>     paths: ["/var/log/app1/*.log"]
>     parsers:
>       - multiline:
>           type: pattern
>           pattern: '^\d{4}-\d{2}-\d{2}'   # dòng mới bắt đầu bằng ngày
>           negate: true
>           match: after                    # dòng không có ngày thì nối vào event trước
>
> output.logstash:
>   hosts: ["ls1:5044", "ls2:5044", "ls3:5044"]
>   loadbalance: true      # KHÔNG bật thì Filebeat chỉ gửi tới 1 host, chết mới chuyển host khác
> # hoặc: output.kafka: { hosts: [...], topic: "app-logs" }
> ```
>
> - **Đính chính nhỏ:** Filebeat **chỉ round-robin khi `loadbalance: true`**. Mặc định nó chọn **một host** và **failover** khi host đó lỗi.
> - Output có sẵn của Filebeat: **Elasticsearch, Logstash, Kafka, Redis**, file, console. **Không có output RabbitMQ**; muốn dùng RabbitMQ làm buffer thì cần shipper khác, hoặc Logstash ở cả hai phía.
>
> **Kafka làm buffer còn có thêm lợi ích:**
> - **Replay**: giữ log theo **retention**, xử lý lại khi Logstash hay mapping bị lỗi.
> - **Nhiều consumer độc lập** cùng đọc một topic: Elasticsearch để tìm kiếm, S3/HDFS để lưu trữ, SIEM để bảo mật.
> - Logstash đọc theo **consumer group**: số Logstash chạy song song hữu ích **tối đa bằng số partition** của topic.
> - **Redis** làm buffer đơn giản hơn (list / stream) nhưng **giới hạn bởi RAM** và kém bền hơn Kafka.
>
> **Persistent disk trên cloud:**
> - **AWS EBS** replicate **trong một AZ**.
> - **GCP Regional Persistent Disk** replicate **giữa 2 zone**.
> - Khi đã có **Kafka phía trước**, nhiều hệ **bỏ persistent queue của Logstash**: message chưa xử lý vẫn nằm trong Kafka. Nhưng phải cẩn thận thời điểm **commit offset** để không mất message.
>
> **Môi trường container / Kubernetes:** ứng dụng nên **log ra stdout** (12-factor), không ghi file riêng. Agent (**Filebeat / Fluent Bit / Vector**) chạy dạng **DaemonSet** trên mỗi node, đọc `/var/log/containers/*.log`, gắn metadata (pod, namespace).
>
> **"Real-time" thực tế là near real-time:** Elasticsearch mặc định **refresh mỗi 1 giây** mới tìm được document mới. Cảnh báo exception dùng **Kibana alerting rules**, **ElastAlert 2** hoặc **Grafana alerting**.
>
> **Lựa chọn khác cho tầng lưu trữ và xem log:**
> - **Grafana Loki**: chỉ index **label**, rẻ hơn nhiều so với full-text index.
> - **OpenSearch + OpenSearch Dashboards**.
> - Dịch vụ managed: CloudWatch Logs, Google Cloud Logging, Datadog…

---

## 💡 Ý chính

> - **Mục tiêu**: exception trong log của nhiều ứng dụng phải được **báo càng sớm càng tốt**, **tự động**, **real-time**. Trước đây làm bằng **batch + FTP** tới analytical engine.
> - **Agent trên máy ứng dụng**: **Filebeat**, không phải Logstash. Logstash **nặng** (Java, nhiều logic biến đổi). Filebeat do **đội Logstash** làm, **rất nhẹ**, **chỉ thu thập và ship**, **ít ảnh hưởng ứng dụng**.
> - **Filebeat → Elasticsearch trực tiếp**: **không mở rộng tốt** khi có rất nhiều ứng dụng.
> - **Thêm cụm Logstash** (hàng trăm node): **scale ngang**, **sẵn sàng cao** (node chết thì gửi node khác), Filebeat **round-robin** giữa các node.
> - **Thêm buffer Kafka / Redis / RabbitMQ**: là **message queue đầy đủ**, **scale ngang được**. Queue trong **một instance Logstash** thì **không scale ngang** và **không chịu tải** bằng.
> - Luồng **Filebeat → Kafka → Logstash (pull theo tốc độ Elasticsearch chịu được) → Elasticsearch**: hạ tầng **resilient**, chịu được **tải đỉnh**.
> - **Phân tích**: **Kibana / Grafana** trên Elasticsearch (Elasticsearch cũng phân tích được nhưng **có giới hạn**), hoặc **HDFS + MapReduce**. Bàn sau.
> - **Fault tolerance**: queue của Logstash cần **đĩa tin cậy** (**RAID** hoặc **persistent disk replicate** trên cloud), để mất hẳn node vẫn **không mất message**. **Kafka** làm buffer cho **fault tolerance** và **tải nặng**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "one of the **application is** generating some exceptions" | one of the **applications is** generating | Số nhiều sau "one of" |
| "**Prior to solutions like Logstash when these kind of solutions existed, prior to that.**" | **Before solutions like Logstash existed**, … | Lặp, câu dở |
| "and these **ship messages** should reach" | these **shipped messages** | Sai dạng từ |
| "**and for that matter** there can be other **application**" | there can be other **applications** | Văn nói; số nhiều |
| "**hundreds of application**" | hundreds of **applications** | Số nhiều |
| "**which is again a tool created by Logstash team only because Logstash was heavy for two reasons**" | a tool created by **the Logstash team** precisely because Logstash was heavy, for two reasons | Thiếu mạo từ; "only because" dễ hiểu nhầm |
| "it consumed **lot of** memory" / "**lot of** processing logic" / "**lot of** nodes" / "**lot of** load" | **a lot of** | Thiếu mạo từ (lặp lại) |
| "And so **Filebeats job**" | **Filebeat's job** | Sở hữu cách |
| "Filebeat can **send directly data**" | can **send data directly** | Trật tự từ |
| "we have **Logstash engine in between Logstash server**" | we have **Logstash servers in between** | Nói vấp |
| "can select any of these **node**" | any of these **nodes** | Số nhiều |
| "**ElasticSearch**" / "**Elastic search**" | **Elasticsearch** | Tên sản phẩm |
| "**The reason to port Kafka or Redis in between us that** these are" | **The reason to put** Kafka or Redis in between **is that** these are | Nghe nhầm |
| "full-fledged messaging **cues**" | messaging **queues** | Nghe nhầm |
| "**Unlike the queue which is present within a Logstash instance.**" | (nối vào câu trước) | Câu không hoàn chỉnh |
| "And Filebeat can do **their** job" | Filebeat can do **its** job | Đại từ |
| "Once these messages, **they reach to** Elasticsearch" | Once these messages **reach** Elasticsearch | Thừa đại từ, giới từ |
| "**HTFS engine, HTFS, Hadoop HTFS**" | **Hadoop HDFS** | Nghe nhầm |
| "on which we can run **map produce**" | run **MapReduce** | Nghe nhầm |
| "all kind of processing **that that** we can" | all **kinds** of processing that we can | Lặp; số nhiều |
| "Elasticsearch also allows to do a lot of analytical work" | Elasticsearch also allows **us** to do | Thiếu tân ngữ |
| "**And then we will see that later when we get into Elasticsearch and Hadoop discussion that we will have later.**" | We'll see that later when we discuss Elasticsearch and Hadoop | Lặp "later" |
| "make our log messages **reach to** an analytical engine" | **reach** an analytical engine | Thừa giới từ |
| "**which are replicated at disks level. So where we do not lose messages.**" | which are replicated **at the disk level, so we don't lose messages** | Câu bị tách |
| "any message that reaches **to** a Logstash node **does not, is not lost**" | any message that reaches a Logstash node **is not lost** | Nói vấp |
| "**So that way that all these arrangements we need to do to it ensure**" | We need all these arrangements **to ensure** | Nói vấp |
