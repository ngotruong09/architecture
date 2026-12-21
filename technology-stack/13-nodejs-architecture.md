# Bài 13: Kiến trúc Node.js: Event Loop

> [Bài 12](12-nodejs-intro.md) nói Node.js hợp với tải **I/O-bound** nhờ mô hình **single-threaded, event-driven**, giống [NGINX](08-nginx-architecture.md). Bài này đi vào **kiến trúc bên trong**: **Event Loop** làm gì, **hệ điều hành** làm gì, và vì sao mô hình này **phục vụ được số connection khổng lồ** với **memory rất nhỏ**.

---

## 1. Event Loop: một thread chạy liên tục

- Node.js **bên trong chạy JavaScript engine**, và JavaScript engine có **một Event Loop**. Về cơ bản đó là **một thread duy nhất chạy liên tục**.

| Đặc điểm | Chi tiết |
|---|---|
| **Không bao giờ tự nhả CPU** | Nếu **OS** vì lý do nào đó phải **đưa thread ra khỏi CPU**, OS sẽ làm. Nhưng **tự thread** thì **không bao giờ tự rời CPU** |
| **Lý do duy nhất** để tự rời CPU | Khi **hoàn toàn không có request nào** |
| **Một thread cho mọi request** | Ngoài ra thread **chạy liên tục trên CPU**, và **chỉ một thread** xử lý **tất cả request** |

- **Vẫn có các thread khác**, nhưng các việc sau **đều do Event Loop thread làm**:
  - **xử lý client request đến**,
  - **xử lý callback**,
  - **thực hiện các outgoing call** và **xử lý response** của chúng.

---

## 2. Phân công: Event Loop và Hệ điều hành

```
 ┌──────────────────────── HỆ ĐIỀU HÀNH (OS) ─────────────────────────┐
 │  • Lắng nghe client request đến (incoming)                         │
 │  • Thực thi outgoing call (network) mà Node.js gọi BẤT ĐỒNG BỘ     │
 │  • Truy cập đĩa (vd ghi log) BẤT ĐỒNG BỘ                           │
 │                    ┌─────────────────────┐                         │
 │                    │     OS I/O QUEUE    │                         │
 │                    └──────────┬──────────┘                         │
 └───────────────────────────────┼────────────────────────────────────┘
                                 │ poll
                 ┌───────────────▼────────────────┐       ┌──────────────────┐
                 │       EVENT LOOP THREAD        │ ────► │  CALLBACK QUEUE  │
                 │  (JavaScript engine, 1 thread) │ ◄──── │  (vd setTimeout) │
                 │  chạy code ĐỒNG BỘ             │ poll  └──────────────────┘
                 └────────────────────────────────┘
```

| Ai | Phụ trách |
|---|---|
| **Event Loop** | Mọi **function gọi đồng bộ (synchronous)**: xử lý request, xử lý callback, xử lý response |
| **Hệ điều hành** | **Mọi hoạt động liên quan tới I/O**: **lắng nghe** client request đến; **thực thi outgoing call** mà Node.js gọi **bất đồng bộ**; **truy cập đĩa** (vd Node.js **ghi log**) cũng **bất đồng bộ** |

- Function **gọi đồng bộ** → **Event Loop** xử lý.
- Function Event Loop **gọi bất đồng bộ** → **giao cho OS**, OS **thực thi outgoing call đó bất đồng bộ**.

---

## 3. Request đến được xử lý thế nào?

### Khác các server request-response khác

| | Server request-response khác (Apache, Tomcat…) | Node.js |
|---|---|---|
| Request đến **trước tiên do OS xử lý** | ✓ (như **gần như mọi server**) | ✓ |
| Mỗi client request | **Cấp / spawn một thread** | **KHÔNG spawn thread nào** |
| Biết có request mới bằng cách nào | Thread được giao request | **Event Loop đang chạy sẵn** **liên tục poll OS I/O Queue** |

### Vòng xử lý của Event Loop

```
   ┌─► ① POLL OS I/O QUEUE ──► có client request mới?
   │        └─ có ──► ② CHẠY request ĐỒNG BỘ
   │                     ├─ gặp lời gọi async trong JS (vd setTimeout)
   │                     │     ──► đẩy vào CALLBACK QUEUE
   │                     └─ cần external call / disk
   │                           ──► giao OS (ASYNC), KHÔNG CHỜ
   │
   │   ③ POLL CALLBACK QUEUE ──► có callback cần chạy? ──► chạy nó
   │
   │   ④ POLL OS I/O QUEUE ──► có response của outgoing call?
   │        └─ có ──► xử lý response ĐỒNG BỘ ──► GHI response ra OS I/O
   │                                               ──► về đúng network channel
   └────────────────────────── lặp lại liên tục ───────────────────────────┘
```

1. Có client request đến → Event Loop **lấy request** và **thực thi nó đồng bộ**.
2. Trong lúc thực thi, nếu **code JavaScript** mà Event Loop đang chạy cho request này có **lời gọi bất đồng bộ**, thì lời gọi đó được **đưa vào callback queue**.
   - Ví dụ **`setTimeout`**: function **rất phổ biến** trong JavaScript, được **thực thi bất đồng bộ** **sau một khoảng thời gian nhất định**.
   - **Mọi callback như vậy**, tức callback **phải chạy sau một khoảng thời gian**, đều được **đưa vào callback queue**.
3. Khi đã **chạy xong một số request**, Node.js **poll callback queue**. Thấy **callback cần chạy** thì **chạy nó**.
4. Chạy xong callback, nó lại **poll client request đến**. Có request thì lại **chạy đồng bộ**; có callback phát sinh thì lại **đưa vào callback queue**.

---

## 4. External call: BẮT BUỘC bất đồng bộ

### Gọi ĐỒNG BỘ → chặn Event Loop

```
   Event Loop ──► external call ĐỒNG BỘ ──► ⛔ CHỜ...
                  (Event Loop không làm gì khác được, có thể bị buộc RỜI CPU)
                  → MỌI request khác đều phải đợi
```

- Giả sử logic của một client request **cần gọi external call**.
- Nếu external call đó được **gọi đồng bộ**, Event Loop **không làm gì khác** mà **thực thi nó đồng bộ**. Việc này **có thể chặn (block) Event Loop** và **có thể buộc nó phải rời CPU**.

### Nguyên tắc

> 🎯 Khi gọi external call trong Node.js, **luôn gọi bất đồng bộ**. Đó là **toàn bộ mục đích** của việc dùng Node.js: **mọi I/O** đều phải **làm được bất đồng bộ**.
> **Nếu không thể làm bất đồng bộ** → **không nên dùng Node.js**.

### Gọi BẤT ĐỒNG BỘ → giao cho OS

1. External call cần **thực thi bất đồng bộ** → **yêu cầu gọi** được **giao cho OS**.
2. **OS lo việc thực hiện network call** ra bên ngoài.
3. Event Loop **định kỳ poll OS I/O Queue** để xem **đã có response** cho outgoing network call chưa.

---

## 5. Event Loop poll được gì từ OS I/O Queue?

| # | Thứ poll được | Xử lý |
|---|---|---|
| ① | **Client request đến** (incoming) | Chạy request **đồng bộ** |
| ② | **Response cho outgoing network call** | Ví dụ response từ **một external service** đã về và **nằm trong buffer của OS**. Khi poll, OS **báo rằng đã có response** → Event Loop **lấy response**, **xử lý đồng bộ** |

### Trả response về client

- **Hoàn tất request** → Event Loop **ghi response lại vào OS I/O**.
- Response đi về **đúng network channel** mà **request ban đầu đến từ đó**.

### Theo dõi (tracking) request

- Event Loop **lưu toàn bộ thông tin theo dõi**:
  - **đoạn code** nó đang chạy **thuộc request nào**,
  - **callback** nó đang chạy **cuối cùng gắn với request nào**.

---

## 6. Điểm cốt lõi: MỌI I/O đều BẤT ĐỒNG BỘ

```
   Event Loop gặp việc cần làm bất đồng bộ
        │
        ▼
   ĐƯA VÀO QUEUE  ──►  chuyển NGAY sang việc tiếp theo (lấy từ queue khác bằng poll)
        │
   Các loại việc được queue:
   • outgoing network call
   • disk access
   • callback
        │
   Có response về (sau disk access / network call)
        ▼
   chạy code cần chạy sau response ──► request xong ──► GHI về network channel ──► client
```

- **Bất kỳ I/O nào** ở đây **đều diễn ra bất đồng bộ**.
- **Ngay khi** Event Loop thấy **có việc cần làm bất đồng bộ**, việc đó được **đưa vào một queue nào đó**. Rồi Event Loop **làm tiếp việc kế tiếp**, lấy từ **queue khác** bằng **polling**.
- Nó **liên tục poll**, và **queue công việc + callback**:
  - **queue** việc như **outgoing network call**,
  - **queue** việc **truy cập đĩa**.
- **Có response về** → **chạy phần code cần chạy** sau khi có kết quả (sau **disk access** hoặc **outgoing network call**).
- **Request xong** → **ghi ngược về network channel** mà request đến từ đó → **response trả về client**.

### Với client: vẫn là request-response

| Góc nhìn | Mô hình |
|---|---|
| **Client** | Vẫn **giống mô hình request-response** |
| **Bên trong Node.js** | **Mọi request** được xử lý **bất đồng bộ** |

---

## 7. Vì sao mô hình này nhanh và tiết kiệm?

```
 Thread CHẠY LIÊN TỤC, không nhả CPU
        │
        ├──► GẦN NHƯ KHÔNG context switching ──► tăng tốc xử lý RẤT NHIỀU
        │
        └──► CHỈ 1 thread context ──► memory overhead RẤT NHỎ
                                       ──► giữ được RẤT RẤT NHIỀU connection
```

- Xử lý mọi request **bất đồng bộ** cho phép **single thread chạy liên tục**, **không nhả CPU**:
  - **giảm tối đa context switching**,
  - **tăng tốc xử lý rất nhiều**.
- Thread chạy liên tục thì **liên tục nhận việc từ client**, nên **giữ được rất rất nhiều connection**, vì **memory overhead** để duy trì **chỉ một thread** là **rất nhỏ**.
- Thread này **làm việc liên tục**, xử lý **nhiều request cùng lúc**.

### Hai lợi ích chính

| # | Lợi ích |
|---|---|
| ① | **Phục vụ request cho số lượng client khổng lồ**, **giữ rất rất nhiều connection** |
| ② | **Memory footprint rất nhỏ**: mọi thứ chạy trên **một thread** → chỉ **một thread context** chiếm memory |

- **Tất nhiên** vẫn cần memory cho **các stack đang duy trì**, nhưng nhìn chung ta đã **loại bỏ nhu cầu có rất nhiều thread context**.

```
   1 triệu connection + spawn 1 thread / connection ──► HÀNG TRIỆU thread context
                                                       ──► KHÔNG VỪA memory ❌
   1 triệu connection + Node.js Event Loop           ──► 1 thread context ✅
```

> Xem thêm: [CPU latency (context switching)](../system-performance/14-cpu-latency.md), so sánh với [Apache thread-per-connection](05-apache-web-server-architecture.md).

---

## 8. Giới hạn: chỉ hiệu quả khi công việc CHỦ YẾU LÀ I/O

| Công việc mỗi request | Kết quả |
|---|---|
| **Chủ yếu I/O** | Event Loop **nhận request → queue với OS dạng async request → chuyển sang client request tiếp theo**. Client request **không bị chặn lâu**. Chu trình **lặp liên tục, rất hiệu quả** |
| **Tính toán nhiều** | Event Loop làm phép tính đó **đồng bộ** → client request **bị chặn trong thời gian dài** |

> 🎯 Điều **luôn phải nhớ**: Node.js xử lý **số connection lớn rất tốt** khi **phần lớn công việc là bất đồng bộ**.

---

> **📝 Bổ sung, ngoài bài giảng: Event Loop thực tế chi tiết hơn**
>
> **Các phase của event loop (libuv).** "Callback queue" trong bài giảng là cách nói gộp. Thực tế mỗi vòng lặp đi qua các **phase**, mỗi phase có queue riêng:
>
> | Phase | Chạy gì |
> |---|---|
> | **timers** | Callback của `setTimeout`, `setInterval` đã đến hạn |
> | **pending callbacks** | Một số callback I/O bị hoãn từ vòng trước |
> | **poll** | Lấy **sự kiện I/O mới** (request đến, response về, dữ liệu socket) và chạy callback của chúng. **Nếu không có việc gì**, event loop **ngủ ở đây** (epoll_wait), đúng với "chỉ rời CPU khi hoàn toàn không có request" |
> | **check** | Callback của `setImmediate` |
> | **close callbacks** | Vd `socket.on('close')` |
>
> Ngoài ra còn **microtask queue**: `process.nextTick` và **Promise** (`.then`, `await`). Queue này được **chạy hết sau mỗi callback**, trước khi chuyển tiếp.
>
> **Disk I/O.** Network I/O dùng cơ chế non-blocking thật của OS (epoll/kqueue/IOCP). Còn **đọc/ghi file** thì được **libuv thread pool** (mặc định 4 thread) làm hộ, vì nhiều OS không có async file I/O dùng được. Với Event Loop thì vẫn là "bất đồng bộ", đúng như bài giảng.
>
> **Ví dụ "gọi đồng bộ chặn Event Loop":** `fs.readFileSync`, `child_process.execSync`, `crypto.pbkdf2Sync`, vòng lặp tính toán lớn, `JSON.parse` một payload hàng chục MB, regex bị **catastrophic backtracking (ReDoS)**. Trong production nên **đo event loop lag** (vd `perf_hooks.monitorEventLoopDelay`) để phát hiện code chặn loop.
>
> **Dùng hết nhiều core.** Một Event Loop chỉ dùng **một core**. Để tận dụng cả máy: chạy **nhiều process** (module `cluster`, PM2, hoặc nhiều container/pod), tương tự **mỗi core một worker** của NGINX.

---

## 💡 Ý chính

> - Node.js chạy **JavaScript engine** có **Event Loop**: **một thread chạy liên tục**, **không tự nhả CPU** (OS có thể buộc), chỉ rời CPU khi **hoàn toàn không có request**. Vẫn có thread khác, nhưng **xử lý request, callback, outgoing call và response** đều do **Event Loop** làm.
> - **OS** lo **mọi I/O**: **lắng nghe request đến**, **thực thi outgoing call bất đồng bộ**, **truy cập đĩa** (vd ghi log). Function **đồng bộ** → Event Loop chạy; function **bất đồng bộ** → giao OS.
> - **Không spawn thread cho mỗi request** (khác các server request-response khác). Event Loop **liên tục poll OS I/O Queue** để biết **request mới** và **response của outgoing call**.
> - Request được **chạy đồng bộ**; lời gọi async trong JS (vd **`setTimeout`**) → **callback queue**; Event Loop **poll callback queue** để chạy callback.
> - **External call phải luôn bất đồng bộ**: gọi đồng bộ sẽ **chặn Event Loop**. **Không làm I/O bất đồng bộ được → không nên dùng Node.js**.
> - Response về → **xử lý đồng bộ** → **ghi về đúng network channel**. Event Loop **theo dõi** code/callback **thuộc request nào**. Với client, vẫn là **request-response**.
> - **Lợi ích**: thread chạy liên tục → **giảm tối đa context switching**, **rất nhanh**; **chỉ một thread context** → **memory footprint nhỏ**, giữ **rất rất nhiều connection** (1 triệu connection mà mỗi cái một thread thì **không vừa memory**).
> - **Giới hạn**: chỉ hiệu quả khi công việc **chủ yếu là I/O**. **Tính toán nhiều** → chạy đồng bộ → **chặn client request lâu**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**The only reason this will choose** to vacate CPU" | The only reason **it will choose** to vacate the CPU | Dùng sai đại từ |
| "**The rest, all the activities that happens** which are related to IO" | **All the other activities** related to **I/O** | Lủng củng, sai số ít/nhiều |
| "**So this, these blue boxes**, they kind of indicate operating system responsibilities" | (diễn giải thành bảng phân công OS) | Lời chỉ vào hình |
| "**disc** access" | **disk** access | Chính tả |
| "which constantly **pulls** operating system IO Queue" / "periodically **pull**" | constantly **polls** | Nghe nhầm |
| "**So all such callbacks, or all such callbacks**" | All such callbacks | Lặp |
| "**So they'll be put into callback queue like this.**" | (bỏ) | Lời chỉ vào hình |
| "it can **pull** these callbacks" | it can **poll** these callbacks | Nghe nhầm |
| "Event Loop will do **nothing, but it will execute** that synchronously" | Event Loop will do **nothing but execute** it synchronously | Sai dấu câu, làm sai nghĩa |
| "to see **if we get, if we have got,** any response" | to see **if we have received** any response | Nói vấp |
| "**So what all it is polling?** … **And what all can it get** from here?" | **What is it polling?** … **What can it get** from here? | Văn nói Ấn Độ ("what all") |
| "**So let's say some service, so some call** that we have made to an external service" | Say a call we made to an external service… | Nói vấp |
| "we can process that response **back**" | we can process that response | Thừa "back" |
| "**which particular code that it is executing belongs to, which particular request**" | **which request** the code it is executing belongs to | Sai trật tự |
| "**So it maintains all that, all that information.**" | It maintains all that information. | Lặp |
| "**It cues** the work and callback" | It **queues** the work and callbacks | Nghe nhầm |
| "after the response **has been updated**" | after the response **has been received** | Dùng sai từ |
| "it will **ride back** on the network channels" | it will **write back** to the network channel | Nghe nhầm |
| "**like a request response model only**" | **just a request-response model** | Văn nói Ấn Độ |
| "which minimizes any **contact switching**" | **context switching** | Nghe nhầm |
| "very little **memory override**" | very little **memory overhead** | Nghe nhầm |
| "**it queues it up, for some, it queues it** with operating system" | it queues it with the operating system as an async request | Nói vấp |
| "It allows you to **serve request, serve requests, with huge, for huge number** of clients" | It allows you to **serve requests for a huge number** of clients | Nói vấp |
| "only one thread **contacts**" / "lots of thread **contacts**" / "millions of thread **contacts**" | thread **context(s)** | Nghe nhầm |
| "if we have **million** connections" | **a million** connections | Thiếu mạo từ |
| "**which will, we will not be able to fit** into our memory" | **which we will not be able to fit** into memory | Nói vấp |
| "when **the most of** the work is asynchronous" | when **most of** the work is asynchronous | Thừa mạo từ |
