# Các loại Redundancy: Hot, Warm, Cold

Trước khi bàn **cách cung cấp redundancy cho từng thành phần**, cần hiểu **có những loại redundancy nào**. Nhìn chung có **3 loại**.

---

## 1. Active Redundancy (Hot Spare)

### Cách hoạt động

- Một thành phần (ví dụ một service) có **2 instance chạy đồng thời**.
- **Thực tế chỉ cần 1 instance** là đủ xử lý **toàn bộ tải**.
- Nhưng ta **chia tải cho cả 2 instance**.
- **Không phân biệt primary hay secondary**: **cả hai đều là primary**, và **không có khái niệm secondary**.
- **Tải được chia** sao cho nếu **một instance sập**, thì **instance còn lại gánh 100% tải**.

```
                       ┌──► Instance A: 50% tải  (dư 50% capacity)
   Load ──► LB ────────┤
                       └──► Instance B: 50% tải  (dư 50% capacity)

   Instance A sập ⇒ Instance B gánh 100% tải NGAY LẬP TỨC
```

### Redundancy nằm ở đâu?

- **Redundancy được xây sẵn trong năng lực của từng instance.**
- Mỗi instance **không phục vụ 100% tải** mà **chỉ phục vụ 50%**, nên **50% năng lực còn lại là dự phòng**.

### Ưu điểm

- **Một instance sập** thì **instance kia nhận tải ngay**.
- 👉 **Cực kỳ nhanh**, và là **cách lý tưởng nhất** để đảm bảo **availability**.

### Ví dụ: hai động cơ máy bay

- Máy bay có **2 động cơ**. Nếu **một động cơ hỏng**, máy bay **vẫn bay được** với **một động cơ còn hoạt động**.

---

## 2. Passive Redundancy (Warm Spare)

### Cách hoạt động

- Có **primary** và **standby** (dự bị).
- **Primary gánh toàn bộ tải.**
- **Chỉ khi primary sập**, tải mới **được chuyển sang standby**.

```
   Load ──► PRIMARY (100% tải)          STANDBY (sẵn sàng, KHÔNG nhận tải)
              ✘ sập ──────────── chuyển tải ──────────► STANDBY tiếp quản
```

### Tốc độ chuyển đổi

- **Cũng khá nhanh** khi chuyển tải.
- Nói chung **gần bằng active redundancy**.
- **Chỉ chậm hơn** active redundancy ở những nơi **phải chuyển state (trạng thái)** từ thành phần này sang thành phần khác, **ví dụ database** (sẽ thấy ở các bài sau).

### Điểm quan trọng

- **Phần dự phòng không hoạt động** khi primary đang chạy.

### Ví dụ: cầu thủ dự bị trên sân bóng

- Đội bóng có **cầu thủ dự bị**. Họ **không thi đấu** khi trận đấu đang diễn ra.
- Họ **chỉ vào sân** khi **một cầu thủ đang đá phải rời sân**.

---

## 3. Cold Redundancy (Spare / Backup)

### Cách hoạt động

- **Primary gánh toàn bộ tải.**
- **Không hề chuẩn bị sẵn** năng lực secondary.
- **Chỉ khi primary sập**, ta **mới bắt đầu chuẩn bị (provision)** năng lực secondary.

```
   Load ──► PRIMARY (100% tải)          (chưa có secondary)
              ✘ sập ──► bắt đầu provision secondary ──(mất thời gian)──► SECONDARY
                         ⏳ độ trễ ĐÁNG KỂ
```

### Đặc điểm

- **Có độ trễ đáng kể** giữa lúc **primary sập** và lúc **secondary tiếp quản**.
- **Có cung cấp availability**, nhưng **không được coi là high availability**.

### Ưu điểm: chi phí thấp

- **Không phải duy trì năng lực dự phòng** thường trực.
- Theo định nghĩa, redundancy là **năng lực nằm đó và không làm gì**. Cold redundancy **tránh được chi phí đó**.

---

## 4. So sánh ba loại

| Tiêu chí | **Active (Hot Spare)** | **Passive (Warm Spare)** | **Cold (Spare / Backup)** |
|---|---|---|---|
| **Dự phòng có chạy không?** | ✅ **Chạy và nhận tải** | ⚠️ Chạy sẵn nhưng **không nhận tải** (standby) | ❌ **Chưa tồn tại** |
| **Primary / Secondary** | **Không phân biệt**: tất cả đều primary | Primary + Standby | Primary + (sẽ provision sau) |
| **Phân chia tải** | **Chia đều** (ví dụ 50/50) | Primary 100% | Primary 100% |
| **Tốc độ chuyển đổi** | ⚡ **Gần như tức thì** | 🚀 **Nhanh**, chậm hơn nếu phải chuyển state (DB) | 🐢 **Chậm**, độ trễ đáng kể |
| **High availability?** | ✅ **Lý tưởng nhất** | ✅ Có | ❌ **Không** (chỉ có availability cơ bản) |
| **Chi phí** | 💰💰💰 Cao | 💰💰 Trung bình | 💰 **Thấp nhất** |
| **Ví dụ đời thường** | **2 động cơ máy bay** | **Cầu thủ dự bị** | **Lốp dự phòng** (phải dừng xe để thay) |

> 📝 **Bổ sung, ngoài bài giảng:** trong ngữ cảnh disaster recovery, ba loại này tương ứng với **Hot site / Warm site / Cold site**. Trên cloud, chúng thường ứng với các chiến lược DR: **Multi-site active/active** (hot), **Warm standby / Pilot light** (warm) và **Backup & Restore** (cold).

---

## 5. Tóm lại

> 💡 **Ý chính:**
> - **Active (Hot)**: mọi instance **cùng chạy và chia tải**, mỗi cái **dư năng lực**. Một cái sập thì cái kia **gánh ngay**. Đây là cách **nhanh nhất** và **lý tưởng cho HA**, như **2 động cơ máy bay**.
> - **Passive (Warm)**: **primary gánh hết**, **standby chờ sẵn**. Primary sập thì **chuyển sang standby**. **Nhanh**, nhưng **chậm hơn nếu cần chuyển state**, như **cầu thủ dự bị**.
> - **Cold**: **không chuẩn bị sẵn dự phòng**. Primary sập **mới provision**, nên **chậm** và **không phải HA**, nhưng **rẻ nhất**.
>
> Bài sau: **dùng các loại redundancy này cho từng thành phần** của hệ thống như thế nào.
