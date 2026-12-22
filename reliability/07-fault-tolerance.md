# Fault Tolerance (Khả năng chịu lỗi)

---

## 1. Từ "mục tiêu" sang "cách làm"

- **Reliability** và **availability** là **thuộc tính hệ thống ảnh hưởng tới trải nghiệm người dùng (user experience)**.
- ❓ **Làm sao "kỹ thuật hóa" (engineer) các thuộc tính này** vào hệ thống?
- 👉 **Câu trả lời: làm cho hệ thống chịu lỗi (fault tolerant).**

| Khái niệm | Vai trò |
|---|---|
| **Reliability**, **Availability** | **Mục tiêu (goal)**: thứ người dùng cảm nhận |
| **Fault Tolerance** | **Phương tiện (means)**: cách **engineer** reliability và availability |

![Fault tolerance dẫn tới reliability, availability và user experience](images/07-01-fault-tolerance-to-ux.png)

<sub>Nguồn Mermaid: [images/07-01-fault-tolerance-to-ux.mmd](images/07-01-fault-tolerance-to-ux.mmd)</sub>

---

## 2. Định nghĩa

> **Fault tolerance** là việc **engineer reliability và availability** vào hệ thống. Nghĩa là hệ thống phải **hoạt động như kỳ vọng** và **luôn sẵn sàng hoàn toàn**, **ngay cả khi có lỗi bên trong hệ thống**.

---

## 3. Ba khả năng cốt lõi của Fault Tolerance

| # | Khả năng | Mô tả |
|---|---|---|
| 1 | **Detect** (phát hiện) | **Phát hiện partial failure**, và việc phát hiện phải **tự động (automatic)**. Có thể có **hỏng toàn bộ**, nhưng **thường là partial failure** |
| 2 | **Handle** (xử lý) | Khi lỗi **xảy ra**, phải **có cách xử lý** |
| 3 | **Recover** (khôi phục) | Cuối cùng phải **khôi phục được** từ partial failure |

![Lỗi xảy ra: detect, handle, recover](images/07-02-detect-handle-recover.png)

<sub>Nguồn Mermaid: [images/07-02-detect-handle-recover.mmd](images/07-02-detect-handle-recover.mmd)</sub>

👉 Đây là **các khía cạnh phải engineer hoặc xây dựng vào hệ thống**, và sẽ được học **rất chi tiết** trong module này.

---

## 4. Serviceability (khả năng bảo trì, phục vụ)

- Khi làm hệ thống **fault tolerant**, cần làm nó **highly serviceable** (dễ bảo trì, dễ can thiệp).
- **Lý do**: **chỉ khi dễ bảo trì**, ta mới:
  - **Xử lý được lỗi**, và
  - **Khôi phục được** từ lỗi.
- 👉 **Phải đảm bảo hệ thống cũng highly serviceable.**

> 📝 **Bổ sung, ngoài bài giảng:** bộ ba **RAS** (Reliability, Availability, Serviceability) là thuật ngữ kinh điển trong thiết kế hệ thống. Serviceability gồm: **dễ chẩn đoán** (log, metrics, tracing), **dễ thay thế thành phần hỏng**, **dễ deploy hoặc rollback**, **tự động hóa vận hành**. Nó giúp **giảm MTTR**, và từ đó **tăng availability**.

---

## 5. Tóm lại

> 💡 **Ý chính:**
> - **Reliability và availability là mục tiêu** (ảnh hưởng tới UX). **Fault tolerance là cách đạt được chúng.**
> - Fault tolerance = hệ thống **hoạt động đúng và sẵn sàng ngay cả khi có lỗi**, nhờ **3 khả năng**: **phát hiện tự động**, **xử lý**, **khôi phục** partial failure.
> - Hệ thống cũng phải **highly serviceable** (dễ bảo trì), vì có vậy mới xử lý và khôi phục lỗi hiệu quả.
