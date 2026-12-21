# Mục tiêu Availability: không cần (và không nên) đạt 100%

---

## 1. 100% availability rất khó, và có giá

- **Rất khó** xây dựng hệ thống **sẵn sàng 100%**, tức là **luôn luôn sẵn sàng**.
- **Availability có giá**: xây dựng **high availability rất tốn kém**.
- 👉 Cần xem **business có biện minh (justify) được chi phí đó không**.

### Downtime không tránh khỏi

- Có lúc phải **nâng cấp (upgrade) ứng dụng**, và trong khi nâng cấp **có trường hợp phải tắt ứng dụng một lúc**.
- 👉 **Dù làm gì đi nữa, sẽ có lúc ứng dụng ngừng hoạt động.**

### Business cũng không kỳ vọng 100%

- Từ góc độ business, **100% availability có thể không thực tế**, và **thậm chí không phải là kỳ vọng**.
- 👉 **Luôn có đánh đổi (trade-off).**

---

## 2. Ví dụ: hệ thống ATM (customer-facing)

- ATM **được kỳ vọng hoạt động mọi lúc**, **suốt cả năm**, vì nếu sập thì **người dùng không rút được tiền**.
- Ta **định lượng**: availability của ATM phải là **99,999%** ("five nines"), tương đương khoảng **5 phút downtime mỗi năm**.
- **5 phút/năm không phải là nhiều**:
  - Kể cả nếu chỉ xảy ra **một lần**, kéo dài **5 phút**, thì **business vẫn chịu được**.

### Không nên vượt quá mức business cần

- Nếu business **chịu được** mức downtime đó, thì **không có lý do** để vượt **trên mức availability này**.
- **Thêm một số 9 nữa** (ví dụ từ 99,999% lên 99,9999%) sẽ **tốn chi phí theo cấp số nhân (exponentially)**.
- 👉 **Không đáng.**

### Cách làm hợp lý

1. **Giới hạn ở một mức availability** mà **business biện minh được**.
2. **Công bố (publish)** cho khách hàng: *"Đây là mức availability bạn có thể kỳ vọng."*

> 📝 **Bổ sung, ngoài bài giảng:** mức availability công bố này chính là **SLA** (Service Level Agreement), cam kết với khách hàng. Nội bộ thường đặt **SLO** (Service Level Objective) cao hơn SLA một chút, và đo bằng **SLI** (Service Level Indicator).

---

## 3. Hệ thống nội bộ (internal)

- **Hệ thống nội bộ** là hệ thống **chỉ nhân viên tổ chức đó sử dụng**.
- Với hệ thống này, **99,9% availability là ổn**, tức là **khoảng 8 giờ downtime mỗi năm**.
- Hệ thống nội bộ **có mức chịu đựng (tolerance)** mà **hệ thống phục vụ khách hàng (customer-facing) không có**.

---

## 4. So sánh

| Loại hệ thống | Ví dụ | Availability mục tiêu | Downtime / năm |
|---|---|---|---|
| **Customer-facing quan trọng** | **ATM** | **99,999%** (five nines) | **~5 phút** |
| **Internal** | Hệ thống cho nhân viên | **99,9%** (three nines) | **~8 giờ** (chính xác ~8,76 giờ) |

```
   Chi phí
     ▲
     │                                          ●  99,9999%
     │                                        ╱
     │                                      ╱
     │                                   ●  99,999%
     │                              ╱
     │                     ●  99,99%
     │           ●  99,9%
     │  ●  99%
     └──────────────────────────────────────────────► Availability
        Mỗi số 9 thêm vào ⇒ chi phí tăng theo CẤP SỐ NHÂN
```

---

## 5. Tóm lại

> 💡 **Ý chính:**
> - **100% availability gần như không thể**: có upgrade, có lỗi. Business **cũng không kỳ vọng** mức đó.
> - **Mỗi số 9 thêm vào tốn chi phí theo cấp số nhân**, nên **chỉ đạt mức business biện minh được**.
> - **Định lượng** mức availability theo **loại hệ thống**: **ATM / customer-facing** cần khoảng **99,999%** (~5 phút/năm), **hệ thống nội bộ** thì **99,9%** (~8 giờ/năm) là đủ.
> - **Công bố** mức availability cho khách hàng (SLA), rồi **xây dựng hệ thống theo mức đó**.

---

### Ghi chú sửa lỗi transcript
- "more than this particular figure, **99 point three nine**" → "**99.999%**" (five nines), tức là con số vừa nêu cho ATM.
