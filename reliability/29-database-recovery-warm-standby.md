# 29. Khôi phục Database – Warm Standby

> Tiếp theo [bài 28 (Hot Standby)](28-database-recovery-hot-standby.md), bài này học **Warm Standby**. Thiết lập rất giống Hot Standby, chỉ khác **một điểm**: kiểu replication.

---

## 1. Khác biệt duy nhất so với Hot Standby

| | Hot Standby | Warm Standby |
|---|-------------|--------------|
| Replication giữa Primary và Secondary | **Synchronous** (đồng bộ) | **Asynchronous** (bất đồng bộ) |

Để hiểu Warm Standby, trước hết cần hiểu **hệ quả của async replication**.

---

## 2. Async Replication hoạt động thế nào?

![Trình tự async replication theo lô](images/29-01-async-replication-sequence.png)

<sub>Nguồn Mermaid: [images/29-01-async-replication-sequence.mmd](images/29-01-async-replication-sequence.mmd)</sub>

1. Mọi thay đổi trên Primary được **ghi vào log file**.
2. Client làm transaction. **Ngay khi Primary làm xong**, Primary **báo ACK cho client**, không chờ Secondary.
3. Một số transaction tiếp theo cũng được ghi vào log.
4. Cứ **sau một khoảng thời gian ngắn**, các thay đổi được gửi **theo lô nhỏ (small batches)** sang Secondary.
5. Secondary **đọc và apply** các thay đổi **định kỳ**, mỗi khi nhận được log từ Primary.

### Hệ quả: Secondary luôn "đuổi theo" Primary

- Tại một thời điểm, Secondary **không ở cùng trạng thái** với Primary.
- Secondary **có thể** bắt kịp bằng cách apply các thay đổi.
- Nhưng **trong lúc catch-up**, client vẫn tiếp tục ghi thêm vào Primary.
- 👉 Giữa Primary và Secondary **luôn có quá trình catch-up đang diễn ra**, tức là luôn có một độ trễ (replication lag).

---

## 3. Khi Primary sập: hai kịch bản

### 🟡 Kịch bản thường gặp: chỉ **DB instance** (tiến trình) chết, **máy vẫn còn**

![Máy primary còn sống: secondary catch-up từ log](images/29-02-primary-machine-alive.png)

<sub>Nguồn Mermaid: [images/29-02-primary-machine-alive.mmd](images/29-02-primary-machine-alive.mmd)</sub>

- Thông thường, chỉ **instance DB** không còn hoạt động, còn **máy chủ vẫn sống**.
- Ta **vẫn lấy được log file** từ máy Primary để chuyển sang Secondary.
- Secondary **apply nốt** các thay đổi. Catch-up xong thì nó trở thành **Primary mới** và bắt đầu phục vụ.
- ✅ Không mất dữ liệu, nhưng **failover chậm hơn** vì phải chờ catch-up.

### 🔴 Kịch bản xấu nhất: **cả máy** Primary chết

![Mất máy primary: mất T4, T5](images/29-03-primary-machine-lost.png)

<sub>Nguồn Mermaid: [images/29-03-primary-machine-lost.mmd](images/29-03-primary-machine-lost.mmd)</sub>

- Cả máy không truy cập được, nên **log file cũng mất**.
- Standby **không còn lựa chọn nào khác**: chỉ apply được những thay đổi **đã có** trong log nó nhận được.
- Những thay đổi **mới nhất** trên Primary cũ có thể **bị thiếu**.
- Standby cũ trở thành Primary mới nhưng **không có các thay đổi đó**, tức là có **lost updates** (mất cập nhật).

---

## 4. Nhược điểm của Warm Standby

| Nhược điểm | Giải thích |
|------------|-----------|
| ⚠️ **Luôn có khả năng mất cập nhật (lost updates)** | Những transaction đã báo "xong" cho client nhưng chưa sang Secondary có thể biến mất |
| ⚠️ **Failover không nhanh** | Phải chờ Secondary **catch-up** trước khi phục vụ |

---

## 5. Dùng Warm Standby ở đâu?

### 🌍 Use case 1: Disaster Recovery (DR)

- **Kịch bản thảm họa:** **cả data center** chứa Primary sập. Khi đó mọi replica **ở gần** (cùng DC) cũng **không sống sót**.
- Vì vậy cần một replica ở **vị trí rất xa**.
- Ở khoảng cách xa như vậy, **kiểu replication duy nhất khả thi là async**, vì sync thì lag quá lớn (xem [bài 28](28-database-recovery-hot-standby.md)).
- 👉 Trong kịch bản DR, ta **luôn phải chuẩn bị tinh thần mất một ít cập nhật**.

![Warm standby ở region xa](images/29-04-cross-region-warm-standby.png)

<sub>Nguồn Mermaid: [images/29-04-cross-region-warm-standby.mmd](images/29-04-cross-region-warm-standby.mmd)</sub>

- DR dành cho những tình huống **không còn lựa chọn nào khác**.
- Có một DB với **gần như đầy đủ** trạng thái của DB gốc vẫn **tốt hơn rất, rất nhiều** so với không có gì: ít nhất ta có thể **phục vụ khách hàng trở lại**.
- Đây là **quyết định có ý thức** của tổ chức: khi thảm họa xảy ra, họ **chấp nhận sống chung** với một ít lost updates.

> Liên hệ [bài 17: Datacenter Redundancy](17-datacenter-redundancy.md): zone gần nhau dùng sync, còn region xa nhau dùng async kiểu active-passive DR.

### ⚡ Use case 2: Cần hiệu năng cao, không quá lo lost updates

- Tác dụng phụ **tích cực** của async: **hiệu năng cao**.
- Transaction chỉ cần ghi trên **một DB duy nhất** là báo xong cho client.
- Vì thế **nhanh hơn nhiều** so với Hot Standby.
- Nếu hệ thống **không coi lost updates là vấn đề lớn**, có thể chọn thiết lập này.

---

## 6. So sánh Hot Standby và Warm Standby

| Tiêu chí | 🔥 Hot Standby | 🌡️ Warm Standby |
|----------|---------------|-----------------|
| Replication | Synchronous | **Asynchronous** (theo lô, định kỳ) |
| Primary ACK client khi | Secondary đã ghi log và ACK | **Ngay khi Primary ghi xong** |
| Trạng thái Secondary | Luôn giống Primary | **Luôn chậm hơn** (đang catch-up) |
| Mất dữ liệu khi lỗi | Không | **Có thể** (nếu cả máy Primary mất) |
| Tốc độ failover | Nhanh (switch là xong) | **Chậm hơn** (phải catch-up) |
| Hiệu năng ghi | Chậm hơn | **Cao** (ghi một DB) |
| Khoảng cách hai nút | Phải gần | **Có thể rất xa** |
| Use case | HA trong cùng DC/region | **Disaster Recovery**, hệ cần hiệu năng cao |

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **RPO > 0:** lượng dữ liệu có thể mất bằng **replication lag** tại thời điểm sự cố, thường từ vài giây tới vài phút.
> - **Lưu ý thuật ngữ:** "hot/warm" trong khóa học là theo **mức đồng bộ dữ liệu**. Trong PostgreSQL, "**hot standby**" lại mang nghĩa khác: standby **cho phép đọc** (read-only query), dù replication có thể là async.
> - **Triển khai async:**
>   - **PostgreSQL**: streaming replication (mặc định là async) hoặc WAL archive/log shipping.
>   - **MySQL**: binlog replication (mặc định async).
>   - **Oracle Data Guard**: chế độ Maximum Performance.
>   - **AWS**: RDS cross-region read replica, Aurora Global Database (lag thường dưới 1 giây).
> - **Kịch bản "máy còn sống, lấy được log":** trên cloud, nếu volume lưu trữ (ví dụ EBS) tách rời máy ảo, có thể **gắn volume sang máy khác** để lấy WAL/redo còn thiếu.
> - **Khi Primary cũ sống lại:** nó có thể chứa những transaction mà Primary mới không có (phân kỳ, divergence). Thường phải **bỏ phần đó** và đồng bộ lại từ Primary mới, ví dụ dùng `pg_rewind`. Đó chính là các lost updates.
> - **Mô hình phổ biến kết hợp cả hai:** 1 Primary + 1 Hot Standby **sync** ở zone khác (HA) + 1 Warm Standby **async** ở region khác (DR).

---

## 💡 Ý chính

> - Warm Standby = **Asynchronous Replication**: Primary báo client "xong" ngay. Thay đổi được ghi log rồi gửi sang Secondary **theo lô, định kỳ**.
> - Secondary **luôn đuổi theo** Primary (có lag).
> - Khi Primary sập:
>   - Nếu **máy còn** thì lấy log, catch-up rồi lên Primary mới, không mất dữ liệu nhưng **chậm**.
>   - Nếu **cả máy mất** thì **mất các cập nhật mới nhất** (lost updates).
> - Nhược điểm: **có thể lost updates** và **failover chậm**.
> - Dùng cho **Disaster Recovery** (replica ở xa chỉ có thể dùng async, và tổ chức **chủ động chấp nhận** mất một ít dữ liệu), hoặc khi cần **hiệu năng ghi cao**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "there is always a catch up **going up**" | catch-up **going on** | Lỗi nhận dạng giọng nói |
| "the instance will not be available, **instance server**" | the **DB instance / DB server process** | Ý là **tiến trình DB** chết, còn **máy (machine)** vẫn sống |
| "it's far, far better to **come up with** something which has near about all the changes" | ...to **end up with / have** something... | Ý là có DB gần đủ dữ liệu vẫn tốt hơn không có gì |
| "**when this new when this old standby** becomes the new primary" | when this **old standby** becomes the new primary | Giảng viên tự sửa lời giữa câu |
| "And where we do not have lost updates as a concern. Then we can go for this kind of setup" | | Câu bị ngắt đôi. Ý: khi lost updates **không phải mối lo**, có thể chọn thiết lập này để có hiệu năng cao |
