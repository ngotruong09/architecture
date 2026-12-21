# 28. Khôi phục Database – Hot Standby

> Bài này bắt đầu phần **khôi phục Database**. Có nhiều kiểu redundancy cho DB, và ta sẽ lần lượt học từng kiểu. Bài này học kiểu đầu tiên: **Hot Standby**.

---

## 1. Các kiểu redundancy cho Database

| Kiểu | Tên | Ý tưởng chính (giới thiệu) |
|------|-----|---------------------------|
| 🔥 | **Hot Standby** | Secondary luôn ở **đúng cùng trạng thái** với Primary (bài này) |
| 🌡️ | **Warm Standby** | Secondary có sẵn nhưng có thể **chậm hơn** Primary (bài sau) |
| 🧊 | **Cold Backup** | Chỉ có **bản backup**, khi cần mới dựng lại (bài sau) |

> Ba mức hot/warm/cold đã được giới thiệu tổng quát ở [bài 11](11-redundancy-types-hot-warm-cold.md) và áp dụng cho stateful component ở [bài 14](14-redundancy-stateful-components.md).

---

## 2. Tiền đề: chỉ xét mô hình Master–Slave

Ở phần Scalability ([scalability/11](../scalability/11-database-replication.md), [scalability/12](../scalability/12-database-replication-configurations.md)) ta đã học hai kiểu replication:

| Kiểu | Đặc điểm | Có bàn trong phần này? |
|------|----------|------------------------|
| **Master–Master** | Cả hai nút đều nhận ghi, nên có thể gây **write conflict** (xung đột ghi). Chỉ dùng cho **use case rất đặc thù**, ít phổ biến. | ❌ Không |
| **Master–Slave** | Chỉ Master (Primary) nhận ghi, Slave (Secondary) nhận bản sao | ✅ Có |

👉 Hot Standby, Warm Standby và Cold Backup trong các bài này đều là **thiết lập Master–Slave**.

---

## 3. Hot Standby: khi nào dùng?

Hot Standby dùng khi ta muốn:

1. **Downtime do quá trình khôi phục thấp nhất có thể.**
   - Vẫn sẽ có downtime (phải phát hiện lỗi và chuyển đổi), nhưng ta muốn nó **càng ngắn càng tốt**.
2. **Không mất dữ liệu (no data loss)** vì quá trình khôi phục.

👉 Cách đạt được: thiết lập **Synchronous Replication** (đồng bộ **đồng bộ**) giữa Primary và Secondary.

---

## 4. Cách Synchronous Replication hoạt động

```
  Client                 Instance 1 (PRIMARY)          Instance 2 (SECONDARY)
    │                            │                              │
    │ ① Ghi (transaction)        │                              │
    │───────────────────────────►│                              │
    │                            │ ② Gửi transaction            │
    │                            │─────────────────────────────►│
    │                            │                              │ ③ Ghi vào
    │                            │                              │   log file
    │                            │ ④ ACK ("đã ghi xong")        │
    │                            │◄─────────────────────────────│
    │                            │ ⑤ Primary coi                │
    │                            │   transaction là DONE        │
    │ ⑥ ACK "transaction xong"   │                              │
    │◄───────────────────────────│                              │
```

Chi tiết:
1. Client gửi **mọi request** tới **Primary**.
2. Khi có thay đổi dữ liệu, **trước khi báo client là xong**, Primary **gửi transaction sang Secondary**.
3. Secondary **ghi transaction vào log file** của nó.
4. Secondary gửi **acknowledgement (ACK)** về Primary.
5. **Chỉ khi nhận được ACK**, Primary mới coi transaction là **hoàn tất**.
6. **Chỉ sau đó** Primary mới trả ACK cho client.

👉 Kết quả: **tại mọi thời điểm, Primary và Secondary ở cùng một trạng thái.**

---

## 5. Khi Primary sập

```
   ┌──────────────┐              ┌──────────────────────────┐
   │ PRIMARY  ✗   │   failover   │ SECONDARY → PRIMARY MỚI  │
   │ (state = S)  │  ─────────►  │ (state = S, y hệt)       │
   └──────────────┘              └──────────────────────────┘
                                         ▲
                                  Client chuyển sang
                                  (VIP / Registry / DNS / Router – bài 26)
```

- Failover diễn ra, và Secondary **sẵn sàng phục vụ ngay lập tức**.
- Downtime **chỉ gồm**:
  - Thời gian cơ chế failover **phát hiện** Primary đã sập.
  - Thời gian **chuyển (switch)** sang Secondary.
- Chuyển xong thì Secondary (giờ là **Primary mới**) phục vụ request được ngay, vì nó ở **đúng trạng thái** của Primary cũ.
- **Không mất dữ liệu**, vì mọi transaction đã báo "xong" cho client đều đã có ở Secondary.

✅ Đây **thường là thiết lập được ưu tiên** (preferred setup).

---

## 6. Hạn chế của Hot Standby

### ⚠️ Hạn chế 1: Primary và Secondary phải đặt **gần nhau**

- Sync replication chỉ chạy tốt khi **độ trễ mạng (lag)** giữa hai nút **rất thấp**.
- Nếu lag lớn thì **mỗi transaction** phải chờ đi về giữa hai nút, nên mất nhiều thời gian và **client chịu latency cao**.
- Do đó cần **kết nối mạng rất tốt** và **lag tối thiểu**, ví dụ cùng data center hoặc các zone trong cùng region.

> Liên hệ [bài 17](17-datacenter-redundancy.md): sync replication dùng giữa các **zone** (gần nhau). Giữa các **region** (xa nhau) thì dùng async.

### ⚠️ Hạn chế 2: Ghi (write) **chậm hơn**

- Mỗi lần ghi, ta không ghi vào **một** DB mà phải ghi vào **cả DB kia**.
- Transaction chỉ được tuyên bố thành công khi ghi **thành công trên cả hai DB**.
- Vì thế **hiệu năng ghi giảm** đi một chút.

```
 Không replication:   Client ─► Primary ghi ─► ACK                     (nhanh)
 Sync replication:    Client ─► Primary ghi ─► Secondary ghi ─► ACK ─► ACK  (chậm hơn 1 round-trip)
```

---

## 7. Tổng kết Hot Standby

| Tiêu chí | Hot Standby (Sync Replication) |
|----------|-------------------------------|
| Trạng thái Secondary | **Luôn giống hệt** Primary |
| Downtime khi lỗi | **Rất thấp** (chỉ phát hiện lỗi và switch) |
| Mất dữ liệu | **Không** |
| Vị trí hai nút | Phải **gần nhau**, mạng tốt, lag thấp |
| Hiệu năng ghi | **Chậm hơn** (phải chờ Secondary ACK) |
| Mức độ phổ biến | **Thường được ưu tiên** |

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **RTO / RPO:** hai chỉ số đo khôi phục.
>   - **RTO** (Recovery Time Objective) là thời gian downtime chấp nhận được.
>   - **RPO** (Recovery Point Objective) là lượng dữ liệu mất chấp nhận được.
>   - Hot Standby với sync replication cho **RPO = 0** và **RTO thấp** (giây đến vài chục giây).
> - **"Ghi vào log file" của Secondary:** thường nghĩa là ghi vào **WAL / redo log** và flush xuống đĩa. Dữ liệu **chưa chắc đã được apply** vào bảng. Vì thế nhiều hệ có thêm các mức khác nhau:
>   - PostgreSQL `synchronous_commit` có các mức `remote_write`, `on` (flush) và `remote_apply`.
> - **Triển khai thực tế:**
>   - **PostgreSQL**: `synchronous_standby_names`.
>   - **MySQL**: semi-synchronous replication hoặc Group Replication.
>   - **Oracle Data Guard**: chế độ Maximum Availability hoặc Maximum Protection.
>   - **SQL Server Always On**: synchronous-commit mode.
>   - **AWS RDS Multi-AZ**: replication đồng bộ tới standby ở AZ khác.
> - **Rủi ro ngược của sync:** nếu **Secondary chết hoặc mạng giữa hai nút đứt**, Primary có thể **bị treo ghi** vì chờ ACK mãi. Các hệ thường có hai lựa chọn:
>   - **Hạ cấp tạm sang async** để giữ availability. Ví dụ Oracle Maximum Availability, MySQL semi-sync có timeout.
>   - **Chặn ghi** để tuyệt đối không mất dữ liệu. Ví dụ Oracle Maximum Protection.
> - Phương án phổ biến: **1 Primary + ≥2 Secondary**, chỉ cần **một** Secondary ACK là đủ (quorum commit), để một Secondary chết không làm treo hệ thống.

---

## 💡 Ý chính

> - DB recovery có 3 mức: **Hot Standby, Warm Standby, Cold Backup**, và đều dựa trên mô hình **Master–Slave**. Master–Master bị bỏ qua vì dễ write conflict và ít dùng.
> - **Hot Standby = Synchronous Replication:** Primary chỉ báo client "xong" khi Secondary đã ghi log và ACK.
> - Nhờ vậy Primary và Secondary **luôn cùng trạng thái**. Khi lỗi, failover xong là phục vụ ngay: **downtime thấp, không mất dữ liệu**.
> - Đổi lại: hai nút phải **ở gần nhau** (lag thấp) và **ghi chậm hơn**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "they can be **heart** redundancy" | **hot** redundancy | Lỗi nhận dạng giọng nói |
| "can result into **right** conflict" | **write** conflict | Đồng âm right/write |
| "only when the **rights** are successful on both databases" | **writes** | Đồng âm right/write |
| "hot standby,**`**" | hot standby, | Ký tự backtick thừa trong transcript |
| "replication setup... master master / master slave" | | Giảng viên nói "two kinds of setup, replication setup", ý là **hai kiểu cấu hình replication** |
