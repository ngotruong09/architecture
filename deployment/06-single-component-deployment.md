# Bài 06: Triển khai một thành phần đơn lẻ: các bước và vấn đề

> Muốn hiểu cách deploy **cả hệ thống**, trước hết hãy hiểu cách deploy **một thành phần**. Hiểu được cách deploy một thành phần thì **về cơ bản sẽ hiểu** cách deploy **nhiều thành phần** trong hệ thống.

---

## 1. Ví dụ: deploy một Web Application (Java)

**Vì sao chọn web application?** Xét về **deployment**, web application **rất giống RESTful application**. Hiểu cái này là hiểu cả cái kia.

### Chia nhỏ việc deploy thành các lớp

```
   ┌──────────────────────────────────────────────┐
   │ ⑤ WEB APPLICATION   (copy file JAR/WAR vào   │  ← ứng dụng của ta
   │                      thư mục của container)  │
   ├──────────────────────────────────────────────┤
   │ ④ WEB CONTAINER     (vd: Tomcat, Jetty)       │
   ├──────────────────────────────────────────────┤
   │ ③ JAVA VIRTUAL MACHINE (JVM / JDK / JRE)      │  ← giả định app viết bằng Java
   ├──────────────────────────────────────────────┤
   │ ② OPERATING SYSTEM  (Linux, Windows…)         │
   ├──────────────────────────────────────────────┤
   │ ① HOST MACHINE      (máy chủ vật lý)          │
   └──────────────────────────────────────────────┘
     + ⚙️ CẤU HÌNH MÔI TRƯỜNG cho TỪNG công cụ đã cài
       (biến môi trường, JAVA_HOME, cổng, heap size, datasource, log…)
```

| Bước | Việc phải làm |
|---|---|
| ① | Có **máy chủ (host machine)** |
| ② | Cài **hệ điều hành** lên máy |
| ③ | Cài **Java Virtual Machine**, giả định web app **viết bằng Java** |
| ④ | Cài một **web container** |
| ⑤ | **Deploy web application** lên trên, tức là **copy các file JAR/WAR** vào **thư mục dành cho JAR/WAR** của web container |
| ⚙️ | Với **mỗi công cụ** đã cài, phải **cấu hình môi trường** |

> Đó là **khá nhiều thứ** phải xử lý chỉ để deploy **một** thành phần.

---

## 2. Vấn đề khi làm thủ công

| Vấn đề | Giải thích |
|---|---|
| **Dễ sai sót (error prone)** | Có thể **mắc lỗi** khi thực hiện các bước deploy |
| **Tốn thời gian (time consuming)** | Phải **tải hoặc copy bộ cài**, rồi **cài lên máy**. Việc này mất thời gian |
| **Lặp đi lặp lại (repetitive)** | Đây **không phải thành phần duy nhất**, cũng **không phải instance duy nhất** cần deploy web app hay RESTful service. Còn **rất nhiều thành phần khác** và **rất nhiều instance** của chúng phải làm y hệt |

```
   Web App  ×3 instance  ─┐
   Order Svc ×3          ├─►  mỗi cái: host → OS → JVM → container → app → cấu hình
   Catalog Svc ×3        │                     (lặp lại hàng chục, hàng trăm lần)
   Inventory Svc ×3      │                          → sai sót × thời gian × lặp lại
   ...                  ─┘
```

→ Deploy **dù chỉ một thành phần** cũng là một **quy trình phức tạp, nhiều bước**.

**Bước tiếp theo:** tìm cách **đơn giản hóa** quy trình này và **giải quyết** các vấn đề vừa liệt kê.

---

> **📝 Bổ sung, ngoài bài giảng: các vấn đề "ngầm" khác**
> - **Configuration drift:** cài tay trên nhiều máy, lâu dần mỗi máy **lệch nhau một chút** (bản vá OS khác, phiên bản JVM khác, file cấu hình sửa tay). Kết quả là lỗi "**chỉ xảy ra trên server số 3**".
> - **Snowflake server** (máy "bông tuyết"): máy được chỉnh tay đến mức **độc nhất**, **không ai dựng lại được** nếu nó hỏng.
> - **Pets vs Cattle:**
>   - "**Thú cưng**": mỗi server có tên, được chăm sóc riêng, ốm thì chữa.
>   - "**Đàn gia súc**": server giống hệt nhau, hỏng thì **thay mới** từ cùng một khuôn.
>
>   Hướng giải quyết của các bài sau (VM image, container image) là biến server thành "**cattle**".
>
> **Xu hướng làm gọn các lớp:**
> - **Spring Boot**, Quarkus, Micronaut **nhúng sẵn web container** (Tomcat, Jetty, Netty) vào ứng dụng, tạo ra **một file JAR chạy được** (`java -jar app.jar`). Như vậy **lớp ④ biến mất** khỏi việc cài đặt riêng.
> - Kết hợp container image (bài sau): **JVM + app** được đóng gói chung, nên **lớp ③ cũng nằm trong image**.

---

## 💡 Ý chính

> - Hiểu deploy **một thành phần** là hiểu deploy **cả hệ thống**. Web app là ví dụ tốt, vì nó **giống RESTful service** về mặt deploy.
> - Deploy một web app Java gồm các lớp:
>   1. **Host machine**;
>   2. **OS**;
>   3. **JVM**;
>   4. **Web container**;
>   5. **Web app** (copy JAR/WAR);
>
>   cộng với **cấu hình môi trường** cho từng công cụ.
> - Làm thủ công thì:
>   - **dễ sai sót**;
>   - **tốn thời gian** (tải và cài đặt);
>   - **lặp lại** cho rất nhiều thành phần và instance.
> - Cần **đơn giản hóa** quy trình này. Đây là chủ đề của các bài tiếp theo.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "copy some JAR files in the JAR file area or **VO file** area of web container" | …JAR file area or **WAR file** area | Nghe nhầm WAR → VO |
| "multiple components within **a systems**" | within **a system** | Sai số |
| "they **resemble very much like** restful applications" | they **closely resemble** RESTful applications | Thừa "like" |
| "then **it's it's** going to take time" | then **it's** going to take time | Lặp từ |
| "makes deployment of a component **pretty involved in a complex** process" | makes deployment of a component **a pretty involved and complex** process | Nghe nhầm "and" → "in" |
