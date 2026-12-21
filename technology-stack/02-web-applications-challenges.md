# Bài 02: Web Applications: những thách thức đặc thù

> Lớp đầu tiên của [hệ thống tham chiếu](01-reference-system.md) mà ta xem xét là **web applications**, tức **phần front-end** của ứng dụng. Bài này nêu **phạm vi** của phần web, các **thách thức đặc thù** của web applications, và từ đó là **tiêu chí chọn sản phẩm** cho lớp này.

---

## 1. Phạm vi: chỉ quan tâm phía SERVER

```
   ┌────────────────────────── FRONT END ──────────────────────────┐
   │                                                               │
   │   ✗ User interface (giao diện)        ✓ SERVER SIDE           │
   │   ✗ Phần scripting (client-side)        của web application   │
   │     → KHÔNG đề cập                      → TRỌNG TÂM           │
   └───────────────────────────────────────────────────────────────┘
```

- Web applications là **phần front-end** của ứng dụng.
- Ta **chủ yếu quan tâm cách xây dựng phía server (server side)** của hệ thống.
- **Không** đi vào cách xây **giao diện người dùng (UI)**, **thậm chí cả phần scripting** cũng không.

---

## 2. Thách thức đặc thù của web applications

### Thách thức ① (quan trọng nhất): TẢI LỚN NHẤT hệ thống

```
        tải (request load)
          ▲
   WEB    │████████████████████████  ◄── MỌI request đều đi qua đây
          │
 SERVICES │██████████████            ◄── có thể có hoặc không đi xuống
          │
DATABASES │██████                    ◄── tải ÍT NHẤT
          └──────────────────────────►
       Càng đi xuống sâu trong hệ thống → tải GIẢM DẦN
```

- **Thách thức quan trọng nhất** mà mọi web application phải đối mặt: chúng **nhận lượng tải lớn nhất** mà hệ thống nhận được.
- **Càng đi xuống sâu** trong hệ thống, tải **giảm dần (progressively)**. Tải ở **databases** là **ít nhất**.
- Xét **thuần túy về lượng request**: **mọi request đều chạm tới web application**, còn request đó **có thể đi hoặc không đi** xuống backend.
- → Theo nghĩa đó, **tải trên web application** là **thách thức chính** mà web application phải xử lý.

#### Nhưng tải ít KHÔNG có nghĩa database "dễ sống"

| | Web applications | Databases |
|---|---|---|
| **Lượng tải** | **Lớn nhất** | **Ít nhất** |
| **Scale out** | Dễ hơn | **Rất khó scale out** |
| **Quản lý state** | Thường **không** quản lý state ở front-end, **đẩy (defer) state về backend** → **giảm bớt một phần gánh nặng** cho web application | **Quản lý state** ở đây |
| **Độ thách thức** | Thách thức chính là **lượng tải** | Thực ra **thách thức hơn nhiều**, vì khó scale out và phải quản lý state |

> Xem thêm: [stateless replication cho web app](../scalability/09-stateless-replication-web-app.md), [database replication](../scalability/11-database-replication.md), [database partitioning](../scalability/19-database-partitioning.md).

### Thách thức ②: Client ở XA, kết nối qua INTERNET

```
   Client của DATABASES  = SERVICES          ──► client CỤC BỘ (local)
   Client của SERVICES   = WEB APPLICATION   ──► client CỤC BỘ (local)
   Client của WEB APP    = NGƯỜI DÙNG        ──► KHÔNG cục bộ:
                                                 ở KHOẢNG CÁCH XA,
                                                 kết nối qua INTERNET
```

| Lớp | Client của lớp đó là ai? | Vị trí client |
|---|---|---|
| **Services** | **Web application** | **Cục bộ (local)** |
| **Databases** | **Services** | **Cục bộ (local)** |
| **Web applications** | **Client bên ngoài** (người dùng) | **Không cục bộ**: ở **khoảng cách xa**, kết nối **qua internet** |

> Xem thêm: [network latency](../system-performance/08-network-latency.md), [các cách giảm network latency](../system-performance/09-network-latency-approaches.md).

### Thách thức ③: Giao tiếp phải được BẢO MẬT

- Vì client kết nối qua internet, **giao tiếp phải được bảo mật (secured)**.

> Xem thêm: [SSL/TLS](../security/05-secure-communication-ssl-tls.md), [TLS termination trong thực tế](../security/12-tls-termination-in-practice.md).

---

## 3. Tiêu chí chọn sản phẩm cho web application

Đây là **những thách thức đặc thù** của web applications. Vì vậy, **mỗi khi chọn sản phẩm** cho web application, ta xem xét:

| Tiêu chí | Ứng với thách thức *(diễn giải thêm)* |
|---|---|
| **Phục vụ nội dung (serve content) hiệu quả** đến đâu? | Client ở xa, giao tiếp cần bảo mật |
| **Chịu được bao nhiêu tải**? | Tải lớn nhất hệ thống |

> Bài tiếp theo sẽ đi vào chi tiết **web applications**.

---

> **📝 Bổ sung, ngoài bài giảng: các kỹ thuật thường dùng để giải các thách thức trên**
>
> | Thách thức | Kỹ thuật / sản phẩm thường dùng |
> |---|---|
> | **Tải lớn nhất** | Web tier **stateless** để **scale out** dễ ([bài 09 scalability](../scalability/09-stateless-replication-web-app.md)); **load balancer** ([bài 24](../scalability/24-load-balancer-basics.md)); **auto scaling** ([bài 32](../scalability/32-auto-scaling.md)); web server dạng **event-driven / non-blocking** (Nginx) chịu được nhiều kết nối đồng thời |
> | **Client ở xa** | **CDN** đưa nội dung tĩnh lại gần người dùng; **HTTP caching** ([bài 31 performance](../system-performance/31-static-data-caching-http.md)); **nén** (gzip, Brotli); **HTTP/2, HTTP/3 (QUIC)** giảm độ trễ kết nối; **GSLB** đưa người dùng tới region gần nhất ([bài 30 scalability](../scalability/30-global-server-load-balancing.md)) |
> | **Bảo mật giao tiếp** | **HTTPS/TLS**, thường **terminate TLS** ở load balancer / reverse proxy; **WAF**; chống DDoS ở tầng CDN |
>
> Ví dụ sản phẩm cho lớp này: **Nginx**, **Apache HTTP Server**, **HAProxy**, **Envoy**, **Traefik** (web server / reverse proxy), cùng các dịch vụ cloud như **AWS CloudFront / ALB**, **Cloudflare**.

---

## 💡 Ý chính

> - Lớp đầu tiên là **web applications**, tức **front-end**. Module chỉ quan tâm **phía server**, **không** bàn UI hay phần scripting.
> - **Thách thức đặc thù** của web applications:
>   1. **Tải lớn nhất hệ thống** (thách thức chính): **mọi request** đều đi qua web app, rồi **có thể có hoặc không** xuống backend. Càng xuống sâu tải càng **giảm dần**; database nhận tải **ít nhất**.
>      - Tuy vậy database **thách thức hơn nhiều**: **rất khó scale out** và phải **quản lý state**. Front-end thường **không quản lý state** mà **đẩy về backend**, nên giảm bớt gánh nặng cho web app.
>   2. **Client ở xa**, kết nối **qua internet**. Client của services (là web app) và của databases (là services) đều là **client cục bộ**.
>   3. **Giao tiếp phải được bảo mật**.
> - Khi chọn sản phẩm cho web application, xem nó **phục vụ nội dung hiệu quả** đến đâu và **chịu được bao nhiêu tải**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "the most important challenge that any web **applications face**" | any web **application faces** | Sai số ít/nhiều |
| "which doesn't mean that the life at databases is not challenging **it is** in fact much more challenging" | …is not challenging**; it is,** in fact, much more challenging | Thiếu dấu câu, hai mệnh đề dính nhau |
| "So in that sense **load on web applications. That is** the primary challenge" | So in that sense, **the load on web applications is** the primary challenge | Câu bị ngắt sai |
| "so let's say clients for services layer, **it's web application**" | the client for the services layer **is the web application** | Văn nói lủng củng |
| "for databases, **also services our client**" | for databases, **the services are the client** | Nghe nhầm / thiếu động từ |
| "So that's something that we defer to our backend" | (giữ nguyên) | Ý: việc quản lý state được đẩy về backend |
