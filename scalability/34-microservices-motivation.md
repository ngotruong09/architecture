# Động lực (Motivation) của Microservices

---

## 1. SOA vs Microservices: cần phân biệt rõ

- **Thường khi làm kiến trúc microservices**, ta **đi một con đường lưng chừng (middle path)** giữa:
  - **Service-Oriented Architecture (SOA)**, tức là **kiến trúc dựa trên service thông thường**, và
  - **Microservices architecture**.
- Thậm chí **đôi khi không ý thức được** mình đang đi con đường nào.
- 👉 Phải **hiểu thật rõ** **microservices architecture là gì** và **SOA là gì**.

Trước hết: **ta muốn đạt được gì khi làm microservices?**

---

## 2. Tác động của kiến trúc: chính và phụ

- **Khía cạnh quan trọng nhất** của bất kỳ kiến trúc nào là **nó tác động thế nào tới người dùng cuối (end user)**: về **performance**, **scalability**, **chi phí**…
- Ngoài ra kiến trúc còn có **lợi ích cho team phát triển và triển khai**, nhưng **những lợi ích này chỉ là thứ yếu (secondary)**.

👉 Xem **tác động chính** trước, vì đó cũng là **động lực chính** để làm microservices.

---

## 3. Mục tiêu bên ngoài (External goals): người dùng cảm nhận được

### a. Scalability rất cao (very high scalability)

- Phụ thuộc vào **decentralization** và **independence** ([bài 05](05-scalability-principles.md)).
- Phần microservices sẽ bàn **microservices mang lại decentralization hoàn toàn và independence hoàn toàn** như thế nào.

### b. Triển khai thường xuyên (frequent deployment)

- Nếu **triển khai hệ thống rất thường xuyên**, người dùng **nhận được tính năng mới hoặc cải tiến từng bước (incremental)** **với tần suất cao hơn**.
- 👉 **Tác động tích cực tới business**, và đây là **một động lực lớn** để làm microservices.

---

## 4. Mục tiêu bên trong (Internal goals): lợi ích cho hệ thống và team

### a. Independent services (service độc lập)

- **Quan trọng cho scalability**: service độc lập thì **scale riêng được**.

### b. Independent development (phát triển độc lập)

- **Các team khác nhau làm việc trên các service khác nhau.**
- 👉 **Rất hữu ích** khi xây **hệ thống quy mô lớn**.

### c. Independent deployment (triển khai độc lập)

- Với hệ thống lớn, **không thể nói** *"Tôi sẽ release toàn bộ hệ thống khi mọi service đã sẵn sàng."*
- Phải **release từng phần (partial release)**, nghĩa là **triển khai từng phần (partial deployment)**.
- **Ví dụ**: có **100 service**, muốn deploy **3 service** thì phải **deploy được 3 service đó một cách độc lập**.

### Từ independent deployment đến frequent deployment

- Nếu deploy service **độc lập**, **không phải chờ service khác**, thì:
  - **Không phải chờ** các service khác **phát triển xong**.
  - **Không cần deploy đồng thời** với các service khác.
  - 👉 **Deploy bất cứ khi nào muốn**, và **bao nhiêu lần cũng được**.
- 👉 Đó chính là **frequent deployment**.

---

## 5. Chuỗi phụ thuộc giữa các thuộc tính

Các thuộc tính này **phụ thuộc lẫn nhau** theo một chuỗi:

```
   ┌──────────────────────┐
   │ Independent Services │ ─────────────────────────► Very High Scalability  (EXTERNAL)
   └──────────┬───────────┘
              │ là điều kiện cho
              ▼
   ┌──────────────────────────┐
   │ Independent Development  │                      (INTERNAL)
   └──────────┬───────────────┘
              │ là điều kiện cho
              ▼
   ┌──────────────────────────┐
   │ Independent Deployment   │                      (INTERNAL)
   └──────────┬───────────────┘
              │ dẫn tới
              ▼
   ┌──────────────────────────┐
   │ Frequent Deployment      │                      (EXTERNAL)
   └──────────────────────────┘
```

- **Không có service độc lập** thì **không phát triển độc lập** được.
- **Không phát triển độc lập** thì **không deploy độc lập** được.
- **Không deploy độc lập** thì **không deploy thường xuyên** được, tức là không deploy bất cứ khi nào muốn.

| Loại | Mục tiêu | Ai thấy tác động |
|---|---|---|
| **External** (chính) | **Very high scalability**, **Frequent deployment** | **Người dùng cuối, business** |
| **Internal** (phụ) | **Independent services**, **Independent development**, **Independent deployment** | **Hệ thống và team**. Quan trọng vì chúng **dẫn tới** các mục tiêu external |

---

## 6. Tóm lại

> 💡 **Ý chính:**
> - Cần **phân biệt rõ SOA và microservices**, vì nhiều khi ta đi **lưng chừng giữa hai bên** mà không biết.
> - **Hai động lực chính (external)** để làm microservices:
>   1. **Scalability rất cao**, nhờ **decentralization và independence hoàn toàn**.
>   2. **Frequent deployment**: đưa tính năng mới tới user **nhanh và thường xuyên**.
> - **Ba mục tiêu nội bộ** tạo thành **chuỗi**: **Independent services → Independent development → Independent deployment → Frequent deployment**.

---

### Ghi chú sửa lỗi transcript
- "we take a **middle part**" / "what **part** we have taken" → "**middle path**" / "what **path** we have taken".
- "So that's **called less** frequent deployment" → "So that's **called** frequent deployment". "Less" là lỗi nhận dạng giọng nói và làm sai nghĩa.
