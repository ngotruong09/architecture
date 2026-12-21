# Kiến trúc Caching: cache ở đâu trong hệ thống?

Khi đưa **caching** vào hệ thống, kiến trúc sẽ có dạng như sau, với **cache ở nhiều điểm khác nhau**.

---

## Sơ đồ kiến trúc có Caching

```
┌────────────────┐      ┌──────────────────────┐      ┌───────────────────┐      ┌───────────────┐      ┌──────────┐
│    Browser     │      │ Reverse Proxy /      │      │  Web Application  │      │   Services    │      │ Database │
│                │─────▶│ Load Balancer        │─────▶│                   │─────▶│               │─────▶│          │
│ ┌────────────┐ │      │ ┌──────────────────┐ │      │ ┌───────────────┐ │      │ ┌───────────┐ │      │          │
│ │ ④ Browser  │ │      │ │ ③ Static content │ │      │ │ ② Session     │ │      │ │ ① Object  │ │      │          │
│ │   cache    │ │      │ │   cache          │ │      │ │   cache       │ │      │ │   cache   │ │      │          │
│ │ (img, CSS, │ │      │ │ (disk 20–30 GB)  │ │      │ │ (theo user)   │ │      │ │ (chung    │ │      │          │
│ │  JS...)    │ │      │ └──────────────────┘ │      │ └───────────────┘ │      │ │ mọi user) │ │      │          │
│ └────────────┘ │      └──────────────────────┘      └───────────────────┘      │ └───────────┘ │      │          │
└────────────────┘              ▲                                                └───────────────┘      └──────────┘
        ▲                       │
        │              (CDN / public cache: bàn sau)
        │
   ◀── STATIC DATA ──────────────▶     ◀────────────── DYNAMIC DATA ──────────────▶
```

---

## Các điểm cache (đi từ back-end ra front-end)

### ① Object Cache: ở tầng Services

| Đặc điểm | Mô tả |
|---------|------|
| **Cache gì** | **Dữ liệu lấy từ database** |
| **Phạm vi** | **Không phải dữ liệu riêng của user**: dùng được **cho bất kỳ user nào** |
| **Mục đích** | Để **service không phải gọi DB lặp đi lặp lại** cho **cùng một dữ liệu** |
| **Loại dữ liệu** | **Dynamic** |

### ② Session Cache: ở tầng Web Application

| Đặc điểm | Mô tả |
|---------|------|
| **Cache gì** | Dữ liệu **liên quan đến một user**, đã được **tính toán hoặc lấy về qua services** |
| **Phạm vi** | **Chủ yếu ở mức user**, vì web app **về cơ bản là ứng dụng giao diện người dùng** |
| **Bản chất** | Là **một cache bình thường**, **giống object cache**. Chỉ khác là dữ liệu **gắn với user session** |
| **Loại dữ liệu** | **Dynamic** |

### ③ Static Content Cache: ở Reverse Proxy / Load Balancer

| Đặc điểm | Mô tả |
|---------|------|
| **Cache gì** | **Dữ liệu tĩnh**: **image**, **CSS**, **JavaScript**, thậm chí cả **file HTML** |
| **Đặt ở đâu** | **Reverse proxy** hoặc **load balancer** **đứng trước (fronting)** web application |
| **Dung lượng** | Reverse proxy có thể có **file system lớn**, ví dụ **20 GB, 30 GB**, hoặc bao nhiêu tùy nhu cầu, để **chứa toàn bộ static content** |
| **Lợi ích** | Request cho static content **thậm chí không đi đến web application**, mà **được phục vụ trực tiếp từ reverse proxy** |
| **Loại dữ liệu** | **Static** |

> 📌 Static data còn **nhiều chỗ khác để cache**: **CDN** hoặc **public cache** khác (sẽ bàn sau). Nhưng **nếu cache trong chính hệ thống của mình** thì **reverse proxy / load balancer** là **chỗ tốt**.

### ④ Browser Cache: ở phía Client

| Đặc điểm | Mô tả |
|---------|------|
| **Cache gì** | Ví dụ browser yêu cầu một **image**, thì image đó **được cache ngay tại browser** |
| **Lợi ích** | Lần sau browser yêu cầu **cùng trang web**, hoặc **trang khác dùng cùng image**, thì **không gọi lên hệ thống** mà **lấy cục bộ** từ browser cache |
| **Loại dữ liệu** | **Static** |

---

## Phân loại dữ liệu cache

| | **Dynamic Data** | **Static Data** |
|-|-----------------|----------------|
| **Là gì** | Dữ liệu **có thể thay đổi** khi **dữ liệu trong DB thay đổi** | Dữ liệu **ít khi thay đổi**: image, CSS, JS, HTML |
| **Cache ở đâu** | ① **Object cache** (services)<br>② **Session cache** (web app) | ③ **Reverse proxy / Load balancer**<br>④ **Browser**<br>*(+ CDN, public cache)* |

---

## Khi nào nên cache?

### ❌ Không nên cache

- Dữ liệu **thay đổi rất thường xuyên** thì **cache không có ý nghĩa**.

### ✅ Nên cache

- Dữ liệu **giữ nguyên trong một khoảng thời gian nhất định**,
- **VÀ** trong khoảng đó **có nhiều request** đến dữ liệu này.

> 🔑 **Điểm chung của mọi dữ liệu nên cache** (cả static lẫn dynamic):
> 1. **Ít thay đổi** (doesn't change very frequently)
> 2. **Được truy cập rất thường xuyên** (accessed very frequently)

```
                    Truy cập ÍT              Truy cập NHIỀU
                ┌─────────────────────┬─────────────────────┐
Thay đổi ÍT     │  Không cần cache    │  ✅ CACHE           │
                ├─────────────────────┼─────────────────────┤
Thay đổi NHIỀU  │  Không cache        │  ❌ Không cache     │
                │                     │  (cache vô nghĩa)   │
                └─────────────────────┴─────────────────────┘
```

---

## Tiếp theo

Các bài sau sẽ bàn:
- **Cách cache Static Data**
- **Cách cache Dynamic Data**

---

## Tóm tắt

```
Kiến trúc Caching
│
├── DYNAMIC DATA (có thể đổi theo DB)
│     ├── ① Object cache  (Services)  → dữ liệu từ DB, dùng chung mọi user
│     └── ② Session cache (Web App)   → dữ liệu gắn với user session
│
├── STATIC DATA (img, CSS, JS, HTML, ít đổi)
│     ├── ③ Reverse proxy / Load balancer → disk lớn (20–30 GB), request không tới Web App
│     ├── ④ Browser cache                 → lấy cục bộ, không gọi lên hệ thống
│     └── (+ CDN, public cache, bàn sau)
│
└── Nên cache khi: ÍT THAY ĐỔI + TRUY CẬP NHIỀU
    Không cache khi: thay đổi rất thường xuyên
```

> 💡 **Ý chính:** Cache có thể đặt ở **4 điểm** trong hệ thống. **Dynamic data** được cache ở **object cache** (tầng services, dùng chung cho mọi user) và **session cache** (tầng web app, theo từng user). **Static data** được cache ở **reverse proxy / load balancer** (request không cần đến web app) và **browser** (không cần gọi lên hệ thống), cộng thêm **CDN** sẽ bàn sau. Dù static hay dynamic, dữ liệu **đáng cache** khi nó **ít thay đổi** và **được truy cập thường xuyên**.
