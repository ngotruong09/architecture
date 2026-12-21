# Bài 05: Kiến trúc Apache Web Server (mô hình request-response)

> Sau khi biết [Apache làm được gì](04-apache-web-server-functions.md), bài này xem **kiến trúc bên trong** của Apache Web Server: nó **xử lý request** thế nào, **thread** làm gì với **static** và **dynamic** request, và khi **quá tải** thì **tài nguyên nào cạn trước**.

---

## 1. Vì sao học kiến trúc Apache: nó ĐẠI DIỆN cho cả một họ server

- Kiến trúc Apache Web Server dựa trên **mô hình request-response**.
- Nó **rất giống** kiến trúc của **mọi web server, application server hay web container** khác phục vụ **HTTP request**, ví dụ:

| Server | Loại |
|---|---|
| **Apache Tomcat** | Web container |
| **WildFly**, **JBoss** | Application server |
| **Jetty** | Web container |

- **Tất cả** các server này đều **dựa trên mô hình request-response**, **lắng nghe HTTP request**, và **hoạt động gần như giống hệt nhau**.
- Apache Web Server **đại diện hoàn hảo** cho chúng về **cách xử lý mô hình request-response**.

> 🎯 Đó là lý do ta **quan tâm đến kiến trúc Apache Web Server**: hiểu Apache là hiểu cả họ server này.

---

## 2. Mô hình request-response trong Apache

```
   Client 1 ──HTTP──► [connection 1] ──► Thread A ─┐
   Client 2 ──HTTP──► [connection 2] ──► Thread B ─┤        ┌──► CPU
   Client 3 ──HTTP──► [connection 3] ──► Thread C ─┼──────► ├──► MEMORY
      ...                  ...              ...    │        ├──► DISK
   Client N ──HTTP──► [connection N] ──► Thread N ─┘        └──► NETWORK
                     (mỗi connection       (lấy từ WORKER
                      chiếm 1 ít RAM)       THREAD POOL,
                                            1 thread ↔ 1 connection)
```

### ① Mỗi client có một connection

- Có **rất nhiều client** kết nối tới Apache Web Server bằng **giao thức HTTP**.
- **Mỗi client có một connection.**
- Connection có thể là **persistent connection**: nếu client **kết nối lại** thì **dùng lại chính connection đó**, nhờ vậy **tiết kiệm được một phần latency** (như đã bàn ở các module trước). → **Apache có cung cấp persistent connection.**
- **Mỗi connection chiếm một ít bộ nhớ**: **không nhiều**, nhưng **vẫn có**.

> Xem thêm: [các cách giảm network latency (persistent connection)](../system-performance/09-network-latency-approaches.md).

### ② Mỗi connection được cấp một thread

- Mỗi connection được **cấp một thread** từ **thread pool**, cụ thể là **worker thread pool**.
- Thread đó **làm việc chuyên trách (dedicated)** cho **connection đó**, tức cho **một request của client**.
- Thread đang phục vụ request có thể truy cập **CPU, memory hoặc network**, tùy **loại request**.

> Xem thêm: [thread pool và contention](../system-performance/21-contention-approaches.md).

---

## 3. Xử lý request STATIC

```
  Client ──► connection ──► thread ──┬──► MEMORY (nếu file đã được cache) ─┐
                                     │                                      ├──► trả về client
                                     └──► DISK: đọc file (CSS, JPEG…) ──────┘
                                     └──► DISK: ghi log (có thể)
```

1. Client yêu cầu **một static resource**.
2. Thread sẽ **truy cập đĩa (disk access)**, lấy **file dữ liệu static**, ví dụ **file CSS** hay **file JPEG**, bất kể là gì.
3. Thread **trả thông tin đó về cho client**.
4. Trong lúc đó, thread có thể **ghi một số log** ra **file log**, việc này **cũng có thể cần truy cập đĩa**.

| Tài nguyên chính | Ghi chú |
|---|---|
| **Disk** | Thread **chủ yếu truy cập đĩa** |
| **Memory** | Hoặc thậm chí **phục vụ hoàn toàn từ bộ nhớ**, nếu resource **đã được cache trong memory** (xem [bài 04](04-apache-web-server-functions.md)) |

> Loại request này **khá đơn giản**.

---

## 4. Xử lý request DYNAMIC

```
  Client ──► connection ──► thread ──► CPU + MEMORY (xử lý, sinh trang)
                                          │
                                          ├──► NETWORK: lấy dữ liệu từ DATABASE
                                          │             hoặc SERVICE trên mạng
                                          ▼
                                       CPU + MEMORY (xử lý tiếp dữ liệu)
                                          │
                                          ▼
                     client ◄── connection ◄── trang đã sinh xong
```

1. **Connection được thiết lập** như bình thường, **giống hệt** trường hợp static.
2. Connection **được cấp một thread**, **giống** trường hợp static.
3. **Khác biệt**: thay vì **lấy dữ liệu từ đĩa** hay **trực tiếp từ memory**, thread sẽ **tiêu tốn rất nhiều thời gian trên CPU**, vì phải **xử lý để sinh trang**.
4. Trong quá trình này, thread **cũng có thể phải truy cập network** để **lấy dữ liệu**, từ **database** hoặc từ **một service trên mạng**.
5. Khi lấy dữ liệu xong, dữ liệu lại được **xử lý bằng CPU và memory**.
6. Khi xử lý xong và **trang đã được sinh**, trang được **trả về client qua chính connection này**.

### So sánh static và dynamic

| Bước | Static request | Dynamic request |
|---|---|---|
| Thiết lập connection | ✓ | ✓ (giống static) |
| Cấp thread từ pool | ✓ | ✓ (giống static) |
| Công việc chính của thread | **Đọc đĩa** hoặc **lấy từ memory** | **Xử lý trên CPU** (tốn nhiều thời gian) |
| Network | Không (chủ yếu) | **Có thể**: gọi **database / service** |
| Độ phức tạp | **Đơn giản** | Nặng hơn nhiều |

---

## 5. Tại mọi thời điểm, thread làm MỘT trong HAI việc

```
             THREAD (tại một thời điểm bất kỳ)
                          │
          ┌───────────────┴────────────────┐
          ▼                                ▼
   ① XỬ LÝ (processing)              ② I/O
      tiêu tốn CPU + MEMORY            truy cập NETWORK hoặc DISK
                                       + tiêu tốn MEMORY
```

| # | Việc | Tài nguyên tiêu tốn |
|---|---|---|
| ① | **Xử lý (processing)** | **CPU + memory** |
| ② | **I/O** | **Network** hoặc **disk**, **kèm theo memory** |

---

## 6. Khi quá tải: CPU hay MEMORY cạn trước?

Nếu dùng Apache để **sinh dynamic content**, rồi **tăng tải**, **tăng số client** lên đến mức **server bị quá tải**, thì server sẽ **hết CPU trước** hoặc **hết memory trước**.

| Loại request chiếm đa số | Tài nguyên cạn TRƯỚC |
|---|---|
| **Ít tốn CPU** (less CPU intensive) | **MEMORY** |
| **Tốn nhiều CPU** (more CPU intensive) | **CPU** |

> Tiếp theo: điều này **có ý nghĩa gì với khả năng scale (scalability)** của Apache Web Server?

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Vì sao request ít tốn CPU lại làm cạn MEMORY trước?** Khi thread chủ yếu **chờ I/O** (gọi database, service), CPU rảnh nhưng **mỗi thread vẫn giữ bộ nhớ** (stack của thread, buffer, dữ liệu request) và **giữ connection**. Tải tăng → số thread đang chờ tăng → **bộ nhớ cạn trước** khi CPU kịp bận. Đây chính là điểm yếu của mô hình **thread-per-connection** khi có rất nhiều kết nối đồng thời (bài toán **C10K**).
>
> **Các MPM (Multi-Processing Module) của Apache 2.x:**
>
> | MPM | Mô hình |
> |---|---|
> | **prefork** | Mỗi connection một **process** (không dùng thread), tốn RAM nhất, hay dùng với **mod_php** (không thread-safe) |
> | **worker** | Nhiều process, mỗi process nhiều **thread**; mỗi connection giữ một thread |
> | **event** | Giống worker, nhưng các **keep-alive connection đang rảnh** được **một listener thread riêng** giữ, nên **không chiếm worker thread** → chịu được nhiều persistent connection hơn. Đây là MPM mặc định trên nhiều bản phân phối Apache 2.4 |
>
> **Ghi chú về các server được nhắc:** **WildFly** là tên mới của **JBoss Application Server** (từ 2013); **JBoss EAP** là bản thương mại của Red Hat dựa trên WildFly. Tomcat và Jetty hiện nay cũng có connector **NIO** (non-blocking), và Java 21 có **virtual threads**, giúp giảm chi phí "mỗi request một thread".

---

## 💡 Ý chính

> - Kiến trúc Apache dựa trên **mô hình request-response**, **đại diện** cho mọi server phục vụ HTTP kiểu này (**Tomcat, WildFly, JBoss, Jetty**), vì chúng **hoạt động gần như giống nhau**.
> - **Mỗi client một connection** (có thể là **persistent connection**, giảm latency); mỗi connection **chiếm một ít memory**.
> - **Mỗi connection được cấp một thread** từ **worker thread pool**, thread **làm chuyên trách** cho request đó, truy cập **CPU / memory / network** tùy loại request.
> - **Static request**: thread chủ yếu **đọc đĩa** (file CSS, JPEG…), có thể **ghi log ra đĩa**, hoặc **phục vụ từ memory** nếu đã cache. **Đơn giản**.
> - **Dynamic request**: connection + thread như cũ, nhưng thread **tốn nhiều thời gian CPU** để sinh trang, có thể **gọi network** (database/service), rồi lại **xử lý bằng CPU + memory**, sau đó trả trang về client.
> - Tại mọi thời điểm, thread làm **một trong hai việc**: **xử lý** (CPU + memory) hoặc **I/O** (network/disk + memory).
> - Khi **quá tải** với dynamic content: request **ít tốn CPU** → **hết memory trước**; request **tốn nhiều CPU** → **hết CPU trước**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**in case client is trying to reconnect, again, using the same connection**" | **if the client reconnects, it reuses the same connection** | Văn nói lủng củng |
| "may access **CPU memory** or network" | may access **CPU, memory** or network | Thiếu dấu phẩy, dễ hiểu thành "bộ nhớ CPU" |
| "depending upon **what is the kind of request**" | depending upon **what kind of request it is** | Sai trật tự câu hỏi gián tiếp |
| "**disc** access" | **disk** access | Chính tả |
| "return back that information **to decline**" | return that information **to the client** | Nghe nhầm "the client" thành "decline" |
| "if that resource is **cashed** in memory" | **cached** in memory | Nghe nhầm |
| "**a connection established as usual, what happened for static data, same thing**" | **a connection is established as usual, the same as for static data** | Văn nói, thiếu động từ |
| "the thread will spend **lot of** time in CPU" | spend **a lot of** time on the CPU | Thiếu mạo từ |
| "That will depend upon, **we have** more CPU intensive request" | That will depend upon **whether we have** more CPU-intensive requests | Thiếu "whether" |
| "**doing IO**" | doing **I/O** | Cách viết chuẩn |
