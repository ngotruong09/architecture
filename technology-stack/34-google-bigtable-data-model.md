# Bài 34: Google Bigtable: mô hình dữ liệu column family

> NoSQL database tiếp theo trong [lộ trình](28-datastore-products-roadmap.md): **Google Bigtable**, đại diện cho loại **column family**. Bài này xem **Bigtable lưu dữ liệu gì**, **column family** là gì, vì sao bảng **thưa (sparse)** và **được sắp xếp (sorted)**, **index key**, và **versioning theo timestamp**. Kiến trúc để bài sau.

---

## 1. Bigtable và HBase: gần như một

| | Google Bigtable | Apache HBase |
|---|---|---|
| **Quan hệ** | Bản gốc | **Bản hiện thực mã nguồn mở** của Google Bigtable |
| **Kiến trúc** | **Hoàn toàn không khác nhau** | |
| **Interface** | **Hơi khác**, nhưng nay **Bigtable cũng hỗ trợ interface của HBase** | |

> 🎯 **Biết Bigtable** thì **biết HBase**, và ngược lại.

---

## 2. Column family: dữ liệu được NHÓM theo cột

```
   ROW KEY │ DOCUMENT │ LANGUAGE │ REFERRER                                         
           │ (1 cột)  │ (1 cột)  │ trips.com      │ holidays.com  │ news.com        
   ────────┼──────────┼──────────┼────────────────┼───────────────┼────────────────
           │          │          │ ◄──────── 3 cột trong 1 column family ────────►
```

- Bigtable hỗ trợ kiểu lưu trữ **column family**: dữ liệu **được nhóm vào các column family**.
- Ví dụ có **một key** cho dữ liệu và **ba column family**:

| Column family | Số cột | Cần chỉ định tên cột? |
|---|---|---|
| **Document** | **1 cột** | **Không**: chỉ có một cột nên **không phải thêm / chỉ định tên cột** |
| **Language** | **1 cột** | **Không** |
| **Referrer** | **3 cột riêng** | **Có**: **column family** + **tên cột**. Vd `Referrer:trips.com`, `Referrer:holidays.com` |

- **Ở đâu có nhiều cột** thì phải **chỉ định tên cột cùng với column family**.

### Row key

- **Row key** **gần như giống** DynamoDB.
- Nhưng **ở đây không có sort key**. Sẽ thấy **vì sao không cần sort key**.

---

## 3. Tính chất của bảng: TreeMap persistent, phân tán, THƯA và SẮP XẾP

| | DynamoDB ([bài 32](32-dynamodb-intro.md)) | Bigtable |
|---|---|---|
| **Hình dung như** | **HashMap** | **TreeMap** |
| **Persistent** | ✓ | ✓ |
| **Phân tán** | ✓ | ✓ |
| **Thứ tự row** | Không | **Có thứ tự sắp xếp** (vì là TreeMap) |
| **Mật độ** | | **Thưa (sparse)** |

- Nói tới **TreeMap** là nói **các row được sắp xếp theo thứ tự nào đó**.
- Bảng **thưa (sparse)** và **được sắp xếp (sorted)**. Ví dụ dưới đây sẽ cho thấy vì sao.

---

## 4. Ví dụ: lưu trang web và backlink

### Biểu diễn LOGIC

| Row key | Document | Language | Referrer:trips.com | Referrer:holidays.com | Referrer:news.com |
|---|---|---|---|---|---|
| **www.airlines.com** | `<html>…</html>` (cả trang chủ) | EN | **"Check Flights"** | *(trống)* | *(trống)* |
| **www.hotel.com** | `<html>…</html>` (cả trang chủ) | EN | *(trống)* | **(có giá trị)** | **(có giá trị)** |

> Đây là **biểu diễn logic** của cách dữ liệu được lưu trong Bigtable.

### Column family Document

- Có **hai row key**, ứng với hai website **www.airlines.com** và **www.hotel.com**. Với mỗi row key ta lưu **trang web** vào **Document**.
- Với cả hai website, ta lưu **tài liệu HTML trang chủ**. Nó có thể **rất lớn**; vì **chỗ có hạn** nên hình **không hiện hết**, nhưng đó là **toàn bộ tài liệu HTML**.
- Như vậy có thể lưu **tài liệu HTML lớn**, hay **bất kỳ chuỗi, XML, JSON** nào.
- **Bigtable không quan tâm** bên trong lưu gì. **Điểm chính**: **kích thước dữ liệu có thể rất lớn**.

### Column family Language

- Lưu **ngôn ngữ** của website, ở đây **cả hai đều là tiếng Anh**.
- Vì **ngôn ngữ chỉ có một**, nên **chỉ có một cột**, **không đặt tên** cho cột, **giống** column family Document.

### Column family Referrer: thú vị nhất

```
   trips.com (trang có backlink)
   ┌──────────────────────────────────────────┐
   │ ... <a href="http://www.airlines.com">    │
   │        Check Flights                     │ ◄── LINK TEXT
   │     </a> ...                             │
   └──────────────────────────────────────────┘
                     │ "trips.com REFER tới airlines.com"
                     ▼
   Row www.airlines.com, cột Referrer:trips.com = "Check Flights"
```

- Column family Referrer **liệt kê mọi site đang trỏ tới (refer)** một site, ví dụ **airlines.com**.
- Xét **row đầu tiên**: airlines.com **được trỏ tới bởi**… Ví dụ có **website của một khách sạn**; để **đặt chỗ**, nó có **backlink tới airlines.com**. Ta nói **hotel.com refer tới airlines.com**: có **một backlink**.
- Ở đây ta **theo dõi những website nào có backlink tới airlines.com**:
  - **trips.com có backlink**, và trong backlink đó họ đặt **text "Check Flights"**. Bên dưới "Check Flights" là **HTTP link tới airlines.com**. → **"Check Flights" chỉ là link text**.
  - **holidays.com** **không refer** airlines.com → cột này **trống**.
  - **news.com** cũng **không refer** airlines.com → cột này **cũng trống**.

---

## 5. Vì sao bảng THƯA (sparse)?

- Tương tự, có thể có **hàng triệu cột ở đây, mà phần lớn trống**.
- **Vì sao những cột đó tồn tại?** Vì **chúng đang được dùng bởi các row khác**:
  - **hotel.com** được **holidays.com refer** → **có giá trị** ở cột đó,
  - hotel.com cũng được **news.com refer** → **có cột cho nó**, **ô này được điền**,
  - ô của **trips.com** thì **trống**, vì trips.com **không refer** hotel.com.
- Nếu **mở rộng** dữ liệu này ra **hàng nghìn, hàng triệu row**, sẽ thấy **hàng triệu triệu cột trống**.
- → Đó là lý do nói **dữ liệu này rất thưa**: **rất nhiều cột trống**, **rất ít cột có dữ liệu**. **Về logic**, thiết kế này trông **rất, rất thưa**.

---

## 6. Cách lưu THỰC SỰ: mỗi ô là một cặp INDEX KEY → VALUE

- **Không có cách nào** lưu đúng **theo dạng thưa** như trên. Cách lưu **thực tế hơi khác**.
- Dữ liệu được lưu **giống cấu trúc bảng–cột trong RDBMS**:

| Row key | Column family | Column name | Timestamp | **Value** |
|---|---|---|---|---|
| com.airlines | Document | *(trống)* | t1 | `<html>…</html>` |
| com.airlines | Language | *(trống)* | t1 | EN |
| com.airlines | Referrer | trips.com | t1 | Check Flights |
| com.hotel | Document | *(trống)* | t1 | `<html>…</html>` |
| com.hotel | Language | *(trống)* | t1 | EN |
| com.hotel | Referrer | holidays.com | t1 | … |
| com.hotel | Referrer | news.com | t1 | … |
| ◄────────────── **INDEX KEY** (composite) ──────────────► | | | | |

- **Cột đầu tiên** là **row key**, rồi **column family**, rồi **column name**:
  - **không có column name** (vd **Document**) → column name **để trống**,
  - rồi tới **timestamp**.
- **Toàn bộ phần từ row key tới timestamp** là **index key**.
- **Value** của index key là **thứ nằm trong ô** (cell).

### Rất giống KEY-VALUE

```
   INDEX KEY = ROW KEY + COLUMN FAMILY + COLUMN NAME + TIMESTAMP   ──►   VALUE (nội dung ô)
               └──────────────────── composite key ─────────────┘
```

- Nhìn kỹ thì đây **rất giống key-value**: **key là composite key**, đi **từ row key tới timestamp**, rồi tới **value**.
- **Mỗi ô** trở thành **một value**; **row key + column family + column name + timestamp** tạo thành **index key**, cũng có thể gọi là **primary key**.
- **Về khái niệm**, **primary key trong RDBMS** và **index key trong Bigtable** là **y hệt**.
- **Mỗi ô** đều có **một index key**.

### Không còn thưa nữa

- Giờ dữ liệu **không còn được lưu thưa**. **Chỉ biểu diễn logic** trông như dữ liệu thưa.
- Dữ liệu **có thể thưa**, nhưng Bigtable **không lưu nó dưới dạng thưa**. Cách biểu diễn của Bigtable **khá gọn (compact)**: **một index key** (composite của **row key, column family, column name, timestamp**) và **một value**, **giống hệt key-value database**.
- → **Mỗi ô** trở thành **một cặp key-value**.

---

## 7. TIMESTAMP trong key → VERSIONING, ghi nhanh

```
   Sửa giá trị Referrer:trips.com của com.airlines:

   KHÔNG update tại chỗ. CHỈ THÊM index key mới với TIMESTAMP mới:
   com.airlines | Referrer | trips.com | t1 | "Check Flights"        ◄── phiên bản CŨ (chưa xóa ngay)
   com.airlines | Referrer | trips.com | t2 | "Book Flights Now"     ◄── phiên bản MỚI
```

- Điểm **thú vị** đã thêm vào: **timestamp cũng là một phần của key**.
- **Cùng một trường** có thể có **nhiều giá trị** ứng với **các timestamp khác nhau** → Bigtable **giữ nhiều phiên bản** cho **cùng row key** (hay cùng index key, trừ timestamp). Đây là **điểm độc đáo** của Bigtable.
- **Lần sau** cần **sửa một giá trị**, **không phải tới update** đúng giá trị cột đó. Chỉ cần **thêm index key mới** với **timestamp mới** và **value mới**.
  - **Giá trị cũ không bị xóa ngay**.
  - **Giá trị mới** lưu thành **phiên bản mới**, **giá trị cũ** thành **phiên bản cũ**.
- Đây là **tính năng quan trọng** của Bigtable; sẽ thấy nó giúp **thao tác ghi nhanh** thế nào.

---

## 8. Mọi row được SẮP XẾP theo index key

- **Mọi row** trong Bigtable được **sắp xếp theo index key**.
- Vd **com.hotel** đứng **sau** **com.airlines** trong thứ tự, vì mọi row **đã được sắp xếp**.
- **Bảng sẽ bị chia** trên **nhiều node**, nhưng **về logic**, **toàn bộ bảng** dù nằm trên nhiều node **vẫn theo thứ tự sắp xếp**.
- Bigtable duy trì **index dạng cây (phân cấp)** để **tới được từng row**. Biết **index key** thì Bigtable dùng nó, và vì **mọi thứ đã sắp xếp**, nó **nhanh chóng tới được** index key đó.
- → Ta nói dữ liệu Bigtable **được sắp xếp, giống TreeMap**.

---

## 9. Vài điều cần lưu ý thêm

| Điểm | Chi tiết |
|---|---|
| **Số column family có hạn** | Phải **quyết định khi thiết kế bảng**, và nên **dưới 100**. **Không phải hạn chế lớn**, vì **mỗi column family** có thể có **hàng triệu cột** |
| **Số cột: không giới hạn** | Thực tế **mỗi cột được lưu như một row**, và **số row không có giới hạn**. → **Cột hoàn toàn không bị ràng buộc**. Column family có **chút ràng buộc**, nhưng **thực tế không phải hạn chế**, chỉ là **điều cần biết** |
| **Lợi ích của column family** | **Nhóm** các cột trong bảng → giúp Bigtable **tiết kiệm dung lượng lưu trữ** và **tìm kiếm nhanh hơn**. Đó là **lý do có cách tổ chức column family** |
| **Đọc/ghi atomic** | Đọc/ghi **cho một key** là **atomic**, như đã thấy ở Dynamo; **điển hình** của **mọi hệ NoSQL** |
| **Versioning bằng timestamp** | Chỉ **đổi value** thì thêm **row mới** với **index key gần như giống hệt**, **chỉ khác timestamp**. **Index key cũ vẫn còn**, index key **với timestamp mới** được **chèn vào bảng** |
| **Dọn phiên bản** | **Nhiều phiên bản** được giữ, và **bị dọn** khi Bigtable **compaction** để **giảm dung lượng** bảng chiếm. Có thể **chỉ định số phiên bản muốn giữ** |

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Ví dụ này lấy từ paper Bigtable (OSDI 2006)**: bảng **Webtable** với các column family `contents:`, `language:`, `anchor:` (bài giảng gọi là Document, Language, Referrer).
>
> **Vì sao row key là `com.airlines` chứ không phải `www.airlines.com`?** Paper lưu URL **đảo ngược tên miền** (`com.cnn.www`). Vì bảng **sắp xếp theo row key**, đảo ngược giúp **mọi trang cùng domain** (`com.cnn.www`, `com.cnn.money`…) **nằm liền nhau**, quét một domain rất nhanh. Đây là kỹ thuật **thiết kế row key** quan trọng nhất trong Bigtable/HBase:
> - Row key quyết định **dữ liệu nằm cạnh nhau** và **tải phân bố ra sao**.
> - **Tránh** row key **tăng đơn điệu** (vd timestamp đứng đầu), vì mọi ghi mới sẽ dồn vào **một tablet / region** (hotspot). Thường dùng **salting / hashing tiền tố** hoặc **đảo thứ tự trường**.
> - Đây là lý do **"không cần sort key"**: bản thân **row key đã được sắp xếp**, nên ghép nhiều trường vào row key (vd `user#2025-01-01`) là có ngay **range scan**.
>
> **"Index ba cấp"** để tìm row, theo paper:
> - **Chubby** giữ vị trí **root tablet**.
> - Root tablet trỏ tới các **METADATA tablet**.
> - METADATA tablet trỏ tới các **user tablet**.
> - Client **cache** vị trí, nên thường không phải đi lại 3 bước.
>
> **Atomic chính xác hơn:** Bigtable đảm bảo **atomic cho mọi thao tác trên MỘT ROW** (đọc–sửa–ghi nhiều cột trong cùng row), **không có transaction xuyên row**. HBase tương tự.
>
> **Giới hạn và GC trên Cloud Bigtable:**
> - Tối đa **100 column family** mỗi bảng (khớp với "dưới 100" trong bài).
> - **Garbage collection policy** theo **số phiên bản tối đa** và/hoặc **tuổi tối đa** (max age), áp dụng **bất đồng bộ** khi compaction.
> - Một **cell** nên nhỏ hơn **10 MB**, một **row** nên nhỏ hơn **100 MB**.
>
> **Interface:** Cloud Bigtable có **HBase client cho Java** (tương thích API HBase), client riêng cho nhiều ngôn ngữ, và gần đây hỗ trợ truy vấn bằng **GoogleSQL**.
>
> **"Kiến trúc hoàn toàn giống nhau"** là đúng về ý tưởng. Các thành phần tương ứng:
>
> | Bigtable | HBase |
> |---|---|
> | Tablet / tablet server | Region / RegionServer |
> | GFS / **Colossus** | **HDFS** |
> | **Chubby** | **ZooKeeper** |
> | SSTable | HFile |

---

## 💡 Ý chính

> - **Google Bigtable** ≈ **Apache HBase** (HBase là bản **mã nguồn mở** của Bigtable): **kiến trúc giống hệt**, interface hơi khác (nay Bigtable **hỗ trợ cả interface HBase**). Biết một cái là biết cái kia.
> - Lưu kiểu **column family**: dữ liệu **nhóm theo column family**. Column family **một cột** (Document, Language) **không cần tên cột**; **nhiều cột** (Referrer) thì phải ghi **family:tên cột** (vd `Referrer:trips.com`).
> - **Row key** giống DynamoDB nhưng **không có sort key**.
> - Bảng như **TreeMap persistent, phân tán**: **được sắp xếp** và **thưa**.
> - **Ví dụ**: row là website (airlines.com, hotel.com); **Document** = HTML trang chủ (có thể **rất lớn**; Bigtable **không quan tâm** nội dung); **Language** = EN; **Referrer** = các site có **backlink** tới nó, value là **link text** (vd trips.com → "Check Flights"). Cột tồn tại vì **row khác dùng** → **hàng triệu cột trống** → **rất thưa** (về logic).
> - **Lưu thực tế**: mỗi ô là **index key = row key + column family + column name + timestamp** → **value**, giống **key-value**, **gọn**, **không thưa**. Index key **tương đương primary key** trong RDBMS.
> - **Timestamp trong key** → **versioning**: sửa thì **thêm index key mới** với timestamp mới, **bản cũ không xóa ngay** → **ghi nhanh**.
> - **Mọi row sắp xếp theo index key** (vd com.airlines trước com.hotel), **dù bảng chia trên nhiều node**; index giúp **tới row rất nhanh**.
> - **Column family < 100**, chọn **lúc thiết kế**; **số cột không giới hạn** (mỗi cột là một row). Column family giúp **tiết kiệm lưu trữ, tìm nhanh hơn**. Đọc/ghi một key là **atomic**. **Phiên bản cũ bị dọn khi compaction**; có thể **chỉ định số phiên bản giữ lại**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**Google Big Table**" (xuyên suốt) | **Google Bigtable** | Tên sản phẩm viết liền |
| "Apache HBase is **open source implementation**" | is **an open-source implementation** | Thiếu mạo từ |
| "Row key is pretty much **same as**" | pretty much **the same as** | Thiếu mạo từ |
| "**But here, Row Key, there is no sort key**" | But here, **with the row key**, there is no sort key | Câu lủng củng |
| "tables in Google Big Table, **they are stored as Tree-Map**" | tables are stored as a **TreeMap** | Thừa đại từ; tên lớp Java viết liền |
| "Like we earlier discussed in **Dynamo database**" | **DynamoDB** | Tên sản phẩm |
| "**and this the logical representation**" | **and this is the logical representation** | Thiếu động từ |
| "**And so this can be pretty huge for space sake** not everything is shown" | This can be pretty huge; **for space's sake**, not everything is shown | Thiếu dấu câu, sai sở hữu cách |
| "**we have stored that what is the language**" | we have stored **what the language is** | Câu hỏi gián tiếp |
| "**this Referrer column families**" | this Referrer **column family** | Sai số ít/nhiều |
| "**let's talk about this first rule first**" | let's talk about the **first row** first | Nghe nhầm "row" thành "rule" |
| "our hotel.com is **referring** our airlines.com" | hotel.com **refers to** airlines.com | Thiếu giới từ |
| "**So for what we're tracking over here is what all websites they have** back links" | What we're tracking here is **which websites have backlinks** to airlines.com | Văn nói Ấn Độ ("what all") |
| "**there will be link for this HTTP link**" | there will be **the HTTP link** for airlines.com | Lặp |
| "**Now, why are these columns present, because these columns are present, because**" | **Why are these columns present? Because** they are being used by other rows | Lặp |
| "So **this fan cell** is filled" | So **this cell** is filled | Nghe nhầm |
| "because trips.com **do not refer**" | trips.com **does not refer to** | Sai chủ-vị |
| "if we expand this with **1000s**" | with **thousands** | Cách viết |
| "So we will see **lot of** empty columns" | **a lot of** | Thiếu mạo từ |
| "**there is no way we can actually store this in this, in this kind of form**" | there is no way we can actually store it in this form | Lặp |
| "**So there's the logical representation**" | **That's** the logical representation | Nghe nhầm |
| "table column structure **really, that we have in our DBMS**" | the table-column structure **that we have in RDBMS** | Nghe nhầm "RDBMS" thành "our DBMS" (lặp lại nhiều lần) |
| "**then we will have timestamp. And this is one unique thing**" | then the timestamp. **This is one unique thing** | Câu bị ngắt sai |
| "**and I'll come to index key in a bit. What is index key? But this whole thing**" | (diễn giải): this whole thing, from row key to timestamp, is the index key | Nói vấp |
| "**So this table name, so the index key here becomes the row key**" | Here the index key **starts with** the row key | Nói nhầm |
| "**Then we have family, which is document it comes over here**" | Then we have the column family, **Document** | Văn nói |
| "we can also **call it as** primary key" | we can also **call it** the primary key | "call as" là văn nói Ấn Độ |
| "**concept wise, our DBMS** primary key" | **conceptually, the RDBMS** primary key | Nghe nhầm |
| "Big Table representation will be **pretty competitively**" | the representation will be **pretty compact** | Nghe nhầm |
| "**So it will be there will be a key, index key, just composite of row key column, family column, name and timestamp**" | There will be an index key, **a composite of row key, column family, column name and timestamp** | Ngắt sai vị trí dấu phẩy |
| "just like a **column key value pair** database" | just like a **key-value** database | Nói nhầm |
| "how it helps in making **a right, the right queries** fast" | how it helps in making **writes** fast | Nghe nhầm "writes" thành "right" |
| "**So there's com.hotel appears lower** in the order" | **com.hotel appears lower** in the order | Thừa |
| "Big Table maintains **three kind of index**" | Bigtable maintains a **tree-like (three-level) index** | Nghe nhầm / không rõ "tree" hay "three"; paper Bigtable dùng **phân cấp vị trí ba cấp** (xem Bổ sung) |
| "**to reach to** each row" | **to reach** each row | Thừa giới từ |
| "**and we have seen that and we have seen that** in Dynamo" | and we have seen that in Dynamo | Lặp |
| "**noSQL**" | **NoSQL** | Viết đúng |
| "**a new row with same pretty much same index key**" | a new row with **pretty much the same** index key | Lặp |
| "**There aren't many versions are maintained**" | **Many versions are maintained** | Nghe nhầm, làm **đảo nghĩa** |
| "the space that tables **occupying**" | the space that tables **occupy** | Sai dạng động từ |
