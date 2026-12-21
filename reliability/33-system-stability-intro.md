# 33. Giới thiệu chủ đề System Stability (Độ ổn định của hệ thống)

> Đây là **chủ đề mới** trong module **System Reliability**: **System Stability**.

---

## 1. Vị trí trong module Reliability

```
 MODULE: SYSTEM RELIABILITY
 ├── Failures & khái niệm (Reliability, Availability, Fault Tolerance)   [bài 01–09]
 ├── Redundancy                                                           [bài 10–17]
 ├── Fault Detection                                                      [bài 18–23]
 ├── Fault Recovery / High Availability                                   [bài 24–32]
 └── ▶ SYSTEM STABILITY  ◄── bắt đầu từ bài này                           [bài 33– ]
```

---

## 2. Chủ đề này giải quyết vấn đề gì?

**Bối cảnh:** hệ thống đang chịu **tải rất nặng (severe load)**, và tải đó **vượt quá**:
- mức hệ thống **có thể xử lý**, hoặc
- mức hệ thống **có thể scale lên tới**.

**Câu hỏi trung tâm:**
> Khi tải vượt ngưỡng đó, cần **những cách tiếp cận và thực hành thiết kế nào** để **hệ thống vẫn ổn định** (không sụp đổ)?

```
  Tải
   ▲
   │                                   ╱ tải thực tế (đột biến)
   │                                 ╱
   │ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ╳ ─ ─ ─ ─  giới hạn xử lý / scale tối đa
   │                            ╱  ▲
   │                          ╱    │  VÙNG CỦA "SYSTEM STABILITY":
   │                        ╱      │  làm sao hệ thống không sụp đổ
   │      ____________ ___╱        │  khi tải vượt quá khả năng?
   │ ____╱
   └────────────────────────────────────────────► Thời gian
```

---

## 3. Phân biệt với các chủ đề trước

| Chủ đề | Câu hỏi chính |
|--------|---------------|
| **Scalability** ([module scalability](../scalability/00-overview.md)) | Làm sao **tăng khả năng xử lý** khi tải tăng? |
| **Fault Recovery / HA** ([bài 24–32](24-fault-recovery-intro.md)) | Làm sao **khôi phục** khi một thành phần **hỏng**? |
| **System Stability** (chủ đề này) | Tải đã **vượt quá cả khả năng scale**, vậy làm sao hệ thống vẫn **ổn định**, không sụp hàng loạt? |

> Scalability cũng có giới hạn: auto scaling cần thời gian, chi phí có trần, và DB, dịch vụ bên ngoài không scale vô hạn. Stability là **lớp phòng thủ cuối cùng** khi đã chạm giới hạn đó.

---

> 📝 **Bổ sung, ngoài bài giảng:** Phần này dự đoán, bài giảng chưa nói. Các kỹ thuật stability thường gặp, có thể sẽ được học trong chủ đề này:
> - **Timeouts:** không chờ vô hạn một dịch vụ chậm.
> - **Retry có backoff và jitter:** thử lại thông minh, tránh "bão retry".
> - **Circuit Breaker:** ngắt mạch khi dịch vụ phía sau liên tục lỗi.
> - **Bulkhead:** chia ngăn tài nguyên để lỗi một phần không lan ra toàn hệ.
> - **Rate Limiting / Throttling:** giới hạn số request từ mỗi client.
> - **Load Shedding:** chủ động từ chối bớt request khi quá tải.
> - **Backpressure:** báo ngược cho phía gửi biết để chậm lại.
> - **Graceful Degradation:** tắt tính năng phụ để giữ tính năng chính.
>
> Nguồn tham khảo kinh điển: sách **"Release It!"** của **Michael T. Nygard**, gồm các chương *Stability Patterns* và *Stability Antipatterns*.

---

## 💡 Ý chính

> - **System Stability** là chủ đề tiếp theo của module Reliability.
> - Trọng tâm: khi **tải vượt quá** khả năng **xử lý và scale** của hệ thống, cần **thực hành thiết kế** gì để hệ thống **vẫn ổn định**?
> - Đây là lớp phòng thủ **sau** scalability và fault recovery.

---

### Ghi chú sửa lỗi transcript

Bài giới thiệu ngắn, **không có lỗi nhận dạng đáng kể**.
