# Bài 18: Lộ trình các platform product cho lớp Services

> [Bài 17](17-services-layer-intro.md) nêu thách thức của lớp services và chốt trọng tâm là **caching** và **asynchronous processing**. Bài này liệt kê **những thứ cần lo khi xây services**, **các sản phẩm cụ thể** sẽ bàn, và **những gì không bàn** ở phần này.

---

## 1. Bức tranh tổng thể

```
                              XÂY DỰNG SERVICES
                                      │
   ┌──────────────┬───────────────────┼─────────────────────┬────────────────────┐
   ▼              ▼                   ▼                     ▼                    ▼
 WEB           OBJECT            ASYNCHRONOUS          DEPLOYMENT           SERVICE MESH
 CONTAINERS    CACHING           MESSAGING             (microservices)
 ⏭ giống web   ✅ Memcached      ✅ RabbitMQ           → Kubernetes         Netflix, Istio
   app, không  ✅ Redis          ✅ Kafka              ⏭ module            ⏳ CHƯA có,
   nhắc lại                      ✅ Redis (trường        Deployment           sẽ bổ sung
                                    hợp đặc biệt)                             sau
```

| Thành phần | Sản phẩm | Trạng thái trong module |
|---|---|---|
| **Web containers** | (như web application: Jetty, Tomcat…) | ⏭ **Không nhắc lại** |
| **Object caching** | **Memcached**, **Redis** | ✅ **Sẽ bàn** |
| **Asynchronous messaging** | **RabbitMQ**, **Kafka**, **Redis** (trường hợp đặc biệt) | ✅ **Sẽ bàn** |
| **Deployment** microservices | **Kubernetes** | ⏭ Bàn trong **module Deployment** |
| **Service mesh** | **Netflix**, **Istio** | ⏳ **Chưa có** trong danh sách chủ đề, **sẽ bổ sung trong tương lai gần** |

---

## 2. Web containers: không nhắc lại

- Phải lo **web containers**, nhưng như đã nói ở [bài trước](17-services-layer-intro.md), ta có thể dùng **gần như bất cứ thứ gì đã dùng** để xây **web application**.
- Khi phát triển **web services** và **RESTful services**, **các cân nhắc về web container** ở **lớp services** và ở **web application** **gần như giống hệt**.
- → **Không nhắc lại** (xem [bài 10](10-java-web-containers-spring.md), [bài 11](11-jetty-spring-in-architecture.md)).

---

## 3. Object caching: Memcached và Redis

| Sản phẩm | Vai trò |
|---|---|
| **Memcached** | Object cache |
| **Redis** | Object cache |

---

## 4. Asynchronous messaging: RabbitMQ, Kafka, và Redis

| Sản phẩm | Vai trò |
|---|---|
| **RabbitMQ** | **Messaging queue chính** cho asynchronous processing |
| **Kafka** | **Messaging queue chính** cho asynchronous processing |
| **Redis** | Dùng cho **một trường hợp đặc biệt** → **cũng sẽ bàn** |

- **RabbitMQ** và **Kafka** là **các messaging queue chủ lực** khi nói tới **asynchronous processing**.
- Có **một trường hợp đặc biệt** mà ta **cũng dùng Redis**, nên sẽ bàn **cả phần đó**.

> Xem thêm: [asynchronous processing](../scalability/15-asynchronous-processing.md), [NoSQL và Kafka cho khả năng scale cực lớn](../scalability/41-nosql-kafka-extreme-scalability.md).

---

## 5. Deployment: Kubernetes (module khác)

- Từ **góc độ deployment**, **deploy microservices rất khó**, vì có **rất nhiều service** và **rất nhiều instance** cần quản lý.
- Việc đó **chủ yếu được xử lý bằng Kubernetes**.
- Đây là chủ đề **đang bàn trong module Deployment** (xem [module deployment](../deployment/00-overview.md)).

---

## 6. Service mesh: chưa có, sẽ bổ sung

- Một thứ nữa cần cân nhắc khi xây services là **service mesh**.
- **Netflix** và **Istio** là **hai ví dụ tốt** về service mesh.
- Tuy nhiên, đây là chủ đề **chưa được đưa vào danh sách chủ đề hiện tại**, và **sẽ được bổ sung trong tương lai gần**.

---

## 7. Trọng tâm hiện tại

> 🎯 Hiện tại tập trung vào:
> 1. **Object caching**: Memcached, Redis.
> 2. **Asynchronous processing**: RabbitMQ, Kafka, Redis (trường hợp đặc biệt).

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **"Trường hợp đặc biệt" của Redis trong messaging** thường là một trong các cơ chế sau:
>
> | Cơ chế Redis | Đặc điểm |
> |---|---|
> | **Pub/Sub** | Gửi message tới **mọi subscriber đang online**. **Không lưu lại**: subscriber offline thì **mất message**. Hợp cho thông báo real-time, invalidate cache |
> | **List** (`LPUSH` / `BRPOP`) | Hàng đợi công việc **đơn giản, rất nhanh** |
> | **Streams** (`XADD` / `XREADGROUP`) | Log **có lưu trữ**, hỗ trợ **consumer group** và **ack**, giống một "Kafka thu nhỏ" |
>
> **Về "Netflix là service mesh":** chính xác hơn, **Netflix OSS** (Eureka, Ribbon, Hystrix, Zuul, thường dùng qua **Spring Cloud Netflix**) là **bộ thư viện** cho microservices: service discovery, client-side load balancing, circuit breaker, gateway. Chúng **nhúng vào code ứng dụng** (library-based). Còn **service mesh** đúng nghĩa như **Istio**, **Linkerd** đưa các chức năng đó **ra khỏi code**, vào **proxy sidecar** (Envoy) hoặc **ambient mode** của Istio, **không phụ thuộc ngôn ngữ**, và thêm **mTLS**, quan sát traffic. Nhiều thành phần Netflix OSS đã ở **chế độ bảo trì**: **Hystrix** từ 2018 (thay bằng **Resilience4j**), Ribbon thay bằng **Spring Cloud LoadBalancer**. Xem thêm [discovery service và client-side LB](../scalability/25-discovery-service-client-side-lb.md), [circuit breaker](../reliability/36-circuit-breaker.md).
>
> **Giấy phép Redis:** năm 2024 Redis chuyển sang giấy phép **không còn là mã nguồn mở theo OSI** (RSAL/SSPL). Linux Foundation tạo fork **Valkey** (được AWS, Google… hỗ trợ). Từ **Redis 8**, Redis thêm lựa chọn giấy phép **AGPLv3**. Khi chọn sản phẩm, cần xem xét yếu tố **license** này.

---

## 💡 Ý chính

> - **Web containers** cho services: dùng **giống web application**, cân nhắc **gần như giống hệt** → **không nhắc lại**.
> - **Object caching**: sẽ bàn **Memcached** và **Redis**.
> - **Asynchronous messaging**: **RabbitMQ** và **Kafka** là **messaging queue chủ lực**; **Redis** dùng cho **một trường hợp đặc biệt**, cũng sẽ bàn.
> - **Deployment microservices** **rất khó** (nhiều service, nhiều instance), chủ yếu xử lý bằng **Kubernetes**, bàn trong **module Deployment**.
> - **Service mesh** (vd **Netflix**, **Istio**) **chưa có** trong danh sách chủ đề, **sẽ bổ sung sau**.
> - **Trọng tâm hiện tại**: **object caching** và **asynchronous processing**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**web containers, we can use** pretty much whatever we have used" | **for web containers, we can use** pretty much whatever we used | Thiếu giới từ |
| "the considerations of web containers … **they remain** pretty much the same" | the considerations … **remain** pretty much the same | Thừa đại từ |
| "Object caching, we will consider **Memcache** and Redis" | **For** object caching, we will consider **Memcached** and Redis | Tên sản phẩm đúng là Memcached; thiếu giới từ |
| "**RabbitMQ and Kafka, these are** our major messaging queues" | RabbitMQ and Kafka **are** our major messaging queues | Thừa đại từ |
| "Now, **for deployment perspective, so** microservices deployment is difficult" | **From a deployment perspective**, microservices deployment is difficult | Sai giới từ, thừa "so" |
| "**Netflix and Istio** are two good examples of service mesh" | (giữ nguyên) | Netflix OSS chính xác hơn là bộ thư viện microservices, không phải service mesh đúng nghĩa (xem phần Bổ sung) |
