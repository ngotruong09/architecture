# Bài 43: Logstash: kiến trúc và cách hoạt động

> Việc đầu tiên trong [lộ trình analytics](42-analytics-platform-products-roadmap.md) là **di chuyển log file**. Có **rất nhiều service hoặc ứng dụng đang chạy** và **sinh log**. Làm sao **thu thập** các log này và **chuyển** chúng tới **giải pháp lưu trữ** để **phân tích**? Công cụ cho việc đó là **Logstash**. Bài này xem **Logstash hoạt động và được thiết kế thế nào**. Cách dùng Logstash để chuyển file từ services tới storage sẽ bàn ở bài sau.

---

## 1. Logstash như một "đường ống" (pipe)

```
   DỮ LIỆU VÀO ══════════════════ PIPE (Logstash) ══════════════════► DỮ LIỆU RA
   (một đầu)            bên trong: TRANSFORM, FILTER dữ liệu          (đầu kia)
```

- Có thể coi Logstash **như một đường ống**:
  - **đưa dữ liệu vào một đầu**,
  - **nhận dữ liệu ở đầu kia**,
  - **bên trong ống**, có thể **biến đổi (transform)** hoặc **lọc (filter)** dữ liệu.

---

## 2. Ví dụ: Apache access log → Elasticsearch

```
   ┌─────────────────┐  pull / push   ┌──────────────────────────── LOGSTASH ─────────────────────────────┐
   │  Apache server  │ ─────────────► │ INPUT PLUGIN ──► QUEUE ──► FILTER PLUGIN ──► OUTPUT PLUGIN ───────┼──► Elasticsearch
   │  access.log     │  (log event)   │  nhận input     (memory    parse: Grok,       gửi tới đích        │
   │  (+ agent gửi   │ ◄──── ack ──── │                  / file)   Dissect, JSON…                         │
   │   log)          │                │                    ▲                               │              │
   └─────────────────┘                │                    └──── ack: XÓA khỏi queue ◄─────┘ ◄── ack ─────┼─── từ Elasticsearch
                                      └───────────────────────────────────────────────────────────────────┘
```

- Có **một Apache server** **liên tục ghi log** mọi **access request** tới nó.
- **Một dòng** trong **Apache log** đó, gọi là **log event**. Vd (định dạng Apache combined log):

  ```
  127.0.0.1 - frank [10/Oct/2000:13:55:36 -0700] "GET /apache_pb.gif HTTP/1.0" 200 2326 "http://www.example.com/start.html" "Mozilla/4.08"
  ```

- Ta muốn log event này **đi tới Elasticsearch** để **phân tích** các dòng log.

### Dữ liệu vào Logstash bằng cách nào?

| Cách | Ghi chú |
|---|---|
| **Logstash pull** dữ liệu từ Apache server | |
| Dữ liệu **được push vào Logstash** bởi **máy nằm trên Apache server** | **Apache server tự nó không push được**, cần **phần mềm khác** làm việc đó. **Chính Logstash làm được**; sẽ bàn sau |

- **Tạm thời** giả sử **có cách nào đó** để **pull hoặc push dữ liệu vào Logstash**. Dữ liệu ở đây là **các log event** do **Apache server** sinh ra.

---

## 3. Các bước xử lý bên trong Logstash

### Bước 1: Input plugin, nhận dữ liệu

- **Input plugin** chịu trách nhiệm **nhận input**.

### Bước 2: Queue, xác nhận cho nguồn

- **Nhận input xong**, nó được **đưa ngay vào một queue**, để có thể **xác nhận (ack) với nguồn dữ liệu** rằng **Logstash đã nhận input**, và **chuyển sang input tiếp theo**.

| Loại queue | Đặc điểm | Khi nào dùng |
|---|---|---|
| **Memory-based** | **Khá nhanh**. Nhưng **Logstash chết** thì **mất các event** này | Ở chỗ **chấp nhận được** việc mất dữ liệu |
| **File-based** (persistent) | **Độ tin cậy cao**: nếu Logstash **crash** rồi **khởi động lại**, dữ liệu **đã nằm trong queue** **được chuyển tiếp tiếp** | Ở chỗ **không chấp nhận** mất dữ liệu |

- **File-based queue** là thứ **đem lại reliability** cho Logstash: **kể cả khi đã nhận dữ liệu rồi mới chết**, dữ liệu **vẫn an toàn trong queue của Logstash** và **được chuyển tiếp sau**.

### Bước 3: Filter plugin, xử lý / biến đổi

- **Filter plugin** **lấy dữ liệu ra khỏi queue** và **xử lý** nó. Có **nhiều plugin xử lý** sẵn có.
- Vd cần **chuyển** một **file CSV** (comma-separated). Ở đây là **file phân cách bằng khoảng trắng (space-separated)**, file Apache. Ta muốn **chuyển sang JSON**, vì đó là **định dạng lưu được vào Elasticsearch**.

| Filter plugin | Dùng cho |
|---|---|
| **JSON** | Parse JSON |
| **Grok** | **Parser tổng quát, mạnh** |
| **Dissect** | **Parser tổng quát, mạnh** |

- **Dùng filter plugin nào** thì ta cũng **parse được log event từ định dạng này sang định dạng khác**.

### Bước 4: Output plugin, gửi tới đích, rồi ack ngược về queue

- Biến đổi xong, **output plugin** **lấy output đã biến đổi** và **gửi tới đích**, ở đây là **Elasticsearch**.
- Khi nhận **ack từ Elasticsearch** rằng **đã nhận dữ liệu** từ output plugin, **ack này đi ngược về tận queue**: **có thể xóa dữ liệu này khỏi queue**.
- → Logstash **nhận dữ liệu tin cậy**: queue **nhận dữ liệu**, và **chỉ xóa dữ liệu khỏi queue** **sau khi** nó đã **được đẩy tin cậy tới đích**.

---

## 4. Vai trò từng thành phần

| Thành phần | Trách nhiệm |
|---|---|
| **Input plugin** | **Thu thập dữ liệu** (xem cách nó lắp vào kiến trúc tổng thể ở bài sau) |
| **Output plugin** | **Chuyển dữ liệu tới đích** |
| **Filter plugin** | **Biến đổi / parse** dữ liệu |
| **Queue** | Đảm bảo dữ liệu **được chuyển tin cậy**, tức giao **ít nhất một lần (at-least-once)** |

---

## 5. At-least-once: có thể TRÙNG LẶP

```
   Output ──► Elasticsearch: ĐÃ nhận ✓
                    │ ack đang trên đường về...
   Logstash CHẾT ✗  (chưa nhận ack, chưa xóa khỏi queue)
                    │
   Logstash khởi động lại ──► gửi LẠI event đó ──► Elasticsearch nhận LẦN 2 (trùng!)
```

- **Đôi khi**: dữ liệu **đã tới đích**, nhưng **Logstash chết** nên **chưa nhận được ack**. Khi **khởi động lại**, nó **có thể giao lại dữ liệu**.
- → Trong **một số trường hợp hiếm**, có thể **trùng lặp**: Logstash có thể giao dữ liệu **hai hoặc ba lần**, **tùy nó chết bao nhiêu lần**.
- **Đảm bảo** là: dữ liệu **sẽ được giao ít nhất một lần**.

### Bài học cho mọi giải pháp streaming

- Trong **bất kỳ giải pháp streaming nào**, ta **luôn tính tới khả năng** dữ liệu **được giao nhiều lần**.
- → Phải **xây vào ứng dụng**: khi dữ liệu **được giao nhiều lần** thì **theo dõi thế nào** và **xử lý thế nào**.

> Xem thêm: [RabbitMQ: at-least-once delivery](24-rabbitmq-architecture.md)

---

## 6. Backpressure: kiểm soát luồng request

```
   Nguồn ──► INPUT ──► QUEUE ████████████░░ ──► OUTPUT ──► Elasticsearch (CHẬM 🐢)
                         │ queue PHÌNH RA
                         │ vượt NGƯỠNG
                         ▼
             NGỪNG nhận dữ liệu từ nguồn (BACKPRESSURE)
                         │ queue VƠI bớt
                         ▼
             NHẬN request lại
```

- **Tính năng hay** khác của Logstash, và **cũng có trong mọi giải pháp streaming**: nó **theo dõi tải hiện tại** trên Logstash.
- Vd **đích không nhận kịp** **tốc độ** request đang đổ về: **Elasticsearch** **không chịu nổi tải** Logstash đẩy vào.
  - **Queue sẽ bắt đầu phình ra**, vì Elasticsearch **đang chạy chậm**.
  - Logstash **thấy queue đang dồn lên**. Khi **vượt một ngưỡng nhất định**, nó **ngừng nhận dữ liệu từ nguồn**.
  - → Đó là cách nó **áp dụng backpressure**.
- **Khi queue vơi bớt**, nó **nhận request trở lại**. Đó là cách **luồng request được kiểm soát**.

> Xem thêm: [Fail fast, shed load, back pressure](../reliability/37-fail-fast-shed-load-back-pressure.md)

---

## 7. Nguồn input

| Loại nguồn | Ví dụ |
|---|---|
| **Log** | **Access log**, **application log**, **system log**, **database log** |
| **Streaming không phải log** | **Twitter** (streaming input), **event từ nguồn mạng** như **HTTP** |

- Input **không nhất thiết là log**. Có thể chỉ là **các event streaming** đang **xảy ra ở đâu đó**, được **stream vào Logstash**.
- **Input plugin** của Logstash được thiết kế để **xử lý nhiều loại input**.

### Kiến trúc plugin

- Input plugin **không nhất thiết do Logstash tạo**, mà **có thể do vendor khác**. Nhờ **kiến trúc plugin** của Logstash, ta **cắm vào plugin nào cần** cho **loại input cụ thể**.

| Input plugin | Dùng khi |
|---|---|
| **File** | Lấy **log file** làm nguồn |
| **Beats** | Theo bài giảng: **một loại plugin Logstash cung cấp**, thường dùng để **chuyển file đi** (sẽ bàn sau; xem Bổ sung) |
| **HTTP** | Log event / event từ **nguồn HTTP** |
| **JMS** | Nguồn **JMS** |
| **Redis**, **Kafka**, **Elasticsearch** | Đọc từ các hệ này |

- Thực ra Logstash **không cần biết input đến từ đâu**. Input **có thể đến từ Elasticsearch** rồi **lại đi vào Elasticsearch**.
- → Logstash **không quan tâm nguồn input là gì** hay **đích là gì**. Ta có **đủ plugin** để dùng **tùy input và output**.

---

## 8. Output

| Output plugin | Đích |
|---|---|
| **Elasticsearch** | Phân tích, tìm kiếm |
| **Redis** | |
| **HDFS** | **Hadoop** |
| **S3** | **Amazon S3** (object storage) |
| **Kafka** | |
| **File** | |
| **Email** | |

- **Đích là gì** thì có **output plugin tương ứng**.

### Mục đích theo đích

```
                              ┌──► NAGIOS (monitoring)        → ALERT
   log event ──► LOGSTASH ────┼──► Hadoop / Elasticsearch      → PHÂN TÍCH
                              └──► Google Cloud Storage / S3   → LƯU TRỮ (archive)
```

| Mục đích | Đích |
|---|---|
| **Cảnh báo (alert)** | Vd **Nagios**, một **công cụ monitoring**: thứ gì **trong log** **quan trọng như một cảnh báo** thì gửi sang Nagios **dưới dạng alert** |
| **Phân tích** | **Hadoop** hoặc **Elasticsearch** |
| **Lưu trữ (archive)** | **Google Cloud Storage** hoặc **Amazon S3** |

---

## 9. Queue: tóm lại và hướng tiếp theo

- **Filter plugin** và **queue** đã bàn ở trên.
- Khi **không cần bền**, dùng **memory-based queue**: từ **input plugin**, mọi thứ được **chuyển sang output plugin**. **Vẫn có queue**, nhưng là **queue trong bộ nhớ**, nên **khá nhanh**, đổi lại **Logstash chết thì mất event**.
  - **Chấp nhận được** thì dùng **memory-based queue**. **Không chấp nhận được** thì dùng **file-based queue**.
- Ta sẽ thấy **không phải lúc nào cũng dựa vào queue của Logstash**. Có thể dùng **queue bên ngoài** để **tin cậy hơn nữa** (bài sau).

---

## 10. Logstash là công cụ TÍCH HỢP

- **Tùy use case** mà dùng Logstash.
- Nó là **công cụ tích hợp (integration tool)**: **tích hợp dữ liệu streaming** **từ nguồn tới đích**, bằng cách **chuyển dữ liệu tin cậy** từ nguồn tới đích.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Ví dụ pipeline Logstash** cho Apache access log → Elasticsearch:
>
> ```ruby
> input {
>   beats { port => 5044 }                       # nhận từ Filebeat trên máy Apache
>   # file { path => "/var/log/apache2/access.log" }   # hoặc đọc file trực tiếp
> }
> filter {
>   grok { match => { "message" => "%{COMBINEDAPACHELOG}" } }   # parse dòng log thành field
>   date { match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ] } # đặt @timestamp theo giờ trong log
>   fingerprint { source => "message" target => "[@metadata][fp]" method => "SHA256" }
> }
> output {
>   elasticsearch {
>     hosts       => ["https://es:9200"]
>     index       => "apache-access-%{+YYYY.MM.dd}"
>     document_id => "%{[@metadata][fp]}"   # id cố định → gửi trùng chỉ GHI ĐÈ, không nhân bản
>   }
> }
> ```
>
> Dòng `document_id` từ **fingerprint** là cách phổ biến biến **at-least-once** thành **idempotent**. Đây chính là câu trả lời cho câu hỏi "xử lý giao trùng thế nào" mà bài giảng đặt ra.
>
> **Kiến trúc thực tế chi tiết hơn:**
> - Input ghi event vào queue. Các **pipeline worker** (`pipeline.workers`, mặc định bằng số CPU core) lấy event **theo batch** (`pipeline.batch.size`, mặc định 125) và chạy **filter + output** trong cùng worker.
> - **Memory queue** là **mặc định**. **Persistent queue** bật bằng `queue.type: persisted`, giới hạn bằng `queue.max_bytes` (mặc định 1 GB).
> - **Dead Letter Queue (DLQ)**: event bị Elasticsearch từ chối (vd sai mapping) được ghi riêng để xử lý lại, thay vì kẹt pipeline hoặc mất.
> - **Backpressure có với cả memory queue**: queue đầy thì input bị chặn. Nhưng chỉ hiệu quả nếu **nguồn biết chờ** (Filebeat, Kafka consumer). Với nguồn "bắn rồi quên" như **UDP syslog**, backpressure nghĩa là **mất dữ liệu**. Đây là một lý do dùng queue ngoài như Kafka hay Redis ở bài sau.
>
> **Grok vs Dissect:**
> - **Grok** dùng **regex** (có hơn 100 pattern sẵn như `%{IP}`, `%{COMBINEDAPACHELOG}`), linh hoạt nhưng **chậm hơn**.
> - **Dissect** tách theo **ký tự phân cách cố định**, **nhanh hơn nhiều**, hợp với log có format ổn định.
>
> **Beats không phải plugin của Logstash.** **Beats** (Filebeat, Metricbeat, Packetbeat, Winlogbeat…) là các **agent nhẹ viết bằng Go** của Elastic, cài trên **máy nguồn**. Logstash có **beats input plugin** để nhận dữ liệu từ chúng. Đây chính là "phần mềm khác" để **push log từ Apache server** mà bài giảng nhắc. Hiện Elastic khuyến khích **Elastic Agent** (quản lý tập trung bằng Fleet).
>
> **Logstash không bắt buộc:** Filebeat / Elastic Agent có thể gửi **thẳng vào Elasticsearch** và dùng **ingest pipeline** của Elasticsearch để parse. Logstash hữu ích khi cần biến đổi phức tạp, nhiều đích, hoặc buffer. Các lựa chọn nhẹ hơn: **Fluent Bit**, **Vector**, **OpenTelemetry Collector**.
>
> **Lặt vặt:**
> - **S3** là **Simple Storage Service**, một **object storage**, không phải "file service" ([bài 15](15-cloud-storage-static-data.md)).
> - **Twitter input plugin** vẫn tồn tại, nhưng API của X (Twitter) từ 2023 đã **giới hạn và tính phí**, nên ví dụ này ít thực tế.
> - Ngoài Nagios, các plugin output cảnh báo phổ biến hiện nay là PagerDuty, HTTP webhook, hoặc dùng **Kibana alerting** / Prometheus Alertmanager.

---

## 💡 Ý chính

> - Vấn đề: **nhiều service sinh log**. Cần **thu thập** và **chuyển** log tới **storage để phân tích**. Công cụ: **Logstash**.
> - Logstash **như một đường ống**: **vào một đầu, ra đầu kia**, bên trong **transform / filter**.
> - Ví dụ: **Apache access log** (mỗi dòng là một **log event**) → **Elasticsearch**. Dữ liệu được Logstash **pull**, hoặc **phần mềm trên máy Apache push** vào (Apache tự không push được).
> - **Luồng xử lý**:
>   1. **Input plugin** nhận dữ liệu.
>   2. Đưa ngay vào **queue** rồi **ack cho nguồn**. Queue có thể là **memory** (nhanh, chết thì mất) hoặc **file-based** (tin cậy, crash vẫn còn).
>   3. **Filter plugin** **parse/biến đổi** (vd log phân cách khoảng trắng → **JSON**, dùng **JSON / Grok / Dissect**).
>   4. **Output plugin** gửi tới đích. **Đích ack thì mới xóa khỏi queue**.
> - **At-least-once**: crash sau khi giao nhưng trước khi nhận ack thì **gửi lại**, có thể **trùng 2–3 lần**. **Mọi hệ streaming** đều phải **xây ứng dụng xử lý được giao trùng**.
> - **Backpressure**: đích chậm thì **queue phình**; **vượt ngưỡng** thì **ngừng nhận** từ nguồn; **queue vơi** thì nhận lại.
> - **Input** đa dạng:
>   - access/application/system/database log, Twitter, HTTP;
>   - plugin: **File, Beats, HTTP, JMS, Redis, Kafka, Elasticsearch**;
>   - **kiến trúc plugin** (plugin có thể của vendor khác);
>   - Logstash **không quan tâm nguồn và đích**.
> - **Output**: **Elasticsearch, Redis, HDFS, S3, Kafka, File, Email**. Dùng cho **alert** (Nagios), **phân tích** (Hadoop, Elasticsearch), **lưu trữ** (GCS, S3).
> - Có thể dùng **queue bên ngoài** để **tin cậy hơn** (bài sau).
> - Logstash là **công cụ tích hợp**, **chuyển dữ liệu streaming tin cậy** từ nguồn tới đích.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**So there's the problem.**" | **So that's the problem.** | Nghe nhầm |
| "We are going to look first **how to collect, and move** log files" | We'll first look at how to collect and move log files | Thiếu "at" |
| "**Those kind of** operations" | **Those kinds of** operations | Số nhiều |
| "**Apache Log**" | **Apache log** | Không cần viết hoa |
| "**So something like that, it works.**" | **That's roughly how it works.** | Văn nói |
| "the data is safe **there in with** Logstash queue" | the data is safe **in the Logstash queue** | Nói vấp |
| "this data can be later on **move** forward" | can later be **moved** forward | Sai dạng động từ |
| "**Filter Plugin pulls out** that data" | The **filter plugin pulls** that data out | Viết hoa không cần |
| "There are more generic powerful **parcels**" | more generic, powerful **parsers** | Nghe nhầm |
| "**it's queue** … **it's destination**" (nhiều lần) | **its** queue … **its** destination | Chính tả its/it's |
| "**Then it's responsibility** is to move the data" | **The output plugins' responsibility** is to move the data | Chủ ngữ không rõ |
| "**that we may deliver the... Logstash may deliver**" | Logstash may deliver the data twice or thrice | Nói dở |
| "**if when data is delivered multiple times, what do we do with...**" | when data is delivered multiple times, how do we track and handle it? | Nói dở |
| "the load that Logstash is throwing on **Elasticcache, Elasticsearch, actually**" | the load Logstash is throwing on **Elasticsearch** | Giảng viên tự sửa (ElastiCache là dịch vụ cache khác) |
| "**So what Logstash will do is, what will happen in Logstash is**" | What happens in Logstash is | Lặp |
| "So when the queue is **eased out**" | when the queue **drains / eases** | Diễn đạt |
| "**So we discussed in this example, so we can get logs**" | As in this example, we can get logs into Logstash | Nói vấp |
| "**For that matter, even if, let's say we are getting Twitter input**" | Even if we are getting Twitter input | Nói vấp |
| "this Logstash input **plugin are** designed" | these Logstash input **plugins are** designed | Số nhiều |
| "**Beats is another kind of plugin which is provided by Logstash**" | **Beats** are lightweight shippers from Elastic, received by Logstash's **beats input plugin** | Không chính xác (xem Bổ sung) |
| "**It's provided by Logstash itself, we'll come to that.**" | (lặp ý trên) | Thừa |
| "**So similarly on output and our output can be** Elasticsearch" | Similarly, on the output side, our output can be Elasticsearch | Nói vấp |
| "S3 which is **Amazon File Service**" | S3, which is **Amazon Simple Storage Service** | Nói nhầm tên dịch vụ |
| "**Files, Emails**" | **file, email** | Tên plugin là `file`, `email` |
| "**which is essentially that from input plugin, we'll be transmitting**" | in which events go from the input plugin to the output plugin | Nói vấp |
| "**We will see that not in every case, we rely on Logstash queue architecture, or Logstash queue**" | We'll see that **we don't always rely on** the Logstash queue | Trật tự từ |
| "**anything that is coming out of Log, and it is important for... Important as an alert**" | anything coming out of the logs that is important as an alert | Nói dở |
| "from **it's source to it's end**" | from **its source to its destination** | Chính tả |
