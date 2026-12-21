# Stateless Recovery (Khôi phục thành phần stateless)

---

## 1. Stateless recovery rất đơn giản (trivial)

- **Không có gì cần khôi phục**, vì **không có state**.
- Chỉ cần:
  1. **Phát hiện lỗi (detect failure).**
  2. **Phản ứng** bằng cách:
     - **Khởi động lại (restart) instance cũ**, **hoặc**
     - **Khởi động một instance mới hoàn toàn (fresh instance)**.
- **Không cần cơ chế đặc biệt nào**: **cơ chế dùng để scale** thành phần stateless (auto scaling) **cũng đủ cho stateless recovery**.

> 🔗 Liên hệ [Scalability bài 32 – Auto scaling](../scalability/32-auto-scaling.md).

---

## 2. Hai cách: Hot Standby và Warm Standby

**Giả định**: cần **2 instance** để gánh tải từ client.

### a. Hot Standby

- Thay vì 2 instance (đúng mức cần), **chạy đồng thời 3 instance**.
- **Một instance sập** thì **còn 2**, vẫn **đủ gánh tải**.
- 👉 **Phục vụ tải không gián đoạn.**

```
   Cần 2, chạy 3:
   LB ──┬──► Instance 1 ✔
        ├──► Instance 2 ✘ sập
        └──► Instance 3 ✔        ⇒ còn 2 instance ⇒ ĐỦ tải, KHÔNG gián đoạn
```

### b. Warm Standby

- Chỉ chạy **Instance 1** và **Instance 2**, **không khởi động sẵn Instance 3**.
- Giả sử **phát hiện Instance 2 hỏng** (monitoring hoặc health check service phát hiện):

**Quy trình khôi phục:**
1. **Thử khởi động lại (restart)** chính máy đó.
2. **Nếu không được**:
   - **Kill / terminate** instance hỏng.
   - **Báo Auto Scaler** cần **khởi động instance mới**.
3. **Auto Scaler**:
   - Lấy **image** (VM image hoặc container image).
   - **Khởi động instance mới.**
   - Gán **label, tên và IP address**.
   - **Đăng ký IP với load balancer.**

```
   Health Check ──► phát hiện Instance 2 ✘
        │
        ├─(1) thử RESTART instance 2 ──► OK? ⇒ xong
        │
        └─(2) không được ⇒ TERMINATE instance 2
                 ⇒ báo AUTO SCALER
                     ⇒ pull image ⇒ start instance mới
                     ⇒ gán name + IP ⇒ REGISTER vào Load Balancer
```

- **Trong lúc chưa có instance thay thế**, các instance còn lại **tiếp tục phục vụ tải**.

> 📝 **Lưu ý:** với warm standby, nếu đúng là **chỉ chạy đủ 2 instance** cho tải, thì trong lúc chờ instance mới khởi động, hệ thống **tạm thời thiếu năng lực** (chỉ còn 1 instance gánh tải dự kiến cho 2). Đó là **đánh đổi** của warm so với hot: **rẻ hơn**, nhưng **có khoảng thời gian giảm năng lực** trong lúc khôi phục.

---

## 3. So sánh

| | **Hot Standby** | **Warm Standby** |
|---|---|---|
| Số instance chạy | **Nhiều hơn nhu cầu** (ví dụ cần 2, chạy 3) | **Đúng nhu cầu** (ví dụ cần 2, chạy 2) |
| Khi 1 instance sập | **Không gián đoạn**, vẫn đủ tải | **Restart** hoặc **Auto Scaler tạo instance mới**. Tạm thời có thể **thiếu năng lực** |
| Chi phí | Cao hơn (chạy thêm instance) | Thấp hơn |
| Cơ chế | Replication vượt trên nhu cầu scale | **Health check + Auto Scaler** (cơ chế scale có sẵn) |

> 🔗 Khớp với [bài 11](11-redundancy-types-hot-warm-cold.md) (Hot/Warm/Cold) và [bài 13](13-redundancy-stateless-components.md) (redundancy cho stateless).

---

## 4. Tóm lại

> 💡 **Ý chính:**
> - **Stateless recovery rất đơn giản**: không có state để khôi phục, chỉ cần **phát hiện lỗi** rồi **restart** hoặc **khởi động instance mới**.
> - **Dùng lại cơ chế scale** (health check + auto scaler) là đủ.
> - **Hot standby**: chạy **thừa instance** (cần 2 chạy 3), nên sập một cái vẫn **không gián đoạn**.
> - **Warm standby**: chạy **đủ instance**. Khi sập thì **restart**, hoặc **auto scaler** tạo instance mới từ image, gán IP và **đăng ký vào LB**.
> - **Stateful recovery thì phức tạp hơn nhiều**, và sẽ được học chi tiết ở bài sau.

---

### Ghi chú sửa lỗi transcript
- Ở phần warm standby, giảng viên nói "even though we do not have this instance number two right now, but we have these two other instances to serve the user load". Nhưng ví dụ chỉ có Instance 1 và 2, nên khi Instance 2 sập thì chỉ **còn 1 instance** (cho tới khi instance mới được khởi động). Có thể giảng viên đang ngầm tính cả instance mới.
