# Stateless Replication ở tầng Web Application

---

## 1. Nhắc lại giới hạn của Stateful Replication

- Về scalability, giới hạn lớn nhất của stateful replication là bị **giới hạn bởi**:
  - **lượng session data** lưu trong mỗi instance, và
  - **lượng bộ nhớ** có trên mỗi instance.
- 👉 Điều này **giới hạn số kết nối đồng thời** mà mỗi instance xử lý được.

---

## 2. Bỏ stateful: không lưu dữ liệu ở tầng web nữa

- **Loại bỏ giới hạn** bằng cách **bỏ kiến trúc stateful**: **không lưu bất kỳ dữ liệu nào ở tầng web**.
- Với **mọi request**, dù là request thứ 2, thứ 3 hay thứ n, ta **luôn đi hết đường xuống database**, lấy dữ liệu rồi trả cho người dùng.
- ✅ **Scalability cao hơn rất nhiều.**
- ❌ **Nhưng latency tăng thêm**:
  - Latency **gọi sang service** có thể **không cao lắm**.
  - Nhưng latency **lấy dữ liệu từ database** có thể **rất cao**.

👉 Cần **giảm latency đến mức có thể**, bằng cách **thay đổi kiến trúc một chút**.

---

## 3. Giải pháp 1: lưu session data trong Shared Cache (phía server)

### Ý tưởng

- **Trước đây**: lưu session data trong **bộ nhớ của từng application instance**.
- **Bây giờ**: lưu **cùng session data đó** trong một **shared cache (cache dùng chung)** như **Memcached** hoặc **Redis**.

```
                 ┌─ Web App #1 ─┐
   Client ─► LB ─┼─ Web App #2 ─┼──► Service ──► Database
                 └─ Web App #3 ─┘
                        │
                        ▼
              ┌───────────────────┐
              │   Shared Cache    │   ← Memcached / Redis
              │  (session data)   │
              └───────────────────┘
```

### Luồng hoạt động

1. **Lần đầu**: web app phải gọi **service**, service gọi **database** để lấy dữ liệu. Khi đó web app **đưa dữ liệu vào cache**.
2. **Lần sau**, request cho cùng dữ liệu đó **có thể được route tới bất kỳ instance nào** (không cần sticky session):
   - Instance **kiểm tra trước** xem dữ liệu **có trong Memcached hay Redis không**.
   - **Có** thì **phục vụ thẳng từ cache**.
3. **Tiết kiệm toàn bộ latency** của việc xuống database, vì mọi thứ nằm **trong bộ nhớ (in-memory)** nên **rất nhanh**.

### So sánh tốc độ

| Nguồn dữ liệu | Tốc độ |
|---|---|
| Bộ nhớ của chính web app instance (stateful) | Nhanh nhất |
| **Shared cache** (Memcached/Redis) | **Rất nhanh**: không nhanh bằng bộ nhớ instance, nhưng **nhanh hơn rất nhiều** so với đọc từ đĩa của database |
| Database (đĩa) | Chậm nhất |

👉 Chỉ cần **thêm một thành phần**: **shared cache cho web application**. Nhờ vậy latency **được giải quyết phần lớn**.

---

## 4. Giải pháp 2: lưu session data ở phía client (cookie)

### Ý tưởng

- **Dữ liệu nào lưu được ở phía user** thì **lưu trong cookie**.
- **Mọi request đều mang theo dữ liệu đó**, nên server **không cần lấy từ database hay cache**. Dữ liệu **có sẵn trong cookie**.

### Giới hạn của cookie

- **Không chứa được nhiều dữ liệu.**
- Dữ liệu trong cookie đi kèm **mọi request**, nên **tốn chi phí mạng (network cost)**.

### Khi nào dùng cookie, khi nào dùng shared cache?

| Loại dữ liệu | Nơi lưu phù hợp |
|---|---|
| **Ít dữ liệu** và **riêng của từng user (user-specific)** | **Cookie** (phía client) |
| **Dữ liệu lớn**, **hoặc** **không riêng cho client**, tức là **dùng chung được giữa nhiều client** | **Shared cache** (phía server) |

👉 Session data có thể lưu **ở phía client** hoặc **ở phía server**, và cả hai đều giúp **giảm tối đa latency**.

---

## 5. Vì sao đây là kiến trúc tốt hơn? (Reliability)

- **Một instance sập cũng không sao**, vì **các instance khác sẵn sàng phục vụ**.
  - Ví dụ: **Node 2 sập** thì **Node 1 và Node 3 tiếp tục phục vụ** request.
  - **Dữ liệu không bị mất**, vì nó **nằm trong cache**, không nằm trong instance.
- **Cache sập** cũng không mất dữ liệu:
  - Application node **lấy lại dữ liệu từ database**.
  - Khi **cache hoạt động trở lại**, các node **bắt đầu nạp lại (fill) cache**.

---

## 6. So sánh và kết luận

| Tiêu chí | Stateful (sticky session) | **Stateless (+ shared cache / cookie)** |
|---|---|---|
| **Scalability** | ❌ Bị giới hạn bởi bộ nhớ instance | ✅ **Cao hơn rất, rất nhiều** |
| **Latency** | ✅ Thấp nhất | ⚠️ **Chỉ cao hơn một chút**, vì cache đã bù phần latency của database |
| **Reliability** | ❌ Node sập thì mất session hoặc dữ liệu | ✅ Node sập vẫn có node khác, dữ liệu vẫn nằm trong cache hoặc DB |
| **Load balancing** | Phải dùng sticky session | Route tới **bất kỳ instance nào** |

> 💡 **Ý chính:** **Stateless replication + shared cache (Redis/Memcached) hoặc cookie** là **kiến trúc được ưu tiên** cho web app: **scale tốt hơn rất nhiều**, **tin cậy hơn**, và latency **chỉ cao hơn một chút**.
>
> 👉 Khi thiết kế web application, **chỉ chọn stateful replication khi yêu cầu về latency cực kỳ quan trọng (extremely critical)**.

Bài tiếp theo: **Service replication**.

---

### Ghi chú sửa lỗi transcript
- "second request, third request, or **end** request" → "or **n-th** request".
- "server **site**" / "user **site**" / "client **site**" → "server **side**" / "user **side**" / "client **side**".
- "database **disc**" → "database **disk**".
