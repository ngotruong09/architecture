# Tổng kết kiến trúc trước khi vào Caching

Trước khi đi tiếp với **caching**, bài này **nhìn lại kiến trúc đến thời điểm hiện tại**: những gì **kiến trúc sư cần chú ý** để cải thiện hiệu năng ở từng tầng.

---

## Bức tranh tổng thể

```
┌──────────┐     ┌──────────────────────┐     ┌──────────────────────┐     ┌──────────────────────┐
│ Browser  │────▶│   Web Application    │────▶│      Services        │────▶│      Database        │
└──────────┘     │                      │     │                      │     │                      │
                 │ • Persistent conn.   │     │ • Thread pool        │     │ • Query optimization │
                 │ • Response compress. │     │ • DB connection pool │     │ • Normalization /    │
                 │ • Efficient encoding │     │ • Efficient locking  │     │   Denormalization    │
                 │ • Thread pool        │     │   (optimistic /      │     │ • Indexing           │
                 │ • Connection pool    │     │    pessimistic)      │     │                      │
                 │                      │     │ • Async logging      │     │ ┌──────────────────┐ │
                 │ ┌──────────────────┐ │     │ • Sequential &       │     │ │ Buffer cache     │ │
                 │ │ Static content   │ │     │   batch I/O          │     │ │ (DB tự quản lý)  │ │
                 │ │ cache            │ │     │ ┌──────────────────┐ │     │ └──────────────────┘ │
                 │ │ Session cache    │ │     │ │ Data cache       │ │     └──────────────────────┘
                 │ │ SSL session cache│ │     │ └──────────────────┘ │
                 │ └──────────────────┘ │     └──────────────────────┘
                 └──────────────────────┘
                   ▲ các phần cache sẽ được bàn trong phần Caching
```

---

# PHẦN 1: Những gì đã học (Recap)

## 1. Web Application

| Kỹ thuật | Mục đích | Xem lại |
|---------|---------|--------|
| **Persistent connections** | Tránh overhead tạo connection | [09](09-network-latency-approaches.md) |
| **Response compression** | Giảm lượng dữ liệu truyền | [09](09-network-latency-approaches.md) |
| **Efficient encoding** | Định dạng dữ liệu hiệu quả | [09](09-network-latency-approaches.md) |

👉 Đây là những điều **kiến trúc sư cần chú ý** để cải thiện hiệu năng **web application**.

## 2. Services và Web Application: Pools

| Kỹ thuật | Lưu ý | Xem lại |
|---------|------|--------|
| **Thread pool** | **Bắt buộc dùng** thread pool để dùng thread | [21](21-contention-approaches.md) |
| **DB connection pool** | **Bắt buộc dùng** connection pool để dùng DB connection | [21](21-contention-approaches.md) |
| **Kích thước pool** | Phải **điều chỉnh tối ưu** | [21](21-contention-approaches.md) |

## 3. Concurrency

| Kỹ thuật | Lưu ý | Xem lại |
|---------|------|--------|
| **Efficient locking** | Dùng **optimistic locking** và **pessimistic locking** **đúng chỗ** | [23](23-pessimistic-locking.md), [24](24-optimistic-locking.md) |

## 4. Query, Logging, I/O

| Kỹ thuật | Lưu ý | Xem lại |
|---------|------|--------|
| **Query optimization** | ⚠️ **Query có thể là nguồn latency LỚN NHẤT**. Cần **hiểu cách database hoạt động**, nhưng có thể **cải thiện hiệu năng services rất nhiều** | [13](13-disk-latency-approaches.md) |
| **Asynchronous logging** | Dùng **ở đâu có thể**, để tiết kiệm latency | [13](13-disk-latency-approaches.md), [15](15-cpu-latency-approaches.md) |
| **Sequential và Batch I/O** | **Luôn tìm cơ hội**:<br>• **Nhiều update** lên DB thì **gộp (batch)**<br>• **Ghi log/DB** thì ghi **tuần tự**, theo kiểu **bulk, append mode** | [13](13-disk-latency-approaches.md), [15](15-cpu-latency-approaches.md) |

## 5. Database: Schema

| Kỹ thuật | Khi nào | Lợi ích |
|---------|--------|--------|
| **Denormalization** | Khi phải làm **JOIN** | Request **đọc nhanh hơn** |
| **Normalization** | **Nói chung**, nhất là khi cần **hiệu năng ghi (write performance)** | • **Giảm lượng dữ liệu cần ghi**<br>• Biểu diễn dữ liệu **gọn hơn (compact)**, nên **dễ cache hơn** ⭐ |
| **Indexing** | Đánh index **phù hợp** | Tránh full table scan |

> 📌 Điểm mới: **Normalization giúp dữ liệu gọn hơn, nên dễ cache hơn.** Đây là cầu nối sang phần Caching.

---

# PHẦN 2: Caching trong kiến trúc (xem trước)

Những thứ **có thể cache** ở từng tầng:

| # | Loại cache | Ở đâu | Mô tả | Bàn trong khóa? |
|---|-----------|------|------|:--------------:|
| 1 | **Buffer cache** | **Database** | DB **tự cung cấp** và **tự quản lý nội bộ**. Cần **biết rằng DB tự cache rất nhiều** | ❌ Không bàn |
| 2 | **Data cache** | **Services** | Dữ liệu **lấy từ DB lên services** thì **có thể cache** | ✅ |
| 3 | **Static content cache** | **Web Application** | Cache nhiều **nội dung tĩnh**, tức **dữ liệu không thay đổi** | ✅ |
| 4 | **Session cache** | **Web Application** | Có thể **cache session** | ✅ |
| 5 | **SSL session cache** | **Web Application / Server** | **Cache các tham số** cần để **thương lượng SSL connection** với client, để **không phải truyền lại** từ client lên server **mỗi lần** | ✅ |

### SSL Session Caching (nhắc lại)

```
Không cache:  Client ══[gửi tham số SSL]══▶ Server   (lần 1)
              Client ══[gửi tham số SSL]══▶ Server   (lần 2) ← lặp lại
              Client ══[gửi tham số SSL]══▶ Server   (lần 3) ← lặp lại

Có cache:     Client ══[gửi tham số SSL]══▶ Server [nhớ tham số] (lần 1)
              Client ─────────────────────▶ Server ✅ dùng lại    (lần 2, 3...)
```

- **Server nhớ** các tham số SSL đã thương lượng với client, nên **không phải truyền đi truyền lại**. *(Xem thêm [09](09-network-latency-approaches.md).)*

---

## Tiếp theo

Các bài sau sẽ bàn:
- **Những thứ khác nhau có thể cache**
- **Caching khớp vào kiến trúc tổng thể như thế nào**

---

## Tóm tắt

```
Recap kiến trúc
│
├── Web App:    persistent connection, compression, efficient encoding
├── Pools:      BẮT BUỘC dùng thread pool + DB connection pool, kích thước tối ưu
├── Concurrency: optimistic / pessimistic locking đúng chỗ
├── Query:      query optimization (nguồn latency LỚN NHẤT)
├── Logging/IO: async logging, sequential + batch I/O (bulk, append)
└── DB schema:  denormalize (JOIN, đọc nhanh) / normalize (ghi nhanh, GỌN → dễ cache)
                + indexing

Caching (xem trước)
├── Database:  Buffer cache (DB tự quản lý, không bàn)
├── Services:  Data cache (dữ liệu lấy từ DB)
└── Web App:   Static content cache, Session cache, SSL session cache
```

> 💡 **Ý chính:** Đến đây kiến trúc đã có: **kết nối và truyền dữ liệu hiệu quả** (persistent connection, nén, encoding), **pool tối ưu** (thread pool, connection pool), **locking đúng chỗ**, **query tối ưu** (có thể là nguồn latency lớn nhất), **logging bất đồng bộ** và **I/O tuần tự theo lô**, cùng **schema phù hợp** (normalize để ghi nhanh và **dễ cache**, denormalize để tránh JOIN, có index). Bước tiếp theo là **thêm các lớp cache** vào kiến trúc: **data cache ở services**, **static content, session và SSL session cache ở web app**, bên cạnh **buffer cache mà DB tự quản lý**.
