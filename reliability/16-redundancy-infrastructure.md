# Redundancy cho hạ tầng (Infrastructure)

Đã bàn redundancy cho **application component** và **load balancer**. **Phần còn lại là hạ tầng (infrastructure).**

---

## 1. Các thành phần hạ tầng khác

Ngoài load balancer (đã có primary và secondary), hạ tầng còn:

| Thành phần | Nếu sập | Cách tạo redundancy |
|---|---|---|
| **LAN** (mạng nội bộ) | Hệ thống **có thể không sẵn sàng** | (Thiết bị mạng dự phòng) |
| **Internet connection** (kết nối từ external client) | Ứng dụng **không sẵn sàng** với bên ngoài | **Nhiều đường Internet** vào data center, từ **nhiều nhà cung cấp (vendor) khác nhau**. Một đường hỏng thì hệ thống **vẫn được expose qua đường khác** |
| **Power supply** (nguồn điện) | Toàn bộ máy móc ngừng | Cần redundancy, nhưng **bài này không đi vào chi tiết** cách làm |

```
                ┌── ISP A ──┐
   Internet ────┤           ├──► Data Center (LAN, LB, servers, power...)
                └── ISP B ──┘
       (multi-homing: nhiều vendor, một đường hỏng vẫn còn đường khác)
```

---

## 2. Gộp tất cả vào một nhóm: Data Center

- Thay vì bàn **từng thành phần hạ tầng**, ta **gộp tất cả** (LAN, Internet, power…) vào **một nhóm**, đó là **Data Center**.
- ❓ **Nếu cả data center sập thì sao?** Ví dụ do **động đất**, **lũ lụt**, **sự cố điện**.
- 👉 Nếu **tạo được redundancy cho chính data center**, thì **những thứ như LAN, Internet, nguồn điện** cũng **được giải quyết** luôn.

```
   ┌──────── DATA CENTER (primary) ────────┐      ┌──────── DATA CENTER (redundant) ────────┐
   │ LAN · Internet · Power · LB · Servers  │ ───► │ LAN · Internet · Power · LB · Servers    │
   └────────────────────────────────────────┘      └──────────────────────────────────────────┘
      ✘ động đất / lũ / mất điện                       ⇒ tiếp quản, giải quyết luôn mọi
                                                         thành phần hạ tầng bên trong
```

---

## 3. Tóm lại

> 💡 **Ý chính:**
> - Hạ tầng còn có **LAN**, **Internet connection** và **nguồn điện**, cũng có thể là SPOF.
> - Internet thường được dự phòng bằng **nhiều đường kết nối từ nhiều vendor**.
> - Thay vì xử lý từng cái, **gộp tất cả vào "Data Center"**: tạo **redundancy cho cả data center** thì **giải quyết luôn** redundancy cho mọi thành phần hạ tầng bên trong.
> - Bài sau: **Data Center redundancy**.

---

### Ghi chú sửa lỗi transcript
- "things like **land**, and internet, and power supply" → "things like **LAN**, internet, and power supply".
