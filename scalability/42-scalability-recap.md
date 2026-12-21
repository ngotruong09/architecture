# Tổng kết module Scalability

> 🎉 **Chúc mừng đã hoàn thành chủ đề Scalability!** Bài này **ôn nhanh** toàn bộ kiến thức đã học.

---

## 1. Nguyên tắc nền tảng: Decentralization + Independence

- Muốn hệ thống **scalable**, phải:
  - **Phi tập trung (decentralized)**: **không phải monolith**, mà **chia thành các chức năng con**.
  - Các thành phần **hoạt động độc lập (independently)**.
- 🔗 [05 – Scalability principles](05-scalability-principles.md)

---

## 2. Các công cụ hỗ trợ scale

| Kỹ thuật | Giúp scale bằng cách | Bài |
|---|---|---|
| **Caching** | **Giảm tải cho back end** (đặc biệt là tải đọc của DB) | [17](17-caching-for-scalability.md) |
| **Asynchronous processing** | **Phân tán tải theo thời gian** (làm phẳng peak của tải ghi) | [15](15-asynchronous-processing.md), [16](16-async-processing-scalability.md) |

👉 Hai kỹ thuật này **hỗ trợ** scale, nhưng **scalability thực sự** đến từ **nguyên tắc** bên dưới.

---

## 3. Scalability thực sự: Vertical Partitioning + Stateless + (cuối cùng) Partition State

### a. Phân vùng dọc thành service độc lập

- **Vertical partition** hệ thống thành **các service độc lập**.
- 🔗 [06 – Modularity](06-modularity.md), [13 – Monolith issue](13-monolith-scalability-issue.md), [14 – Services & Gateway](14-services-and-gateway.md)

### b. Service stateless khi có thể

- Service **stateless càng nhiều càng tốt**, vì **dễ nhân bản (replicate)** để scale.
- 🔗 [07 – Replication](07-replication.md), [08 – Stateful web](08-stateful-replication-web-app.md), [09 – Stateless web](09-stateless-replication-web-app.md), [10 – Service replication](10-service-replication.md)

### c. Thành phần stateful (database): partition state

- Nơi **không thể stateless**, như **database**, thì sẽ là **stateful**.
- Để đạt **extreme scalability**, phải **phân vùng state (partition data)**.
- ⚠️ **Không nhảy thẳng vào đây.** Đây là **biện pháp cuối cùng**, chỉ dùng khi **không còn cơ chế nào khác** mà **vẫn cần scale**.
- 🔗 [11 – DB replication](11-database-replication.md), [12 – Master-slave/master-master](12-database-replication-configurations.md), [19 – DB partitioning](19-database-partitioning.md), [20 – Range vs Hash](20-range-vs-hash-partitioning.md), [21 – Request routing](21-partitioned-db-request-routing.md)

---

## 4. Hạ tầng (Infrastructure)

> **Chỉ kiến trúc hay thiết kế thôi thì không đủ** để scale. Cần thêm **hạ tầng**.

### a. Load Balancer: thành phần then chốt

| Loại | Tầng | Đặc điểm |
|---|---|---|
| **Hardware LB** (F5) | **L4 và L7** | Rất mạnh, **rất đắt**. Cân nhắc khi **yêu cầu scale rất cao** |
| **Software LB** (NGINX) | **L7** | **Thường là đủ**, **rất tiết kiệm chi phí** |

- 🔗 [03 – Reverse proxy](03-reverse-proxy.md), [24 – LB basics](24-load-balancer-basics.md), [27 – HW vs SW LB](27-hardware-vs-software-load-balancers.md), [28 – L7 LB features](28-l7-load-balancer-features.md)

### b. Discovery Service

- **Quản lý số lượng lớn service** và **health check**.
- 🔗 [25 – Discovery & client-side LB](25-discovery-service-client-side-lb.md), [26 – Discovering LBs](26-discovering-load-balancers.md)

### c. DNS cho Global Scalability

- **DNS làm load balancer (thực chất là router)** cho **global scalability** (GSLB).
- 🔗 [29 – DNS LB](29-dns-load-balancing.md), [30 – GSLB](30-global-server-load-balancing.md), [31 – Active-Active](31-active-active-multi-region-data-sync.md)

### d. Auto Scaling

- 🔗 [32 – Auto scaling](32-auto-scaling.md)

---

## 5. Microservices: extreme scalability

- **Microservices = vertical partition service cùng với database.**
- Điểm then chốt: **phân vùng cả database cùng với service**, tức là **phân vùng dọc hoàn toàn** hệ thống.

### Cái giá

- Phân vùng dọc thì **database cũng bị phân vùng theo chức năng**, dẫn tới **eventually consistent transaction**.
- 👉 Microservices **mang lại scalability rất lớn**, nhưng **kéo theo eventual consistency**.

### Lời khuyên

- **Microservices nên là lựa chọn cuối cùng (last option).**
- **Thiết kế hệ thống sao cho**:
  - **Khi cần**, **có thể phân vùng database**.
  - Hệ thống **xử lý được eventual consistency**.
- 🔗 [18 – Vertical partitioning](18-vertical-partitioning-microservices.md), [33](33-microservices-intro.md) → [41](41-nosql-kafka-extreme-scalability.md)

---

## 6. Sơ đồ tư duy toàn module

```
                              SCALABILITY
                                   │
        ┌──────────────────────────┼───────────────────────────┐
        │                          │                           │
  NGUYÊN TẮC                 KỸ THUẬT                     HẠ TẦNG
  ├ Decentralization         ├ Modularity → Services      ├ Load Balancer (HW L4/L7, SW L7)
  └ Independence             ├ Replication (stateless!)   ├ Discovery Service (+ health check)
                             ├ Caching (giảm READ)        ├ DNS / GSLB (global)
                             ├ Async (làm phẳng WRITE)    └ Auto Scaling
                             └ Partitioning
                                ├ Vertical (microservices)
                                └ Horizontal (range/hash) ← LAST RESORT
                                          │
                                          ▼
                              MICROSERVICES (extreme)
                              ├ Shared nothing (DB + schema riêng)
                              ├ Transaction: 2PC ✘ → SAGA ✔ (compensating)
                              ├ Event-based SAGA (orchestrator + queue)
                              └ NoSQL (aggregate) + Kafka (partition key)
                                          │
                                          ▼
                              ⚠ Cái giá: EVENTUAL CONSISTENCY
```

---

## 7. Mục lục toàn module

| # | Bài | Chủ đề |
|---|---|---|
| 00 | [Overview](00-overview.md) | Tổng quan module |
| 01 | [Performance vs Scalability](01-performance-vs-scalability.md) | Scalability = performance under variable load |
| 02 | [Vertical vs Horizontal](02-vertical-vs-horizontal-scaling.md) | Scale up vs scale out |
| 03 | [Reverse Proxy](03-reverse-proxy.md) | Một địa chỉ cho nhiều instance |
| 04 | [Initial System](04-initial-system.md) | Hệ thống 3 tầng ban đầu |
| 05 | [Principles](05-scalability-principles.md) | Decentralization + Independence |
| 06 | [Modularity](06-modularity.md) | Bước đầu: code mô-đun |
| 07 | [Replication](07-replication.md) | Stateless vs stateful |
| 08 | [Stateful Web](08-stateful-replication-web-app.md) | Sticky session, giới hạn |
| 09 | [Stateless Web](09-stateless-replication-web-app.md) | Shared cache, cookie |
| 10 | [Service Replication](10-service-replication.md) | Lock trên tài nguyên chung |
| 11 | [DB Replication](11-database-replication.md) | Read replica, backup |
| 12 | [Replication Configs](12-database-replication-configurations.md) | Master–slave (sync/async), master–master |
| 13 | [Monolith Issue](13-monolith-scalability-issue.md) | Không scale riêng được module |
| 14 | [Services & Gateway](14-services-and-gateway.md) | Tách service, aggregator/gateway |
| 15 | [Async Processing](15-asynchronous-processing.md) | Message queue, write-oriented |
| 16 | [Async → Scalability](16-async-processing-scalability.md) | Queue-based load leveling |
| 17 | [Caching](17-caching-for-scalability.md) | Giảm tải đọc |
| 18 | [Vertical Partitioning](18-vertical-partitioning-microservices.md) | DB theo domain = microservices |
| 19 | [DB Partitioning](19-database-partitioning.md) | Horizontal: range, hash |
| 20 | [Range vs Hash](20-range-vs-hash-partitioning.md) | Chọn theo query pattern |
| 21 | [Request Routing](21-partitioned-db-request-routing.md) | Client lib, router, any node |
| 22 | [Horizontal Scaling Recap](22-horizontal-scaling-recap.md) | Tổng kết kỹ thuật scale ngang |
| 23 | [LB Intro](23-load-balancing-intro.md) | LB, discovery, DNS, autoscaling |
| 24 | [LB Basics](24-load-balancer-basics.md) | Phân phối + single IP |
| 25 | [Discovery & Client LB](25-discovery-service-client-side-lb.md) | Registry, heartbeat, embedded LB |
| 26 | [Discovering LBs](26-discovering-load-balancers.md) | DNS (ngoài), config/registry (trong) |
| 27 | [HW vs SW LB](27-hardware-vs-software-load-balancers.md) | F5 vs NGINX, L4 vs L7 |
| 28 | [L7 LB Features](28-l7-load-balancer-features.md) | Proxy, content routing, SSL termination |
| 29 | [DNS LB](29-dns-load-balancing.md) | A record, health check, TTL |
| 30 | [GSLB](30-global-server-load-balancing.md) | DNS routing giữa các region |
| 31 | [Active-Active](31-active-active-multi-region-data-sync.md) | Master–master async giữa region |
| 32 | [Auto Scaling](32-auto-scaling.md) | Monitoring, autoscaler, image |
| 33 | [Microservices Intro](33-microservices-intro.md) | Khi nào nên, khi nào không |
| 34 | [Microservices Motivation](34-microservices-motivation.md) | Scalability + frequent deployment |
| 35 | [SOA](35-service-oriented-architecture.md) | Common schema, single DB |
| 36 | [Shared Nothing](36-microservices-shared-nothing.md) | DB riêng, schema riêng, transform |
| 37 | [Transactions & 2PC](37-microservices-transactions-2pc.md) | 2PC, 3PC không scale |
| 38 | [SAGA](38-saga-compensating-transactions.md) | Compensating transaction, ACID của SAGA |
| 39 | [Communication Models](39-microservices-communication-models.md) | Sync vs async |
| 40 | [Event-based SAGA](40-event-based-saga.md) | Orchestrator + queue, idempotent, outbox |
| 41 | [NoSQL & Kafka](41-nosql-kafka-extreme-scalability.md) | Aggregate schema, partition key |
| 42 | **Recap** (bài này) | Tổng kết |

---

> 💡 **Ý chính toàn module:**
> 1. **Nguyên tắc**: **Decentralization + Independence**.
> 2. **Hỗ trợ**: **Caching** (giảm tải back end) + **Async** (phân tán tải theo thời gian).
> 3. **Cốt lõi**: **vertical partition thành service độc lập**, **stateless khi có thể**, và **partition state (DB) là biện pháp cuối cùng**.
> 4. **Hạ tầng**: **Load balancer** (software thường đủ, hardware khi cần), **Discovery service**, **DNS/GSLB** cho global, **Auto scaling**.
> 5. **Microservices** = phân vùng dọc **cả service lẫn database**, cho **extreme scalability** nhưng phải trả giá bằng **eventual consistency**. 👉 **Lựa chọn cuối cùng**, nhưng **nên thiết kế sẵn** để khi cần thì partition được DB và xử lý được eventual consistency.

Chủ đề tiếp theo: **một module mới**.
