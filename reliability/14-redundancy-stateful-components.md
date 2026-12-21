# Redundancy cho thành phần Stateful

---

## 1. Những thành phần stateful trong hệ thống

| Thành phần | Vì sao stateful |
|---|---|
| **Databases** | Lưu dữ liệu nghiệp vụ |
| **Message queue** | Lưu message |
| **Cache** | Lưu dữ liệu đệm |
| **Content server** | Lưu **nội dung tĩnh** (static content) |

### Thách thức

- Redundancy cho thành phần stateful phải **làm theo cách đặc biệt**, vì **có dữ liệu**.
- Phải **giữ dữ liệu đồng bộ (in sync) ở bản dự phòng**.
- 👉 **Dữ liệu không đồng bộ thì bản dự phòng vô dụng.**

---

## 2. Database

### Cách làm: Master–Slave replication (làm backup)

- Lấy ví dụ **Inventory database**:
  - **Primary** (master) instance.
  - **Secondary** (slave) instance, tức là **bản dự phòng**.
- Đây là **master–slave replication**, giống như ở module Scalability ([Scalability bài 11–12](../scalability/12-database-replication-configurations.md)).
- **Khác biệt**: ở Scalability, replica dùng làm **read replica** để scale. Ở đây, replica dùng làm **backup** để dự phòng, **không phải read replica**.
- **Mọi transaction trên primary** đều phải **được truyền (propagate) sang secondary**.

### Hai cách replication

#### a. Synchronous replication

- Transaction trên primary **cũng được thực hiện đồng bộ trên secondary**. **Xong cả hai** thì mới **báo client là đã commit**.
- ✅ **Hai DB luôn cùng trạng thái.** Mỗi transaction **hoặc được làm trên cả hai DB, hoặc không làm**, tức là **atomic**.
- ✅ Primary sập thì **chuyển ngay sang secondary**, vì secondary **cùng trạng thái**. **Switchover cực nhanh**, gần như **không mất thời gian**.
- 👉 Tương đương **active redundancy** (theo cách gọi của giảng viên).
- ❌ **Transaction chậm hơn.**

#### b. Asynchronous replication

- Transaction **không atomic** giữa hai DB, và **có độ trễ (lag)**.
- Secondary **luôn đi sau primary**, **liên tục đuổi theo (catch up)**, như **đuổi một mục tiêu đang di chuyển**.
- Tại bất kỳ thời điểm nào, secondary **chưa ngang bằng primary**: **còn vài transaction cuối chưa áp dụng**.
- ✅ **Transaction nhanh.**
- 👉 Tương đương **passive redundancy**.

**Khi primary sập (async):**

| Tình huống | Hệ quả |
|---|---|
| **Chỉ DB instance sập**, máy vẫn truy cập được (**log còn đọc được**) | Secondary **catch up từ log** các transaction cuối, rồi mới **được promote làm primary**. 👉 **Switchover chậm hơn** (có lag), nhưng **không mất dữ liệu** |
| **Cả máy sập** (không đọc được log) | Secondary **không thể catch up**, nên phải **promote mà không catch up**. 👉 **Mất một số dữ liệu** (các transaction cuối chưa kịp replicate) |

```
   SYNC:   Client ──write──► Primary ──sync──► Secondary ──OK──► Primary ──commit──► Client
           Primary sập ⇒ promote Secondary NGAY (cùng state) ⇒ không mất dữ liệu

   ASYNC:  Client ──write──► Primary ──commit──► Client
                               └──(lag)──► Secondary (luôn đi sau)
           Primary sập (máy còn) ⇒ catch up từ log ⇒ promote (chậm hơn)
           Primary sập (mất máy) ⇒ promote ngay ⇒ MẤT vài transaction cuối
```

### Chọn sync hay async? Tùy domain nghiệp vụ

| | **Synchronous** | **Asynchronous** |
|---|---|---|
| Loại redundancy | **Active** (switchover tức thì) | **Passive** (cần catch up) |
| Tốc độ ghi | ❌ Chậm hơn | ✅ Nhanh hơn |
| Mất dữ liệu khi primary sập | ✅ **Không** | ❌ **Có thể**, nếu mất cả máy |
| Khi nào chọn | Business **không chấp nhận mất dữ liệu** | Business **chấp nhận rủi ro mất một ít dữ liệu** để đổi lấy tốc độ ghi |

- Quyết định dựa trên **domain và business logic**: domain **có cho phép async và rủi ro mất dữ liệu** không?
- **Không cho phép** thì **lựa chọn tốt nhất là sync replication**: primary sập lúc nào thì **secondary cũng sẵn sàng tiếp quản**.

> 📝 Về thuật ngữ, sync replication thường được gọi là **hot standby**: secondary luôn đồng bộ, nhưng vẫn **chỉ có primary nhận ghi**. Giảng viên gọi là "active" theo nghĩa **switchover gần như tức thì**.

---

## 3. Message Queue

- Redundancy cũng qua **stateful replication**, **cơ chế giống hệt database**:
  - **Primary** và **secondary**.
  - Chọn **sync** (active redundancy) hoặc **async** (passive redundancy), với **cùng tính chất** như database.

---

## 4. Vì sao kiến trúc sư phải quan tâm?

- **Ta không phải tự làm gì đặc biệt**: replication **do vendor cung cấp** (database vendor, message queue vendor, content server vendor).
- **Team IT hoặc deployment** cũng có thể lo việc này.
- **Nhưng kiến trúc sư phải hiểu** **kiểu replication và redundancy nào** đang được dùng, vì nó **quyết định throughput của transaction**:
  - **Sync** thì **transaction chậm hơn**.
  - **Async** thì khi DB sập **có thể mất dữ liệu**.
- 👉 Không chỉ team IT, mà **kiến trúc sư và team phát triển** cũng phải **ý thức** điều này. Đây là **những phần then chốt** kiến trúc sư cần hiểu.

---

## 5. Content Server

- Replication **cũng do content server tự xử lý**, và ta **không phải làm gì**.
- **Điểm đáng chú ý**: **không lo write conflict**, vì **dữ liệu bất biến (immutable)**.
  - **Upload ảnh lên instance 1** thì ảnh **được replicate sang instance 2**.
  - **Thay đổi ở instance 2** thì **được replicate sang instance 1**.
  - Ảnh đã upload **không bao giờ bị sửa**. Muốn cập nhật thì **ghi đè (override) bằng ảnh mới**.
- 👉 **Không có khả năng write conflict**, nên **thiết lập replication rất đơn giản (trivial)**.

```
   Content Server #1 ◄═══ replicate 2 chiều ═══► Content Server #2
   (dữ liệu IMMUTABLE ⇒ không có write conflict ⇒ setup rất dễ)
```

---

## 6. Cache

### Các loại cache trong hệ thống

- **Object cache**: dữ liệu object.
- **Session cache**: dữ liệu session.
- **HTTP cache**: dữ liệu tĩnh, hoặc trang động ít thay đổi.

### Câu hỏi đầu tiên: có cần redundancy cho cache không?

- **Cache không phải nguồn dữ liệu chính.**
- Dữ liệu không có trong cache là **cache miss**, và ứng dụng **luôn lấy lại được từ database**.
  - Ví dụ Catalog service tìm dữ liệu sản phẩm trong cache, **không có thì quay về DB**.
- **Mất cache instance** thì **không mất dữ liệu vĩnh viễn**, vì dữ liệu **vẫn nằm trong DB** (persistent).

### Lý do vẫn có thể cần redundancy cho cache

- Cache sập thì **mọi request dồn xuống database**, và **hiệu năng database giảm** trong khoảng thời gian đó.
- 👉 Muốn **tránh điều đó** thì **cung cấp redundancy cho cache**.

### Chọn công nghệ cache theo nhu cầu redundancy

| Cache | Redundancy dữ liệu? | Mất dữ liệu thì sao |
|---|---|---|
| **Memcached** | ❌ **Không** | Phải lấy lại từ nguồn gốc (DB) |
| **Redis** | ✅ **Có** (replication) | Bản replica tiếp quản |

- Quyết định có cần redundancy cho cache hay không, rồi **chọn Memcached hoặc Redis** cho phù hợp.
- **Cùng quyết định đó** áp dụng cho **session cache** và **HTTP cache**.

### Cache ở load balancer / reverse proxy

- LB hoặc reverse proxy **có thể cấu hình** để cache dữ liệu qua **Memcached/Redis**, hoặc **trên đĩa cứng của chính nó**.
- **Cache trên đĩa cứng** thì **không có redundancy**, **trừ khi** đĩa đó là **network-attached storage (NAS)** có redundancy riêng.
- **Thông thường**: dùng **Memcached hoặc Redis đứng sau LB hoặc reverse proxy**, và **Redis cung cấp redundancy**.

---

## 7. Tổng hợp

| Thành phần stateful | Cách tạo redundancy | Lưu ý |
|---|---|---|
| **Database** | **Master–slave replication** (backup) | **Sync** = active, không mất dữ liệu, ghi chậm. **Async** = passive, ghi nhanh, có thể mất dữ liệu |
| **Message queue** | **Stateful replication**, giống DB | Sync hoặc async, giống DB |
| **Content server** | Replication do vendor lo | **Immutable** nên **không có write conflict**, rất dễ |
| **Cache** | **Tùy nhu cầu**: **Redis** (có replication) hoặc **Memcached** (không có) | Cache **không phải nguồn chính**. Cần redundancy **để bảo vệ DB khỏi bị dồn tải** khi cache sập |

> 💡 **Ý chính:**
> - Thành phần stateful (**DB, message queue, cache, content server**) cần redundancy **kèm đồng bộ dữ liệu**. Dữ liệu không đồng bộ thì bản dự phòng vô dụng.
> - **Database và message queue**: **master–slave replication**. **Sync** thì switchover tức thì và không mất dữ liệu, nhưng ghi chậm. **Async** thì ghi nhanh, nhưng switchover cần catch up và **mất dữ liệu nếu mất cả máy**. Chọn theo **domain**.
> - **Content server**: dữ liệu **immutable**, nên replication **đơn giản**, không có write conflict.
> - **Cache**: **không phải nguồn chính** nên mất cũng không mất dữ liệu, nhưng có thể làm **DB quá tải**. Cần redundancy thì dùng **Redis**, không cần thì **Memcached**.
> - Replication do **vendor** cung cấp, nhưng **kiến trúc sư phải hiểu** vì nó **ảnh hưởng throughput và rủi ro mất dữ liệu**.

---

### Ghi chú sửa lỗi transcript
- "message queue, **in** cache, also, we keep data" → "message queue, **and** cache…".
- "secondary database at any given instance is not **E2 or N2** primary instance" → "is not **equal to / on par with** the primary instance".
- "write speed in some **soft** transaction" → nghe không rõ, ý là "**tốc độ ghi** cho transaction".
- "redundancy created through asynchronous **application**" → "asynchronous **replication**".
- "Message queues, not message queues, caches": giảng viên tự sửa, ý là phần tiếp theo nói về **caches**.
- "**memcache**" → "**Memcached**".
