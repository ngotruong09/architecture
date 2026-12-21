# Các cách giảm Disk Latency

Bài trước ([12-disk-latency.md](12-disk-latency.md)) đã chỉ ra **3 nơi xảy ra disk I/O**: **Logging**, **Web content (static files)** và **Database**. Bài này bàn **cách giảm disk latency cho từng nơi**, cộng thêm **giải pháp ở mức phần cứng**.

---

# PHẦN 1: Logging

## Sequential I/O và Random I/O

```
Sequential I/O (tuần tự):           Random I/O (ngẫu nhiên):
┌──┬──┬──┬──┬──┬──┬──┬──┐           ┌──┬──┬──┬──┬──┬──┬──┬──┐
│1 │2 │3 │4 │5 │6 │  │  │           │  │2 │  │  │1 │  │3 │  │
└──┴──┴──┴──┴──┴──┴──┴──┘           └──┴──┴──┴──┴──┴──┴──┴──┘
 ghi lần lượt, nối tiếp nhau          ghi/đọc nhảy lung tung các vị trí
        ⚡ RẤT NHANH                           🐢 CHẬM
```

| | **Sequential I/O** | **Random I/O** |
|-|------------------|---------------|
| Cách truy cập | **Ghi/đọc lần lượt, nối tiếp** trên file | Ghi/đọc ở **các vị trí khác nhau** rải rác |
| Áp dụng cho | Cả **đọc** và **ghi** | Cả **đọc** và **ghi** |
| Tốc độ | ⚡ **Nhanh hơn rất, rất nhiều** | 🐢 Chậm |
| Ví dụ | **Ghi log** | **Lấy một bản ghi trong database** |

## Logging không chậm như ta tưởng

- Ghi log là **ghi tuần tự (sequential write)** vào file log.
- **Sequential write cực kỳ nhanh**.
- 👉 Logging **bản chất không chậm**, ít nhất là **không chậm như nhiều người nghĩ**.

## Cách 1: Gộp log, ghi một lần (Batch logging)

**Vấn đề:** CPU đang tính toán thì phải ghi log, rồi lại tính toán, rồi lại ghi log...

```
❌ Xen kẽ:   [Tính] → [Log] → [Tính] → [Log] → [Tính] → [Log] → [Tính] → [Log]
             ↑ context switch nhiều lần → rất kém hiệu quả

✅ Gộp lại:  [Tính] → [Tính] → [Tính] → [Tính] → [Log ×4 một lần]
             ↑ ít context switch hơn
```

- Xen kẽ **tính toán, ghi log, tính toán, ghi log...** gây **context switching nhiều lần**, và đó là cách ghi log **rất kém hiệu quả**.
- 👉 **Ghi được càng nhiều dữ liệu log trong một lần càng tốt**. Ví dụ: thay vì gọi **4 lệnh log riêng lẻ**, hãy **gộp thành 1 lệnh**. Việc này **giảm chi phí context switching**.

## Cách 2: Asynchronous Logging (ghi log bất đồng bộ)

### Cơ chế

```
Main thread (xử lý chính)              Logger thread (chuyên ghi log)
    │                                        │
    │ ── tính toán ──                        │
    │ ── cần log → đẩy data ──────────────▶  │ ── ghi xuống disk (có thể bị block)
    │ ── tính toán tiếp (KHÔNG rời CPU) ──   │
    │ ── cần log → đẩy data ──────────────▶  │ ── ghi xuống disk
    │ ── tính toán tiếp ──                   │
```

- **Main thread** đang tính toán mà cần ghi log, thì **chuyển dữ liệu cần log sang một thread khác**.
- **Logger thread** làm việc ghi log:
  - Nó **có thể bị block** trong lúc ghi,
  - và **được kích hoạt** khi có dữ liệu mới cần ghi.
  - Ta **không cần quan tâm** chuyện gì xảy ra với thread này.
- Điều ta quan tâm là **main thread**: nó đã **giao việc ghi log cho thread khác**.

### Lợi ích

- **Main thread không phải rời CPU** để ghi log.
- Nó **giữ CPU lâu nhất có thể**, nên **xử lý cực kỳ hiệu quả**.
- 👉 **Chỗ nào có thể, hãy ưu tiên asynchronous I/O hơn synchronous I/O.**

### ⚖️ Nhược điểm

- Chỉ có **một nhược điểm**: nếu **ứng dụng crash**, **không có gì đảm bảo** vài dòng log cuối cùng **đã được logger bất đồng bộ ghi xuống**.

### Khi nào dùng?

| Tình huống | Lựa chọn |
|-----------|---------|
| **Không có gì cực kỳ quan trọng** phải ghi log, **chấp nhận được** việc mất vài dòng log khi crash | ✅ **Asynchronous logging** |
| Có log **cực kỳ quan trọng**, không được mất | Synchronous logging |

---

# PHẦN 2: Web Content Files (Static Data)

## Vấn đề

- Web application nào cũng có **nhiều dữ liệu tĩnh (static data)**, chủ yếu được **lưu dưới dạng file** trên disk:
  - **Image**, **JavaScript**, **CSS**, **HTML**
- **Lấy file từ disk** là I/O, và có thể **cực kỳ chậm**.
- Các file này **có thể lớn** và **phải lấy rất thường xuyên**.

## Giải pháp: Web Content Caching bằng Reverse Proxy

### Ý tưởng cơ bản

- File nào **đã lấy một lần** thì **giữ trong memory**, **không lấy lại từ disk nữa**.
- 👉 **Web content caching cực kỳ quan trọng.**

### Tách trách nhiệm: Static và Dynamic

Thêm một thành phần đặc biệt là **Reverse Proxy** (sẽ bàn kỹ ở phần **Scalability**). Có thể coi nó là **một máy khác đứng ở giữa**.

```
TRƯỚC:
Browser ──▶ Web App  (phục vụ CẢ static lẫn dynamic)

SAU:
                         ┌──────────────── static (JS/CSS/img/HTML) ──▶ phục vụ từ
                         │                                              Memory (hoặc Disk)
Browser ──▶ Reverse Proxy ┤
                         │
                         └──────────────── dynamic ──▶ Web App ──▶ Service ──▶ DB
```

| Loại dữ liệu | Là gì | Ai phục vụ |
|-------------|------|-----------|
| **Dynamic data** | Dữ liệu **lấy từ service và database**, rồi **ghép thành trang** để hiển thị cho người dùng | **Web Application** |
| **Static data** | Các **phần tĩnh** của trang, thực chất là **file**: image, CSS, JavaScript... | **Reverse Proxy** |

- **Trước** khi có reverse proxy, **cả static lẫn dynamic** đều đi qua **web application**.
- **Sau** khi có reverse proxy:
  - **Static data** được **lưu trên reverse proxy**, thành phần **chuyên lưu và phục vụ** loại dữ liệu này.
  - **Dynamic request** được **chuyển tiếp đến web application** (reverse proxy **không tự xử lý** dynamic request).

### Reverse proxy phục vụ static file như thế nào?

1. File **đã có trong memory** thì **phục vụ thẳng từ memory**. Reverse proxy thường có **memory rất lớn**.
2. **Chưa có trong memory** thì **lấy từ disk**, rồi phục vụ.
3. 👉 Sau khi đọc vào memory, **phần lớn dữ liệu được phục vụ từ memory**, và việc phục vụ static data được **tối ưu**.

### Tối ưu bổ sung có sẵn trong Reverse Proxy

Vì reverse proxy **chuyên xử lý file**, nó có thêm các tối ưu:

| Kỹ thuật | Mô tả ngắn |
|---------|-----------|
| **Page Cache** | Các file **đã được đọc** thường **vẫn nằm trong RAM** (bộ nhớ vật lý) của hệ thống, **dù ta không chủ động cache**. Các reverse proxy **chuyên tận dụng page cache hiệu quả** |
| **Zero Copy** | Khi **copy file giữa disk và network**, có thể **bỏ qua user mode hoàn toàn** và làm **trong kernel mode**, nên **copy dữ liệu nhanh hơn** |

> 📌 **Không cần hiểu sâu** page cache và zero copy lúc này (có thể tự đọc thêm). Chỉ cần **biết rằng các reverse proxy có sẵn những tối ưu này**.

### Ví dụ công cụ

| Công cụ | Loại |
|--------|-----|
| **Varnish** | Cache |
| **Nginx** | Reverse proxy |

Chúng **chuyên về việc phục vụ web content**.

> 🔑 **Mọi static data nên được phục vụ bởi một reverse proxy chuyên dụng.**

---

# PHẦN 3: Database Disk Access

## Cách 1: Caching (không gửi request đến DB)

- Cách **hiển nhiên nhất**: **không gửi request đến DB**.
- Dữ liệu **chỉ đọc (read-only)** thì **cache trong memory của service**, hoặc ở **một cache bên ngoài database**.
- Khi cần thì **lấy từ cache**, **không phải vào database**.
- 👉 **Tránh được disk access** trên DB.

## Cách 2: Schema Optimization (tối ưu schema)

Đây là những cách **không hiển nhiên bằng**.

### (a) Denormalization (phi chuẩn hóa), dùng có điều kiện

> ⚠️ Như đã bàn ([11-memory-latency-approaches.md](11-memory-latency-approaches.md)), **thông thường nên giữ dữ liệu ở dạng normalized**.

**Khi nào mới denormalize?**
- Khi **load test** cho thấy **vấn đề thực sự là disk access**:
  - **Disk I/O diễn ra rất nhiều**,
  - còn **database memory không phải vấn đề lớn**.

**Vì sao denormalize giúp giảm disk I/O?**

```
Normalized:                          Denormalized:
Table A ──┐                          ┌───────────────────────┐
Table B ──┼── JOIN → nhiều I/O       │ 1 bảng, 1 dòng chứa   │ → 1 I/O
Table C ──┘   (disk phải quay        │ đủ dữ liệu cần lấy    │
              tới nhiều chỗ)         └───────────────────────┘
```

- Dữ liệu **nằm rải ở nhiều bảng** thì lấy ra **phải vào nhiều bảng**. Việc này cần **disk quay (disk rotation)** tới nhiều chỗ, tức **nhiều I/O riêng biệt**, và **tốn thời gian hơn nhiều** so với **một I/O duy nhất**.
- **Denormalize** thì **lấy được dữ liệu từ một dòng của một bảng**.

**⚖️ Cân nhắc:**

| Normalization | Denormalization |
|--------------|-----------------|
| ✅ **Tiết kiệm memory** trong DB | ✅ **Giảm disk I/O** (ít JOIN) |
| ✅ **Giảm lượng dữ liệu phải ghi** vào DB | ❌ Tốn memory và tăng dữ liệu ghi |
| 👉 **Mặc định nên dùng** | 👉 **Chỉ dùng khi load test cho thấy disk access là vấn đề** |

### (b) Indexes (chỉ mục)

- Index giúp **bỏ qua rất nhiều dữ liệu không cần duyệt** khi lấy dữ liệu.

```
❌ Không có index:  Full Table Scan, duyệt TOÀN BỘ bảng trên disk để tìm 1 dòng
                    [█][█][█][█][█][█][█][█][█][█] ... → rất nhiều I/O

✅ Có index:        Index → biết CHÍNH XÁC vị trí trên disk → đi thẳng tới bản ghi
                    [Index] ───────────────▶ [█]   → rất ít I/O
```

- **Trường hợp xấu nhất:** bảng **không có index** cho tiêu chí đang tìm, nên phải **quét toàn bộ bảng (full table scan)**.
- **Có index** trên **tiêu chí lọc (filter criteria)**:
  - DB **dùng index** để **biết chính xác vị trí trên disk** của bản ghi,
  - **đi thẳng tới bản ghi đó** mà **không phải duyệt cả bảng**,
  - nên **I/O giảm rất mạnh** so với full table scan.
- ⚠️ Full table scan là trường hợp xấu nhất, nhưng **vẫn có thể kém hiệu quả do đánh index sai (incorrect indexing)**.
- 👉 Phải **chú ý đến index** khi tối ưu schema.

### (c) Query Optimization (tối ưu câu truy vấn)

- Câu query phải được viết sao cho **lấy ít dữ liệu nhất có thể**.
- Khóa học **không đi sâu** vào cách tối ưu query.
- Nhưng cần nhớ: **tối ưu schema luôn đi đôi với tối ưu query**.

---

# PHẦN 4: Giải pháp phần cứng

Áp dụng khi **disk I/O cực kỳ quan trọng**:

### (a) SSD (Solid State Drive)

- **SSD nhanh hơn rất nhiều** so với ổ cứng thường.
- **Có thể hơi đắt**, nhưng **rất đáng tiền** vì cho **latency rất thấp**.
- 👉 **Chỗ nào có thể thì ưu tiên SSD.**

### (b) Ổ đĩa có IOPS cao

- **IOPS** = **Input/Output Operations Per Second**, tức **số thao tác I/O mỗi giây**.
- Nếu làm **nhiều random I/O, random seek**, thì **ưu tiên ổ đĩa có IOPS cao**. Có những loại ổ **chuyên cho IOPS cao**.

### (c) RAID

- **RAID** = **Redundant Array of Independent Disks**, tức **mảng đĩa dự phòng**.
- **Cơ chế:** dữ liệu được **nhân bản (replicate)** trên **nhiều đĩa**, và cũng có thể được **chia nhỏ (partition)**, hoặc **cả hai**:

| Thuật ngữ trong RAID (ổ cứng) | Tương đương trong Distributed Computing |
|------------------------------|----------------------------------------|
| **Striping** (chia dữ liệu ra nhiều đĩa) | **Partitioning** |
| **Mirroring** (nhân bản dữ liệu lên nhiều đĩa) | **Replication** |

- **Lợi ích:** cho phép **đọc dữ liệu song song**, nên **I/O nhanh hơn**.
- ⚠️ RAID **không trực tiếp giảm latency** của từng thao tác. Nhưng vì latency đó giờ được **song song hóa**, **tổng thời gian tiêu tốn giảm xuống**.

```
1 đĩa:      [Disk] ── đọc A, B, C, D tuần tự ──▶ 4 × t
RAID:       [Disk1] ── A ─┐
            [Disk2] ── B ─┤ song song ──▶ ~1 × t
            [Disk3] ── C ─┤
            [Disk4] ── D ─┘
```

---

## Bảng tổng hợp

| Nơi | Giải pháp | Ý chính |
|----|----------|---------|
| **Logging** | Sequential write | Bản chất đã nhanh |
| | **Gộp log** | Ít context switching |
| | **Async logging** | Main thread không rời CPU; ⚠️ có thể mất vài log cuối khi crash |
| **Web content** | **Reverse proxy** (Nginx, Varnish) | Tách static/dynamic; phục vụ static từ memory; có page cache, zero copy |
| **Database** | **Caching** | Không gửi request đến DB với dữ liệu read-only |
| | **Denormalization** | Chỉ khi load test cho thấy disk I/O là vấn đề |
| | **Indexes** | Tránh full table scan; cẩn thận đánh index sai |
| | **Query optimization** | Lấy ít dữ liệu nhất; đi đôi với tối ưu schema |
| **Phần cứng** | **SSD** | Nhanh hơn nhiều, đáng tiền |
| | **IOPS cao** | Cho nhiều random I/O |
| | **RAID** | Đọc song song, giảm tổng thời gian |

---

## Tóm tắt

```
Giảm Disk Latency
│
├── 1. Logging
│     ├── Sequential write → bản chất đã nhanh (khác random I/O)
│     ├── Gộp nhiều log thành một lần ghi → ít context switching
│     └── Async logging → giao cho logger thread, main thread giữ CPU
│           ⚠️ crash có thể mất vài log cuối
│
├── 2. Web content (static files)
│     └── Reverse Proxy (Nginx, Varnish)
│           ├── Tách static (proxy) / dynamic (web app)
│           ├── Phục vụ static từ memory
│           └── Có sẵn page cache, zero copy
│
├── 3. Database
│     ├── Caching → không đến DB
│     ├── Denormalization → CHỈ khi load test cho thấy disk I/O là vấn đề
│     ├── Indexes → tránh full table scan, tránh index sai
│     └── Query optimization → đi đôi với schema optimization
│
└── 4. Phần cứng
      ├── SSD → latency rất thấp
      ├── IOPS cao → cho random I/O
      └── RAID (striping + mirroring) → đọc song song
```

> 💡 **Ý chính:** **Logging** bản chất đã nhanh vì là ghi tuần tự, chỉ cần **gộp log** và **ghi bất đồng bộ**. **Static content** nên được phục vụ bởi **reverse proxy chuyên dụng** (Nginx, Varnish), thứ phục vụ từ memory. **Database** thì **cache** để tránh truy cập, tối ưu **index và query**, và chỉ **denormalize khi load test chứng minh disk I/O là vấn đề**. Ở mức **phần cứng** thì dùng **SSD**, ổ **IOPS cao**, và **RAID** để đọc song song. Đây chưa phải là tất cả, nhưng là **điểm khởi đầu tốt** để nghĩ về việc giảm disk latency.
