# Lỗi (Failures) trong hệ thống quy mô lớn

---

## 1. Hệ thống quy mô lớn là hệ thống phân tán

- Muốn **scale** thì phải **scale ngang (horizontally scalable)**, và muốn scale ngang thì phải **phân tán (distributed)**.
- 👉 **Hệ thống quy mô lớn thường là hệ thống phân tán**, nên có:
  - **Rất nhiều thành phần (components)**.
  - **Mỗi thành phần có rất nhiều instance.**
- **Cách hệ thống quy mô lớn gặp lỗi khác hẳn** hệ thống nhỏ hay **monolith**. Lỗi ở đây có **một số tính chất đáng chú ý**.

---

## 2. Hệ thống ví dụ

Không thật sự lớn, nhưng **đủ đại diện** cho hệ thống quy mô lớn:

```
                                ┌─► Service #1 ─┐
   Browser ──► Load Balancer ───┼─► Service #2 ─┼──► Database
                                └─► Service #3 ─┘
```

- **3 thành phần**: **Load balancer**, **Service layer** (nhiều instance), **Database**.

---

## 3. Ba tính chất của lỗi trong hệ thống phân tán

### a. Lỗi độc lập (Independent failure)

- Nếu **một service instance sập**, đó là **lỗi độc lập**:
  - **Không liên quan** tới database hay load balancer.
  - **Không liên quan** tới **các instance khác** của cùng thành phần.
  - Nó **tự hỏng, độc lập**.

### b. Lỗi cục bộ (Partial failure)

- Đó **không phải lỗi của toàn bộ hệ thống**, tức là **không phải mọi thành phần đều hỏng**.
- Kể cả **database sập** thì **cũng không có nghĩa mọi thành phần đều hỏng**. Database **hỏng độc lập**, nên đây vẫn là **lỗi cục bộ**.

### c. Mức độ ảnh hưởng (Impact): từ nhẹ tới sập toàn bộ

| Thành phần hỏng | Ảnh hưởng | Lý do |
|---|---|---|
| **Một service instance** | 🟢 **Không ảnh hưởng nghiêm trọng** | Request **được chuyển sang 2 instance còn lại**, nên hệ thống **vẫn hoạt động** |
| **Database** | 🟠 **Ảnh hưởng nghiêm trọng**: đóng vai trò **single point of failure** | Mọi request **cần đọc hoặc ghi DB** đều **không phục vụ được**. Nhưng request lấy **nội dung tĩnh** mà service phục vụ được **không cần DB**, nên **phần đó vẫn chạy**. Hệ thống **không sập hoàn toàn**, nhưng **bị ảnh hưởng nặng** |
| **Load balancer** | 🔴 **Sập hoàn toàn** | **Không request nào** được phục vụ, nên đây là **lỗi toàn bộ hệ thống** |

```
   Service #2 sập  ──► 🟢 LB chuyển request sang #1, #3       ⇒ vẫn chạy bình thường
   Database sập    ──► 🟠 Chỉ còn phục vụ nội dung tĩnh       ⇒ partial availability
   Load Balancer sập ► 🔴 Không request nào vào được          ⇒ complete unavailability
```

👉 Partial failure có thể dẫn tới:
- **Partial availability** (hệ thống sẵn sàng một phần), **hoặc**
- **Complete unavailability** (hệ thống hoàn toàn không sẵn sàng).

👉 Ảnh hưởng của partial failure **trải dài trên một dải (range of impact)**.

---

## 4. Xác suất lỗi tăng theo số lượng thành phần

- Hệ thống có **số lượng lớn thành phần và instance**, nên **xác suất có partial failure ở đâu đó** trong hệ thống **lớn hơn rất nhiều**.
- Nếu **một thành phần có thể hỏng bất cứ lúc nào** mà ta **tăng số instance** của nó, thì ta **tăng xác suất thành phần đó gặp lỗi** tương ứng.
- **Ví dụ**: mọi máy **giống nhau**, mỗi máy có **xác suất sập p**. Có **n máy** như vậy thì **xác suất có máy sập tăng khoảng n lần**.

> 📝 **Bổ sung, ngoài bài giảng:** chính xác thì xác suất **có ít nhất một máy hỏng** là `1 − (1 − p)^n`. Khi p nhỏ, giá trị này **≈ n·p**, đúng như giảng viên nói ("tăng n lần").
> Ví dụ: p = 0,1%/ngày, n = 1.000 máy thì xác suất có máy hỏng mỗi ngày ≈ **63%**. Gần như **ngày nào cũng có máy hỏng**.

👉 Trong **hệ thống phân tán nhiều thành phần**, **khả năng partial failure cao hơn rất nhiều**.

👉 Vì vậy **cực kỳ quan trọng** phải **kiến trúc sẵn các tính năng reliability và availability** vào hệ thống quy mô lớn.

---

## 5. Lộ trình tiếp theo

1. **Những loại lỗi nào** có thể xảy ra trong hệ thống.
2. Chúng **ảnh hưởng tới hệ thống thế nào**.
3. **Các nguyên tắc kiến trúc và thiết kế** giúp hệ thống **chống chịu (resilient)** tốt hơn trước các lỗi đó.

---

## 6. Tóm lại

> 💡 **Ý chính:**
> - Hệ thống quy mô lớn là **phân tán**, có **nhiều thành phần và instance**.
> - Lỗi ở đây có tính chất **độc lập (independent)** và **cục bộ (partial)**.
> - **Ảnh hưởng trải dài**: từ **không đáng kể** (một instance trong nhóm nhân bản) tới **nghiêm trọng** (DB là single point of failure) tới **sập toàn bộ** (load balancer duy nhất).
> - **Càng nhiều thành phần thì xác suất partial failure càng cao** (≈ n lần). 👉 **Phải thiết kế sẵn reliability và availability.**

---

### Ghi chú sửa lỗi transcript
- "let's say this **load balance of** failure" → "let's say this **load balancer** failure".
- "there is another **single kind** of failure" → ý là "another **kind of single point of** failure".
