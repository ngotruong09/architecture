# Bài 17: Lớp Services: thách thức và phạm vi thảo luận

> Xong **lớp web** ([bài 02](02-web-applications-challenges.md) đến [bài 16](16-cdn.md)), giờ chuyển sang **lớp services** của [hệ thống tham chiếu](01-reference-system.md): **xây dựng services thế nào**, **thách thức chính** là gì, và module sẽ **tập trung bàn** những gì.

---

## 1. Thách thức lớn nhất của services: BUSINESS LOGIC

```
   WEB LAYER        thách thức chính: TẢI LỚN NHẤT, client ở xa, bảo mật (bài 02)
       │
       ▼
   SERVICES LAYER   thách thức chính: chạy BUSINESS LOGIC
                    • có thể PHỨC TẠP
                    • có thể là PHẦN CODE LỚN NHẤT ta viết
```

- **Thách thức lớn nhất** ở lớp services: ta phải **chạy business logic** trên services.
- Business logic **có thể phức tạp**, và **có thể là phần code lớn nhất** mà ta viết.
- → Đó là **thách thức chính** khi phát triển **bất kỳ business service nào**.

---

## 2. Pattern chính: Web services hay RESTful services

| Pattern | Nhận xét |
|---|---|
| **Web services** | Một trong hai pattern chính |
| **RESTful services** | **Nhẹ hơn nhiều**, và **cùng với microservices** đã trở nên **càng phổ biến hơn** |

> → **Gần như toàn bộ thảo luận** sẽ ở **bối cảnh RESTful services**.

> Xem thêm: [giới thiệu microservices](../scalability/33-microservices-intro.md), [SOA](../scalability/35-service-oriented-architecture.md).

---

## 3. Làm RESTful services + microservices thì phải lo những thành phần nào?

```
                     RESTful SERVICES / MICROSERVICES
                                   │
      ┌────────────────┬───────────┴────────────┬────────────────────┐
      ▼                ▼                        ▼                    ▼
  ① CACHING       ② ASYNC PROCESSING       ③ CONTAINER          ④ LOAD BALANCING
                     (messaging queues)       host business        & ROUTING
                                              logic                (NGINX)
  ✅ SẼ BÀN       ✅ SẼ BÀN                 ⏭ KHÔNG nhắc lại     ⏭ KHÔNG nhắc lại
```

| # | Thành phần | Có bàn không? |
|---|---|---|
| ① | **Caching** | ✅ **Sẽ bàn** |
| ② | **Asynchronous processing** trong logic của service → cần **messaging queues** | ✅ **Sẽ bàn** messaging queues |
| ③ | **Host business logic / RESTful service trên container** | ⏭ **Đã bàn rồi** |
| ④ | **Load balancing và routing** | ⏭ **Đã bàn rồi** |

---

## 4. Vì sao KHÔNG nhắc lại container và load balancing?

### ③ Container: giống hệt web application

- **Cách container hoạt động** đã được bàn.
- Khi bàn **Jetty cho web application** ([bài 10](10-java-web-containers-spring.md), [bài 11](11-jetty-spring-in-architecture.md)), **các cân nhắc** cho việc **host business logic** **gần như giống hệt**.

| Khía cạnh | Web application | Services |
|---|---|---|
| **Container sử dụng** | Jetty / Tomcat… | **Giống nhau** |
| **Loại tải phải xử lý** | (đã bàn) | **Gần như giống nhau** |

→ **Không cần nhắc lại** những gì đã bàn.

### ④ Load balancing: dùng cùng sản phẩm như NGINX

- **Yêu cầu load balancing** có thể được đáp ứng bằng **sản phẩm reverse proxy** như **NGINX**, đã bàn cho web application ([bài 07](07-nginx-web-server-intro.md) đến [bài 09](09-nginx-in-architecture.md)).
- Ở services, **yêu cầu gần như giống hệt**.
- **Cùng sản phẩm như NGINX** dùng được ở đây cho **load balancing** và **routing**.

→ Phần này **cũng không nhắc lại**.

---

## 5. Trọng tâm phần services

> 🎯 Phần services sẽ **tập trung** vào:
> 1. **Cache dữ liệu thế nào** (caching).
> 2. **Xử lý bất đồng bộ thế nào** (asynchronous processing, messaging queues).
>
> Tiếp theo sẽ xem **các sản phẩm cụ thể** sẽ bàn cho hai chủ đề này.

> Xem thêm: [caching cho scalability](../scalability/17-caching-for-scalability.md), [cache dữ liệu động](../system-performance/32-dynamic-data-caching.md), [asynchronous processing](../scalability/15-asynchronous-processing.md), [async processing và scalability](../scalability/16-async-processing-scalability.md).

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **"Web services" và "RESTful services" khác nhau thế nào?** Trong ngữ cảnh này, **"web services"** thường chỉ **SOAP web services**:
>
> | | SOAP web services | RESTful services |
> |---|---|---|
> | **Định dạng** | **XML** bọc trong SOAP envelope | Thường là **JSON** (cũng có thể XML) |
> | **Mô tả hợp đồng** | **WSDL** | **OpenAPI** (Swagger), không bắt buộc |
> | **Giao thức** | Chủ yếu HTTP, nhưng độc lập giao thức | Dựa trên **HTTP verb** (GET/POST/PUT/DELETE) và **URL tài nguyên** |
> | **Chuẩn đi kèm** | WS-Security, WS-ReliableMessaging, WS-AtomicTransaction… | Ít chuẩn, **nhẹ**, dễ dùng từ browser/mobile |
> | **Phổ biến ở** | Hệ thống doanh nghiệp, ngân hàng, bảo hiểm **đời cũ** | Hầu hết hệ thống mới, **microservices** |
>
> **Các lựa chọn khác ngày nay:** **gRPC** (HTTP/2 + Protocol Buffers, hiệu năng cao, hay dùng **giữa các microservice nội bộ**), **GraphQL** (client tự chọn trường cần lấy, hay dùng cho frontend/mobile), **AsyncAPI** cho API hướng sự kiện.
>
> **Sản phẩm thường gặp cho hai chủ đề sắp bàn:**
> - **Caching:** **Redis** (hoặc **Valkey**, bản fork mã nguồn mở của Redis), **Memcached**, Hazelcast, Caffeine (cache trong process); trên cloud có **ElastiCache**, **Memorystore**, **Azure Cache for Redis**.
> - **Messaging:** **RabbitMQ**, **Apache Kafka**, ActiveMQ; trên cloud có **AWS SQS/SNS**, **Google Pub/Sub**, **Azure Service Bus**.
>
> **Ngoài NGINX** cho load balancing / routing giữa services: **API Gateway** (Kong, AWS API Gateway, Spring Cloud Gateway), **service mesh** (Istio, Linkerd, dùng **Envoy** làm sidecar) để có thêm retry, circuit breaker, mTLS (xem [service và gateway](../scalability/14-services-and-gateway.md), [circuit breaker](../reliability/36-circuit-breaker.md)).

---

## 💡 Ý chính

> - **Thách thức lớn nhất** của lớp services: chạy **business logic**, thứ **có thể phức tạp** và là **phần code lớn nhất** ta viết.
> - **Pattern chính**: **web services** hoặc **RESTful services**. RESTful **nhẹ hơn nhiều**, càng **phổ biến** nhờ **microservices** → thảo luận chủ yếu ở bối cảnh **RESTful services**.
> - Các thành phần cần lo: **caching**, **asynchronous processing (messaging queues)**, **container**, **load balancing & routing**.
> - **Không nhắc lại**: **container** (giống web application: **cùng container**, **cùng loại tải**, như đã bàn với **Jetty**) và **load balancing/routing** (**cùng yêu cầu**, dùng **NGINX** như với web application).
> - **Trọng tâm**: **cache dữ liệu** và **xử lý bất đồng bộ**. Tiếp theo xem các sản phẩm cụ thể.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "Now we will look at our **services there**" | Now we will look at our **services tier** | Nghe nhầm |
| "**Now, the services the biggest challenge** that we have **over there**" | **In services, the biggest challenge** we have | Nói vấp |
| "**Restful** services are **much more light**" | **RESTful** services are **much more lightweight** | Viết đúng thuật ngữ; dùng từ tự nhiên hơn |
| "**So different components that we need to worry about.**" | (gộp vào câu trước) | Câu bỏ lửng |
| "we need to worry about **cashing**" / "how do we **cash** our data" | **caching** / **cache** | Nghe nhầm |
| "**We need to go through**" … "on containers**. But** that's something…" | We would need to cover hosting … on containers, **but** we have already discussed that | Câu bị ngắt sai |
| "So when we discuss **JT** for web applications" | when we discussed **Jetty** for web applications | Nghe nhầm |
| "the considerations for hosting **web log- business logic** is pretty much the same" | the considerations for hosting **business logic are** pretty much the same | Nói vấp; sai số ít/nhiều |
| "the same kind of load **that that** is handled" | the same kind of load **that** is handled | Lặp |
| "**then the kind of load that we handle on services site becomes pretty much the same.**" | (bỏ, trùng ý câu trước) | Câu bỏ lửng, lặp ý; "site" → "side" |
| "**which can be used, which can be fulfilled** by using a product" | which can be fulfilled by using a product | Nói vấp |
| "something like **Engine X**" (xuất hiện nhiều lần) | **NGINX** | Ghi theo âm đọc "engine-x" |
| "the requirements are **same pretty much**" | the requirements are **pretty much the same** | Sai trật tự, thiếu mạo từ |
| "What we are going to focus is on **how do we cash**" | What we are going to focus on is **how we cache** | Sai trật tự câu hỏi gián tiếp; nghe nhầm |
