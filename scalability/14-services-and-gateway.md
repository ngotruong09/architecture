# Tách Monolith thành Services và Gateway / Aggregator Service

---

## 1. Đã tách monolith thành các service

Vì cần các service độc lập, ta **tách monolith thành các service riêng**: **User service**, **Catalog service**, **Order service**, **Inventory service**, **Notification service**…

```
                     ┌─► User Service      ─┐
                     ├─► Catalog Service   ─┤
   Web App ──────────┼─► Order Service     ─┼──► Database (chung)
                     ├─► Inventory Service ─┤
                     └─► Notification Svc  ─┘
```

### Nhưng chưa độc lập hoàn toàn

Vẫn còn **một số phụ thuộc**:
- **Dùng chung database (common database).**
- Nếu dùng **SOAP**, sẽ có **phụ thuộc vào WSDL/schema**: client và service phải dùng chung định nghĩa schema.
- Với **RESTful services**, **có thể loại bỏ** loại phụ thuộc schema này.

---

## 2. Những lợi ích đạt được

### a. Scale từng service độc lập

- Ví dụ: **Catalog service có tải rất cao** (vì bất kỳ lý do gì), còn các service khác tải **không đổi hoặc thấp**.
- 👉 Chỉ cần **tăng số instance của Catalog service**.

```
   User ×2   Catalog ×6   Order ×2   Inventory ×2   Notification ×1
               ↑ chỉ scale phần đang chịu tải
```

### b. Chọn công nghệ độc lập

- Mỗi service có thể dùng **công nghệ khác nhau**:
  - **User service**: **.NET**
  - **Catalog service**: **Java**
  - **Order service**: **C++**
- Chọn công nghệ **không phụ thuộc vào service khác**.

### c. Phát triển độc lập, nhưng chỉ một phần

- Ở **mức độ lớn**, developer của User service **không cần biết** chuyện gì đang xảy ra ở Catalog service.
- **Nhưng vẫn có phụ thuộc**: nếu **dùng chung bảng (table) trong database**:
  - Không thể nói "tôi sửa schema và **không ảnh hưởng gì** tới service khác".
  - **Có thể có hoặc không** ảnh hưởng, nên **phải kiểm tra** và **luôn ý thức (cognizant)** về điều đó.
- 👉 **Phát triển độc lập một phần (partial).**

### d. Triển khai độc lập, cũng chỉ một phần

- Nếu **patch cho User service** **hoàn toàn độc lập** với service khác, thì **chỉ cần deploy User service**.
- Nhưng nếu **dùng chung thư viện (common library)** hoặc **thay đổi schema DB**, thì **không deploy độc lập được** mà **phải deploy cùng nhau**.

| Lợi ích | Mức độ |
|---|---|
| Scale độc lập | ✅ Đầy đủ |
| Công nghệ độc lập | ✅ Đầy đủ |
| Phát triển độc lập | ⚠️ Một phần, vì còn chung DB và table |
| Triển khai độc lập | ⚠️ Một phần, vì còn chung library và schema |

---

## 3. Cái giá: độ phức tạp tăng lên

- **Trước đây**: web app chỉ **giao tiếp với một business service**.
- **Bây giờ**: web app phải **giao tiếp với tất cả các service**:
  - Phải biết **chức năng nào nằm ở service nào**.
  - Tương tác **trở nên phức tạp**.

### Phía mobile còn tệ hơn

- **Mobile client** cũng phải biết **mỗi chức năng phải gọi đến đâu**.
- **Mobile tệ hơn web app**, vì:
  - **Web app nằm trong hệ thống (internal)**, nên việc nó biết service nào ở đâu và chức năng nào nằm ở service nào **vẫn chấp nhận được**.
  - **Mobile là client bên ngoài (external)**, nên bắt nó biết những điều này là **quá nhiều**.

---

## 4. Giải pháp: Aggregator Service / Gateway Service

Thêm **một service nữa** ở giữa, gọi là **aggregator service** hoặc **gateway service**.

```
   Web App ───┐                         ┌─► User Service      ─┐
              │   REST (interoperable)  ├─► Catalog Service   ─┤
              ├────────────────────────►│                     ├──► Database
   Mobile  ───┘        GATEWAY /        ├─► Order Service     ─┤
                       AGGREGATOR ──────┼─► Inventory Service ─┤
                                        └─► Notification Svc  ─┘
                                  gRPC / Thrift / SOAP / REST (nội bộ)
```

Có **hai lý do** để dùng gateway service:

### Lý do 1: Đơn giản hóa tương tác (giảm workflow complexity)

- Gateway trở thành **điểm liên lạc duy nhất (single point of contact)** cho **mọi client**, dù là web hay mobile.
- Client **chỉ cần biết gateway ở đâu** và **chỉ giao tiếp với gateway**.
- Mọi **tương tác phía sau**, tức là **gọi các service** và **tổng hợp (aggregate) các response**, đều do **gateway hoặc aggregator đảm nhận**.

### Lý do 2: Giao diện interoperable ở gateway, giao thức nhanh ở bên trong

- **Gateway là điểm liên lạc duy nhất**, nên đây là nơi **thực sự cần interoperability** (khả năng tương thích với nhiều loại client).
- **Các service nội bộ** **không cần nhiều interoperability**. Có thì tốt, nhưng không bắt buộc.
- Nếu muốn **giao tiếp giữa các service nội bộ nhanh hơn**:
  - Thay vì **giao thức dạng text** như **REST** hay **SOAP**,
  - có thể dùng **giao thức nhị phân (binary protocol)** như **gRPC** hoặc **Thrift**.
  - Các giao thức này **không interoperable bằng**, nhưng **nhanh hơn về hiệu năng**.

### Chọn giao thức

| Vị trí | Giao thức | Lý do |
|---|---|---|
| **Client → Gateway** (web, mobile) | **REST**, hoặc SOAP nếu cần | **Interoperable**. **Mobile ưu tiên REST**, nên **REST là lựa chọn cho gateway** |
| **Gateway → Internal services** | **SOAP** nếu đã dùng sẵn | Giữ nguyên hệ thống cũ |
| | **gRPC / Thrift** | Khi cần **hiệu năng cao hơn** |
| | **REST** | Khi **không lo ngại về hiệu năng** |

---

## 5. Hiện trạng hệ thống

- ✅ Hệ thống đã **khá tốt**, **sẵn sàng chịu tải cao hơn**.
- ⚠️ **Mối lo duy nhất**: **database vẫn chỉ có một instance cho tải ghi**.
  - **Tải đọc** đã được scale bằng **replication** (read replica).
  - **Tải ghi** vẫn **dồn vào một instance duy nhất**.
  - Khi **tải rất cao**, đây **có thể thành vấn đề**.

> 💡 **Ý chính:**
> - Tách monolith thành **services** giúp **scale độc lập** và **chọn công nghệ độc lập**. **Phát triển và triển khai** chỉ **độc lập một phần**, vì còn chung DB, schema và library.
> - Cái giá là **độ phức tạp tăng**, nhất là với **client bên ngoài (mobile)**.
> - **Gateway/Aggregator service** giải quyết bằng cách làm **điểm liên lạc duy nhất**, **tổng hợp response**, cung cấp **REST interoperable** ra ngoài, và cho phép **giao thức nhị phân nhanh (gRPC/Thrift)** ở bên trong.
> - Còn lại: **tải ghi DB vẫn là một điểm**. Các bài sau sẽ cải thiện tiếp.

---

### Ghi chú sửa lỗi transcript
- "if we are using a **front end schema as soap schema**, then there will be some **visceral** dependencies" → ý là "nếu dùng **SOAP** thì sẽ có **phụ thuộc WSDL/schema**". "Visceral" nhiều khả năng là "WSDL" bị nhận dạng sai.
- "**a.net** service" → "**.NET** service".
- "**called less** aggregator service" → "**called** aggregator service".
- "mobile **site**" → "mobile **side**"; "web **publication**" → "web **application**".
- "a protocol which is **based on a skill**" → "a **text-based** protocol" (ý: REST/SOAP là giao thức dạng text, có thể là "ASCII-based").
