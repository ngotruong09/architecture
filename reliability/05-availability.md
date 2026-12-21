# Availability (Tính sẵn sàng)

**Availability** là một thuộc tính hệ thống **mở rộng (extends) từ reliability**.

---

## 1. Reliability chưa nói gì về thời gian ngừng hoạt động

- **Reliability** nói rằng: trong **một ngày (24 giờ)**, nếu hệ thống **vận hành 8 giờ**, thì **trong 8 giờ đó** hệ thống phải **hoạt động đúng**.
- Reliability **không quan tâm** hệ thống **không sẵn sàng bao lâu**, tức là **24 − 8 = 16 giờ** còn lại.
- 👉 **Availability nói chính xác về khoảng thời gian không sẵn sàng (unavailable time) này.**

```
   0h ──────────────────────────────────────────────────────── 24h
   │◄── 8h vận hành ──►│◄──────────── 16h không hoạt động ──────────►│
     RELIABILITY quan tâm         AVAILABILITY quan tâm cả khoảng này
     (hoạt động ĐÚNG trong 8h)    (hệ thống có SẴN SÀNG không?)
```

---

## 2. Vì sao availability quan trọng?

### Ví dụ: hệ thống e-commerce hoạt động 24/7

- Hệ thống **kinh doanh 24 giờ**.
- Nếu **sập 1 giờ, 2 giờ**, hay **chỉ nửa tiếng**:
  - **Mất doanh thu** tương ứng với khoảng thời gian đó.
  - **Mất thiện cảm (goodwill)** của những khách hàng **đến đúng lúc đó** và **thấy hệ thống không sẵn sàng**.
- 👉 Với những hệ thống này, **availability rất quan trọng**, vì chúng **được kỳ vọng sẵn sàng gần như mọi lúc**.

---

## 3. Định nghĩa

> **Availability là xác suất hệ thống hoạt động đúng tại một thời điểm bất kỳ (at any given time) và sẵn sàng phục vụ.**

| | **Reliability** | **Availability** |
|---|---|---|
| **Định nghĩa** | Xác suất hoạt động đúng **trong một khoảng thời gian cho trước** | Xác suất hoạt động đúng **tại một thời điểm bất kỳ** |
| **Quan tâm** | Hệ thống có **chạy đúng suốt thời gian vận hành** không | Hệ thống có **sẵn sàng** khi ai đó cần không |

---

## 4. Cách đo

### Theo thời gian

```
                        Uptime
   Availability = ───────────────────
                   Uptime + Downtime
```

- **Uptime**: thời gian ứng dụng **sẵn sàng**.
- **Total time** = **Uptime + Downtime**.

### Theo request (định nghĩa thay thế)

Nếu request **liên tục đổ vào** hệ thống:

```
                   Số request thành công
   Availability = ───────────────────────
                    Tổng số request
```

👉 **Lý tưởng là 100%.**

> 📝 **Bổ sung, ngoài bài giảng:** availability thường được biểu diễn bằng **"số 9" (nines)**:
>
> | Availability | Downtime tối đa / năm | / tháng |
> |---|---|---|
> | 99% ("two nines") | ~3,65 ngày | ~7,2 giờ |
> | 99,9% ("three nines") | ~8,76 giờ | ~43,8 phút |
> | 99,99% ("four nines") | ~52,6 phút | ~4,4 phút |
> | 99,999% ("five nines") | ~5,26 phút | ~26 giây |
>
> Công thức liên quan: `Availability = MTBF / (MTBF + MTTR)` (MTTR = Mean Time To Repair). Để tăng availability, hoặc **tăng MTBF** (ít hỏng), hoặc **giảm MTTR** (khôi phục nhanh).

---

## 5. Downtime là không tránh khỏi, nên mục tiêu là giảm thiểu

Hệ thống **sẽ có lúc ngừng hoạt động**, vì:
- **Nâng cấp (upgrade)** hệ thống.
- **Partial failure** hoặc **hỏng toàn bộ**.

> 🎯 **Mục tiêu luôn là giảm tối thiểu downtime.** Kể cả khi hệ thống sập, nó **được kỳ vọng khôi phục nhanh**.

---

## 6. Tóm lại

> 💡 **Ý chính:**
> - **Availability mở rộng reliability**: không chỉ **chạy đúng khi đang vận hành**, mà còn **sẵn sàng tại bất kỳ thời điểm nào**.
> - Quan trọng với hệ thống **24/7** như e-commerce, vì **sập là mất doanh thu và mất lòng khách**.
> - Đo bằng **Uptime / (Uptime + Downtime)**, hoặc **Request thành công / Tổng request**. Lý tưởng là 100%.
> - **Downtime không tránh khỏi** (do upgrade hay lỗi), nên mục tiêu là **giảm thiểu downtime** và **khôi phục nhanh**.

---

### Ghi chú sửa lỗi transcript
- "we can compute availability **within** alternative definition" → "we can compute availability **with an** alternative definition".
