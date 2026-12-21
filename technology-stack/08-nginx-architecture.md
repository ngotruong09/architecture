# Bài 08: Kiến trúc NGINX (event-driven, asynchronous I/O)

> [Bài 07](07-nginx-web-server-intro.md) nói NGINX **vượt trội khi làm reverse proxy**. Bài này giải thích **vì sao**, thông qua **kiến trúc event-driven + asynchronous I/O** của NGINX, đặt cạnh [kiến trúc thread-pool của Apache](05-apache-web-server-architecture.md).

---

## 1. Đặc điểm cốt lõi

- Kiến trúc NGINX là **event-driven** (hướng sự kiện).
- Nó dùng **asynchronous I/O** (I/O bất đồng bộ).
- Client kết nối tới NGINX bằng **giao thức HTTP**, vì **suy cho cùng nó là một web server**.

### Giống Apache ở đâu, khác ở đâu?

| Giai đoạn | NGINX so với Apache |
|---|---|
| Client **thiết lập connection** với server | **Giống hệt** Apache |
| **Cách xử lý request** đến trên một connection | ⚠ **Bắt đầu khác biệt từ đây** |

---

## 2. Khác biệt then chốt: KHÔNG có thread pool, chỉ MỘT worker thread

```
        APACHE                                       NGINX
 ┌──────────────────────────┐            ┌──────────────────────────────┐
 │ conn 1 ──► thread 1      │            │ conn 1 ─┐                    │
 │ conn 2 ──► thread 2      │            │ conn 2 ─┤                    │
 │ conn 3 ──► thread 3      │            │ conn 3 ─┼──► 1 WORKER THREAD │
 │   ...        ...         │            │   ...   │    (event loop)    │
 │ conn N ──► thread N      │            │ conn N ─┘                    │
 │  (THREAD POOL)           │            │  KHÔNG có thread pool        │
 └──────────────────────────┘            └──────────────────────────────┘
   N connection = N thread                 N connection = 1 thread
```

| | Apache | NGINX |
|---|---|---|
| Xử lý request | **Mỗi request** được cấp **một thread từ thread pool** | **Không có thread pool**, chỉ có **một thread duy nhất** |

- Nói "chỉ một thread" **không hoàn toàn chính xác**, vì vẫn **có thread cho các hoạt động khác**.
- Nhưng các thread **xử lý request**, tức **worker thread**, thì **chỉ có một**.

### Tầm quan trọng của single thread: KHÔNG BAO GIỜ tự rời CPU

- Thread này **không bao giờ tự rời CPU** (never leaves CPU on its own).
- Như đã bàn **rất kỹ** trong chủ đề **performance**: nếu thread **không rời CPU** thì nó có thể **xử lý nhiều hơn hẳn và hiệu quả hơn**, vì **không có thread context switching**.
- → Thread có **cơ hội dồi dào** để **xử lý mà không phải chờ CPU**.

> Xem thêm: [CPU latency (context switching)](../system-performance/14-cpu-latency.md), [các cách giảm CPU latency](../system-performance/15-cpu-latency-approaches.md).

---

## 3. Vòng lặp của worker thread (event loop)

```
                      ┌────────────────────────────────────────┐
                      │          1 WORKER THREAD (loop)         │
                      │                                         │
   CLIENT             │  ① POLL connection: có request mới? ────┼──► đọc stream, lấy request
   CONNECTIONS ◄──────┤                                         │
   (ghi response)     │  ② XỬ LÝ request                        │
                      │     ├─ xong luôn ──► GHI response về    │
                      │     │                connection         │
                      │     └─ cần DB / service / file trên đĩa │
                      │           ──► gửi ASYNC I/O request ────┼──► OS / mạng / đĩa
                      │               KHÔNG CHỜ, chạy tiếp      │        │
                      │                                         │        │
                      │  ③ POLL I/O response: có kết quả chưa? ◄┼────────┘
                      │     └─ có ──► xử lý ──► biết thuộc      │
                      │                request nào ──► GHI về   │
                      │                ĐÚNG connection          │
                      │                                         │
                      │  ... lặp lại ①②③, KHÔNG BAO GIỜ tự rời CPU
                      └────────────────────────────────────────┘
```

### Diễn tiến chi tiết

1. **Có connection request đến.** Thread đang chạy sẽ **kiểm tra xem có request nào đến chưa**. Nó **liên tục poll** mọi **hoạt động phía TCP connection**.
2. **Có hoạt động** → thread **đọc stream**, **lấy request**, và khi thấy request thì **xử lý request đó**.
3. **Nếu không cần làm gì thêm**, chỉ xử lý vậy là xong → thread **ghi response ngược lại connection**, response được **gửi về client**.
4. **Thường thì** trong lúc xử lý, request **cần dữ liệu**:
   - từ **database** hoặc **service**,
   - hoặc đôi khi cần lấy **file static resource từ chính ổ cứng**.
5. Khi đó, thread **phát một asynchronous I/O request** và **không chờ** kết quả I/O. Nó **tiếp tục chạy**:
   - Kiểm tra **có request nào khác** không.
   - **Không có** request mới → vẫn **chạy tiếp**, kiểm tra **có I/O nào đã có response** chưa.
   - **Chưa có response** → lại quay sang kiểm tra **hoạt động phía connection**. Có thì **xử lý**.
   - Trong lúc xử lý, xét xem có cần gọi **database/service** hay **truy cập đĩa** không. **Nếu cần** → lại **phát async I/O request**, rồi **chạy tiếp**.
   - Trong lúc chạy tiếp, lại **poll** xem **có connection request mới** không. **Không có** thì tiếp tục **poll**.
6. **Có I/O response trả về**, ví dụ response từ **database hoặc service**:
   - Thread **lấy response**, **xử lý** nó.
   - Thread **biết response này thuộc về request nào**, nên **ghi ngược về đúng connection** đó: "đây là response của bạn". Response được **giao tới client**.
   - Thread **tiếp tục chạy**. Thấy **response khác trả về** thì lại lấy, **ghi về connection tương ứng**, rồi **xử lý tiếp**.

### Tóm lại: worker thread chỉ làm 3 loại việc

| # | Loại việc | Chi tiết |
|---|---|---|
| ① | **Poll** | **Poll request mới** từ client connection, và **poll I/O response** từ hệ điều hành |
| ② | **Xử lý client request** | Xử lý request lấy được từ connection. Việc xử lý **có thể** phải **gửi I/O request** |
| ③ | **Xử lý I/O response** | Xử lý **response nhận về từ asynchronous I/O request**, rồi **ghi về đúng connection** |

> 🎯 Thread **không bao giờ tự rời CPU**, **trừ khi OS buộc** nó rời. Nó cứ **poll → xử lý request → xử lý I/O response**, lặp mãi.

---

## 4. Mô hình này hợp với tải nào?

### Hợp: NHIỀU I/O, ÍT xử lý

| Loại tải | Mô hình NGINX |
|---|---|
| **Nhiều I/O**, **ít xử lý** | ✅ **Chạy rất nhanh**. Một thread **đủ** gánh phần xử lý, và **đủ** phục vụ **rất rất nhiều connection** |
| **Nhiều xử lý** (nặng CPU) | ❌ **Không hoạt động tốt** |

- Mô hình này **chạy khá nhanh**, đặc biệt **hợp** khi **lượng I/O cần làm nhiều hơn hẳn phần xử lý**.
- Nó hoạt động tốt **chỉ vì**:
  - có **rất nhiều asynchronous request** cần gửi đi,
  - **phần xử lý ít**, nên **một thread là đủ** gánh tải xử lý.
- Nếu phải **xử lý nhiều**, mô hình này **sẽ không ổn**.

### Bộ nhớ: chỉ MỘT thread context

```
   APACHE: 1.000.000 connection ──► 1.000.000 thread context  ──► CẠN MEMORY
   NGINX : 1.000.000 connection ──►         1 thread context  ──► memory GẦN NHƯ KHÔNG ĐỔI
```

- Vì **chỉ có một thread**, nên **chỉ có một thread context**. **Memory bị tiêu tốn** chỉ là **memory của thread đó**.
- Có **1 triệu connection** cũng **không tạo ra 1 triệu thread context**, mà **chỉ một thread context**, ứng với **worker thread duy nhất** của ta.

> So với Apache: ở [bài 06](06-apache-web-server-scalability.md), Apache làm reverse proxy phải **tăng thread pool**, mỗi thread **tốn memory**, và chỉ **scale dọc** được.

---

## 5. Vì sao NGINX scale CỰC TỐT khi làm reverse proxy?

```
  Client ──► NGINX ──► service phía sau ──► NGINX ──► Client
           nhận req    chuyển tiếp (I/O)   nhận resp   trả về (I/O)
           ─────────────────────────────────────────────────────
                     NHIỀU I/O, gần như KHÔNG xử lý
                  = đúng loại tải NGINX sinh ra để gánh
```

- Làm **reverse proxy** thì **không phải xử lý nhiều**. **Việc duy nhất**:
  1. **Nhận request** từ client.
  2. **Chuyển request** tới service khác.
  3. Khi **response từ service về**, **trả response** cho client.
- → **Rất nhiều I/O**, **không nhiều xử lý**.
- Đây là tải **điển hình** của **reverse proxy** hay **load balancer**, và kiến trúc NGINX **hoàn toàn phù hợp** với loại tải đó.

> 🎯 Đó là lý do **NGINX scale cực tốt** khi làm **reverse proxy**.

---

## 6. Với static file thì sao?

| Khía cạnh | Nhận xét |
|---|---|
| **Đọc file bất đồng bộ** | NGINX **cũng phù hợp** cho static file, vì có thể **đọc static file bất đồng bộ**. Nhưng **không cải thiện nhiều**, chỉ **nhỉnh hơn một chút**, vì **không thể xử lý song song quá nhiều** khi **truy cập đĩa** |
| **Cải thiện chính đến từ đâu?** | Từ việc **dùng nhiều cache memory**: lưu phần lớn file đã truy cập vào **cache memory / RAM** của NGINX |
| **So với Apache** | Cách cache này **gần như giống** những gì Apache làm (xem [bài 04](04-apache-web-server-functions.md)) |

---

> **📝 Bổ sung, ngoài bài giảng: những điểm bài giảng đơn giản hóa**
>
> | Bài giảng nói | Thực tế chi tiết hơn |
> |---|---|
> | "Chỉ **một** worker thread" | NGINX chạy **một master process** và **nhiều worker process**, thường **mỗi CPU core một worker** (`worker_processes auto;`). **Mỗi worker là single-threaded** và có **một event loop riêng**, đúng như mô tả trong bài. Nhờ vậy NGINX vẫn dùng hết các core, và số "thread context" bằng **số core**, không bằng số connection |
> | "**Liên tục poll**", "không bao giờ rời CPU" | Worker dùng cơ chế **I/O multiplexing** của OS: **epoll** (Linux), **kqueue** (BSD/macOS). Khi có việc thì nó chạy liên tục không bị block. Khi **hoàn toàn không có sự kiện**, nó **ngủ trong `epoll_wait`** thay vì quay vòng tốn CPU, và được OS **đánh thức** ngay khi có sự kiện |
> | "1 triệu connection chỉ tốn memory của 1 thread" | Không có thêm thread context, nhưng **mỗi connection vẫn tốn một ít memory** cho trạng thái và buffer, cỡ **vài KB**. Con số này **nhỏ hơn rất nhiều** so với stack của một thread (thường cỡ MB), nên vẫn scale tốt hơn hẳn |
> | "Đọc file bất đồng bộ" | Đọc **file trên đĩa** trên Linux thường **không thực sự non-blocking**. NGINX dùng **sendfile** (copy file → socket trong kernel), và từ bản **1.7.11** có **thread pool** (`aio threads`) để đẩy các thao tác đọc đĩa có thể block ra khỏi event loop. Vậy là NGINX cũng có thread pool, nhưng **chỉ cho disk I/O**, không cho từng connection |
> | "Nhiều xử lý thì mô hình không ổn" | Đúng: một tác vụ nặng CPU trong event loop sẽ **chặn mọi connection** của worker đó. Vì vậy NGINX **đẩy phần xử lý nặng** (PHP, Python, Java…) sang **tiến trình khác** (PHP-FPM, app server) và chỉ làm phần I/O. **Node.js** dùng cùng mô hình event loop và cũng gặp đúng giới hạn này, sẽ được so sánh ở các bài sau |
>
> Cùng họ mô hình event-driven: **HAProxy**, **Envoy**, **Node.js** (libuv), **Netty** (Java), **Redis**.

---

## 💡 Ý chính

> - Kiến trúc NGINX là **event-driven**, dùng **asynchronous I/O**. Tới bước client **thiết lập connection** thì **giống hệt Apache**. Khác biệt nằm ở **cách xử lý request**.
> - Apache: **mỗi request một thread từ thread pool**. NGINX: **không có thread pool**, chỉ **một worker thread** xử lý request (vẫn có thread cho việc khác).
> - Worker thread **không bao giờ tự rời CPU** (trừ khi OS buộc) → **không có context switching** → xử lý **nhiều và hiệu quả**.
> - Vòng lặp của thread: **① poll** request mới và I/O response; **② xử lý client request** (nếu cần DB/service/đĩa thì **gửi async I/O request**, **không chờ**); **③ xử lý I/O response**, biết nó thuộc **request nào** và **ghi về đúng connection**.
> - **Hợp với tải nhiều I/O, ít xử lý**; **không hợp** với tải xử lý nặng.
> - **Chỉ một thread context**: **1 triệu connection** cũng không tạo 1 triệu thread context → tiết kiệm memory.
> - → **NGINX scale cực tốt khi làm reverse proxy / load balancer**, vì tải đó là **nhận request → chuyển đi → nhận response → trả về**: **nhiều I/O, ít xử lý**.
> - **Static file**: đọc bất đồng bộ chỉ **nhỉnh hơn một chút** (đĩa không xử lý song song được nhiều). Cải thiện chính đến từ **cache file trong RAM**, **gần như giống Apache**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "Nginx architecture is **even driven**" | **event-driven** | Nghe nhầm |
| "asynchronous **IU**" (xuất hiện nhiều lần) | asynchronous **I/O** | Nghe nhầm "I/O" |
| "it works **exactly same as** Apache" | **exactly the same as** | Thiếu mạo từ |
| "how these requests **that comes**" | requests **that come** | Sai số ít/nhiều |
| "**which is not entirely true because there will be thread** for other activities" | …there will be **threads** for other activities | Sai số ít/nhiều |
| "it gives threads **an impulse chance**" | gives the thread **an ample chance** | Nghe nhầm |
| "it continuously **pulls** for any activities" (xuất hiện nhiều lần) | continuously **polls** | Nghe nhầm "poll" thành "pull" |
| "it **gets that it** reads the stream" | it reads the stream | Nói vấp |
| "it will **ride back** to the connection" | it will **write back** to the connection | Nghe nhầm |
| "a static resource file from the **hard desk**" | from the **hard disk** | Nghe nhầm |
| "**If it that is required**" | **If that is required** | Thừa "it" |
| "It knows **from where to which request** this response belongs to" | It knows **which request** this response belongs to | Nói vấp |
| "**and that where** the response will be delivered" | **and that is where** the response… | Thiếu "is" |
| "**So it's processing basically involves,** So it never leaves **thread CPU**" | Its processing basically involves… It never leaves **the CPU** | Câu bỏ lửng; thừa "thread" |
| "the response **direct received from, a synchronous IU** request" | the responses **received from asynchronous I/O** requests | Nghe nhầm "asynchronous" thành "a synchronous" |
| "**because if lot of** processing has to be done" | because if **a lot of** processing… | Thiếu mạo từ |
| "**Lots and lot of** connections" | **lots and lots of** connections | Sai chính tả thành ngữ |
| "that corresponds to, **are single** worker thread" | corresponds to **our single** worker thread | Nghe nhầm |
| "Because in reverse proxy **there's not much processing has to be done**" | Because in a reverse proxy **not much processing has to be done** | Thừa "there's" |
| "**for that kind of, that kind of** workload" | for that kind of workload | Lặp |
| "suitable for static data files **also, … also**" | suitable for static data files **as well** | Lặp "also" |
| "**disc** access" | **disk** access | Chính tả |
| "we will use lot of **cash** memory … in **cash** memory" | a lot of **cache** memory | Nghe nhầm |
| "which is **almost same as**" | **almost the same as** | Thiếu mạo từ |
| "now we understand from this very clearly, **that why**" | we understand clearly **why** | Thừa "that" |
