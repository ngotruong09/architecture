# Bài 04: Apache Web Server: 3 chức năng chính

> Sản phẩm đầu tiên trong [lộ trình web applications](03-web-platform-products-roadmap.md): **Apache Web Server**. Bài này xem **Apache làm được gì**, hay **ta làm được gì nhờ Apache**, cùng **giới hạn** của từng chức năng.

---

## 1. Ba chức năng chính

```
                       APACHE WEB SERVER
                              │
        ┌─────────────────────┼──────────────────────────┐
        ▼                     ▼                          ▼
 ① LƯU & PHỤC VỤ         ② SINH                    ③ REVERSE PROXY
   STATIC CONTENT          DYNAMIC CONTENT           LOAD BALANCER
                           ⭐ nổi tiếng nhờ          ⚠ không nổi tiếng
                           chức năng này             về mặt này
```

| # | Chức năng | Đánh giá |
|---|---|---|
| ① | **Lưu trữ static content** trên Apache và phục vụ nó | Bị giới hạn bởi **RAM** và **tốc độ đĩa** |
| ② | **Sinh dynamic content** | Làm **khá tốt**, Apache **nổi tiếng** nhờ tính năng này |
| ③ | **Reverse proxy load balancer** | **Không nổi tiếng** về mặt này, dùng được với site **không quá tải nặng** |

---

## 2. Chức năng ①: Lưu trữ và phục vụ static content

### Static content nằm trên ĐĨA CỨNG

- Static content được lưu trên **ổ cứng (hard disk)** của Apache server.
- Dễ thấy: nếu nội dung được **phục vụ từ ổ cứng** thì việc phục vụ sẽ **rất chậm**.

### Cơ chế: lần đầu đọc từ đĩa, các lần sau phục vụ từ RAM

```
  Request #1: cần file .jpeg
  Client ──► Apache ──► RAM? ✗ ──► HARD DISK (I/O chậm) ──► lưu vào RAM ──► trả về client
                                                                   │
  Request #2: cùng file .jpeg                                      ▼
  Client ──► Apache ──► RAM? ✓ ────────────────────────────────► trả về client (NHANH)
```

1. Một request đến, cần **một file ảnh JPEG**.
2. Nếu Apache phải **lấy ảnh từ ổ cứng** rồi mới **trả cho client**, đó có thể là **thao tác chậm**, vì Apache phải **thực hiện I/O từ đĩa**.
3. Vì vậy, **lần đầu tiên** làm I/O cho file JPEG đó, Apache sẽ **lưu file vào bộ nhớ (RAM)** của Apache server.
4. **Lần sau** có request đến, file sẽ được **phục vụ từ RAM**.

> Xem thêm: [disk latency](../system-performance/12-disk-latency.md), [memory latency](../system-performance/10-memory-latency.md), [các con số latency](../system-performance/16-latency-numbers.md).

### Apache server cần RAM RẤT LỚN

| Mức RAM | Nhận xét |
|---|---|
| **16 GB** | Mức **tối thiểu** |
| **32 GB** | Mức nên có, ví dụ |
| **Có đủ không?** | **Có thể đủ hoặc không**, tùy **lượng static content** ta có |

- Đôi khi static content có thể lên tới **cỡ 200 GB hoặc hơn**. Khi đó **RAM 32 GB rõ ràng không đủ**.

### Giới hạn với website nặng về static content

```
   ┌─────────────── STATIC CONTENT (vd 200 GB trên đĩa) ───────────────┐
   │ ┌──── RAM (vd 32 GB) ────┐                                        │
   │ │  phục vụ từ RAM        │   phần còn lại: phục vụ từ HARD DISK   │
   │ │  → NHANH               │   → RẤT CHẬM                           │
   │ └────────────────────────┘                                        │
   └───────────────────────────────────────────────────────────────────┘
```

- Với website **rất nặng về static content**, sẽ có **lượng static content khổng lồ** nằm trên ổ cứng.
- **Không thể cache hết** lên RAM, nghĩa là:
  - Gì **lấy ra từ ổ cứng** → **rất chậm**.
  - Gì **phục vụ trực tiếp từ RAM** → **nhanh hơn**.

> 🎯 Tạm thời chỉ cần **ghi nhớ điều này**. Giờ ta đã biết **Apache phục vụ static content thế nào** và **giới hạn** của Apache khi làm việc đó.

---

## 3. Chức năng ②: Sinh dynamic content

Apache làm việc này **khá tốt**, và Apache **nổi tiếng nhờ tính năng này**.

### Cơ chế

```
  Request cần 1 trang ──► APACHE ──► chạy SCRIPT (PHP / Python / Perl)
                                         │
                                         ├──► lấy dữ liệu từ SERVICE
                                         └──► hoặc từ DATABASE
                                         │
                                         ▼
                              sinh trang HTML ĐỘNG ──► trả về client
```

- Ta viết **script** bằng **PHP**, **Python** hoặc **Perl**, tùy chọn.
- Dùng các script đó, Apache sẽ **lấy dữ liệu từ một service hoặc từ database**, rồi **sinh động một trang HTML** **mỗi khi nhận request** yêu cầu tạo trang.

### Tài nguyên bị tiêu tốn: RAM và CPU

| Tài nguyên | Vai trò khi sinh trang HTML động |
|---|---|
| **RAM** | Nơi **mọi thao tác được thực hiện** |
| **CPU** | Xử lý |

- Khi có **rất nhiều request dynamic content** tới Apache, **đây là hai tài nguyên bị quá tải nặng**.
- Cần **ghi nhớ** điều này khi làm việc với **bất kỳ web server nào**. Sẽ bàn kỹ khi nói về **kiến trúc của Apache Web Server**.

> Xem thêm: [CPU latency](../system-performance/14-cpu-latency.md).

### Giới hạn: KHÔNG có servlet container

| Apache LÀM được | Apache KHÔNG làm |
|---|---|
| Dynamic content qua **các module dynamic content mà Apache hỗ trợ**; phổ biến là **PHP, Python, Perl** | **Không có servlet container** → **không sinh JSP hay servlet** |

---

## 4. Chức năng ③: Reverse proxy load balancer

### Apache KHÔNG nổi tiếng về mặt này

- Vẫn **có thể dùng** nếu website **không bị quá tải nặng**.
- Nhưng như ta sẽ thấy khi **so sánh với các giải pháp khác**, Apache **không phải reverse proxy tốt bằng** một số reverse proxy khác.
- Lý do: các reverse proxy tốt kia **được thiết kế ngay từ đầu** để **làm reverse proxy thật tốt**.

### Cách hoạt động

```
                                     ┌──► Web app instance 1
                                     ├──► Web app instance 2
   Clients ──► APACHE WEB SERVER ────┼──► Web app instance 3
   (chỉ cần biết   (reverse proxy    ├──►        ...
    IP của Apache)  + load balancing)└──► Web app instance 10–15
                   = ĐIỂM LIÊN HỆ DUY NHẤT
```

- Apache có thể **đứng trước web application**.
- Ví dụ web application có **nhiều instance**, cỡ **10–15 instance**: Apache Server **đứng trước** chúng.
- **Client gọi trực tiếp Apache Web Server** → Apache trở thành **điểm liên hệ duy nhất (single point of contact)**. Client **chỉ cần biết địa chỉ IP** của Apache Web Server.
- Apache **proxy mọi request** tới **web application phía backend**.
- Như vậy Apache **đóng vai reverse proxy ở giữa**, và **có thể làm load balancing** trong khi làm reverse proxy.

> Xem thêm: [reverse proxy](../scalability/03-reverse-proxy.md), [load balancer cơ bản](../scalability/24-load-balancer-basics.md).

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Về cơ chế cache static content trên RAM**
> - Trên thực tế, phần lớn việc "giữ file trong RAM" là nhờ **page cache của hệ điều hành**: OS tự giữ các khối file vừa đọc trong RAM còn trống. Apache còn có module riêng như **mod_cache**, **mod_cache_disk**, **mod_file_cache**, và dùng **sendfile** để chuyển file từ kernel ra socket mà không phải copy qua user space.
> - Độ chênh lệch tốc độ (xấp xỉ): đọc từ **RAM ~100 ns**, từ **SSD ~16–150 µs**, từ **HDD ~2–10 ms**. Vì vậy dùng **SSD/NVMe** sẽ đỡ chậm hơn HDD nhiều.
> - Giải pháp thường dùng cho site nhiều static content: đẩy static content ra **CDN** và **cloud storage** (xem [bài 03](03-web-platform-products-roadmap.md)).
>
> **Về dynamic content**
> - Cách cũ là nhúng interpreter vào Apache (**mod_php**, **mod_python**, **mod_perl**). Cách hiện đại hơn: Apache chuyển request sang tiến trình riêng như **PHP-FPM** (qua FastCGI) hoặc ứng dụng Python chạy trên **WSGI** (Gunicorn, uWSGI, hoặc **mod_wsgi**). Như vậy CPU/RAM cho script được tách khỏi web server.
> - Muốn chạy **JSP/Servlet** phía sau Apache: ghép Apache với **Tomcat/Jetty** qua **mod_proxy_ajp**, **mod_jk** hoặc **mod_proxy_http**.
>
> **Về reverse proxy**
> - Apache làm reverse proxy/load balancing nhờ **mod_proxy** và **mod_proxy_balancer**.
> - "Điểm liên hệ duy nhất" cũng có nguy cơ thành **single point of failure** nếu chỉ chạy một instance Apache (xem [reliability: single points of failure](../reliability/12-single-points-of-failure.md), [redundancy cho load balancer](../reliability/15-redundancy-load-balancers.md)).
> - Các reverse proxy "được thiết kế để làm reverse proxy" mà bài giảng nhắc tới thường là **Nginx**, **HAProxy**, **Envoy**.

---

## 💡 Ý chính

> **Apache Web Server có 3 chức năng chính:**
> 1. **Lưu và phục vụ static content**: nội dung nằm trên **ổ cứng** (chậm). **Lần đầu** đọc từ đĩa, Apache **lưu vào RAM**, **lần sau** phục vụ từ RAM (nhanh). → Cần **RAM rất lớn** (tối thiểu **16 GB**, vd **32 GB**). Nhưng với site **nặng static content** (vd **200 GB+**), **không thể cache hết** lên RAM: phần từ đĩa **rất chậm**, phần từ RAM **nhanh hơn**.
> 2. **Sinh dynamic content** (⭐ Apache **nổi tiếng** nhờ việc này): viết script **PHP/Python/Perl**, lấy dữ liệu từ **service hoặc database**, sinh **trang HTML động** cho mỗi request. Tiêu tốn **RAM và CPU**, hai tài nguyên **bị quá tải nặng** khi có nhiều request. **Không có servlet container** → **không làm JSP/servlet**.
> 3. **Reverse proxy load balancer** (⚠ **không nổi tiếng**): dùng được cho site **không quá tải nặng**, nhưng **không tốt bằng** các reverse proxy **được thiết kế chuyên** cho việc đó. Apache đứng trước nhiều instance web app (vd 10–15), là **điểm liên hệ duy nhất** (client chỉ cần biết IP của Apache), **proxy** request về backend và **load balancing**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "Apache has to do an **IU** from a disc" | do an **I/O** from a disk | Nghe nhầm "I/O" |
| "**hard disc**" | **hard disk** | Chính tả chuẩn cho ổ cứng máy tính |
| "So it is important for **a party server**" | for **Apache server** | Nghe nhầm "Apache" thành "a party" |
| "**Apache will when first time it is doing IU** for that particular JPEG file" | **the first time Apache does I/O** for that JPEG file, it will store it in memory | Câu lủng củng, nghe nhầm |
| "it will be delivered through **ram**" | through **RAM** | Viết hoa chữ viết tắt |
| "**16GB minimum kind of**" | **16 GB at minimum** | Văn nói |
| "we also know **what are the limitations**" | we also know **what the limitations are** | Sai trật tự câu hỏi gián tiếp |
| "**there is one thing that Apache won't do is that it doesn't have** any servlet container" | **one thing Apache won't do: it doesn't have** a servlet container | Câu lặp cấu trúc |
| "We can still use it as a **web proxy**" | as a **reverse proxy** | Ngữ cảnh đang nói về reverse proxy |
| "it is not as great a reverse proxy **that** some of the other reverse proxies are" | not as great a reverse proxy **as** some of the others | Sai từ so sánh |
| "some of the reverse proxies, **which are good reverse proxy**" | the reverse proxies **that are good** | Thừa, sai số ít/nhiều |
| "So that **Web Apache** can act as a reverse proxy" | So **Apache Web Server** can act as a reverse proxy | Đảo tên |
