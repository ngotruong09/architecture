# Static Data Caching: HTTP Caching

## Phạm vi

- **Static data** chủ yếu được **phục vụ qua giao thức HTTP**.
- 👉 Bài này **chỉ tập trung vào HTTP caching**.

---

# PHẦN 1: Cache có thể nằm ở đâu?

## Các server trung gian giữa Browser và Web Application

Request/response giữa browser và web app **đi qua nhiều server trung gian**, ví dụ các **router**. Ta **không quan tâm** đến các router đó, mà chỉ quan tâm đến **những server có thể cache**. Có **2 loại đặc biệt quan trọng**: **Proxy** và **Reverse Proxy**.

```
     MẠNG VĂN PHÒNG (phía client)                                 HỆ THỐNG CỦA TA (phía server)
┌─────────────────────────────────┐                         ┌──────────────────────────────────────┐
│ ┌─────────┐                     │                         │                    ┌──────────────┐  │
│ │Browser 1│──┐                  │                         │                ┌──▶│ Web App #1   │  │
│ │[cache]  │  │   ┌───────────┐  │       INTERNET          │ ┌────────────┐ │   └──────────────┘  │
│ └─────────┘  ├──▶│  PROXY    │──┼────────────────────────▶│ │  REVERSE   │─┼──▶┌──────────────┐  │
│ ┌─────────┐  │   │  SERVER   │  │                         │ │  PROXY     │ │   │ Web App #2   │  │
│ │Browser 2│──┤   │ [cache]   │  │                         │ │ [cache]    │ │   └──────────────┘  │
│ │[cache]  │  │   └───────────┘  │                         │ └────────────┘ │   ┌──────────────┐  │
│ └─────────┘  │                  │                         │                └──▶│ Web App #3   │  │
│ ┌─────────┐  │                  │                         │                    └──────────────┘  │
│ │Browser 3│──┘                  │                         │                                      │
│ │[cache]  │                     │                         │                                      │
│ └─────────┘                     │                         │                                      │
└─────────────────────────────────┘                         └──────────────────────────────────────┘
   PRIVATE      PUBLIC (shared)                                  PRIVATE
```

### Proxy Server (gần phía client)

- Nằm **gần client**.
- **Nhiều browser** cùng truy cập một ứng dụng thì **đều đi qua proxy này**.
- Ví dụ: ở **văn phòng**, khi bạn truy cập internet, **mọi request đi đến proxy server trước**, rồi proxy **gửi tiếp** đến web application trên internet.
- 👉 Proxy **có thể cache mọi response** từ web application.

### Reverse Proxy (gần phía hệ thống)

- Nằm **rất gần hệ thống**.
- Gọi là **"reverse" proxy** vì **phía sau nó có nhiều instance** của web application (khi đã **scale**).
- **Mọi request đến reverse proxy trước**, rồi mới được **chuyển đến instance web app phù hợp**.
- 👉 Reverse proxy là **một nơi khác để cache mọi static data**.

> 📌 **Reverse proxy là thành phần nội bộ** của hệ thống. Ta **có thể không host static content trên web application**, mà **host luôn trên reverse proxy**. Khi đó **reverse proxy chịu trách nhiệm đặt các cache header**.

## Public Cache và Private Cache

| Cache | Loại | Lý do |
|------|-----|------|
| **Browser cache** | 🔒 **Private** | Chỉ phục vụ một user |
| **Reverse proxy** | 🔒 **Private** | Nội bộ hệ thống của ta |
| **Proxy server** | 🌐 **Public** | **Dữ liệu của bất kỳ user nào** cũng có thể được cache ở đây, và **công khai với mọi người có quyền truy cập proxy**. Ví dụ: **quản trị viên proxy** có thể **xem cache** và biết **mọi request/response** đã được cache từ nhiều browser |

---

# PHẦN 2: Làm sao biết cái gì nên cache?

## 1. Dựa vào HTTP method

| HTTP Method | Có cache? | Lý do |
|------------|:--------:|------|
| **GET** | ✅ **Ứng viên tốt** | Là **request đọc** |
| **POST** | ❌ | **Sửa dữ liệu** |
| **PUT** | ❌ | **Sửa dữ liệu** |
| **DELETE** | ❌ | **Sửa dữ liệu** |

⚠️ **Không phải GET nào cũng nên cache**:
- GET trả về **dữ liệu thay đổi rất thường xuyên** thì **không nên cache**.
- GET trả về **nội dung tĩnh ít thay đổi** (ví dụ **logo**, **image**) thì **nên cache**.

👉 Vậy browser hay proxy **phân biệt** GET nào nên cache, GET nào không, bằng cách nào? Câu trả lời là **HTTP header** do **web application server đặt**.

## 2. Header `Cache-Control`

Khi web application **gửi response**, nó có thể đặt header **`Cache-Control`**. Header này cho các **cache trung gian** (reverse proxy, proxy server, browser) biết **2 điều quan trọng**:

1. **Có nên cache** response hay không
2. Nếu cache thì **cache trong bao lâu**

Các cache trung gian **dựa vào header này** để **cache hoặc không cache**, và cả **khi nào hết hạn (expire)** cache.

### Các giá trị của `Cache-Control`

| Giá trị | Ý nghĩa | Lưu ý |
|--------|--------|------|
| **`no-cache`** | **ĐƯỢC cache**, nhưng **KHÔNG được dùng** bản cache **trước khi kiểm tra lại (validate) với origin server** | ⚠️ **Dễ hiểu nhầm**: nghe như "không cache", nhưng **thực ra vẫn cache**, chỉ là **phải validate mỗi lần trước khi dùng** |
| **`must-revalidate`** | Giống `no-cache`, nhưng **chỉ phải validate SAU KHI `max-age` đã hết** | Còn trong `max-age` thì dùng thoải mái |
| **`no-store`** | **TUYỆT ĐỐI KHÔNG cache** | ✅ **Rõ ràng, không mơ hồ** như `no-cache` hay `must-revalidate` |
| **`public`** | **Bất kỳ public cache trung gian nào** cũng **được cache** | ⚠️ **Không phải header bảo mật**. Chỉ cho biết object **hữu ích cho nhiều user** |
| **`private`** | **Chỉ private cache** (browser) được cache | Dùng cho dữ liệu **chỉ hữu ích cho một user** |
| **`max-age=<giây>`** | **Cache bao lâu**: client, proxy hoặc reverse proxy **được giữ trong bao lâu** | Rất hữu ích |

### `public` và `private`: khi nào dùng?

| | **`public`** | **`private`** |
|-|-------------|--------------|
| **Dùng cho** | Object **được nhiều user dùng** | Object **chỉ hữu ích cho một user** |
| **Ví dụ** | Logo công ty, CSS/JS chung | **Ảnh profile** của một user |
| **Lý do** | Public/shared cache giúp **nhiều user không phải gọi origin server lặp đi lặp lại** | **Không có lý do** để public cache lưu thứ chỉ một người dùng |

### Ví dụ header

```http
# Logo, dùng chung, ít đổi → cache 1 ngày ở mọi nơi
Cache-Control: public, max-age=86400

# Ảnh profile, riêng 1 user → chỉ browser cache
Cache-Control: private, max-age=3600

# Cache nhưng phải hỏi lại server mỗi lần trước khi dùng
Cache-Control: no-cache

# Cache 1 giờ, hết hạn thì BẮT BUỘC hỏi lại server
Cache-Control: max-age=3600, must-revalidate

# Dữ liệu nhạy cảm → KHÔNG cache bất cứ đâu
Cache-Control: no-store
```

---

# PHẦN 3: ETag, phiên bản của tài nguyên

## ETag là gì?

- **ETag** là **một dạng "phiên bản" (version)** gắn với **một tài nguyên (resource)**.
- Ví dụ: một **image** trên web app được gán **ETag = "version 1"**.
  - *(Giá trị ETag thực tế **trông khác** một chút, thường là chuỗi hash. Ở đây gọi là "version 1" cho dễ hiểu.)*
- Kết hợp với **`Cache-Control: no-cache`** để **bắt buộc kiểm tra ETag**: mỗi lần **trước khi dùng** tài nguyên đã cache, browser **phải validate** với web app.

## Luồng hoạt động

### Kịch bản 1: Tài nguyên chưa đổi, nên dùng cache

```
Browser cache: image [ETag: v1]

Browser ──── "Tôi có image, ETag = v1, dùng được không?" ────▶ Web App
                                                               (bản mới nhất: v1)
Browser ◀─── "ETag mới nhất vẫn là v1" ────────────────────── Web App

→ ETag khớp (v1 = v1) → ✅ DÙNG IMAGE TRONG CACHE
```

1. Do có `no-cache`, **mỗi lần trước khi dùng** image đã cache, browser **validate với web app**, **kèm theo ETag** (v1).
2. Web app **so sánh ETag**: bản mới nhất **cũng là v1**, nên trả lời **"dùng được"**.
3. Browser thấy **ETag mới nhất ở server = ETag mình có**, nên **dùng image trong cache**.

### Kịch bản 2: Tài nguyên đã đổi, nên tải lại

```
Web App cập nhật image → ETag: v2

Browser cache: image [ETag: v1]

Browser ──── "Tôi có image, ETag = v1" ─────────────────────▶ Web App
                                                               (bản mới nhất: v2)
Browser ◀─── image MỚI + ETag: v2 ─────────────────────────── Web App

→ ETag KHÔNG khớp (v1 ≠ v2) → ⬇️ TẢI LẠI image, lưu vào cache với ETag: v2
```

1. Web app **thay image** và gán **ETag = v2**.
2. Lần sau browser vào trang và cần load image, nó thấy **ETag ở web app là v2**, còn **trong cache là v1**.
3. Browser biết **hai phiên bản không khớp**.
4. Browser **tải lại image** từ web app và **lưu vào browser cache với ETag v2**.

### Khi nào browser tiếp tục dùng cache?

Browser **tiếp tục dùng image trong cache** chừng nào:
- **ETag trên web app vẫn là v2**, **hoặc**
- **`max-age` của image chưa hết hạn**.

### Chi tiết kỹ thuật (bổ sung)

Trong HTTP thực tế, luồng này dùng header **`If-None-Match`** và mã **`304 Not Modified`**:

```http
# Lần đầu: server trả image + ETag
HTTP/1.1 200 OK
Cache-Control: no-cache
ETag: "a1b2c3"
<image bytes>

# Lần sau: browser gửi ETag đang có
GET /logo.png
If-None-Match: "a1b2c3"

# → Chưa đổi: KHÔNG gửi lại body, tiết kiệm băng thông
HTTP/1.1 304 Not Modified

# → Đã đổi: gửi image mới + ETag mới
HTTP/1.1 200 OK
ETag: "d4e5f6"
<new image bytes>
```

👉 Lợi ích: khi tài nguyên **chưa đổi**, server **chỉ trả `304` không có body**, nên **không phải truyền lại cả file**.

---

## Bảng tổng hợp

| Khái niệm | Ý chính |
|----------|--------|
| **Proxy server** | Gần client, **public cache** (dùng chung cho nhiều user, admin xem được) |
| **Reverse proxy** | Gần hệ thống, **private cache**. Có thể **host static content** và **đặt cache header** |
| **Browser cache** | **Private cache** |
| **GET** | Ứng viên cache. **POST/PUT/DELETE thì không** |
| **`no-cache`** | Cache được, nhưng **validate mỗi lần** trước khi dùng |
| **`must-revalidate`** | Validate **sau khi `max-age` hết** |
| **`no-store`** | **Tuyệt đối không cache** |
| **`public` / `private`** | Dùng chung nhiều user / chỉ một user (**không phải bảo mật**) |
| **`max-age`** | Cache **bao lâu** |
| **ETag** | **Phiên bản** của tài nguyên. Khớp thì dùng cache, khác thì tải lại |

---

## Tóm tắt

```
Static Data Caching (HTTP Caching)
│
├── Cache ở đâu?
│     ├── Browser       → PRIVATE
│     ├── Proxy server  → PUBLIC (gần client, nhiều browser dùng chung)
│     └── Reverse proxy → PRIVATE (gần hệ thống, có thể host static + đặt header)
│
├── Cái gì cache?
│     ├── GET → ứng viên (POST/PUT/DELETE: không)
│     └── Nhưng chỉ GET trả nội dung ÍT ĐỔI (logo, image...)
│
├── Cache-Control header (do server đặt)
│     ├── no-cache        → cache, nhưng validate MỖI LẦN trước khi dùng
│     ├── must-revalidate → validate SAU KHI max-age hết
│     ├── no-store        → TUYỆT ĐỐI không cache
│     ├── public / private→ nhiều user / một user (KHÔNG phải bảo mật)
│     └── max-age         → cache bao lâu
│
└── ETag = phiên bản tài nguyên (+ no-cache để bắt buộc kiểm tra)
      ├── ETag khớp → dùng cache (304 Not Modified)
      └── ETag khác → tải lại, lưu ETag mới
```

> 💡 **Ý chính:** Static data được cache qua **HTTP caching** ở **3 nơi**: **browser** (private), **proxy server** gần client (public, dùng chung), và **reverse proxy** gần hệ thống (private). **Chỉ request GET** với **nội dung ít thay đổi** mới nên cache. **Server điều khiển** việc cache bằng header **`Cache-Control`**: `no-cache` (cache nhưng phải kiểm tra lại mỗi lần, **dễ hiểu nhầm**), `must-revalidate`, `no-store` (tuyệt đối không cache), `public`/`private`, và `max-age`. **ETag** đóng vai trò **phiên bản** của tài nguyên: nếu khớp thì dùng bản cache, nếu khác thì tải bản mới.
