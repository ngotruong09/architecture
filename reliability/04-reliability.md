# Reliability (Độ tin cậy)

Reliability engineering thường nói về **3 thuật ngữ**: **reliability**, **availability**, **fault tolerance**. Thực ra còn **thuật ngữ thứ 4** là **resilience** (khả năng phục hồi), **giống fault tolerance** (sẽ bàn sau).

---

## 1. Định nghĩa

> **Reliability** là thuộc tính hệ thống nói rằng: một hệ thống **đang hoạt động** (đang chạy production) **sẽ tiếp tục hoạt động đúng (function correctly)** và **luôn sẵn sàng phục vụ** **ngay cả khi có partial failure**.

---

## 2. Ví dụ: chuyến bay

- Máy bay **cất cánh từ điểm A** và **bay tới điểm B**.
- **Trong chuyến bay**, dù có **partial failure**, ví dụ **một động cơ hỏng**, thì **vẫn còn động cơ khác** giúp máy bay **bay an toàn**.
- 👉 Trong chuyến bay, máy bay **có thể phát sinh lỗi**, nhưng **vẫn tiếp tục hoạt động một cách tin cậy**.
- **Chức năng tin cậy** của nó là: **cất cánh an toàn, bay, và hạ cánh an toàn**.
  - Có partial failure thì chuyến bay **vẫn hoàn thành chức năng**.

### Điều quan trọng là "trong khoảng thời gian bay"

| Thời điểm | Có quan trọng với reliability không? |
|---|---|
| **Trước khi cất cánh** | ❌ Không quan trọng |
| **Trong chuyến bay** (từ cất cánh tới hạ cánh) | ✅ **Đây là điều quan trọng** |
| **Sau khi hạ cánh** | ❌ Không quan trọng |

- Nếu chuyến bay **bình thường**, **kể cả khi có lỗi**, thì ta nói **hệ thống đáng tin cậy (reliable)**.

```
   ✈ Cất cánh ───────────── trong chuyến bay ───────────── Hạ cánh ✈
   │◄──────────── khoảng thời gian (time interval) xét reliability ───────────►│
              ⚠ 1 động cơ hỏng ⇒ động cơ còn lại vẫn đưa máy bay tới đích
              ⇒ RELIABLE
```

---

## 3. Định nghĩa hình thức (toán học)

> **Reliability là xác suất hệ thống hoạt động đúng trong một khoảng thời gian cho trước (given time interval).**

- **"Trong một khoảng thời gian cho trước"** là điểm **rất quan trọng**.
- Ở ví dụ trên, khoảng thời gian là **từ lúc cất cánh tới lúc hạ cánh**.
- Trong khoảng đó máy bay **hoạt động hoàn hảo** thì nó **reliable**.

> 📝 **Bổ sung, ngoài bài giảng:** reliability thường được đo bằng **MTBF** (Mean Time Between Failures, thời gian trung bình giữa hai lần hỏng). Với giả định tỷ lệ hỏng không đổi λ, ta có `R(t) = e^(−λt)`, tức là khoảng thời gian càng dài thì xác suất chạy không lỗi càng giảm.

---

## 4. Tóm lại

> 💡 **Ý chính:**
> - **Reliability** = hệ thống **tiếp tục hoạt động đúng** và **sẵn sàng** **ngay cả khi có partial failure**.
> - Về hình thức: **xác suất hệ thống hoạt động đúng trong một khoảng thời gian cho trước**.
> - Ví dụ máy bay: **một động cơ hỏng nhưng vẫn bay an toàn** từ cất cánh tới hạ cánh, nên **reliable**. Chỉ **khoảng thời gian bay** mới quan trọng.
> - **Resilience** ≈ **fault tolerance** (sẽ bàn sau).
