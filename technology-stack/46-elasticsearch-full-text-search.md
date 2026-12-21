# Bài 46: Elasticsearch: full-text search và inverted index

> Đã có khả năng **di chuyển dữ liệu** (qua [Logstash](43-logstash-architecture.md), [Fluentd](45-fluentd.md) và các công cụ khác), câu hỏi tiếp theo là: **lưu dữ liệu ở đâu?** Có **hai lựa chọn** sẽ bàn: **Elasticsearch** và **Hadoop**. Bài này nói về **Elasticsearch**: **full-text search** là gì, **inverted index** hoạt động ra sao, và **Elasticsearch lưu gì**.

---

## 1. Hai kiểu lưu dữ liệu log / unstructured

```
   LOG / DỮ LIỆU KHÔNG CẤU TRÚC
            │
            ├──► (1) FILE STORAGE: lưu NGUYÊN là file ────────► HADOOP (bàn sau)
            │
            └──► (2) DATA STORE
                   ├── RDBMS  ✗ (rõ ràng không hợp với unstructured data)
                   └── NoSQL  ✓ (được thiết kế cho unstructured data)
                          └── ELASTICSEARCH (chưa bàn): document-oriented,
                              chuyên FULL-TEXT SEARCH
```

| Kiểu | Mô tả |
|---|---|
| **(1) File storage** | Lưu dữ liệu log **nguyên trạng, dưới dạng file**. **Hadoop** là kiểu lưu trữ này (bàn sau) |
| **(2) Data store** | Lưu vào **một kiểu data store** nào đó |

- Trong các data store đã học:
  - **RDBMS** **loại ngay** cho **dữ liệu không cấu trúc**, vì **lý do hiển nhiên**.
  - **NoSQL** thì **chắc chắn lưu được** log / dữ liệu không cấu trúc, vì **NoSQL được thiết kế cho dữ liệu không cấu trúc**.

### Elasticsearch: một "NoSQL" riêng loại

- Ta đã **bàn chi tiết** các NoSQL database, nhưng **còn một cái chưa bàn**: **Elasticsearch**.
- Thực ra Elasticsearch **có hạng mục riêng**; nó **thường không được xếp vào NoSQL database**, **dù về bản chất nó là database hướng document (document-oriented)**.
- Nó được **thiết kế cho full-text search**. Đó là điều cần hiểu: **vì sao Elasticsearch đặc biệt** so với các NoSQL database, và **dùng nó để tìm kiếm dữ liệu ra sao**.

### Không phải NoSQL / RDBMS không tìm kiếm được

- **NoSQL hay RDBMS** **cũng tìm được**, vì chúng **có index**, dùng index để **tìm một record**.
- Nhưng **loại index** Elasticsearch dùng **khác**: gọi là **inverted index**, và nó **cho phép full-text search**.

---

## 2. Ví dụ: ba log statement = ba document

> Transcript không ghi nội dung slide. Ba câu dưới đây là **ví dụ minh họa**, dựng sao cho khớp các kết quả bài giảng nêu.

| Document ID (key) | Nội dung (value) |
|---|---|
| **Document 1** | `Exception in order module` |
| **Document 2** | `Order placed, you're notified by email` |
| **Document 3** | `Order shipped, you're all set` |

- Có **ba log statement**, gọi là **document**. Cũng có thể coi chúng là **các row của database**.
- Mỗi document được **định danh bằng document ID**, ở đây là **ID tùy ý**: Document 1, 2, 3.
- Lưu trong data store thì ta có **các cặp key-value**. Ta đang nói **Elasticsearch là database key-value** (hay NoSQL). Đó là **định dạng ta kỳ vọng** có trong Elasticsearch.
- Nhưng Elasticsearch **còn duy trì thêm một thứ**: **inverted index**. Hiểu nó thì **hiểu full-text search là gì**.

---

## 3. Inverted index

### Câu hỏi

> Từ **"you're"** được dùng **bao nhiêu lần**, và **trong những document nào**? Muốn **tìm nhanh** khi có **rất, rất nhiều document**, ta cần **inverted index**.

### Cách xây

1. **Lấy từng document**.
2. **Trích mọi term** ra khỏi document. Ở đây **tất cả là term dạng chuỗi**; **cũng có thể có term kiểu khác** như **ngày**, **số**, nhưng cho tiện ta **chỉ xét chuỗi**.
3. Mỗi **từ** được gọi là **một term**, và được **đưa vào index**, cùng với:
   - **số lần** gặp từ đó **trên toàn bộ document**,
   - **những document nào** chứa từ đó.

| Term | Tần suất | Document |
|---|---|---|
| all | 1 | 3 |
| by | 1 | 2 |
| email | 1 | 2 |
| **exception** | 1 | **1** |
| in | 1 | 1 |
| module | 1 | 1 |
| notified | 1 | 2 |
| **order** | 3 | **1, 2, 3** |
| placed | 1 | 2 |
| set | 1 | 3 |
| shipped | 1 | 3 |
| **you're** | **2** | **2, 3** |

- Vd **"you're"** **xuất hiện hai lần**: **một lần ở Document 2**, **lần nữa ở Document 3**. Đó là thông tin được lưu trong inverted index.
- (Các term được **sắp xếp**, điều này quan trọng ở mục 5.)

### Ví dụ quen thuộc: index ở cuối sách

```
   ĐẦU SÁCH: MỤC LỤC                          CUỐI SÁCH: INDEX (inverted index)
   Chương 1 ........ trang 1                  exception ........ 12, 87
   Chương 2 ........ trang 25                 order ............ 3, 45, 90
   (từ VỊ TRÍ → NỘI DUNG,                     (từ TỪ KHÓA → VỊ TRÍ)
    như primary key index)
```

- **Đầu sách** có **index bình thường** (mục lục), có thể coi như **primary key index**.
- **Cuối sách** có **index gọi là inverted index**. Đó **chính xác** là thứ ta đang dựng.

---

## 4. Inverted index + key-value = Elasticsearch

```
   Tìm "exception":
   INVERTED INDEX: exception → [Doc 1] ──► KEY-VALUE: get(Doc 1) ──► "Exception in order module"

   Tìm "order":
   INVERTED INDEX: order → [Doc 1, Doc 2, Doc 3] ──► get(Doc 1), get(Doc 2), get(Doc 3)
```

- Khi **đọc mọi document** lưu vào Elasticsearch, Elasticsearch:
  - **lưu chúng dưới dạng key-value**,
  - **đồng thời quét và parse** mọi document,
  - **đưa mọi term** lấy được từ mỗi document **vào inverted index**.
- Muốn **tìm một từ**, vd **"exception"**: **đi đâu để tìm?**
  - **Inverted index cho biết** từ **exception** có trong **Document 1**.
  - Vì đây là **database key-value**, ta **tới thẳng Document 1** và **lấy document đó**.
- **Có thể có nhiều document**: vd với **"order"**, có **Document 1, Document 2, Document 3**, nên inverted index cho biết **có ba document**.
- → Đó là cách **full-text search** hoạt động, **kết hợp với key-value**. **Đó chính là Elasticsearch**.

### Bỏ gì vào cũng tìm được

- Ta **bỏ được document bất kỳ** vào Elasticsearch. Chúng là **JSON document** (bàn ngay sau).
- Nhưng ngay với ví dụ này: nếu **bỏ được chuỗi văn bản bất kỳ** dưới dạng **key-value** vào Elasticsearch, thì **tìm được bất kỳ từ nào** trong Elasticsearch.

---

## 5. Khác gì index của NoSQL / RDBMS?

| | Index RDBMS / NoSQL | Inverted index (Elasticsearch) |
|---|---|---|
| **Index trên** | **Một cột cụ thể** | **Từng từ** trong row |
| **Khái niệm cột** | Có | **Không cần** (với văn bản thuần) |
| **Tìm theo** | Giá trị của cột | **Bất kỳ từ nào** trong row |

- Ở đây ta **không tìm trên một cột cụ thể**: **chọn bất kỳ từ nào** trong một row.
- Trong row này, ta **không phân biệt** hay **gọi tên** các term **như các cột riêng**. Thậm chí **không có khái niệm cột**.
- **Index nằm trên cả row**. **Nói chặt chẽ** thì **không phải trên row**, mà **trên từng từ của row**: với Document 1, index có trên **exception**, trên **in**, trên **order**, trên **module**…

### Dựng và gộp inverted index

```
   Doc 1 ──► inverted index (nhỏ, SẮP XẾP) ──┐
   Doc 2 ──► inverted index (nhỏ, SẮP XẾP) ──┼──► MERGE (kiểu merge sort) ──► MỘT inverted index thống nhất
   Doc 3 ──► inverted index (nhỏ, SẮP XẾP) ──┘
   Thêm row mới ──► index mới ──► tiếp tục MERGE vào
```

- Để tạo inverted index, các database này **tạo inverted index cho từng document**, rồi **gộp (merge)** chúng thành **một inverted index thống nhất**.
- **Thêm row mới** thì **tiếp tục gộp** inverted index sinh ra từ các row mới thêm.
- **Gộp rất dễ**, vì các index được **giữ theo thứ tự sắp xếp**, nên dùng **merge sort** để gộp.
- → Full-text search hoạt động bằng cách **tạo inverted index trên từng từ** của **từng row** trong document.

---

## 6. Elasticsearch thực sự lưu gì: JSON document

- Trong ví dụ full-text search, ta coi **document là chuỗi**, tức **nội dung của document**.
- **Thay các chuỗi đó bằng JSON document** thì đó **chính là thứ Elasticsearch lưu**.

```json
{
  "_index": "accounts",
  "_type":  "person",
  "_id":    "1",
  "_source": {
    "name":            "John",
    "lastname":        "Doe",
    "job_description": "Systems administrator and Linux specialist"
  }
}
```

| Field | Ý nghĩa |
|---|---|
| **`_id`** | **ID của JSON document**, một **field nội bộ** Elasticsearch dùng để **định danh** document |
| **`_source`** | Trỏ tới **toàn bộ document**, tức **document ta thực sự chèn vào** Elasticsearch |

> Ví dụ `accounts` / `person` / John Doe theo tutorial Elasticsearch phổ biến thời có "type". Nội dung slide có thể khác.

### JSON cho thêm khả năng: tìm THEO FIELD

| Kiểu tìm | Ví dụ |
|---|---|
| **Full-text trên một field** | Trên field **job_description**, tìm document có từ **administrator** |
| **Full-text trên cả document** | Document có từ **John** không? **Không quan tâm** John nằm ở **name** hay **job_description** |
| **Giới hạn theo field** | Chỉ tìm **John** **trong field name**, **không** tìm trong **job_description** |

- → Elasticsearch **hiểu rằng document có các field bên trong**.

---

## 7. Index và type: như database và table

```
   RDBMS:          DATABASE  ──►  TABLE  ──►  ROW
   Elasticsearch:  INDEX     ──►  TYPE   ──►  DOCUMENT
   (theo bài giảng; "type" đã bị bỏ ở các bản mới, xem Bổ sung)
```

- **Chèn document** vào Elasticsearch thì **phải chỉ định index name**.
  - **Index name như database trong RDBMS**: trong RDBMS có **các database tách biệt logic**, **hoàn toàn không liên quan nhau**. Ở đây có **index**, **rất giống database**.
- **Giống table trong RDBMS**, ở đây có **type**. Phải chỉ định **document thuộc type nào**.
- → Như nói **một row thuộc table nào và database nào**. Phải chỉ định **hai thông tin này** **cùng với document**.

---

## 8. Hai cách lấy dữ liệu

### (1) Lấy theo ID: Elasticsearch như key-value store

```http
GET /accounts/person/1
```

- Từ **index accounts**, **type person**, lấy **record có ID = 1**.
- → Elasticsearch **hoạt động như key-value store**, trả về document **có ID 1**.

### (2) Search (query)

```http
GET /accounts/person/_search?q=job_description:linux
```

- **Lần này không phải fetch đơn giản**, mà là **search**. Điều kiện: **job_description phải chứa linux**.
- Elasticsearch **làm full-text search**, nhưng **giới hạn trên field job_description**, và **tìm Linux** trong đó.
- Có từ **Linux** trong **job_description**, nên **document ID này được trả về**. Elasticsearch **lấy document theo ID** đó, và ta **thấy document trong kết quả**.

### Search "mở" (không giới hạn field)

```http
GET /_search?q=john
GET /accounts/person/_search?q=john      # tương đương, có ghi rõ index + type
```

- **Không giới hạn** search vào **field JSON nào**: **lấy mọi document có từ John**.
- Document này **được chọn**, vì **có từ John**. **Không quan trọng** nó ở **name**, **lastname** hay **job_description**; ở **đâu cũng được chọn**.
- Trong các query này **có thể không ghi tên database (index) và type**, hoặc **ghi nếu muốn**. Hai query **hoàn toàn giống nhau**, chỉ khác là một query **có ghi tên database và type**.

---

## 9. Kiểu dữ liệu và mapping

- **Tìm trên một field cụ thể** thì **có ích** nếu Elasticsearch **biết kiểu dữ liệu** ta quan tâm.
  - Vd muốn **tìm số 0**: **không phải văn bản "0"**, mà thật sự là **số 0**, **kiểu number**.
- Vì ta **bỏ JSON document** vào, Elasticsearch **xác định được kiểu dữ liệu** của các field.
- Muốn **tùy chỉnh** việc đó, hoặc **khai báo tường minh**, dùng **mapping**: ánh xạ giữa **document ta đưa vào** và **cách ta muốn Elasticsearch lưu nó**.

---

## 10. Khi nào dùng Elasticsearch

- **Elasticsearch lưu JSON document**. Đó là **lý do** ta **chuyển log statement thành JSON** **qua Logstash hoặc Fluentd** ([bài 43](43-logstash-architecture.md)).

| Dùng cho | Không dùng cho |
|---|---|
| **Full-text search** trên database | **Giao dịch (transaction)** và những thứ kiểu đó, nơi có **cả tải đọc lẫn ghi** |
| **Thêm document mới** (vẫn có **tải ghi**: thêm ngày càng nhiều document) | **Sửa document** |
| **Chỉ để tìm kiếm document** | |

- Tiếp theo: **kiến trúc Elasticsearch**, để hiểu **khía cạnh scalability**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **"Type" đã bị bỏ.** Mapping type bị **deprecated từ 6.x**, **chỉ còn `_doc` từ 7.0**, và **bị gỡ hẳn ở 8.0**. Ngày nay:
> - **một index ≈ một table** (không còn là "database");
> - nhiều index được nhóm bằng **index pattern / alias / data stream**.
>
> Các lệnh trong bài viết theo kiểu hiện đại:
>
> ```http
> PUT  /accounts/_doc/1        { "name": "John", "lastname": "Doe", "job_description": "Systems administrator and Linux specialist" }
> GET  /accounts/_doc/1                                   # theo ID (key-value)
> GET  /accounts/_search?q=job_description:linux           # query string ngắn gọn
> POST /accounts/_search  { "query": { "match": { "job_description": "linux" } } }   # Query DSL
> POST /accounts/_search  { "query": { "multi_match": { "query": "john", "fields": ["*"] } } }
> ```
>
> **Analyzer: term được tạo ra thế nào.** Trước khi vào inverted index, văn bản đi qua **analyzer**:
> - **character filter**: vd bỏ thẻ HTML;
> - **tokenizer**: tách từ. Standard tokenizer giữ "you're" là một token;
> - **token filter**: **lowercase** (nên "Order" và "order" là một term), **stop words**, **stemming** ("shipped" → "ship"), **synonym**.
>
> Câu query cũng đi qua **cùng analyzer**. Đó là lý do tìm "Linux" vẫn khớp "linux".
>
> **Inverted index thật lưu nhiều hơn danh sách document.** **Postings list** gồm doc ID, **term frequency**, **vị trí (position)** để làm **phrase query** ("order module") và **offset** để highlight. Kết quả được **chấm điểm liên quan (relevance)** bằng **BM25** (mặc định từ 5.0; trước đó là TF-IDF). Đây là điểm khác lớn so với `WHERE col LIKE '%x%'`: Elasticsearch **xếp hạng** kết quả.
>
> **text vs keyword:**
> - Field **`text`** được analyze để full-text search.
> - Field **`keyword`** giữ nguyên giá trị để lọc chính xác, sort, aggregate (dùng **doc values**, lưu theo cột).
> - Dynamic mapping thường tạo cả hai: `name` (text) + `name.keyword`.
>
> **"Merge" chính là segment của Lucene.** Elasticsearch xây trên **Apache Lucene**:
> - document mới vào **buffer bộ nhớ**;
> - mỗi **refresh** (mặc định **1 giây**) tạo **một segment bất biến** mới, có inverted index riêng. Vì thế gọi là **near real-time**;
> - **background merge** gộp các segment nhỏ thành segment lớn, đúng ý "gộp index đã sắp xếp" của bài giảng.
>
> Vì segment **bất biến**, **update = đánh dấu xóa bản cũ + index bản mới**. Đây là **lý do kỹ thuật** khiến Elasticsearch **không hợp để sửa document liên tục**.
>
> **Dynamic mapping có bẫy:**
> - Giá trị đầu tiên là `"0"` (chuỗi) thì field bị map thành text/keyword, sau đó số `0` vẫn bị coi như chuỗi.
> - Log có field tùy ý gây **mapping explosion**, vượt `index.mapping.total_fields.limit`, mặc định 1000.
> - → Production nên dùng **explicit mapping** / **index template**.
>
> **Không phải nguồn dữ liệu gốc:** Elasticsearch **không có transaction ACID nhiều document**, và nhất quán theo refresh. Thực tế thường giữ **source of truth** ở database khác (hoặc log gốc ở S3/HDFS). Elasticsearch là **chỉ mục tìm kiếm** có thể **re-index** lại khi cần.
>
> **RDBMS cũng có full-text search** bằng chính inverted index: **PostgreSQL** (`tsvector` + **GIN index**), **MySQL `FULLTEXT`**. Chúng đủ cho nhu cầu vừa phải; Elasticsearch mạnh hơn ở quy mô lớn, relevance, analyzer, aggregation.
>
> **Hệ sinh thái:**
> - Cùng nền Lucene: **Apache Solr**, **OpenSearch** (fork của Elasticsearch).
> - Engine nhẹ: **Meilisearch**, **Typesense**.
> - Elasticsearch nay còn làm **vector search** (`dense_vector`, kNN, hybrid search cho RAG), có query language **ES|QL**.

---

## 💡 Ý chính

> - **Lưu dữ liệu log / unstructured**:
>   - (1) **nguyên dạng file** trong file storage → **Hadoop** (bàn sau);
>   - (2) **data store**: **RDBMS loại**, **NoSQL hợp** (thiết kế cho unstructured).
> - **Elasticsearch**: **document-oriented**, thường được xếp **hạng mục riêng**, **chuyên full-text search** nhờ **inverted index**. NoSQL/RDBMS cũng có index, nhưng là **index trên cột**.
> - **Inverted index**:
>   - **trích mọi term** (chuỗi; có thể ngày, số) từ mỗi document;
>   - lưu **tần suất** + **danh sách document** chứa term (vd "you're": 2 lần, Doc 2 và Doc 3);
>   - như **index cuối sách**; index đầu sách giống primary key index.
> - **Elasticsearch = inverted index + key-value**: tìm "exception" → inverted index chỉ ra **Doc 1** → **lấy Doc 1 theo key**. "order" → **3 document**.
> - Index **trên từng từ của row**, **không có khái niệm cột**. Mỗi document có inverted index riêng, rồi **merge** thành một index thống nhất; index **sắp xếp** nên **gộp kiểu merge sort** dễ dàng.
> - **Elasticsearch lưu JSON document**: `_id` (ID nội bộ), `_source` (toàn bộ document). Tìm được **cả document** hoặc **giới hạn theo field** (John chỉ trong name).
> - **Index ≈ database**, **type ≈ table** (theo bài giảng; type nay đã bỏ). Chèn document phải chỉ định index + type.
> - **Lấy dữ liệu**:
>   - **theo ID** (như **key-value store**);
>   - **search** theo field (`job_description:linux`);
>   - **search mở** (`q=john`, mọi field).
>
>   Ghi hay không ghi index/type thì query vẫn tương đương.
> - **Mapping**: Elasticsearch **tự nhận kiểu dữ liệu** từ JSON (vd **số 0** khác **chuỗi "0"**); có thể **tùy chỉnh / khai báo tường minh**.
> - Logstash/Fluentd **chuyển log sang JSON** vì Elasticsearch lưu JSON.
> - **Dùng Elasticsearch để tìm kiếm**: có tải ghi (thêm document), nhưng **không dùng để sửa document** hay **làm transaction**.
> - Tiếp theo: **kiến trúc và scalability** của Elasticsearch.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "the next thing that we are interested in, **that, where do we store** this data?" | the next thing we're interested in is **where to store** this data | Nói vấp |
| "When it comes to **storing of data**" | When it comes to **storing data** | Thừa giới từ |
| "any **unstructure** data" | any **unstructured** data | Sai dạng từ |
| "as files only in a file storage … **as files itself**" | as files **themselves** | Đại từ phản thân |
| "**although it's a document-oriented database only**" | although **it is essentially** a document-oriented database | "only" kiểu văn nói Ấn Độ |
| "to find certain **record**" | to find **a certain record** | Thiếu mạo từ |
| "**it's called as** inverted index" (nhiều lần) | **it's called an** inverted index | "called as" là văn nói Ấn Độ |
| "**So, there's the kind of format** we expect" | **That's the kind of format** we expect | Nghe nhầm |
| "**and in what all documents this word is, we can find this word, in which all documents**" | and **which documents** contain this word | "what all" là văn nói Ấn Độ; lặp |
| "**ti scans through**" | **it scans** through | Lỗi gõ |
| "**document, document, Document 2, Document 3**" | Document 1, Document 2, Document 3 | Nói vấp |
| "**So this is how inverted search works, and this inverted search works in combination of key-values too**" | This is how **full-text search with an inverted index** works, **in combination with key-value lookup** | Thuật ngữ; giới từ |
| "These are **adjacent documents**" | These are **JSON documents** | Nghe nhầm "JSON" thành "adjacent" |
| "**So indexes there on**, let's say, this Document 1" | **The index is there on** each word of Document 1 | Nghe nhầm |
| "**we are not differentiating them as, we are not differentiating or calling out**" | we are not calling out the terms in a row as separate columns | Lặp |
| "**they merge these documents** into one cohesive inverted index" | they merge **these per-document indexes** into one inverted index | Nói nhầm "documents" thay vì "indexes" |
| "**these inverted index that result out of** newly added rows" | **the inverted indexes resulting from** newly added rows | Số nhiều, giới từ |
| "so we **can used** merge sort" | so we **can use** merge sort | Sai dạng động từ |
| "**So the _id, it's** an internal field" | **The _id is** an internal field | Thừa chủ ngữ |
| "**in field called** job description" | in **the field called** job_description | Thiếu mạo từ |
| "**we have to specify a particular index, or, sorry, a particular document belongs to what kind of type**" | we have to specify **which type a document belongs to** | Giảng viên tự sửa |
| "**So we have to specify these two information**" | We have to specify **these two pieces of information** | "information" không đếm được |
| "**by doing grading**" | by doing **querying / searching** | Nghe nhầm (có thể là "querying") |
| "**We can also do open searches. So let's say we can just say, by not restricting, search to any particular JSON field, we can just say that.**" | We can also do open searches, **without restricting the search to any particular JSON field** | Nói vấp, lặp |
| "**I want any, all those documents**" | I want **all documents** | Nói vấp |
| "**it is useful that, if Elasticsearch is aware of what is the data type**" | it is useful if Elasticsearch **knows the data type** | Câu hỏi gián tiếp |
| "**So that's if we say** that we are interested in finding number zero" | **Say** we're interested in finding **the number zero** | Nghe nhầm |
| "**we really are interested**" | we **are really** interested | Trật tự từ |
| "**where it is aware of, it can determine**" | **it can determine** the data types of the fields | Nói vấp |
| "the document that we **are specified**" | the document that we **specify** | Sai dạng động từ |
| "**and all that kind of stuff there, both read and write kind of load is there**" | and all that, where there's both read and write load | Văn nói |
| "we will add **new and new** documents" | we will add **more and more** documents | Văn nói Ấn Độ |
