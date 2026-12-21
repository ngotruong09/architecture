# Service-Oriented Architecture (SOA) và các giới hạn của nó

- **Trước microservices**, có **Service-Oriented Architecture (SOA)**, tức là **cách làm service thông thường**.
- Bài này xem:
  - **SOA là gì** và **lợi ích** của nó.
  - (Bài sau) **Microservices cải tiến SOA thế nào**, và **đánh đổi gì** khi cải tiến.

> 🔗 Nhắc lại nguyên tắc ([bài 05](05-scalability-principles.md)): hệ thống muốn scale thì phải **phi tập trung (decentralized)**, và các thành phần phi tập trung phải **làm việc độc lập (independently)**.

Ta sẽ áp dụng nguyên tắc này để đánh giá SOA.

---

## 1. Kiến trúc SOA ví dụ

- Thay vì **gộp hết thành một service** (monolith), ta có **nhiều service khác nhau**: **Order service**, **Inventory service**, **Shipment service**.
- **Web application** tương tác với các service:
  - **Trực tiếp** với Inventory service hay Shipment service, **hoặc**
  - **Qua Order service**, và Order service lại gọi Inventory hay Shipment. Điều này **không phải trọng tâm** ở đây.
- **Trọng tâm**: **mỗi loại việc có một worker chuyên biệt**, và chúng **làm việc độc lập ở mức độ lớn**.
- 👉 SOA **đã là một hệ thống phi tập trung**. Câu hỏi còn lại: **các thành phần độc lập đến mức nào?**

```
                  ┌──────────────────┐
                  │ Web Application  │
                  └──┬──────┬─────┬──┘
                     │      │     │
                     ▼      ▼     ▼
          ┌─────────────┐ ┌──────────────┐ ┌───────────────┐
          │Order Service│ │Inventory Svc │ │Shipment Svc   │
          │ (Java)  ×8  │ │ (C++/SOAP) ×3│ │ (Java)   ×2   │
          └──────┬──────┘ └──────┬───────┘ └──────┬────────┘
                 │   common XML schema (XSD)      │
                 └───────────────┼────────────────┘
                                 ▼
               ┌──────────────────────────────────┐
               │   1 RDBMS instance (1 máy)       │
               │ order schema │ inventory │ shipment│
               └──────────────────────────────────┘
```

---

## 2. Những gì ĐỘC LẬP trong SOA ✅

### a. Technology stack độc lập

- **Mỗi service có technology stack, library, framework riêng.**
- **Ví dụ**:
  - **Inventory service**: ứng dụng **C++**, interface **SOAP**.
  - **Order service** và **Shipment service**: ứng dụng **Java**.
- 👉 **Hoạt động hoàn toàn tốt** trong SOA.

### b. Scale độc lập và khác nhau

- **Order service tải cao**, **Inventory service tải thấp**: **thêm instance cho Order**, **ít instance cho Inventory**.
- Ví dụ Order đang có **3 instance** và muốn lên **5**: làm **độc lập** được.
- Mỗi service một số instance khác nhau:

| Service | Số instance |
|---|---|
| Order service | **8** |
| Inventory service | **3** |
| Shipment service | **2** |

---

## 3. Những gì KHÔNG ĐỘC LẬP trong SOA ❌

Có **hai thứ** tạo **phụ thuộc giữa các service** trong SOA:
1. **Common interface schema** (schema giao tiếp chung)
2. **Common database schema** (schema database chung)

### a. Common Interface Schema

**Ví dụ:**
- **Order service** và **Shipment service** **đều xử lý order**.
- Web app gửi request **tạo order** tới Order service. Order tạo xong thì gửi request tới **Shipment service**, và Shipment **xử lý order để giao hàng**.

**SOA bắt buộc (mandates):**
- **Có một định nghĩa chung cho order**.
- **File XML biểu diễn order** truyền cho Order service và truyền cho Shipment service phải tuân theo **cùng một định nghĩa**.
- 👉 **Cấu trúc dữ liệu hoàn toàn giống nhau**, tức là **schema chung liên quan tới interface**.

**Hệ quả:**
- **Thêm field mới**: **có thể làm được một phần**, ví dụ thêm một số field bổ sung.
- **Xóa field** hoặc **đổi tên field** trong XML schema: những **thay đổi phá vỡ (disruptive changes)** như vậy **không làm được**, vì **cả hai service dùng cùng định nghĩa**.
- 👉 **Hai service bị gắn chặt (tightly coupled)** với nhau **vì interface schema** (XML schema).

#### ⚠️ Lưu ý: không phải lỗi của SOAP

- Service bị tightly coupled **không phải vì dùng SOAP** hay **vì không dùng REST**.
- **Nguyên nhân thật sự** là **dùng schema chung**.
- **SOAP chỉ giúp hiện thực hóa** schema chung thông qua **XML Schema Definition (file XSD)**.
- **Bản thân SOAP không chịu trách nhiệm** cho schema chung.

### b. Common Database Schema (RDBMS)

**Phụ thuộc logic:**
- **Mọi service truy cập cùng một database.**
- Database có thể có **nhiều schema**, nhưng nếu các service **truy cập chéo nhiều schema** thì **vẫn có phụ thuộc**:
  - Order, Inventory, Shipment **chung một schema**: **chắc chắn phụ thuộc**.
  - **Kể cả khi tách schema riêng**, nếu **Shipment service truy cập cả order schema lẫn shipment schema** thì **vẫn phụ thuộc**.

**Phụ thuộc vật lý: buộc phải dùng cùng một DB instance**
- Nếu Shipment service dùng **cả order schema và shipment schema**, thì các schema đó **phải nằm trong cùng một RDBMS**, và **cùng một primary RDBMS instance**, tức là **trên một máy duy nhất**. Đây là RDBMS, **không phải database phân tán**.
- Services **scale khác nhau** được, ví dụ **hàng trăm** instance Order và **20** instance Shipment, **nhưng tất cả đều kết nối tới cùng một DB instance**.
- 👉 **Toàn bộ database của mọi service bị buộc nằm trên một máy duy nhất.**

**Phụ thuộc khi thay đổi:**
- **Đổi order schema** cho Order service thì **Shipment service** (vì cũng truy cập order schema) **phải biết và sửa theo**.

---

## 4. Hệ quả của các phụ thuộc

### a. Không deploy độc lập được

| Loại thay đổi | Hệ quả |
|---|---|
| Thay đổi **không liên quan** tới interface schema hay DB schema | ✅ **Làm độc lập** trong một service được |
| Đổi **interface schema** (XML schema) | ❌ Phải **sửa mọi service phụ thuộc** |
| Đổi **database schema** | ❌ Phải **sửa mọi service phụ thuộc** |

- Với hai loại thay đổi đó, **không release và deploy độc lập được**:
  - Phải **sửa tất cả các service** liên quan.
  - **Test cùng nhau.**
  - **Deploy và release cùng nhau.**
- 👉 Trong SOA: **phát triển (development) có thể độc lập, nhưng triển khai (deployment) thì không**.

### b. Database bị giới hạn scalability

- **Mọi service truy cập cùng một database**, vì chúng **làm transaction trên nhiều schema** trong **cùng một DB instance**.
- **Chỉ có một DB instance**, và **rất khó scale**.
- **Cách duy nhất là vertical scaling.**

| Thành phần | Cách scale được |
|---|---|
| **Services** | ✅ **Horizontal** |
| **Database** | ❌ **Chỉ vertical** |

👉 Trong bối cảnh **hệ thống quy mô lớn**, **SOA về bản chất chỉ scale được theo chiều dọc**, vì **database không scale ngang được**.

---

## 5. Tóm lại

| Khía cạnh | SOA |
|---|---|
| **Decentralization** | ✅ Có: worker chuyên biệt cho từng loại việc |
| **Technology stack độc lập** | ✅ |
| **Scale service độc lập** | ✅ |
| **Interface schema** | ❌ **Chung** (XML/XSD), nên tightly coupled |
| **Database schema** | ❌ **Chung**, **một DB instance**, **một máy** |
| **Development độc lập** | ⚠️ Phần lớn được |
| **Deployment độc lập** | ❌ **Không**, khi đổi schema phải deploy cùng nhau |
| **Scale database** | ❌ **Chỉ vertical** |

> 💡 **Ý chính:**
> - SOA **đã phi tập trung** và cho phép **công nghệ độc lập** cùng **scale service độc lập**.
> - Nhưng có **hai nguồn phụ thuộc**: **common interface schema** (XML/XSD, và đây không phải lỗi của SOAP) và **common database schema**.
> - Hệ quả: **không deploy độc lập** được khi đổi schema, và **database chỉ scale dọc** được vì mọi service dùng chung **một DB instance trên một máy**.
> - Bài sau: **microservices khắc phục các nhược điểm này như thế nào**.

---

### Ghi chú sửa lỗi transcript
- "XML schema definitions, which are called as **XST** files" → "**XSD** files" (XML Schema Definition).
- "whenever you change the **front-end** schema, which is interface schema" → "**interface** schema".
- "because shipment **services also** accessing order schema" → "because shipment **service is also** accessing order schema".
