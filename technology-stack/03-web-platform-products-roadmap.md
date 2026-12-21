# Bài 03: Lộ trình các platform product cho Web Applications

> Sắp đi vào các **platform product cần cho web applications**. Trước đó, bài này điểm qua **ta sẽ bàn những gì** và **quan tâm tới những sản phẩm nào**, nối tiếp các thách thức đã nêu ở [bài 02](02-web-applications-challenges.md).

---

## 1. Bức tranh tổng thể

```
                         WEB APPLICATIONS
                                │
   ┌────────────────┬───────────┴────────┬──────────────────┬───────────────────┐
   ▼                ▼                    ▼                  ▼                   ▼
 ① STATIC        ② DYNAMIC            ③ SO SÁNH          ④ CONTENT          ⑤ CONTENT
   CONTENT         CONTENT              Jetty vs Node.js   CACHING            DISTRIBUTION
 • Apache Web    • Java web containers  ⭐ QUYẾT ĐỊNH     • Nginx (đằng nào   • CDN
   Server          (Jetty / Tomcat)       CHÍNH             cũng dùng làm
 • Nginx         • Spring Boot (dùng                        reverse proxy)
 • Cloud storage   embedded container)                    • (Varnish Cache)
```

| # | Chủ đề | Sản phẩm / giải pháp |
|---|---|---|
| ① | **Quản lý static content** | **Apache Web Server**, **Nginx web server**, **cloud storage** |
| ② | **Quản lý dynamic content** | **Java web containers**: **Jetty** (trọng tâm), Tomcat; Spring Boot |
| ③ | **So sánh cách phục vụ dynamic content** | **Jetty vs Node.js** |
| ④ | **Content caching** | **Nginx** (Varnish Cache là một lựa chọn khác) |
| ⑤ | **Content distribution** | **CDN** |

---

## 2. Chi tiết từng chủ đề

### ① Static content

- Quản lý **static content** thế nào?
- Sẽ xem các sản phẩm như **Apache Web Server**, **Nginx web server**.
- Cũng xem **static data** có thể được **quản lý trong cloud storage** ra sao.

### ② Dynamic content

- Quản lý **dynamic content** thế nào? Chủ yếu xem **Java web containers**.
- **Web servers** sẽ được bàn trong **bối cảnh static content**. Ở đó ta cũng sẽ hiểu **web server có thể dùng cho dynamic content** thế nào.
- Nhưng **thông thường**, với dynamic content ta dùng **web containers** như **Jetty** hoặc **Tomcat**.

```
   Jetty  ≈  Tomcat      ──► gần như KHÔNG có gì để chọn giữa hai cái
                             → module bàn JETTY

   Spring Boot           ──► đã trở nên phổ biến, nhưng DÙNG
                             EMBEDDED CONTAINER (Jetty / Tomcat) bên trong
                             → thảo luận vẫn TẬP TRUNG vào JETTY
```

| Sản phẩm | Nhận xét |
|---|---|
| **Jetty vs Tomcat** | **Hầu như không có gì để chọn** giữa hai cái → module bàn **Jetty** |
| **Spring Boot** | Đã **trở nên phổ biến**, nhưng nó **dùng embedded container** như Jetty và Tomcat → thảo luận vẫn **tập trung chủ yếu vào Jetty** |

### ③ So sánh Jetty với Node.js: QUYẾT ĐỊNH CHÍNH

- So sánh **Jetty** với **lựa chọn còn lại** để phục vụ dynamic content: **Node.js**.
- Đây là một **so sánh thú vị**, và thực tế đó là **quyết định chính** ta cần đưa ra. **Mọi quyết định khác chỉ là quyết định nhỏ**.

| So sánh | Mức độ quyết định | Lý do |
|---|---|---|
| **Tomcat vs Jetty** | **Nhỏ** | Hai sản phẩm gần như tương đương |
| **Node.js vs Jetty** | ⭐ **Lớn (chính)** | Đây là **hai cách hoàn toàn khác nhau** để xử lý web content |

### ④ Content caching

- Xem **content được cache** thế nào, và **Nginx** có thể được dùng cho việc đó ra sao.
- Có **một số lựa chọn thú vị khác**, ví dụ **Varnish Cache**.
- Nhưng **Nginx gần như làm được hết việc**, vì **đằng nào ta cũng dùng nó làm reverse proxy**, nên **tại đó** ta có thể **lo luôn phần content caching**.

> Xem thêm: [reverse proxy](../scalability/03-reverse-proxy.md), [kiến trúc caching](../system-performance/30-caching-architecture.md), [cache dữ liệu tĩnh qua HTTP](../system-performance/31-static-data-caching-http.md).

### ⑤ Content distribution qua CDN

- Xem cách **phân phối nội dung (content distribution)** qua **CDN**.
- Đặc biệt **quan trọng** khi phải **phủ khoảng cách lớn**.

```
     Site HOST ở CHÂU Á                         Khách hàng ở CHÂU MỸ
   ┌──────────────────┐     khoảng cách lớn    ┌──────────────────┐
   │   Origin server  │ ◄────────────────────► │      Users       │
   └──────────────────┘                        └──────────────────┘
            │                                           ▲
            └──────► CDN edge gần châu Mỹ ──────────────┘
                     (nhất là khi site có NHIỀU static content)
```

- Ví dụ: phát triển một site **host ở châu Á** nhưng **có cả khách hàng ở châu Mỹ** → content distribution trở nên **quan trọng**.
- **Đặc biệt** khi website có **nhiều static content**.

> Xem thêm: thách thức "client ở xa" ở [bài 02](02-web-applications-challenges.md), [network latency](../system-performance/08-network-latency.md).

> Các bài tiếp theo sẽ đi **lần lượt từng giải pháp** này.

---

> **📝 Bổ sung, ngoài bài giảng: vì sao Jetty vs Node.js là "hai cách hoàn toàn khác nhau"?**
>
> | | Java web container (Jetty, Tomcat) | Node.js |
> |---|---|---|
> | **Mô hình xử lý** | Truyền thống là **thread-per-request**: mỗi request chiếm một thread từ thread pool, I/O **blocking** | **Event loop đơn luồng**, I/O **non-blocking / bất đồng bộ** |
> | **Hợp với** | Tác vụ **nặng CPU**, nghiệp vụ phức tạp, hệ sinh thái Java (Spring) | Ứng dụng **nặng I/O**, nhiều kết nối đồng thời (API, real-time, WebSocket) |
> | **Điểm yếu** | Tốn bộ nhớ/thread khi có rất nhiều kết nối đồng thời | Một tác vụ nặng CPU có thể **chặn cả event loop** |
>
> Ranh giới ngày nay đã mờ hơn: Java có **Servlet async**, **Spring WebFlux** (reactive, chạy trên Netty), và từ **Java 21** có **virtual threads** (Project Loom), giúp mô hình thread-per-request scale tốt hơn nhiều.
>
> Một vài điểm khác:
> - **Spring Boot** mặc định nhúng **Tomcat**; có thể đổi sang **Jetty** hoặc **Undertow**.
> - **Static content trên cloud storage**: thường là **AWS S3**, **Azure Blob Storage**, **Google Cloud Storage**, kết hợp với CDN.
> - **CDN phổ biến**: **Cloudflare**, **Akamai**, **AWS CloudFront**, **Fastly**, **Azure Front Door**.

---

## 💡 Ý chính

> Các chủ đề sẽ bàn cho **web applications**:
> 1. **Static content**: **Apache Web Server**, **Nginx**, và **cloud storage**.
> 2. **Dynamic content**: chủ yếu **Java web containers**. Web server bàn trong bối cảnh static content, kèm cách dùng nó cho dynamic content. Thông thường dynamic content dùng **Jetty/Tomcat**. **Gần như không có gì để chọn giữa Jetty và Tomcat** → bàn **Jetty**. **Spring Boot** phổ biến nhưng **dùng embedded Jetty/Tomcat** → vẫn tập trung vào Jetty.
> 3. **Jetty vs Node.js**: đây là **quyết định chính**, vì là **hai cách hoàn toàn khác nhau** để xử lý web content. Các quyết định khác (vd Tomcat vs Jetty) **chỉ là quyết định nhỏ**.
> 4. **Content caching** bằng **Nginx**. Varnish Cache là lựa chọn khác, nhưng Nginx **làm được việc**, vì **đằng nào cũng dùng làm reverse proxy**.
> 5. **Content distribution qua CDN**: quan trọng khi phải **phủ khoảng cách lớn** (vd host ở châu Á, khách ở châu Mỹ), **nhất là** khi site có **nhiều static content**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "just look at what **is it** that we are going to discuss" | what **it is** that we are going to discuss | Sai trật tự trong câu hỏi gián tiếp |
| "So things that we are interested in **is** how do we manage static content?" | things that we are interested in **are**: how we manage static content… | Sai số ít/nhiều |
| "**Spring boot** is another thing" | **Spring Boot** | Viết đúng tên sản phẩm |
| "So let's say if you have to compare between Tomcat and Jetty." | If you have to compare Tomcat and Jetty, **that's a smaller decision**. | Câu bị bỏ lửng, bổ sung theo ý ngữ cảnh |
| "And it becomes **specially** important" | **especially** important | Dùng sai từ |
| "**So** if we are developing a site … **So** that's where" | If we are developing a site …, that's where… | Thừa "So", câu văn nói |
| "if our website has **lot of** static content" | has **a lot of** static content | Thiếu mạo từ |
