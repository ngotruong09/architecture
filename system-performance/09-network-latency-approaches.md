# Các cách giảm Network Latency

Bài trước ([08-network-latency.md](08-network-latency.md)) đã nêu **2 nguồn gây network latency**:
1. **Connection creation latency**: độ trễ do tạo kết nối
2. **Data transfer latency**: độ trễ do truyền dữ liệu

Bài này bàn **cách giải quyết từng loại**.

---

## Bối cảnh: các kết nối trong hệ thống mẫu

```
Browser ──HTTP──▶ Web App ──HTTP──▶ REST App (Business) ──DB protocol──▶ Database
   │                 │                    │
   └─ Persistent     └─ HTTP Connection   └─ DB Connection Pool
      connection        Pool (persistent)
```

| Kết nối | Giao thức |
|--------|----------|
| Browser ↔ Web App | HTTP |
| Web App ↔ REST App | HTTP |
| REST App ↔ Database | Giao thức riêng của DB (không quan trọng là giao thức gì) |

📌 Điểm chung: **mọi giao thức này đều chạy trên TCP**, nên **đều chịu overhead tạo kết nối** nếu lần nào cũng tạo connection mới.

---

# PHẦN 1: Giảm overhead tạo kết nối (Connection Overhead)

## 1.1. Connection Pooling (gom và tái sử dụng kết nối)

> 🔑 **Không thể giảm latency của việc tạo MỘT connection mới.** Nhưng có thể **tái sử dụng (reuse) các connection đã tạo** để **tránh phải tạo mới**.

**Cách làm:** **tạo sẵn connection**, đưa chúng vào **pool**, rồi **dùng lại** từ pool. Đây là chiến lược **dùng ở mọi nơi**.

| Thành phần | Dùng connection pool cho |
|-----------|-------------------------|
| **Business application (REST App)** | Pool **DB connection** đến **Database** |
| **Web Application** | Pool **HTTP connection** đến **REST Application** |

👉 Nhờ vậy, hai ứng dụng này **tránh được overhead tạo connection mới**.

## 1.2. Persistent Connection (kết nối duy trì)

### Giữa Browser và Web App: không cần làm gì

- Từ **HTTP/1.1** trở đi, browser **mặc định tạo persistent connection**.
- **Persistent connection** là kết nối **không bị hủy ngay sau một lần gọi**. Browser **giữ nó thêm một lúc**, phòng khi cần gọi tiếp đến **cùng server đó**.
- Ví dụ: cần gọi **5–6 lần liên tiếp** đến một server (**không gọi song song**) thì cả 5–6 lần đó **dùng chung một connection**.
- 👉 Nhờ vậy browser cũng **tái sử dụng được connection** và **tránh overhead tạo mới**.

### ⚠️ Khi dùng HTTP Client Library: phải tự đảm bảo

Persistent connection **đặc biệt quan trọng** khi giao tiếp HTTP **qua một client library**:

- **Web App gọi REST App** qua HTTP: phải **đảm bảo client library tạo persistent connection**.
- **Các microservice gọi nhau** qua HTTP: **client library** đang dùng **phải dùng persistent connection**.

---

# PHẦN 2: Giảm overhead truyền dữ liệu (Data Transfer Overhead)

Có **2 hướng tiếp cận**:

| Hướng | Cách thực hiện |
|------|---------------|
| **A. Không truyền gì cả** | Tránh những lần truyền **không thực sự cần**, tức là **Caching** |
| **B. Giảm kích thước dữ liệu truyền** | **Efficient data formats** + **Compression** |

## 2.A. Caching: tránh truyền dữ liệu không cần thiết

> Caching là **cách rất mạnh** để **giảm chi phí truyền dữ liệu**: nó **loại bỏ các lần gọi không cần thiết**, nên **tổng lượng dữ liệu truyền đi giảm xuống**.

| Vị trí | Cache gì | Ví dụ |
|-------|---------|-------|
| **REST Application** | **Data caching**: dữ liệu query từ DB mà **ít thay đổi** | Dữ liệu danh mục, cấu hình... |
| **Web Application** | Dữ liệu người dùng lưu trong **user session** | Dữ liệu liên quan đến user, lấy một lần rồi lưu vào session để **không phải lấy lại** |
| **Browser** | **Dữ liệu tĩnh (static data)** | **JavaScript, hình ảnh, file CSS** |

- Cache trên **browser** hoạt động **hơi khác một chút**.
- 📌 Toàn bộ khái niệm caching sẽ được **bàn rất chi tiết** ở phần Caching sau.
- 👉 Nguyên tắc: **ở đâu có cơ hội cache dữ liệu thì nên cache**, vì như vậy sẽ **tránh được việc truyền dữ liệu**.

## 2.B. Giảm kích thước dữ liệu truyền

### (1) Efficient Data Formats: dùng giao thức nhị phân (Binary / RPC)

- Giữa các **ứng dụng intranet (nội bộ)** có thể dùng **giao thức nhị phân (binary protocol)** để giao tiếp.
- Ví dụ: giữa **Web App** và **Service**, thay vì dùng **HTTP** (truyền dữ liệu dạng **ký tự ASCII**), có thể dùng **giao thức dựa trên RPC**:

| Giao thức | Ghi chú |
|----------|---------|
| **gRPC** | Do **Google** phát triển |
| **Thrift** | |
| **IIOP** | Giao thức thời trước, **EJB** dùng IIOP |

Các giao thức này được **thiết kế để giảm tối đa overhead truyền dữ liệu**.

#### ⚖️ Đánh đổi: mất tính liên thông (Interoperability)

| | HTTP / REST | Binary / RPC |
|-|------------|-------------|
| **Interoperability** (khả năng liên thông giữa các ứng dụng) | ✅ **Cao** | ❌ **Thấp** |
| **Overhead truyền dữ liệu** | Cao hơn | ✅ **Thấp** |
| **Nên dùng khi** | Giao tiếp **qua internet**, cần liên thông. Đây là lý do HTTP phổ biến | Giao tiếp **trong nội bộ (intranet)**, **không cần liên thông nhiều**, và **overhead truyền dữ liệu đáng kể** |

#### ✏️ Đính chính của giảng viên: REST và binary protocol

- Nói "dùng binary protocol **cho RESTful application**" là **không hoàn toàn đúng**.
- Nếu dùng binary protocol thì **theo định nghĩa của REST**, ứng dụng đó **không còn là RESTful nữa**.
  - **Về kỹ thuật**: chuyển sang thì **không phải thay đổi lớn**, làm được.
  - **Về kiến trúc**: nó **không còn là RESTful application**.
- Nhưng **điều đó không quan trọng**: có những trường hợp **không cần RESTful nghiêm ngặt**, **chỉ cần service**.
- 👉 Khi **overhead truyền dữ liệu đáng kể**, **truyền lượng lớn dữ liệu** và muốn giảm overhead, thì dùng **binary protocol**. Khi đó service sẽ là **RPC service**, **không còn là RESTful service**.

### (2) Compression (nén dữ liệu)

- Đây là việc **luôn nên làm**.
- Ví dụ: **Web App gửi response về Browser**, thì server nên **nén dữ liệu** (dùng định dạng **zip** hoặc tương tự) để **giảm kích thước dữ liệu truyền**.
- **Chiều ngược lại cũng vậy**: **client** gửi dữ liệu lên server cũng có thể **nén**, và server **giải nén** khi nhận.

```
Server: [ASCII data] ──nén──▶ [binary nén, nhỏ] ═══mạng═══▶ Client: giải nén ──▶ [ASCII data]
```

#### ⚖️ Đánh đổi

- **Tốn thêm overhead**:
  - **Nén** dữ liệu (từ ASCII sang dạng nhị phân nén) ở phía gửi
  - **Giải nén** dữ liệu ở phía nhận
  - → cần thêm **CPU cycles**
- Nhưng overhead này **thường không đáng kể**, **không tốn kém** so với **overhead truyền dữ liệu**.

---

# PHẦN 3: SSL Session Caching

*(Phần giảng viên bổ sung thêm)*

### Khi nào hữu ích?

Khi **client và server liên tục tạo SSL connection** với nhau.

### Cơ chế

1. Khi tạo SSL connection, client và server **trao đổi dữ liệu** về:
   - **Kiểu mã hóa** mà **client hỗ trợ** và **server hỗ trợ**
   - Các **tham số mã hóa (encryption parameters)** khác
2. **Server cache** lại các tham số mà client gửi lên để tạo SSL connection.
3. Lần sau, server **nhận ra**: *"Đây là client cũ đang muốn tạo kết nối lại. Mình vừa thương lượng tham số SSL với client này cách đây không lâu, và vẫn còn giữ chúng trong session."*
4. Khi đó **client và server đồng ý đi tắt (shortcut)** khi tạo connection, nên **giảm được số round trip** cần để tạo SSL connection.

```
Lần đầu:   TCP (1 RTT) + TLS full handshake (2 RTT)      = 3 RTT
Lần sau:   TCP (1 RTT) + TLS rút gọn nhờ session cache   = ít RTT hơn ✅
```

> 📌 Chi tiết sẽ được bàn khi nói về SSL connection. Hiện tại chỉ cần nhớ: **dùng SSL session caching để giảm overhead tạo SSL connection mới**.

---

## Bảng tổng hợp

| Vấn đề | Giải pháp | Áp dụng ở đâu |
|-------|----------|--------------|
| **Overhead tạo connection** | **Connection Pooling** | Web App → REST App (HTTP pool), REST App → DB (DB pool) |
| | **Persistent Connection** | Browser (mặc định từ HTTP/1.1), HTTP client library giữa các service/microservice |
| | **SSL Session Caching** | Khi client và server tạo SSL connection lặp đi lặp lại |
| **Overhead truyền dữ liệu** | **Caching** (không truyền) | REST App (data cache), Web App (session), Browser (static: JS, ảnh, CSS) |
| | **Binary/RPC protocols** (gRPC, Thrift, IIOP) | Giao tiếp nội bộ, không cần liên thông, dữ liệu lớn. ⚠️ mất tính RESTful |
| | **Compression** | Response server → client và ngược lại. Tốn ít CPU nhưng đáng làm |

---

## Tóm tắt

```
Giảm Network Latency
│
├── 1. Connection overhead (không giảm được chi phí tạo MỚI → tái sử dụng)
│     ├── Connection Pooling   → Web App (HTTP pool), REST App (DB pool)
│     ├── Persistent Connection→ Browser (mặc định HTTP/1.1),
│     │                          HTTP client library (phải tự đảm bảo)
│     └── SSL Session Caching  → server nhớ tham số SSL → bỏ bớt round trip
│
└── 2. Data transfer overhead
      ├── A. Không truyền: CACHING
      │      ├── REST App: dữ liệu DB ít thay đổi
      │      ├── Web App: dữ liệu user trong session
      │      └── Browser: static data (JS, image, CSS)
      └── B. Truyền ít hơn
             ├── Binary/RPC (gRPC, Thrift, IIOP) → nội bộ; đánh đổi interoperability
             │                                     (không còn là RESTful)
             └── Compression → tốn ít CPU, lợi nhiều về băng thông
```

> 💡 **Ý chính:** Không giảm được chi phí tạo **một** kết nối mới, nên hãy **tái sử dụng kết nối** (Connection Pool, Persistent Connection) và **rút ngắn bắt tay SSL** (SSL Session Caching). Với chi phí truyền dữ liệu: **tốt nhất là không truyền (Caching)**, còn nếu phải truyền thì **truyền ít hơn** bằng **giao thức nhị phân/RPC** (cho giao tiếp nội bộ, đổi lại mất tính liên thông) và **nén dữ liệu** (tốn ít CPU nhưng rất đáng làm).
