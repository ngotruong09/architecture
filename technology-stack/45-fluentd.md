# Bài 45: Fluentd (và Fluent Bit)

> Có **khá nhiều công cụ tốt** làm được việc của [Logstash](43-logstash-architecture.md), vd **Scribe** (của Facebook) và **Flume** (của Apache). Bài này bàn thêm **một công cụ nữa: Fluentd**. Nó **giống Logstash**, nhưng có **vài khả năng khác** mà ta **đặc biệt quan tâm**.

---

## 1. Fluentd vs Logstash: nhìn chung

| Tiêu chí | Fluentd | Logstash |
|---|---|---|
| **Tính năng** | **Có mọi tính năng của Logstash** | |
| **Tuổi đời** | Theo bài giảng: **lâu đời hơn Logstash** (xem đính chính ở Bổ sung) | |
| **Plugin** | **Nhiều hơn hẳn** Logstash | |
| **Điểm lợi** | **Vài khả năng Logstash không có** (mục 2–4) | **Thuộc ELK stack** (Elasticsearch, Logstash, Kibana) |

### Khi nào dùng cái nào?

- **Đang dùng Elasticsearch** thì **dùng Logstash cũng hợp lý**, vì nó **cùng một stack**.
- **Không dùng Elasticsearch**, làm **việc khác**, thì **cũng có thể dùng Fluentd**, vì nó **có đúng các khả năng đó** **cộng thêm vài khả năng** **Logstash không có**.
- Thậm chí **dùng Fluentd với Elasticsearch** cũng **không có gì sai**.

---

## 2. Memory footprint nhỏ

```
   MEMORY FOOTPRINT (theo bài giảng)
   Logstash    ████████████████████████████  cỡ GB   ── không hợp làm agent trên máy app
   Fluentd     ███                           cỡ MB   ── nhẹ, tính năng ≈ Logstash
   Filebeat    ███                           cỡ MB   ── nhẹ, chỉ thu thập + ship
   Fluent Bit  ▏                             cỡ KB   ── SIÊU nhẹ
```

- **Điểm đầu tiên** có lợi cho Fluentd là **memory footprint**.
- **Logstash** có **memory footprint rất cao**, **dễ dàng chiếm cỡ GB**. → **Không phải giải pháp tốt** để **làm log agent** trên **máy nơi ứng dụng đang ghi log**.
- Trên máy đó, ta muốn **một tiến trình nhẹ**, **cả về bộ nhớ lẫn CPU**.
- **Fluentd tự nhiên là kiểu công cụ đó**: **nhẹ**, **chiếm bộ nhớ cỡ MB**.

### So với Filebeat

- **Cũng vì lý do đó**, phía Logstash **làm ra Filebeat** ([bài 44](44-logstash-in-architecture.md)).
- Thực ra có **cả một bộ sản phẩm** gọi là **Beats**, cho **các interface khác nhau**. Với **interface file** thì gọi là **Filebeat**.

| | Fluentd | Filebeat |
|---|---|---|
| **Độ nhẹ** | **Tương đương** | **Tương đương** |
| **Tính năng** | **Tương đương Logstash** | Chủ yếu thu thập + ship |

### Fluent Bit: nhẹ tới cực điểm

- Fluentd đẩy **cách tiếp cận nhẹ** tới **cực điểm** bằng **Fluent Bit**.
- **Fluent Bit siêu nhẹ**: **memory footprint cỡ KB**.
- → Ở đâu cần **agent cực kỳ nhẹ**, **nên cân nhắc Fluent Bit**.

---

## 3. Tag để định tuyến (routing)

```
   log event ──(gắn TAG)──► FLUENTD ──┬── tag "app.web.*"  ──► Elasticsearch
                                      ├── tag "app.audit.*"──► S3 (lưu trữ)
                                      └── tag "app.error.*"──► hệ cảnh báo
```

- Trong Fluentd, **mọi log event** đi ra khỏi Fluentd **có thể được gắn tag**. Sau đó Fluentd **dùng tag đó** để **định tuyến message** tới **các loại đích khác nhau**.
- → Fluentd **có tính năng routing**.

---

## 4. Tích hợp rất tốt với Docker

```
   ┌──────────────────── Docker host ─────────────────────────────┐
   │  docker run --log-driver=fluentd ...                          │
   │  ┌─────────────┐   ┌─────────────┐                            │
   │  │ Container 1 │   │ Container 2 │                            │
   │  │ stdout/     │   │ stdout/     │   log trên CONSOLE         │
   │  │ stderr      │   │ stderr      │                            │
   │  └──────┬──────┘   └──────┬──────┘                            │
   │         └────────┬────────┘                                   │
   │                  ▼  Fluentd logging driver (có sẵn trong Docker)│
   │           ┌────────────────────┐                              │
   │           │ FLUENTD            │  fluentd -c fluent.conf       │
   │           │ (định tuyến theo   │                               │
   │           │  file cấu hình)    │                               │
   │           └─────────┬──────────┘                              │
   └─────────────────────┼─────────────────────────────────────────┘
                         ├──► Elasticsearch
                         ├──► Google Cloud Storage
                         └──► Amazon S3
```

- **Tính năng lớn** khác, **rất hữu ích**: Fluentd **tích hợp rất tốt với Docker**.
- **Docker cung cấp Fluentd driver** **đi kèm runtime** của nó.

### Cách hoạt động

1. Có **các container** chạy trên **Docker runtime**. Ta **bật logging bằng Fluentd** cho các container đó (Fluentd driver có sẵn trong Docker runtime) bằng cách **chỉ định khi chạy container**:

   ```bash
   docker run --log-driver=fluentd <image>
   ```

2. Các container này **biết rằng** **mọi thứ xuất hiện trên console** của chúng, về cơ bản là **log message**, sẽ được **chuyển hướng tới Fluentd** đang chạy trên Docker runtime.
3. **Khởi động Fluentd** (khi khởi động các container) bằng:

   ```bash
   fluentd -c fluent.conf
   ```

   Lệnh nhận **một file cấu hình**, **cho Fluentd biết** **định tuyến log message / log event đi đâu**: **Elasticsearch**, **Google Cloud Storage**, **Amazon S3**…

### Liền mạch (seamless)

- **Không cần cấu hình gì đặc biệt** ngoài việc đó, và nó **hoạt động rất liền mạch**.
- **Không phải lo** container **ghi log ở đâu**. **Mọi log message** xuất hiện trên **console container** đều **được chuyển tới Fluentd driver**, rồi Fluentd **chuyển tiếp tới đích**.

---

## 5. Tên "Fluentd": d = daemon

- **Fluentd** về cơ bản là **"Fluent daemon"**.
- **Giống memcache**: ta cũng gọi là **memcache-d**, tức **memcached** ([bài 19](19-memcached-intro.md)), với **d là daemon**.
- → Trong **Fluentd**, **d cũng là daemon**.

---

## 6. Tổng kết

| Fluentd = | |
|---|---|
| **Mọi tính năng của Logstash** | |
| **+ Memory footprint rất nhẹ** | (và Fluent Bit còn nhẹ hơn) |
| **+ Tag để định tuyến** | |
| **+ Driver đi kèm Docker runtime** | Định tuyến message tới **đích tiếp theo** trong **luồng streaming log** |

- Đến đây đã **xong phần thu thập và di chuyển log**. Tiếp theo là **giải pháp lưu trữ và phân tích** cho **log analytics**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Đính chính "Fluentd lâu đời hơn Logstash":** **Logstash** do Jordan Sissel viết từ **2009**, phát hành **2010**, gia nhập Elastic năm 2013. **Fluentd** do **Treasure Data** tạo năm **2011**. Vậy **Logstash ra đời trước**. Fluentd là dự án **CNCF graduated** (2019), viết bằng **Ruby + C**. Hệ plugin của nó có **hơn 1.000 plugin** cộng đồng, nhiều hơn Logstash.
>
> **Scribe và Flume:**
> - **Scribe** (Facebook, 2008) đã **ngừng phát triển / archived**.
> - **Apache Flume** (khởi đầu từ Cloudera) chuyên đưa log vào **HDFS/HBase**, nay ít dùng cho dự án mới.
>
> **Ví dụ cấu hình Fluentd có tag routing + Docker:**
>
> ```bash
> docker run --log-driver=fluentd \
>   --log-opt fluentd-address=localhost:24224 \
>   --log-opt tag="docker.{{.Name}}" \
>   --log-opt fluentd-async=true \
>   nginx
> ```
>
> ```xml
> <source>
>   @type forward          # nhận log từ Docker fluentd driver / Fluent Bit
>   port 24224
> </source>
>
> <match docker.nginx**>   # route theo TAG
>   @type elasticsearch
>   host es.internal
>   logstash_format true
>   <buffer>
>     @type file            # buffer trên đĩa (giống persistent queue của Logstash)
>     path /var/log/fluentd/buffer/es
>     retry_max_interval 30
>   </buffer>
> </match>
>
> <match docker.**>        # mọi container khác → S3 lưu trữ
>   @type s3
>   s3_bucket my-log-archive
>   path logs/
> </match>
> ```
>
> - Các `<match>` được xét **theo thứ tự**, event khớp block đầu tiên. `<filter>` để biến đổi (parse, thêm field), `<label>` để tách luồng.
> - Fluentd có **buffer** (memory / file), **retry** với exponential backoff, cho **at-least-once**, tương đương queue của Logstash.
>
> **Docker fluentd driver: lưu ý thực tế**
> - Driver là **thành phần của Docker Engine**, gửi log qua **forward protocol** (TCP 24224) tới **một tiến trình Fluentd / Fluent Bit chạy riêng** (thường cũng là một container). Fluentd **không nằm sẵn trong Docker runtime**.
> - Nếu Fluentd **không kết nối được** khi container khởi động thì **container không start**, trừ khi đặt `fluentd-async=true`.
> - Từ Docker 20.10 có **dual logging**, nên `docker logs` vẫn dùng được khi đặt driver khác.
> - Trên **AWS ECS**, cơ chế tương tự là **FireLens**, dùng Fluent Bit / Fluentd.
>
> **Kubernetes ngày nay:** Kubernetes đã **bỏ dockershim** (v1.24, 2022) và dùng **containerd / CRI-O**. Log container được ghi ra `/var/log/pods` / `/var/log/containers`, và agent chạy dạng **DaemonSet** để **tail** các file này. Mô hình phổ biến:
> - **Fluent Bit làm agent** trên mỗi node (rất nhẹ);
> - **Fluentd làm aggregator** tập trung (xử lý, buffer, route), hoặc gửi thẳng tới đích.
>
> **Fluent Bit thực tế:** viết bằng **C**. Footprint thực tế thường **vài MB** (con số "cỡ KB" là bản tối giản trên thiết bị nhúng). Đây là agent mặc định trong nhiều nền tảng (vd **GKE**, **AWS FireLens**). Fluent Bit nay hỗ trợ cả **metrics và traces** (OpenTelemetry).
>
> **Bộ Beats:** Filebeat (file log), Metricbeat (metric), Packetbeat (mạng), Heartbeat (uptime), Auditbeat (audit), Winlogbeat (Windows event log). Nay được gộp dần vào **Elastic Agent**.
>
> **Bảng chọn nhanh:**
>
> | | Logstash | Filebeat | Fluentd | Fluent Bit |
> |---|---|---|---|---|
> | Ngôn ngữ | JVM (Java/JRuby) | Go | Ruby + C | C |
> | Vai trò điển hình | Aggregator / xử lý nặng | Agent | Aggregator (hoặc agent) | **Agent** (hoặc aggregator nhẹ) |
> | Biến đổi dữ liệu | Rất mạnh | Tối thiểu | Mạnh | Khá (Lua, processor) |
> | Routing | Điều kiện `if` | Hạn chế | **Tag** | **Tag** |

---

## 💡 Ý chính

> - Có nhiều công cụ thay thế Logstash: **Scribe** (Facebook), **Flume** (Apache), và **Fluentd**.
> - **Fluentd**: **có mọi tính năng của Logstash**, **nhiều plugin hơn**; theo bài giảng là **lâu đời hơn** (thực tế Logstash ra trước).
> - **Logstash** có lợi khi **dùng Elasticsearch** (cùng **ELK stack**). Không dùng Elasticsearch thì **dùng Fluentd**. Dùng **Fluentd với Elasticsearch** cũng **không sai**.
> - **Memory footprint**:
>   - **Logstash cỡ GB**, không hợp làm agent;
>   - **Fluentd cỡ MB**, nhẹ như **Filebeat** nhưng **tính năng như Logstash** (Filebeat thuộc bộ **Beats**, cho interface file);
>   - **Fluent Bit** **siêu nhẹ (cỡ KB)** cho agent cực nhẹ.
> - **Tag**: log event được **gắn tag** để Fluentd **định tuyến** tới **các đích khác nhau**.
> - **Docker**: Docker có sẵn **Fluentd logging driver**.
>   - `docker run --log-driver=fluentd` thì **log trên console container** đi tới Fluentd.
>   - `fluentd -c <config>` chỉ định **đích** (Elasticsearch, GCS, S3).
>   - **Liền mạch**, không lo container ghi log ở đâu.
> - **Fluentd = Fluent daemon** (d = daemon, như **memcached**).
> - Xong phần **thu thập / di chuyển log**. Tiếp theo: **lưu trữ và phân tích**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**To name a few Scribe by Facebook and Flume by Apache. They are the examples.**" | **To name a few: Scribe by Facebook and Flume by Apache.** | Câu thừa |
| "**ELk** stack, which is **Elastic Search**, Logstash and Kibana" | **ELK** stack: **Elasticsearch**, Logstash and Kibana | Viết hoa, tên sản phẩm |
| "**few other capabilities it has**" | it has **a few** other capabilities | Thiếu mạo từ (nghĩa khác: "few" = hầu như không) |
| "**So the first thing that is, that goes in favor** of Fluentd" | The first thing that goes in favor of Fluentd | Nói vấp |
| "So Fluentd is **automatically** that kind of tool" | Fluentd is **naturally** that kind of tool | Dùng từ sai |
| "**So Logstash for the same reason came up with** a tool called Filebeat" | For the same reason, **the Logstash team** came up with Filebeat | Chủ ngữ |
| "**for different interfaces but for file interface it is called this Filebeat**" | for different interfaces; **for the file interface it is called Filebeat** | Nói vấp |
| "**But Fluentd is in terms of features, it is comparable** to Logstash" | But **in terms of features, Fluentd is comparable** to Logstash | Thừa chủ ngữ |
| "coming up with **Fluid Bit**" | **Fluent Bit** | Nghe nhầm |
| "**it's memory for print**" | **its memory footprint** | Nghe nhầm, chính tả |
| "**wherever you want to use a very an extremely lightweight agent**" | wherever you want an extremely lightweight agent | Lặp |
| "**There is other thing in Logstash that any logs not in Logstash, but in Fluentd that**" | **Another thing, not in Logstash but in Fluentd, is that** any log events can be tagged | Giảng viên tự sửa |
| "to **different kind of destination**" | to **different kinds of destinations** | Số nhiều |
| "**run time**" (nhiều lần) | **runtime** | Viết liền |
| "**So we, while we run a container**" | While we run a container | Lặp |
| "**Docker run minus log driver, Fluentd driver**" | **`docker run --log-driver=fluentd`** | Đọc lệnh thành chữ |
| "**Fluentd minus C**" | **`fluentd -c`** | Đọc lệnh thành chữ |
| "**which will be basically the logs ,log messages**" | basically the log messages | Lặp, dấu phẩy sai |
| "**Driver as in where to route**" | (tell Fluentd) where to route | Nói vấp |
| "**Google Storage** or Amazon **s3**" | **Google Cloud Storage** or Amazon **S3** | Tên dịch vụ |
| "this Fluentd driver diverts them **to the to their** destination" | **to their** destination | Lặp |
| "**That's so Fluentd is basically Fluent daemon same as MAM KST, so MAM KST We also call it as MAM KSTD for daemon.**" | Fluentd is basically "Fluent daemon", **just as we call memcache "memcached"**, d for daemon | Nghe nhầm "memcache / memcached" thành "MAM KST / MAM KSTD" |
| "**footprint tags for routing**" | footprint, **tags** for routing | Thiếu dấu phẩy |
| "routing our messages to our next destination **and** our log streaming workflow" | to the next destination **in** our log streaming workflow | Nghe nhầm "in" thành "and" |
| "**log collection and move solutions**" | log collection and **movement** solutions | Dạng từ |
