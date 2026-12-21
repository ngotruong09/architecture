# Hardware Load Balancer vs Software Load Balancer

Có **hai loại load balancer**:
1. **Hardware-based load balancer** (LB phần cứng)
2. **Software-based load balancer** (LB phần mềm)

---

## 1. Hardware Load Balancer

- Đúng như tên gọi, đây là **một thiết bị vật lý**.
- **Ví dụ phổ biến**: **F5** load balancer.
- **Chịu được lượng tải cực lớn (immense amount of load).**
- **Cân bằng tải được ở cả Layer 4 (L4) và Layer 7 (L7).**

## 2. Software Load Balancer

- **Ví dụ**: **NGINX**.
- Theo giảng viên, LB phần mềm **chỉ cân bằng tải ở L7** (tầng ứng dụng).

> 📝 **Bổ sung, ngoài bài giảng:** thực tế các LB phần mềm hiện đại như **NGINX** (stream module), **HAProxy** (mode tcp) hay **Envoy** **cũng hỗ trợ cân bằng tải L4** (TCP/UDP). Nhận định "software LB chỉ làm L7" nên hiểu là **điểm mạnh truyền thống** của từng loại, không phải giới hạn tuyệt đối.

---

## 3. L4 vs L7 là gì?

| Tầng | Tên | Giao thức | Đơn vị dữ liệu |
|---|---|---|---|
| **L4** | **Transport layer** (tầng giao vận) | **TCP**, **UDP**, **SCTP** | **Packet / connection**. **Không có khái niệm "request"** |
| **L7** | **Application layer** (tầng ứng dụng) | **HTTP**, **HTTPS**, **SMTP**, **FTP**… | **Request** (ví dụ HTTP request) |

- Muốn **cân bằng tải UDP**, tức là ở L4, thì **hardware LB là lựa chọn** (theo bài giảng).
- **Hardware LB làm được cả L4 lẫn L7, và làm tốt hơn.**

---

## 4. So sánh thông số: F5 (hardware) vs NGINX (software)

| Thông số | **F5** (hardware, mạnh nhất) | **NGINX** (software) | Nhận xét |
|---|---|---|---|
| **Số kết nối đồng thời (connections)** | **~300 triệu** | **~225K** (≈ 0,22 triệu) | F5 vượt xa |
| **Throughput** | **Hàng trăm Gbps** (~320/160 Gbps) | **50–70 Gbps** | F5 cao hơn nhiều |
| **Request/giây** (chỉ áp dụng ở **L7**, ví dụ HTTP) | **~10 triệu** | **~3 triệu** | **Khá tương đương**, vì cùng so **L7 với L7** |

### Lưu ý khi đọc số liệu

- **Request/giây chỉ có nghĩa ở L7**, ví dụ HTTP. Ở **L4** (TCP) chỉ có **packet**, **không có request**.
- **225K kết nối đồng thời** của NGINX **ít hơn rất nhiều** so với 300 triệu của F5, nhưng **cũng không phải con số nhỏ**.
  - 👉 Với **rất nhiều use case**, như vậy **hoàn toàn đủ**.
  - 👉 **Cần xem xét use case** trước khi chọn load balancer.
- Về **request/giây**, hai loại **khá tương đương** (10 triệu so với 3 triệu), vì lúc này ta **so L7 với L7**.

---

## 5. Tại sao vẫn dùng Software Load Balancer?

❓ Nếu hardware LB **làm được mọi thứ** software LB làm, **và làm tốt hơn**, thì sao còn dùng software LB?

### Câu trả lời: chi phí

| | **Hardware LB** | **Software LB** |
|---|---|---|
| **Chi phí** | ❌ **Cực kỳ đắt** | ✅ **Miễn phí** về phần mềm, có thể tốn **phí subscription cho support/bảo trì** (ví dụ NGINX Plus) |
| **Hiệu năng** | ✅ Rất cao | ✅ **Khá ấn tượng** về throughput, connections, requests/s |

### Chiến lược chọn

- Nếu **use case** và **lượng tải** **chỉ cần software LB**, thì **dùng software LB**.
- **Khi cần**, có thể **nâng cấp lên hardware LB**.

---

## 6. Tóm lại

| Tiêu chí | **Hardware LB** (F5) | **Software LB** (NGINX) |
|---|---|---|
| **Dạng** | Thiết bị vật lý | Phần mềm |
| **Tầng hỗ trợ** | **L4 + L7** | **L7** (theo bài giảng; thực tế thường có cả L4) |
| **Connections đồng thời** | ~300 triệu | ~225K |
| **Throughput** | Hàng trăm Gbps | 50–70 Gbps |
| **Requests/s (L7)** | ~10 triệu | ~3 triệu (tương đương) |
| **Chi phí** | **Rất đắt** | **Miễn phí** (có thể tốn phí support) |
| **Dùng khi** | Tải **cực lớn**, cần **L4** hiệu năng cao | **Đa số use case**, bắt đầu với cái này |

> 💡 **Ý chính:** Hardware LB (F5) **mạnh hơn nhiều** (cả L4 và L7, hàng trăm triệu kết nối) nhưng **cực kỳ đắt**. Software LB (NGINX) **miễn phí**, số liệu **rất ấn tượng** và **đủ cho phần lớn use case**. 👉 **Bắt đầu với software LB**, và **chỉ nâng cấp lên hardware LB khi tải thực sự đòi hỏi**.

---

### Ghi chú sửa lỗi transcript
- "L7 layer is your **STTPs, STTPs**, SMTP, FTP" → "**HTTP, HTTPS**, SMTP, FTP".
- "L7 **app player**" → "L7 **app layer**".
- "throughput of **322, 160 GPPS**" → nghe không rõ, nhiều khả năng là **~320 Gbps (L4) / 160 Gbps (L7)**, tức "hàng trăm Gbps".
- "F5 load **balance are their** most powerful" → "F5 load **balancers are the** most powerful".
- "software based load **balances**" → "load **balancers**".
- "now we are not hardware load balancer, we are comparing L7 to L7" → ý là "giờ ta **không so L4 của hardware**, mà **so L7 với L7**".
