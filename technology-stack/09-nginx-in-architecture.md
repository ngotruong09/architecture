# Bài 09: NGINX trong kiến trúc hệ thống (reverse proxy + cache)

> Ta đã thấy NGINX có thể làm **reverse proxy** và **cache** ([bài 07](07-nginx-web-server-intro.md), [bài 08](08-nginx-architecture.md)). Bài này xem NGINX **khớp vào kiến trúc** thế nào: **đặt ở đâu**, **làm gì** ở mỗi vị trí.

---

## 1. Kiến trúc mẫu

```
                     ┌──────────────── NGINX ─────────────────┐
                     │                                        │
                     │  ① CACHE                               │        ┌──────────┐
 Browser ──HTTP──►   │   static file? ── cache HIT ──► MEMORY │        │  Apache  │
                     │                 └ cache MISS ──► DISK  │        │  (PHP)   │
                     │                                        │  ┌───► ├──────────┤
                     │  ② REVERSE PROXY + LOAD BALANCING ─────┼──┼───► │  Apache  │
                     │                                        │  └───► ├──────────┤
                     └────────────────────────────────────────┘        │  Apache  │
                                                                       └──────────┘
                                                                     WEB APPLICATION
```

### Web application chạy trên Apache

- **Browser** gọi tới **web application** của ta.
- Web application **đặt trên Apache**, giả định nó viết bằng **PHP**, **Python** hay thứ tương tự.
- Như đã bàn ([bài 04](04-apache-web-server-functions.md), [bài 06](06-apache-web-server-scalability.md)), **Apache là ứng viên tốt cho web application**:

| Apache **không làm được** | Apache **làm tốt** |
|---|---|
| **Không phải container** → **không chạy JSP và servlet** | Script **PHP**, **Python**, **Perl**: xử lý **dễ dàng** và **tốt** |

- Nếu quyết định viết ứng dụng bằng **PHP** → Apache là server **hoàn hảo** để host **web application viết bằng PHP**.
- Vì vậy ở đây ta dùng **Apache**, và **đặt NGINX phía trước Apache**.

---

## 2. Chức năng ①: NGINX làm CACHE

### Cơ chế cache hit / cache miss

```
  Browser cần file JPEG
        │
        ▼
   NGINX: file có trong MEMORY?
        │
   ┌────┴─────┐
   ▼          ▼
 KHÔNG       CÓ
 CACHE MISS  CACHE HIT
   │          │
   ▼          ▼
 lấy từ     lấy từ
 DISK       MEMORY
   │          │
   └────┬─────┘
        ▼
   trả response
```

| Trường hợp | Xử lý |
|---|---|
| **Cache miss**: file **không có trong memory** | File được **lấy từ disk**, rồi **trả response** |
| **Cache hit**: file **có sẵn trong memory** | File được **lấy từ memory**, rồi **trả response** |

- Ví dụ browser cần **một static resource**, như **file ảnh JPEG**.
- → Theo cách đó, **NGINX đóng vai cache**.

### Cache "ấm dần" theo thời gian

- **Dần dần**, khi có request, **càng ngày càng nhiều static data file** được **cache trong memory của NGINX**.
- Các static data file **tích lũy dần** trong memory, và NGINX **bắt đầu phục vụ chúng từ cache** mỗi khi **cache hit**.

### Cần memory RẤT LỚN

- **Thông thường** ta dùng **memory rất lớn** cho NGINX.
- **Bất cứ khi nào muốn NGINX kiêm luôn vai trò cache**, ta sẽ trang bị **memory khổng lồ**.

---

## 3. Chức năng ②: NGINX làm REVERSE PROXY + LOAD BALANCING

- NGINX **proxy request** tới **các Apache server phía backend** → nó **đóng vai reverse proxy**.
- **Trong lúc làm reverse proxy**, NGINX **cũng có thể load balancing** request **qua nhiều instance**.

> → Đây là **kiểu dùng NGINX thường thấy** trong các kiến trúc.

> Xem thêm: [reverse proxy](../scalability/03-reverse-proxy.md), [load balancer cơ bản](../scalability/24-load-balancer-basics.md).

---

## 4. Vị trí thứ hai: đứng trước SERVICE LAYER

```
                 ┌──── NGINX ────┐                 ┌──── NGINX ────┐
 Browser ──────► │ reverse proxy │ ──► Web app ──► │ reverse proxy │ ──► RESTful service
                 │ + LB          │    (Apache)     │ + LB          │ ──► RESTful service
                 │ + HTTP cache  │                 │ + HTTP cache  │ ──► RESTful service
                 └───────────────┘                 │ (cache HTTP   │
                  trước WEB APP                    │  response từ  │
                                                   │  service)     │
                                                   └───────────────┘
                                                   trước SERVICES
```

- **Một vị trí nữa** có thể dùng NGINX: **đứng trước bất kỳ service nào** với vai trò **reverse proxy**.
- Ví dụ có **backend service**, như một **lớp RESTful service**: NGINX có thể làm **reverse proxy load balancer** cho cả trường hợp này.
- Nó còn **làm thêm một việc**: nếu có **HTTP response** trả về từ **các RESTful service**, NGINX **có thể cache cả các response đó**.
- → Ở đây NGINX **cũng vừa là reverse proxy, vừa là cache**, **tương tự** như khi nó **đứng trước web application**.

> Xem thêm: [service và gateway](../scalability/14-services-and-gateway.md), [cache dữ liệu động](../system-performance/32-dynamic-data-caching.md).

---

## 5. Tổng kết: dùng NGINX ở đâu?

| Vị trí trong kiến trúc | Vai trò NGINX |
|---|---|
| **Trước web application** | **HTTP reverse proxy** (+ load balancing) và **HTTP cache** (static file) |
| **Trước RESTful service** | **HTTP reverse proxy** (+ load balancing) và **HTTP cache** (HTTP response từ service) |

> 🎯 **Bất cứ chỗ nào** trong kiến trúc có yêu cầu:
> - **reverse proxy HTTP request**, và/hoặc
> - **cache HTTP response**,
>
> thì dùng **NGINX**. NGINX là **giải pháp hoàn hảo** cho **loại yêu cầu** đó.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **NGINX cache thực sự nằm ở đâu?** Với `proxy_cache` / `fastcgi_cache`, NGINX **lưu nội dung cache trên disk** (`proxy_cache_path`). Trong **shared memory** (`keys_zone`) nó chỉ giữ **key và metadata**. Phần nội dung "nóng" được phục vụ nhanh nhờ **page cache của OS** giữ trong RAM. Vì vậy câu "cần memory rất lớn" của bài giảng vẫn đúng: RAM càng lớn thì page cache càng chứa được nhiều file, tỉ lệ đọc từ RAM càng cao.
>
> **Cấu hình minh họa** (rút gọn):
>
> ```nginx
> proxy_cache_path /var/cache/nginx keys_zone=web_cache:100m max_size=50g inactive=7d;
>
> upstream apache_backend {           # load balancing qua nhiều instance Apache
>     server 10.0.0.11;
>     server 10.0.0.12;
>     server 10.0.0.13;
> }
>
> server {
>     listen 443 ssl;
>     location /static/ {
>         proxy_cache       web_cache;
>         proxy_cache_valid 200 1d;
>         proxy_pass        http://apache_backend;
>     }
>     location / {
>         proxy_pass http://apache_backend;   # reverse proxy
>     }
> }
> ```
>
> **Lưu ý khi cache response của RESTful service:**
> - Thường **chỉ cache GET/HEAD**, và **tôn trọng header** `Cache-Control`, `Expires`, `Vary`, `ETag` mà service trả về.
> - **Không cache** response **cá nhân hóa / có xác thực** (theo `Authorization`, cookie), nếu không sẽ **lộ dữ liệu** của người này cho người khác.
> - **Microcaching** (cache vài giây) giúp chịu **đột biến tải** cho dữ liệu thay đổi thường xuyên.
> - Phải tính tới **cache invalidation** và **dữ liệu cũ (stale)** (xem [thách thức của caching](../system-performance/33-caching-challenges.md)).
>
> **Thay thế / bổ sung:** **Varnish Cache** (chuyên cache HTTP, có VCL linh hoạt), **CDN** cho static content ở xa người dùng, **API Gateway** (Kong, vốn được xây trên NGINX/OpenResty) khi cần thêm xác thực, rate limiting cho service.

---

## 💡 Ý chính

> - **Kiến trúc mẫu**: **Browser → NGINX → nhiều Apache** chạy web application viết bằng **PHP/Python/Perl**. Apache **không chạy JSP/servlet** (không phải container), nhưng là server **hoàn hảo** cho ứng dụng **PHP**.
> - **NGINX làm cache**: static file (vd ảnh JPEG) **cache miss** → lấy từ **disk**; **cache hit** → lấy từ **memory**. Theo thời gian, **càng nhiều file được cache** trong memory của NGINX. Khi dùng NGINX làm cache thì trang bị **memory rất lớn**.
> - **NGINX làm reverse proxy**: proxy request tới **các Apache backend**, đồng thời **load balancing** qua **nhiều instance**.
> - NGINX cũng có thể **đứng trước service layer** (vd **RESTful service**): làm **reverse proxy load balancer** và **cache HTTP response** từ service.
> - **Tổng kết**: **bất cứ đâu** cần **HTTP reverse proxy** và **HTTP cache** (trước **web application**, trước **RESTful service**), dùng **NGINX**, giải pháp **hoàn hảo** cho loại yêu cầu này.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "So Apache is a good candidate for web applications **and as we discussed.**" | Apache is a good candidate for web applications, **as we discussed**. | Thừa "and", câu bị cắt |
| "**it's not a container for, let's say,** it can't do JSP and servlets" | it can't do JSP and servlets **because it is not a servlet container** | Nói vấp |
| "Python or **Pearl** Scripts" | Python or **Perl** scripts | Sai chính tả tên ngôn ngữ |
| "So if we decide to **do** our application, let's say in PHP" | if we decide to **build** our application in PHP | Dùng từ chưa đúng |
| "Apache is a **perfect, perfect** server" / "**So, so** we are using" | Apache is a **perfect** server / So we are using | Lặp |
| "some **JPAC** file, **JPAC** image file" | some **JPEG** image file | Nghe nhầm |
| "the file will be **fetch** from the memory" | will be **fetched** | Sai thì |
| "**So slowly and slowly**" | **Gradually** | Văn nói |
| "**Whenever we want to act, whenever** we want Nginx to also act as a cache" | Whenever we want Nginx to also act as a cache | Nói vấp |
| "**and we will, Nginx will** start serving them" | **and Nginx will** start serving them | Nói vấp |
| "**So that's, that's** one function" | That's one function | Lặp |
| "It is proxying **request** to its backend Apache servers" | proxying **requests** | Sai số ít/nhiều |
| "**So there's the kind of Nginx use** we see in architectures" | **That's the kind of Nginx usage** we see in architectures | Nghe nhầm |
| "There is one more place where Nginx **can use is, can be used is**" | one more place where Nginx **can be used** | Nói vấp |
| "**restful** service(s)" | **RESTful** service(s) | Viết đúng thuật ngữ |
| "**it was acting as in front of** our web applications" | **as it was acting in front of** our web applications | Sai trật tự |
| "**so let's say in this case, and over here** … **which will be again over here**" | (bỏ) | Lời chỉ vào hình, không có nghĩa khi đọc |
| "for **those kind** of requirements" | for **those kinds** / **that kind** of requirements | Sai số ít/nhiều |
