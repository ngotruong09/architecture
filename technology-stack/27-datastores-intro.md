# Bài 27: Lớp Datastore (Database): thách thức đặc thù

> Xong lớp **services** ([bài 17](17-services-layer-intro.md) đến [bài 26](26-messaging-on-cloud.md)), giờ đến lớp **datastore**, tức **database**, của [hệ thống tham chiếu](01-reference-system.md). Bài này nêu lớp này **khác các lớp lưu trữ khác** ở đâu, và **thách thức đặc thù** của nó.

---

## 1. Ba kiểu lưu trữ dữ liệu trong hệ thống

```
   ┌────────────────────────┬──────────────────────────────┬───────────────────────────┐
   │ STATIC DATA            │ DATASTORE / DATABASE ⭐       │ ANALYTICS (backend)       │
   │ (cloud storage, bài 15)│ (bài này)                    │                           │
   ├────────────────────────┼──────────────────────────────┼───────────────────────────┤
   │ chỉ LƯU FILE           │ ĐỌC + GHI (sửa) dữ liệu      │ chỉ XỬ LÝ dữ liệu         │
   │ cho static content     │ ĐỒNG THỜI, bởi MỌI user      │ ở dạng CUỐI CÙNG,         │
   │                        │ trên CÙNG dữ liệu            │ HIẾM KHI sửa              │
   └────────────────────────┴──────────────────────────────┴───────────────────────────┘
```

| Lớp lưu trữ | Làm gì với dữ liệu |
|---|---|
| **Static data** ([bài 15](15-cloud-storage-static-data.md)) | **Chỉ lưu một số file** cho **static content** |
| **Analytics layer** (backend) | Cũng **lưu trữ dữ liệu**, nhưng **không sửa dữ liệu**: dữ liệu đã ở **dạng cuối cùng**, ta **chỉ xử lý** nó. **Hiếm khi sửa** |
| **Datastore / database** ⭐ | **Không chỉ đọc**, mà **còn sửa** dữ liệu |

- Lớp datastore **cũng là lớp lưu trữ dữ liệu**, nhưng **khác** với yêu cầu lưu trữ **static data**, và **khác** với lưu trữ trong **analytics layer**.

---

## 2. Thách thức ①: ĐỌC và GHI cùng lúc, trên CÙNG dữ liệu

```
   User 1 ──đọc / ghi──┐
   User 2 ──đọc / ghi──┤
   User 3 ──đọc / ghi──┼──► CÙNG MỘT DỮ LIỆU   ◄── đọc và ghi diễn ra ĐỒNG THỜI
     ...               │
   User N ──đọc / ghi──┘
```

- **Mọi user** kết nối vào hệ thống đều **đọc cùng dữ liệu** và **sửa cùng dữ liệu**.
- **Cả hai thao tác** này **diễn ra đồng thời**.
- → **Thách thức lớn**: phải thiết kế lớp này cho **cả tải đọc lẫn tải ghi cùng lúc**.

> Xem thêm: [nguyên nhân contention](../system-performance/20-contention-causes.md), [pessimistic locking](../system-performance/23-pessimistic-locking.md), [optimistic locking](../system-performance/24-optimistic-locking.md).

---

## 3. Thách thức ②: lưu trữ trên ĐĨA → latency cao

- Dữ liệu được **lưu trên đĩa**.
- Muốn **đọc và ghi** dữ liệu thì phải **thao tác trên đĩa**, và việc đó **có thể có latency cao**, vì ta **truy cập dữ liệu trên đĩa**.
- → Đây là **thách thức lớn nhất**.

> Xem thêm: [disk latency](../system-performance/12-disk-latency.md), [các cách giảm disk latency](../system-performance/13-disk-latency-approaches.md).

---

## 4. Tải ÍT nhưng vẫn là gánh nặng LỚN

```
        tải (request load)
          ▲
   WEB    │████████████████████████
 SERVICES │██████████████
DATABASES │██████          ◄── tải ÍT NHẤT ...
          └──────────────────────────►
                           ... nhưng MỖI thao tác đều chậm (truy cập ĐĨA)
                           ⇒ chừng đó tải ĐÃ ĐỦ LỚN
```

| Lớp | Lượng tải | Vì sao vẫn là thách thức |
|---|---|---|
| **Front-end** | **Cao nhất** | (xem [bài 02](02-web-applications-challenges.md)) |
| **Services** | Thấp hơn front-end | |
| **Databases** | **Thấp hơn nhiều** | Thao tác **truy cập đĩa** có **latency cao** → **bản thân lượng tải đó đã đủ lớn** |

- Tải trên database **không cao bằng** front-end, **thậm chí** thấp hơn **cả lớp services**.
- Nhưng với database, **chừng đó tải đã đủ lớn**, vì các thao tác **truy cập lưu trữ trên đĩa** có **latency cao**.

> Nhắc lại [bài 02](02-web-applications-challenges.md): database nhận **tải ít nhất** nhưng **thách thức hơn nhiều**, vì **rất khó scale out** và phải **quản lý state**.

---

## 5. Tiếp theo

> Các bài sau sẽ xem **một số datastore** giúp **lớp datastore scale tốt hơn**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **OLTP và OLAP:** sự khác nhau giữa lớp datastore và lớp analytics trong bài giảng chính là phân biệt kinh điển sau:
>
> | | **OLTP** (Online Transaction Processing) | **OLAP** (Online Analytical Processing) |
> |---|---|---|
> | **Lớp** | Datastore / database (bài này) | Analytics |
> | **Thao tác** | **Nhiều giao dịch nhỏ**, đọc + **ghi** liên tục | **Truy vấn lớn**, quét nhiều dữ liệu, **chủ yếu đọc** |
> | **Dữ liệu** | Trạng thái **hiện tại**, thay đổi liên tục | **Lịch sử**, ít thay đổi (append) |
> | **Lưu trữ** | Thường **row-oriented** | Thường **column-oriented** |
> | **Ví dụ** | PostgreSQL, MySQL, Oracle, SQL Server, MongoDB, Cassandra | Snowflake, BigQuery, Redshift, ClickHouse |
>
> **Đọc–ghi đồng thời được xử lý thế nào?** Database dùng **concurrency control**: **lock**, **MVCC** (Multi-Version Concurrency Control, dùng trong PostgreSQL, Oracle, MySQL InnoDB: người đọc không chặn người ghi), và **mức cô lập (isolation level)** (Read Committed, Repeatable Read, Serializable).
>
> **Database giảm disk latency thế nào?**
> - **Buffer pool / page cache**: giữ trang dữ liệu nóng trong RAM.
> - **Index** (B-tree, LSM-tree): tránh quét toàn bảng.
> - **Write-Ahead Log (WAL)**: ghi tuần tự, rẻ hơn ghi ngẫu nhiên.
> - **SSD / NVMe**: latency ~**16–150 µs**, so với **~2–10 ms** của HDD.
>
> **Các hướng scale lớp datastore** (đã gặp ở module scalability):
>
> | Hướng | Giúp gì |
> |---|---|
> | **Read replica** ([database replication](../scalability/11-database-replication.md)) | Scale **đọc** |
> | **Partitioning / sharding** ([database partitioning](../scalability/19-database-partitioning.md)) | Scale **ghi** và dung lượng |
> | **Caching** (Redis, [bài 21](21-redis-cache.md)) | Giảm tải **đọc** xuống DB |
> | **NoSQL** ([NoSQL và Kafka](../scalability/41-nosql-kafka-extreme-scalability.md)) | Đánh đổi một phần tính nhất quán / quan hệ để **scale ngang** dễ hơn |
> | **CQRS** | Tách **mô hình ghi** và **mô hình đọc** |
>
> Khi chọn sản phẩm database cần xét thêm **CAP / PACELC**: khi có phân vùng mạng, chọn **nhất quán** hay **sẵn sàng**; khi không có, chọn **latency** hay **nhất quán**.

---

## 💡 Ý chính

> - **Lớp datastore / database** cũng là lớp lưu trữ, nhưng **khác** với **static data** (chỉ lưu file) và **analytics** (dữ liệu ở **dạng cuối cùng**, chỉ **xử lý**, **hiếm khi sửa**). Ở database, ta **vừa đọc vừa sửa** dữ liệu.
> - **Thách thức ①**: **mọi user** **đọc và sửa cùng dữ liệu**, **đồng thời** → phải thiết kế cho **cả tải đọc lẫn tải ghi cùng lúc**.
> - **Thách thức ② (lớn nhất)**: lưu trên **đĩa** → đọc/ghi phải **thao tác đĩa** → **latency cao**.
> - Tải trên database **thấp hơn nhiều** so với front-end và services, nhưng **vẫn đủ lớn**, vì mỗi thao tác **truy cập đĩa** có **latency cao**.
> - Tiếp theo: các **datastore** giúp lớp này **scale tốt hơn**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**Here**, we were just storing some files for static content" | **There**, we were just storing some files… | Đang nói về lớp static data trước đó (lời chỉ vào hình) |
| "if you look at analytics layer of the backend, **then here** also we do data storage" | if you look at **the** analytics layer of the backend, **there** we also do data storage | Thiếu mạo từ; lời chỉ vào hình |
| "it's in the **final ship**" | it's in its **final shape** | Nghe nhầm |
| "**they read the same data and they modify the same data and both of these operations, they go on** simultaneously" | they read and modify the same data, and both operations go on simultaneously | Lặp đại từ |
| "the storage is done on **disc**" / "**disc** operations" / "accessing data on the **disc**" | **disk** | Chính tả |
| "the load is **much lesser** on databases" | the load is **much less** on databases | "lesser" dùng sai |
| "**that load it itself big enough**" | **that load itself is big enough** | Nói vấp, thiếu động từ |
