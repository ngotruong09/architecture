# Bước đầu tiên để scale: Modularity (tính mô-đun)

Bắt đầu scale hệ thống ban đầu. Hệ thống có **3 thành phần chính**:

1. **Web application**
2. **Business application**
3. **DBMS** (hệ quản trị cơ sở dữ liệu)

> Giảng viên nói "scale up" rồi tự sửa thành **"scale out"**, vì ở đây ta đang bàn về **scale theo chiều ngang**.

**Điều quan trọng nhất cần làm đầu tiên** để scale out hệ thống là **modularity (tính mô-đun)**.

---

## 1. Modularity áp dụng cho business logic

- Modularity áp dụng chủ yếu cho **business logic** (logic nghiệp vụ).
- Business logic **nằm chủ yếu ở Business application**.
  - Web application **cũng có thể chứa một chút business logic**.
  - Nhưng so với web app, **business application nặng về logic nghiệp vụ hơn rất nhiều**, nên cần **đặc biệt chú ý modularity ở thành phần này**.

### Mục tiêu: business logic phải loosely coupled

- Business logic **không được gắn chặt (coupled)** với nhau, mà phải **liên kết lỏng (loosely coupled)**.
- Phải **chia (break) business logic thành các module riêng biệt**.

### Ví dụ: ứng dụng quản lý đơn hàng (Order Management Application)

Business logic có thể chia thành các module:

| Module | Phụ trách |
|---|---|
| **User module** | Người dùng |
| **Catalog module** | Danh mục sản phẩm |
| **Order module** | Đơn hàng |
| **Inventory module** | Kho hàng / tồn kho |

```
  ┌──────────────────────── Business Application ────────────────────────┐
  │  ┌────────┐   ┌─────────┐   ┌────────┐   ┌───────────┐               │
  │  │  User  │   │ Catalog │   │ Order  │   │ Inventory │  ← loosely    │
  │  │ module │   │ module  │   │ module │   │  module   │    coupled    │
  │  └────────┘   └─────────┘   └────────┘   └───────────┘               │
  └──────────────────────────────────────────────────────────────────────┘
```

### Lợi ích

- Khi đã có **các module loosely coupled**, **sau này** ta có thể **tách chúng thành các service hoàn toàn độc lập (totally decoupled services)**. Điều này sẽ học ở bài sau.
- 👉 **Khi bắt đầu viết bất kỳ hệ thống nào**, việc **đầu tiên cần chú ý** là **business logic phải được mô-đun hóa**.

> 🔗 Đây là bước đầu để áp dụng nguyên tắc **Decentralization** ở bài trước: chia công việc cho các "worker" chuyên biệt.

---

## 2. Tách API/protocol layer và data access layer khỏi business logic

Ngoài việc mô-đun hóa business logic, cần đảm bảo:

- **API / protocol layer** (tầng giao tiếp, cách bên ngoài gọi vào business logic, ví dụ REST hay gRPC) **không gắn chặt** với business logic.
- **Data access layer** (tầng truy cập dữ liệu, cách business logic truy cập database) **không gắn chặt** với business logic.

```
  ┌──────────────────────┐
  │  API / Protocol layer │  ← cách client gọi vào (có thể đổi tự do)
  ├──────────────────────┤
  │    Business logic     │  ← các module loosely coupled
  ├──────────────────────┤
  │   Data access layer   │  ← cách truy cập DB (có thể đổi tự do)
  └──────────────────────┘
            │
        Database
```

### Lợi ích

Sau này khi muốn **thay đổi**:
- **cách truy cập vào business logic** (ví dụ đổi protocol), hoặc
- **cách business logic truy cập database** (ví dụ đổi DB hay đổi cách truy vấn),

thì ta có thể **thay đổi một cách tự do**, không ảnh hưởng đến business logic.

---

## 3. Tóm lại

> 💡 **Hãy bắt đầu bằng code có tính mô-đun để có scalability (start with modular code for scalability).**
>
> - Business logic chia thành **các module loosely coupled**, để sau này dễ tách thành **service độc lập**.
> - **API/protocol layer** và **data access layer** tách khỏi business logic, để dễ thay đổi về sau.

---

### Ghi chú sửa lỗi transcript
- "**auto** management application" / "**auto** module" → "**order** management application" / "**order** module".
- "business logic is **module learn**" → "business logic is **modular**".
- "loosely **couple** modules" → "loosely **coupled** modules".
