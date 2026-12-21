# Các loại Partial Failure và chiến lược đối phó

Bài trước: **partial failure có thể xảy ra ở bất kỳ đâu** trong hệ thống và **ảnh hưởng bất kỳ thành phần nào**.

Bài này điểm qua **những thành phần nào có thể bị ảnh hưởng**, để hình dung **cần lo những gì** về partial failure trong hệ thống phân tán.

---

## 1. Các loại lỗi

| # | Loại lỗi | Ví dụ |
|---|---|---|
| 1 | **Network failure** (lỗi mạng) | **LAN** hỏng, **kết nối Internet (WAN)** hỏng, **load balancer** hỏng |
| 2 | **Machine failure** (lỗi máy) | **CPU**, **disk** hay **memory** hỏng trên máy chạy ứng dụng |
| 3 | **Software failure** (lỗi phần mềm) | **Bug** trong phần mềm dẫn tới hệ thống hỏng |
| 4 | **Data center failure** | **Thiên tai** (động đất, lũ lụt), **mất điện**, hoặc partial failure ở máy hay mạng **kéo sập cả data center** |
| 5 | **Operational failure** (lỗi vận hành) | **Deploy thay đổi có lỗi** hoặc **cấu hình sai (faulty configuration)** |
| 6 | **Load-induced failure** (lỗi do tải) | **Tải vượt quá năng lực (capacity)** của hệ thống |
| 7 | **External dependency failure** | **Service bên ngoài** mà hệ thống phụ thuộc bị hỏng |

### Chi tiết

#### Machine failure
- Load balancer, LAN, WAN **cũng dùng máy**, nhưng "machine failure" ở đây chủ yếu nói về **máy chạy ứng dụng**.
- **CPU, disk, memory** có thể **hỏng độc lập**. **Bất kỳ thành phần nào hỏng** cũng dẫn tới **máy hỏng**.
- Machine failure có thể gây:
  - **Partial failure** của hệ thống, **hoặc**
  - **Hỏng toàn bộ** hệ thống **nếu không có redundancy** (dự phòng, sẽ học sau).

#### Data center failure
- **Toàn bộ data center** có thể hỏng do:
  - **Thiên tai**: động đất, lũ lụt…
  - **Mất điện**, có thể do lũ, động đất, hay bất kỳ nguyên nhân nào.
  - **Partial failure** ở một máy hay mạng nào đó **kéo sập cả data center**.

#### Operational failure
- **Deploy một thay đổi** có **lỗi**, hoặc có **cấu hình sai**, dẫn tới hệ thống hỏng một phần hoặc toàn bộ.

#### External dependency failure
- Hệ thống **phụ thuộc vào service bên ngoài**, và service đó hỏng thì hệ thống **hỏng một phần hoặc toàn bộ**, **tùy cách ta dùng service đó**.

---

## 2. Hai cách tiếp cận với partial failure

### Cách 1: Ngăn chặn hoàn toàn (Prevention), không khả thi

- **Ý tưởng**: dùng **phần cứng không bao giờ hỏng**, **bất kể chi phí**.
- **Thực tế**:
  - **Không tồn tại** phần cứng **không bao giờ hỏng**, dù sẵn sàng chi rất nhiều tiền.
  - Bỏ tiền ra chỉ **giảm được tần suất** phần cứng hay mạng hỏng.
  - 👉 **Dù chi bao nhiêu tiền, phần cứng và mạng vẫn sẽ hỏng.**
- **Phần mềm**:
  - Ta **phải thay đổi phần mềm** để **cải tiến** nó, nên **luôn có bug**.
  - **Test bao nhiêu cũng vẫn có lỗi.**
- **Thiên tai**: dù muốn hay không, **chúng vẫn xảy ra**. **Không thường xuyên**, nhưng **sớm muộn sẽ xảy ra**.
- 👉 **Không làm gì để ngăn chặn hoàn toàn** những loại lỗi này được.

### Cách 2: Khôi phục từ lỗi (Recovery), chiến lược tốt hơn

- **Xây dựng hệ thống sao cho nó khôi phục được khi có lỗi.**

> 💡 **Khôi phục từ lỗi kinh tế hơn nhiều so với cố gắng ngăn chặn hoàn toàn lỗi.**
>
> *(It is much more economical to recover from a failure instead of preventing it altogether.)*

| | **Prevention** (ngăn chặn) | **Recovery** (khôi phục) |
|---|---|---|
| Ý tưởng | Không để lỗi xảy ra | **Chấp nhận lỗi sẽ xảy ra**, và **khôi phục nhanh** |
| Khả thi? | ❌ Không: phần cứng vẫn hỏng, phần mềm vẫn có bug, thiên tai vẫn xảy ra | ✅ Có |
| Chi phí | ❌ Rất đắt mà vẫn không đạt được | ✅ **Kinh tế hơn nhiều** |

---

## 3. Chiến lược xuyên suốt module

> 🎯 **Xây dựng hệ thống có khả năng khôi phục từ lỗi**, với nhận thức rằng **lỗi có thể xảy ra bất cứ lúc nào** và **ở bất cứ đâu** trong hệ thống.

> 📝 **Bổ sung, ngoài bài giảng:** đây là tư duy **"Design for failure"**, ví dụ Netflix với **Chaos Engineering** (Chaos Monkey) chủ động gây lỗi để kiểm tra khả năng khôi phục. Đây cũng là một trong các trụ cột của AWS Well-Architected (Reliability pillar).

---

### Ghi chú sửa lỗi transcript
- "A **disc** can fail" → "A **disk** can fail".
- "One, one of the components can fail. All of them fail, and that will result into machine failure" → ý là "**bất kỳ một** (hoặc tất cả) thành phần nào hỏng **đều** dẫn tới machine failure".
