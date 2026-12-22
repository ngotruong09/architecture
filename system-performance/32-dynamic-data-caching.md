# Dynamic Data Caching: Exclusive Cache và Shared Cache

## 2 cách cache dynamic data

| # | Cách | Ý tưởng |
|---|-----|--------|
| 1 | **Exclusive Cache** (cache riêng) | **Mỗi node tự cache** trong memory của nó |
| 2 | **Shared Cache** (cache dùng chung) | **Đưa việc cache ra một thành phần bên ngoài**, dùng chung cho mọi node |

---

## Dynamic data cần cache ở đâu?

| Nơi | Cache gì | Ví dụ |
|-----|---------|------|
| **Services** | Dữ liệu **lấy từ database**, **ít thay đổi** và **được truy cập thường xuyên** | Dữ liệu danh mục, cấu hình... |
| **Web Application** | Dữ liệu user đã **lấy về tận từ database** | **User profile**: user có thể **hỏi lại sau 2 phút**. Nếu đã cache trong web app thì **hiệu năng tăng** |

### Dynamic data "dynamic" đến mức nào?

- Một số dynamic data **không thực sự "động" lắm**, và **chính vì vậy mới cache được**.
- Gọi là **dynamic** vì **luôn có khả năng thay đổi**.

| **Static data** | **Dynamic data** (vẫn cache được) |
|----------------|---------------------------------|
| JavaScript, image, CSS | Dữ liệu trong **database**, ví dụ **user profile** |
| **Chỉ đổi khi release phiên bản phần mềm mới** | **Có thể đổi bất cứ lúc nào**: user **thêm địa chỉ thanh toán mới**, **đổi thông tin liên hệ**... |
| | Nhưng **cũng có thể giữ nguyên** trong **một khoảng thời gian**, nên **cache được** |

---

# 1. EXCLUSIVE CACHE (cache riêng theo node)

## Cơ chế

![Exclusive cache không routing gây trùng dữ liệu](images/32-01-exclusive-cache-no-routing.png)

<sub>Nguồn Mermaid: [images/32-01-exclusive-cache-no-routing.mmd](images/32-01-exclusive-cache-no-routing.mmd)</sub>

- Cache **theo từng node**.
- Ví dụ: web application lấy dữ liệu từ services, và **mỗi instance tự cache** dữ liệu đó **trong memory của chính nó**.
- Cache **nằm bên trong instance**, **không ở bên ngoài**.
- Lần sau instance cần dữ liệu đó thì **lấy từ cache của mình**, **không gọi service**.

## Cách 1a: Exclusive Cache KHÔNG routing

- Request của user **không được định tuyến** đến instance cụ thể nào, mà **có thể đi đến bất kỳ instance nào**.
- **Instance nào cũng cache** dữ liệu mà nó cần.
- **Không cần routing thông minh** mà vẫn **hoạt động được**.

### Nhược điểm: trùng lặp dữ liệu

![Dữ liệu bị cache trùng ở nhiều node](images/32-02-exclusive-cache-duplication.png)

<sub>Nguồn Mermaid: [images/32-02-exclusive-cache-duplication.mmd](images/32-02-exclusive-cache-duplication.mmd)</sub>

- Request của user đến **node 1**, lấy dữ liệu và **cache ở node 1**.
- Lần sau, **cùng request, cùng dữ liệu** lại đến **node khác**, nơi **chưa có dữ liệu** đó, nên node này **cũng cache dữ liệu đó**.
- Khi dữ liệu **đã được nạp vào hầu hết các cache**, cache mới **thực sự hiệu quả**: request đến **instance nào** cũng **lấy được từ cache nội bộ** của node đó.

> ⚠️ **Nhược điểm duy nhất:** **tạo dữ liệu trùng lặp** trong cache.

### Khi nào dùng?

> ✅ **Phù hợp với tập dữ liệu NHỎ.** Ví dụ: **bảng quy đổi tiền tệ (currency conversion table)**, dữ liệu nhỏ, nên **cache trên mọi node cũng không sao**.

## Cách 1b: Exclusive Cache CÓ routing thông minh (Sticky routing)

![Routing theo cookie về đúng node](images/32-03-sticky-routing-cookie.png)

<sub>Nguồn Mermaid: [images/32-03-sticky-routing-cookie.mmd](images/32-03-sticky-routing-cookie.mmd)</sub>

- Ví dụ: lấy **user profile** của một user, và request đó **đi vào node 1**, nên profile **đang nằm ở node 1**.
- **Lưu cookie trên browser** để biết **lần trước user kết nối đến node nào**.
- Lần sau user hỏi lại profile thì **chuyển hướng user về đúng node đó**.
- Nếu dữ liệu **có trong cache** thì **phục vụ ngay từ cache**.
- 👉 **Loại bỏ được dữ liệu trùng lặp**, nhưng **cần routing đến node cụ thể**.

> 📌 Cách này có **nhược điểm về scalability** (sẽ bàn ở phần **Scalability**). Nhưng **chỉ xét về performance** thì **nó hoạt động tốt**.

### Khi nào dùng?

> ✅ **Phù hợp với tập dữ liệu LỚN**, ví dụ **user profile** khi hệ thống có **rất, rất nhiều user**. **Không thể** nhân bản dữ liệu đó lên **mọi node**, nên **phải routing thông minh**.

- Đây chính là cách **Session cache** hoạt động: **session cache thường lưu user profile data**.
- Dữ liệu **rất lớn**, nhưng **vẫn cache được** và **lấy ra được** nhờ **routing thông minh**.

## Ưu điểm chung của Exclusive Cache

> ⚡ **Rất nhanh**, vì **cache nằm bên trong node**. Request đến node, dữ liệu **đã có trong cache** thì **lấy ngay từ memory của node** và **trả response**, **không có network hop**.

---

# 2. SHARED CACHE (cache dùng chung)

## Cơ chế

![Shared cache bên ngoài](images/32-04-shared-cache.png)

<sub>Nguồn Mermaid: [images/32-04-shared-cache.mmd](images/32-04-shared-cache.mmd)</sub>

- **Đưa việc cache ra (externalize)** một **thành phần bên ngoài**.
- Gọi là **shared cache** vì **nhiều node dùng chung** cache này.

## Nhược điểm

- So với exclusive cache, **mọi dữ liệu cache đều phải lấy từ thành phần bên ngoài**.
- Nên **thêm một network hop**, tức **thêm vài mili giây**.
- 👉 Nếu **chấp nhận trả chi phí này** thì shared cache có **rất nhiều ưu điểm**.

## Ưu điểm

| # | Ưu điểm | Giải thích |
|---|--------|-----------|
| 1 | **Không cần routing thông minh** | Vì **thực ra chỉ có MỘT cache** |
| 2 | **Không trùng lặp dữ liệu** | Vì **chỉ có MỘT cache** |
| 3 | **Dễ scale out** | Nếu **cần cache rất nhiều dữ liệu** và cache **cần mở rộng**, thì **trách nhiệm scale do chính cache đảm nhận** *(bàn kỹ ở phần Scalability)* |
| 4 | **Cache được lượng dữ liệu khổng lồ** | Dùng được cho **tập dữ liệu rất lớn** |

## Ví dụ công cụ

| Công cụ | Đặc điểm |
|--------|---------|
| **Memcached** | Dùng được làm **shared cache** |
| **Redis** | Dùng được làm **shared cache** |

👉 Chúng **rất hữu ích** vì:
- **Cluster rất dễ**,
- **Tự lo yêu cầu scaling**,
- **Cache được lượng dữ liệu khổng lồ**.

---

## So sánh tổng hợp

| Tiêu chí | **Exclusive (không routing)** | **Exclusive (có routing)** | **Shared Cache** |
|---------|:---------------------------:|:-------------------------:|:---------------:|
| **Vị trí cache** | Trong memory **mỗi node** | Trong memory **mỗi node** | **Thành phần bên ngoài** |
| **Tốc độ** | ⚡ **Rất nhanh** (không network hop) | ⚡ **Rất nhanh** | 🐢 **+1 network hop** (vài ms) |
| **Routing thông minh** | ❌ Không cần | ✅ **Cần** (cookie, sticky) | ❌ Không cần |
| **Trùng lặp dữ liệu** | 🔴 **Có** | 🟢 Không | 🟢 **Không** |
| **Kích thước dữ liệu** | **Nhỏ** | **Lớn** | **Rất lớn** |
| **Scale** | | ⚠️ Có nhược điểm (bàn ở Scalability) | ✅ **Dễ scale out**, cache tự lo |
| **Ví dụ** | **Bảng quy đổi tiền tệ** | **Session cache** (user profile) | **Redis**, **Memcached** |

---

## Tóm tắt

![Tóm tắt Dynamic Data Caching](images/32-05-dynamic-caching-summary.png)

<sub>Nguồn Mermaid: [images/32-05-dynamic-caching-summary.mmd](images/32-05-dynamic-caching-summary.mmd)</sub>

> 💡 **Ý chính:** Dynamic data (dữ liệu có thể đổi nhưng giữ nguyên đủ lâu) được cache ở **services** và **web app** theo **2 cách**. **Exclusive cache**: mỗi node cache trong memory riêng, **nhanh nhất** vì không qua mạng. Nếu **không routing** thì sẽ **trùng dữ liệu**, chỉ hợp với **dữ liệu nhỏ** (bảng quy đổi tiền tệ). Nếu **có routing** (dùng cookie để đưa user về đúng node) thì hợp với **dữ liệu lớn** như **session cache**. **Shared cache** (Redis, Memcached) **tốn thêm một network hop**, nhưng **không cần routing**, **không trùng dữ liệu**, **dễ scale** và **chứa được lượng dữ liệu khổng lồ**. Là kiến trúc sư, khi nghĩ đến **object caching** thì hãy nhớ có **2 lựa chọn**: **exclusive** hoặc **shared**.
