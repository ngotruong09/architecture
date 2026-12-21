# Bài 26: Messaging queue trên Cloud (AWS SQS, Kinesis & Google Pub/Sub)

> Ta đã xem **mọi giải pháp mã nguồn mở phổ biến** cho messaging queue: **RabbitMQ** ([bài 23](23-rabbitmq-messaging-queue-intro.md), [bài 24](24-rabbitmq-architecture.md)), **Kafka**, và **Redis** ([bài 25](25-redis-pubsub.md)). Bài này **so sánh RabbitMQ và Kafka** với **giải pháp cloud** trên **AWS** và **Google Cloud**.

---

## 1. Redis là trường hợp đặc biệt, không đem ra so sánh

- **Redis thực sự là trường hợp đặc biệt**: nó **không phải messaging queue đa dụng**.
- → Chỉ **so sánh RabbitMQ và Kafka** với các giải pháp cloud.

> 🎯 Nếu **hiểu RabbitMQ và Kafka**, tức chúng **hoạt động thế nào** và **có thể kỳ vọng gì** ở chúng, thì **cũng gần như hiểu luôn** dịch vụ cloud. Dịch vụ cloud **không khác gì** bản mã nguồn mở.

---

## 2. Bảng đối chiếu

| Vai trò | Mã nguồn mở | **AWS** | **Google Cloud** |
|---|---|---|---|
| **Messaging queue đa dụng** (application integration) | **RabbitMQ** | **SQS** (Simple Queue Service) | **Pub/Sub** |
| **Throughput rất cao** (big data, streaming, IoT) | **Kafka** | **Kinesis** | **Pub/Sub** (cùng một dịch vụ) |

```
                      RABBITMQ                         KAFKA
                   (đa dụng, PUSH)              (throughput rất cao, PULL)
                         │                               │
          AWS:          SQS                           KINESIS
                         │                               │
          GOOGLE:        └──────────── PUB/SUB ──────────┘
                              (Google: hợp CẢ HAI kịch bản)
```

---

## 3. AWS

### SQS ≈ RabbitMQ

- Trên AWS, tương ứng với **messaging queue đa dụng RabbitMQ** là **Simple Queue Service (SQS)**.
- SQS **rất giống RabbitMQ**. **Một vài tính năng có thể khác** chỗ này chỗ kia, nhưng **nhìn chung** hai thứ **về bản chất là một**.
- Nếu đang **dùng RabbitMQ in-house**:
  - **thay bằng SQS** khi lên môi trường AWS, **hoặc**
  - **tiếp tục dùng chính RabbitMQ**.

### Kinesis ≈ Kafka

- **Kafka**, như đã nói, **không phải messaging queue đa dụng**. Nó được dùng **ở nơi có throughput dữ liệu rất cao**, thường trong kịch bản **big data**, **streaming data**, **IoT**.
- Kafka **không dùng cho application integration**, **trừ khi tải đặc biệt cao**.

| | RabbitMQ | Kafka |
|---|---|---|
| **Dùng cho** | **Application integration** | Big data, streaming, IoT |
| **Lý do** | **Push** được message | **Không push** được, consumer **phải pull** |

- **Tương tự**, trên AWS có **Kinesis**: cũng dùng cho **IoT** và **big data**, nơi **throughput dữ liệu cao**.
- → Lên **AWS** mà muốn **thay Kafka** bằng **managed service** của AWS → **chọn Kinesis**.

---

## 4. Google Cloud: Pub/Sub cho CẢ HAI kịch bản

- Phía Google có **Pub/Sub**.
- **Google khẳng định** Pub/Sub **dùng được cho cả hai kịch bản**: những kịch bản dùng **RabbitMQ** **và** những kịch bản dùng **Kafka**.

| Đặc điểm Pub/Sub | |
|---|---|
| **Chịu tải** | **Tải đặc biệt nặng** |
| **Scale** | **Scale ngang** |
| **Quản lý** | **Managed service**, **không phải tự quản lý**, giống **SQS và Kinesis** của AWS |
| **Lựa chọn trên Google Cloud** | **Lựa chọn duy nhất** có sẵn |
| **Phù hợp** | **Messaging thông thường** **và** **messaging throughput rất cao** |

---

## 5. Lợi ích DUY NHẤT thêm vào: managed service

| Tự chạy RabbitMQ / Kafka | Managed service trên cloud |
|---|---|
| Phải **tự quản lý cluster** | **Không phải lo** |
| Tự lo **cài đặt** | Cloud lo |
| Tự lo **scale** | Cloud lo |
| Tự lo **reliability** | Cloud lo |

> 🎯 **Hiểu giải pháp mã nguồn mở** thì **cũng hiểu giải pháp cloud**. Điều **duy nhất** cloud **thêm vào** là các dịch vụ này **được quản lý sẵn (managed)**: ta **không phải lo cài đặt**, **scale**, hay **quản lý reliability**.

> So sánh với caching trên cloud ở [bài 22](22-caching-on-cloud.md) và web front-end trên cloud ở [bài 14](14-web-front-end-on-cloud.md).

> Tiếp theo: chuyển sang **chủ đề kế tiếp**.

---

> **📝 Bổ sung, ngoài bài giảng: bức tranh đầy đủ và hiện tại hơn**
>
> **Bảng đối chiếu đầy đủ 3 cloud:**
>
> | Vai trò | AWS | Google Cloud | Azure |
> |---|---|---|---|
> | Queue đa dụng (cloud-native) | **SQS** | **Pub/Sub** | **Service Bus** (queue) |
> | Pub/sub fan-out | **SNS**, **EventBridge** | **Pub/Sub** | **Service Bus** topic, **Event Grid** |
> | Streaming (cloud-native) | **Kinesis Data Streams** | **Pub/Sub** | **Event Hubs** (có endpoint **tương thích Kafka**) |
> | **RabbitMQ / ActiveMQ managed** | **Amazon MQ** | (Marketplace / tự chạy) | (Marketplace / tự chạy) |
> | **Kafka managed** | **Amazon MSK** | **Managed Service for Apache Kafka** | Event Hubs (Kafka API), Confluent Cloud |
>
> → Nếu muốn **giữ nguyên RabbitMQ / Kafka** mà không phải tự vận hành: **Amazon MQ**, **Amazon MSK**, **Google Managed Service for Apache Kafka**. Câu "Pub/Sub là lựa chọn duy nhất trên Google Cloud" **không còn đúng**.
>
> **SQS "rất giống RabbitMQ" nhưng khác ở vài điểm quan trọng:**
>
> | | RabbitMQ | SQS |
> |---|---|---|
> | **Giao message** | **Push** tới consumer | **Pull**: consumer gọi `ReceiveMessage`, nên dùng **long polling** (tối đa 20 giây). Với **AWS Lambda**, việc poll được AWS làm hộ |
> | **Routing** | **Exchange** (direct, topic, fanout…) | Không có exchange. Fan-out bằng **SNS → nhiều SQS**, hoặc **EventBridge** |
> | **Thứ tự & trùng lặp** | Thứ tự trong một queue | **Standard**: at-least-once, thứ tự **best-effort**, throughput gần như không giới hạn. **FIFO**: giữ thứ tự theo **message group**, **chống trùng** trong cửa sổ 5 phút, throughput có giới hạn |
> | **Message xử lý lỗi** | Dead-letter exchange | **Dead-letter queue (DLQ)**, **visibility timeout** |
>
> **Kinesis vs Kafka:** Kinesis chia luồng thành **shard**, tương ứng **partition** của Kafka. Dữ liệu được **giữ lại** (mặc định **24 giờ**, tối đa **365 ngày**), nên consumer **đọc lại** được như Kafka. Có chế độ **on-demand** tự scale shard.
>
> **Google Pub/Sub:**
> - Hỗ trợ **cả push** (Pub/Sub gọi HTTPS endpoint của ta) **lẫn pull**. Đây là lý do nó phục vụ được cả kịch bản "RabbitMQ" lẫn "Kafka".
> - Có **ordering key** (thứ tự theo key), **exactly-once delivery** (với pull subscription), **seek/replay** theo thời gian hoặc snapshot, và **dead-letter topic**.
> - **Pub/Sub Lite** (bản rẻ hơn, kiểu Kafka) đã bị **deprecated**, và Google hướng người dùng sang Pub/Sub hoặc Managed Kafka.

---

## 💡 Ý chính

> - Đã xem các giải pháp mã nguồn mở: **RabbitMQ**, **Kafka**, **Redis**. **Redis là trường hợp đặc biệt** (không phải queue đa dụng) → chỉ so **RabbitMQ** và **Kafka** với cloud.
> - **Hiểu RabbitMQ và Kafka** thì **hiểu luôn dịch vụ cloud**, vì chúng **không khác** bản mã nguồn mở.
> - **AWS**: **SQS ≈ RabbitMQ** (queue đa dụng; khác vài tính năng nhưng **về bản chất là một**; có thể thay RabbitMQ bằng SQS hoặc giữ RabbitMQ). **Kinesis ≈ Kafka** (throughput rất cao: big data, streaming, IoT).
> - **RabbitMQ** dùng cho **application integration** vì **push** được; **Kafka** chỉ **pull**, **không** dùng cho application integration **trừ khi tải đặc biệt cao**.
> - **Google Cloud**: **Pub/Sub**, **lựa chọn duy nhất**. Google khẳng định nó hợp **cả hai kịch bản** (messaging thông thường và throughput rất cao), **scale ngang**, **managed**.
> - **Khác biệt duy nhất** cloud đem lại: **managed service**, không phải lo **cài đặt, scale, reliability**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**Rabbit queue**" / "**Rabbit MQ**" | **RabbitMQ** | Viết đúng tên sản phẩm |
| "**If we understand Rabbit MQ and Kafka, how do they work and what to expect from them?** We can pretty much understand…" | If we understand **how RabbitMQ and Kafka work and what to expect from them, we can** pretty much understand… | Câu điều kiện bị ngắt thành câu hỏi |
| "**It's, no different**" | It's no different | Thừa dấu phẩy |
| "**So on AWS, like we have general purpose Rabbit MQ, general purpose messaging queue, which is Rabbit MQ. We have simple queue service**" | On AWS, **corresponding to the general-purpose messaging queue RabbitMQ, we have Simple Queue Service** | Nói vấp, câu bị ngắt sai |
| "So that's **very like** Rabbit MQ" | That's **very much like** RabbitMQ | Thiếu "much" |
| "**Few features** may be different" | **A few features** may be different | Thiếu mạo từ (làm đổi nghĩa) |
| "**these are two, these are two essentially the same things**" | these two are essentially the same thing | Lặp |
| "Then you have **a** Kafka" | Then you have Kafka | Thừa mạo từ |
| "and it generally **uses** in big data scenarios" | it is generally **used** in big data scenarios | Sai dạng bị động |
| "**IOT**" | **IoT** | Cách viết chuẩn |
| "if you're moving to **AES**" | moving to **AWS** | Nghe nhầm |
| "replace Kafka **with, with** a managed service" | replace Kafka with a managed service | Lặp |
| "**Now Pub/Sub is claimed by Google. It can be used** for both scenarios" | **Google claims that Pub/Sub can be used** for both scenarios | Câu bị ngắt sai, làm lệch nghĩa |
| "but it's something that we will not have to manage **it**" | …that we will not have to manage | Thừa tân ngữ |
| "**But because it's a managed service likes AWS and Kinesis. Pub/Sub is also a managed service.**" | **It is a managed service, like AWS SQS and Kinesis.** | Nói vấp; "likes" sai; thiếu "SQS" |
| "**The only additional thing that Cloud provides us that it adds these services, they are managed services.**" | The only additional thing the cloud provides is that **these services are managed**. | Câu lủng củng |
| "We don't have to take care of them **for** their installation **or for** scaling them" | We don't have to take care of their installation, scaling, or reliability | Sai giới từ |
