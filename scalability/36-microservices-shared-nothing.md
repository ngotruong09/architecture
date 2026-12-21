# Microservices Architecture: Shared Nothing Architecture

Đã hiểu **SOA** và **giới hạn về scalability** của nó, giờ có thể dễ dàng hiểu **phong cách kiến trúc microservices** là gì, và **làm sao đạt được hai mục tiêu** đặt ra từ đầu ([bài 34](34-microservices-motivation.md)):
1. **Scalability cao**
2. **Deploy thường xuyên** (nhờ **deploy độc lập**)

> 💡 Để đạt mục tiêu này, microservices áp dụng **Shared Nothing Architecture**: **không có gì dùng chung giữa các service**.

| | SOA | Microservices |
|---|---|---|
| **Front-end schema** (interface, XML) | **Dùng chung** | ✅ **Riêng** từng service |
| **Back-end schema** (database) | **Dùng chung** | ✅ **Riêng** từng service |

---

## 1. Back-end: database và schema riêng cho mỗi service

### Cách làm

- **Phân vùng dọc (vertically partition)** các service.
- **Tạo database và schema riêng cho mỗi service**:
  - **Inventory service** có **inventory schema** riêng, nằm trong **database instance riêng**.
  - Như vậy nó **tách biệt về vật lý** với **order schema**, vốn nằm ở **một instance khác**.

### Khác biệt so với SOA

- **SOA**: Shipment service truy cập **cả order schema lẫn shipment schema**.
- **Microservices**: Shipment service **không được truy cập order schema** nữa.
  - Cần dữ liệu order thì **phải gửi request tới Order service**,
  - hoặc dữ liệu **được Order service lấy ra và cung cấp** cho Shipment service.
  - Shipment **không truy cập trực tiếp** order schema.

### Lợi ích

- Vì Shipment **không truy cập trực tiếp** order schema, nên ta **đặt được order schema ở một DB instance hoàn toàn riêng**.
- Thay vì **1 RDBMS instance**, ta có **3 RDBMS instance**, **mỗi service một instance**.
- 👉 **Không cần dùng database phân tán** mà vẫn **phân vùng được hệ thống**, và dùng database **theo kiểu phân vùng, phân tán**.

```
  SOA                                     MICROSERVICES
  Order ─┐                                Order    ──► [ Order DB ]
  Invent ┼──► [ 1 RDBMS (1 máy) ]         Inventory ──► [ Inventory DB ]
  Ship  ─┘    (truy cập chéo schema)      Shipment ──► [ Shipment DB ]
                                          (Shipment cần order data → gọi Order service)
```

---

## 2. Front-end: định nghĩa dữ liệu độc lập

### Cách làm

- **Mỗi service có định nghĩa cấu trúc dữ liệu riêng.**
- **Order** trong Shipment service và **Order** trong Order service là **hoàn toàn riêng biệt, độc lập**:
  - **Tên** của cùng một thuộc tính **có thể khác nhau**.
  - **Số lượng thuộc tính** có thể khác nhau.
  - **Cấu trúc** của order **có thể hoàn toàn khác**.
- 👉 **Rõ ràng là hai service đã được tách rời (decouple).**

### Làm sao hoạt động được? Cần chuyển đổi (transformation)

- Khi **Order service tạo order** và cần **chuyển cho Shipment service**, phải có **ai đó chuyển đổi (transform)** order **từ định dạng của Order service sang định dạng của Shipment service**.
- Ai làm việc chuyển đổi?
  - **Một orchestrator**
  - **Chính Order service**
  - **Web application** gọi hai service đó
- **Thực tế trong hệ thống lớn**: web app **không làm việc này**, mà có **một service trung gian**, ví dụ **aggregator service**:
  1. Aggregator **yêu cầu Order service tạo order**.
  2. Order service tạo xong, Aggregator **lấy order**, **chuyển đổi định dạng**.
  3. Aggregator **gửi order đã chuyển đổi** tới Shipment service.

```
                  ┌───────────────────────────┐
                  │   Aggregator Service      │
                  │  (orchestrate + transform)│
                  └──┬──────────────────────┬─┘
   (1) create order  │                      │ (3) send order
                     ▼                      ▼     (định dạng Shipment)
            ┌─────────────────┐     ┌──────────────────┐
            │ Order Service   │     │ Shipment Service │
            │ Order{id, items,│     │ Order{orderNo,   │
            │  customerId..}  │     │  address, pkgs..}│
            └─────────────────┘     └──────────────────┘
       (2) aggregator nhận order và TRANSFORM sang định dạng Shipment
```

👉 **Front-end schema cũng được tách rời hoàn toàn.**

---

## 3. REST không tự tạo ra loose coupling

- Người ta hay nói: *"Microservices dùng REST nên loosely coupled."*
- **REST có giúp loose coupling**, vì REST **không bắt buộc schema chung**.
- **Nhưng bản thân REST không tạo ra loose coupling.**
- Để có loose coupling, phải **viết code chuyển đổi dữ liệu** từ định dạng này sang định dạng khác.
- 👉 **Chính việc chuyển đổi mới tạo ra sự tách rời thật sự (true decoupling)**. REST chỉ **hỗ trợ** việc đó.

| | Vai trò thật sự |
|---|---|
| **SOAP trong SOA** | **Không phải gốc rễ vấn đề**. SOAP chỉ **góp phần làm trầm trọng** (qua XSD/WSDL bắt buộc schema chung) |
| **REST trong microservices** | **Không phải lý do** service loosely coupled. REST chỉ **giúp dễ tạo** loosely coupled service, vì nó không bắt buộc schema chung |

👉 Đó là lý do **microservices thường dùng REST framework**.

---

## 4. Kết quả: phát triển và deploy độc lập

- Shared nothing architecture **loại bỏ hai cơ chế gây tightly coupled**:
  1. **Back-end schema** (database)
  2. **Front-end schema** (interface)
- 👉 Trong microservices, các service **phát triển độc lập** và **deploy độc lập** được, vì **không còn phụ thuộc giữa các service**.

---

## 5. Đạt Shared Nothing bằng cách nào? Vertical Partitioning

### Phân vùng theo domain

- **Đi sâu vào chức năng** của hệ thống và **nhìn business theo góc độ domain**.
- Xác định **các domain khác nhau** trong ứng dụng: **Order domain**, **Inventory domain**, **Shipment domain**.
- Các domain này là **những bài toán hoàn toàn độc lập**, nên **có thể có hệ thống hoàn toàn độc lập** để xử lý.
- 👉 **Phân vùng theo domain**, gọi là **vertical partitioning**.

### Kết quả của vertical partitioning

- **Schema độc lập**, cả **front-end** lẫn **database**.
- **Service loosely coupled**, vì:
  - Front-end schema **tách rời hoàn toàn**.
  - REST **hỗ trợ**, vì **không bắt buộc schema chung** như **XML/WSDL** của SOAP.

### Không dùng thư viện tái sử dụng (trừ utility)

- **Không dùng reusable library** cho logic chung giữa các service, **trừ utility**.
- **Lý do**: library chung **tạo phụ thuộc**. Nếu **business logic của một service thay đổi** và phải **sửa library**, thì **service khác dùng library đó cũng phải sửa theo**.
- **Utility là ngoại lệ**:
  - Lý do sửa utility **không phải vì business logic của một service thay đổi**.
  - Utility **ít thay đổi**, và **không thay đổi vì business logic**.
  - 👉 **Tái sử dụng được.**
- **Library có dính tới business logic thì không tái sử dụng.**

| Loại code chung | Tái sử dụng? | Lý do |
|---|---|---|
| **Utility** (format date, logging, string helper…) | ✅ **Được** | Ít thay đổi, không phụ thuộc business logic |
| **Library chứa business logic** | ❌ **Không** | Đổi logic một service sẽ buộc mọi service phải sửa |
| **Định nghĩa cấu trúc dữ liệu** (schema XML của order…) | ❌ **Không** | Mỗi service định nghĩa riêng |

### Kết quả cuối cùng

- Đạt **shared nothing architecture**, nên đạt **phi tập trung hoàn toàn (complete decentralization)** và **độc lập hoàn toàn (total independence)**.
- 👉 **Scalability rất cao.** Microservices được dùng **khi cần scalability rất cao**.

---

## 6. Tại sao không dùng microservices cho mọi trường hợp?

Kiến trúc này **gây ra một số vấn đề**, nên **có lẽ không phù hợp với ứng dụng nhỏ**, nơi **yêu cầu scalability không lớn**. Lý do là ta sẽ **phải trả giá về mặt transaction**.

### a. Code bị trùng lặp (duplicate code base)

- **Không dùng reusable library hay code chung** giữa các service, kể cả khi **có code tái sử dụng được** thì **cũng không dùng**.
- **Không tái sử dụng định nghĩa cấu trúc dữ liệu**: ví dụ định nghĩa XML của order lẽ ra dùng chung được cho Shipment và Order, nhưng microservices **không dùng chung**.
- 👉 **Không phải nhược điểm lớn.**

### b. Transaction: nhược điểm lớn nhất

- **Hạn chế lớn nhất** của microservices nằm ở **transaction**.
- Khi **transaction thất bại** hoặc **phải rollback transaction**, microservices **gặp thách thức lớn**, vì dữ liệu nằm ở **nhiều database riêng biệt**, nên không còn ACID transaction xuyên service.
- 👉 Bài sau sẽ đi sâu vào vấn đề này.

---

## 7. Tóm lại

> 💡 **Ý chính:**
> - Microservices áp dụng **Shared Nothing Architecture** qua **vertical partitioning theo domain**:
>   - **Back-end**: **mỗi service một database và schema riêng**, có thể **mỗi service một DB instance**. Service khác cần dữ liệu thì **phải gọi qua service sở hữu**.
>   - **Front-end**: **mỗi service tự định nghĩa cấu trúc dữ liệu**. **Aggregator/orchestrator** lo **chuyển đổi (transform)** giữa các định dạng.
>   - **Không dùng library chung** chứa business logic. **Chỉ utility được tái sử dụng.**
> - **REST không tự tạo loose coupling**. **Việc chuyển đổi dữ liệu** mới tạo ra decoupling thật sự, và REST chỉ hỗ trợ vì không bắt buộc schema chung. Tương tự, SOAP **không phải gốc rễ** vấn đề của SOA.
> - Kết quả: **phi tập trung và độc lập hoàn toàn**, **phát triển và deploy độc lập**, **scalability rất cao**.
> - Cái giá: **code trùng lặp** (nhỏ) và **transaction** (lớn: rollback hay thất bại xuyên service rất khó). Vì vậy **không phù hợp cho ứng dụng nhỏ**.

---

### Ghi chú sửa lỗi transcript
- "it will **recite** in its own database instance" → "it will **reside** in…".
- "which is **called less** vertical partitioning" → "which is **called** vertical partitioning".
- "like XML and WSDL will **mend it**" → "like XML and WSDL **mandate**".
- "sometimes we can have **an accord** which can be reused" → "sometimes we can have **code** which can be reused".
- "that is what **is creates through** decoupling" → "that is what **creates true** decoupling".
- "achieve **are** those two objectives" → "achieve those two objectives".
