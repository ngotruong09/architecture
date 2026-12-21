# 32. Best Practices cho Failover

> Khép lại chủ đề Fault Recovery / High Availability bằng **hai best practice**:
> 1. **Tự động hóa failover** (Failover Automation)
> 2. **Kiểm thử failover định kỳ trên production** (Regular Failover Testing in Production)

---

## 1. Best Practice 1: Tự động hóa Failover

### Vì sao bắt buộc phải tự động?

| Vấn đề nếu failover **thủ công** | Hậu quả |
|----------------------------------|---------|
| ⏱️ Các bước failover **rất tốn thời gian** khi làm tay | **Downtime tăng** |
| 🌙 Sự cố có thể xảy ra **bất kỳ lúc nào**: ban ngày hoặc **nửa đêm khi không ai trực** | **Không có ai** khởi động các bước thủ công, nên hệ thống nằm chết chờ người |

```
  THỦ CÔNG:
  💥 lỗi 2:00 AM ─► (không ai thấy) ─► 7:30 AM có người phát hiện ─► làm từng bước ─► 9:00 AM hồi phục
                    └──────────────────── downtime ~7 giờ ──────────────────────┘

  TỰ ĐỘNG:
  💥 lỗi 2:00 AM ─► monitor phát hiện ─► tự failover ─► 2:01 AM hồi phục
                    └──────── downtime ~1 phút ────────┘
```

👉 **Failover automation là tuyệt đối quan trọng.**

> Liên hệ: chuỗi **phát hiện → khôi phục** tự động đã học ở [bài 21 (External Monitoring)](21-external-monitoring-service.md), [bài 22 (Heartbeat trong cluster)](22-internal-cluster-monitoring.md), [bài 26 (cơ chế failover)](26-stateful-failover-mechanisms.md).

---

## 2. Best Practice 2: Kiểm thử Failover **trên Production**, **định kỳ**

### 2.1. Vì sao phải test **trên production**?

- Test failover trên **môi trường test** thì **tốt**, nhưng **chưa đủ**.
- Ta phải **tự đảm bảo** rằng failover **thực sự chạy được trên production**: môi trường thật, cấu hình thật, mạng thật, tải thật.
- 👉 Vì vậy **phải test trên production**.

### 2.2. Vì sao phải test **định kỳ**, không chỉ một lần?

- Thứ **chạy được 6 tháng trước** **có thể không chạy được hôm nay**.
- Hệ thống **liên tục tiến hóa**, thay đổi **mỗi ngày**: **mỗi lần check-in code** là hệ thống lại thay đổi.
- 👉 Phải **xác nhận lại (revalidate)** các bước failover **thường xuyên**.

```
  Tháng 1: test failover ✅
  Tháng 2: + đổi cấu hình DB, thêm service mới
  Tháng 4: + nâng version, đổi network rule
  Tháng 6: 💥 sự cố thật → failover ❌ (không ai biết nó đã hỏng từ tháng 4)
```

### 2.3. Lợi ích then chốt: lỗi lộ ra **khi có người ở đó**

```
  ┌───────────────────────────────────────┐        ┌───────────────────────────────────────┐
  │ TEST CHỦ ĐỘNG (giờ hành chính)        │        │ SỰ CỐ THẬT (nửa đêm, không ai trực)   │
  │ failover hỏng ─► có người sửa ngay ✅ │  ───►  │ các bước đã được test & sửa ─► tự     │
  │                                       │        │ động chạy đúng, hệ thống tự cứu ✅    │
  └───────────────────────────────────────┘        └───────────────────────────────────────┘
```

- Khi test, nếu **các bước failover bị lỗi**, thì **ít nhất cũng có người ở đó để sửa**.
- Nhờ vậy, các bước failover đã được **sửa xong**.
- Lần sau khi hệ thống gặp sự cố thật mà **không ai có mặt**, các bước failover **đã được kiểm chứng kỹ** và sẽ **tự lo cho hệ thống**.

👉 **Kiểm thử định kỳ các bước failover trên production là tuyệt đối quan trọng.**

---

## 3. Hai best practice bổ trợ nhau

| | Failover Automation | Regular Testing in Production |
|---|---|---|
| Giải quyết | Failover **nhanh** và **không cần người** | Failover **chắc chắn đúng** khi cần |
| Thiếu nó thì | Downtime dài, phụ thuộc người trực | Tự động hóa có thể **âm thầm hỏng** mà không ai biết |

> 💡 **Tự động hóa mà không test** là "niềm tin mù quáng". **Test mà không tự động** thì vẫn chậm và phụ thuộc người. Cần **cả hai**.

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Chaos Engineering:** hình thức "test failover trên production" có hệ thống. Ta **chủ động gây lỗi** để kiểm chứng hệ thống chịu được.
>   - **Netflix Chaos Monkey** ngẫu nhiên tắt instance trên production. **Chaos Kong** mô phỏng mất cả một region.
>   - Công cụ: **AWS Fault Injection Service**, **Azure Chaos Studio**, **Gremlin**, **LitmusChaos** / **Chaos Mesh** (Kubernetes).
> - **GameDay / DR Drill:** buổi diễn tập có kế hoạch, cả team cùng tham gia. Ví dụ chủ động chuyển DB Primary, tắt một AZ, hoặc chuyển toàn bộ sang DR site rồi failback.
> - **Bắt đầu an toàn:**
>   - Giới hạn **blast radius** (phạm vi ảnh hưởng), ví dụ chỉ 1 instance hay 1% traffic.
>   - Có **điều kiện dừng** (abort condition) và **rollback** sẵn.
>   - Làm **giờ hành chính**. Đây chính là ý "có người ở đó để sửa" của bài giảng.
> - **Runbook dạng code:** biến các bước failover thành **script/automation** có version control, thay vì tài liệu Word, để chúng thay đổi cùng hệ thống.
> - **Đo lường:** theo dõi **MTTD** (Mean Time To Detect) và **MTTR** (Mean Time To Recover / Repair) qua mỗi lần test để biết tự động hóa có thực sự rút ngắn downtime.
> - Trong các ngành được quản lý chặt như **tài chính, ngân hàng, bảo hiểm**, việc **diễn tập DR định kỳ** (BCP/DRP) thường là **yêu cầu tuân thủ** của cơ quan quản lý, không chỉ là best practice.

---

## 💡 Ý chính

> - **Tự động hóa failover:** làm tay thì **chậm** (tăng downtime) và **không ai làm** khi sự cố xảy ra lúc nửa đêm.
> - **Test failover trên production:** test ở môi trường test là chưa đủ, phải chắc chắn nó chạy trên **môi trường thật**.
> - **Test định kỳ:** hệ thống thay đổi sau mỗi lần check-in, nên thứ chạy được 6 tháng trước **có thể đã hỏng**.
> - Test chủ động thì lỗi lộ ra **khi có người sửa**. Đến lúc sự cố thật xảy ra mà **không ai có mặt**, failover đã được kiểm chứng và **tự cứu hệ thống**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "we have to **make, we have to assure** ourselves" | we have to **assure** ourselves | Giảng viên tự sửa lời |
| "Something which has worked six months back **is not, may not** work today" | ...**may not** work today | Giảng viên tự sửa lời |
| "our failover steps **fails**" | failover steps **fail** | Lỗi chia động từ (số nhiều) |
| "the failure may happen sometime during the day or in the night" | | Ý nhấn mạnh: **bất kỳ lúc nào**, đặc biệt ban đêm khi không ai trực |
