# Bài 12: Giới thiệu Node.js: JavaScript phía server

> Như đã nói ở [bài 03](03-web-platform-products-roadmap.md), **so sánh Jetty với Node.js** là **quyết định chính** khi chọn cách phục vụ dynamic content. Bài này giới thiệu **Node.js**: **vì sao** dùng JavaScript engine phía server, **khi nào** Node.js là lựa chọn tốt, và lợi thế **JSON xuyên suốt**.

---

## 1. JavaScript: từ browser lên server

| Nơi chạy | Vai trò của JavaScript |
|---|---|
| **Browser** | Cung cấp **tính tương tác (interactivity)**, như mọi người đều biết |
| **Server** | Chạy trong **Node.js**, một **HTTP server**. Node.js **dùng JavaScript engine bên trong** để **xử lý request** |

---

## 2. Vì sao dùng JavaScript engine phía server?

### JavaScript engine được thiết kế để xử lý NHIỀU I/O BẤT ĐỒNG BỘ

```
   BROWSER (phía client)
   ┌─────────────────────────────────────────────────┐
   │  JavaScript ──► gọi server ──► lấy dữ liệu      │
   │      │                                          │
   │      └─► âm thầm (behind the scenes) render     │
   │          trang, gọi server RẤT NHIỀU LẦN        │
   │          = rất nhiều ASYNC I/O, xử lý HIỆU QUẢ  │
   └─────────────────────────────────────────────────┘
```

- **Câu trả lời**: JavaScript engine **được thiết kế để xử lý rất nhiều I/O request một cách bất đồng bộ**.
- Mọi tương tác ta thấy trên trang: JavaScript **gọi server**, **lấy dữ liệu**, rồi **âm thầm render trang**, và nó **gọi server rất nhiều lần**.
- Tức là JavaScript **làm rất nhiều asynchronous I/O phía sau**, và làm **rất hiệu quả**.

### Áp dụng cùng ý tưởng cho phía server

```
   WEB APP phía server, công việc CHỦ YẾU là:
   ┌──────────┐   I/O   ┌──────────┐
   │ Web app  │ ──────► │ Service  │
   │          │ ──────► │ Database │
   └──────────┘         └──────────┘
   Nếu I/O xử lý được BẤT ĐỒNG BỘ ──► xử lý được RẤT NHIỀU CONNECTION
```

- Hãy hình dung **phía server cũng có loại request tương tự**: **phần lớn công việc** của web application là **xử lý I/O request** tới **service** hoặc **database**.
- Nếu vậy, **tất cả những gì web app phải làm** là **xử lý I/O request**.
- Nếu các I/O request này **được xử lý bất đồng bộ**, ta có cơ hội **xử lý số lượng connection rất lớn**.
- Ta sẽ thấy **vì sao kiến trúc Node.js** cho phép **xử lý số lượng connection lớn** (bài sau).

---

## 3. Điều kiện duy nhất: request phải I/O-BOUND, không CPU-BOUND

| Loại request | Đặc điểm | Node.js? |
|---|---|---|
| **I/O-bound** | **Rất ít tính toán**, **phần lớn thời gian** dành cho **gọi database** hoặc **gọi service** | ✅ **Lựa chọn xuất sắc**: xử lý được **số connection rất lớn** |
| **CPU-bound** | Mỗi request **buộc Node.js tính toán nhiều** | ❌ **Không phải lựa chọn tốt** |

- **Yêu cầu duy nhất**: request phải **I/O-bound**, **không được CPU-bound**, nghĩa là **mỗi request không được bắt Node.js tính toán nhiều**.

---

## 4. Giống mô hình event-driven của NGINX

```
   NGINX (bài 08)                           NODE.JS
   ────────────────                         ────────────────────────────────
   • Single thread                          • Single thread (JavaScript engine)
   • Event-driven                           • Event-driven
   • Asynchronous I/O                       • Asynchronous I/O
   • Không context switching, tiết kiệm RAM • Không context switching, tiết kiệm RAM
                                            + THÊM: thực thi BẤT ĐỒNG BỘ
                                              (asynchronous callbacks của JavaScript)
```

- Bài sau sẽ xem **mô hình single-threaded** của **JavaScript engine** bên trong Node.js **tránh context switching** và **tiết kiệm memory** thế nào.
- **Mô hình event-driven bất đồng bộ** này ta **đã gặp ở NGINX reverse proxy** ([bài 08](08-nginx-architecture.md)). JavaScript engine **dùng cách tương tự**.
- **Khác biệt duy nhất**: Node.js **còn phải thực thi bất đồng bộ**. Như ta biết, trong JavaScript có thể dùng **rất nhiều asynchronous callback**, đó là phần **Node.js xử lý thêm**.
- **Ngoài ra**, nó **gần như giống** mô hình event-driven của NGINX.

> Bài tiếp theo sẽ xem **kiến trúc Node.js** và mọi thứ sẽ **rõ hơn**.

> Xem thêm: [CPU latency (context switching)](../system-performance/14-cpu-latency.md).

---

## 5. Lợi thế: JSON xuyên suốt, không cần chuyển đổi

```
   BROWSER  ◄── JSON ──►  WEB APP (Node.js)  ◄── JSON ──►  DATABASE (MongoDB)
   (JavaScript)           (JavaScript engine)               (hỗ trợ JSON)

   ─────────── END-TO-END: KHÔNG CẦN TRANSFORMATION ───────────
```

- Vì dùng **JavaScript engine** và **Node.js** phía server, **định dạng cấu trúc dữ liệu gốc (native)** phía server là **JSON**.

| Tầng | Định dạng |
|---|---|
| **Browser** | Vốn **làm việc với JSON** |
| **Web application** (Node.js) | **Hỗ trợ JSON** |
| **Database**, ví dụ **MongoDB** | **Hỗ trợ JSON** |

- → Có cơ hội **truyền message mà không cần chuyển đổi (transformation)**.
- **Từ đầu đến cuối**, từ **browser** đến **database**, message có thể **truyền và trao đổi ở dạng JSON**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Thành phần bên trong Node.js:**
>
> | Thành phần | Vai trò |
> |---|---|
> | **V8** | JavaScript engine của Google (cũng dùng trong Chrome), biên dịch JS thành mã máy (JIT) |
> | **libuv** | Thư viện C cung cấp **event loop** và **asynchronous I/O** đa nền tảng (dùng epoll/kqueue/IOCP) |
> | **libuv thread pool** | Mặc định **4 thread**, dùng cho các thao tác **không có API bất đồng bộ thật** ở OS: đọc/ghi file, DNS lookup, một số hàm crypto, nén zlib |
>
> → "Single-threaded" ở đây nghĩa là **code JavaScript của ta chạy trên một thread**. Bản thân Node.js vẫn có vài thread phụ, giống ghi chú về NGINX ở [bài 08](08-nginx-architecture.md).
>
> **Khi buộc phải làm việc nặng CPU trong Node.js:**
> - **`worker_threads`**: chạy JS trên thread riêng.
> - **Child process / cluster**: chạy nhiều process, thường **mỗi core một process**, hoặc dùng PM2, hoặc để **Kubernetes chạy nhiều pod**.
> - **Đẩy sang service khác** viết bằng ngôn ngữ phù hợp hơn (Java, Go, Rust), hoặc dùng **hàng đợi job**.
>
> **Từ callback đến async/await:** JavaScript hiện đại dùng **Promise** và **`async`/`await`**, nên code bất đồng bộ đọc như code tuần tự, tránh "callback hell".
>
> **Về "JSON end-to-end":**
> - Đây là ý tưởng của các stack **MEAN / MERN**: **M**ongoDB, **E**xpress, **A**ngular hoặc **R**eact, **N**ode.js.
> - MongoDB thực tế lưu dạng **BSON** (JSON nhị phân, thêm kiểu dữ liệu như Date, ObjectId). Driver chuyển đổi trong suốt.
> - Dù không phải "transform" định dạng, vẫn **nên validate** dữ liệu ở biên (vd **JSON Schema**, **Zod**), và **không đẩy thẳng** object từ client vào database (nguy cơ **NoSQL injection**, mass assignment).
> - **TypeScript** thường được dùng để có kiểu dữ liệu chung giữa frontend và backend.
>
> **Các runtime JavaScript khác:** **Deno**, **Bun**. Framework phổ biến trên Node.js: **Express**, **Fastify**, **NestJS**.

---

## 💡 Ý chính

> - **JavaScript** dùng trong **browser** để tạo tương tác, và dùng cả **phía server** trong **Node.js**, một **HTTP server** dùng **JavaScript engine** bên trong để xử lý request.
> - **Vì sao dùng JavaScript engine phía server?** Vì nó **được thiết kế để xử lý rất nhiều I/O bất đồng bộ một cách hiệu quả** (như trong browser: gọi server, lấy dữ liệu, render trang phía sau).
> - Nếu web app phía server **chủ yếu làm I/O** (gọi **service / database**) và I/O được **xử lý bất đồng bộ**, ta xử lý được **số connection rất lớn**.
> - **Điều kiện duy nhất**: request phải **I/O-bound**, **không CPU-bound**. Tính toán nhiều → Node.js **không phải lựa chọn tốt**. Chủ yếu chờ DB/service → Node.js là **lựa chọn xuất sắc**.
> - Mô hình **single-threaded, event-driven, bất đồng bộ** giống **NGINX**: **tránh context switching**, **tiết kiệm memory**. Node.js **thêm** phần **thực thi bất đồng bộ** (**asynchronous callbacks**).
> - **JSON là định dạng gốc** phía server. **Browser, web app (Node.js), database (MongoDB)** đều dùng JSON → **truyền message end-to-end không cần chuyển đổi**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**node.js**" | **Node.js** | Viết đúng tên sản phẩm |
| "**IO**" (xuất hiện nhiều lần) | **I/O** | Cách viết chuẩn |
| "designed to handle, **lot of** IO requests" / "make **lot of** calls" / "do **lot of** computations" | **a lot of** | Thiếu mạo từ |
| "**So it handles lot of asyn... It does lot of** asynchronous IO" | It does **a lot of** asynchronous I/O | Nói vấp, câu bỏ dở |
| "if we have **same kind** of request" | **the same kind** of request | Thiếu mạo từ |
| "where **the most of** the work … **is is** to handle IO requests" | where **most of** the work … **is** to handle I/O requests | Thừa mạo từ; lặp "is" |
| "the request should be IO bound and **they** should not be CPU bound" | **requests** should be I/O-bound and should not be CPU-bound | Sai số ít/nhiều |
| "if requests are mostly IO bound, **that** very little computation is required" | …mostly I/O-bound, **so** very little computation is required | Dùng sai liên từ |
| "**either** making call to a database, **or either** making call to a service" | **either making a call** to a database **or** to a service | Lặp "either", thiếu mạo từ |
| "avoids **contact switching**" | avoids **context switching** | Nghe nhầm |
| "So similar thing is used by JavaScript engine, **as well**" | A similar **approach** is used by the JavaScript engine as well | Thiếu mạo từ |
| "So if you remember JavaScript**,** we can do a lot of asynchronous callbacks" | If you remember, **in JavaScript** we can do… | Thiếu giới từ |
| "**because** now we are using JavaScript engine and node.js on server side. **So** the native data structure…" | **Because** we now use … on the server side, the native data structure… | Câu bị ngắt sai |
| "if you use **mongoDB**" | **MongoDB** | Viết đúng tên sản phẩm |
| "and browser **anywhere, again** works with JSON format" | and the browser **anyway** works with JSON format | Nghe nhầm |
