# Concurrent Processing và Định luật Amdahl

## Giả định ban đầu

> Trước khi vào phần này, **giả định** rằng ta **đã xử lý xong latency của serial (single) request**, tức đã **giảm hết mức có thể**.
>
> 👉 Giờ **điều duy nhất cần lo** để tăng hiệu năng là **concurrency**.

---

## Concurrent processing là gì?

### Serial và Parallel

```
SERIAL (tuần tự):                    PARALLEL (song song):
Req1 ████                            Req1 ████
Req2     ████                        Req2 ████
Req3         ████                    Req3 ████
     ──────────────▶ thời gian            ────▶ thời gian
```

| | **Serial processing** | **Parallel processing** |
|-|---------------------|------------------------|
| Cách xử lý | **Lần lượt, xong cái này mới đến cái kia** | **Cùng lúc**, chồng lên nhau về thời gian |

### Thực tế: không thuần serial, không thuần parallel

Trong mọi hệ thống, việc xử lý **không hoàn toàn serial** và **cũng không hoàn toàn parallel**. Request đi qua một **workflow** gồm các đoạn **xen kẽ**:

```
Workflow của request:
──[ PARALLEL ]──[ SERIAL ]──[ PARALLEL ]──[ SERIAL ]──[ PARALLEL ]──▶
   không lock    lock /       không lock    lock /       không lock
                 synchronized               synchronized
```

- **Parallel portion** (phần song song): **code không có lock**, nên nhiều request **chạy song song được**.
- **Serial portion** (phần tuần tự): ví dụ trong **Java**, có **synchronized code block** hoặc **lấy lock**, nên tại đó code **chỉ chạy tuần tự**.

> 📌 Cần **nhớ khái niệm "serial portion" và "parallel portion"** này cho các phần thảo luận sau.

---

## Hành vi của Serial và Parallel process

### 1. Perfectly Serial (hoàn toàn tuần tự)

Giả sử xử lý được **1 request/giây**:

| Số processor / thread / user | Throughput |
|:---------------------------:|:----------:|
| 0 | 0 *(ngoại lệ: không có request)* |
| 1 | 1 req/s |
| 2 | **vẫn 1 req/s** |
| 3 | **vẫn 1 req/s** |

- Có **3 request** thì **mất 3 giây**, vì xử lý **lần lượt**.
- **Tăng processor, thread, process hay user đều không giúp gì**: vẫn chỉ **1 req/s**.
- 👉 **Đồ thị hoàn toàn nằm ngang (flat)**.

### 2. Perfectly Parallel (hoàn toàn song song)

Process **song song từ đầu đến cuối**, **không có phần tuần tự nào**:

| Số processor / thread / user | Throughput |
|:---------------------------:|:----------:|
| 1 | 1 req/s |
| 2 | **2 req/s** |
| 3 | **3 req/s** |

- 👉 **Đồ thị tuyến tính hoàn hảo (perfectly linear)**.

### 3. Thực tế: ở giữa hai thái cực

- Thực tế ta **phải lấy lock**, **phải phối hợp các thread**, **phải đồng bộ (synchronize) code**.
- Nên **luôn có những serial portion** bên trong một parallel process.
- Process đó **không còn hoàn toàn song song**, nhưng **cũng không hoàn toàn tuần tự**, mà nằm **ở giữa**.
- **Đồ thị hiệu năng** sẽ nằm **giữa hai đường trên**, và vị trí cụ thể **tùy vào phần tuần tự lớn đến đâu**.

```
Throughput
   │                          ╱  Perfectly Parallel (tuyến tính)
   │                        ╱
   │                      ╱
   │                    ╱    ___________  Thực tế (có serial portion)
   │                  ╱ ___──
   │                ╱_──
   │              _╱─
   │          __─╱
   │      __─  ╱
   │   _─    ╱
   │ ─────────────────────────────── Perfectly Serial (nằm ngang)
   └──────────────────────────────────▶ Số processor
```

👉 Câu hỏi đặt ra: **serial portion ảnh hưởng đến đồ thị này nhiều đến mức nào?** Câu trả lời nằm ở **Định luật Amdahl (Amdahl's Law)**.

---

## Định luật Amdahl (Amdahl's Law)

### Đồ thị

- **Trục X:** **số processor**
- **Trục Y:** **speedup**, có thể hiểu là **throughput**, tức tốc độ xử lý

```
Speedup
  20 ┤                                    ╭──────────── 95% parallel (5% serial)
     │                              ╭─────╯
  16 ┤                         ╭────╯
     │                     ╭───╯
  12 ┤                 ╭───╯
     │              ╭──╯         ╭─────────────────── 90% parallel (10% serial)
  10 ┤           ╭──╯     ╭──────╯
   8 ┤        ╭──╯   ╭────╯
     │      ╭─╯  ╭───╯
   6 ┤    ╭─╯ ╭──╯
   4 ┤   ╭╯╭──╯  ╭─────────────────────────────────── 75% parallel (25% serial)
     │  ╭╯╭╯╭────╯
   2 ┤ ╭╯╭╯╭───────────────────────────────────────── 50% parallel (50% serial)
   1 ┼─╯─╯─╯
     └──┬────┬────┬────┬────┬────┬────┬────┬────▶ Số processor
        1    4   16   64  256  512 1024 4096 65536
```

### Đọc đồ thị

| Parallel portion | Serial portion | Hành vi |
|:---------------:|:--------------:|--------|
| **95%** | **5%** | Throughput **tăng dần** theo số processor, **bắt đầu chững lại khoảng 512 processor**, rồi **nằm ngang hoàn toàn** sau một ngưỡng |
| **90%** | **10%** | **Nằm ngang khá sớm**. **Throughput tối đa giảm khoảng 50%**, **chỉ còn khoảng một nửa** so với trường hợp 5% |
| **75%** | **25%** | **Nằm ngang rất sớm** |
| **50%** | **50%** | **Gần như không tăng**, chỉ tăng **rất ít**. **Gần như một process hoàn toàn tuần tự** |
| 0% | 100% | **Hoàn toàn nằm ngang** (perfectly serial) |

### 🔑 Bài học quan trọng nhất

> **Chỉ cần có serial portion, dù chỉ 1% hay 2%, thì đồ thị throughput SẼ NẰM NGANG HOÀN TOÀN sau một ngưỡng nhất định.** Ngưỡng này **tính được bằng Định luật Amdahl**.

- **Serial portion càng lớn** thì đồ thị **nằm ngang càng sớm** và **throughput tối đa càng thấp**.
- **Serial portion tích lũy** (**cộng dồn** các đoạn tuần tự trong workflow) mà đạt **khoảng 50%** thì **gần như không tăng được throughput**.

### Công thức (bổ sung để tham khảo)

$$
\text{Speedup}(N) = \frac{1}{(1 - P) + \dfrac{P}{N}}
$$

- **P**: tỷ lệ phần **song song** (parallel portion)
- **1 − P**: tỷ lệ phần **tuần tự** (serial portion)
- **N**: số processor

**Speedup tối đa** (khi N → ∞):

$$
\text{Speedup}_{max} = \frac{1}{1 - P}
$$

| Serial portion (1 − P) | Speedup tối đa |
|:---------------------:|:-------------:|
| 5% | **20×** |
| 10% | **10×** *(= một nửa của 5%, khớp với nhận xét "giảm khoảng 50%")* |
| 25% | **4×** |
| 50% | **2×** |

👉 Dù có **vô hạn processor**, với **5% serial** thì **không bao giờ nhanh hơn 20 lần**.

---

## Ý nghĩa với thiết kế hệ thống

1. Muốn hệ thống **hiệu năng cao** thì phải làm nó **concurrent**, và lý tưởng là **hoàn toàn concurrent**.
2. Nhưng **không thể làm hệ thống hoàn toàn concurrent**, vì **cần locking** khi **truy cập tài nguyên dùng chung (shared resources)**:
   - **File**
   - **Shared memory**
   - **Bản ghi trong database**
3. **Locking tạo ra serial portion** trong luồng thực thi.
4. 👉 **Việc phải làm: giữ serial portion THẤP NHẤT CÓ THỂ**, ví dụ **dưới 5%**, để có đồ thị throughput tốt như đường 95%.

---

## Tóm tắt

```
Concurrent Processing
│
├── Giả định: serial request latency đã được tối ưu
│
├── Thực tế: workflow = Parallel portion (không lock) xen kẽ Serial portion (lock/synchronized)
│
├── Hành vi throughput khi tăng processor
│     ├── Perfectly serial   → nằm ngang
│     ├── Perfectly parallel → tuyến tính
│     └── Thực tế            → ở giữa, tùy serial portion
│
└── Định luật Amdahl
      ├── Có serial portion (dù 1–2%) → throughput SẼ nằm ngang sau một ngưỡng
      ├── 5% serial  → max ~20×
      ├── 10% serial → max ~10× (giảm khoảng một nửa)
      ├── 25% serial → max ~4×
      ├── 50% serial → max ~2× (gần như serial)
      └── 👉 Lock là cần thiết (file, shared memory, DB record)
             nhưng phải giữ serial portion THẤP NHẤT (< 5%)
```

> 💡 **Ý chính:** Mọi hệ thống thực tế đều có **phần song song xen kẽ phần tuần tự** (do lock/synchronized). **Định luật Amdahl** cho thấy chỉ cần **một phần tuần tự nhỏ** cũng khiến throughput **chạm trần**, dù thêm bao nhiêu processor đi nữa. Ví dụ, 5% tuần tự thì tối đa chỉ nhanh hơn 20 lần, còn 50% tuần tự thì gần như không tăng. Vì **lock là không tránh được** khi truy cập tài nguyên dùng chung, mục tiêu là **giữ phần tuần tự thấp nhất có thể (dưới 5%)**.
