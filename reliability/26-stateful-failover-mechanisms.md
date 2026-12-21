# 26. Các cơ chế Failover cho thành phần Stateful (Stateful Failover Mechanisms)

> Bài này đi **trước** phần Stateful Recovery chi tiết. Ta học các **cơ chế failover** trước, để khi bàn cách khôi phục Load Balancer hay Database thì không phải giải thích lại.

---

## 1. Bối cảnh: vì sao stateful cần cơ chế failover riêng?

Ở [bài 25](25-stateless-recovery.md), stateless recovery rất đơn giản: instance nào cũng như nhau, LB chỉ cần bỏ instance hỏng và gửi request sang instance khác.

Với thành phần **stateful** (DB, LB primary/secondary, queue...), mọi chuyện khác hẳn:
- Tại một thời điểm chỉ có **một Primary** được phép phục vụ (nhất là khi ghi).
- Standby chỉ là "dự bị". Khi Primary chết, Standby phải được **nâng lên làm Primary mới**.
- Client phải **tìm ra** Primary mới để kết nối tới.

👉 Câu hỏi then chốt: **Làm sao client biết request phải đi tới đâu sau khi Primary đổi?**

---

## 2. Hai nhóm cơ chế failover

| Nhóm | Cơ chế | Ý tưởng |
|------|--------|---------|
| **1** | **Virtual IP (Floating IP)** | Địa chỉ IP **không đổi**, nhưng IP đó được **chuyển** từ máy này sang máy khác |
| **2** | **Registry / DNS / Router** | Client **hỏi** một bên thứ ba xem Primary hiện tại là ai, hoặc đi **qua** một bên thứ ba |

Giảng viên nói nhóm 2 gồm Registry, DNS và Router. Ba cách này **gần giống nhau**: đều có một thành phần trung gian biết Primary hiện tại là ai.

---

## 3. Cơ chế 1: Virtual IP-based Failover

### 3.1. Thiết lập

- Có 2 instance: **Primary** và **Standby**.
- Mỗi instance có **IP riêng** (private IP) của nó.
- Ngoài ra có **thêm một IP nữa** gọi là **Floating IP** (hay Virtual IP, VIP):
  - IP này **không cố định** gắn với máy nào.
  - Có thể **gán cho bất kỳ máy nào** trong cặp.
  - Máy **đang giữ Floating IP** chính là **Primary**: nó là máy thực sự nhận tải.

```
                     DNS: app.example.com → 10.0.0.100 (Floating IP)
                                   │
         Client ───────────────────┘
            │  gửi tới 10.0.0.100
            ▼
   ┌──────────────────────┐   heartbeat   ┌──────────────────────┐
   │   PRIMARY            │◄─────────────►│   STANDBY            │
   │   IP riêng 10.0.0.11 │  (kết nối     │   IP riêng 10.0.0.12 │
   │ + Floating 10.0.0.100│   trực tiếp)  │                      │
   └──────────────────────┘               └──────────────────────┘
```

### 3.2. Luồng bình thường

1. Client hỏi **DNS**: "Tôi muốn gọi ứng dụng X (theo tên/DNS name)".
2. DNS trả về một IP, chính là **Floating IP**, đang được gán cho Primary.
3. Client gửi request tới Floating IP. Vì IP đó đang thuộc Primary, request **tới được Primary**.

> Về lý thuyết, client "có thể gửi tới Primary hoặc Standby", nhưng tải thực tế đi đâu là do **ai đang giữ Floating IP** quyết định.

### 3.3. Heartbeat giữa Primary và Standby

- Hai máy có một **kết nối trực tiếp** với nhau để gửi **heartbeat**, ngoài kết nối LAN thông thường.
- Cơ chế này đã học ở [bài 22: Internal Cluster Monitoring](22-internal-cluster-monitoring.md).
- Nhờ đó hai máy **giám sát lẫn nhau**: máy này sập thì máy kia biết ngay.

### 3.4. Khi Primary sập

```
   TRƯỚC                                 SAU
   ┌─────────────┐  ┌─────────────┐      ┌─────────────┐  ┌──────────────────┐
   │ PRIMARY  ✗  │  │  STANDBY    │      │  (đã chết)  │  │ PRIMARY MỚI      │
   │ + 10.0.0.100│  │             │  ──► │             │  │ + 10.0.0.100     │
   └─────────────┘  └─────────────┘      └─────────────┘  └──────────────────┘
```

1. Standby **mất heartbeat** và nhận ra Primary đã chết.
2. Standby **khởi động giao thức chuyển Floating IP** từ Primary sang chính nó.
3. Standby trở thành **Primary mới**.
4. Thay đổi được **thông báo khắp mạng** (network biết IP đó giờ thuộc máy nào).
5. Client vẫn gọi **đúng Floating IP cũ**. Khi request vào tới mạng nội bộ, mạng sẽ **định tuyến tới Primary mới**.

✅ **Ưu điểm lớn:** client **không cần biết gì**, không cần đổi IP, không cần hỏi lại DNS.

> 📝 **Bổ sung, ngoài bài giảng:**
> - "Thông báo khắp mạng" trong thực tế thường là **Gratuitous ARP**: máy mới gửi gói ARP thông báo "IP 10.0.0.100 giờ ở MAC address của tôi", để switch/router cập nhật bảng ARP.
> - Công cụ phổ biến: **Keepalived** (dùng giao thức **VRRP**), **Pacemaker/Corosync**.
> - Trên cloud thường không dùng được ARP. Thay vào đó gọi API để chuyển IP, ví dụ **AWS Elastic IP** hoặc secondary private IP, **Azure** Load Balancer floating IP.
> - Hạn chế: VIP thường chỉ hoạt động **trong cùng một subnet / L2 network**, nên khó dùng xuyên zone/region.

---

## 4. Cơ chế 2: Registry-based Failover

### 4.1. Ý tưởng

- Client **không biết** mình sẽ kết nối tới instance nào.
- Client chỉ biết **IP hoặc tên của Registry Server**.
- Muốn biết phải kết nối tới đâu thì client **hỏi Registry**.

### 4.2. Ví dụ với Database

```
              ① đăng ký + heartbeat liên tục
     ┌───────────────────────────────────────────────┐
     │                                               │
┌────┴──────────┐      ┌───────────────────┐   ┌─────┴─────────┐
│ DB Instance 1 │─────►│  REGISTRY SERVER  │◄──│ DB Instance 2 │
│   (PRIMARY)   │      │ "Primary = Inst1" │   │   (STANDBY)   │
└───────▲───────┘      └─────────▲─────────┘   └───────────────┘
        │                        │ ② "Tôi nên gọi DB nào?"
        │                        │    → "Gọi Instance 1"
        │                  ┌─────┴─────┐
        └──────────────────│  CLIENT   │
          ③ kết nối thật   └───────────┘
```

**Ba bước:**

| Bước | Diễn ra |
|------|---------|
| **①** | Khi Instance 1 và Instance 2 khởi động, chúng **tự đăng ký** với Registry. Registry biết Instance 1 là **Primary**, Instance 2 là **Secondary/Standby**. |
| **②** | Client **hỏi Registry**: "Tôi nên gọi instance nào?" Registry trả về tên/IP của Primary. |
| **③** | Client **kết nối thật** tới Primary đang hoạt động lúc đó. |

Ngoài ra, cả Primary và Standby **liên tục gửi heartbeat** tới Registry.

### 4.3. Khi Primary sập

1. Registry **mất heartbeat** của Primary nên biết Primary đã chết.
2. Cùng lúc đó, client **mất kết nối** tới DB.
3. Client **thử kết nối lại**, và lần này **hỏi lại Registry**.
4. Registry biết Primary đã chết, nên **chỉ định Standby làm Primary mới**.
5. Registry trả cho client **IP/tên của Primary mới**.
6. Client kết nối tới Primary mới.

> So với VIP: ở đây client **phải chủ động** reconnect và hỏi lại Registry, tức là phía client cần có logic retry/reconnect.

> Đây chính là cùng tư tưởng với **Discovery Service** ở [scalability/25](../scalability/25-discovery-service-client-side-lb.md), chỉ khác là ở đây Registry còn phải biết **vai trò** (Primary hay Standby), không chỉ danh sách instance.

---

## 5. Biến thể: DNS-based Failover

Thay Registry bằng **DNS Server**:
- Client biết địa chỉ DNS server, và hỏi: "Cho tôi IP của database."
- DNS trả về **IP của Primary hiện tại**.
- Khi Primary chết, bản ghi DNS được **cập nhật** để trỏ sang Primary mới.

### ⚠️ Điểm phải cẩn thận: DNS caching

- Client (OS, thư viện, runtime) **thường cache** IP lấy từ DNS. Nếu cache lâu, client **vẫn gọi IP của Primary cũ đã chết**.
- Client phải **tuân thủ nghiêm ngặt TTL** (Time To Live) mà DNS trả về:
  - Hết TTL thì **bỏ IP cũ**.
  - Lần kết nối tiếp theo phải **hỏi lại DNS** để lấy IP mới nhất, vì IP đó **có thể đã đổi** nếu Primary vừa sập.
- Ví dụ: TTL = **1 giây** thì sau mỗi giây, nếu cần kết nối, client phải truy vấn lại DNS.

```
Client ──"IP của db.myapp?"──► DNS ──► 10.0.0.11 (TTL=1s)
   ... Primary 10.0.0.11 chết, DNS cập nhật → 10.0.0.12 ...
Client (cache đã hết hạn) ──hỏi lại──► DNS ──► 10.0.0.12 ✅
Client (cache bất chấp TTL) ──────────────────► 10.0.0.11 ❌ (chết)
```

> Xem thêm vấn đề DNS caching ở [scalability/29 – DNS Load Balancing](../scalability/29-dns-load-balancing.md).

> 📝 **Bổ sung, ngoài bài giảng:** Một ví dụ kinh điển là **Java/JVM**: khi bật Security Manager thì mặc định cache DNS **vĩnh viễn** (`networkaddress.cache.ttl`). Các ứng dụng Java kết nối AWS RDS thường phải chỉnh tham số này xuống khoảng 5–60 giây, nếu không thì sau failover app vẫn trỏ vào DB cũ.

---

## 6. Biến thể: Router-based Failover

```
                    ┌──────────┐
 Client ──────────► │  ROUTER  │ ──► PRIMARY   (đang sống)
                    │ (biết ai │
                    │ còn sống)│ ··► STANDBY   (dự bị)
                    └──────────┘
```

- Client **luôn kết nối qua Router**, không kết nối thẳng tới Primary/Standby.
- Router **luôn biết** Primary còn sống hay không.
- Khi Router thấy **không route được** request tới Primary, nó chuyển request sang **Standby**, và Standby được chỉ định làm **Primary mới**.

✅ Client hoàn toàn không cần biết gì, giống VIP. Nhưng giờ **Router** trở thành điểm phải được bảo vệ (tránh SPOF, xem [bài 12](12-single-points-of-failure.md)).

> 📝 **Bổ sung, ngoài bài giảng:** Ví dụ Router cho DB: **ProxySQL / MySQL Router** (MySQL), **HAProxy + Patroni**, **PgBouncer** (PostgreSQL), **mongos** (MongoDB sharded cluster).

---

## 7. So sánh các cơ chế

| Tiêu chí | Virtual IP | Registry | DNS | Router |
|----------|-----------|----------|-----|--------|
| Client cần biết gì? | Chỉ Floating IP (qua DNS) | Địa chỉ Registry | Địa chỉ/tên DNS | Địa chỉ Router |
| Ai phát hiện Primary chết? | **Standby** (heartbeat trực tiếp) | **Registry** (heartbeat) | Hệ thống quản lý DNS / cluster | **Router** |
| Client có phải hỏi lại không? | ❌ Không | ✅ Có (reconnect, hỏi Registry) | ✅ Có (hết TTL thì query lại) | ❌ Không |
| Rủi ro chính | Giới hạn trong cùng mạng L2/subnet | Registry phải HA | **Client cache DNS** bỏ qua TTL | Router thành SPOF / thêm 1 hop |

---

## 8. Ví dụ thực tế từ các vendor

| Vendor | Cơ chế | Ghi chú |
|--------|--------|---------|
| **Oracle** | **Registry**, gọi là **Listener service** | Client hỏi Listener để được chuyển tới instance đúng |
| **AWS** (vd. RDS) | **DNS** | Endpoint DNS được trỏ sang Standby khi failover |

> Dù dùng cách nào, mục tiêu đều như nhau: **failover tự động** cho thành phần stateful.

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Oracle:** Listener (và **SCAN Listener** trong RAC) đóng vai trò registry. Instance tự đăng ký service với Listener. Kết hợp với **Data Guard Fast-Start Failover** để tự động nâng Standby lên Primary.
> - **AWS RDS Multi-AZ:** khi failover, AWS **đổi bản ghi CNAME** của endpoint sang instance Standby. Thời gian failover thường khoảng 60–120 giây.
> - Registry dạng mở: **ZooKeeper, etcd, Consul** thường được dùng làm "nguồn sự thật" về ai là Primary (leader election).
> - **Rủi ro chung: Split-brain.** Primary cũ không thật sự chết mà chỉ mất mạng, nên cả hai đều nghĩ mình là Primary và cùng ghi dữ liệu. Biện pháp: **quorum** (xem [bài 22](22-internal-cluster-monitoring.md)), **fencing / STONITH** ("Shoot The Other Node In The Head", tức chủ động tắt hẳn node cũ).

---

## 💡 Ý chính

> - Stateful failover phải trả lời câu hỏi: **sau khi Primary đổi, client tìm Primary mới bằng cách nào?**
> - **Virtual IP:** IP giữ nguyên, nhưng **chuyển** từ Primary sang Standby. Standby phát hiện lỗi qua heartbeat trực tiếp và tự "chiếm" Floating IP. Client không cần làm gì.
> - **Registry:** các instance đăng ký và gửi heartbeat tới Registry. Client hỏi Registry Primary là ai. Khi lỗi, client reconnect, hỏi lại và được trỏ tới Primary mới.
> - **DNS:** giống Registry nhưng dùng DNS. Bắt buộc client **tôn trọng TTL**, không cache IP lâu.
> - **Router:** client luôn đi qua Router. Router biết ai sống và tự chuyển hướng sang Standby.
> - Thực tế: **Oracle dùng Registry (Listener)**, **AWS dùng DNS**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "apart from these **land** connections" | **LAN** connections | Mạng cục bộ (Local Area Network) |
| "it can route **out** request to the primary" | route **a / our** request | Lỗi nhận dạng giọng nói |
| "route request to **stand by** server" | **standby** server | Viết liền (danh từ) |
| "instead of registry, if we use a DNS, **about which the client knows what their IP addresses are**" | ...client biết **địa chỉ của DNS server** | Câu nói vụng: ý là client biết DNS server, rồi hỏi DNS IP của DB |
| "we need to be careful about **DNS's**" | about **DNS** (DNS caching) | Ý là cẩn thận với việc cache DNS |
| "this one is the **secondary** instance" | **standby** instance | Giảng viên dùng lẫn "secondary" và "standby" cho cùng một khái niệm |
