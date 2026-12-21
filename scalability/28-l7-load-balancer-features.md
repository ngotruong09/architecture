# Các đặc điểm đáng chú ý của L7 Load Balancer

- **L4 load balancer** **cân bằng tải tốt**.
- **L7 load balancer** hoạt động ở **giao thức tầng ứng dụng (application-level protocol)**, nên **có thêm một số tính năng quan trọng khác**.

Bài này bàn về **4 đặc điểm** của L7 load balancer:
1. **Đóng vai trò reverse proxy** (ngắt kết nối TCP)
2. **Content-based routing** (định tuyến theo nội dung)
3. **Load-based balancing** (cân bằng theo tải) với nhiều chiến lược
4. **SSL termination**

---

## 1. Đóng vai trò Reverse Proxy: ngắt kết nối TCP

- L7 LB **ngắt (break) kết nối TCP** thành **hai kết nối**:
  - **Client → Load balancer**: kết nối thứ nhất.
  - **Load balancer → Backend**: kết nối thứ hai.
- Khi LB phục vụ một request, **luôn có hai kết nối cùng hoạt động**.
- 👉 L7 LB **đóng vai trò reverse proxy** ở giữa.

```
   Client ══ TCP conn #1 ══► [ L7 Load Balancer ] ══ TCP conn #2 ══► Backend
                              (reverse proxy)
```

### Khác biệt với L4 load balancer

| | **L4 LB** | **L7 LB** |
|---|---|---|
| **Cách chuyển request** | **Có thể định tuyến trực tiếp (direct routing)**: hoạt động **như một router** ở giữa, chuyển tiếp packet | **Luôn đóng vai trò proxy** ở giữa, tức là luôn có 2 kết nối riêng |

---

## 2. Content-based Routing (định tuyến theo nội dung)

- L7 LB **nhìn được nội dung request**. Ví dụ với HTTP request, nó đọc được:
  - **URL**
  - **Cookies**
  - **Body**, v.v.
- 👉 Nên nó có thể **định tuyến request tới backend khác nhau** dựa trên nội dung.

### Ví dụ: website khách sạn

| Request | Loại nội dung | Route tới |
|---|---|---|
| `hotel.com/reserve` | **Hành động động (dynamic)**: đặt phòng | **Web application** (phục vụ dữ liệu động) |
| `images.hotel.com/...` | **Nội dung tĩnh (static)**: hình ảnh | **Content server** (kho lưu nội dung tĩnh riêng) |

- **Ứng dụng phục vụ dữ liệu động** (web app) và **kho nội dung tĩnh** là **hai hệ thống tách biệt**, với **URL khác nhau**.
- L7 LB **đọc URL** để quyết định:
  - `hotel.com/reserve` → **web application**.
  - Request **lấy hình ảnh** → **content server**.

```
                                    ┌──► Web Application   (hotel.com/reserve)
   Client ──► [ L7 LB: đọc URL ] ───┤
                                    └──► Content Server    (images.hotel.com/*)
                                          (static storage)
```

> Trên slide của giảng viên, URL bị thiếu dấu chấm: lẽ ra phải là `images.hotel.com`.

---

## 3. Load-based Balancing (cân bằng theo tải)

L7 LB **cũng cân bằng tải** như L4 LB, với các chiến lược:

| Chiến lược | Ý nghĩa |
|---|---|
| **Round robin** | Lần lượt xoay vòng qua các server |
| **Weighted round robin** | Xoay vòng có **trọng số**: server mạnh nhận nhiều request hơn |
| **Least connections** | Gửi tới server có **ít kết nối đang mở nhất** |
| **Weighted least connections** | Least connections có **trọng số** |
| **Least response time** | Gửi tới server có **thời gian phản hồi thấp nhất** |

---

## 4. SSL Termination

- Request từ client đến dưới dạng **HTTPS** (mã hóa SSL/TLS).
- **L7 LB giải mã (terminate) HTTPS** ngay tại LB.
- Request đi tiếp tới **backend** có thể là **HTTP thường**, nhờ vậy **tiết kiệm latency** (backend không phải tốn chi phí mã hóa và giải mã).

```
   Client ══ HTTPS (mã hóa) ══► [ L7 LB: SSL termination ] ── HTTP ──► Backend
                                  giải mã tại đây              (nội bộ, nhanh hơn)
```

> 📝 **Bổ sung, ngoài bài giảng:** SSL termination cũng giúp **tập trung quản lý certificate** ở một chỗ. Nếu yêu cầu bảo mật đòi mã hóa cả trong mạng nội bộ, có thể dùng **SSL re-encryption** (LB mã hóa lại khi gửi xuống backend) hoặc **SSL passthrough** (LB không giải mã, nhưng khi đó không làm content-based routing được).

---

## 5. Tóm lại

| Tính năng | L4 LB | **L7 LB** |
|---|---|---|
| Cân bằng tải (round robin, least conn…) | ✅ | ✅ |
| **Reverse proxy** (2 kết nối TCP) | Có thể **direct routing** như router | ✅ **Luôn là proxy** |
| **Content-based routing** (URL, cookie, body) | ❌ | ✅ |
| **SSL termination** | ❌ | ✅ |

> 💡 **Ý chính:** L7 load balancer, vì hiểu **giao thức tầng ứng dụng**, nên ngoài cân bằng tải còn:
> 1. Là **reverse proxy**, **ngắt TCP** thành 2 kết nối (L4 có thể chỉ định tuyến trực tiếp như router).
> 2. Làm được **content-based routing** theo URL, cookie, body. Ví dụ: `/reserve` → web app, `images.` → content server.
> 3. Hỗ trợ nhiều **chiến lược cân bằng tải**: round robin, weighted, least connections, least response time.
> 4. Làm được **SSL termination**: giải mã HTTPS tại LB, gửi HTTP xuống backend để giảm latency.

---

### Ghi chú sửa lỗi transcript
- "**lease** connection" / "**lease** response time" → "**least** connections" / "**least** response time".
- "this hotel.com **reserve**" → "`hotel.com/reserve`".
- "features of load **balances**" → "load **balancers**".
