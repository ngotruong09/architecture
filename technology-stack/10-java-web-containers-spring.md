# Bài 10: Java Web Containers, Application Servers và Spring Framework

> Đến giờ ta đã xem các giải pháp phục vụ **static** và **dynamic web content** bằng **Apache** và **NGINX** ([bài 04](04-apache-web-server-functions.md) đến [bài 09](09-nginx-in-architecture.md)). Bài này bàn trường hợp **dynamic content có business logic phức tạp hơn**: khi đó ta dùng **Java web container**, **application server**, và **Spring Framework**.

---

## 1. Khi nào cần web container?

```
   Dynamic content, logic ĐƠN GIẢN                Dynamic content, logic PHỨC TẠP
   ─────────────────────────────                  ──────────────────────────────
   Script: PHP / Python / Perl                    JAVA (hướng đối tượng)
   Host trên: Apache / NGINX           ──────►    Host trên: WEB CONTAINER
                                                  (Servlet engine)
```

- Giả sử phải phục vụ **dynamic web content** có **business logic phức tạp hơn một chút**, mà ta **không muốn diễn đạt** bằng **ngôn ngữ script** như **PHP, Python hay Perl** (loại dễ host trên **Apache** hay **NGINX**).
- Khi đó ta dùng **web container**, nơi có thể viết **business logic phức tạp** bằng **Java**:
  - Java là **ngôn ngữ hướng đối tượng (object-oriented)**,
  - **phù hợp hơn** để viết **business logic phức tạp**.

---

## 2. Web container: Servlet engine

- Các web container **cung cấp Servlet engine**.

| Thành phần | Dùng để |
|---|---|
| **Servlet** | Viết **business logic** |
| **JSP** | Thể hiện **presentation** (phần trình bày) |

### Hai web container mã nguồn mở phổ biến

| Web container | Ghi chú |
|---|---|
| **Tomcat** | Mã nguồn mở, cung cấp Servlet engine, **phổ biến** |
| **Jetty** | Mã nguồn mở, cung cấp Servlet engine, **phổ biến** |

- **Còn nhiều lựa chọn khác**, nhưng đây là **hai lựa chọn rất phổ biến và xuất sắc** nếu ta cần web container để **host Servlet và JSP**.

---

## 3. Lựa chọn khác: Application Server đầy đủ (full-fledged)

```
   ┌───────────── APPLICATION SERVER ─────────────┐
   │  ┌──────────────┐                            │
   │  │Servlet engine│  ◄── WEB CONTAINER chỉ có  │
   │  └──────────────┘      phần này              │
   │  + EJB container                             │
   │  + Session clustering                        │
   │  + Connection pooling                        │
   │  + Caching                                   │
   │  + JMX                                       │
   │  + JMS                                       │
   │  + rất nhiều tính năng khác                  │
   └──────────────────────────────────────────────┘
```

- Ngoài **Servlet engine**, application server còn có **EJB container**.
- Nó cung cấp **session clustering**, **connection pooling**, **caching**, **JMX**, **JMS**, và **hàng loạt tính năng khác**.

| Application server | License |
|---|---|
| **JBoss**, **WildFly** | **Mã nguồn mở** |
| **WebLogic** | Thương mại, **chi phí license rất lớn**. Từng **cực kỳ phổ biến** |
| **WebSphere** | Thương mại, **chi phí license rất lớn**. Từng **cực kỳ phổ biến** |

### Có đáng trả tiền không?

- Application server **thường đi kèm chi phí license khổng lồ**.
- **Đôi khi không đáng** trả **nhiều tiền đến thế**, vì **cùng chức năng đó** có thể đạt được bằng **web container kết hợp Spring Framework**.

| Phương án | Chi phí | Chức năng |
|---|---|---|
| **Application server thương mại** (WebLogic, WebSphere) | **Rất cao** | Đầy đủ |
| **Web container + Spring Framework** | Thấp (mã nguồn mở) | **Đạt được cùng chức năng** |

---

## 4. Spring Boot: cách khác để chạy web container

```
   CÁCH TRUYỀN THỐNG                       SPRING BOOT
   ┌─────────────────────┐                 ┌───────────────────────────┐
   │   Web container     │                 │   Java application        │
   │   (Tomcat / Jetty)  │                 │  ┌─────────────────────┐  │
   │  ┌───────────────┐  │                 │  │ EMBEDDED Tomcat     │  │
   │  │  ứng dụng     │  │                 │  │ (hoặc Jetty)        │  │
   │  │  deploy vào   │  │                 │  └─────────────────────┘  │
   │  └───────────────┘  │                 │   + ứng dụng của ta       │
   └─────────────────────┘                 └───────────────────────────┘
```

- Nếu dùng **Spring Framework** (thứ mà **hầu như web application nào ngày nay cũng dùng**), thì **cách khác** để chạy web container là **chạy qua Spring Boot**.
- **Spring Boot chạy như một Java application**, và có **web container Tomcat nhúng sẵn (embedded)** bên trong.
- Ta **cũng có lựa chọn chạy Jetty** cùng với nó.
- → Đây là **cách ta chạy web container**.

### Web container không chỉ cho web application

- Web container chạy được **không chỉ web application**, mà cả **RESTful service**.
- Và **luôn có thể dùng** chúng **cùng Spring Framework**.

> Nhắc lại [bài 03](03-web-platform-products-roadmap.md): Spring Boot phổ biến nhưng **dùng embedded container** (Jetty/Tomcat), nên thảo luận vẫn tập trung vào web container.

---

## 5. Kiến trúc MVC trong web application

- Khi viết **web application**, việc **áp dụng kiến trúc MVC** vừa là **thông lệ phổ biến (common practice)**, vừa là **best practice**.
- **MVC = Model – View – Controller**.
- Có **nhiều framework** để hiện thực kiến trúc MVC. **Framework phổ biến nhất hiện nay** cho MVC là **Spring**.

```
   Request ──► CONTROLLER ──► MODEL ──► VIEW (JSP) ──► Response
              (servlet)      (servlet)  (presentation)
              └──────── việc CHUYỂN QUYỀN ĐIỀU KHIỂN giữa các phần ────────┘
                         do MVC FRAMEWORK (SPRING) đảm nhận
```

| Thành phần MVC | Hiện thực bằng |
|---|---|
| **Controller** | Dạng **servlet** |
| **Model** | Dạng **servlet** |
| **View** (presentation layer) | **JSP** |
| **Chuyển quyền điều khiển** từ controller → model → JSP (view) | **MVC framework**, tức **Spring**, lo |

> 🎯 **Best practice**: dùng **kiến trúc MVC** trong web application, và dùng **Spring Framework** để hiện thực MVC.

---

## 6. Spring Framework: nhiều hơn MVC

- Spring Framework **không chỉ** cung cấp framework cho **kiến trúc MVC**.
- Nó còn cung cấp **nhiều khả năng cốt lõi (core capabilities)** khác, **quan trọng cho mọi web application**, và **cả cho mọi service**. Ví dụ khi viết **RESTful service**, các khả năng này **cũng hữu ích**.
- Spring Framework **chạy như một container bên trong web container**.

```
   ┌──────────────── WEB CONTAINER (Tomcat / Jetty) ────────────────┐
   │   ┌────────────── SPRING CONTAINER ──────────────┐             │
   │   │  • Inversion of Control (IoC)                │             │
   │   │  • Model-View-Controller (MVC)               │             │
   │   │  • JDBC templates                            │             │
   │   │  • Connection pools                          │             │
   │   │  • ... nhiều khả năng khác                   │             │
   │   └──────────────────────────────────────────────┘             │
   └────────────────────────────────────────────────────────────────┘
```

### Các khả năng chính nên tìm hiểu

| Khả năng | Ý nghĩa *(diễn giải thêm)* |
|---|---|
| **Inversion of Control (IoC)** | Spring tạo và "tiêm" (inject) các đối tượng phụ thuộc thay cho code tự tạo |
| **Model-View-Controller** | Framework MVC cho web |
| **JDBC templates** | Đơn giản hóa truy cập database qua JDBC |
| **Connection pools** | Quản lý pool kết nối database |
| … | **Còn nhiều khả năng khác** |

- **Nếu chưa từng làm việc với Spring container**, bạn nên **tìm hiểu các khả năng này**.

### Vì sao chúng quan trọng?

| Lợi ích | Giải thích |
|---|---|
| **Tạo cấu trúc** cho ứng dụng | Các khả năng này **đem lại structure** cho ứng dụng |
| **Giảm việc cho developer** | Nếu không có, developer phải viết **rất nhiều boilerplate code**. Spring container **lo hết phần đó** |

> 🎯 Đây là thứ **nên tìm hiểu** nếu bạn **chưa biết tới Spring container**.

---

> **📝 Bổ sung, ngoài bài giảng: bức tranh hiện tại (2026)**
>
> **Java EE → Jakarta EE.** Java EE được chuyển cho Eclipse Foundation và đổi tên thành **Jakarta EE**. Từ **Jakarta EE 9 (2020)**, package `javax.*` đổi thành **`jakarta.*`** (vd `jakarta.servlet`). **Spring Framework 6+ / Spring Boot 3+** yêu cầu **Java 17+** và dùng **namespace Jakarta**, nên khi nâng cấp ứng dụng cũ phải đổi import.
>
> **Về MVC trong Spring.** Trong Spring MVC, chỉ có **một servlet** là **`DispatcherServlet`** (front controller). Các controller là **class Java thường** có annotation `@Controller` / `@RestController`, còn model là **POJO**. Bài giảng nói "controller và model dạng servlet" theo nghĩa rộng: chúng **chạy trong servlet engine**.
>
> **Về View.** **JSP** ngày nay **ít được dùng cho dự án mới**: Spring Boot **không khuyến khích JSP** khi đóng gói JAR với container nhúng. Phổ biến hơn là:
> - **Thymeleaf** (template phía server), hoặc
> - **SPA** (React, Angular, Vue) gọi **REST/JSON API** do Spring cung cấp.
>
> **Về application server.**
> - **WebLogic** thuộc **Oracle**; **WebSphere** thuộc **IBM**, bản nhẹ là **WebSphere Liberty / Open Liberty**.
> - **WildFly** là bản cộng đồng, **JBoss EAP** là bản thương mại của Red Hat.
> - Các lựa chọn khác: **Payara**, **TomEE** (Tomcat + Jakarta EE).
> - **EJB** phần lớn đã được thay bằng **Spring** hoặc **CDI**.
>
> **Spring Boot thay thế "tính năng application server" thế nào?**
>
> | Tính năng app server | Tương đương với Spring / hệ sinh thái |
> |---|---|
> | Connection pooling | **HikariCP** (mặc định trong Spring Boot) |
> | Caching | **Spring Cache** + Caffeine / Redis |
> | JMS | **Spring JMS**, **Spring Kafka**, Spring AMQP |
> | Session clustering | **Spring Session** (lưu session vào Redis/JDBC) |
> | JMX / giám sát | **Spring Boot Actuator** + Micrometer (Prometheus) |
> | Transaction | **`@Transactional`** của Spring |
>
> **Ngoài Spring:** **Quarkus**, **Micronaut**, **Helidon** là các framework Java hướng cloud-native, khởi động nhanh, hỗ trợ biên dịch native bằng **GraalVM**.

---

## 💡 Ý chính

> - Khi dynamic content có **business logic phức tạp** mà **không muốn viết bằng script** (PHP/Python/Perl trên Apache/NGINX) → dùng **web container** và viết bằng **Java** (hướng đối tượng, hợp với logic phức tạp).
> - **Web container** cung cấp **Servlet engine**: **business logic** viết bằng **Servlet**, **presentation** bằng **JSP**. Hai web container **mã nguồn mở phổ biến, xuất sắc**: **Tomcat** và **Jetty**.
> - **Application server** đầy đủ: thêm **EJB container**, **session clustering, connection pooling, caching, JMX, JMS**… **JBoss/WildFly** mã nguồn mở; **WebLogic, WebSphere** từng cực phổ biến nhưng **chi phí license rất lớn**, thường **không đáng**, vì **web container + Spring Framework** cho **cùng chức năng**.
> - **Spring Boot**: chạy như **Java application**, có **Tomcat nhúng** (hoặc chọn **Jetty**). Web container chạy được **cả web application lẫn RESTful service**, luôn dùng được **cùng Spring**.
> - **MVC** là **best practice** cho web application. **Spring** là framework MVC **phổ biến nhất**: controller/model dạng **servlet**, view là **JSP**, Spring lo **chuyển quyền điều khiển** giữa chúng.
> - **Spring Framework** chạy như **container bên trong web container**, cung cấp **IoC, MVC, JDBC templates, connection pools**… Các khả năng này **tạo cấu trúc** cho ứng dụng và **loại bỏ boilerplate code**. Hữu ích cho **cả web application lẫn service**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "or **a per script**" | or **a Perl script** | Nghe nhầm |
| "Apache web server or **engine X** web server" | **NGINX** web server | NGINX đọc là "engine-x", transcript ghi theo âm |
| "**J S P**" | **JSP** | Viết đúng thuật ngữ |
| "web containers **which provides**" | web containers **which provide** | Sai số ít/nhiều |
| "Tomcat and **jetti** / **Jetti**" | **Jetty** | Sai chính tả tên sản phẩm |
| "they have **Ejb** container" | **EJB** container | Viết đúng thuật ngữ |
| "They provide **session clustering connection pooling caching, jmx, jms**" | session clustering, connection pooling, caching, **JMX, JMS** | Thiếu dấu phẩy, viết hoa thuật ngữ |
| "**JBoss Wildfly, they, they are** open source" | **JBoss and WildFly are** open source | Nói vấp; viết đúng tên WildFly |
| "**spring** framework / **spring boot**" | **Spring** Framework / **Spring Boot** | Viết hoa tên sản phẩm |
| "if we want to run our restful service **for that. Also** we can use web containers" | to run our **RESTful** service, we can **also** use web containers **for that** | Ngắt câu sai |
| "**NVC** architecture" (xuất hiện nhiều lần) | **MVC** architecture | Nghe nhầm "M" thành "N" |
| "**the framework the most popular framework**" | the most popular framework | Lặp |
| "controllers and model in the form of **sublet**" | in the form of **servlets** | Nghe nhầm |
| "**is taken care by** the NVC framework" | **is taken care of by** the MVC framework | Thiếu giới từ |
| "**key key** capabilities" | **key** capabilities | Lặp |
| "it takes away **lot of** work … write **lot of boiler plate** code" | **a lot of** work … **a lot of boilerplate** code | Thiếu mạo từ; viết liền "boilerplate" |
| "**So there is something** that you would like to check out" | **So that is something** you would like to check out | Nghe nhầm |
