# Tổng kết module System Performance

> 🎉 **Chúc mừng!** Đã đi một chặng đường dài và **hoàn thành chủ đề Performance**. Giờ là lúc **ôn lại toàn bộ**.

---

## Bản đồ tổng quan

```
SYSTEM PERFORMANCE
│
├── 1. NHẬN DIỆN vấn đề hiệu năng ──── tìm nơi HÀNG ĐỢI REQUEST dồn ứ
│
├── 2. ĐO LƯỜNG ──── Latency, Throughput, Resource Saturation, Tail Latency
│
├── 3. CẢI THIỆN LATENCY (serial request, từng request một)
│     ├── Resource utilization: CPU, Network, Memory, Disk
│     └── Caching: dữ liệu đọc nhiều + ít sửa → lấy từ cache
│
├── 4. CẢI THIỆN THROUGHPUT (concurrent request, nhiều request cùng lúc)
│     ├── Giảm serialization → giảm lock contention
│     │     (lock splitting, lock striping, compare-and-swap)
│     ├── Optimistic (contention thấp) vs Pessimistic (contention cao)
│     └── Cẩn thận DEADLOCK
│
└── 5. RESOURCE SATURATION ──── tài nguyên bão hòa → thêm phần cứng
```

---

## 1. Vấn đề hiệu năng trông như thế nào?

> 🔑 **Nhận diện vấn đề hiệu năng** bằng cách **xem xét mọi thành phần** và **tìm xem hàng đợi request (request queue) đang dồn ứ ở đâu**. Đó là **nơi phát sinh vấn đề**.

- Có thể có **nhiều điểm** dồn ứ.
- 👉 **Bắt đầu từ điểm đau lớn nhất (biggest pain point).**

📖 Xem lại: [03-performance-problems.md](03-performance-problems.md)

---

## 2. Đo lường hiệu năng

Để đo hiệu năng của một hệ thống hay một thành phần, cần xem:

| Chỉ số | Ý nghĩa |
|-------|--------|
| **Latency** | Thời gian một request ở trong hệ thống |
| **Throughput** | Số request xử lý được trong một đơn vị thời gian |
| **Resource Saturation** | Mức sử dụng **CPU**, **disk**, **memory**, **network** |
| **Tail Latency** ⚠️ | **Nơi vấn đề thường ẩn nấp**. Khi **scale up hệ thống**, chúng **lộ ra**. 👉 Đây là **"vấn đề tương lai"** của hệ thống |

📖 Xem lại: [05-latency-and-throughput.md](05-latency-and-throughput.md), [06-performance-metrics.md](06-performance-metrics.md)

---

## 3. Xử lý Resource Saturation

- **Không bàn chi tiết** vì **dễ**: khi **xác định được tài nguyên đã bão hòa**, chỉ cần **cấp thêm phần cứng**.

📖 Xem lại: [21-contention-approaches.md](21-contention-approaches.md) (Vertical Scaling)

---

## 4. Cải thiện Latency (Serial Request)

### 4a. Cải thiện Resource Utilization

Latency được cải thiện bằng cách **dùng tài nguyên hiệu quả hơn**:

| Tài nguyên | Xem lại |
|-----------|--------|
| **Network** | [08](08-network-latency.md), [09](09-network-latency-approaches.md) |
| **Memory** | [10](10-memory-latency.md), [11](11-memory-latency-approaches.md) |
| **Disk** | [12](12-disk-latency.md), [13](13-disk-latency-approaches.md) |
| **CPU** | [14](14-cpu-latency.md), [15](15-cpu-latency-approaches.md) |
| **Latency numbers** | [16](16-latency-numbers.md) |

### 4b. Caching

> 🔑 Dữ liệu **đọc thường xuyên** và **hiếm khi sửa** thì **không nên lấy từ disk hay network**, mà **luôn lấy từ cache**. Điều này **cải thiện hiệu năng rất nhiều**.

📖 Xem lại: [28](28-caching-intro.md) → [33](33-caching-challenges.md)

### 4c. Cách làm: thử với serial request trước

- Việc cải thiện latency **làm với serial request**: chỉ cần **đưa một request vào hệ thống** và **xem nó hoạt động ra sao**.
- **Không cần test hay cải thiện** latency bằng **concurrent request**.

---

## 5. Cải thiện Throughput (Concurrent Request)

### Thứ tự đúng

```
① Cải thiện LATENCY của serial request   ──▶   ② MỚI chuyển sang concurrent request
   (một request một lúc)                          để cải thiện THROUGHPUT
```

- **Chỉ khi đã cải thiện latency của serial request** thì **mới hợp lý** để chuyển sang **concurrent request** và cải thiện **throughput**.
- Vì **latency đã được xử lý**, nên khi cải thiện throughput, **phần lớn sự chú ý** sẽ tập trung vào **tăng concurrency** của các request hoặc job đồng thời.

### Tăng concurrency bằng cách nào?

> 🔑 **Giảm tối đa việc tuần tự hóa (serialization)** request/job, để đảm bảo **concurrency tối đa**.

#### a) Giảm lock contention bằng cách giảm granularity của lock

| Kỹ thuật | Xem lại |
|---------|--------|
| **Lock Splitting** | [22](22-lock-contention-approaches.md) |
| **Lock Striping** | [22](22-lock-contention-approaches.md) |
| **Compare-and-Swap** | [25](25-compare-and-swap.md) |

#### b) Chọn đúng loại locking

| Mức contention | Chọn | Xem lại |
|---------------|-----|--------|
| **Thấp** | ✅ **Optimistic Locking** (ưu tiên) | [24](24-optimistic-locking.md) |
| **Cao** | ✅ **Pessimistic Locking** | [23](23-pessimistic-locking.md) |

#### c) ⚠️ Cẩn thận Deadlock khi dùng Pessimistic Locking

- **Pessimistic locking** **thường dẫn đến deadlock**.
- Nếu **thấy lỗi deadlock trong log**, đó là **những chỗ đang mất một lượng hiệu năng đáng kể**.

📖 Xem lại: [26-deadlocks.md](26-deadlocks.md)

---

## Toàn bộ các bài trong module

| # | Bài | Phần |
|---|-----|-----|
| 00 | [Tổng quan module](00-overview.md) | Giới thiệu |
| 01 | [Hệ thống mẫu](01-example-system.md) | Giới thiệu |
| 02 | [Performance là gì](02-what-is-performance.md) | Nền tảng |
| 03 | [Vấn đề hiệu năng](03-performance-problems.md) | Nền tảng |
| 04 | [Nguyên tắc: Efficiency, Concurrency, Capacity](04-performance-principles.md) | Nền tảng |
| 05 | [Latency và Throughput](05-latency-and-throughput.md) | Nền tảng |
| 06 | [Metrics và Tail Latency](06-performance-metrics.md) | Nền tảng |
| 07 | [Mở đầu Serial Request Latency](07-serial-request-latency-intro.md) | Latency |
| 08 | [Network Latency](08-network-latency.md) | Latency |
| 09 | [Giảm Network Latency](09-network-latency-approaches.md) | Latency |
| 10 | [Memory Latency](10-memory-latency.md) | Latency |
| 11 | [Giảm Memory Latency](11-memory-latency-approaches.md) | Latency |
| 12 | [Disk Latency](12-disk-latency.md) | Latency |
| 13 | [Giảm Disk Latency](13-disk-latency-approaches.md) | Latency |
| 14 | [CPU Latency](14-cpu-latency.md) | Latency |
| 15 | [Giảm CPU Latency](15-cpu-latency-approaches.md) | Latency |
| 16 | [Latency Numbers](16-latency-numbers.md) | Latency |
| 17 | [Mở đầu Concurrency](17-concurrency-intro.md) | Concurrency |
| 18 | [Định luật Amdahl](18-concurrency-amdahl-law.md) | Concurrency |
| 19 | [Universal Scalability Law](19-universal-scalability-law.md) | Concurrency |
| 20 | [Nguyên nhân Contention](20-contention-causes.md) | Concurrency |
| 21 | [Giảm Contention](21-contention-approaches.md) | Concurrency |
| 22 | [Giảm Lock Contention](22-lock-contention-approaches.md) | Concurrency |
| 23 | [Pessimistic Locking](23-pessimistic-locking.md) | Concurrency |
| 24 | [Optimistic Locking](24-optimistic-locking.md) | Concurrency |
| 25 | [Compare-and-Swap](25-compare-and-swap.md) | Concurrency |
| 26 | [Deadlocks](26-deadlocks.md) | Concurrency |
| 27 | [Coherence Delays](27-coherence-delays.md) | Concurrency |
| 28 | [Mở đầu Caching](28-caching-intro.md) | Caching |
| 29 | [Recap kiến trúc trước Caching](29-architecture-recap-before-caching.md) | Caching |
| 30 | [Kiến trúc Caching](30-caching-architecture.md) | Caching |
| 31 | [Static Data Caching (HTTP)](31-static-data-caching-http.md) | Caching |
| 32 | [Dynamic Data Caching](32-dynamic-data-caching.md) | Caching |
| 33 | [Thách thức của Caching](33-caching-challenges.md) | Caching |
| 34 | **Tổng kết** *(bài này)* | Tổng kết |

---

## Tóm tắt

```
RECAP: System Performance
│
├── 1. Nhận diện   → tìm nơi REQUEST QUEUE dồn ứ; bắt đầu từ điểm đau lớn nhất
│
├── 2. Đo lường    → Latency, Throughput, Saturation (CPU/Disk/Mem/Net)
│                    + TAIL LATENCY (vấn đề tương lai, lộ ra khi scale)
│
├── 3. Saturation  → dễ: thêm phần cứng
│
├── 4. Latency (SERIAL request, làm TRƯỚC)
│     ├── Resource utilization: CPU, Network, Memory, Disk
│     └── Caching: đọc nhiều + ít sửa → lấy từ cache, không từ disk/network
│
└── 5. Throughput (CONCURRENT request, làm SAU)
      ├── Giảm serialization → giảm lock granularity
      │     (lock splitting, lock striping, CAS)
      ├── Contention thấp → Optimistic | cao → Pessimistic
      └── ⚠️ Pessimistic dễ DEADLOCK → lỗi deadlock trong log = mất hiệu năng
```

> 💡 **Ý chính:** **Nhận diện** vấn đề hiệu năng bằng cách **tìm nơi hàng đợi request dồn ứ**, và bắt đầu từ điểm đau lớn nhất. **Đo** bằng **latency, throughput, resource saturation**, và đặc biệt là **tail latency**, nơi ẩn chứa các vấn đề sẽ lộ ra khi scale. **Cải thiện latency trước** với **từng request một**: dùng **CPU, network, memory, disk** hiệu quả, và **cache** dữ liệu đọc nhiều, ít sửa. **Sau đó mới cải thiện throughput** với **request đồng thời**: **giảm tuần tự hóa** bằng cách **làm mịn lock** (splitting, striping, CAS), **ưu tiên optimistic locking khi contention thấp**, dùng **pessimistic locking khi contention cao**, nhưng **cẩn thận deadlock**. **Tài nguyên bão hòa** thì chỉ cần **thêm phần cứng**.
>
> ➡️ **Chủ đề tiếp theo của khóa học: Scalability.**
