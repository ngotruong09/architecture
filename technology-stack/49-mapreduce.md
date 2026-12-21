# Bài 49: MapReduce: xử lý song song trên Hadoop

> Sau [HDFS](48-hadoop-hdfs.md), bài này xem **MapReduce**: một **thuật toán xử lý** chạy **trên cluster Hadoop**. **Cài Hadoop HDFS** thì **MapReduce đi kèm**. Với MapReduce ta **xử lý file song song**.

---

## 1. Bài toán: đếm exception trong log một tháng

- Ta đã **lưu dữ liệu log trên Hadoop**. Giờ muốn **đếm số lượng exception** đã gặp **trong log file một tháng qua**. Đó là **lượng dữ liệu khổng lồ**.
- Cách làm: **đưa toàn bộ log file lên Hadoop**.
  - Như đã biết, Hadoop **chia file** và **đặt lên nhiều node khác nhau**.
  - Có thể đưa **hàng trăm file**, mỗi file **bị chia** thành, vd, **hàng trăm chunk** trên **hàng trăm node**.
- → File **đã được chia sẵn trên Hadoop**. Hình minh họa vẽ như thể **MapReduce chia file**, nhưng thực ra nghĩa là **MapReduce làm việc trên các file đã chia**. **Nó không tự chia**, và **không cần chia**, vì file **đã được chia trên Hadoop**.

### Ví dụ word count

- Có **một số từ** trong file. Nếu **đếm được mỗi từ lặp bao nhiêu lần** trong **một file hay một tập file**, thì **rất gần** với bài toán **đếm một exception lặp bao nhiêu lần** trong log file.
- Word count **dễ minh họa**, và đây là **ví dụ mà mọi tài liệu MapReduce của Hadoop đều dùng**.

---

## 2. Toàn cảnh MapReduce (ví dụ word count)

> Transcript không ghi đủ nội dung slide. Dữ liệu dưới đây là **minh họa**, dựng khớp các kết quả bài giảng nêu: Apple = 3, Orange = 2, Mango = 2; node 1 nhận Apple/Orange/Mango, node 2 nhận Grape/Pear/Plum.

```
  INPUT (đã chia sẵn trên HDFS)        MAP PHASE (chạy NGAY trên node chứa dữ liệu, SONG SONG)
  ┌─ Node 11: split 1 ─────────┐       record                     map handler → (key, value)
  │ Apple Orange Mango          │ ───► "Apple Orange Mango"   ──► (Apple,1) (Orange,1) (Mango,1)
  │ Apple Apple Plum            │ ───► "Apple Apple Plum"     ──► (Apple,1) (Apple,1) (Plum,1)
  └─────────────────────────────┘                                    │ ghi xuống ĐĨA (local)
  ┌─ Node 23: split 2 ─────────┐                                     │
  │ Orange Grape Pear           │ ───► "Orange Grape Pear"    ──► (Orange,1) (Grape,1) (Pear,1)
  │ Mango Plum                  │ ───► "Mango Plum"           ──► (Mango,1) (Plum,1)
  └─────────────────────────────┘                                    │
                                                                     ▼
                        SHUFFLE: node đích = hash(key)  (số reduce node = 2, do cấu hình)
                   ┌─────────────────────────────────┴───────────────────────────────┐
                   ▼                                                                 ▼
   REDUCE NODE 1: Apple [1,1,1]  Orange [1,1]  Mango [1,1]     REDUCE NODE 2: Grape [1]  Pear [1]  Plum [1,1]
                   │ reduce handler: SUM                                             │
                   ▼                                                                 ▼
   OUTPUT (HDFS): Apple 3  Orange 2  Mango 2                    OUTPUT (HDFS): Grape 1  Pear 1  Plum 2
```

- MapReduce chạy **hai pha**: **pha đầu là Map**, **pha sau là Reduce**. Khi MapReduce bắt đầu, **pha chạy đầu tiên là Map**.

---

## 3. Map phase

### Bước 1: framework chia split thành RECORD

- Vd file log **phân tán trên hai node**. Khi **thuật toán MapReduce bắt đầu**, nó **chia file thêm nữa**: **parse từng split** và **tách thành các record**.
- Ở đây **record được xác định bằng ký tự xuống dòng**: **mỗi dòng là một record**.
- Việc này **diễn ra song song** trên **cả hai node**. Đây là **Map phase**: **tách mỗi split** thành **các record riêng lẻ**.
- **Ai tách record?** Chính **Map phase** của MapReduce: Map **đọc file**, **đưa dữ liệu vào bộ nhớ**, và **tách thành từng record**. Trong lúc tách, nó **cũng parse** các record.

### Bước 2: Map handler (code TA viết) parse record → key-value

| Ai làm | Việc |
|---|---|
| **Framework** (không cần viết code) | **Đọc split**, **tách thành record** |
| **Map handler** (ta viết) | **Parse / diễn giải** mỗi dòng **thế nào** |

- Vì cần **đếm từ**, trong Map handler ta **parse từng dòng**, **tách thành các từ**, và **gán số đếm cho mỗi từ**.
- **Ban đầu tất cả đều là 1, 1, 1**, vì **lần đầu parse**, và việc này **diễn ra ở mọi nơi**.
- **Kể cả khi có lặp**: vd **Apple lặp hai lần** (Apple, Apple), ta **vẫn ghi Apple 1, Apple 1**. Sau đó MapReduce **tự lo việc gộp chúng lại**.

### Pattern: chia record thành CẶP KEY-VALUE

- Tóm lại: **framework tự động** tách file split thành **record**, và **Map handler ta viết** **parse từng record**, tách thành **từ và số đếm**.
- → **Pattern** là **chia record thành các cặp key-value**.

#### Áp dụng vào bài toán exception

| Word count | Đếm exception |
|---|---|
| key = **từ** (Apple) | key = **exception ID** (vd **NullPointerException**) |
| value = **1** | value = **1** |

- Trong ví dụ này value là **1** vì **đang đếm từ**. Nhưng nếu muốn **gộp toàn bộ text** thì **có thể đặt text vào value**: vd **message đi kèm mỗi exception ID**.
- **Tất nhiên**, **nối** hay **theo dõi** các message đó **không có ý nghĩa**, vì **mọi key có cùng message**: **mọi NullPointerException có cùng message**.
- **Ý chính**: vì đây là **handler của ta**, ta **làm gần như bất cứ gì** ở đây. Chỉ cần **chia record thành cặp key-value**, vì đó là **thứ MapReduce sẽ nhóm và tổng hợp**.

### Bước 3: song song, rồi ghi xuống đĩa

- **Đến đây**: lấy **file input**, **tách thành record**, **Map handler** **parse** và **tạo cặp key-value** (key = **từ**, value = **số đếm**).
- Việc này **diễn ra song song trên mọi node**: có **1.000 node** thì **chạy song song trên 1.000 node**.
- Tính toán xong **trong bộ nhớ**, **kết quả được ghi xuống đĩa**.

```
   Map phase:  ĐỌC từ đĩa ──► TÍNH TOÁN trong bộ nhớ ──► GHI xuống đĩa (trên chính node đang tính)
```

---

## 4. Reduce phase

### Map chạy ở đâu, Reduce chạy ở đâu?

| | Chạy ở đâu |
|---|---|
| **Map** | **Trên node chứa dữ liệu**. Split ở **node 11** thì Map chạy **trên node 11**; split ở **node 23** thì Map chạy **trên node 23** |
| **Reduce** | **Ta chọn số node** để chạy Reduce: **1**, **2**, **5** node… Đây là **cấu hình** user chọn **trước khi chạy** thuật toán MapReduce |

- Nếu chọn **1 node**, **mọi key-value** sẽ **được chuyển tới máy đó**.
- **Framework MapReduce chọn máy nào**: tìm **máy không bận**, **có khả năng chạy logic Reduce**.

### Shuffle: key đi tới node nào? HASH(key)

- Cấu hình chạy Reduce **trên hai node**: Reduce phase phải **shuffle mọi key** tới **hai node này**.
- **Mỗi key shuffle tới node nào** được quyết định bằng **hash của key**:

| Key | hash(key) | Node Reduce |
|---|---|---|
| **Apple** | → 1 | **Node 1** |
| **Plum** | → 2 | **Node 2** |

- → **Mọi key** được **shuffle tới máy** **chịu trách nhiệm** key đó.
- **Mọi key trên đĩa** được **đọc** và **chuyển tới node chịu trách nhiệm**:

| Node Reduce | Các key (kèm value) |
|---|---|
| **Node 1** | **Apple**, **Orange**, **Mango** |
| **Node 2** | **Grape**, **Pear**, **Plum** |

- Việc này do **framework làm**.

### Reduce handler (code TA viết)

- Khi viết thuật toán MapReduce, ta **override Reduce handler**, trong đó viết **logic xử lý cho mỗi key**.
- Ở đây: **với mỗi key, cộng các value**. Framework **chạy handler** và **với mỗi key tính tổng value**.
- **Có thể là tổng**, **có thể là nối chuỗi**: **tùy ta**. **Tương tự Map phase**: ở Map ta ghi **1, 1** cho mỗi key, nhưng **đặt gì vào cũng được**; ở Reduce, **làm phép toán gì** (nối chuỗi, cộng…) **cũng tùy ta**.

| Kết quả sau Reduce | |
|---|---|
| **Apple** | **3** |
| **Orange** | **2** |
| **Mango** | **2** |

- Tính xong, Reduce phase **ghi lại kết quả xuống đĩa dưới dạng file**, **lưu trên Hadoop**. Đó là **output** của Reduce phase.

---

## 5. MapReduce đạt được gì?

1. Lấy **một tập file lớn**, **mỗi file rất lớn**, **trải trên nhiều node**: **GB**, **TB**, thậm chí **PB** dữ liệu.
2. **Xử lý song song từng record** **trên chính node chứa nó**.
3. Xử lý xong, dữ liệu **được shuffle** tới **số node đã cấu hình**.
4. Ở đó **nhóm (grouping)** diễn ra, dùng **merge sort** và các thuật toán tương tự.
5. Cuối cùng **tổng hợp (aggregation)** theo **Reduce handler** ta viết, và **có kết quả**.

- → **Xử lý song song** **lượng dữ liệu khổng lồ**.

### Vai trò hai pha

| Pha | Làm gì | Ở đâu | Logic do ai quyết |
|---|---|---|---|
| **Map** | **Lọc (filtering)** và **biến đổi (transformation)** | **Trên node chứa dữ liệu** | **Map handler** ta viết |
| **Reduce** | **Shuffle** output của Map qua các node, **nhóm** thông tin liên quan, **tính dữ liệu tổng hợp** | Trên **số node cấu hình** | **Reduce handler** ta viết: **muốn tổng hợp kiểu gì** thì viết vào |

---

## 6. Vì sao MapReduce thành công: ĐƯA LOGIC TỚI DỮ LIỆU

```
   CÁCH TRUYỀN THỐNG (RDBMS + JDBC)                MAPREDUCE
   ┌──────┐ ┌──────┐ ┌──────┐                      ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
   │ DB 1 │ │ DB 2 │ │ DB 3 │                      │ Node: DỮ LIỆU│ │ Node: DỮ LIỆU│ │ Node: DỮ LIỆU│
   └──┬───┘ └──┬───┘ └──┬───┘                      │  + CODE MAP  │ │  + CODE MAP  │ │  + CODE MAP  │
      │ KÉO TOÀN BỘ dữ liệu ra │                   └──────┬───────┘ └──────┬───────┘ └──────┬───────┘
      └───────────┼────────────┘                          │ chỉ gửi kết quả ĐÃ CÔ ĐỌNG (key-value nhỏ)
                  ▼  chi phí truyền KHỔNG LỒ              └─────────────────┼─────────────────┘
        ┌──────────────────────┐                                            ▼
        │ Application node:    │                                  Reduce (lượng dữ liệu NHỎ)
        │ xử lý trong bộ nhớ   │
        └──────────────────────┘
       "ĐƯA DỮ LIỆU TỚI LOGIC"                          "ĐƯA LOGIC TỚI DỮ LIỆU"
```

- **Một trong những điểm rất quan trọng**, và là **lý do MapReduce thành công**: nó **thực thi code trên data node, nơi dữ liệu nằm**.

### Map xử lý nhiều, Reduce xử lý ít

- **Lượng dữ liệu** ở **Map phase** **nói chung lớn hơn rất nhiều** so với **Reduce phase**.
- **Đặc biệt đúng** khi **cô đọng được thông tin**: vd **mỗi record** là **một dòng log rất dài**, và từ đó ta **chỉ trích ra một cặp key-value nhỏ**.
- → **Việc của Reduce phase** **trở nên nhỏ**, và **việc shuffle key** **cũng giảm bớt**.

### So với RDBMS

- Thành công của MapReduce nằm ở chỗ **không phải kéo dữ liệu ra khỏi node** để xử lý.
- Nếu làm **qua JDBC** với **RDBMS**: chạy **SQL**, **tải dữ liệu vào bộ nhớ**, rồi **xử lý**.
  - **Tất nhiên** có thể **viết stored procedure**, nhưng **không chạy procedure phân tán** trên **nhiều node** được.
  - Có **nhiều RDBMS** thì phải **đưa dữ liệu từ nhiều node** vào **bộ nhớ của node đang xử lý**, tức **application node**.
  - → Phải **kéo toàn bộ dữ liệu ra**, **tốn công khổng lồ**. Dữ liệu **khổng lồ** thì phải **chịu chi phí truyền** chừng ấy dữ liệu.
- Với **MapReduce**: **logic code đi tới từng node**, tới **dữ liệu trên các node khác nhau**, **xử lý dữ liệu ngay tại đó**, **cô đọng ngay tại đó**, **rồi mới di chuyển**.
- → Vì vậy người ta nói trong MapReduce, **"đưa logic tới dữ liệu"** **thay vì** **"đưa dữ liệu tới logic"**. Điều này **nên nhớ**.

---

## 7. Nhiều loại input / output

```
   INPUT (Map)                         HADOOP MAPREDUCE CLUSTER                     OUTPUT (Reduce)
   HDFS     ─┐                     ┌────────────────────────────────────┐        ┌─ HDFS
   HBase    ─┼──► (nguồn chia dữ ──►│ Map ──► output TRUNG GIAN (luôn    │──► ────┼─ HBase
   Cassandra─┘    liệu trên nhiều   │         trên đĩa cluster Hadoop)   │        ├─ Cassandra
                  node, song song)  │ ──► Reduce                         │        └─ bất kỳ (kể cả DB
                                    └────────────────────────────────────┘           một node, nếu output nhỏ)
```

- Trong ví dụ, **input là HDFS**, **output cuối cũng ghi lên HDFS**.
- Với Hadoop MapReduce, **input/output không chỉ là HDFS**, mà có thể là **nguồn input song song khác**:

| Nguồn | Dùng làm |
|---|---|
| **HBase** | **Input cho Map**, **output cho Reduce**, hoặc **cả hai** |
| **Cassandra** | Tương tự |
| **Database / data source bất kỳ** **chia được dữ liệu trên nhiều node** | **Hợp lý** để dùng, **ít nhất cho Map phase**, nơi **input rất lớn** |

- **Reduce phase**: **chọn gần như data source nào cũng được**. **Đặc biệt** khi **output của Reduce nhỏ**, ta **không bị bó buộc** vào nguồn output song song; có thể **ghi kết quả vào hệ chạy trên một node**.
- → Hadoop MapReduce **không chỉ chạy trên HDFS**; nó dùng được **HBase, Cassandra** làm **nguồn input hay output**.

### Ràng buộc

- **Output trung gian** ghi xuống đĩa **luôn được ghi trên cluster Hadoop** nơi **Hadoop MapReduce đang chạy**.
- → **Chỉ chạy được Hadoop MapReduce trên cluster Hadoop**, nhưng vd **input từ HBase**, **output ghi vào Cassandra** thì được. **Code vẫn chạy trên cluster Hadoop MapReduce**.
- Nếu **input và output đều là HDFS** thì **mọi thứ diễn ra trên HDFS**.

---

## 8. Khi nào dùng Hadoop + MapReduce

- MapReduce **xử lý được lượng dữ liệu khổng lồ**, xử lý **trên node chứa dữ liệu**, nên **cực kỳ mạnh** để **xử lý dữ liệu khổng lồ**.
- Nếu phải **chọn storage** để **ghi lượng dữ liệu khổng lồ vĩnh viễn**, và dữ liệu đó **phải được xử lý** **dưới dạng batch**:
  - → **MapReduce là lựa chọn đúng**,
  - → **Hadoop là lựa chọn đúng**, vì **Hadoop đi kèm MapReduce**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Code WordCount kinh điển (Hadoop Java API)**: đúng ví dụ "mọi tài liệu đều dùng":
>
> ```java
> public static class TokenizerMapper extends Mapper<Object, Text, Text, IntWritable> {
>   private final static IntWritable ONE = new IntWritable(1);
>   private final Text word = new Text();
>   public void map(Object key, Text line, Context ctx) throws IOException, InterruptedException {
>     for (String w : line.toString().split("\\s+")) {     // MAP HANDLER: dòng → các (từ, 1)
>       word.set(w);
>       ctx.write(word, ONE);
>     }
>   }
> }
> public static class IntSumReducer extends Reducer<Text, IntWritable, Text, IntWritable> {
>   public void reduce(Text key, Iterable<IntWritable> values, Context ctx) throws IOException, InterruptedException {
>     int sum = 0;
>     for (IntWritable v : values) sum += v.get();          // REDUCE HANDLER: cộng các value của 1 key
>     ctx.write(key, new IntWritable(sum));
>   }
> }
> // job.setCombinerClass(IntSumReducer.class);  // combiner: gộp CỤC BỘ trước khi shuffle
> // job.setNumReduceTasks(2);                    // "số node Reduce" trong bài giảng
> ```
>
> Với bài toán exception, Map handler sẽ **lọc** dòng thuộc **tháng trước** và chứa `Exception`, rồi emit `(tên exception, 1)`. Tương đương SQL: `SELECT exception, COUNT(*) FROM logs WHERE ts >= … GROUP BY exception`.
>
> **Luồng chi tiết:**
> 1. **InputFormat** chia **InputSplit**: split **logic**, thường bằng 1 block HDFS, nên số map task = số split.
> 2. **RecordReader** đọc record. `TextInputFormat` cho key = **byte offset**, value = **dòng**.
> 3. Chạy **map**.
> 4. **Partitioner** (mặc định `HashPartitioner`: `hash(key) % numReduceTasks`, đúng "hash của key" trong bài).
> 5. **Sort + spill** xuống **đĩa local** của node (không phải HDFS).
> 6. **Shuffle**: reducer **kéo** phần của mình qua HTTP.
> 7. **Merge sort** để mọi value của một key nằm liền nhau.
> 8. Chạy **reduce**.
> 9. **OutputFormat** ghi `part-r-00000`… lên HDFS.
>
> **"MapReduce tự gộp Apple 1, Apple 1" phải hiểu cẩn thận:**
> - Việc **nhóm theo key** ở reducer là tự động (nhờ sort/merge).
> - **Gộp sớm ngay tại node Map** (Apple 1 + Apple 1 → Apple 2) cần **combiner**, phải **bật tường minh**. Combiner giảm mạnh lượng shuffle, nhưng chỉ dùng được với phép **giao hoán và kết hợp** (sum, max). Nó **không dùng được với average** một cách ngây thơ.
>
> **YARN và khả năng chịu lỗi:**
> - Từ **Hadoop 2**, việc cấp tài nguyên do **YARN** đảm nhận: ResourceManager, NodeManager, và ApplicationMaster cho mỗi job. Hadoop 1 dùng JobTracker / TaskTracker.
> - Scheduler cố gắng đặt map task **node-local**, nếu không được thì **rack-local**.
> - Task lỗi được **chạy lại** trên node khác (input vẫn còn trên HDFS nhờ replication).
> - **Speculative execution** chạy bản sao của task chậm (straggler).
>
> **Data skew:** một key quá "nóng" (vd 90% exception là cùng một loại) dồn về **một reducer**, khiến cả job chờ reducer đó. Cách xử lý: combiner, salting key, chia reducer theo dải.
>
> **Hiện trạng:**
> - MapReduce do Google công bố năm **2004** (Dean & Ghemawat). Hadoop là bản mã nguồn mở.
> - MapReduce ghi đĩa giữa mọi bước nên **chậm** với job nhiều bước hoặc lặp (ML). Ngày nay phần lớn đã chuyển sang:
>   - **Apache Spark**: tính toán **trong bộ nhớ**, DAG nhiều bước. Vd `spark.read.text("hdfs:///logs/").select(explode(split("value", " ")).alias("w")).groupBy("w").count()`;
>   - **SQL trên dữ liệu lớn**: Hive (trên Tez / Spark), **Trino / Presto**, **Spark SQL**, **Athena**, **BigQuery**: viết `GROUP BY` thay vì Mapper/Reducer.
> - Tư tưởng **map → shuffle theo key → reduce** vẫn là nền tảng của các engine này (`reduceByKey`, `GROUP BY` phân tán).
> - Trên cloud, dữ liệu nằm ở **object storage** (S3 / GCS) tách khỏi compute; "đưa logic tới dữ liệu" được thay bằng **mạng rất nhanh** + **định dạng cột (Parquet / ORC)** + **predicate / projection pushdown**, tức chỉ đọc đúng cột và dải cần.

---

## 💡 Ý chính

> - **MapReduce**: thuật toán **xử lý file song song** **trên cluster Hadoop**, **đi kèm** khi cài Hadoop. Nó **không tự chia file**; file **đã chia sẵn** trên HDFS.
> - Bài toán **đếm exception trong log một tháng** ≈ **word count** (ví dụ chuẩn của tài liệu Hadoop).
> - **Map phase** (chạy **trên node chứa dữ liệu**, **song song**, vd 1.000 node):
>   - **framework** tách split thành **record** (mỗi dòng một record);
>   - **Map handler** ta viết **parse** record thành **cặp key-value**, vd (Apple, 1), kể cả lặp vẫn emit 1; với exception là (NullPointerException, 1);
>   - **đọc đĩa → tính trong bộ nhớ → ghi đĩa**.
> - **Reduce phase**:
>   - **số node Reduce** do user **cấu hình** (1, 2, 5…); framework chọn máy rảnh;
>   - **shuffle** key theo **hash(key)** (Apple → node 1, Plum → node 2);
>   - **Reduce handler** ta viết **tổng hợp** (sum, concat… tùy ta), vd Apple 3, Orange 2, Mango 2;
>   - **ghi output lên HDFS**.
> - **Vai trò**: **Map = lọc + biến đổi** tại chỗ; **Reduce = shuffle + nhóm (merge sort) + tổng hợp**.
> - **Thành công nhờ "đưa logic tới dữ liệu"**: code chạy **ngay trên data node**, **cô đọng** (dòng log lớn → key-value nhỏ) trước khi di chuyển, nên **Reduce và shuffle nhẹ**. RDBMS + JDBC thì **kéo toàn bộ dữ liệu** về application node; stored procedure **không chạy phân tán**.
> - **Input/output**: HDFS, **HBase**, **Cassandra** hay nguồn **chia được dữ liệu trên nhiều node** (nhất là cho Map). Output Reduce nhỏ thì **ghi vào hệ một node** cũng được. **Output trung gian luôn trên cluster Hadoop**, và **code luôn chạy trên cluster Hadoop**.
> - **Lưu vĩnh viễn dữ liệu khổng lồ + xử lý batch** → **Hadoop + MapReduce**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**Map-Reduce**" (xuyên suốt) | **MapReduce** | Tên chuẩn |
| "we have stored, let's say, our **logged data**" | our **log data** | Dạng từ |
| "**and that will be huge amount of data**" | that will be **a huge amount** of data | Thiếu mạo từ |
| "**we will take our all log files**" | we will take **all our** log files | Trật tự từ |
| "**on different, different nodes**" | on **many different** nodes | Văn nói Ấn Độ |
| "**but this is really, mean that** Map-Reduce is going to work on our split files" | but this **really means** that MapReduce works on our split files | Nói vấp |
| "**It will further split our, file splits** into smaller records" | It further splits **our file splits** into records | Nói vấp |
| "**So this is happening on a parallel**" | This is happening **in parallel** | Giới từ |
| "**So Map reads the file from this. We already spoke about that.**" | Map reads the file split (from HDFS) | Ám chỉ slide |
| "**which is, for which we don't have to write any code**" | for which we don't have to write any code | Lặp |
| "**we will split our each line** into different words" | we will split **each line** into words | Trật tự từ |
| "**and again, each, against each word**, we will put a word count" | and against each word, we put a count | Nói vấp |
| "**We don't need to just, in this example**" | In this example, … | Nói dở |
| "**keep tracking of** those messages" | **keep track of** those messages | Thành ngữ |
| "the Map handler that we have written **has does** the parsing" | **has done** the parsing | Sai dạng động từ |
| "**parallelly**" (nhiều lần) | **in parallel** | Văn nói Ấn Độ |
| "**is in position of handling** that Reduce logic **or is in position to run**" | is **in a position to** run that Reduce logic | Thiếu mạo từ; lặp |
| "**it can be two node**" | two **nodes** | Số nhiều |
| "**Which node it should shuffle each key?**" | **To which node should each key be shuffled?** | Câu hỏi sai ngữ pháp |
| "all these keys **will be shuffle**" / "the processed data **is shuffle**" | will be **shuffled** / is **shuffled** | Sai dạng bị động |
| "**It can be sum of its values. It can be concatenation of its values.**" | It can be **the sum** or **a concatenation** of its values | Thiếu mạo từ |
| "**They're very similar to Map phase.**" | **This is similar to the Map phase.** | Đại từ |
| "**We would have put anything over here.**" | We **could have put** anything here | Sai thức động từ |
| "**Orange has two, Orange key value is two**" | Orange has two | Lặp |
| "**These files will spread** over multiple nodes" | These files **were spread** | Sai thì |
| "**the aggregation of results happen**" | the aggregation of results **happens** | Sai chủ-vị |
| "**using merge, sort, and all those algorithms**" | using **merge sort** and similar algorithms | Nghe nhầm (merge sort là một thuật toán) |
| "**instead of bringing out data to logic**" | instead of **bringing data to logic** | Thừa "out" |
| "**so you'll have to, you'll run an SQL**" | you'll run **a SQL query** | Nói vấp |
| "**If you ever transfer that much of data**" | If you transfer that much data | Thừa "of" |
| "**Especially if our Reduce output is small, then no need to, we're not just bound by**" | Especially if the Reduce output is small, **we're not bound to** a parallel output | Nói vấp |
| "**this will always be run on. This will always be written on Hadoop cluster**" | it will always be written on **the Hadoop cluster** | Nói vấp |
| "**It process that data**" | It **processes** that data | Sai chủ-vị |
| "**So if you are writing, if you have to choose a storage**" | If you have to choose storage | Nói vấp |
