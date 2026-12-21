# Bài 42: Platform product cho tầng Analytics: lộ trình

> Sau [giới thiệu tầng analytics](41-analytics-layer-intro.md), bài này nêu **các platform product sẽ bàn** để **xây tầng analytics**, theo ba mảng: **di chuyển dữ liệu**, **lưu trữ**, và **stream processing**.

---

## Bức tranh tổng thể

```
   SERVICES / WEB APPS                                         ANALYTICS LAYER
   ┌──────────────┐                                     ┌──────────────────────────────┐
   │ service A ──►│ log ─┐                              │  LƯU TRỮ                     │
   │ service B ──►│ log ─┼──► DI CHUYỂN DỮ LIỆU ──────► │  • Hadoop HDFS → MapReduce   │
   │ service C ──►│ log ─┘    Logstash / Fluentd        │  • Elasticsearch → tìm nhanh │
   └──────────────┘                │                    └──────────────────────────────┘
                                   │ dữ liệu đến với THROUGHPUT CAO?
                                   ▼
                          ┌──────────────────┐
                          │ KAFKA (buffer)   │──► rồi mới xử lý
                          └──────────────────┘    (stream processing: chỉ bàn
                                                   khái niệm + thách thức)
```

---

## 1. Di chuyển dữ liệu (data movement)

- **Việc đầu tiên** phải xử lý là **di chuyển dữ liệu**.
- Theo **ví dụ trước**, **các service tạo ra rất nhiều log file**. Ta phải **lấy toàn bộ log file đó** và **chuyển chúng sang tầng analytics**.
- Việc này làm bằng các sản phẩm như **Logstash** và **Fluentd**, sẽ được bàn trong module.

---

## 2. Lưu trữ (storage)

- **Nhận được dữ liệu** rồi thì **phải lưu**. **Lưu ở đâu?**

| Nơi lưu | Làm được gì |
|---|---|
| **Hadoop HDFS** | Chạy **MapReduce** trên đó |
| **Datastore như Elasticsearch** | **Tìm kiếm nhanh** trên dữ liệu |

- **Mọi khía cạnh** như **Search** và **MapReduce** sẽ được bàn **trong phần lưu trữ**.

---

## 3. Stream processing

- **Đôi khi** ta **cũng phải xử lý dữ liệu streaming**. Module sẽ bàn:
  - **stream processing là gì**,
  - **thách thức** của stream processing,
  - **cách xử lý** chúng.

### Phạm vi: KHÔNG bàn sản phẩm chuyên cho stream processing

- **Trong module này**, **hiện tại** **không bàn** các **sản phẩm được thiết kế riêng cho stream processing**, tức sản phẩm dùng khi phải **xử lý** dữ liệu đó.
- **Tuy nhiên**, ta **đã bàn Kafka**, được dùng **làm buffer** cho **xử lý dữ liệu**:
  - nếu **rất nhiều dữ liệu đến với throughput cao**,
  - ta **lưu nó vào Kafka trước**, **rồi mới xử lý**.
- **Phần xử lý** này **để dành cho sau**; **trong tương lai gần** sẽ **bổ sung vào**.
- **Hiện tại**, về stream processing ta có **Kafka**, **đã học rồi**, nên **không lặp lại**.

> ⚠️ **Ghi chú:** transcript bài **kiến trúc Kafka** chưa có trong bộ ghi chú này (bài [23](23-rabbitmq-messaging-queue-intro.md)/[24](24-rabbitmq-architecture.md) có hẹn sẽ học). Nếu có transcript, có thể bổ sung thành một bài riêng.

---

## 4. Trọng tâm của module

| Trọng tâm | Sản phẩm |
|---|---|
| **Di chuyển dữ liệu** | **Logstash**, **Fluentd** |
| **Lưu trữ dữ liệu** | **Hadoop HDFS** (+ MapReduce), **Elasticsearch** (search) |
| *(Stream processing)* | *Chỉ khái niệm và thách thức; buffer = Kafka (đã học)* |

- Module này **tập trung vào di chuyển dữ liệu và lưu trữ dữ liệu**. Bắt đầu thôi.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Thu thập và di chuyển log hiện nay:**
>
> | Công cụ | Ghi chú |
> |---|---|
> | **Logstash** | Của **Elastic**, chạy trên JVM, plugin phong phú (input → filter → output), **khá nặng**. Thường kết hợp **Beats / Elastic Agent** nhẹ ở máy nguồn |
> | **Fluentd** | Viết bằng Ruby + C, **CNCF graduated** (2019) |
> | **Fluent Bit** | Anh em **nhẹ** của Fluentd (viết bằng C), **phổ biến nhất** làm agent log trên **Kubernetes** |
> | **Vector** | Viết bằng Rust, hiệu năng cao (Datadog) |
> | **OpenTelemetry Collector** | Chuẩn mở thu **log + metric + trace**, xu hướng hợp nhất observability |
>
> Tên các "stack": **ELK** (Elasticsearch + Logstash + Kibana), **EFK** (thay Logstash bằng Fluentd / Fluent Bit).
>
> **Elasticsearch và OpenSearch:**
> - Năm **2021**, Elastic đổi giấy phép (SSPL / Elastic License).
> - AWS **fork** thành **OpenSearch**, nay thuộc **OpenSearch Software Foundation** (Linux Foundation).
> - Năm **2024**, Elastic thêm lại lựa chọn **AGPL** cho Elasticsearch.
>
> **Hadoop ngày nay:**
> - **MapReduce** phần lớn đã được thay bằng **Apache Spark** (nhanh hơn nhiều nhờ xử lý trong bộ nhớ).
> - Trên cloud, **HDFS** thường được thay bằng **object storage** (S3, GCS, ADLS) cùng table format **Iceberg / Delta Lake**.
> - Hiểu HDFS + MapReduce vẫn là **nền tảng** để hiểu các hệ sau.
>
> **Sản phẩm stream processing** (bài giảng chưa bàn):
> - **Apache Flink**.
> - **Kafka Streams** / ksqlDB.
> - **Spark Structured Streaming**.
> - **Google Dataflow** (Apache Beam).
> - **Amazon Managed Service for Apache Flink** (tên cũ Kinesis Data Analytics).
>
> **Kafka hiện nay:** từ **Kafka 4.0 (2025)**, Kafka **bỏ hẳn ZooKeeper**, chỉ chạy chế độ **KRaft** (metadata quản lý bằng Raft ngay trong Kafka). Managed service: **Amazon MSK**, **Confluent Cloud**, **Google Managed Service for Apache Kafka**… ([bài 26](26-messaging-on-cloud.md)).

---

## 💡 Ý chính

> - **Di chuyển dữ liệu**: đưa **log file** từ các **service** sang **tầng analytics** bằng **Logstash** và **Fluentd**.
> - **Lưu trữ**: **Hadoop HDFS** (chạy **MapReduce**) hoặc datastore như **Elasticsearch** (**tìm kiếm nhanh**). Search và MapReduce bàn trong phần lưu trữ.
> - **Stream processing**: bàn **khái niệm, thách thức, cách xử lý**. **Không bàn sản phẩm chuyên stream processing** trong module này (để sau).
> - **Kafka** (đã học) làm **buffer**: dữ liệu đến **throughput cao** thì **lưu vào Kafka trước, xử lý sau**.
> - Module **tập trung vào di chuyển dữ liệu và lưu trữ dữ liệu**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "we have to take care of data movement, **that let's say, from our previous example**" | data movement. **Let's say, from our previous example**, … | Câu bị nối sai |
| "**Elastic Search**" | **Elasticsearch** | Tên sản phẩm viết liền |
| "**Map-Reduce**" | **MapReduce** | Tên chuẩn |
| "or we can store **them** in a data store" | store **it** | Không nhất quán số ít/nhiều ("data") |
| "**So one buffer for data processing.**" | **So it serves as a buffer** for data processing. | Nghe nhầm "as a" thành "one" |
| "we will leave for future and **in the short future**" | we'll leave it for the future; **in the near future** we will include it | Sai thành ngữ |
| "**But for now, we have in stream processing, Kafka,**" | **For now, for stream processing we have Kafka**, which we've already covered | Trật tự từ |
