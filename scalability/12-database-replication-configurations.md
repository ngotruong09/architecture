# Các cấu hình Database Replication: Master–Slave và Master–Master

Có **hai cách (hai cấu hình)** để làm database replication:

| Cấu hình | Tên gọi khác |
|---|---|
| **Master–Slave** | **Primary–Secondary** |
| **Master–Master** | **No-master** hoặc **Peer-to-peer** |

---

# PHẦN A. MASTER–SLAVE (PRIMARY–SECONDARY)

## 1. Cách hoạt động

- **Một instance** được chỉ định làm **master (primary)**.
- **Instance còn lại** được chỉ định làm **slave (secondary)**.
- **Client**:
  - Gửi **cả đọc lẫn ghi** tới **master**.
  - **Chỉ gửi đọc** tới **slave**.
- Hai database đồng bộ bằng **replication một chiều (unidirectional)**: **mọi thay đổi trên master** được **truyền sang slave sau một khoảng thời gian**.

```
              Read + Write                 Read only
   Client ───────────────► MASTER   Client ─────────► SLAVE
                             │                          ▲
                             └──── replication 1 chiều ─┘
```

## 2. Hai cách replication: Asynchronous và Synchronous

### a. Asynchronous (bất đồng bộ)

1. Client **ghi** vào master.
2. Transaction thành công trên master thì **được xác nhận (acknowledge) ngay** cho client.
3. **Sau đó**, các thay đổi của transaction được **truyền bất đồng bộ** sang slave.

👉 **Có độ trễ (lag)** giữa master và slave.

```
 Client ──write──► Master ──ACK──► Client
                     │
                     └──(sau đó, async)──► Slave
```

### b. Synchronous (đồng bộ)

1. Client **ghi** vào master.
2. Thay đổi **được truyền ngay** sang secondary.
3. **Chỉ khi secondary báo OK** (đã thực hiện xong thay đổi) thì transaction mới **được xác nhận là đã commit** cho client.

👉 Khi transaction hoàn tất, **cả hai database đã đồng bộ**.

```
 Client ──write──► Master ──replicate──► Slave
                     ◄──────── OK ───────┘
 Client ◄──ACK──── Master
```

---

## 3. Đặc điểm chung của Master–Slave

Lý do phổ biến để dùng master–slave là **high read scalability** và **high read availability**.

### High read scalability (scale tải đọc)

- Có thể có **nhiều read replica**.
- Nếu **tải đọc cao**, client có thể **đọc từ bất kỳ read replica nào**:
  - **Giảm tải cho master**, để master **chỉ dùng cho ghi**.
  - Tải đọc được phục vụ bởi **nhiều máy**, nên **tải trên mỗi DB instance giảm**.

### High read availability (sẵn sàng cao cho việc đọc)

- **Một read replica sập** thì **vẫn còn các read replica khác** phục vụ đọc.
- Thậm chí **master sập** thì **request đọc vẫn gửi được tới read replica**.
- Chi tiết về availability sẽ học ở phần **Reliability**. Từ góc độ scalability, như vậy là đủ.

> Phần **write conflict** (xung đột ghi) sẽ bàn sau khi học master–master.

---

## 4. So sánh Asynchronous và Synchronous

### a. Latency khi ghi

| | Asynchronous | Synchronous |
|---|---|---|
| Transaction liên quan | **Chỉ master** | **Cả master và secondary** |
| ACK trả về khi | Xong trên master | Xong trên **cả hai** |
| **Write latency** | ✅ **Thấp hơn nhiều** | ❌ Cao hơn |

### b. Consistency (tính nhất quán dữ liệu)

| | Asynchronous | Synchronous |
|---|---|---|
| Độ trễ giữa 2 DB | **Có lag** | Không có |
| Đọc từ secondary | **Có thể đọc dữ liệu cũ (stale data)**, vì dữ liệu đã đổi trên primary nhưng chưa truyền sang | **Luôn đọc được dữ liệu mới nhất** |
| Mức nhất quán | **Eventually consistent**: nhất quán sau một khoảng trễ | **Luôn nhất quán (always consistent)** |

👉 **Đảm bảo nhất quán của synchronous tốt hơn rất nhiều** so với asynchronous.

### c. Availability và mất dữ liệu

**Asynchronous: nguy cơ mất dữ liệu**
- Nếu **master chết** và **không khôi phục được**, phải **promote secondary lên làm primary**.
- Nhưng **những thay đổi chưa kịp truyền sang slave sẽ mất vĩnh viễn**.
- 👉 Dùng async replication làm **backup** thì **master sập có thể mất dữ liệu**.

**Synchronous: không mất dữ liệu, nhưng write availability thấp**
- **Không mất dữ liệu.**
- Nhưng nếu **secondary sập**:
  - Transaction chỉ được coi là hoàn tất **khi đã xong trên cả secondary**.
  - Secondary sập thì **không hoàn tất được transaction ghi**, **dù master vẫn sống**.
- 👉 Với synchronous, **DB nào sập (master hay secondary) thì việc ghi cũng không thực hiện được**.

**Asynchronous: write availability tốt hơn**
- Việc ghi **chỉ ngừng khi master sập**.
- **Secondary sập** thì **master vẫn ghi bình thường**. Khi secondary **hoạt động lại**, nó **đuổi kịp (catch up)** các thay đổi đã xảy ra lúc nó vắng mặt.

### Bảng tổng hợp

| Tiêu chí | **Asynchronous** | **Synchronous** |
|---|---|---|
| Write latency | ✅ Thấp | ❌ Cao hơn |
| Consistency | ❌ Eventually consistent (có thể đọc stale) | ✅ Luôn nhất quán |
| Mất dữ liệu khi master chết | ❌ **Có thể mất** | ✅ **Không mất** |
| Write availability | ✅ Chỉ mất khi **master** sập | ❌ Mất khi **bất kỳ DB nào** sập |

---

## 5. Khi nào dùng loại nào?

| Loại | Dùng cho | Lý do |
|---|---|---|
| **Asynchronous** | **Read replica** | Cần **hiệu năng đọc cao**, **đọc latency thấp**, **ghi latency thấp** |
| **Synchronous** | **Backup replica** (không dùng làm read replica) | **High availability** và **không mất dữ liệu** |

### Cấu hình điển hình

- **4–5 read replica** dùng **async replication**, ở những nơi cần **scale rất cao**.
- **1 backup replica** dùng **sync replication**, phòng khi master sập.
  - **Master và backup luôn đồng bộ.**
  - Việc này **làm tăng write latency một chút**, nhưng **tăng availability cho việc ghi**: master sập thì **promote backup lên làm primary** mà **không mất dữ liệu**.

```
                        ┌──────────┐   sync    ┌──────────┐
       Read + Write ──► │  MASTER  │ ◄───────► │  BACKUP  │  (không mất dữ liệu,
                        └────┬─────┘           └──────────┘   promote khi master sập)
                   async     │     async
          ┌──────────┬───────┴──┬──────────┐
          ▼          ▼          ▼          ▼
       Replica1  Replica2   Replica3   Replica4/5   ← phục vụ đọc
```

---

# PHẦN B. MASTER–MASTER (NO-MASTER / PEER-TO-PEER)

## 1. Cách hoạt động

- **Không có khái niệm master**, hoặc có thể coi **cả hai DB đều là master**.
- Hai instance **thuộc cùng một cluster**.
- Client **đọc và ghi được trên bất kỳ instance nào**.
- **Replication hai chiều (bidirectional)**: thay đổi trên DB này được truyền sang DB kia, và ngược lại.
- **Kiểu phổ biến nhất** là **asynchronous**.

```
   Client ◄─R/W─► Instance 1 ◄══ replication 2 chiều (async) ══► Instance 2 ◄─R/W─► Client
```

> Master–master **không phổ biến lắm**, nhưng **có use case riêng**, nên vẫn cần học.

## 2. Vấn đề lớn: Write Conflict (xung đột ghi)

- Nếu **sửa cùng một record** trên **instance 1 và instance 2** vào **gần cùng một thời điểm**,
- thì khi **đối chiếu (reconcile) dữ liệu** giữa hai DB sẽ **xảy ra write conflict**.

### So sánh với master–slave

- Master–slave có **duy nhất một nguồn sự thật (single source of truth)**, vì **chỉ ghi vào master**. Slave chỉ cần **có đúng dữ liệu như master**.
- 👉 **Master–slave không bao giờ có write conflict.** Đó là lý do nó **cực kỳ phổ biến**: **đơn giản** và **không gây xung đột ghi**.

### Giải quyết write conflict rất khó

- Có thể viết **business rule** và các cơ chế khác để giải quyết xung đột.
- Nhưng việc này **không dễ**, và **luôn có khả năng sai sót**.

## 3. Use case của Master–Master: database toàn cầu (global database)

- Khi cần **ghi độc lập vào các database** đặt ở **các vùng địa lý khác nhau**.
- **Ví dụ**: instance 1 ở **North America**, instance 2 ở **Asia-Pacific (APAC)**.
  - User APAC **ghi vào instance 2** (gần họ).
  - User North America **ghi vào instance 1**.
  - Hai bên **ghi đồng thời** được.
- Nếu **đã có cách giải quyết write conflict**, cấu hình này cho **ghi latency thấp** ở cả hai vùng, vì user **không phải ghi vào DB ở xa**.

### So với master–slave trong tình huống này

- Nếu dùng master–slave với **master ở North America**:
  - User North America được **đọc và ghi latency tốt**.
  - User APAC phải **ghi qua mạng xuyên lục địa** vào DB ở North America, nên **write latency rất tệ**.

```
  North America                                      Asia-Pacific
  ┌──────────────┐   bidirectional async   ┌──────────────┐
  │ Instance 1   │ ◄─────────────────────► │ Instance 2   │
  └──────▲───────┘                         └──────▲───────┘
         │ R/W (latency thấp)                     │ R/W (latency thấp)
     Users NA                                  Users APAC
```

### Availability rất cao

- **DB nào sập cũng được**: vẫn **tiếp tục đọc và ghi trên DB còn lại**.

## 4. Thách thức cần chấp nhận

Master–master thường được chọn khi:
- Phục vụ **user toàn cầu** và **giao dịch toàn cầu**.
- Muốn các vùng **hoạt động độc lập**.
- Cần **ghi latency thấp** và **high availability**.

**Nhưng phải chấp nhận** hai thách thức:

1. **Write conflict**:
   - Phải **xác định mọi trường hợp** có thể xảy ra xung đột.
   - Phải **viết business rule** để giải quyết từng trường hợp.
2. **Thứ tự transaction (transaction ordering)**:
   - Transaction xảy ra **đồng thời trên hai DB**.
   - Giữa các DB **luôn có clock skew** (lệch đồng hồ), và **không thể loại bỏ hoàn toàn**.
   - Khi reconcile transaction từ instance 1 và 2, **có thể bị sai thứ tự**.

> Không phải là **không vượt qua được**, nhưng **phải thừa nhận các thách thức này tồn tại**. Nếu chúng **không ảnh hưởng tới use case** và ta **quản lý được các giới hạn**, thì có thể dùng master–master để có **high read scalability** và **high read–write availability**.

---

# TỔNG KẾT

| Tiêu chí | Master–Slave (Async) | Master–Slave (Sync) | Master–Master |
|---|---|---|---|
| **Ghi ở đâu** | Chỉ master | Chỉ master | **Mọi instance** |
| **Replication** | 1 chiều, async | 1 chiều, sync | **2 chiều**, thường async |
| **Write latency** | Thấp | Cao hơn | **Thấp** (ghi ở DB gần nhất) |
| **Consistency** | Eventually consistent | Luôn nhất quán | Eventually consistent |
| **Write conflict** | ❌ Không có | ❌ Không có | ⚠️ **Có**, cần business rule |
| **Mất dữ liệu khi node chết** | Có thể | Không | Có thể (async) |
| **Write availability** | Mất khi master sập | Mất khi **bất kỳ** DB nào sập | **Rất cao** |
| **Dùng cho** | **Read replica** | **Backup** | **Global DB**, ghi độc lập theo vùng |

> 💡 **Ý chính:**
> - **Master–slave** phổ biến nhất vì **đơn giản** và **không có write conflict**: dùng **async cho read replica** (nhanh) và **sync cho backup** (không mất dữ liệu).
> - **Master–master** dùng cho **hệ thống toàn cầu** cần **ghi latency thấp ở mọi vùng** và **availability rất cao**, nhưng phải xử lý **write conflict** và **thứ tự transaction do clock skew**.

---

### Ghi chú sửa lỗi transcript
- "This will **bring down the latency** a bit" (khi thêm backup sync) → về mặt kỹ thuật, sync replication **làm tăng write latency** một chút. Giảng viên nói nhầm, và ý đúng là "đổi một chút latency để lấy availability".
- "will result in **two** low-latency writes" → "will result in low-latency writes" ("two" là lỗi nhận dạng giọng nói).
- "high-read **write** availability" → "high **read–write** availability".
