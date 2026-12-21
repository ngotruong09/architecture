# Caching để tăng Scalability

**Caching** là **một cách nữa** để **tăng scalability** của hệ thống.

> Caching đã được học **rất chi tiết ở module Performance**. Bài này chỉ **ôn lại ngắn gọn** và nhấn mạnh **vai trò của caching với scalability**.

---

## 1. Dữ liệu nào nên cache?

Dữ liệu là **ứng viên để cache** khi nó:
- **Được đọc rất thường xuyên (frequently read)**, và
- **Ít khi bị sửa hay cập nhật (not modified frequently)**.

---

## 2. Các điểm có thể cache trong hệ thống

```
 ┌─────────────────┐   ┌──────────────────┐   ┌─────────────────┐   ┌──────────┐   ┌──────────┐
 │ Browser / Proxy │──►│  Reverse Proxy   │──►│ Web Application │──►│ Services │──►│ Database │
 │ (static data)   │   │  (static data)   │   │ (session cache, │   │ (object  │   │          │
 │                 │   │                  │   │  global data)   │   │  cache)  │   │          │
 └─────────────────┘   └──────────────────┘   └─────────────────┘   └──────────┘   └──────────┘
   client side                                                                       
```

| Vị trí cache | Cache gì | Giảm tải cho |
|---|---|---|
| **Browser / Proxy phía client** | **Dữ liệu tĩnh (static data)** | **Toàn bộ hệ thống**, vì không gọi vào hệ thống nữa |
| **Reverse Proxy** | **Dữ liệu tĩnh** | **Web app, services, database** |
| **Web Application** | **Session cache**, hoặc **cache thông thường** cho **dữ liệu dùng chung (global data)** | **Services, database** |
| **Services** | **Object cache**: dữ liệu lấy từ database | **Database** |

### Ghi chú về Session cache

- **Session cache không có gì đặc biệt.**
- Nó chỉ có nghĩa là **dữ liệu liên quan đến session** được **lưu trong một cache thông thường** (như ở bài Stateless Replication: dùng Redis hoặc Memcached làm shared cache).
- Web app có thể cache:
  - **Dữ liệu liên quan đến session của user**, hoặc
  - **Dữ liệu dùng chung (global data)**.

---

## 3. Caching giảm tải như thế nào?

Mỗi tầng cache **chặn request** để nó **không đi tiếp xuống các tầng phía sau**:

- **Dữ liệu có trong browser cache**: browser **không gọi vào hệ thống**, nên **tải hệ thống giảm**.
- **Dữ liệu tĩnh có ở reverse proxy**: được **phục vụ ngay từ reverse proxy**, **không gọi** web app, services hay database.
- **Dữ liệu có trong cache của web app**: **không gọi** services và database.
- **Dữ liệu có trong object cache của services**: **không gọi** database.

👉 Dù là lời gọi **từ web app** hay **từ services**, nếu **giảm được các lời gọi này** thì **giảm được tổng tải lên database**.

---

## 4. Vì sao điều này quan trọng: database là thứ khó scale nhất

- Như đã thảo luận, **thứ khó scale nhất trong mọi hệ thống là database**:
  - **Web app** và **services** có thể làm **hoàn toàn stateless**.
  - **Database thì không thể bỏ state**, vì **lưu trữ state là chức năng của nó**.
- Đã có **read replica**, nhưng **tải ghi (write load) vẫn không giảm đi đâu cả**.

### Caching giúp database "thở"

- **Một phần tải đọc** được **phục vụ bởi cache**, nên **database được giải phóng khỏi tải đọc**.
- Khi đó database có **thêm "khoảng thở" (breathing space)** để **tăng năng lực xử lý tải ghi**.
- **Tổng tải giảm** (vì tải đọc giảm), nên **phần năng lực dư ra dùng được cho tải ghi**.

---

## 5. Hai cách giảm tải lên database

| Kỹ thuật | Giảm loại tải nào | Cách thức |
|---|---|---|
| **Asynchronous processing** (bài trước) | **Tải ghi (write load)** | **Phân tán tải ghi theo thời gian**: queue hấp thụ peak, DB xử lý dần |
| **Caching** (bài này) | **Tải đọc (read load)** | **Phục vụ đọc từ cache**, không xuống DB |

```
                       ┌──────────── Database ─────────────┐
   Caching ──────────► │  giảm READ load                   │
                       │  → dư năng lực cho WRITE load     │
   Async processing ─► │  làm phẳng WRITE load theo thời gian│
                       └───────────────────────────────────┘
```

> 💡 **Ý chính:**
> - Cache dữ liệu **đọc nhiều, ít sửa** ở nhiều điểm: **browser/proxy, reverse proxy, web app, service (object cache)**. Mỗi điểm cache **chặn request** để nó không đi xuống tầng sau.
> - **Database là thứ khó scale nhất**, vì không thể làm stateless và read replica không giảm tải ghi.
> - **Caching giảm tải đọc**, còn **async processing giảm tải ghi theo thời gian**. Hai kỹ thuật này **cùng nhau giúp scale database và cả hệ thống**.

---

### Ghi chú sửa lỗi transcript
- "**real** replicas" → "**read** replicas".
- "**right** load" → "**write** load".
- "**where** applications can also do some caching" → "**web** applications can also do some caching".
