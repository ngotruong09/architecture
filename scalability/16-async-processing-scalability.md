# Asynchronous Processing giúp tăng Scalability như thế nào?

---

## 1. Vấn đề: tải ở service dồn thẳng xuống database

**Tạm bỏ qua** message queue và order processing server. Khi đó:

- **Mọi order request** đến **Order service** được **xử lý ngay** và **ghi vào order database**.
- 👉 **Tải đến Order service bao nhiêu thì tải lên database bấy nhiêu.**

**Ví dụ:**
- Order service nhận **50.000 request/giây**.
- Thì order database **cũng phải xử lý 50.000 request/giây**.
- 👉 **Database phải scale ngang bằng Order service.**

### Database còn đang gánh nhiều thứ khác

- Đây **không chỉ là order database**. Nó là **database duy nhất của hệ thống**.
- Nó chứa **order**, **catalog** và **các dữ liệu khác**.
- 👉 **Tải lên database này rất cao.**

> **Tổng tải đến các service đổ thẳng xuống database.** Đó chính là điều cần thay đổi, và cách thay đổi là **asynchronous processing**.

---

## 2. Ý tưởng cốt lõi: tải không cố định theo thời gian

Asynchronous processing **tận dụng thực tế** rằng:

- **Tải hệ thống không cố định** trong ngày hay trong tuần. Nó **thay đổi liên tục**.
- Có **giờ cao điểm (peak periods)**, khi request rate **cực cao**.
- Có **giờ thấp điểm (lull/down periods)**, khi request rate **không cao lắm**.

👉 Nếu **hoãn (defer) việc xử lý** các request đến trong **giờ cao điểm**:
- **Lưu tạm chúng ở đâu đó**, và
- **Xử lý sau** khi **tải hệ thống thấp hơn**,

thì ta **không phải từ chối (reject)** những request **vượt quá năng lực xử lý**.

---

## 3. Ví dụ bằng con số

### Không có message queue

- Database xử lý được **tối đa 10.000 request/giây**.
  - Trên mức này là **vùng đỏ**: DB **không xử lý được**.
  - Dưới mức này: DB **xử lý được**.
- Có **1 giờ** request đến với tốc độ **20.000 request/giây**, tức **vượt 10.000 request/giây** so với năng lực DB.
- 👉 **10.000 request/giây dư ra phải bị từ chối.**
- 👉 Hệ thống **không scale được** lên mức 20.000 request/giây.

```
  req/s
  20k ┤      ████████            ← 10k req/s dư ra BỊ TỪ CHỐI
      │      ████████
  10k ┼──────████████──────────  ← năng lực tối đa của DB
      │  ▄▄▄▄████████▄▄▄▄
      │▄▄████████████████▄▄▄▄
      └──────────────────────────► thời gian
           peak (1 giờ)
```

### Có message queue và order processing server

**Phía nhận request:**
- Request đến **không cần xử lý ngay**, chỉ cần **validate và lưu vào queue**.
- Có thể nhận tới **50.000, thậm chí 100.000 request/giây**, tùy giới hạn của messaging queue.
- **Message queue scale cao hơn database rất nhiều** với loại tải **enqueue/dequeue** (đưa vào và lấy ra khỏi hàng đợi):
  - Queue **được thiết kế cho loại tải này**.
  - Queue **không làm nhiều xử lý** như RDBMS.
  - Nên queue **rất nhanh** ở hai thao tác đó.

**Phía database:**
- DB **tiếp tục xử lý ở tốc độ tối đa của nó**, tức **10.000 request/giây**.
- Request đến 20.000/giây còn DB xử lý 10.000/giây, nên **tồn đọng (backlog)** **tích lũy trong message queue**.
- Khi **tổng request rate giảm xuống dưới 10.000**, DB và order processing server **đuổi kịp (catch up)** phần backlog.

```
  req/s
  20k ┤      ┌──────┐            ← request vào queue (không bị từ chối)
      │      │      │
  10k ┼──────┼══════┼═══════╗    ← DB luôn xử lý ≤ 10k req/s
      │  ▄▄▄▄│      │▄▄▄▄   ║       (backlog được xử lý dần
      │▄▄████│      │████▄▄▄║        trong giờ thấp điểm)
      └──────────────────────────► thời gian
          backlog TÍCH LŨY   backlog GIẢM DẦN
          (giờ cao điểm)     (giờ thấp điểm)
```

> 💡 **Backlog tích lũy trong giờ cao điểm** và **được xử lý hết trong giờ thấp điểm**.

---

## 4. So sánh với cách tăng capacity của database

### Nếu không dùng async (mua DB mạnh hơn)

- Peak có thể lên **50.000 request/giây**, nên phải **mua DB xử lý được 50.000 request/giây**.
- Nhưng **có ngày tải lên tới 60.000 request/giây**, và **vẫn không đủ**.
  - 👉 **Không phải giải pháp scalable.**
- **Kể cả** mua được DB chịu **60.000 request/giây**:
  - **Peak không kéo dài lâu**, ví dụ **chỉ 1 giờ mỗi ngày**.
  - **23 giờ còn lại** DB **gần như không được dùng đến (underutilized)**, nên **lãng phí**.

### Dùng async processing (message queue)

- **Phân tán tải đỉnh (peak load) ra theo thời gian.**
- **Dùng được DB năng lực thấp hơn.**
- **Xử lý được mọi request một cách tin cậy.**
- **Không phải từ chối request** nào khi chúng vượt năng lực DB.

| | Tăng capacity DB | **Async processing (message queue)** |
|---|---|---|
| Cách làm | Mua DB chịu được **tải đỉnh** | Đưa request vào **queue**, DB xử lý **theo sức** |
| Khi tải vượt dự kiến | ❌ Vẫn phải từ chối request | ✅ Chỉ làm **backlog dài hơn** |
| Hiệu quả sử dụng | ❌ **23/24 giờ** gần như không dùng đến | ✅ DB **luôn chạy gần công suất**, ít lãng phí |
| Chi phí | ❌ Đắt | ✅ Rẻ hơn |
| Đánh đổi | Xử lý ngay lập tức | ⚠️ Kết quả có **độ trễ**; user nhận **ACK** trước, **kết quả cuối** sau |

---

## 5. Tóm lại

> 💡 **Ý chính:**
> - Không có async thì **tải ở service bằng tải ở database**, nên DB phải scale theo **tải đỉnh**. Cách này đắt và lãng phí.
> - **Async processing** tận dụng việc **tải dao động theo thời gian**. **Message queue** hấp thụ tải đỉnh (enqueue rất nhanh), còn DB **xử lý đều ở mức tối đa của nó**. **Backlog** tích lũy lúc cao điểm và được xử lý hết lúc thấp điểm.
> - Kết quả là database **được "scale" để chịu tải cao hơn** mà **không phải scale up database**, nhờ **làm phẳng tải đỉnh (peak load leveling)**.
>
> 📝 Mẫu này thường được gọi là **Queue-Based Load Leveling**.

---

### Ghi chú sửa lỗi transcript
- "they are being **returned** to our order database" → "they are being **written** to our order database".
- "it'll continue to process **else** at 10,000 requests per second" → "continue to process **at** 10,000 requests per second".
