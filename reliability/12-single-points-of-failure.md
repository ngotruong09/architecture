# Single Points of Failure (SPOF): điểm lỗi duy nhất

Đã **hiểu khá rõ redundancy là gì**, giờ **áp dụng** để làm hệ thống **highly available**.

---

## 1. Hệ thống cần làm highly available

Hệ thống có **rất nhiều loại thành phần**:

| Thành phần | Vai trò |
|---|---|
| **Load balancer cho web application** | Phân phối request vào web app |
| **Load balancer cho microservices** | Phân phối request vào các service |
| **Web application** | Tầng web |
| **Services** (catalog, order…) | Microservices |
| **Caches** | Bộ nhớ đệm |
| **Message queue** | Hàng đợi message |
| **Databases** | Cơ sở dữ liệu của các service |

```
   Users ──► [LB Web] ──► Web App ──► [LB Services] ──┬──► Catalog Svc ──► [Catalog DB]
                                                      ├──► Order Svc   ──► [Order DB]
                                                      ├──► ...
                                                      │
                                       [Cache]   [Message Queue]
```

👉 Muốn hệ thống **highly available**, phải **chuẩn bị redundancy cho TẤT CẢ các thành phần**.

---

## 2. Single Point of Failure là gì?

> **Nếu không cung cấp redundancy** cho một thành phần, thành phần đó **có thể trở thành Single Point of Failure (SPOF)**, tức là **điểm duy nhất mà khi nó hỏng thì hệ thống bị ảnh hưởng**.

### Ví dụ: Catalog DB sập

- **Database của Catalog service** sập, nên **không hiển thị được catalog** cho user.
- 👉 Nghĩa là **Catalog service coi như sập**.
- 👉 **Web application chỉ hoạt động một phần**:
  - **Một số chức năng khác** vẫn chạy được.
  - Nhưng **không hiển thị được sản phẩm** cho khách hàng.

```
   Web App ──► Catalog Svc ──► [Catalog DB] ✘ SẬP
                   ✘ không hiển thị được sản phẩm
   Web App ──► Order Svc   ──► [Order DB] ✔  (vẫn chạy được một số chức năng)
   ⇒ Hệ thống hoạt động MỘT PHẦN ⇒ business bị ảnh hưởng
```

### Mức ảnh hưởng

- Thành phần hỏng có thể:
  - **Ảnh hưởng toàn bộ** hệ thống, **hoặc**
  - **Ảnh hưởng một phần** hệ thống.
- **Dù thế nào**, **hệ thống bị ảnh hưởng** và **business bị gián đoạn**.

> 🔗 Khớp với [bài 01](01-failures-in-large-scale-systems.md): partial failure có **dải ảnh hưởng** từ nhẹ (instance trong nhóm nhân bản) tới **SPOF** (DB) tới **sập toàn bộ** (LB duy nhất).

---

## 3. Cần làm gì?

1. **Xác định tất cả các thành phần** có thể đóng vai trò **single point of failure**, tức là những thành phần có thể **làm tổn hại**:
   - **Chức năng (functionality)** của hệ thống,
   - **Tính sẵn sàng (availability)**, hoặc
   - **Tính "sống" (liveliness)** của hệ thống.
2. **Cung cấp redundancy** cho chúng.

👉 Các bài tiếp theo sẽ **lần lượt, có hệ thống**, **xác định các SPOF** và **cung cấp redundancy** cho từng loại thành phần.

---

## 4. Tóm lại

> 💡 **Ý chính:**
> - Hệ thống lớn có **nhiều loại thành phần**: LB, web app, services, cache, message queue, databases.
> - **Thành phần nào không có redundancy** thì đều **có thể là Single Point of Failure**. Nó hỏng thì hệ thống **bị ảnh hưởng một phần hoặc toàn bộ**, và **business bị gián đoạn**. Ví dụ Catalog DB sập thì không hiển thị được sản phẩm.
> - 👉 **Xác định mọi SPOF** và **cung cấp redundancy** cho từng cái.
