# Các con số Latency cần biết

Ta đã bàn về **CPU latency**, **memory latency**, **disk latency** và **network latency**. Bài này **định lượng chúng bằng con số cụ thể** để thấy **mức chênh lệch** giữa các loại.

> 📌 **Nguồn:** bảng *"Latency Numbers Every Programmer Should Know"*, số liệu **đo năm 2012**. Đến nay các con số **đã giảm đi**, nhưng chúng **vẫn cho ta cách so sánh tương đối rất tốt** giữa chi phí của các tài nguyên hệ thống.

---

## Đơn vị thời gian

| Đơn vị | Ký hiệu | Quy đổi |
|-------|--------|--------|
| Nano giây | **ns** | 1 ns |
| Micro giây | **µs** | 1 µs = 1.000 ns |
| Mili giây | **ms** | 1 ms = 1.000 µs = 1.000.000 ns |

---

## 1. CPU và Main Memory

| Thao tác | Latency | Ghi chú |
|---------|--------:|--------|
| **Tính toán trong CPU** (L1 → L2 cache) | **0,5 ns → 7 ns** | 👉 **Đây là vùng ta muốn ở lại** cho phần lớn các phép tính |
| **Lấy lock** (mutex lock/unlock) | *25 ns* | Nếu buộc phải lấy lock thì **phải chịu thêm chi phí** |
| **Truy cập Main Memory** | **100 ns** | Ví dụ khi **context switching** thì phải **ra main memory**, nên chi phí **lớn hơn nhiều** |

👉 Trong CPU, **trường hợp xấu nhất là 7 ns**, còn **main memory là khoảng 100 ns**, tức **chậm hơn khoảng 14 lần**.

---

## 2. Network

| Thao tác | Latency |
|---------|--------:|
| **Round trip trong cùng data center** (vd: giữa 2 service) | **500 µs** (= 0,5 ms) |
| **Gửi 1 gói TCP qua internet** (California → Hà Lan → California) | **150 ms** |

🔴 **Gọi qua internet đắt hơn gọi nội bộ data center khoảng 300 lần.**

> ⚠️ Đây chỉ là **so sánh tương đối**, **không phải chi phí tuyệt đối**, vì đây là chi phí của **chỉ một gói TCP**. Thực tế ta gửi dữ liệu **cỡ byte hoặc kilobyte**, nên **chi phí sẽ tăng tương ứng**.

---

## 3. Disk (ổ cứng thường, HDD)

| Thao tác | Latency | Giải thích |
|---------|--------:|-----------|
| **Disk seek** | **10 ms** | **Chưa đọc dữ liệu gì**, chỉ **đặt đầu đọc (hardware pointer)** vào đúng vị trí trên disk |
| **Đọc tuần tự 1 MB** từ disk | **20 ms** | = **1 disk seek** (10 ms) **+ đọc 1 MB** (~10 ms). Đọc tuần tự **cũng cần ít nhất 1 lần seek** |

### 💡 Bài học: đọc tuần tự hiệu quả hơn rất nhiều

```
Random read (5 lần seek):    [seek][seek][seek][seek][seek]   = 50 ms  → có thể chỉ được MỘT ÍT dữ liệu
Sequential read (1 lần seek): [seek][═══ đọc 1 MB liên tục ═══] = 20 ms  → được NHIỀU dữ liệu
```

- Nếu đọc **ngẫu nhiên** và phải **seek 5 lần**, thì **mất 50 ms**, mà **có thể chỉ lấy được rất ít dữ liệu**.
- Đọc **tuần tự** thì chỉ **1 lần seek** mà **đọc được lượng dữ liệu lớn**, chỉ **mất 20 ms**.

> 🔑 Khi truy cập disk, hãy **đọc theo lô (batch)** và **đọc tuần tự (sequential)**.

---

## 4. SSD

| Thao tác | HDD | **SSD** | So sánh |
|---------|----:|-------:|--------|
| **Đọc tuần tự 1 MB** | 20 ms | **1 ms** | SSD **nhanh hơn 20 lần** |
| **Đọc ngẫu nhiên** (4 KB) | ~10 ms (1 seek) | *150 µs* | **Random access trên SSD cũng rẻ hơn nhiều** so với HDD |

👉 Muốn **tối ưu thêm** disk access thì dùng **SSD**.

---

## 5. Main Memory: lựa chọn thay cho I/O

| Thao tác | Latency |
|---------|--------:|
| **Truy cập ngẫu nhiên main memory** | **100 ns** |
| **Đọc tuần tự 1 MB từ memory** | *250 µs* |

- Lấy dữ liệu **từ main memory** thì **tốt hơn rất, rất nhiều** so với làm I/O.
- Cả **random access** lẫn **sequential access** trên memory đều có **latency rất thấp**.

> 🔑 Dữ liệu **ít thay đổi** nhưng **được truy cập thường xuyên** thì **nên cache** và **đọc từ main memory**.

---

## 6. Compression và Network

| Thao tác | Latency |
|---------|--------:|
| **Nén 1 KB dữ liệu** | **3 µs** |
| **Gửi 1 KB qua mạng 1 Gbps** (mạng **cực nhanh**) | **10 µs** |
| **Gửi qua internet** | ~**150 ms** / gói (như trên) |

- **Chi phí nén không lớn**: chỉ **3 µs cho 1 KB**.
- Kể cả trên **mạng 1 Gbps cực nhanh**, gửi 1 KB **vẫn tốn 10 µs**, **hơn 3 lần** chi phí nén.
- Nếu **không nén**, chi phí mạng **sẽ cao hơn rất nhiều**.
- Hãy tưởng tượng gửi dữ liệu **qua internet** mà **bỏ lỡ cơ hội nén**: ta sẽ phải **chịu chi phí mạng rất cao**.

> 🔑 **Nén mọi dữ liệu phải truyền qua mạng.**

---

## Bảng tổng hợp (từ nhanh đến chậm)

| Thao tác | Latency | Quy ra ns | So với L1 cache |
|---------|--------:|---------:|---------------:|
| L1 cache reference | 0,5 ns | 0,5 | 1× |
| L2 cache reference | 7 ns | 7 | 14× |
| *Mutex lock/unlock* | *25 ns* | 25 | 50× |
| **Main memory reference** | **100 ns** | 100 | 200× |
| **Nén 1 KB** | **3 µs** | 3.000 | 6.000× |
| **Gửi 1 KB qua mạng 1 Gbps** | **10 µs** | 10.000 | 20.000× |
| *Đọc ngẫu nhiên 4 KB từ SSD* | *150 µs* | 150.000 | 300.000× |
| *Đọc tuần tự 1 MB từ memory* | *250 µs* | 250.000 | 500.000× |
| **Round trip trong data center** | **500 µs** | 500.000 | 1.000.000× |
| **Đọc tuần tự 1 MB từ SSD** | **1 ms** | 1.000.000 | 2.000.000× |
| **Disk seek** | **10 ms** | 10.000.000 | 20.000.000× |
| **Đọc tuần tự 1 MB từ disk** | **20 ms** | 20.000.000 | 40.000.000× |
| **Gói tin CA → Hà Lan → CA** | **150 ms** | 150.000.000 | 300.000.000× |

> *Các dòng in nghiêng là số liệu bổ sung từ bảng gốc 2012. Giảng viên có nhắc đến các thao tác này nhưng không đọc con số cụ thể.*

### Hình dung tỷ lệ: nếu L1 cache = 1 giây

| Thao tác | Thời gian "phóng to" |
|---------|---------------------|
| L1 cache | 1 giây |
| Main memory | ~3 phút |
| Nén 1 KB | ~1,7 giờ |
| Round trip data center | ~11,6 ngày |
| Disk seek | ~7,7 tháng |
| Gói tin internet CA ↔ Hà Lan | ~9,5 năm |

---

## Bài học rút ra

| # | Bài học | Dựa trên con số |
|---|--------|----------------|
| 1 | **Ở lại trong CPU** càng nhiều càng tốt; tránh lock và context switch | CPU 0,5–7 ns vs memory 100 ns |
| 2 | **Hạn chế gọi qua internet** | Internet đắt **gấp ~300 lần** so với nội bộ data center |
| 3 | **Đọc disk theo lô và tuần tự** | 5 seek = 50 ms vs đọc tuần tự 1 MB = 20 ms |
| 4 | **Dùng SSD** khi disk I/O quan trọng | SSD nhanh hơn HDD **20 lần** khi đọc tuần tự |
| 5 | **Cache dữ liệu ít đổi, đọc nhiều** vào memory | Memory 100 ns vs disk seek 10 ms |
| 6 | **Luôn nén dữ liệu truyền qua mạng** | Nén 1 KB = 3 µs < gửi 1 KB trên 1 Gbps = 10 µs |

---

## Tóm tắt

```
Latency Numbers (2012, dùng để so sánh tương đối)
│
├── CPU:        0,5 – 7 ns         ← vùng lý tưởng
├── Lock:       ~25 ns
├── Memory:     100 ns             ← context switch phải ra đây
├── Nén 1 KB:   3 µs
├── 1 KB/1Gbps: 10 µs
├── Data center round trip: 500 µs
├── SSD đọc 1 MB tuần tự:   1 ms   ← nhanh hơn HDD 20×
├── Disk seek:              10 ms
├── HDD đọc 1 MB tuần tự:   20 ms
└── Internet round trip:    150 ms ← đắt hơn data center ~300×
```

> 💡 **Ý chính:** Mỗi tầng chậm hơn tầng trước **hàng chục đến hàng nghìn lần**: **CPU (ns) → Memory (100 ns) → Network nội bộ (µs) → SSD (ms) → Disk (10–20 ms) → Internet (150 ms)**. Từ đó: **ở lại trong CPU**, **cache vào memory**, **đọc disk tuần tự và theo lô**, **dùng SSD**, **hạn chế gọi internet**, và **luôn nén dữ liệu trước khi gửi qua mạng**.
