# Reverse Proxy trong hệ thống scale ngang

---

## 1. Vấn đề: client phải biết địa chỉ của nhiều instance

Trong hệ thống **scale theo chiều ngang**, một ứng dụng có **nhiều instance** (bản chạy), và **instance nào cũng có thể xử lý request** của client. Vì vậy, về lý thuyết client có thể gửi request tới **bất kỳ instance nào**.

Nhưng điều đó **chỉ làm được nếu client nhớ địa chỉ IP của tất cả các máy**:

- Nếu chỉ có **1 instance**, client nhớ **1 địa chỉ IP** là đủ. Việc này đơn giản.
- Nếu có **nhiều instance**, bắt client nhớ hết các IP là **không thực tế**, vì:
  - Ta sẽ muốn **scale ứng dụng**, tức là thêm hoặc bớt instance.
  - Nên **số lượng IP mà client phải nhớ là một thuộc tính động (dynamic)**. Nó **tăng hoặc giảm liên tục** và **có thể thay đổi bất cứ lúc nào**.

![Client không biết gọi instance nào](images/03-01-client-without-proxy.png)

<sub>Nguồn Mermaid: [images/03-01-client-without-proxy.mmd](images/03-01-client-without-proxy.mmd)</sub>

---

## 2. Giải pháp: Reverse Proxy

Ta đặt thêm **một thành phần mới ở giữa** client và các instance, gọi là **reverse proxy**.

![Client gọi qua Reverse Proxy](images/03-02-reverse-proxy.png)

<sub>Nguồn Mermaid: [images/03-02-reverse-proxy.mmd](images/03-02-reverse-proxy.mmd)</sub>

### Proxy vs Reverse Proxy

| | **Proxy** (forward proxy) | **Reverse Proxy** |
|---|---|---|
| **Vị trí** | Nằm **gần phía client** | Nằm **gần phía server** |
| **Vai trò** | Đại diện cho client đi ra ngoài | Đại diện cho các server nhận request từ ngoài vào |

- **Mọi request đến server đều đi qua reverse proxy.**
- Vì mọi request đều qua đây, reverse proxy **cũng có thể đóng vai trò load balancer** (cân bằng tải). Phần này sẽ bàn kỹ sau.

### Vấn đề đã được giải quyết

- Client **không cần nhớ nhiều IP** của các instance nữa.
- Client **chỉ cần nhớ IP của reverse proxy**.

---

## 3. Client nội bộ vs Client bên ngoài

### a. Client nội bộ (internal client)

- Ví dụ: **một ứng dụng server khác** đóng vai trò client và gọi vào ứng dụng của ta.
- Client này **nhớ trực tiếp IP của reverse proxy**.

### b. Client bên ngoài (external client)

- Ví dụ: **trình duyệt** truy cập vào **web application** của ta.
- Client này **không phải nhớ IP**. Nó chỉ nhớ **tên DNS (DNS name)**, ví dụ `www.example.com`.
- **DNS** sẽ **phân giải (resolve)** tên đó thành **IP của reverse proxy**.

![Browser phân giải DNS rồi gọi Reverse Proxy](images/03-03-dns-to-reverse-proxy.png)

<sub>Nguồn Mermaid: [images/03-03-dns-to-reverse-proxy.mmd](images/03-03-dns-to-reverse-proxy.mmd)</sub>

> Với client bên ngoài, **địa chỉ IP cuối cùng nằm trong DNS**. DNS sẽ được bàn kỹ hơn ở phần sau.

---

## 4. Tại sao không dùng DNS thay cho reverse proxy?

- **DNS có thể map một tên DNS tới nhiều IP**, nên nghe có vẻ cũng giải quyết được vấn đề nhiều instance.
- **Nhưng ta không dùng DNS làm reverse proxy**, vì:
  - **DNS cache** (ở trình duyệt, hệ điều hành, các DNS resolver trung gian) **có thể bị cũ (stale) trong thời gian dài**.
  - Trong khi **các instance thay đổi liên tục (dynamic)**, vì thêm hoặc bớt khi scale.
  - Kết quả là client có thể vẫn dùng IP cũ của một instance **đã bị gỡ bỏ**.
- 👉 Vấn đề "nhiều instance nhưng client chỉ cần nhớ **một IP hoặc một tên**" **chỉ được giải quyết bằng reverse proxy**.

---

## 5. Quy ước cần nhớ cho phần sau

> 💡 Trong các phần thảo luận sau, **nếu thấy một client truy cập nhiều instance của ứng dụng**, thì **ngầm hiểu là có một reverse proxy nằm ở giữa**.

---

### Ghi chú sửa lỗi transcript
- "that's called **less** reverse proxy" → "that's called **reverse proxy**".
- "DNS **cash** can … remain **still**" → "DNS **cache** can remain **stale**", nghĩa là cache DNS bị cũ.
