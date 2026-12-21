# Universal Scalability Law: Queuing và Coherence

## Nhắc lại: Định luật Amdahl và Queuing

Bài trước ([18-concurrency-amdahl-law.md](18-concurrency-amdahl-law.md)) cho thấy **serial portion** trong code **giới hạn throughput** của hệ thống.

### Serial portion dẫn đến Queuing như thế nào?

```
                     ┌─────────────────────────┐
Thread 1 ──(lock) ──▶│  SYNCHRONIZED PORTION   │──▶
Thread 2 ── chờ ──┐  │  (chỉ 1 thread mỗi lúc) │
Thread 3 ── chờ ──┤  └─────────────────────────┘
Thread 4 ── chờ ──┘
          ▲
       QUEUING (xếp hàng chờ lock)
```

- Code có **đoạn synchronized (serialized portion)**.
- **Mỗi thread phải lấy lock** thì **mới vào được** đoạn đó.
- **Các thread khác chưa có lock** thì **phải chờ**.
- 👉 Các request **xếp hàng (queuing)**, và điều này **giới hạn throughput thực sự** của hệ thống.

---

## 2 nguyên nhân giới hạn Concurrency

| # | Nguyên nhân | Liên quan đến | Định luật mô tả |
|---|------------|--------------|----------------|
| 1 | **Queuing** (xếp hàng) | **Thực thi tuần tự** trong code (lock, synchronized) | **Amdahl's Law** *(chỉ xét queuing)* |
| 2 | **Coherence** (tính nhất quán) | **Cache biến** và **đồng bộ biến giữa cache của nhiều processor** | **Universal Scalability Law** *(xét **cả queuing lẫn coherence**)* |

---

## Coherence là gì?

### Bối cảnh: kiến trúc bộ nhớ đa processor

```
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  Processor 1 │   │  Processor 2 │   │  Processor 3 │
│   Thread 1   │   │   Thread 2   │   │   Thread 3   │
│ ┌──────────┐ │   │ ┌──────────┐ │   │ ┌──────────┐ │
│ │ L1/L2    │ │   │ │ L1/L2    │ │   │ │ L1/L2    │ │  ◀── RIÊNG cho từng processor
│ │ cache    │ │   │ │ cache    │ │   │ │ cache    │ │      (không dùng chung)
│ │  x = 5   │ │   │ │  x = 5   │ │   │ │  x = 5   │ │
│ └──────────┘ │   │ └──────────┘ │   │ └──────────┘ │
└──────┬───────┘   └──────┬───────┘   └──────┬───────┘
       └──────────────────┼──────────────────┘
                 ┌────────▼─────────┐
                 │   MAIN MEMORY    │  ◀── DÙNG CHUNG
                 └──────────────────┘
```

- Ứng dụng **multi-threaded**, có **nhiều thread chạy trên nhiều processor** (ví dụ 3 thread trên 3 processor).
- Các thread **dùng chung main memory**.
- Nhưng **bộ nhớ thanh ghi / cache của processor** (**L1, L2 cache**) **là riêng của từng processor**, **không dùng chung**.

### Biến thường và biến volatile (ví dụ Java)

| | **Biến thường** | **Biến `volatile`** (Java) |
|-|----------------|---------------------------|
| Bản sao | **Mỗi processor có bản sao riêng** của biến | Bản sao **phải luôn nhất quán** trên mọi processor |
| Sửa đổi | **Sửa độc lập** được, nên **các thread có thể thấy giá trị khác nhau** cho cùng một biến *(cần lưu ý, nhưng điều này có thể xảy ra)* | Sửa ở **một thread** thì **bắt buộc refresh** biến đó trong **cache của các processor khác** |
| Chi phí | Thấp | 🔴 **Tốn chi phí hiệu năng** |

- Khi muốn biến **luôn có giá trị hiện tại thống nhất giữa mọi thread**, ta **khai báo nó là `volatile`**.
- Khi đó, nếu biến bị **sửa ở một processor**, thì **cache của các processor khác cũng phải được làm mới (refresh)**.

```
Thread 1 (P1) sửa: x = 10
        │
        ├──▶ P2 cache: x = 5  ──refresh──▶ x = 10
        └──▶ P3 cache: x = 5  ──refresh──▶ x = 10
                     ▲
            CHI PHÍ COHERENCE
```

> 🔑 **Coherence** là việc **giữ giá trị của biến dùng chung nhất quán giữa cache của nhiều processor**, và việc này **tốn chi phí hiệu năng**.

*(Coherence sẽ được bàn chi tiết hơn ở bài sau.)*

### Khi nào chi phí coherence cao?

Khi ứng dụng có **nhiều biến dùng chung (shared variables)** và **sửa chúng thường xuyên**.

---

## Ảnh hưởng của Coherence lên throughput

### Queuing và Coherence: khác biệt then chốt

```
Throughput
   │
   │                    ___________________  ← QUEUING: nằm ngang, KHÔNG BAO GIỜ đi xuống
   │               __──
   │           _──      ___
   │        _─      _──    ──__
   │      _─      _─           ──__          ← COHERENCE: lên tới đỉnh rồi ĐI XUỐNG
   │    _─      _─                 ──__
   │   ╱      _─                       ──
   │  ╱     _─
   │ ╱    _─
   │╱   _─
   └───────────────────────────────────────▶ Số thread / processor / user
```

| Hiệu ứng | Đồ thị throughput khi tăng thread/processor/user |
|---------|-----------------------------------------------|
| **Queuing** | **Chững lại**, rồi **nằm ngang hoàn toàn**. Nhưng **không bao giờ đi xuống** |
| **Coherence** | **Có thể kéo throughput đi XUỐNG**. 🔴 **Rất có hại** cho ứng dụng |

- Với ứng dụng có **chi phí coherence cao**: khi **tăng số thread, processor hoặc user** để **tăng throughput**, throughput **không tăng**, mà **bắt đầu giảm**.

### 🚨 Dấu hiệu nhận biết Coherence

> Nếu ứng dụng **multi-threaded**, và khi **tăng mức xử lý song song** (tăng user, processor, **multi-threading**) mà **đồ thị throughput đi xuống**, thì đó là **dấu hiệu coherence đang gây ảnh hưởng**.

| Quan sát | Nguyên nhân |
|---------|-----------|
| Đồ thị **nằm ngang** | **Queuing** |
| Đồ thị **đi xuống** | **Coherence** |

---

## Universal Scalability Law (USL)

- **Kết hợp cả 2 hiệu ứng**: **Queuing** và **Coherence**.
- Tạo ra đồ thị mà khi **tăng workload để tăng throughput**, throughput **thực ra lại giảm**.

### Công thức (bổ sung để tham khảo, của Neil Gunther)

$$
C(N) = \frac{N}{1 + \alpha(N - 1) + \beta N(N - 1)}
$$

| Ký hiệu | Ý nghĩa |
|--------|--------|
| **N** | Số processor / thread / user |
| **α** (alpha) | Hệ số **contention, tức Queuing**. Đây là phần Amdahl đã mô tả |
| **β** (beta) | Hệ số **coherence**, chi phí đồng bộ dữ liệu giữa các processor |

- **β = 0** thì USL **trở về Định luật Amdahl**, và đồ thị **chỉ nằm ngang**.
- **β > 0** thì có thành phần **N²** ở mẫu số, nên khi N đủ lớn, **throughput đi xuống**.

---

## Kết luận: muốn hệ thống highly concurrent

| Cần giảm | Liên quan đến | Hậu quả nếu không giảm |
|---------|--------------|----------------------|
| **Queuing** | **Thực thi tuần tự** trong code (lock, synchronized) | Throughput **nằm ngang** |
| **Coherence** | **Cache biến** và **đồng bộ chúng** giữa cache của nhiều processor | Throughput **đi xuống** |

> 📌 Cả hai sẽ được **bàn chi tiết hơn** ở các bài sau.

---

## Tóm tắt

```
Giới hạn Concurrency
│
├── 1. QUEUING
│     ├── Do: serial portion (lock, synchronized) → thread xếp hàng chờ
│     ├── Định luật: Amdahl's Law
│     └── Đồ thị: nằm ngang, KHÔNG đi xuống
│
├── 2. COHERENCE
│     ├── Do: biến dùng chung (vd: volatile) phải đồng bộ giữa L1/L2 cache
│     │       của nhiều processor → sửa 1 nơi, refresh ở mọi nơi
│     ├── Cao khi: nhiều shared variable + sửa thường xuyên
│     └── Đồ thị: ĐI XUỐNG khi tăng thread/processor/user  🔴
│
└── Universal Scalability Law = Queuing + Coherence
      C(N) = N / (1 + α(N−1) + βN(N−1))
      → Muốn highly concurrent: giảm CẢ queuing LẪN coherence
```

> 💡 **Ý chính:** Có **2 thứ giới hạn concurrency**. **Queuing** (do lock/synchronized) làm throughput **nằm ngang**, và đã được Amdahl mô tả. **Coherence** (do phải đồng bộ biến dùng chung giữa cache riêng của từng processor) **còn tệ hơn**: nó làm throughput **đi xuống** khi tăng thread hay processor. **Universal Scalability Law** kết hợp cả hai. Nếu thấy **throughput giảm khi tăng song song**, đó là **dấu hiệu của coherence**. Muốn hệ thống **highly concurrent** thì phải **giảm cả queuing lẫn coherence**.
