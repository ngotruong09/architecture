# Bài 16: CDN (Content Delivery Network)

> [Bài 03](03-web-platform-products-roadmap.md) nhắc tới **content distribution qua CDN**, [bài 14](14-web-front-end-on-cloud.md) giới thiệu **CDN có sẵn trên cloud**. Bài này giải thích **vì sao static data là thách thức lớn**, và **CDN giải quyết nó thế nào**: cache hit, cache miss, persistent connection, và giảm tải cho backend.

---

## 1. User truyền STATIC hay DYNAMIC data nhiều hơn?

Giả sử một user truy cập **hệ thống e-commerce online**. Dữ liệu nào **được truyền nhiều nhất**?

### Hành trình của user

![Hành trình mua sắm: nhiều trang static, ít trang dynamic](images/16-01-shopping-journey.png)

<sub>Nguồn Mermaid: [images/16-01-shopping-journey.mmd](images/16-01-shopping-journey.mmd)</sub>

1. User vào **homepage**.
2. User **tìm sản phẩm**, **duyệt qua rất nhiều sản phẩm**, có khi **mất 5 phút** để chọn, sau khi đã xem **nhiều sản phẩm**.
3. **Chỉ khi đó** user mới **mua sản phẩm**.

→ **Số trang** user xem **để chọn sản phẩm** **nhiều hơn rất rất nhiều** so với **số trang** xem **để mua**.

### Hai lý do static data áp đảo

| Yếu tố | Static data | Dynamic data |
|---|---|---|
| **Số lượt tương tác** | **Nhiều hơn rất nhiều** | Ít hơn |
| **Kích thước dữ liệu** | **Lớn hơn rất rất nhiều** | Nhỏ hơn |
| **Tổng lượng dữ liệu truyền** | **Nhiều hơn rất rất nhiều** | Ít hơn |

- Lượng dữ liệu truyền cho **static data nhiều hơn hẳn** dynamic data, **vì cả hai lý do**: **số lượt tương tác** với static data và **kích thước** của static data.

---

## 2. Bài toán: static data + KHOẢNG CÁCH VẬT LÝ

![Latency cao khi truy cập xuyên lục địa](images/16-02-cross-continent-latency.png)

<sub>Nguồn Mermaid: [images/16-02-cross-continent-latency.mmd](images/16-02-cross-continent-latency.mmd)</sub>

- Bản thân việc **truyền static data** đã là **thách thức lớn**.
- Cộng thêm **khoảng cách vật lý** → vấn đề **lớn hơn rất rất nhiều**.
- Giả sử hệ thống **đặt ở châu Á**, user **kết nối trực tiếp** tới hệ thống. **Không có CDN** thì request **đi qua internet** tới hệ thống.
- → **Latency user phải chịu** **rất cao**, vì dữ liệu phải **đi xuyên lục địa**.

> **Giải pháp: dùng CDN.**

---

## 3. CDN là gì?

![Mạng CDN với edge server và origin server](images/16-03-cdn-network.png)

<sub>Nguồn Mermaid: [images/16-03-cdn-network.mmd](images/16-03-cdn-network.mmd)</sub>

- CDN về cơ bản có **rất nhiều server** đặt **ở mỗi châu lục** và **nhiều quốc gia**.
- **Nhiệm vụ** của các server này: **cache mọi dữ liệu đi ra từ origin server**, **với điều kiện dữ liệu đó cacheable**.
- **Static data** thì **phần lớn là cacheable**.

---

## 4. Cache MISS và cache HIT

### Cache miss: user đầu tiên

![CDN cache miss](images/16-04-cdn-cache-miss.png)

<sub>Nguồn Mermaid: [images/16-04-cdn-cache-miss.mmd](images/16-04-cdn-cache-miss.mmd)</sub>

- User **duyệt catalog**, xem **một sản phẩm**, mà **ảnh sản phẩm chưa có** trên **CDN cache server**.
- → CDN **gửi request tới origin server** (hệ thống của ta), **lấy ảnh**, và user **tải ảnh từ server local**.
- Đây là **cache miss**: user **vẫn chịu nhiều latency**, vì phải **chờ CDN server tải ảnh từ origin server trước**.

### Cache hit: user sau

![CDN cache hit](images/16-05-cdn-cache-hit.png)

<sub>Nguồn Mermaid: [images/16-05-cdn-cache-hit.mmd](images/16-05-cdn-cache-hit.mmd)</sub>

- **Một lúc sau**, **user khác** đến, xem **cùng sản phẩm**, cần **cùng ảnh**.
- Nếu user này **ở Bắc Mỹ**, ảnh sẽ **đến từ CDN server local**, nơi **đã cache sẵn ảnh**. Đây là **cache hit**.
- → Với **cache hit**, latency được **giảm tối thiểu**.

---

## 5. Ngay cả khi cache MISS, CDN vẫn tối ưu: PERSISTENT CONNECTION

Điểm **rất thú vị**: kể cả khi **cache miss**, CDN **vẫn tối ưu được một phần**, vì CDN server ở **Bắc Mỹ** khi tải ảnh từ server ở **châu Á** sẽ **dùng persistent connection**.

![Persistent connection giữa CDN và origin](images/16-06-persistent-connection.png)

<sub>Nguồn Mermaid: [images/16-06-persistent-connection.mmd](images/16-06-persistent-connection.mmd)</sub>

1. CDN server tải **ảnh sản phẩm 1** từ origin server → phải **tạo connection**, tức **một TCP connection**.
2. Tải xong ảnh sản phẩm 1, vì đây là **persistent connection** nên nó **vẫn được giữ**, **không bị đóng**.
3. Lần sau, **user khác** xem **ảnh sản phẩm 2**, mà ảnh này **chưa có trên CDN**.
4. Nếu connection **vẫn còn sống**, ví dụ mới **vài giây** kể từ khi CDN tải ảnh sản phẩm 1, CDN sẽ **dùng lại persistent connection này**, **không tạo connection mới**.
5. → **Tiết kiệm round trip** để **tạo TCP connection**. Dùng connection có sẵn, **CDN** tải **ảnh sản phẩm 2**.

> 🎯 Vậy **kể cả khi cache miss**, CDN **vẫn có tối ưu**: ảnh được tải **rất nhanh** nhờ **persistent connection có sẵn**.

> Xem thêm: [network latency](../system-performance/08-network-latency.md), [các cách giảm network latency (persistent connection)](../system-performance/09-network-latency-approaches.md).

---

## 6. CDN giảm tải cho backend

![Giảm tải origin nhờ CDN](images/16-07-origin-offload.png)

<sub>Nguồn Mermaid: [images/16-07-origin-offload.mmd](images/16-07-origin-offload.mmd)</sub>

- Mỗi khi **cache hit**, user **không phải truy cập origin server**. Dữ liệu đến từ **edge server**, tức **CDN server**.
- → **Tải trên origin server giảm**, vì **nếu không có CDN** thì user **đã phải truy cập origin server**.

---

## 7. Tổng kết lợi ích của CDN

| Lợi ích | Cơ chế |
|---|---|
| **Giảm latency tối đa** khi **cache hit** | Dữ liệu trả từ **edge server gần user** |
| **Vẫn tối ưu** khi **cache miss** | CDN dùng **persistent connection** tới origin → **bỏ được round trip tạo TCP connection** |
| **Giảm tải backend** | Cache hit → **không chạm tới origin server** |

> 🎯 CDN **giải quyết rất tốt** bài toán **phân phối static content** cho **khách hàng toàn cầu**.

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Con số tham khảo:** round-trip time (RTT) **châu Á ⇄ Bắc Mỹ** thường cỡ **150–250 ms**. Một kết nối HTTPS mới cần **TCP handshake (1 RTT)** + **TLS handshake** (1 RTT với **TLS 1.3**, 2 RTT với TLS 1.2), tức **0,3–0,75 giây** trước khi byte đầu tiên được gửi. Persistent connection giữa edge và origin bỏ được **cả TCP lẫn TLS handshake**, nên lợi ích còn **lớn hơn** bài giảng nêu. Ngoài ra, user cũng chỉ phải **handshake với edge gần mình** (RTT vài ms) chứ không phải với origin ở châu lục khác.
>
> **Các kỹ thuật CDN khác:**
>
> | Kỹ thuật | Ý nghĩa |
> |---|---|
> | **Anycast + DNS định tuyến** | User được đưa tới **edge gần nhất** |
> | **Mạng backbone riêng** | Edge → origin đi qua **mạng riêng tối ưu** của nhà cung cấp thay vì internet công cộng |
> | **Tiered cache / Origin Shield** | Một lớp cache trung gian: nhiều edge cùng miss chỉ tạo **một request** về origin |
> | **Request collapsing** | Nhiều request cùng lúc cho **cùng object đang miss** được gộp làm **một** (tránh thundering herd) |
> | **TTL, Cache-Control, purge/invalidation** | Điều khiển **cache bao lâu** và **xóa cache** khi nội dung đổi. Kết hợp **tên file kèm hash** (xem [bài 11](11-jetty-spring-in-architecture.md)) |
> | **Bảo mật ở edge** | **Chống DDoS**, **WAF**, **TLS termination** ngay tại edge |
> | **Edge compute** | Chạy code ngay tại edge: **Cloudflare Workers**, **CloudFront Functions / Lambda@Edge**, **Fastly Compute** |
>
> **Chỉ số cần theo dõi:** **cache hit ratio** (với static content nên đạt **>90%**), **origin offload** (tỉ lệ byte không phải lấy từ origin), **TTFB** theo từng khu vực.
>
> Nhà cung cấp phổ biến: **Akamai**, **Cloudflare**, **Fastly**, **AWS CloudFront**, **Google Cloud CDN**, **Azure Front Door**.

---

## 💡 Ý chính

> - Trên hệ thống e-commerce, user xem **rất nhiều trang** để **chọn sản phẩm** (có khi 5 phút), nhưng **ít trang** để **mua**. **Static data** áp đảo cả về **số lượt tương tác** lẫn **kích thước** → **lượng dữ liệu truyền** cho static data **lớn hơn rất nhiều** dynamic data.
> - Cộng thêm **khoảng cách vật lý** (hệ thống ở châu Á, user ở Bắc Mỹ, dữ liệu **xuyên lục địa**) → **latency rất cao**. **Giải pháp: CDN**.
> - **CDN** có **rất nhiều server** ở **mỗi châu lục, nhiều quốc gia**, **cache dữ liệu cacheable** từ **origin server**. Static data **phần lớn cacheable**.
> - **Cache miss**: CDN phải **lấy từ origin** trước → user **vẫn chịu nhiều latency**. **Cache hit**: dữ liệu từ **CDN local** → **latency tối thiểu**.
> - **Kể cả cache miss vẫn có tối ưu**: CDN giữ **persistent connection** tới origin, lần miss sau **dùng lại connection**, **tiết kiệm round trip tạo TCP connection**.
> - **Giảm tải backend**: cache hit thì **không chạm tới origin server**.
> - → CDN **giải quyết rất tốt** bài toán **phân phối static content cho khách hàng toàn cầu**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "will browse through **lot of** products" / "it has **lot of service** present" | **a lot of** products / **a lot of servers** present | Thiếu mạo từ; nghe nhầm "servers" thành "service" |
| "and maybe **we'll** take five minutes" | and **may** take five minutes | Nghe nhầm |
| "**and then only** the user will go for buying" | **only then** will the user go for buying | Văn nói Ấn Độ |
| "**If we see that** the number of pages…" | **If we look at** the number of pages… | Dùng từ chưa đúng |
| "if we look at **what is the size** of static data" | if we look at **the size** of static data | Thừa |
| "we will find that **dynamic data size** is far, far larger than dynamic data size" | we will find that **static data size** is far, far larger than dynamic data size | **Nói nhầm**: ngữ cảnh rõ ràng là static lớn hơn dynamic |
| "the number of **interaction** user has" | the number of **interactions** the user has | Sai số ít/nhiều |
| "**and this is actually a CDN network, but if it is not there**" | (diễn giải): **without** the CDN network | Lời chỉ vào hình |
| "**and provided** that data is cacheable" | **provided** that data is cacheable | Thừa "and" |
| "in case of a **cash miss**" | **cache miss** | Nghe nhầm |
| "**it will stay, it will not be closed**" | it will stay open | Lặp |
| "**Next time user comes, some other user** is looking for" | Next time, **another user** is looking for | Nói vấp |
| "**assuming that there have been just few seconds, CDN has downloaded** product one image" | assuming it has been **just a few seconds since the CDN downloaded** the product one image | Nói vấp, thiếu từ |
| "**user will download... Not user, CDN will download product to image**" | **the CDN will download the product two image** | Nói nhầm rồi tự sửa; nghe nhầm "two" thành "to" |
| "**then** the load on the origin server is reduced" | **so** the load on the origin server is reduced | Dùng sai liên từ |
