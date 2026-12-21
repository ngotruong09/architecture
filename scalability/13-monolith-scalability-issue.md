# Giới hạn scalability của ứng dụng Monolith

---

## 1. Hệ thống sau khi replicate mọi tầng

Ta đã **nhân bản tất cả các tầng**:
- **Web layer**: nhiều instance
- **Service layer**: nhiều instance
- **DB layer**: master, read replica và backup

👉 Hệ thống giờ **xử lý được lượng tải người dùng lớn**.

Nhưng **vẫn còn nhiều chỗ để cải thiện**, và bài này bắt đầu khai thác điều đó.

---

## 2. Business application vẫn là một khối Monolith

- Business application **rất phức tạp**, **nhiều chức năng**, và gồm **nhiều module**:

| Module | Chức năng |
|---|---|
| **User** | Người dùng, đăng nhập |
| **Catalog** | Danh mục sản phẩm |
| **Order** | Đặt hàng |
| **Inventory** | Tồn kho |
| **Notification** | Gửi thông báo |

- **Tất cả các module nằm chung trong một application instance.**
- Có **3 instance** thì **toàn bộ chức năng** đều chạy trên **cả 3 instance**.

```
  ┌───────── Instance 1 ─────────┐ ┌───────── Instance 2 ─────────┐ ┌───────── Instance 3 ─────────┐
  │ User│Catalog│Order│Inv│Notif │ │ User│Catalog│Order│Inv│Notif │ │ User│Catalog│Order│Inv│Notif │
  └──────────────────────────────┘ └──────────────────────────────┘ └──────────────────────────────┘
```

❓ **Có vấn đề scalability ở đây không?** 👉 **Có.**

---

## 3. Tình huống: tải đột biến chỉ ở module Inventory

### Tải bình thường

- Người dùng **đăng nhập**, **xem catalog**, **đặt hàng**.
- Khi đặt hàng, **tồn kho trong hệ thống** bị **trừ đi tương ứng**.
- Mỗi tầng có **số instance phù hợp** để xử lý tải này.

### Tải đột biến

- Các **kho hàng (warehouses)** **định kỳ kiểm kê** tồn kho thực tế.
- Kiểm kê xong, họ **upload toàn bộ dữ liệu tồn kho đã cập nhật** lên hệ thống.
- 👉 **Tải hệ thống tăng vọt đột ngột**, và **đây là tải riêng của module Inventory**.

### Điều ta muốn

**Thêm server chỉ dành riêng cho module Inventory**, tức là các server **chỉ chạy module Inventory**.

```
   Mong muốn:
   [ Full app ] [ Full app ] [ Full app ]  +  [ Inventory ] [ Inventory ]
                                                 ↑ chỉ scale phần cần
```

### Thực tế

- Ta chỉ có **một ứng dụng "phình to" (bloated)** chứa **tất cả module**.
- **Không thể** chỉ chạy riêng module Inventory.
- 👉 Muốn **scale cho Inventory** thì **thực tế phải scale cả ứng dụng với mọi module**.

```
   Thực tế:
   [ Full app ] [ Full app ] [ Full app ]  +  [ Full app ] [ Full app ]
                                                 ↑ chỉ cần Inventory nhưng
                                                   phải chạy cả User, Catalog,
                                                   Order, Notification
```

---

## 4. Vì sao như vậy là kém hiệu quả?

- **Mỗi module đều chiếm tài nguyên**, ví dụ:
  - **Database connection** (kết nối DB)
  - **Process memory** (bộ nhớ tiến trình)
  - Các tài nguyên khác
- Các tài nguyên này **bị chiếm bởi mọi application instance**, **dù instance đó có xử lý request của các module đó hay không**.
- Ví dụ: **2 instance thêm vào** chỉ để xử lý Inventory, và **không muốn chạy Catalog hay Order** trên đó. Nhưng chúng **vẫn chiếm tài nguyên cho Catalog và Order**.

👉 Ban đầu đây là các **vấn đề vận hành (operational issues)**, nhưng **cuối cùng chúng trở thành vấn đề scalability**: lãng phí tài nguyên, tốn chi phí, và không scale được đúng chỗ cần.

---

## 5. Giải pháp

> 💡 **Các vấn đề này chỉ giải quyết được bằng cách tách ứng dụng monolith thành các service nhỏ hơn.**

- 🔗 Liên hệ **nguyên tắc Decentralization**: **monolith là anti-pattern**, và cần **worker chuyên biệt** cho từng loại công việc.
- 🔗 Liên hệ **bài Modularity**: vì từ đầu đã viết business logic **dạng module loosely coupled**, giờ có thể **tách các module đó thành service độc lập**.

Bài tiếp theo: **tách ứng dụng thành các service nhỏ hơn**.
