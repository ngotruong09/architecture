# Redundancy cho thành phần Stateless

Bắt đầu tạo redundancy cho các thành phần, trước tiên là **thành phần stateless**, vì chúng là **dễ nhất**.

---

## 1. Cách làm: Replication, giống như khi scale

- Cách tạo redundancy cho thành phần stateless **giống hệt cách scale chúng**.
- Ta **scale** thành phần stateless bằng **replication** (tạo bản sao) ([Scalability bài 07](../scalability/07-replication.md)).
- 👉 **Dùng cùng cách tiếp cận replication** để **tạo redundancy**.

---

## 2. Quy tắc: số replica phải VƯỢT TRÊN nhu cầu scale

> ⚠️ **Phải tạo số replica nhiều hơn mức cần cho scalability**, thì phần dư ra mới là **redundancy**.

### Ví dụ: Catalog service

- Để phục vụ tải, Catalog service **cần 2 instance**.
- Để có redundancy, **thêm 1 instance nữa**, tổng cộng **3 instance**.

```
   Cần cho tải: 2 instance   +   Redundancy: 1 instance   =   3 instance

                     ┌──► Catalog #1 ✔
   LB ───────────────┼──► Catalog #2 ✔
                     └──► Catalog #3 ✘ sập
   ⇒ Còn 2 instance ⇒ VẪN ĐỦ gánh tải
   ⇒ Trong lúc đó, quy trình recovery đưa #3 sống lại
```

- **Một instance sập** thì **vẫn còn 2 instance đủ gánh tải**.
- **Trong lúc đó**, **quy trình recovery** sẽ **cố khởi động lại instance đã sập**.
- **Trong khi instance đó chưa sống lại**, vẫn **đủ instance** để gánh tải Catalog service.

👉 **Redundancy phải vượt trên nhu cầu scalability.**

> 📝 **Bổ sung, ngoài bài giảng:** đây là mô hình **N+1** (N instance đủ tải, thêm 1 dự phòng). Hệ thống quan trọng hơn có thể dùng **N+2**, hoặc dự phòng theo **zone**, ví dụ trải instance qua nhiều availability zone để chịu được cả một zone sập.

---

## 3. Redundancy cho stateless luôn là Active–Active (Hot)

- Redundancy cho thành phần stateless **luôn là active–active** (hot spare) ([bài 11](11-redundancy-types-hot-warm-cold.md)).
- **Lý do**: **không có state**, nên **mọi replica đều giống nhau**:
  - **Chạy cùng một code.**
  - **Đều đủ khả năng** xử lý request từ load balancer.
- 👉 **Tất cả cùng được dùng để gánh tải cùng lúc**. Một cái sập thì **các cái còn lại gánh tiếp**.

| | Stateless |
|---|---|
| Các replica | **Giống hệt nhau** (cùng code, không có state) |
| Loại redundancy | **Active–Active (Hot spare)** |
| Khi 1 replica sập | Các replica còn lại **gánh tải ngay**, **không cần chuyển state** |

---

## 4. Những thành phần stateless trong hệ thống

| Thành phần | Stateless? |
|---|---|
| **Web application** | ✅ |
| **Services** (microservices) | ✅ |

- Như module Scalability đã nói, để hệ thống scalable thì **nên ưu tiên service stateless**.
- 👉 Theo logic đó, **mọi service stateless** chỉ cần **stateless replication vượt trên nhu cầu scale**, là **đủ redundancy** để **web app và services highly available**.

---

## 5. Tóm lại

> 💡 **Ý chính:**
> - **Stateless component là dễ nhất** để tạo redundancy: **dùng replication**, giống như khi scale.
> - **Số replica phải vượt trên nhu cầu scale** (ví dụ cần 2 thì chạy 3), để **một instance sập vẫn đủ gánh tải** trong lúc recovery khởi động lại nó.
> - Redundancy stateless **luôn là active–active**, vì các replica **giống hệt nhau**, cùng nhận tải, và cái này sập thì cái kia gánh ngay.
> - Áp dụng cho **web application** và **services**. Đây thêm một lý do để **ưu tiên thiết kế stateless**.
