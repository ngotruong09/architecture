# Bài 51: Stream processing: tổng quan

> **Chủ đề cuối** của phần analytics. Ta đã bàn **batch processing** khá đầy đủ: [Elasticsearch](46-elasticsearch-full-text-search.md), [Hadoop HDFS](48-hadoop-hdfs.md), [MapReduce](49-mapreduce.md) (và [Spark](50-apache-spark.md)). Còn **một mảng** trong analytics chưa bàn: **stream processing**. Bài này **không bàn sản phẩm stream processing cụ thể** (để dành cho sau). Giảng viên chỉ muốn **nhắc tới** rằng có **một mảng gọi là stream processing**, mang lại **kết quả real-time**, **analytics real-time trên dữ liệu streaming bất kỳ**.

---

## 1. Vì sao cần stream processing?

- **Dữ liệu log** là **một loại dữ liệu streaming**. Vd log **đi ra từ các microservice hay service**, và ta muốn **phân tích chúng real-time**.

### Ví dụ: phát hiện gian lận trong ứng dụng ngân hàng

```
   Giao dịch đáng ngờ ──► phát hiện sau 5–10 PHÚT (batch)?   ✗ quá muộn, tiền đã mất
                     ──► phát hiện sau vài MILI GIÂY (stream)? ✓ chặn kịp
```

- Ứng dụng là **app ngân hàng**, muốn **phát hiện gian lận**. Ta **không thể phát hiện gian lận sau 5 hay 10 phút**.
- **Bất kỳ batch processing nào** cũng **tốn ít nhất** chừng ấy thời gian. **Thông thường** nói tới batch processing là nói **hàng giờ, hàng ngày**.
- → **Stream processing** dùng khi muốn **phân tích dữ liệu trên cơ sở real-time**.

---

## 2. Nhìn lại batch workflow

```
   App ──log (real-time)──► [KAFKA] ──► LOGSTASH / FLUENTD ──┬──► HDFS ──(tích lũy ≥ 1 giờ, có khi vài ngày)──► MapReduce / Spark ──► SQL / giao diện đồ họa
                           (nếu lưu                           │
                            lượng lớn)                        └──► ELASTICSEARCH ──► search trên TOÀN BỘ dữ liệu
         ◄───────────── DỮ LIỆU CÒN "STREAMING" ──────────────►│◄──── KHÔNG còn streaming: dữ liệu đi vào STORAGE ────►
```

- Từ ứng dụng ta **chuyển log real-time**. Nếu **lưu lượng log rất lớn**, **đặt Kafka ở giữa** ([bài 44](44-logstash-in-architecture.md)). **Streaming workflow cũng làm vậy**.
- Với batch workflow, ta dùng **công cụ đơn giản** như **Logstash** hay **Fluentd**.

### Logstash / Fluentd: hấp thụ được stream, nhưng KHÔNG xử lý stream phân tán

| Làm được | Không làm được |
|---|---|
| **Hấp thụ tải streaming** đi ra từ Kafka | **Xử lý stream phân tán (distributed stream processing)** |
| **Parse** log event | Xử lý log event **trên nhiều node khác nhau**, rồi **đưa về một node** để **tổng hợp** |
| **Biến đổi từng event riêng lẻ** | Pipeline **tách nhánh (diverge)** rồi **hội tụ (converge)** lại cho thao tác khác |
| **Tổng hợp trong cùng một node** | |

- **Tuy nhiên**, chúng **cho ta "hương vị"** của stream processing: **liên tục nhận input** và **liên tục xuất dữ liệu đã xử lý**. Đó là **một dòng dữ liệu liên tục**.

### Khi đưa vào Elasticsearch hay HDFS: không còn streaming

- **Ngay khi** quyết định **đưa dữ liệu vào Elasticsearch hay HDFS**, ta nói **không còn là streaming workflow nữa**.
- **Tới đây** dữ liệu **còn streaming**, nhưng **từ Logstash trở đi**, dữ liệu **không streaming nữa**; nó **đi vào storage**.

### HDFS: xử lý hàng loạt sau khi tích lũy đủ

- Đi vào **HDFS** thì **có lẽ hợp lý** khi **xử lý hàng loạt (bulk) sau một ngày**, vì ta thường **chỉ xử lý hàng loạt** khi **đã nhận đủ lượng dữ liệu đáng kể**.
- **Thường** tích lũy **không dưới một giờ**, **có khi vài ngày**, **rồi mới xử lý**.
- Xử lý xong, dùng **giao diện SQL** hoặc **giao diện đồ họa** để **phân tích**.

### Elasticsearch: vẫn là batch, nhưng "nhanh nhẹn" hơn

- Đưa vào **Elasticsearch** thì **vẫn là quy trình batch**:
  - ta **thêm dữ liệu** vào Elasticsearch,
  - nhưng khi **search**, ta **không search** trên **dữ liệu nhận được trong phút vừa qua**, **giây vừa qua** hay **vài mili giây vừa qua**,
  - ta **search trên toàn bộ dữ liệu** trong Elasticsearch.
- → **Cũng là use case kiểu batch**, nhưng **nhanh nhẹn (agile) hơn nhiều so với HDFS**, vì query trong Elasticsearch **nhỏ**, **độ trễ rất thấp** so với HDFS + MapReduce.

| | Thời gian điển hình |
|---|---|
| **MapReduce job** | **Từ vài phút tới hàng giờ**: 10 phút, nửa giờ, cả giờ |
| **Elasticsearch query** | **Vài giây**, **tối đa một phút** |

- Elasticsearch **có thể query** dữ liệu **mới đến**, nhưng **thường không phải use case** của nó. Nếu quan tâm **dữ liệu có trong vài mili giây hay vài giây vừa qua**, ta **không dùng Elasticsearch**.

---

## 3. Streaming workflow

```
   NGUỒN 1 ──┐                                                                     ┌──► ARCHIVE
   NGUỒN 2 ──┼──► [KAFKA] ──► STREAM PROCESSING ENGINE ──► [KAFKA] ──────────────┼──► NOTIFICATION
   NGUỒN 3 ──┘    (buffer      (Storm / Flink /               (buffer đầu ra:    └──► REAL-TIME DASHBOARD
                   đầu vào)     Spark Streaming)               đích không hấp thụ
                                • phân tán, nhiều node          kịp tốc độ cao)
                                • độ trễ MILI GIÂY
                                • thông lượng CỰC CAO
```

- Với loại xử lý này, ta **làm khác**: **thay vì** xử lý hay **lưu** dữ liệu vào **Elasticsearch hay HDFS**, ta **đưa dữ liệu thẳng vào một stream processing engine**.

### Chọn engine nào?

| Nhu cầu | Engine |
|---|---|
| **Xử lý rất đơn giản**, làm được **trên một node** | **Logstash** hoặc **Fluentd** cũng được |
| **Tổng hợp dữ liệu từ nhiều node** rồi xử lý, tức **xử lý stream phân tán** | **Không làm được** trên Logstash / Fluentd. Cần **Storm**, **Flink**, hoặc **Spark Streaming** |

| Engine | Đặc điểm |
|---|---|
| **Spark Streaming** | Chạy **một batch rất nhỏ** với **lượng dữ liệu rất nhỏ**, gọi là **micro-batching**. Nhưng **mỗi batch có overhead**, nên **không hiệu quả bằng** engine streaming **native** như Storm và Flink |
| **Storm** | **Đã từng rất phổ biến**, nhưng nay là **công cụ cũ** so với Flink |
| **Flink** | **Mới nhất** cho stream processing, **đang trở thành lựa chọn phổ biến** |

### Kafka làm buffer ở CẢ HAI đầu

- Dữ liệu **ra khỏi stream processing engine** thường được **đưa vào Kafka**, vì **đích có thể không hấp thụ được** dữ liệu **đến với tốc độ rất cao**.
  - Có **nhiều nguồn dữ liệu** đi vào Kafka, và **Kafka chịu được**.
  - **Stream processing engine** **cũng chịu được** dữ liệu **lưu lượng rất cao**.
  - Rồi ta **lại đưa vào Kafka**, vì Kafka **đệm được dữ liệu**. Nếu từ đây dữ liệu **đi vào archive**, **gửi notification**, hay **vào real-time dashboard**, và các đích này **không hấp thụ kịp**, thì **Kafka làm buffer ở giữa**.
- **Nếu không**, stream processing engine **có thể đẩy thẳng** dữ liệu vào **các đích cuối**.
- → Lý do đặt **Kafka ở giữa** là để **làm buffer**, **cả phía input lẫn phía output**.

---

## 4. Thách thức và tính chất của streaming workflow

| Tính chất / thách thức | Chi tiết |
|---|---|
| **Độ trễ rất thấp** | Stream processing engine phải **xử lý dữ liệu trong vài mili giây**, **giữ dữ liệu liên tục chuyển động**. Có **buffer ở phía input và output** để **hấp thụ cú sốc** về lượng dữ liệu đổ vào hệ thống (có thể **đột ngột rất nhiều dữ liệu**) |
| **Thông lượng cực cao** | Có thể có **rất nhiều nguồn** **đổ dữ liệu** vào streaming engine |
| **Event đến muộn (late events)** | Một số event **đến sau một lúc**, **không đến ngay**; **bị trễ**, có khi **vài phút**, có khi **vài giờ**. Engine phải **xử lý được** các event này |
| **Event không theo thứ tự (out-of-order)** | Vd **event 2 đến trước event 1**. Engine phải **xử lý được** tình huống này |
| **Dữ liệu bị thiếu (missing data)** | Phải **xử lý được** khi **thiếu dữ liệu** |
| **Fault tolerance** | Nếu **một node chết**, ở **phía consumer / input**, hay **chính node stream processing**, thì khi **node đó trở lại**, phải **replay được event** |
| **High availability** | Vì engine **phân tán**, nó **cho tính sẵn sàng cao**, vốn **luôn là yêu cầu** với **mọi hệ thống chạy production** |

- **Tất nhiên**, đặt một stream processing engine vào thì **phải viết nhiều script / code** để **lo các vấn đề này**. Nhưng **stream processing framework** giúp **xử lý các tình huống này dễ dàng hơn**.

> Xem thêm: [Back pressure](../reliability/37-fail-fast-shed-load-back-pressure.md), [Asynchronous processing](../scalability/15-asynchronous-processing.md)

---

## 5. Kết

- Đây là **tổng quan ngắn** về stream processing. Trong **analytics** có **rất nhiều use case** cho stream processing.
- Với **xử lý dữ liệu log**, ta **cũng có thể muốn dùng stream processing** **khi cần phân tích log ngay lập tức**.
- Đến đây **phần analytics cho dữ liệu log** đã **xong**.

### So sánh nhanh ba kiểu

| | Batch (HDFS + MapReduce/Spark) | Elasticsearch | Stream processing |
|---|---|---|---|
| **Dữ liệu được xử lý** | Đã **tích lũy** (≥ 1 giờ, vài ngày) | **Toàn bộ** dữ liệu đã lưu | **Ngay khi đến** |
| **Độ trễ** | **Phút → giờ** | **Giây → tối đa 1 phút** | **Mili giây** |
| **Ví dụ** | Báo cáo exception theo tháng | Tìm log theo từ khóa | **Phát hiện gian lận** |

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Các khái niệm cốt lõi của stream processing** (cách framework giải các thách thức ở mục 4):
>
> | Khái niệm | Ý nghĩa |
> |---|---|
> | **Event time vs processing time** | Thời điểm event **xảy ra** khác thời điểm **được xử lý**. Tính toán đúng phải theo **event time** |
> | **Watermark** | "Mốc" báo rằng engine **coi như đã nhận đủ** event trước thời điểm T. Đây là cách xử lý **out-of-order**. Event đến sau watermark là **late event**: bỏ, hoặc xử lý theo **allowed lateness / side output** |
> | **Window** | **Tumbling** (cửa sổ cố định không chồng nhau), **sliding** (chồng nhau), **session** (theo khoảng nghỉ hoạt động) |
> | **Stateful processing** | Giữ **state** theo key (vd tổng giao dịch của từng thẻ), cần cho tổng hợp và join |
> | **Checkpoint** | Flink chụp **snapshot nhất quán** của toàn bộ state + offset Kafka (thuật toán kiểu **Chandy–Lamport**, barrier bất đồng bộ). Khi lỗi, **khôi phục state** và **replay từ offset** đã lưu, đúng ý "replay event" của bài giảng |
> | **Exactly-once** | Kết hợp checkpoint + nguồn replay được (Kafka) + sink **transactional / idempotent** (vd Kafka transactions, two-phase commit sink) |
> | **Backpressure** | Engine **tự làm chậm** nguồn khi phía sau không kịp ([reliability/37](../reliability/37-fail-fast-shed-load-back-pressure.md)) |
>
> **Ví dụ phát hiện gian lận bằng Flink SQL** (window function dạng TVF, có watermark):
>
> ```sql
> CREATE TABLE transactions (
>   card_id    STRING,
>   amount     DECIMAL(12,2),
>   event_time TIMESTAMP(3),
>   WATERMARK FOR event_time AS event_time - INTERVAL '30' SECOND   -- chấp nhận trễ 30 giây
> ) WITH ('connector' = 'kafka', 'topic' = 'transactions', 'format' = 'json', ...);
>
> -- thẻ có > 5 giao dịch trong 1 phút → nghi gian lận
> SELECT card_id, window_start, COUNT(*) AS tx_count, SUM(amount) AS total
> FROM TABLE(TUMBLE(TABLE transactions, DESCRIPTOR(event_time), INTERVAL '1' MINUTE))
> GROUP BY card_id, window_start, window_end
> HAVING COUNT(*) > 5;
> ```
>
> **Bức tranh sản phẩm hiện nay:**
> - **Apache Flink**: chuẩn de facto cho stream processing có state. **Flink 2.0** ra năm **2025**, hướng tới state tách rời (disaggregated) trên object storage. Dịch vụ managed: **Amazon Managed Service for Apache Flink**, **Confluent Cloud for Apache Flink**, **Ververica**.
> - **Apache Storm**: phần lớn là **legacy**. Twitter từng thay bằng Heron (nay cũng ít dùng).
> - **Spark Structured Streaming**: micro-batch, hợp khi team đã dùng Spark cho batch ([bài 50](50-apache-spark.md)).
> - **Kafka Streams / ksqlDB**: **thư viện** nhúng trong ứng dụng Java, không cần cluster riêng; đọc và ghi Kafka.
> - **Apache Beam / Google Dataflow**: một API cho cả batch và stream, chạy trên nhiều runner.
> - **Đích cho real-time dashboard**: các kho OLAP real-time như **Apache Druid**, **Apache Pinot**, **ClickHouse** nhận dữ liệu từ Kafka và query trong mili giây. Đây là thứ thay chỗ Elasticsearch khi cần "dữ liệu vài giây vừa qua".
>
> **Phân loại độ trễ:**
> - **Batch**: phút → giờ.
> - **Micro-batch**: khoảng 100 ms → vài giây.
> - **Native streaming**: vài ms → chục ms.
> - Elasticsearch là **near real-time** (refresh mặc định 1 giây) cho **search**, không phải engine xử lý stream.
>
> Kiến trúc kết hợp batch và stream (**Lambda / Kappa**) đã nhắc ở [bài 41](41-analytics-layer-intro.md).

---

## 💡 Ý chính

> - Đã bàn **batch** (Elasticsearch, Hadoop HDFS, MapReduce). Còn **stream processing**: **analytics real-time** trên **dữ liệu streaming** (log là một loại). **Không bàn sản phẩm cụ thể** ở đây.
> - **Cần stream khi** kết quả phải **real-time**, vd **phát hiện gian lận ngân hàng**, không thể đợi 5–10 phút. Batch **thường tính bằng giờ, ngày**.
> - **Logstash / Fluentd** (có thể sau Kafka) **hấp thụ được stream**, **parse, biến đổi, tổng hợp trong một node**, cho "**hương vị**" streaming. Nhưng chúng **không xử lý stream phân tán** (xử lý nhiều node rồi gộp, pipeline tách/hội tụ).
> - **Đưa vào HDFS hay Elasticsearch** thì **không còn streaming**:
>   - **HDFS**: tích lũy **≥ 1 giờ / vài ngày** rồi xử lý hàng loạt (MapReduce **phút → giờ**);
>   - **Elasticsearch**: vẫn kiểu batch nhưng **nhanh nhẹn hơn** (query **giây → ≤ 1 phút**), search trên **toàn bộ dữ liệu**, **không dành cho dữ liệu vài ms/giây vừa qua**.
> - **Streaming workflow**: **nguồn → Kafka → stream processing engine → Kafka → đích** (archive, notification, real-time dashboard). **Kafka làm buffer cả hai đầu**; không cần thì engine ghi thẳng.
> - **Engine**:
>   - xử lý đơn giản một node thì **Logstash/Fluentd**;
>   - xử lý phân tán thì **Storm** (cũ), **Flink** (mới, đang phổ biến), **Spark Streaming** (**micro-batch**, có overhead, kém hiệu quả hơn native).
> - **Yêu cầu / thách thức**:
>   - **độ trễ mili giây**, **thông lượng cực cao** (nhiều nguồn), buffer hấp thụ cú sốc;
>   - xử lý **event trễ** (phút/giờ), **sai thứ tự**, **thiếu dữ liệu**; framework giúp việc này dễ hơn;
>   - **fault tolerance** (**replay event** khi node hồi phục) và **HA** (nhờ phân tán).
> - Log cũng dùng stream processing khi **cần phân tích ngay**. Kết thúc phần **analytics**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "as we have covered Elasticsearch, **Adobe** and HDFS and **Mapreduce**" | Elasticsearch, **Hadoop** HDFS and **MapReduce** | Nghe nhầm "Hadoop" thành "Adobe"; tên chuẩn MapReduce |
| "**and there's something that we are not going to cover any product** that is used for stream processing" | and we are **not going to cover any product** used for stream processing | Nói vấp |
| "**That's something I'll leave it for the future**" | That's something I'll leave for the future | Thừa tân ngữ |
| "**So let's say we want that our logs are coming out of** our microservices" | Say our logs are coming out of our microservices | Nói vấp |
| "**we can transfer a log at on a real time basis**" | we can transfer logs **on a real-time basis** | Thừa "at" |
| "**they can those log events can be individually transformed**" | those log events can be individually transformed | Nói vấp |
| "**The distributed processing or something like that, that we process**" | Distributed processing, where we process log events on different nodes… | Nói vấp |
| "**So then only we can process that data.**" | **Only then can we** process that data | Văn nói Ấn Độ; đảo ngữ |
| "**because Elasticsearch also we will add more data to the Elasticsearch, but we are not when we are doing search**" | because, although we keep adding data to Elasticsearch, when we search… | Nói vấp |
| "**So we are so Elasticsearch queries can be done on the data that is arrived lately, but the, that is generally not the use case**" | Elasticsearch queries can be run on data that **arrived recently**, but that is generally not the use case | Nói vấp; "is arrived lately" sai |
| "**Now that this stream processing engine could have been** Logstash also" | **Now, this** stream processing engine could have been Logstash | Thừa "that" |
| "**that is called as micro batching**" | that is called **micro-batching** | "called as" là văn nói Ấn Độ |
| "**So it's not that efficient as** the native streaming processes" | It's **not as efficient as** native stream processors | So sánh sai cấu trúc |
| "**Storm already has been a popular option**" | Storm **has already been** a popular option | Trật tự từ |
| "**or it is notification is being sent**" | or **a notification** is being sent | Nói vấp |
| "**of these stream- streaming workflows**" | of these streaming workflows | Nói vấp |
| "**has to work has to process** the data in milliseconds" | has to process the data in milliseconds | Lặp |
| "**how much data that can flow in into a system**" | how much data can flow **into** the system | Thừa từ |
| "**because there can be multiple multiple sources**" | multiple sources | Lặp |
| "**they can come after some time they may not come immediately**" | they can arrive late; they may not come immediately | Thiếu dấu câu |
| "**stream processing frameworks makes us easy to handle**" | stream processing frameworks **make it easy for us to** handle | Sai chủ-vị, cấu trúc |
| "**which is also an always a requirement**" | which is **always a requirement** | Nói vấp |
| "**For log processing of- for log processing log data processing also**" | For log data processing too | Nói vấp |
