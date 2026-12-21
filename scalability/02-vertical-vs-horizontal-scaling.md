# Vertical Scaling vs Horizontal Scaling

Có **hai cách** để scale một hệ thống: **vertical scaling** (mở rộng theo chiều dọc) và **horizontal scaling** (mở rộng theo chiều ngang).

---

## 1. Vertical Scaling (scale theo chiều dọc, hay scale up)

### Cách làm

Muốn scale ứng dụng thì **chuyển (port) ứng dụng từ phần cứng nhỏ sang phần cứng mạnh hơn**.

**Ví dụ:**
- Ứng dụng đang chạy trên máy **4 CPU, 16 GB RAM**.
- Số lượng người dùng tăng lên, và máy hiện tại **không chịu nổi tải**.
- Giải pháp là **chuyển nguyên ứng dụng sang máy mạnh hơn**, ví dụ máy **32 CPU, 256 GB RAM**.

```
  ┌──────────────────┐          ┌──────────────────┐
  │   Application    │   ───►   │   Application    │
  │  4 CPU / 16 GB   │          │ 32 CPU / 256 GB  │
  └──────────────────┘          └──────────────────┘
      máy nhỏ                    máy mạnh, đắt hơn nhiều
```

### Ưu điểm: rất dễ thực hiện

- Chỉ cần **mua máy mới** rồi **chuyển phần mềm cũ sang**.
- **Không cần sửa phần mềm.**

### Nhược điểm

#### a. Rất đắt, vì chi phí tăng phi tuyến

- Máy cao cấp (high-end) **cực kỳ đắt**. Ví dụ, máy **256 CPU** đắt hơn rất nhiều so với máy 32 CPU.
- Khi **gấp đôi phần cứng** trên một máy, **chi phí có thể tăng 5 đến 10 lần**.
- 👉 **Chi phí tăng không tuyến tính (non-linear).**

#### b. Khả năng scale bị giới hạn

- Đến một mức nào đó, việc scale dọc **hoàn toàn không khả thi**:
  - **Không đủ tiền** mua loại phần cứng đó, nên không thể scale dọc được nữa.
  - Hoặc **có tiền nhưng không tồn tại phần cứng nào** đủ năng lực theo yêu cầu.

### Kết luận về vertical scaling

> Vertical scaling **rất dễ đạt được**, nhưng **chỉ cho khả năng scale hạn chế nếu xét về hiệu quả chi phí**.

---

## 2. Horizontal Scaling (scale theo chiều ngang, hay scale out)

### Cách làm

**Thêm nhiều máy**, chứ **không tăng sức mạnh từng máy**.

**Ví dụ:**
- Ứng dụng đang chạy trên máy **4 CPU, 8 GB RAM** và **hoạt động không tốt**, vì throughput giảm khi tải tăng.
- Giải pháp là **thêm nhiều máy cùng cấu hình** (4 CPU, 8 GB).
- **Không cần phần cứng đắt tiền**. Chỉ cần mua thêm máy **cấu hình thấp như cũ**, với **số lượng tùy theo tải** mà ứng dụng đang gặp.

```
  ┌──────────────┐     ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
  │ Application  │ ──► │ Application  │ │ Application  │ │ Application  │ ...
  │ 4 CPU / 8 GB │     │ 4 CPU / 8 GB │ │ 4 CPU / 8 GB │ │ 4 CPU / 8 GB │
  └──────────────┘     └──────────────┘ └──────────────┘ └──────────────┘
                          nhiều máy rẻ, cùng cấu hình
```

### Ưu điểm

#### a. Chi phí tăng tuyến tính

- Cần **gấp 10 lần năng lực** thì mua **gấp 10 lần số máy**, tức là **gấp 10 lần chi phí**.
- Chi phí **không tăng gấp 100 hay 1000 lần** như với vertical scaling.

#### b. Khả năng scale khổng lồ

- **Về thực tế**: khả năng scale **rất lớn (immense)**.
- **Về lý thuyết**: **không giới hạn (unlimited)**.

#### c. Dễ dàng scale down

- Với **vertical scaling**, ta **bị gắn chặt với máy đã mua**.
- Với **horizontal scaling**, khi **tải giảm** thì ta có thể **chạy với ít máy hơn** và **dùng các máy dư vào việc khác (repurpose)**.
- Điều này **cực kỳ hữu ích trên môi trường cloud**: **thuê máy khi cần** và **trả lại khi không cần**.

### Nhược điểm: khó thực hiện

- Horizontal scalability **phải được xây dựng ngay trong phần mềm**.
- Phần mềm phải được **thiết kế** để **phối hợp (coordinate)** giữa nhiều máy và **xử lý được workload** đến từ người dùng.
- 👉 Cả module này sẽ học **cách làm cho phần mềm scale ngang được**.

---

## 3. Bảng so sánh

| Tiêu chí | Vertical Scaling | Horizontal Scaling |
|---|---|---|
| **Cách làm** | Chuyển sang **máy mạnh hơn** | **Thêm nhiều máy** cùng cấu hình |
| **Độ khó** | ✅ **Dễ**, không cần sửa phần mềm | ❌ **Khó**, phần mềm phải được thiết kế để scale |
| **Chi phí** | ❌ Tăng **phi tuyến**: gấp đôi phần cứng có thể tốn gấp 5–10 lần | ✅ Tăng **tuyến tính**: gấp 10 năng lực thì gấp 10 chi phí |
| **Giới hạn scale** | ❌ **Hạn chế** vì không mua nổi hoặc không tồn tại phần cứng đủ mạnh | ✅ Thực tế **rất lớn**, lý thuyết **không giới hạn** |
| **Scale down** | ❌ Khó, bị gắn với máy đã mua | ✅ Dễ: bớt máy, dùng máy dư vào việc khác, trả lại máy thuê trên cloud |

> 💡 **Ý chính:** Vertical scaling **dễ nhưng đắt và có giới hạn**. Horizontal scaling **khó** vì phải thiết kế phần mềm phù hợp, **nhưng rẻ, gần như không giới hạn và dễ scale down**, rất phù hợp với cloud.

Bài tiếp theo: **các cách làm cho hệ thống scale được theo chiều ngang**.
