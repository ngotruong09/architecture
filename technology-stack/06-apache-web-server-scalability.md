# Bài 06: Khả năng scale của Apache Web Server

> Nối tiếp [kiến trúc Apache](05-apache-web-server-architecture.md): khi quá tải, Apache cạn **CPU** hoặc **memory**. Bài này xem điều đó **ảnh hưởng thế nào tới khả năng scale** của Apache. Câu trả lời: **phụ thuộc vào cách dùng Apache**.

---

## 1. Hai cách dùng Apache Web Server

```
 CÁCH ①: APACHE LÀ WEB SERVER                CÁCH ②: APACHE LÀ REVERSE PROXY LB

                     ┌──► Apache                                    ┌──► Web server
 Clients ──► LB ─────┼──► Apache             Clients ──► APACHE ─────┼──► Web server
  (reverse proxy LB, └──► Apache                     (reverse proxy  └──► Web server
   công cụ khác, bàn sau)                             load balancer)
```

| # | Cách dùng | Mô tả |
|---|---|---|
| ① | **Apache là web server** | Apache **được đặt sau** một **reverse proxy load balancer**, có thể là **công cụ khác** (sẽ bàn sau). LB **gửi request tới Apache** |
| ② | **Apache là reverse proxy load balancer** | **Chính Apache** làm reverse proxy LB, **gửi proxy request tới các web server khác** |

---

## 2. Cách ①: Apache là WEB SERVER → scale tốt (scale ngang)

### Tài nguyên nào cạn?

- Apache có thể được dùng để phục vụ **static content**, **dynamic content**, hoặc **kết hợp cả hai**.
- **Dù là trường hợp nào**, khi **tăng số request** tới Apache, nó sẽ **hết CPU** hoặc **hết memory**, tùy **bản chất của request**:

| Bản chất request | Tài nguyên cạn trước | Vì sao |
|---|---|---|
| Cần **nhiều CPU** | **CPU** | Xử lý nhiều |
| Cần **nhiều memory** | **Memory** | Vì **xử lý nhiều**, **hoặc** cần memory để **cache static content** |

### Giải pháp: thêm node Apache

```
          tải tăng ──► thiếu CPU / memory
                             │
                             ▼
   ┌────────┐   ┌────────┐   ┌────────┐   ┌────────┐
   │ Apache │ + │ Apache │ + │ Apache │ + │ Apache │ + ...  ◄── THÊM NODE
   └────────┘   └────────┘   └────────┘   └────────┘
     mỗi node thêm vào = thêm CPU + thêm MEMORY
```

- Khi **thiếu tài nguyên**, ta có thể **thêm node Apache Web Server**.
- **Thêm node** → có **thêm CPU, thêm memory**.
- → Đây là cách **scale Apache khi dùng làm web server**, cho **dynamic content** hay **static content** đều được.

> Xem thêm: [vertical vs horizontal scaling](../scalability/02-vertical-vs-horizontal-scaling.md).

---

## 3. Cách ②: Apache là REVERSE PROXY → scale KÉM

### Apache làm gì khi là reverse proxy?

```
  Client ──► Apache ──► chọn 1 backend web server ──► gửi request
               │
               │   THREAD BỊ BLOCK trong suốt thời gian chờ ⏳
               │
  Client ◄── Apache ◄────────────── response từ backend
            (trả lại ĐÚNG response nhận được)
```

1. Khi làm reverse proxy, Apache **không phải xử lý nhiều**. Phần xử lý cho mỗi request **rất hạn chế**.
2. Request đến → Apache **gửi request tới một backend web server**, **chọn bất kỳ** server nào trong số đó.
3. **Thread bị block** trong suốt khoảng thời gian đó, **cho tới khi backend trả response**.
4. Khi response về, Apache **gửi lại đúng response** nhận được từ backend cho client.
5. → Như vậy Apache **hoạt động như một reverse proxy**.

### Vấn đề: tải dồn hết vào MEMORY

| Tài nguyên | Mức tải khi làm reverse proxy |
|---|---|
| **CPU** | **Không nhiều** |
| **Memory** | **Toàn bộ tải nằm ở đây** |

Chuỗi nguyên nhân:

```
 Làm reverse proxy ──► RẤT NHIỀU client connection đổ về Apache
                            │
                            ▼
              Mỗi client cần 1 THREAD ──► phải TĂNG THREAD POOL
                            │
                            ▼
              Mỗi thread tốn 1 ít memory ──► TỐN THÊM MEMORY
                            │
                            ▼
      Cách DUY NHẤT để scale = SCALE DỌC (vertical): tăng memory trên 1 server
                            │
                            ▼
          Đắt đỏ, có khi KHÔNG KHẢ THI, có khi KHÔNG hiệu quả chi phí
```

- Làm reverse proxy thì sẽ có **rất nhiều client connection** đổ về Apache.
- Apache phải **tăng thread pool**, vì phải **tạo một thread cho mỗi client**.
- **Tăng kích thước thread pool** → **tiêu tốn thêm memory**, vì **mỗi thread chiếm một ít memory**.

### Vì sao đây là thiết kế KHÔNG tốt?

- **Cách duy nhất** để scale Apache khi làm reverse proxy là **scale dọc (vertically)**: tăng **memory trên một server duy nhất**.
- Việc này có thể **rất tốn kém**:
  - Trang bị **memory cực lớn** trên **một server**, **đôi khi không khả thi**.
  - **Đôi khi đơn giản là không hiệu quả về chi phí**.
- → Khi xử lý **số lượng connection cực lớn**, ta phải **tìm giải pháp khác**, giải pháp **tận dụng memory một cách tối ưu**.

---

## 4. Kết luận: Apache mạnh ở đâu?

| Nhu cầu | Đánh giá Apache |
|---|---|
| **Web server sinh dynamic webpage** | ⭐ **Lựa chọn tuyệt vời** |
| **Reverse proxy** cho **số connection cực lớn** | ⚠ **Không tốt**, nên tìm giải pháp khác |

- Nếu chỉ cần **một web server** và phải **sinh dynamic webpage**, Apache Web Server là **lựa chọn tuyệt vời**.
- Đây là một **web server nhẹ (lightweight)**, nơi ta có thể dùng script **Perl**, **PHP** hoặc **Python** để **sinh dynamic webpage**.
- **Ngay cả ngày nay**, trong ngành Apache **vẫn được dùng rất rộng rãi** để **sinh dynamic webpage viết bằng PHP**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **"Giải pháp khác" tận dụng memory tối ưu** chính là các server theo mô hình **event-driven / non-blocking I/O**, tiêu biểu là **Nginx**, cũng như **HAProxy**, **Envoy**. Thay vì **mỗi connection một thread bị block** khi chờ backend, **một số ít worker** dùng **event loop** (epoll/kqueue) để quản lý **hàng chục nghìn connection** cùng lúc. Mỗi connection chỉ tốn vài KB trạng thái thay vì cả một thread stack.
>
> **Vì sao bài giảng nói reverse proxy chỉ scale dọc được?** Reverse proxy là **điểm vào (entry point)** của hệ thống: client cần **một địa chỉ** để gọi. Muốn có **nhiều** reverse proxy song song thì lại cần **thứ gì đó đứng trước** chúng, như **DNS load balancing**, **L4 load balancer** hay **anycast IP**, kèm thêm độ phức tạp. Vì vậy, với cùng một tầng proxy, ta muốn **mỗi node chịu được càng nhiều connection càng tốt**. Xem [DNS load balancing](../scalability/29-dns-load-balancing.md), [hardware vs software LB](../scalability/27-hardware-vs-software-load-balancers.md).
>
> **MPM event** của Apache 2.4 giúp **keep-alive connection đang rảnh** không chiếm worker thread (xem [bài 05](05-apache-web-server-architecture.md)). Nhưng **trong lúc proxy chờ backend trả lời**, worker thread **vẫn bị giữ**. Vì vậy nhược điểm cốt lõi khi làm reverse proxy với nhiều request chậm **vẫn còn**.
>
> **Mô hình phổ biến trong thực tế:** **Nginx** (reverse proxy, TLS termination, static content, caching) đứng trước → các node **Apache + PHP** (hoặc PHP-FPM) sinh dynamic content, đúng như **cách ①** ở trên.

---

## 💡 Ý chính

> - Khả năng scale của Apache **phụ thuộc vào cách dùng**: ① làm **web server** (đặt sau một reverse proxy LB khác) hoặc ② **chính nó làm reverse proxy LB**.
> - **① Làm web server** (static, dynamic hay cả hai): tăng tải sẽ **hết CPU** (request nặng CPU) hoặc **hết memory** (xử lý nhiều hoặc cache static content). Giải pháp: **thêm node Apache**, có thêm CPU và memory → **scale ngang tốt**.
> - **② Làm reverse proxy**: xử lý **rất ít**, **CPU tải nhẹ**, nhưng **thread bị block** cho tới khi backend trả response. **Nhiều connection** → **mỗi client một thread** → **tăng thread pool** → **tốn memory**. Cách **duy nhất** để scale là **scale dọc memory** trên **một server**: **đắt**, có khi **không khả thi** hoặc **không hiệu quả chi phí** → **thiết kế không tốt**; với **số connection cực lớn** cần **giải pháp tận dụng memory tối ưu** hơn.
> - **Kết luận**: Apache là **lựa chọn tuyệt vời**, **nhẹ**, khi cần **web server sinh dynamic webpage** bằng **Perl / PHP / Python**. Ngày nay vẫn được dùng **rất rộng rãi** cho **trang PHP**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "it itself can be **made as** a reverse proxy load balancer" | it can itself **act as** a reverse proxy load balancer | Dùng từ chưa đúng |
| "Now, **whatever is the case**" | **Whatever the case** | Văn nói |
| "In either case, if there is a shortage of **memory**" | if there is a shortage of **CPU or memory** | Ngữ cảnh nói "either case" (CPU hoặc memory), nói thiếu |
| "**It can select any, choose any of those** and it'll send the request … **and it will get, the thread will get blocked**" | It chooses one of them, sends the request, and **the thread gets blocked** | Nói vấp, lặp |
| "until the **responses returned**" | until the **response is returned** | Nghe nhầm, thiếu động từ |
| "**so** there is not much of CPU load" | there is not much CPU load | Thừa "so", "of" |
| "because if there are lots of connections that Apache is handling. **Right, if it is acting as a reverse proxy, then there will be lot of connections that will, client connection that will come**" | because, as a reverse proxy, **a lot of client connections will come to** Apache | Câu bỏ lửng, nói vấp |
| "Increasing, having very very large memory … **sometimes it is not just cost effective**" | Having a very large memory in one server … **sometimes it is simply not cost-effective** | Nói vấp, sai trật tự |
| "**which, where** we can make use of **Pearl**" | **where** we can make use of **Perl** | Nói vấp; sai chính tả tên ngôn ngữ |
