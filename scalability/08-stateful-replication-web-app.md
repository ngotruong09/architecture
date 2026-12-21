# Stateful Replication ở tầng Web Application

Bài này nói về cách **stateful replication** được triển khai ở **tầng web application**, cùng với **ưu điểm** và **các giới hạn nghiêm trọng** của nó.

---

## 1. Khi nào dùng stateful replication ở web app?

Khi cần **độ trễ phản hồi của web application rất thấp (very low latency)**.

### Ví dụ: người dùng xem user profile

Luồng xử lý thông thường:

```
 User ──► Web App ──► Service ──► Database
 User ◄── Web App ◄── Service ◄── Database   (trả về user profile)
```

1. Request đi qua **web application**.
2. Web app gửi request đến **service layer**.
3. Service lấy user profile từ **database**.
4. User profile được trả về **web app**.
5. Web app trả user profile cho **người dùng**.

👉 Có **nhiều hop (bước nhảy mạng)**: web app phải lấy dữ liệu từ service, và service phải lấy dữ liệu từ database.

### Ý tưởng: lưu dữ liệu ngay trong bộ nhớ web app

- **Giảm số hop** bằng cách **lưu user profile trong bộ nhớ (memory) của web application instance**.
- **Lần đầu tiên**: bộ nhớ web app chưa có dữ liệu, nên phải **đi hết đường xuống database** để lấy user profile.
- **Trước khi trả response**: ta **lưu user profile của user đó vào bộ nhớ của chính web app instance** đã xử lý request.
- **Ví dụ**: request được xử lý ở **Node 1**, user profile được lưu vào một **session có ID = 101**. ID có thể là bất kỳ giá trị nào, ở đây lấy 101.
- **Lần sau** cùng user đó xem profile thì **không cần xuống database nữa**, vì **Node 1 tự phục vụ được**.

---

## 2. Thách thức và giải pháp: Sticky Session

### Thách thức

- Request có thể đi **đến bất kỳ web app node nào**.
- Làm sao hệ thống biết **Node 1 đang giữ user profile của user này**?

### Giải pháp: Sticky Session

1. **Lần đầu** web app instance trả user profile cho user, nó **tạo một session**:
   - Session **lưu dữ liệu user profile**.
   - Session **sống rất lâu, cho đến khi hết hạn (time out)**.
   - Session được định danh bằng một **ID**, ở đây là **101**.
2. Khi trả response về client, client **được cấp một cookie** chứa hai thông tin:
   - **Session ID = 101**
   - **Cần kết nối tới Node 1**
3. **Lần sau** client gửi request, **load balancer đọc cookie** và biết rằng **session 101 nằm trên Node 1**, nên **route request tới Node 1**.

```
                         cookie: {session=101, node=1}
  Client ──────────────────────────────► Load Balancer
                                              │ đọc cookie → route tới Node 1
                                              ▼
                     ┌──────────────┐  ┌──────────┐  ┌──────────┐
                     │   Node 1     │  │  Node 2  │  │  Node 3  │
                     │ session 101  │  │          │  │          │
                     │ (user prof.) │  │          │  │          │
                     └──────────────┘  └──────────┘  └──────────┘
```

👉 **Mọi request tiếp theo** từ client đó **luôn được route tới cùng node** đang giữ dữ liệu trong bộ nhớ.

### Lợi ích

- Sau lần gọi đầu, **các lần gọi tiếp theo có latency cực thấp**, vì chúng được **phục vụ thẳng từ bộ nhớ web app**.
- **Loại bỏ hoàn toàn** các lời gọi xuống **service** và **database**.

---

## 3. Giới hạn nghiêm trọng của cách tiếp cận này

Có **hai giới hạn lớn**:
1. **Scalability**
2. **Reliability** (độ tin cậy)

### a. Giới hạn về Scalability

- Dữ liệu session **sống lâu hơn phạm vi request (long-lived data)**, nên **chiếm bộ nhớ**.
- **Mỗi session đều chiếm bộ nhớ.**

**Ví dụ tính toán:**

| Thông số | Giá trị |
|---|---|
| Bộ nhớ mỗi session | **1 MB** |
| Tổng bộ nhớ của máy | **500 MB** |
| ⇒ Số kết nối tối đa (bị giới hạn bởi bộ nhớ) | **500** |
| Số kết nối máy xử lý được theo CPU và số thread | **2.000** |

- Theo CPU và thread, máy **thực ra phục vụ được 2.000 client đồng thời**.
- Nhưng vì lưu dữ liệu trong session, nó **chỉ phục vụ được 500**.
- Để phục vụ **2.000 khách hàng đồng thời**, việc mà **một máy lẽ ra làm được**, giờ phải dùng **4 máy**.

👉 Cách này **cần triển khai nhiều máy hơn nhiều** so với kiến trúc **hoàn toàn stateless** (không lưu session data):
- **Số máy tăng theo số user** muốn hỗ trợ.
- **Chi phí vận hành (operational cost) tăng**, vì phải chạy những máy mà kiến trúc khác không cần.
- Đây là **giới hạn nghiêm trọng về scalability**.

### b. Giới hạn về Reliability

**Tình huống:** user đã nhận response từ Node 1, cookie ghi **Session 101 trên Node 1**. Rồi **Node 1 bị sập**.

- Load balancer biết request phải route tới Node 1, nhưng **Node 1 không còn sống**.
- Chỉ còn **Node 2** và **Node 3**, và **cả hai đều không có user profile**.
- Load balancer **không có lựa chọn nào khác**, nên route request tới **một node bất kỳ**, ví dụ Node 3.
- Node 3 **không có dữ liệu**, nên phải **đi hết đường xuống database**, tức là **chịu full latency**.

**Hậu quả 1: latency tăng tạm thời**
- **Tất cả user có session trên Node 1** đều **bị ảnh hưởng** và gặp **latency cao**.
- Hệ thống **vẫn hoạt động được**, chỉ bị **latency cao tạm thời** cho đến khi **cache được làm mới (refresh) ở Node 2 và Node 3**.

**Hậu quả 2: mất dữ liệu (nghiêm trọng hơn)**
- Nếu user **đã sửa user profile**, và thay đổi đó **chỉ nằm trong session data, chưa được đẩy (propagate) xuống database**,
- thì khi Node 1 sập, **toàn bộ thay đổi đó bị mất**.
- Các request mới **không chỉ bị latency cao**, mà còn **không thấy được dữ liệu mình đã sửa trước đó**. Chúng sẽ thấy **dữ liệu cũ (stale data)**.

### Cách khắc phục: Session Clustering, và cái giá của nó

- Một số **application server** như **WebLogic** hay **WebSphere** cung cấp tính năng **clustering session**:
  - Dữ liệu trong session **được nhân bản (cluster) sang các máy khác**.
  - Nếu **Node 1 sập**, user được **chuyển sang Node 2**, nơi **có bản sao session data**.
  - Mỗi khi session data thay đổi, **logic clustering của application server** đảm bảo **thay đổi được đẩy sang bản sao (replica)**.
- **Nhược điểm**: mọi thứ trở nên **rất phức tạp**:
  - Không chỉ **khâu thiết lập (setup)**,
  - mà cả **việc thực thi request** cũng phức tạp,
  - nên trở thành **một mớ rất khó xử lý (very messy affair)**.

---

## 4. Kết luận: nên chọn stateful hay stateless?

| Tiêu chí | Stateful (sticky session) | Stateless |
|---|---|---|
| **Latency** | ✅ **Cực thấp** sau lần gọi đầu | Cao hơn, vì phải gọi service và DB |
| **Scalability** | ❌ Bị giới hạn bởi bộ nhớ, cần nhiều máy hơn, tốn chi phí | ✅ Tốt |
| **Reliability** | ❌ Node sập thì latency tăng và **có thể mất dữ liệu** | ✅ Tốt |
| **Độ phức tạp** | ❌ Session clustering rất phức tạp | ✅ Đơn giản |

- **Nói chung, stateful không phải cách được ưu tiên.**
- **Cách được ưu tiên** là **stateless replication ở mọi nơi có thể**, vì nó **tránh được mọi nhược điểm** về scalability và reliability.
- Stateful chỉ hữu ích khi:
  - **giới hạn về scalability và reliability không nghiêm trọng** với ứng dụng đó, **và**
  - **yêu cầu khắt khe nhất là latency**.

> 💡 **Ý chính:** Stateful web app (lưu dữ liệu trong session và dùng **sticky session** qua cookie) cho **latency cực thấp**, nhưng **khó scale** (session chiếm bộ nhớ) và **kém tin cậy** (node sập thì mất session và có thể mất dữ liệu). Session clustering khắc phục được nhưng **rất phức tạp**. 👉 **Ưu tiên stateless**, chỉ dùng stateful khi latency là yêu cầu tối quan trọng.

Bài tiếp theo: **kiến trúc stateless cho web application**.

---

### Ghi chú sửa lỗi transcript
- "session **who's** identity" → "session **whose** identity".
- "data … which **lifts more that the request could**" → "data which **lives longer than the request scope**".
- "here it's **Nod** 1" → "**Node** 1".
