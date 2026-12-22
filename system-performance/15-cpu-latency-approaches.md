# Các cách giảm CPU Latency

Bài trước ([14-cpu-latency.md](14-cpu-latency.md)) đã chỉ ra **2 nguyên nhân gây CPU latency**: **thuật toán kém hiệu quả** và **context switching**. Bài này bàn **cách giải quyết**.

---

## 0. Thuật toán và Query hiệu quả (nhắc qua)

- **Thuật toán** phải **thực sự hiệu quả**.
- **Câu query** cũng phải **hiệu quả**, vì query **chính là thuật toán mà database dùng** để **lấy** hoặc **ghi** dữ liệu.
- Viết thuật toán và query hiệu quả có **rất nhiều chi tiết**, nhưng **nằm ngoài phạm vi module này**, nên **không bàn thêm**.

👉 Phần còn lại **tập trung vào các cách giảm context switching**:

1. **Batch I/O** và **Async I/O**
2. **Single-threaded model**
3. **Thread pool size** hợp lý
4. **Virtual environments** cho từng process

---

## 1. Batch I/O và Async I/O

### 1a. Batch I/O (gộp I/O)

**Vấn đề:** gọi database **nhiều lần** để lấy dữ liệu.
- Không chỉ gây **network overhead**,
- mà còn gây **vấn đề cho CPU**: process/thread thực hiện các lần gọi này phải **nhả CPU nhiều lần**, nên **chịu nhiều lần context switching**.

![Nhiều lần gọi I/O so với gộp 1 lần](images/15-01-batch-io-calls.png)

<sub>Nguồn Mermaid: [images/15-01-batch-io-calls.mmd](images/15-01-batch-io-calls.mmd)</sub>

**Giải pháp:** **gộp nhiều lần gọi thành một lần**, và được lợi **cả hai mặt**:
- ✅ Giảm **network latency**
- ✅ Giảm **CPU latency** rất nhiều (ít context switching)

👉 **Luôn tìm cơ hội để batching.** Điều này **cũng áp dụng cho việc ghi/đọc file**: **gộp các lần ghi hoặc đọc** thì **giảm được context switching**.

### 1b. Async I/O (I/O bất đồng bộ)

**Tình huống rất phổ biến:**
- Khi business logic chạy, ta **ghi log** để khi **process crash** hoặc cần **debug**, có thể **phân tích log** tìm lỗi.
- **Mỗi lần ghi log là một lần I/O**, nên **gây context switching**.

**Giải pháp:** **Async I/O trên một thread riêng**.

![Main thread và logger thread](images/15-02-async-logging-threads.png)

<sub>Nguồn Mermaid: [images/15-02-async-logging-threads.mmd](images/15-02-async-logging-threads.mmd)</sub>

- **Main thread** **tiếp tục chạy**.
- Việc **ghi log vào file** được **giao cho một thread riêng**.
- Thread riêng này **có bị evict** (vì làm I/O) **cũng không sao**, vì **main thread vẫn chạy hiệu quả**.

---

## 2. Single-Threaded Model (mô hình đơn luồng)

### Công nghệ nào dùng mô hình này?

| Công nghệ | Loại |
|----------|-----|
| **JavaScript engine** (vd: trong **Chrome**) | JS runtime trên trình duyệt |
| **Node.js** | Nền tảng phát triển web application |
| **VoltDB** | Database |
| **Nginx** | Reverse proxy / Load balancer |

> 📌 Sẽ được bàn kỹ hơn khi nói về **Nginx** và **Node.js**.

### Cơ chế

Áp dụng cho các process **nhiều thread** và **làm nhiều I/O**. Cách chạy hiệu quả là: **mọi việc xử lý trên CPU chỉ do MỘT thread làm**.

![Mô hình single-threaded với async threads](images/15-03-single-threaded-model.png)

<sub>Nguồn Mermaid: [images/15-03-single-threaded-model.mmd](images/15-03-single-threaded-model.mmd)</sub>

1. Process có **nhiều thread**, trong đó **một thread là main thread**.
2. **Mọi request đều đi vào main thread**.
3. Khi main thread **cần làm I/O**, nó **giao I/O đó cho các async thread khác**.
4. Các async thread **xử lý I/O theo kiểu bất đồng bộ**.
5. Xong việc, chúng **gửi kết quả về main thread**.
6. Main thread **nhận dữ liệu** và **tiếp tục xử lý request đó**.

### Vì sao hiệu quả?

- Việc thực thi **một request** sẽ **bị ngắt quãng nhiều lần**: lúc chạy trên **main thread**, lúc chạy trên **async thread** (làm I/O).
- Nhưng **nhìn tổng thể**, **main thread không bao giờ rời CPU**: nó **luôn đang xử lý một request nào đó** (request 1, 2, hoặc 3...).
- 👉 **Gần như không có context switching** cho main thread.

### Khi nào dùng?

> 🔑 Khi có **lượng request lớn**, và **mỗi request phải làm nhiều I/O**.

Đây là **cách rất hiệu quả để giảm CPU latency** khi **tải cao** và **tải đó gồm nhiều I/O**.

---

## 3. Thread Pool Size hợp lý

> 📌 Sẽ được bàn kỹ hơn ở phần **multi-threading**.

### Vấn đề: thread pool quá lớn

- Ví dụ: máy **2 CPU** mà có **100–200 thread**.
- Rất có thể **các thread này không được chạy đủ trên CPU**.
- OS sẽ cố **chia thời gian cho từng thread lần lượt**, nên **context switching rất nhiều**.

![2 CPU + 200 threads gây đói CPU](images/15-04-thread-pool-starvation.png)

<sub>Nguồn Mermaid: [images/15-04-thread-pool-starvation.mmd](images/15-04-thread-pool-starvation.mmd)</sub>

### Giải pháp

- Chỉ nên có **số lượng thread vừa đủ** trong thread pool.
- Ví dụ: máy **2 CPU** có thể dùng **10 hoặc 20 thread**.
- ⚠️ **Không có quy tắc cố định** về số thread. Nó **phụ thuộc vào**:
  - **Loại process**
  - Process **làm I/O nhiều đến đâu**
  - Process **nặng CPU (CPU intensive) đến đâu**
- 👉 Phải **tự tìm kích thước tối ưu** cho thread pool, sao cho **không có quá nhiều thread đến mức bị "đói" CPU (starved)**, vì điều đó gây **nhiều context switching**, tức **nhiều CPU latency**.

---

## 4. Virtual Environments cho từng process

### Vấn đề: nhiều process tranh nhau CPU

- Ví dụ: chạy **4 process** trên **cùng một máy**. Chúng sẽ **tranh nhau CPU** của máy đó.
- Nếu có **một process chiếm dụng CPU (hog CPU)** trong **thời gian dài**,
- thì **các process khác** trên máy **không được đủ thời gian CPU**.

### Giải pháp

- **Tạo virtual environment** (môi trường ảo) trên máy, để **mỗi process chạy với hạn mức (quota) CPU và memory riêng**.
- Nhờ vậy các process **không ảnh hưởng lẫn nhau**.

![Không cách ly so với virtual environments](images/15-05-virtual-environments.png)

<sub>Nguồn Mermaid: [images/15-05-virtual-environments.mmd](images/15-05-virtual-environments.mmd)</sub>

### Khi nào cần?

| Tình huống | Khuyến nghị |
|-----------|------------|
| Hệ thống **nhạy cảm về hiệu năng** | Lý tưởng là **mỗi máy chỉ chạy 1 process chính** |
| Máy **cỡ lớn**, thường **chạy nhiều process** trên đó | Các process **có thể ảnh hưởng lẫn nhau**, làm **process khác bị đói CPU**. 👉 **Chạy mỗi process trong virtual environment riêng** |

---

## Bảng tổng hợp

| # | Giải pháp | Cách hoạt động | Khi nào dùng |
|---|----------|---------------|-------------|
| 0 | **Thuật toán và query hiệu quả** | Làm ít việc nhất | Luôn luôn (việc của developer) |
| 1a | **Batch I/O** | Gộp nhiều lần gọi DB hoặc đọc/ghi file thành một | Luôn tìm cơ hội. Giảm cả network latency lẫn CPU latency |
| 1b | **Async I/O** | Giao I/O (vd: logging) cho thread riêng | Logging và I/O không cần chờ kết quả ngay |
| 2 | **Single-threaded model** | Một main thread xử lý CPU, async thread làm I/O | **Tải cao + nhiều I/O** (Node.js, Nginx, VoltDB) |
| 3 | **Thread pool size hợp lý** | Không quá nhiều thread so với số CPU | Luôn tinh chỉnh theo đặc thù process |
| 4 | **Virtual environments** | Quota CPU/memory riêng cho mỗi process | Máy lớn chạy nhiều process |

---

## Tóm tắt

![Tóm tắt cách giảm CPU Latency](images/15-06-reduce-cpu-latency.png)

<sub>Nguồn Mermaid: [images/15-06-reduce-cpu-latency.mmd](images/15-06-reduce-cpu-latency.mmd)</sub>

> 💡 **Ý chính:** Ngoài việc viết **thuật toán và query hiệu quả**, chìa khóa giảm CPU latency là **giảm context switching**. Có 4 cách: **gộp I/O (batch)** và **đẩy I/O sang thread riêng (async)**; dùng **single-threaded model** cho hệ thống tải cao và nhiều I/O, nơi main thread không bao giờ rời CPU; giữ **thread pool vừa đủ** để thread không bị đói CPU; và **cách ly process bằng virtual environment** khi chạy nhiều process trên cùng một máy.
