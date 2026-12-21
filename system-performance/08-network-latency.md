# Network Latency (Độ trễ mạng): nguồn gốc của độ trễ

Phần **Serial request latency** bắt đầu với **Network latency**.

---

## 2 loại mạng trong hệ thống mẫu

Hệ thống mẫu (xem [01-example-system.md](01-example-system.md)) có **2 loại mạng**:

```
              INTERNET                         INTRANET
Browser ◀═══════════════▶ Web App ◀────────▶ Service ◀────────▶ Database
         (xa, nhiều hop,            (gần, nội bộ, nhanh, ổn định hơn)
          chậm, kém ổn định)
```

| Tiêu chí | **Internet** (Browser ↔ Web App) | **Intranet** (giao tiếp nội bộ) |
|---------|-------------------------------|-------------------------------|
| Khoảng cách | **Xa** | Gần |
| Số mạng đi qua | **Nhiều hop**, qua nhiều mạng khác nhau, có mạng **không nhanh** hoặc **không ổn định** | Ít |
| Latency | **Cao** | Thấp, **nhanh hơn nhiều** |
| Độ tin cậy | **Không hoàn toàn ổn định** | **Khá ổn định**, nhưng **không phải 100%** (chỉ ổn định hơn so với internet) |

👉 Vì vậy, **những điều cần cân nhắc về mạng** cho kết nối **Browser ↔ Web App** sẽ **khác hẳn** so với kết nối **intranet**.

---

## Các nguồn gây Network Latency

### 1. Data Transfer Latency (độ trễ truyền dữ liệu)

- Mạng nào cũng được **nối bằng dây (wire)**, và dữ liệu **đi vật lý trên dây** đó.
- Dữ liệu đi **từ điểm A đến điểm B** luôn mất **một khoảng thời gian**, gọi là **data transfer latency**.
- Độ trễ này **khác nhau rất nhiều** giữa **internet** và **intranet**.

### 2. Connection Creation (tạo kết nối)

#### Chỉ xét TCP, không xét UDP

| Giao thức | Đặc điểm | Có bàn trong khóa học? |
|----------|---------|:----------------------:|
| **TCP** | **Đáng tin cậy**: network stack lo việc đảm bảo dữ liệu tới nơi | ✅ Có |
| **UDP** | **Nhanh hơn TCP rất nhiều**, nhưng **không đáng tin cậy**. **Ứng dụng phải tự lo độ tin cậy**, network stack không lo việc này | ❌ Không |

👉 Trong khóa học, mỗi khi nói **"connection"** thì **chỉ hiểu là TCP connection**.

> 📌 Kể cả khi client dùng **HTTP** để giao tiếp với server, thì **HTTP vẫn chạy trên TCP**. Vì vậy **mọi điều áp dụng cho TCP cũng áp dụng cho HTTP**.

Muốn giao tiếp với server, **việc đầu tiên client phải làm là tạo connection**.

---

## Chi phí tạo TCP Connection

Giả sử **mỗi chiều mất 50 ms**, tức **1 round trip = 100 ms**:

```
Client                                     Server
  │                                          │
  │ ──── SYN (yêu cầu tạo kết nối) ───────▶  │  50 ms
  │                                          │  (server tạo connection)
  │ ◀─── SYN-ACK (xác nhận) ───────────────  │  50 ms
  │                                          │      ═══▶ 1 round trip = 100 ms (OVERHEAD)
  │ ──── ACK + Data (gửi kèm dữ liệu) ────▶  │  50 ms
  │ ◀─── Response ─────────────────────────  │  50 ms
  │                                          │      ═══▶ 1 round trip = 100 ms (công việc thật)
```

**Giải thích:**
1. Client **gửi gói TCP** yêu cầu tạo kết nối đến server (**50 ms**).
2. Server nhận được, **tạo connection** rồi **gửi lại xác nhận (acknowledgement)** (**50 ms**).
3. Như vậy, từ lúc client gửi yêu cầu đến lúc nhận được xác nhận mất **50 + 50 = 100 ms**, tức **1 round trip đầy đủ**.
4. Client còn gửi **thêm một xác nhận nữa** cho server, nhưng **có thể gửi kèm dữ liệu** luôn, nên bước này **không tính là overhead**.

➡️ **Overhead của việc tạo TCP connection = 1 round trip.**

### Tính toán overhead

| Thành phần | Thời gian |
|-----------|----------|
| Tạo connection | 100 ms |
| Gửi data + nhận response | 100 ms |
| **Tổng** | **200 ms** |

🔴 **Overhead = 100%**: thời gian tạo connection **bằng đúng thời gian làm việc thật**.

---

## Chi phí tạo SSL/TLS Connection

### Khi nào dùng SSL/TLS?

- Client giao tiếp với server **qua internet** thì thường đi **qua lớp TLS / SSL** (Secure Socket Layer).
- Ví dụ: **ứng dụng ngân hàng** thì giao tiếp internet **luôn qua SSL**.
- 👉 Với những giao tiếp như vậy, **phải tạo SSL connection trước**.

### Vì sao tốn kém hơn?

**SSL chạy trên TCP**, nên **overhead lớn hơn nhiều**:

```
Client                                     Server
  │ ════ TCP Handshake ══════════════════▶   │  1 round trip  (100 ms)
  │ ════ TLS: trao đổi key ══════════════▶   │  1 round trip  (100 ms)
  │ ════ TLS: trao đổi tham số mã hóa ═══▶   │  1 round trip  (100 ms)
  │                                          │      ═══▶ Overhead = 3 round trip = 300 ms
  │ ──── Request ────────────────────────▶   │
  │ ◀─── Response ───────────────────────    │  1 round trip  (100 ms)  ← công việc thật
```

1. **Tạo TCP connection**: **1 round trip**
2. **Tạo TLS/SSL connection**: thêm **2 round trip**, gồm:
   - **Trao đổi key** (key exchange)
   - **Trao đổi các tham số mã hóa** (encryption parameters)

➡️ **Overhead của việc tạo SSL connection = 3 round trip.**

### Tính toán overhead

| Thành phần | Thời gian |
|-----------|----------|
| Tạo SSL connection (3 round trip) | 300 ms |
| Gửi request + nhận response | 100 ms |
| **Tổng** | **400 ms** |

🔴 **Overhead = 300%**: thời gian tạo connection **gấp 3 lần** thời gian làm việc thật.

⚠️ Nếu phải **gọi nhiều lần** mà lần nào cũng tạo connection mới thì **cực kỳ tốn kém**.

---

## So sánh overhead

| Loại kết nối | Số round trip để tạo | Thời gian tạo (RTT = 100 ms) | Overhead so với 1 request |
|-------------|:-------------------:|:---------------------------:|:------------------------:|
| **TCP** | 1 | 100 ms | **100%** |
| **SSL/TLS** | 3 (1 TCP + 2 TLS) | 300 ms | **300%** |

---

## Tóm tắt

```
Network Latency
│
├── 2 loại mạng
│     ├── Internet  (Browser ↔ Web App): xa, nhiều hop, chậm, kém ổn định
│     └── Intranet  (nội bộ): nhanh, ổn định hơn (không phải 100%)
│
└── Nguồn gây latency
      ├── 1. Data transfer latency: dữ liệu đi vật lý trên dây từ A → B
      └── 2. Connection creation (chỉ xét TCP; HTTP chạy trên TCP)
            ├── TCP:     1 round trip  → overhead ~100%
            └── SSL/TLS: 3 round trip  → overhead ~300%  (rất tốn kém!)
```

> 💡 **Ý chính:** Network latency có **2 nguồn chính**: **truyền dữ liệu trên dây** (internet chậm hơn intranet rất nhiều) và **tạo kết nối**. Tạo **TCP connection mất 1 round trip** (overhead ~100%), còn tạo **SSL/TLS connection mất 3 round trip** (overhead ~300%). Vì vậy **tạo kết nối, nhất là SSL, là việc rất tốn kém**, đặc biệt khi phải gọi nhiều lần. Bài tiếp theo sẽ bàn **các chiến lược giảm overhead mạng**.
