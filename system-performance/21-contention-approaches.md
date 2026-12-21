# Các cách giảm Contention

Bài trước ([20-contention-causes.md](20-contention-causes.md)) đã nêu **các nguyên nhân gây contention**. Bài này bàn **cách giảm contention trên một máy (single machine)**.

**Thứ tự giải quyết:**
1. **Tài nguyên hệ thống** (CPU, Disk, Network, Memory)
2. **Listen Queue**
3. **Thread Pool Size**
4. **Connection Pool Size**
5. **Vertical Scaling**
6. **Locking và Semaphores** *(bàn ở các bài sau)*

---

## 1. Tài nguyên hệ thống: CPU, Disk, Network, Memory

Khi **số request tăng** thì mức sử dụng **CPU, disk, network**, và cả **memory**, đều **tăng lên**.

### Bước 1: Đảm bảo single request latency đã được kiểm soát

- Nghĩa là **các tài nguyên này đang được dùng rất hiệu quả** (xem phần Serial request latency, bài 07 đến 16).

### Bước 2: Sau đó chỉ còn Vertical Scaling

Sau khi chắc chắn **từng request đã chạy tối ưu**, việc còn lại là **vertical scaling** (nâng cấp phần cứng), **đặc biệt đúng với disk, network và memory**:

| Tài nguyên | Cách giảm contention |
|-----------|--------------------|
| **Network** | **Ngoài vertical scaling ra không làm được gì khác**, tức phải có **băng thông tốt hơn** giữa các thành phần |
| **Memory** | **Ngoài vertical scaling ra không làm được gì khác** |
| **Disk** | **Disk tốt hơn**, và có một giải pháp phần cứng **đáng nhắc** là **RAID** |
| **CPU** | Có thể **mua CPU tốt hơn**, nhưng còn **các khía cạnh khác** (thread pool, connection pool...) sẽ bàn bên dưới |

### RAID cho Disk

- **RAID** = **Redundant Array of Independent Disks**.
- **Dữ liệu được sao chép lên nhiều disk**.
- Nếu **nhiều thread cùng tìm một dữ liệu**, dữ liệu đó **có sẵn trên nhiều disk**, nên **truy cập song song được**.
- 👉 Dùng RAID **tăng hiệu năng phía database**.

```
Không RAID:                         RAID:
Thread 1 ──┐                        Thread 1 ──▶ [Disk 1: data X]
Thread 2 ──┼──▶ [Disk: data X]      Thread 2 ──▶ [Disk 2: data X]   ← truy cập SONG SONG
Thread 3 ──┘    (xếp hàng chờ)      Thread 3 ──▶ [Disk 3: data X]
```

---

## 2. Listen Queue

### Khi nào listen queue dồn ứ?

- Có **rất nhiều request đến**, và chúng **xếp hàng** ở **web application** (hoặc service).
- Vì sao **bàn ở phía web application**?
  - **Số request ở web application** **nhiều hơn nhiều** so với ở **services**,
  - và **số request ở services** **nhiều hơn nhiều** so với ở **database**.
  - *(Nhưng điều này **đúng với mọi thành phần** trong hệ thống.)*
- Listen queue **dồn ứ** khi web application **không phục vụ kịp** với **tốc độ request đến**.

```
Request đến:  ████████████████  (nhanh)
Xử lý:        ████████          (chậm hơn)
              → Listen queue tăng dần ↑
```

### Thường thì không cần làm gì với listen queue

- Listen queue **chỉ thành vấn đề lớn** khi **ở quy mô cực lớn (extreme scale)**.
- Khi **request bị từ chối vì listen queue đầy**, có thể **tinh chỉnh tham số hệ điều hành** để **tăng kích thước listen queue**.
- ⚠️ **Nhưng trước khi làm vậy**, phải đảm bảo:
  - Hệ thống **xử lý mọi request nhanh chóng và hiệu quả**,
  - và **các vấn đề contention khác đã được xử lý**.

### Listen queue dài là triệu chứng, không phải bệnh

> 🔑 Listen queue quá dài nghĩa là **cần tối ưu bên trong hệ thống**. **Vấn đề không nằm ở listen queue**, mà ở **tốc độ xử lý request**.

**Nguyên nhân thực sự có thể là:**
- **Thread pool quá nhỏ**, nên **không xử lý song song được nhiều request**.
- **Connection pool size** đang **giới hạn tốc độ xử lý**.

👉 **Trước hết xem xét tốc độ xử lý request**, rồi **mới tính đến** listen queue.

---

## 3. Thread Pool Size

### Thread pool đang nói đến là gì?

- **Thread pool** chỉ là **tập hợp các thread dành riêng cho một mục đích**.
- Ở đây là **thread pool cho worker thread của server**, do **container cung cấp**:

| Thành phần | Container ví dụ | Thread pool dùng để |
|-----------|----------------|-------------------|
| **Web Application** | **Jetty**, **WebLogic**... | Phục vụ request từ browser |
| **Services** | Container tương ứng | Phục vụ request từ web application |

- ❌ **Không phải** thread pool **tự tạo** để **xử lý batch request**.
- ✅ **Là** thread pool **phục vụ request đến server application**.

### Kích thước bao nhiêu là đúng?

```
Throughput
   │            ╭───────╮
   │          ╭─╯ OPTIMAL ╰─╮
   │        ╭─╯              ╰─╮
   │      ╭─╯                   ╰──╮
   │    ╭─╯                        ╰───
   │  ╭─╯
   └──────────────────────────────────────▶ Thread pool size
      quá nhỏ                      quá lớn
   (contention, listen       (thread ngồi chờ CPU,
    queue tăng)               context switching)
```

| Thread pool | Vấn đề | Hậu quả |
|------------|-------|--------|
| **Quá nhỏ** | **Contention tăng**, **listen queue tăng**, nhiều request **chờ được cấp thread** | 📉 Throughput giảm |
| **Quá lớn** | Thread **ngồi không (idle)** vì **chờ CPU**. Ví dụ: **10 CPU mà tạo 2.000 thread**, khi có lượng request lớn thì request nào cũng có thread, nhưng thread **chủ yếu ngồi chờ CPU time** | 📉 Throughput **cũng giảm** |

👉 Có **một khoảng tối ưu**, và phải **tìm ra bằng load test**.

### Hướng dẫn chọn thread pool size

Thread pool size **phụ thuộc vào 2 yếu tố**: **Wait time** và **CPU time**.

| Đặc điểm request | Ví dụ | Thread pool size |
|-----------------|------|-----------------|
| **Wait time cao** (chờ nhiều) | Web App gọi Services, và các lời gọi đó **mất nhiều thời gian**, nên thread phải **chờ** | ✅ **Lớn hơn** |
| **CPU time cao** (tính toán nhiều) | Services có nhiều API **không gọi DB**, chỉ **tính toán đơn giản** | **Gần bằng số CPU** |
| **Trường hợp cực đoan**: CPU **100%**, wait time **= 0** | Lý tưởng | **= Đúng bằng số CPU** |
| **Thực tế** | Luôn có **wait time**: lấy tài nguyên, đọc disk, **lock**, **gọi external** | **> số CPU**. Lớn hơn bao nhiêu **tùy tỷ lệ wait time và CPU time** |

#### Công thức tham khảo (bổ sung, từ *Java Concurrency in Practice*, Brian Goetz)

$$
N_{threads} = N_{CPU} \times U_{CPU} \times \left(1 + \frac{W}{C}\right)
$$

| Ký hiệu | Ý nghĩa |
|--------|--------|
| $N_{CPU}$ | Số CPU |
| $U_{CPU}$ | Mức sử dụng CPU mong muốn (0 → 1) |
| $W/C$ | Tỷ lệ **Wait time / CPU time** |

**Ví dụ:** 10 CPU, muốn dùng 100% CPU, mỗi request chờ 90 ms và tính toán 10 ms:
$$N = 10 \times 1 \times (1 + 90/10) = 100 \text{ threads}$$

Với **W = 0** (chỉ tính toán) thì **N = số CPU**, khớp với nhận xét của giảng viên.

---

## 4. Connection Pool Size

> 🔑 **Quy tắc ngón tay cái:** **connection pool size ≈ thread pool size** (**tương ứng 1:1**). Ví dụ có **100 thread** thì connection pool **ít nhất 100 connection**.

### Ở Web Application: HTTP connection pool

- **Worker thread** phải **gọi services** để đáp ứng request đến web application.
- **Mỗi thread cần ít nhất 1 HTTP connection** để gọi microservices/services.
- Nếu thread **gọi nhiều services song song** thì connection pool **cần lớn hơn**.
- Nhưng **thông thường**, kể cả khi backend có **nhiều services**, web app sẽ **gọi đến một gateway service** duy nhất, **xử lý mọi request** từ web application.
- 👉 **HTTP connection pool size = thread pool size** (1:1).

```
Web App:  [Thread 1] ──HTTP conn 1──▶
          [Thread 2] ──HTTP conn 2──▶  Gateway Service ──▶ các Services
          [Thread N] ──HTTP conn N──▶
```

### Ở Services: Database connection pool

- **Một thread chỉ dùng một DB connection tại một thời điểm**.
- **Hiếm khi** gọi DB **đồng thời** từ một thread.
- **Lý do quan trọng:** thread có thể **thực hiện transaction**, và **một transaction phải dùng cùng một connection**.
  - **Không thể** làm **một transaction trên nhiều connection**, vì đó là **distributed transaction**, **không phải** điều đang bàn ở đây.
  - Ở đây chỉ nói về **transaction đơn giản**, chỉ cần **một connection**.
- 👉 **DB connection pool size = thread pool size** (1:1).

### Kết luận

Connection pool size **khá đơn giản**: **đặt bằng thread pool size, hoặc lớn hơn một chút**.

---

## 5. Vertical Scaling (mở rộng theo chiều dọc)

### Phạm vi: chỉ xét một máy

> 📌 **Mục tiêu của phần Performance là tăng hiệu năng trên MỘT máy.**
> - **Nhiều máy** (nhiều instance của web app, services, database) sẽ bàn ở phần **Scalability**.
> - **Chỉ khi** một máy đã **xử lý được mọi contention** thì mới **nghĩ đến nhiều máy**.

### Vertical scaling là gì?

**Làm phần cứng mạnh hơn** và **tăng năng lực phần cứng**:

| Thành phần | Vertical scaling |
|-----------|-----------------|
| **Web Application** | **Thêm CPU**, nên **tăng được số thread** |
| **Database** | **Thêm CPU**, **disk tốt hơn**, **thêm database memory** |
| **Services** | **Thêm CPU**, **thêm disk**, **mạng tốt hơn** |

### ⚠️ Khi nào mới vertical scale?

**Chỉ sau khi** đã xử lý xong:
- ✅ **Serial / single request latency**
- ✅ **Thread pool size**
- ✅ **Connection pool size**
- ✅ **Listen queue**
- ✅ **Locking** *(bàn ở bài sau)*

👉 Lúc đó, **việc duy nhất còn lại** là **vertical scaling**: **tăng năng lực phần cứng** và **dùng phần cứng tốt hơn**.

---

## 6. Locking và Semaphores

- Đây là phần **cần chú ý đặc biệt**.
- Sẽ được **bàn ở các bài tiếp theo**.

---

## Bảng tổng hợp

| # | Đối tượng | Giải pháp | Lưu ý |
|---|----------|----------|------|
| 1 | **CPU, Disk, Network, Memory** | Tối ưu single request trước, rồi **vertical scale**. Disk thì thêm **RAID** | Network và Memory: **chỉ có vertical scaling** |
| 2 | **Listen Queue** | Thường **không cần làm gì**. Ở quy mô cực lớn: **tăng kích thước qua tham số OS** | Queue dài là **triệu chứng** của xử lý chậm (thread pool / connection pool) |
| 3 | **Thread Pool** | Tìm **khoảng tối ưu bằng load test**. Wait time cao thì lớn hơn, CPU time cao thì gần bằng số CPU | Quá nhỏ hay quá lớn **đều giảm throughput** |
| 4 | **Connection Pool** | **≈ Thread pool size** (1:1) hoặc lớn hơn một chút | Web App: HTTP pool (gọi gateway). Services: DB pool (1 transaction = 1 connection) |
| 5 | **Vertical Scaling** | Thêm CPU, disk, memory, network | **Chỉ làm sau khi** đã xử lý mọi contention khác. Chỉ xét **một máy** |
| 6 | **Locking** | *Bài sau* | |

---

## Tóm tắt

```
Giảm Contention (trên MỘT máy)
│
├── 1. CPU / Disk / Network / Memory
│     ├── Trước: đảm bảo single request hiệu quả
│     ├── Sau: vertical scaling (Network, Memory: chỉ có cách này)
│     └── Disk: RAID → dữ liệu trên nhiều disk → đọc song song
│
├── 2. Listen Queue
│     ├── Thường không cần làm gì (chỉ chỉnh OS ở quy mô cực lớn)
│     └── Queue dài = TRIỆU CHỨNG → xem lại thread pool / connection pool
│
├── 3. Thread Pool Size (worker thread của container: Jetty, WebLogic...)
│     ├── Quá nhỏ → contention, listen queue ↑
│     ├── Quá lớn → thread ngồi chờ CPU (10 CPU vs 2000 threads)
│     ├── Wait time cao → pool lớn hơn
│     ├── CPU time cao → ≈ số CPU (CPU 100%, wait 0 → = số CPU)
│     └── Tìm điểm tối ưu bằng LOAD TEST
│
├── 4. Connection Pool Size ≈ Thread Pool Size (1:1)
│     ├── Web App → HTTP pool (gọi 1 gateway service)
│     └── Services → DB pool (1 transaction = 1 connection)
│
├── 5. Vertical Scaling → CHỈ SAU KHI xử lý xong mọi thứ trên
│     (nhiều máy → bàn ở phần Scalability)
│
└── 6. Locking & Semaphores → bài sau
```

> 💡 **Ý chính:** Giảm contention trên một máy theo thứ tự: **tối ưu từng request trước**; coi **listen queue dài là triệu chứng** của xử lý chậm chứ không phải bệnh; chọn **thread pool size tối ưu** (không quá nhỏ, không quá lớn, tùy tỷ lệ **wait time / CPU time**, và xác định bằng **load test**); đặt **connection pool ≈ thread pool (1:1)**; và **chỉ khi mọi thứ đã tối ưu** mới **vertical scale** (thêm CPU, disk, memory, network, hoặc dùng RAID cho disk). **Locking** là phần quan trọng nhất và sẽ được bàn riêng ở các bài sau.
