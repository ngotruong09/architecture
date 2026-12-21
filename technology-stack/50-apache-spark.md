# Bài 50: Apache Spark: bước tiến hóa của MapReduce

> Tiếp nối [MapReduce](49-mapreduce.md), bài này xem **một công cụ nữa: Apache Spark**, **bước tiến hóa của MapReduce**. Có thể **cài Apache Spark ngay trên cluster Hadoop**: ta **vẫn dùng HDFS** (hệ file phân tán của Hadoop), nhưng **thay vì chạy MapReduce gốc của Hadoop**, ta **chạy Apache Spark**. Bài xem **vì sao nên làm vậy**.

---

## 1. Vấn đề của Hadoop MapReduce: 4 lần I/O đĩa

```
   HADOOP MAPREDUCE
   ┌──────┐ (1) ĐỌC  ┌──────┐ (2) GHI  ┌──────┐ (3) ĐỌC  ┌────────┐ (4) GHI  ┌──────┐
   │ ĐĨA  │ ───────► │ MAP  │ ───────► │ ĐĨA  │ ───────► │ REDUCE │ ───────► │ ĐĨA  │
   │(HDFS)│          │(RAM) │          │(data │          │ (RAM)  │          │(HDFS)│
   └──────┘          └──────┘          │ node)│          └────────┘          └──────┘
                                       └──────┘
                          ══► 4 thao tác I/O ĐĨA

   APACHE SPARK
   ┌──────┐ (1) ĐỌC  ┌──────┐   giữ KẾT QUẢ trong BỘ NHỚ   ┌────────┐ (2) GHI  ┌──────┐
   │ ĐĨA  │ ───────► │ MAP  │ ════════════════════════════►│ REDUCE │ ───────► │ ĐĨA  │
   │(HDFS)│          │(RAM) │   (shuffle cấu trúc bộ nhớ)  │ (RAM)  │          │(HDFS)│
   └──────┘          └──────┘                               └────────┘          └──────┘
                          ══► chỉ 2 thao tác I/O ĐĨA (đầu vào + đầu ra)
```

### Cách MapReduce chạy trên cluster Hadoop

| Pha | Thao tác đĩa |
|---|---|
| **Map** | **Đọc** từ data node: **đọc từ đĩa**, đưa dữ liệu **vào bộ nhớ**. Xong hàm map thì dữ liệu được **ghi lại xuống đĩa**, ngay trên data node |
| **Reduce** | **Đọc** dữ liệu **vào bộ nhớ**, làm reduce, rồi **ghi dữ liệu xuống đĩa** |

- → Map **đọc đĩa một lần**, **ghi đĩa một lần**. Reduce **cũng đọc một lần**, **ghi một lần**.
- → Tổng cộng **4 thao tác đĩa**.

---

## 2. Spark: giữ kết quả trung gian TRONG BỘ NHỚ

- Spark **làm một số thao tác này trong bộ nhớ**:
  1. **Đọc dữ liệu từ HDFS**, **chạy map**.
  2. **Không ghi output xuống đĩa**; thay vào đó **giữ tập kết quả trong bộ nhớ**.
  3. **Chính tập kết quả đó** được **reduce dùng**. Các **cấu trúc dữ liệu trong bộ nhớ** được **shuffle**.
  4. **Reduce xong** thì mới **ghi lại lên HDFS**.
- **Cũng có thể** **làm thêm nhiều thao tác** **trước khi ghi xuống đĩa**.

### 4 I/O → 2 I/O

- Kể cả khi **chỉ chạy map và reduce** rồi **ghi lại HDFS**: thao tác **ghi kết quả map xuống đĩa** và **đọc kết quả map từ đĩa** **bị loại bỏ hoàn toàn**. → **Hai thao tác đĩa được tránh**.
- **Chỉ còn hai thao tác đĩa**:
  - **một ở đầu**: **đọc input**,
  - **một ở cuối**: **ghi output** (giả sử cuối cùng ghi xuống đĩa).
- → Hadoop MapReduce có **4 thao tác I/O**, Apache Spark chỉ có **2**.
- → Apache Spark **nhanh hơn MapReduce 10–100 lần**.
- → Vì vậy **ngày nay**, nếu muốn **chạy MapReduce**, ta **dùng Apache Spark**, **không dùng Hadoop MapReduce**.

---

## 3. Nhiều phép toán dựng sẵn

| | Hadoop MapReduce | Apache Spark |
|---|---|---|
| **Phép toán** | Chỉ **map** và **reduce**. Các phép khác **làm được** bằng cách **sửa map / reduce handler** | **Có sẵn (out of the box)**: **map**, **union**, **join**, **group by** và **rất nhiều** phép khác |
| **Viết code** | Phải tự viết | **Không phải viết code** cho **nhiều tác vụ biến đổi dữ liệu điển hình** |

---

## 4. DAG: đồ thị có hướng không chu trình của nhiều phép toán

```
   HADOOP MAPREDUCE:   MAP ──► REDUCE          (chỉ mô hình hóa được đúng "map rồi reduce")

   APACHE SPARK (DAG):
        đọc logs ──► filter(Exception) ──► map(tên exception) ──┐
                                                                ├──► join ──► groupBy ──► count ──► ghi
        đọc bảng app ──► map(app_id, team) ─────────────────────┘
```

- **Hadoop** chỉ **mô hình hóa được map rồi reduce**.
- **Spark** cho phép **đồ thị có hướng không chu trình (DAG)** gồm **nhiều phép toán**. Ta **tạo các đồ thị này** và **Spark chạy đồ thị** cho ta. Đây là **một tiện lợi khác** của Spark.
- **Nhiều phép toán dựng sẵn** trong Spark, giúp **khỏi viết nhiều code**.

### Interactive shell

- Spark có **interactive shell** để **thử nghiệm** **workflow**, tức **DAG các phép toán** đã tạo.
- Có thể **lấy tập dữ liệu nhỏ** để **chạy thử DAG một cách tương tác**, **thực thi từng phép toán một**.

---

## 5. SQL và các thư viện

### Map-Reduce cũng có giao diện tiện lợi: Hive, Pig

| Công cụ (trên Hadoop MapReduce) | Làm gì |
|---|---|
| **Java** | Ngôn ngữ **gốc** để viết MapReduce |
| **Hive** | **Giao diện SQL** trên MapReduce: **viết SQL query** trên Hive; Hive chạy **trên framework MapReduce**, **chuyển SQL thành code MapReduce** và **thực thi trên cluster Hadoop** |
| **Pig** | **Ngôn ngữ scripting** để viết MapReduce |

- → **Không phải viết MapReduce bằng Java**; chỉ cần **viết SQL** hoặc **Pig script**, và chúng **tạo MapReduce job** cho ta.
- → **Không có gì độc nhất** ở Spark về mặt này.

### Spark: thư viện do chính Spark cung cấp

```
                     ┌──────────────────────────────────────────────────┐
                     │                  APACHE SPARK                    │
                     ├────────────┬────────────┬────────────┬───────────┤
                     │ Spark SQL  │  MLlib     │  GraphX    │ Streaming │
                     │ (SQL→DAG)  │ (machine   │ (xử lý đồ  │ (micro-   │
                     │            │  learning) │  thị)      │  batch)   │
                     ├────────────┴────────────┴────────────┴───────────┤
                     │           Spark Core (DAG, tính toán trong RAM)  │
                     └──────────────────────────────────────────────────┘
```

- Khác biệt: ở Spark, **mọi thư viện này do chính Spark cung cấp**:

| Thư viện | Làm gì |
|---|---|
| **SQL interface** | **Chuyển query thành DAG các phép toán**, **thực thi trên cluster** |
| **Machine learning** | **Chạy machine learning** trên Apache Spark |
| **Graph processing** | Xử lý đồ thị |
| **Streaming** | **Xử lý dữ liệu streaming** |

---

## 6. Spark Streaming: micro-batch

```
   KAFKA ──► [batch 1: các record trong một cửa sổ thời gian nhỏ] ──► chạy DAG ("MapReduce") ──► ghi kết quả
         ──► [batch 2] ──► chạy DAG ──► ghi kết quả
         ──► [batch 3] ──► chạy DAG ──► ghi kết quả
         ...                              (khá nhanh, nhưng micro-batch có OVERHEAD)
```

- Vd ta quyết định **xử lý input streaming** đang **đổ vào Kafka**.
- Spark **đọc từ Kafka** và **tạo các micro-batch**:
  1. **Đọc một lượng nhỏ** dữ liệu từ Kafka, **tạo một batch**.
  2. Với batch đó, **chạy DAG phép toán** (tạm gọi là "MapReduce" cho tiện), rồi **ghi kết quả**.
  3. **Lại vào Kafka**, lấy **một số record**, thực ra có thể là **rất nhiều record**, **bao nhiêu lấy được trong một cửa sổ thời gian nhỏ**.
  4. **Lại chạy MapReduce** trên đó và **ghi kết quả**.
- Cách này **khá nhanh**, nên Spark **xử lý được tải streaming** theo kiểu đó. Nhưng nó làm **micro-batching**, vốn **có một lượng overhead nhất định**.

> Xem thêm: [Tầng analytics: batch vs stream](41-analytics-layer-intro.md), [Platform products cho analytics (Kafka làm buffer)](42-analytics-platform-products-roadmap.md)

---

## 7. Kết luận

- Lý do bàn Apache Spark ở đây: nếu **cân nhắc chạy batch processing** cho **lượng dữ liệu khổng lồ** **trên cluster Hadoop**, thì **ngày nay** nên **dùng Apache Spark**, **không phải MapReduce gốc của Hadoop**.

| | Hadoop MapReduce | Apache Spark |
|---|---|---|
| **I/O đĩa (map + reduce)** | **4** | **2** |
| **Tốc độ** | Chuẩn | **Nhanh hơn 10–100 lần** |
| **Mô hình** | Map → Reduce | **DAG** nhiều phép toán |
| **Phép toán dựng sẵn** | Map, reduce | Map, union, join, group by, … |
| **Interactive shell** | Không | **Có** |
| **SQL / ML / Graph / Streaming** | Qua công cụ ngoài (**Hive, Pig**…) | **Thư viện có sẵn** (SQL, MLlib, GraphX, Streaming) |
| **Chạy ở đâu** | Cluster Hadoop | **Cluster Hadoop** (dùng HDFS), và nơi khác |

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Nguồn gốc:** Spark ra đời ở **UC Berkeley AMPLab** (2009, Matei Zaharia), thành **Apache top-level** năm 2014. Các tác giả lập ra **Databricks**. **Spark 4.0** phát hành năm **2025**. PySpark hiện là API được dùng nhiều nhất.
>
> **"Shuffle hoàn toàn trong bộ nhớ" là đơn giản hóa:**
> - Spark **vẫn ghi shuffle file xuống đĩa local** ở ranh giới giữa các stage, và **spill xuống đĩa** khi thiếu RAM.
> - Lợi thế thật của Spark:
>   1. **Pipeline nhiều phép toán trong một stage** mà không ghi trung gian.
>   2. **Không ghi lên HDFS (replicate 3 lần) giữa các job** như chuỗi nhiều MapReduce job.
>   3. **Cache** dữ liệu trong RAM để **dùng lại** nhiều lần (`.cache()` / `.persist()`).
> - Con số **100×** đến từ bài toán **lặp** (machine learning như logistic regression, PageRank). Với ETL batch thông thường, lợi thế thường cỡ **vài lần**.
>
> **Khái niệm cốt lõi:**
>
> | Khái niệm | Ý nghĩa |
> |---|---|
> | **RDD** (Resilient Distributed Dataset) | Tập dữ liệu phân tán, bất biến. Chịu lỗi bằng **lineage**: mất partition thì **tính lại** từ các bước trước, không cần replicate |
> | **DataFrame / Dataset** | API dạng bảng (khuyến nghị dùng). Được tối ưu bởi **Catalyst** (query optimizer) và **Tungsten** (quản lý bộ nhớ, sinh code) |
> | **Transformation vs Action** | Transformation (`map`, `filter`, `join`) **lười (lazy)**, chỉ dựng DAG. **Action** (`count`, `write`) mới kích hoạt chạy |
> | **Narrow vs Wide** | Narrow (`map`, `filter`) không cần shuffle. Wide (`groupBy`, `join`) cần **shuffle**, và DAG được **cắt thành stage** ở đây |
> | **Driver / Executor** | Driver lập kế hoạch DAG, executor chạy task trên các node |
>
> **Đếm exception (bài toán của bài 49) bằng PySpark:**
>
> ```python
> from pyspark.sql import SparkSession, functions as F
> spark = SparkSession.builder.appName("exception-count").getOrCreate()
>
> logs = spark.read.text("hdfs:///logs/2025-06-*/")                       # (1) đọc HDFS
> (logs
>   .filter(F.col("value").contains("Exception"))                            # map/filter
>   .select(F.regexp_extract("value", r"(\w+Exception)", 1).alias("exc"))
>   .groupBy("exc").count()                                                  # shuffle + reduce
>   .orderBy(F.desc("count"))
>   .write.mode("overwrite").parquet("hdfs:///reports/exceptions/2025-06"))  # (2) ghi HDFS
> ```
>
> Cùng việc đó bằng **Spark SQL**: `SELECT exc, count(*) FROM logs GROUP BY exc`.
>
> **Streaming hiện nay:**
> - API cũ **DStreams** đã thay bằng **Structured Streaming**: cùng API DataFrame cho batch và stream.
> - Mặc định là **micro-batch** (độ trễ thường từ vài trăm ms tới vài giây), hỗ trợ **exactly-once** với checkpoint và sink idempotent.
> - Cần độ trễ rất thấp, xử lý **từng event** thì **Apache Flink** thường được chọn ([bài 42](42-analytics-platform-products-roadmap.md)).
>
> ```python
> (spark.readStream.format("kafka")
>    .option("kafka.bootstrap.servers", "kafka:9092").option("subscribe", "app-logs").load()
>    .selectExpr("CAST(value AS STRING) AS line")
>    .filter("line LIKE '%Exception%'")
>    .groupBy(F.window(F.current_timestamp(), "1 minute")).count()
>    .writeStream.outputMode("complete").format("console").start())
> ```
>
> **Spark không cần Hadoop:**
> - Cluster manager có thể là **YARN** (trên Hadoop), **Kubernetes** hoặc **standalone** (Mesos đã deprecated).
> - Dữ liệu có thể nằm trên **S3 / GCS / ADLS** với định dạng **Parquet** và table format **Delta Lake / Iceberg / Hudi** (lakehouse, [bài 41](41-analytics-layer-intro.md)).
> - Dịch vụ managed: **Databricks**, **Amazon EMR**, **AWS Glue**, **Google Dataproc**, **Microsoft Fabric**.
>
> **Hive và Pig hôm nay:**
> - **Pig** hầu như không còn được dùng cho dự án mới.
> - **Hive** chạy trên **Tez** hoặc Spark thay vì MapReduce.
> - **Hive Metastore** vẫn là **catalog** phổ biến (bảng, schema, vị trí dữ liệu) mà Spark, Trino… dùng chung.
> - Thư viện graph thường dùng nay là **GraphFrames** (GraphX ít được phát triển thêm).

---

## 💡 Ý chính

> - **Apache Spark** = **bước tiến hóa của MapReduce**. **Cài trên cluster Hadoop**, **vẫn dùng HDFS**, nhưng **chạy Spark thay MapReduce gốc**.
> - **Hadoop MapReduce**: map **đọc đĩa / ghi đĩa**, reduce **đọc đĩa / ghi đĩa**, nên **4 I/O đĩa**.
> - **Spark**: đọc HDFS → map → **giữ kết quả trong bộ nhớ** → **shuffle cấu trúc bộ nhớ** → reduce → ghi HDFS, nên **chỉ 2 I/O** (input + output). Vì vậy **nhanh hơn 10–100 lần**, và **ngày nay chạy "MapReduce" thì dùng Spark**.
> - **Phép toán dựng sẵn** (map, union, join, group by…): không phải tự viết như với handler của MapReduce.
> - **DAG nhiều phép toán** thay vì chỉ map → reduce. Có **interactive shell** để **chạy thử DAG** trên dữ liệu nhỏ, từng bước.
> - **Hive** (SQL → MapReduce) và **Pig** (scripting) cho MapReduce giao diện tiện hơn Java, nên **không độc nhất cho Spark**. Nhưng Spark **tự cung cấp**: **SQL** (→ DAG), **machine learning**, **graph processing**, **streaming**.
> - **Spark Streaming**: đọc **Kafka**, tạo **micro-batch** (record trong một cửa sổ thời gian nhỏ), chạy DAG, ghi kết quả, lặp lại. **Nhanh**, nhưng **micro-batch có overhead**.
> - **Batch processing dữ liệu khổng lồ trên cluster Hadoop → dùng Apache Spark**, không dùng MapReduce gốc.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**Map-Reduce**" (xuyên suốt) | **MapReduce** | Tên chuẩn |
| "**In continuation to** our discussion" | **Continuing** our discussion / **In continuation of** | Giới từ |
| "**Hadoop Cluster**" | Hadoop **cluster** | Không viết hoa |
| "**let's first look at how Hadoop runs on a Hadoop cluster. So the way Hadoop runs Map-Reduce runs on Hadoop cluster is**" | Let's first look at how MapReduce runs on a Hadoop cluster | Nói vấp |
| "**disc**" (xuyên suốt) | **disk** | Chính tả trong ngữ cảnh máy tính |
| "**that first thing it does, that it reads** from data nodes" | the first thing it does is read from data nodes | Nói vấp |
| "**write once by, write on disc by map**" | and map writes to disk once | Nói vấp |
| "reduce also reads **ones** … writes **ones**" | reads **once** … writes **once** | Chính tả |
| "**then it writes back to its writes back on HDFS**" | then it writes back to HDFS | Lặp |
| "**So we have avoided so there were four IO operations** … **in Apache Spark we have two Map-Reduce operations**" | Hadoop MapReduce had four I/O operations; Apache Spark has **two I/O operations** | **Nói nhầm** "Map-Reduce operations" thay vì "I/O operations" |
| "**10x - 100x times faster**" | **10–100 times faster** | Thừa "x" và "times" |
| "**Apaches Spark**" | **Apache Spark** | Chính tả |
| "**instead of just modeling in Hadoop, we can only model map followed by reduce**" | **In Hadoop, we can only model map followed by reduce** | Câu bị đảo |
| "**in built** into Spark" | **built into** Spark / **built-in** | Chính tả |
| "So that avoids writing **lot of** code" / "Map-Reduce also has **lot of**" | **a lot of** | Thiếu mạo từ |
| "**to see to test out any of the workflow that this DAG of operations**" | to test out the workflow, **the DAG of operations** we've created | Nói vấp |
| "**so you can do query write SQL queries** on Hive" | you can write SQL queries on Hive | Nói vấp |
| "**Hive runs on top of Map-Reduce frameworks**" | on top of **the MapReduce framework** | Số ít |
| "**or some big script**" | or **a Pig script** | Nghe nhầm "Pig" thành "big" |
| "it has an SQL interface which **converts a queries**" | which **converts queries** | Thừa mạo từ |
| "**machine learning library graph processing library**" | a machine learning library **and** a graph processing library | Thiếu liên từ |
| "where it can process **streaming codes**" | process **streaming data / loads** | Nghe nhầm |
| "the input **streaming input**" | the streaming input | Lặp |
| "**Spark can read from Kafka on and creates** microbatches" | Spark can read from Kafka **and create** micro-batches | Thừa "on"; sai dạng động từ |
| "**will read a small amount of data from Kafka will create a batch**" | will read a small amount of data from Kafka **and** create a batch | Thiếu liên từ |
| "**So the reason we have discussed a park Apache Spark**" | The reason we discussed **Apache Spark** | Nói vấp |
| "**if you are considering to run** any batch processing **or for huge amount of data**" | if you are **considering running** batch processing **for huge amounts of data** | Sai dạng động từ; nói vấp |
