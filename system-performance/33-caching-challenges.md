# Thách thức của Caching: không gian giới hạn và dữ liệu cũ

## 2 hạn chế nghiêm trọng của mọi chiến lược caching

| # | Hạn chế | Mô tả |
|---|--------|------|
| **1** | **Limited cache space** (không gian cache có hạn) | Kích thước cache **luôn bị giới hạn** |
| **2** | **Stale data / Cache inconsistency** (dữ liệu cũ, cache không nhất quán) | Dữ liệu trong cache **bị cũ**, nên cache **không nhất quán** với **nguồn chính (main source)** |

Trước khi bàn từng hạn chế, cần biết **cái gì làm cache hiệu quả** và **đo nó bằng gì**.

---

# Đo hiệu quả cache: Cache Hit Ratio

## Cache Hit và Cache Miss

| Thuật ngữ | Ý nghĩa |
|----------|--------|
| **Cache Hit** | Request **được phục vụ từ cache**, **không phải đi đến origin** (database, service...) |
| **Cache Miss** | Request **không có trong cache**, nên **phải đi đến origin** |

## Công thức

$$
\text{Cache Hit Ratio} = \frac{\text{Số Cache Hits}}{\text{Tổng số Requests}} = \frac{\text{Cache Hits}}{\text{Cache Hits} + \text{Cache Misses}}
$$

## Ý nghĩa

| Cache Hit Ratio | Ý nghĩa |
|:--------------:|--------|
| **Cao** ⬆️ | **Phục vụ được nhiều request từ cache**, nên **chiến lược caching hiệu quả** ✅ |
| **Thấp** ⬇️ | **Chiến lược caching không hiệu quả** ❌ |

> 📌 **Hai hạn chế dưới đây chính là thứ ảnh hưởng đến Cache Hit Ratio.**

---

# HẠN CHẾ 1: Limited Cache Space (không gian cache có hạn)

## Vì sao cache có hạn?

- Cache **dựa trên memory**, mà **memory không phải tài nguyên rẻ**.
- Dự án hay sản phẩm nào cũng có **rất nhiều dữ liệu**, và **chỉ lưu hiệu quả được trong database**, vì DB **lưu trên disk**, một **cách rẻ** để chứa lượng dữ liệu lớn.
- Ví dụ DB có **hàng terabyte dữ liệu**:
  - **Cache được không?** **Được**, nhưng phải **triển khai hàng terabyte cache**.
  - Nên **chi phí triển khai cực kỳ cao**.
- 👉 **Cache mọi thứ thường không hiệu quả về chi phí.** Luôn phải **quyết định cache gì và không cache gì**.

## Chiến lược 1: Chọn dữ liệu đúng tính chất

Dữ liệu **luôn nên cache** có **2 tính chất quan trọng**:

| # | Tính chất | Ý nghĩa |
|---|----------|--------|
| 1 | **Read-only** | **Ít thay đổi** |
| 2 | **Frequently accessed** | **Được truy cập thường xuyên** |

### Ví dụ: cache sản phẩm đang bán

| Loại sản phẩm | Ít thay đổi? | Truy cập nhiều? | Cache? |
|--------------|:-----------:|:--------------:|:-----:|
| **Hàng bán chậm** (slow moving items): ít người mua | ✅ Có, giữ nguyên **hàng tuần** | ❌ **Ít người xem** | ❌ **Không nên** |
| **Hàng tiêu dùng nhanh** (FMCG, Fast Moving Consumer Goods): bán rất thường xuyên | ✅ Có, giữ nguyên **lâu** | ✅ **Rất nhiều người xem** | ✅ **Nhất định nên** |

- Hàng bán chậm: **xét tính read-only thì hợp** để cache, nhưng vì **ít người truy cập**, nên **không nên cache**.
- Hàng tiêu dùng nhanh: **giữ nguyên lâu** **và** **truy cập rất thường xuyên**, nên **nhất định phải cache**.

## Chiến lược 2: Ưu tiên object NHỎ

- Ví dụ: muốn cache **10 object**, nhưng cache **chỉ chứa được 5 object**. Chọn **5 object nào**?
- 👉 **Chọn object chiếm ít không gian hơn.**

![Ưu tiên object nhỏ trong cache](images/33-01-small-vs-large-objects.png)

<sub>Nguồn Mermaid: [images/33-01-small-vs-large-objects.mmd](images/33-01-small-vs-large-objects.mmd)</sub>

| Lựa chọn | Kết quả |
|---------|--------|
| Cache **object nhỏ** | Thay vì 5, có thể **cache được ~7 object** |
| Cache **object rất lớn** | Thay vì 5, **chỉ cache được ~2–3 object** |

> 🔑 **Kích thước object** phải là **một phần của chiến lược caching**. **Luôn ưu tiên cache object nhỏ hơn object lớn.**

> 📌 Phải có các chiến lược này vì **không gian cache có hạn**. Nếu cache **vô hạn** thì **cache được mọi thứ**, nhưng **điều đó hiếm khi xảy ra**.

---

# HẠN CHẾ 2: Cache Invalidation / Cache Inconsistency

## Vấn đề

![Cache stale sau khi DB cập nhật](images/33-02-stale-cache.png)

<sub>Nguồn Mermaid: [images/33-02-stale-cache.mmd](images/33-02-stale-cache.mmd)</sub>

- Ta đã **cache dữ liệu** lấy từ database.
- Sau đó **dữ liệu trong DB thay đổi**, nhưng **cache vẫn giữ dữ liệu cũ**.
- Dữ liệu trong cache **đã cũ (stale)**, nên **cache không nhất quán** với DB.
- 👉 **Thách thức lớn:** **làm cache mất hiệu lực (invalidate)** như thế nào? **Xử lý stale data** ra sao?

Có **2 cách tiếp cận**:

---

## Cách 1: Update/Delete cache mỗi khi cập nhật nguồn

### Cơ chế

Mỗi khi **cập nhật giá trị trong DB** mà giá trị đó **cũng đang được cache**:

| Lựa chọn | Cách làm | Kết quả |
|---------|---------|--------|
| **(a) Update cache** | Sau khi update DB, **cập nhật luôn giá trị đó trong cache** | Cache có giá trị mới |
| **(b) Delete cache** | **Xóa** giá trị đó khỏi cache | Lần sau sẽ **cache miss**, nên **lấy lại** từ DB và **nạp lại vào cache** |

![Update hoặc delete cache khi cập nhật DB](images/33-03-update-or-delete-cache.png)

<sub>Nguồn Mermaid: [images/33-03-update-or-delete-cache.mmd](images/33-03-update-or-delete-cache.mmd)</sub>

### ✅ Ưu điểm

- **Dễ dàng tránh cache inconsistency**: **cập nhật nguồn** thì **đồng thời đổi luôn cache**.
- **Thời gian không nhất quán** được **giảm xuống mức tối thiểu**:
  - Vì **DB và cache là 2 hệ thống khác nhau**, có thể có **vài mili giây không nhất quán** giữa lúc update DB và lúc update cache.
  - Nhưng **cửa sổ không nhất quán** này **rất hẹp**.

### ❌ Nhược điểm

- **Chỉ làm được** khi **cache nằm trong tầm kiểm soát** của hệ thống, tức **cache thuộc về hệ thống của ta**.
- Nếu là **public cache** (như đã thấy ở **HTTP caching**), **nằm ngoài hệ thống** và **ngoài tầm kiểm soát**, thì **không có cách nào update hay delete** dữ liệu trong đó.

---

## Cách 2: Cache expiry bằng TTL (Time To Live)

### Cơ chế

- **Đặt giá trị TTL (Time To Live)** cho **mỗi dữ liệu được cache**.
- Đã thấy cách này ở **HTTP caching**: đặt **`max-age`** cho mỗi object.
- Nói chung gọi là **TTL**, và đây là cách dùng trong **object-based cache**.

| Loại cache | Cách đặt TTL |
|-----------|-------------|
| **HTTP caching** | Header **`Cache-Control: max-age`** |
| **Object cache** | **Giá trị TTL** |

👉 **Về bản chất là một**: đều **chỉ định thời gian sống** cho một dữ liệu.

### Đặc điểm của TTL

- TTL **được quyết định khi cache** và **cố định với dữ liệu đó**.
- Ví dụ TTL của một dữ liệu là **5 phút** thì **không đổi được**, **trừ khi xóa** object đó **khỏi cache**.
- TTL là **thuộc tính của dữ liệu khi được cache**: khi cache **nhận dữ liệu từ server**, nó **nhận kèm giá trị TTL**.
- TTL **rất giống `max-age`**: cho biết **dữ liệu được cache trong bao lâu**.

### ✅ Ưu điểm

- **Dùng được cả với public cache**, thứ mà Cách 1 không làm được.

### ❌ Nhược điểm: chọn TTL bao nhiêu?

- Phải **tự chọn một giá trị TTL tùy ý** cho mỗi dữ liệu.
- Giá trị đó **có thể quá cao** hoặc **quá thấp**, và **chỉ có thời gian mới trả lời được**.
- 👉 Có thể phải **điều chỉnh lại** nhiều lần.

#### TTL quá CAO, nên dữ liệu cũ lâu

![TTL quá cao gây stale](images/33-04-ttl-too-high.png)

<sub>Nguồn Mermaid: [images/33-04-ttl-too-high.mmd](images/33-04-ttl-too-high.mmd)</sub>

- Ví dụ: ban đầu đặt **TTL = 1 giờ**.
- Nhưng **tình hình thay đổi**: dữ liệu ở nguồn **giờ được cập nhật mỗi 5 phút**.
- 👉 TTL này dẫn đến **dữ liệu cũ khoảng 1 giờ − 5 phút ≈ 55 phút**.
- 🔴 **Dữ liệu thường xuyên không nhất quán** với nguồn.

#### TTL quá THẤP, nên cache hit ratio giảm

![TTL quá thấp gây gọi nguồn vô ích](images/33-05-ttl-too-low.png)

<sub>Nguồn Mermaid: [images/33-05-ttl-too-low.mmd](images/33-05-ttl-too-low.mmd)</sub>

- Ví dụ: dữ liệu **chỉ cập nhật mỗi 1 giờ**, nhưng **TTL = 5 phút**.
- **Cứ 5 phút** lại **gọi về nguồn**, dù **nguồn không hề thay đổi**.
- Cache được **cập nhật mỗi 5 phút** với **cùng một dữ liệu**.
- 🔴 **Cache hit giảm**: lẽ ra **chỉ gọi nguồn mỗi 1 giờ**, giờ lại **gọi mỗi 5 phút**.

#### Kết luận về TTL

| TTL | Vấn đề |
|-----|-------|
| **Quá cao** | 🔴 **Stale data**: dữ liệu cũ lâu, không nhất quán |
| **Quá thấp** | 🔴 **Cache hit ratio giảm**: gọi nguồn không cần thiết |
| **Tối ưu** | ✅ **Không quá cao, không quá thấp** |

- Phải **điều chỉnh tùy ý (arbitrary)** để **tìm giá trị TTL tối ưu**.
- Nếu **tìm được** và **làm việc được** với giá trị đó, thì TTL cho ta **cách kiểm soát dễ dàng cả public cache**.

---

## So sánh 2 cách xử lý Stale Data

| Tiêu chí | **Cách 1: Update/Delete cache** | **Cách 2: TTL (expiry)** |
|---------|-------------------------------|------------------------|
| **Cơ chế** | Update DB thì **đồng thời update/xóa cache** | Mỗi dữ liệu có **thời gian sống**, hết hạn thì **lấy lại** |
| **Cửa sổ không nhất quán** | 🟢 **Rất hẹp** (vài ms) | 🔴 **Có thể dài** (đến bằng TTL) |
| **Dùng với public cache** | ❌ **Không** (ngoài tầm kiểm soát) | ✅ **Có** |
| **Cần chọn tham số** | Không | ⚠️ **Phải chọn TTL tối ưu** (quá cao thì stale, quá thấp thì hit ratio thấp) |
| **Phù hợp** | **Cache nội bộ** (object cache, session cache...) | **Mọi cache**, **đặc biệt là public cache** (HTTP) |

> 🔑 **Cả 2 cách đều có hạn chế.** Luôn phải **xem xét kịch bản cụ thể** và **tìm sự đánh đổi (trade-off)** phù hợp khi xây dựng chiến lược caching.

---

## Tóm tắt

![Tóm tắt thách thức của Caching](images/33-06-caching-challenges-summary.png)

<sub>Nguồn Mermaid: [images/33-06-caching-challenges-summary.mmd](images/33-06-caching-challenges-summary.mmd)</sub>

> 💡 **Ý chính:** Hiệu quả của cache được đo bằng **Cache Hit Ratio**. Có **2 hạn chế** kéo tỷ lệ này xuống. **(1) Không gian cache có hạn**, vì memory đắt: chỉ cache dữ liệu **ít thay đổi và truy cập nhiều** (hàng bán chạy, không phải hàng bán chậm), và **ưu tiên object nhỏ**. **(2) Dữ liệu cũ**: có thể **update/xóa cache ngay khi update nguồn** (nhất quán gần như tức thì, nhưng **chỉ dùng được với cache mình kiểm soát**), hoặc **dùng TTL** (dùng được cả với **public cache**, nhưng phải **chọn TTL khéo**: quá cao thì dữ liệu cũ lâu, quá thấp thì cache hit giảm). Không có cách nào hoàn hảo, nên phải **cân nhắc trade-off theo từng kịch bản**.
