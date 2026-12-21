# Bài 11: Jetty và Spring trong kiến trúc hệ thống

> Dùng **Jetty** và **Spring** ở đâu trong kiến trúc thì **khá hiển nhiên**, nhưng để **đầy đủ**, bài này vẫn **rà lại**. Bài nối tiếp [bài 10](10-java-web-containers-spring.md) (web container, Spring) và [bài 09](09-nginx-in-architecture.md) (NGINX làm reverse proxy + cache).

---

## 1. Kiến trúc tổng thể

```
                 ┌──────── NGINX ────────┐       ┌──── JETTY + SPRING ────┐
                 │ reverse proxy         │       │  WEB APP LAYER         │
 Browser ──────► │ + host CSS, JS,       │ ────► │  (dynamic content)     │
                 │   static images       │       │  response: HTML        │
                 │   (phục vụ từ MEMORY) │       └───────────┬────────────┘
                 └───────────────────────┘                   │ gọi service API
                                                             ▼
                                                 ┌──────── NGINX ────────┐       ┌──── JETTY + SPRING ────┐
                                                 │ reverse proxy         │ ────► │  RESTful SERVICES      │
                                                 │ + cache response      │       │  response: JSON / XML  │
                                                 │   cacheable           │       └────────────────────────┘
                                                 └───────────────────────┘
```

---

## 2. Jetty: dùng ở bất cứ đâu có HTTP request

- Jetty **là web container**, nên **dùng được ở bất cứ đâu có HTTP request**.

| Dùng Jetty để host | Ví dụ |
|---|---|
| **Web application** | Lớp web app sinh dynamic content |
| **Service dựa trên giao thức HTTP** | **REST service** dùng HTTP → cũng host trên web container như Jetty được |

---

## 3. Spring: dùng ở bất cứ đâu viết Java

- **Trên nền Jetty container**, ta dùng **Spring Framework**.
- **Bất cứ đâu viết Java code** thì **gần như đều dùng được Spring**, vì Spring cung cấp **rất nhiều thư viện** giúp **giảm thiểu công việc của developer** khi viết Java.

### Spring phía web app và phía RESTful service khác nhau ở đâu?

Khác biệt nằm ở **loại response được sinh ra**:

| Phía | Loại response chính | Lý do |
|---|---|---|
| **RESTful service** | **JSON** và **XML** | Trả dữ liệu cho bên gọi |
| **Web app** | **HTML** | Vì đang **sinh dynamic content** |

---

## 4. NGINX gánh bớt tải cho WEB APP: host nội dung tĩnh

```
  Browser cần CSS / JS / ảnh tĩnh
        │
        ▼
     NGINX ──► phục vụ TRỰC TIẾP từ MEMORY ──► Browser
        ✗ KHÔNG cần đi xuống WEB APP LAYER (dynamic content layer)
```

- **Những thứ khác liên quan tới HTML**, như **CSS**, **JavaScript** hay **ảnh tĩnh (static images)**, **đều được host trên NGINX reverse proxy**.
- **Không cần đưa request đi suốt xuống** tầng **dynamic content**, tức **web app layer**, vì chúng có thể **phục vụ trực tiếp từ NGINX** thông qua **memory** của nó.
- → Việc này **giảm bớt một phần tải** cho **web app**, phần tải mà **NGINX có thể chia sẻ**.

---

## 5. NGINX gánh bớt tải cho RESTful SERVICE: cache response

```
  Web app gọi service API
        │
        ▼
     NGINX (reverse proxy của RESTful service)
        │
   response đã được cache?
   ┌────┴─────────────┐
   ▼                  ▼
  CÓ                 KHÔNG
  trả LUÔN từ NGINX  ──► RESTful service ──► response
  (KHÔNG đi tới        │
   service)            └── nếu HTTP response cho biết CACHEABLE
                            ──► NGINX CACHE lại cho lần sau
```

- **Tương tự**, có thể dùng NGINX để **cache response của RESTful service**.
- NGINX **làm reverse proxy cho RESTful service**.
- Với các response trả về, **nếu HTTP response cho biết** chúng **cacheable** (cache được), NGINX **có thể cache** các response đó.
- **Lần sau**, nếu **web app** gửi request tới **một service API** nào đó, mà response **cacheable** và **đã được cache trong NGINX**:
  - **không cần đi tới service**,
  - response **lấy thẳng từ NGINX reverse proxy**.
- → Bằng cách này, NGINX reverse proxy **giảm bớt tải cho RESTful service** **ở mọi chỗ nó cache được response**.

---

## 6. Tổng kết vai trò

| Thành phần | Vai trò |
|---|---|
| **Jetty** | Web container, host **web application** và **HTTP/REST service** |
| **Spring** | Chạy trên Jetty, dùng **ở mọi nơi viết Java**, giảm công việc cho developer. Web app trả **HTML**, service trả **JSON/XML** |
| **NGINX trước web app** | Reverse proxy + **host CSS, JS, ảnh tĩnh** từ memory → **giảm tải cho web app** |
| **NGINX trước RESTful service** | Reverse proxy + **cache response cacheable** → **giảm tải cho service** |

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Thế nào là response "cacheable"?** Service báo cho NGINX (và mọi HTTP cache) qua **HTTP header**:
>
> | Header | Ý nghĩa |
> |---|---|
> | `Cache-Control: public, max-age=60` | Được cache, **còn hiệu lực 60 giây** |
> | `Cache-Control: private` / `no-store` | **Không** cache ở cache dùng chung như NGINX |
> | `ETag` / `Last-Modified` | Cho phép **conditional request** (`If-None-Match`): service chỉ trả **304 Not Modified** nếu dữ liệu không đổi, đỡ tốn băng thông |
> | `Vary: Accept-Language` | Cache **riêng theo từng giá trị** của header đó |
>
> NGINX mặc định **tôn trọng** `Cache-Control` / `Expires` từ upstream, và **không cache** response có `Set-Cookie` hoặc `private` / `no-store`.
>
> **Static asset trên NGINX:** nên đặt tên file kèm **hash nội dung** (vd `app.3f9a1c.js`, gọi là cache busting / fingerprinting) rồi đặt `Cache-Control: max-age=31536000, immutable`. Khi đổi nội dung thì tên file đổi, nên **không lo cache cũ**. Ở quy mô lớn, nội dung tĩnh thường được đẩy tiếp ra **CDN** (xem [bài 03](03-web-platform-products-roadmap.md)).
>
> **Phía Spring:** JSON/XML được sinh tự động bởi **Jackson** (`@RestController` trả về object Java). Với tải nhiều I/O, có thể dùng **Spring WebFlux** (reactive, trên Netty) thay cho Spring MVC trên Jetty/Tomcat.

---

## 💡 Ý chính

> - **Jetty** là web container → dùng **ở bất cứ đâu có HTTP request**: host **web application** và **service dựa trên HTTP** (vd **REST service**).
> - **Spring** chạy trên Jetty, dùng **ở mọi nơi viết Java**, vì cung cấp **nhiều thư viện giảm công việc cho developer**. Khác biệt giữa hai phía là **loại response**: **service** trả **JSON/XML**, **web app** trả **HTML** (dynamic content).
> - **NGINX trước web app**: host **CSS, JavaScript, ảnh tĩnh**, phục vụ **trực tiếp từ memory**, **không cần** đưa request xuống **web app layer** → **giảm tải cho web app**.
> - **NGINX trước RESTful service**: làm **reverse proxy**, **cache response** nếu HTTP response cho biết **cacheable**. Lần sau web app gọi cùng **service API** thì **lấy thẳng từ NGINX**, **không đi tới service** → **giảm tải cho RESTful service**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "So let's say **rest service can be, can use** HTTP protocol" | a **REST service can use** the HTTP protocol | Nói vấp |
| "**So they're also, we can use** a web container like Jetty" | **There, too, we can use** a web container like Jetty | Nói vấp, nghe nhầm |
| "Spring framework provides **lot of** libraries" | provides **a lot of** libraries | Thiếu mạo từ |
| "on the **restful** side" | on the **RESTful** side | Viết đúng thuật ngữ |
| "We don't need to bring our request all the way to dynamic layer, **our dynamic content layer our web app layer**" | …all the way to **the dynamic content layer, i.e. our web app layer** | Lặp, thiếu dấu câu |
| "**if they indicate those HTTP response indicate** that they are cacheable" | **if those HTTP responses indicate** that they are cacheable | Nói vấp |
| "for some service **APA**" | for some service **API** | Nghe nhầm |
| "**Then** there is no need to go up to the service." | (gộp vào câu trước): …and is already cached in NGINX, **then** there is no need… | Câu bị ngắt sai |
