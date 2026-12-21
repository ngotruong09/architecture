# Bài 41: Tầng Analytics: giới thiệu

> Đi hết Web ([bài 02](02-web-applications-challenges.md)), Services ([bài 17](17-services-layer-intro.md)) và Datastores ([bài 27](27-datastores-intro.md)), giờ tới **tầng cuối cùng** trong [hệ thống tham chiếu](01-reference-system.md): **Analytics**.

---

## 1. Đặc điểm: KHÔNG tham gia giao dịch

```
   ĐƯỜNG GIAO DỊCH (online): user đặt một order
   ┌────────┐     ┌────────┐     ┌──────────┐     ┌────────────┐
   │ Client │ ──► │  Web   │ ──► │ Services │ ──► │ Databases  │  ghi order
   │        │ ◄── │ layer  │ ◄── │  layer   │ ◄── │            │  rồi trả response
   └────────┘     └────────┘     └──────────┘     └─────┬──────┘
                                                        │ dữ liệu TÍCH LŨY
                                                        ▼ (không có user kết nối trực tiếp)
                                              ┌────────────────────┐
                                              │  ANALYTICS LAYER   │  "offline"
                                              │  phân tích dữ liệu │
                                              └────────────────────┘
```

- **Tính chất đặc biệt** của tầng này: nó **không tham gia vào giao dịch (transaction)**.
- → **Không có user nào kết nối trực tiếp** tới tầng này.

### Ví dụ: đặt một order

- Order **đi qua web layer**, **tới services**.
- Nếu order **được ghi**, nó được **ghi vào databases**, rồi **response được trả về**.
- → **Toàn bộ giao dịch** được xử lý bởi **các tầng khác**, **không phải tầng analytics**.

### "Offline"

- Tầng analytics **hơi khác**: **theo nhiều nghĩa**, nó là **offline**. **Cho tới cách đây khoảng chục năm**, nó **hoàn toàn offline**.
- **Offline** theo nghĩa **không tham gia vào giao dịch**.

---

## 2. Tầng analytics để làm gì?

- Để **phân tích dữ liệu đã tích lũy**.
  - Vd có **tất cả các database** này, và đã **tích lũy rất nhiều thông tin** trong đó → tầng analytics **phân tích dữ liệu đó**.

| Loại dữ liệu cần phân tích | |
|---|---|
| **Dữ liệu lịch sử** | **Rất nhiều** |
| **Dữ liệu hiện tại** | **Dữ liệu mới ghi gần đây** |

---

## 3. Thách thức: structured + unstructured, khối lượng khổng lồ

```
   Databases (OLTP) ───── dữ liệu CÓ CẤU TRÚC ─────┐
                                                    ├──► ANALYTICS STORAGE ──► phân tích
   Web apps, services ── log file (KHÔNG cấu trúc) ┘
                         (ghi liên tục)
```

- Ta **không chỉ có dữ liệu có cấu trúc** từ **các database**, mà **còn có dữ liệu không cấu trúc**.
  - Vd **mọi service và web application** đều **liên tục ghi log file**. Đó là **một loại dữ liệu không cấu trúc**.
  - Nó **cũng đi vào tầng analytics**, vào **analytics storage**, và **ta phải phân tích nó**.
- → Đó là **một lượng dữ liệu khổng lồ**.

| Thách thức | Chi tiết |
|---|---|
| **1. Hai loại dữ liệu** | **Có cấu trúc** + **không cấu trúc** đặt chung với nhau |
| **2. Khối lượng khổng lồ** | Lượng dữ liệu **cực lớn** |
| **3. Dữ liệu không cấu trúc** | Bản thân nó **là một thách thức**, vì **không có cấu trúc đi kèm**, nên **phải xử lý theo cách rất khác** |

- Đó là **những điều cần xem xét** khi **chọn sản phẩm cho tầng analytics**.

---

## 4. Từ "chỉ dữ liệu lịch sử" tới "dữ liệu thời gian thực"

### Truyền thống

- Như đã nói, tầng analytics **offline so với tầng giao dịch**, theo nghĩa **không nhận dữ liệu "sống"** ở tầng này.
- Nó **chủ yếu** là **dữ liệu lịch sử** và **dữ liệu nhận được trong quá khứ gần**.

### Hiện nay: ngày càng nhiều dữ liệu real-time

- Nhìn cách **IoT đang phát triển** và cách **các hệ thống ngày càng real-time**, có **ngày càng nhiều dữ liệu real-time** **liên tục đến từ các hệ thống**:

| Nguồn dữ liệu real-time | |
|---|---|
| **IoT** | Một ví dụ |
| **Mạng xã hội** | Một ví dụ khác |
| **Ứng dụng mobile** | **Rất nhiều**, **user kết nối real-time** |
| **Log của chính hệ thống** | **Cũng là ví dụ** của dữ liệu real-time |

---

## 5. Batch processing vs Stream processing

```
   BATCH PROCESSING                               STREAM (STREAMING) PROCESSING
   log ─► log ─► log ─► [tích lũy] ──sau một     log ─► xử lý ngay
                         thời gian──► xử lý       log ─► xử lý ngay      ◄── ngay khi
                                      HÀNG LOẠT   log ─► xử lý ngay          dữ liệu ĐẾN
                                      (offline)
   ► dữ liệu LỊCH SỬ, khối lượng lớn              ► dữ liệu STREAMING, cần REAL-TIME
```

- Với **log**, ta **có lựa chọn**:

| Cách | Mô tả |
|---|---|
| **Batch processing** | **Tích lũy** log, **đưa offline**, rồi **xử lý toàn bộ hàng loạt (bulk)** **sau một khoảng thời gian** |
| **Streaming data processing** | **Xử lý dữ liệu ngay khi nó đến** |

### Tầng analytics ngày nay xử lý CẢ HAI

| Loại dữ liệu | Cách xử lý |
|---|---|
| **Rất nhiều dữ liệu lịch sử** | Có thể cần **batch processing** |
| **Dữ liệu streaming** | Có thể cần **xử lý real-time** |

- Ta sẽ xem **các lựa chọn đó** khi xét **các platform product cần cho analytics**.

> Xem thêm: [Asynchronous processing](../scalability/15-asynchronous-processing.md), [Messaging on cloud (Kinesis, Pub/Sub…)](26-messaging-on-cloud.md)

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **OLTP vs OLAP** ([bài 27](27-datastores-intro.md)): ba tầng đầu phục vụ **OLTP** (nhiều giao dịch nhỏ, độ trễ thấp). Tầng analytics phục vụ **OLAP** (ít query nhưng quét lượng dữ liệu rất lớn). Tách riêng để **query phân tích nặng không làm chậm** database giao dịch.
>
> **"3V" của Big Data** khớp với các thách thức trong bài:
> - **Volume**: khối lượng.
> - **Variety**: đa dạng. Ngoài structured và unstructured còn có **semi-structured** như JSON, CSV, và phần lớn log hiện đại (structured logging).
> - **Velocity**: tốc độ, chính là dữ liệu real-time / streaming.
>
> **Đưa dữ liệu từ OLTP sang analytics:**
> - **ETL / ELT**: trích xuất định kỳ, theo batch.
> - **CDC (Change Data Capture)**: đọc **transaction log** của database, vd **Debezium** đọc binlog MySQL hay WAL PostgreSQL, rồi đẩy thay đổi gần real-time qua **Kafka**. Không phải query nặng vào DB chính.
> - **Read replica** dành riêng cho báo cáo ([bài 30](30-rdbms-scaling.md)).
> - Log ứng dụng thường thu bằng agent (Fluent Bit, Vector, OpenTelemetry Collector) rồi đẩy vào queue hoặc stream.
>
> **Nơi lưu trữ analytics:**
> - **Data warehouse**: dữ liệu có cấu trúc, schema-on-write. Vd **BigQuery, Redshift, Snowflake**.
> - **Data lake**: lưu mọi loại dữ liệu thô trên object storage (S3, GCS), schema-on-read.
> - **Lakehouse**: lake + bảng có transaction, dùng table format mở như **Apache Iceberg, Delta Lake, Apache Hudi**. Đây là xu hướng chính hiện nay.
>
> **Kiến trúc batch + stream:**
> - **Lambda architecture**: hai nhánh song song, **batch layer** (chính xác, chậm) và **speed layer** (nhanh, xấp xỉ), gộp kết quả ở serving layer. Nhược điểm là duy trì **hai codebase**.
> - **Kappa architecture**: **chỉ một đường stream**. Muốn xử lý lại lịch sử thì **replay** từ log bền (Kafka).
> - Engine hiện nay hợp nhất cả hai: **Apache Spark** (batch + Structured Streaming), **Apache Flink** (stream-first, batch là trường hợp riêng), **Apache Beam / Google Dataflow**.
>
> **Analytics không còn hoàn toàn "offline":**
> - Kết quả phân tích được **đẩy ngược lại** hệ online (*reverse ETL*, feature store): gợi ý sản phẩm, phát hiện gian lận real-time, dynamic pricing.
> - **HTAP** (TiDB, SingleStore, AlloyDB) và các tích hợp **zero-ETL** (Aurora → Redshift) làm mờ ranh giới OLTP và OLAP.
> - Dù vậy, nguyên tắc của bài giảng vẫn đúng: **user không giao dịch trực tiếp** với tầng analytics.

---

## 💡 Ý chính

> - **Analytics** là **tầng cuối cùng**. Nó **không tham gia giao dịch**, **không có user kết nối trực tiếp**. Vd đặt order đi qua web → services → database → response, **không qua analytics**.
> - Theo nghĩa đó, tầng này **offline**; **cho tới khoảng chục năm trước** nó **hoàn toàn offline**.
> - **Mục đích**: **phân tích dữ liệu đã tích lũy**, cả **lịch sử** lẫn **mới ghi gần đây**.
> - **Thách thức**:
>   - dữ liệu **có cấu trúc** (từ database) **cộng** dữ liệu **không cấu trúc** (vd **log file** do web app/services ghi liên tục);
>   - **khối lượng khổng lồ**;
>   - **dữ liệu không cấu trúc** **phải xử lý rất khác**.
> - **Xu hướng**: **IoT**, **mạng xã hội**, **mobile** (user kết nối real-time), **log hệ thống** tạo ra **ngày càng nhiều dữ liệu real-time**.
> - **Hai cách xử lý**:
>   - **batch**: tích lũy rồi xử lý hàng loạt sau một thời gian;
>   - **streaming**: xử lý **ngay khi dữ liệu đến**.
>
>   Tầng analytics ngày nay **xử lý cả hai**: **lịch sử → batch**, **streaming → real-time**.
> - Các bài sau xem **platform product** cho analytics.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**The special properties of this layer is**" | The special **property** of this layer **is** | Sai chủ-vị |
| "In many ways it is offline and **up till 13 years** it used to be completely offline" | **until about ten years ago** (or "until a few years ago") it used to be completely offline | Có thể nghe nhầm. Nghĩa đúng: *cho tới vài năm / chục năm trước*. Không chắc con số gốc |
| "it does not participate **into** transactions" | participate **in** transactions | Giới từ |
| "**this kind of, this analytics layer** is offline, **from this transaction layer**" | this analytics layer is offline **with respect to the transactional layers** | Nói vấp |
| "It's predominantly historical data **in the data** that we have received in the recent past" | predominantly historical data **and data** received in the recent past | Nghe nhầm "and" thành "in" |
| "IoT systems **is** one example" | IoT systems **are** one example | Sai chủ-vị |
| "**So, there're a lot of real time data is also getting generated.**" | **So a lot of real-time data is also being generated.** | Lặp cấu trúc |
| "and **we do** a batch processing" | and **do batch processing** | Thừa mạo từ |
| "historical data **for which may need** batch processing" | historical data, **which may need** batch processing | Thừa "for" |
| "So, **analytics layer** these days" | **The analytics layer** these days | Thiếu mạo từ |
