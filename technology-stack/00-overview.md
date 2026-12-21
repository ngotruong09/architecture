# 00. Tổng quan module Technology Stack (Lựa chọn nền tảng & công nghệ)

> Bắt đầu **module mới: Technology Stack**. Một trong những việc **quan trọng nhất** của kiến trúc sư là **lựa chọn nền tảng (platform), công cụ (tool), framework hay công nghệ** (gọi tên gì cũng được) cho **mọi giải pháp** mà mình thiết kế. Bài này giới thiệu **vì sao** phải chọn, **chọn dựa trên tiêu chí nào**, và **lộ trình** của module.

---

## 1. Kiến trúc sư phải chọn sản phẩm cho từng lớp của hệ thống

Lấy ví dụ ta đang xây một **hệ thống thương mại điện tử (e-commerce)**. Hệ thống này có **nhiều lớp (layer)** khác nhau:

```
   ┌───────────────────────────────────────────────────────────┐
   │                 HỆ THỐNG E-COMMERCE                       │
   ├───────────────────────────────────────────────────────────┤
   │  FRONT-END        → reverse proxy? web server?            │
   ├───────────────────────────────────────────────────────────┤
   │  SERVICES         → framework / nền tảng nào?             │
   ├───────────────────────────────────────────────────────────┤
   │  DATABASES        → RDBMS (Oracle, SQL Server)            │
   │                     hay NoSQL?                            │
   ├───────────────────────────────────────────────────────────┤
   │  ANALYTICS        → nền tảng phân tích nào?               │
   └───────────────────────────────────────────────────────────┘
        Mỗi lớp  ⇒  phải CHỌN một (hoặc vài) SẢN PHẨM cụ thể
```

Với **mỗi lớp**, ta phải **chọn những sản phẩm cụ thể**. Ví dụ:

| Lớp | Câu hỏi lựa chọn |
|---|---|
| **Database** | Dùng database nào? Một **RDBMS** như **Oracle**, **SQL Server**, hay chọn **NoSQL database**? **Dựa trên cơ sở nào** để chọn? |
| **Front-end** | **Dựa trên cơ sở nào** để chọn **reverse proxy**, chọn **web server**? |

→ Để đưa ra được **thiết kế giải pháp (solution design)** cho bất kỳ hệ thống nào, ta phải đưa ra **rất nhiều lựa chọn** về **platform và framework**.

> 🎯 Module này trả lời: **ra quyết định thế nào**, **dựa trên cơ sở nào** để chọn một platform cụ thể, và **từ đó tạo ra giải pháp** ra sao.

---

## 2. Các lớp sẽ đi qua trong module

```
     WEB  ──►  WEB SERVICES  ──►  DATA STORES  ──►  ANALYTICS
```

Với **mỗi lớp**, ta sẽ **chọn một sản phẩm nền tảng (platform product)** và **phân tích nó** theo quy trình dưới đây.

---

## 3. Quy trình đánh giá và lựa chọn một platform product

```
 ① CHỨC NĂNG            ② YÊU CẦU PHI CHỨC NĂNG       ③ SUY RA USE CASE
 (Functionality)        (Non-functional)              phù hợp
 Có đáp ứng ĐỦ   ──►    • Performance          ──►    Sản phẩm này được
 chức năng cần?         • Scalability                 xây ra cho loại
                        • Availability                bài toán nào?
                        • Reliability                       │
                                                            ▼
                         ⑤ KIẾN TRÚC GIẢI PHÁP    ◄──  ④ SO SÁNH
                            END-TO-END                 với các sản phẩm
                                                       khác cùng đáp ứng
                                                       yêu cầu tương tự
                                                       → chọn cái PHÙ HỢP NHẤT
```

### ① Chức năng (Functionality)

Mỗi sản phẩm có **một tập chức năng** gắn với nó. Ví dụ:

| Loại sản phẩm | Chức năng cần xem xét |
|---|---|
| **Database** | Hỗ trợ **loại schema** nào? Chịu được **tải đọc (read load)** và **tải ghi (write load)** ra sao? |
| **Web server** (front-end) | Có hỗ trợ **caching** không? Có thể đóng vai trò một **reverse proxy** tốt không? |

> ⚠️ **Trước khi chọn bất kỳ sản phẩm nào**, phải **chắc chắn** sản phẩm đó cung cấp **đầy đủ mọi chức năng** ta đang cần.

### ② Yêu cầu phi chức năng (Non-functional requirements)

Với sản phẩm đang xem xét, ta tìm hiểu:

| Câu hỏi | Thuộc tính |
|---|---|
| Sản phẩm **chạy nhanh** đến đâu? | **Performance** (xem [system-performance](../system-performance/00-overview.md)) |
| Sản phẩm **scale** thế nào? | **Scalability** (xem [scalability](../scalability/00-overview.md)) |
| Platform này **đảm bảo (guarantee)** gì về **availability** và **reliability**? | **Availability, Reliability** (xem [reliability](../reliability/00-overview.md)) |

### ③ Suy ra use case phù hợp

Khi đã nắm **toàn bộ thông tin** về chức năng và phi chức năng, ta có thể **suy ra (deduce)** sản phẩm này **được xây dựng cho loại use case nào**.

### ④ So sánh với các sản phẩm khác

- Đem sản phẩm **so sánh với nhiều sản phẩm khác** đang có, những sản phẩm **cũng đáp ứng các yêu cầu tương tự**.
- Với **chính hệ thống ta đang thiết kế**, xem đâu là **lựa chọn đúng**, **sản phẩm nào phù hợp nhất (fits the best)**.

### ⑤ Kiến trúc giải pháp end-to-end

Thông qua **quá trình** chọn và so sánh trên cho từng lớp, ta sẽ **kiến trúc (architect) một giải pháp end-to-end** hoàn chỉnh.

---

> **📝 Bổ sung, ngoài bài giảng: công cụ hỗ trợ ra quyết định chọn công nghệ**
>
> | Công cụ / Khái niệm | Ý nghĩa |
> |---|---|
> | **Ma trận so sánh có trọng số (weighted decision matrix)** | Liệt kê tiêu chí (chức năng, performance, scalability, availability, chi phí, license, kỹ năng đội ngũ, hệ sinh thái/cộng đồng, vendor lock-in…), gán trọng số, chấm điểm từng ứng viên |
> | **ADR (Architecture Decision Record)** | Ghi lại **bối cảnh, các phương án đã cân nhắc, quyết định và hệ quả** của mỗi lựa chọn công nghệ, để sau này biết *vì sao* đã chọn |
> | **PoC (Proof of Concept) / benchmark** | Thử nghiệm thực tế với tải và dữ liệu giống production trước khi cam kết, thay vì chỉ tin tài liệu của nhà cung cấp |
> | **Technology Radar** (ThoughtWorks) | Phân loại công nghệ theo **Adopt / Trial / Assess / Hold** để quản lý danh mục công nghệ của tổ chức |
> | **TCO (Total Cost of Ownership)** | Không chỉ giá license, mà cả chi phí vận hành, hạ tầng, đào tạo, nâng cấp |
>
> Ví dụ ứng viên thường gặp cho từng lớp:
>
> | Lớp | Ứng viên phổ biến |
> |---|---|
> | Web / reverse proxy | Nginx, HAProxy, Apache HTTP Server, Envoy, Traefik |
> | Web services | Spring Boot, Node.js, .NET, Go; API Gateway (Kong, AWS API Gateway) |
> | Data stores | RDBMS: Oracle, SQL Server, PostgreSQL, MySQL · NoSQL: MongoDB, Cassandra, Redis, DynamoDB · Search: Elasticsearch/OpenSearch |
> | Analytics | Kafka, Spark, Flink, Hadoop, data warehouse (Snowflake, BigQuery, Redshift) |

---

## 💡 Ý chính

> - **Lựa chọn platform / tool / framework / công nghệ** là một trong những việc **quan trọng nhất** của kiến trúc sư khi thiết kế bất kỳ giải pháp nào.
> - Hệ thống (vd **e-commerce**) có nhiều lớp: **front-end, services, databases, analytics**. **Mỗi lớp** đều phải **chọn sản phẩm cụ thể** (vd database: **RDBMS như Oracle/SQL Server hay NoSQL**; front-end: **reverse proxy, web server** nào).
> - Module đi qua các lớp: **Web → Web services → Data stores → Analytics**, mỗi lớp chọn một **platform product** để phân tích.
> - **Quy trình đánh giá** một sản phẩm:
>   1. **Chức năng**: phải đáp ứng **đủ mọi chức năng** cần (vd database: loại schema, tải đọc/ghi; web server: caching, reverse proxy).
>   2. **Phi chức năng**: **performance, scalability, availability, reliability** mà sản phẩm đảm bảo.
>   3. **Suy ra use case** mà sản phẩm được xây dựng cho.
>   4. **So sánh** với các sản phẩm khác cùng đáp ứng yêu cầu tương tự, chọn cái **phù hợp nhất** cho hệ thống của mình.
>   5. Từ đó **kiến trúc giải pháp end-to-end**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "Are we going to use **in our DBMS like Oracle SQL Server**" | Are we going to use **an RDBMS like Oracle or SQL Server** | Nghe nhầm "an RDBMS" thành "in our DBMS"; thiếu "or" giữa hai sản phẩm |
| "or we are going to go for **no SQL** databases" | **NoSQL** databases | Viết đúng là NoSQL |
| "in order to come up with a **solution designed** for any system" | come up with a **solution design** for any system | Nghe nhầm |
| "for each of **these layer will pick** a product" | for each of **these layers, we will pick** a product | Thiếu "s" và chủ ngữ |
| "we will look at what kind of **schema supports**" | what kind of **schema it supports** | Thiếu chủ ngữ "it" |
