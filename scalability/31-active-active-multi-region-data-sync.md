# Đồng bộ dữ liệu giữa các Region: Active-Active Setup

---

## 1. Mục tiêu

- Có **2 data center** ở **2 region khác nhau**: **North America** và **Asia-Pacific (APAC)**.
- **Mục tiêu**: **giữ dữ liệu giữa hai data center luôn đồng bộ (in sync)**, để user **có thể truy cập hệ thống từ bất kỳ data center nào**.
- User North America kết nối tới **data center North America**, còn user APAC kết nối tới **data center APAC**, **đồng thời cùng lúc**.
- 👉 **Cả hai data center phải hoạt động (active) cùng lúc.**

> **Active-Active Setup**: cấu hình mà **mọi site đều active mọi lúc**.

Để đồng bộ dữ liệu giữa hai region, ta dùng **Master–Master (Peer-to-Peer) replication** giữa **database của hai data center**.

---

## 2. Bên trong một data center: không có gì mới

Mỗi data center có:
- **Web application**, **services**, và **các database của region đó**.
- **Một database** được chỉ định làm **master**.
- **Các replica** khác:

| Loại replica | Kiểu replication thường dùng |
|---|---|
| **Backup** | **Synchronous** (không mất dữ liệu) |
| **Read replica** | **Asynchronous** (latency thấp) |

👉 Đây là **cấu hình điển hình đã học** ở [bài 12](12-database-replication-configurations.md), dùng **trong một region** hoặc **giữa nhiều zone trong một region**. **Không có gì mới.**

```
  ┌──────────── North America DC ────────────┐         ┌───────────── APAC DC ───────────────┐
  │ Web App → Services                        │         │ Web App → Services                  │
  │                ▼                          │         │                ▼                    │
  │          ┌──────────┐  sync  ┌────────┐   │ MASTER– │          ┌──────────┐  sync ┌──────┐ │
  │          │  MASTER  │──────► │ Backup │   │ MASTER  │          │  MASTER  │─────► │Backup│ │
  │          └────┬─────┘        └────────┘   │◄═══════►│          └────┬─────┘       └──────┘ │
  │          async│                           │  ASYNC  │          async│                      │
  │        ┌──────┴──────┐                    │         │        ┌──────┴──────┐               │
  │     Read Rep.   Read Rep.                 │         │     Read Rep.   Read Rep.            │
  └───────────────────────────────────────────┘         └─────────────────────────────────────┘
          ▲                                                           ▲
     Users North America                                          Users APAC
```

---

## 3. Điểm mới: Master–Master replication giữa hai region

- Đây là **lần đầu dùng master–master** trong kiến trúc của khóa học.
- Như đã bàn ở [bài 12](12-database-replication-configurations.md), **use case của master–master** là **nhân bản dữ liệu toàn cầu**:
  - Nhân bản dữ liệu **giữa hai vùng địa lý khác nhau**.
  - **Ghi dữ liệu độc lập** ở cả hai vùng.

### Vấn đề: Write Conflict

- Ghi độc lập ở hai nơi thì **có thể xảy ra write conflict** giữa hai database.
- Cách xử lý:
  1. **Thiết kế hệ thống cẩn thận** để **không xảy ra write conflict**.
  2. Nếu **vẫn có conflict**, phải **dùng tính năng của database** và **cấu hình để giải quyết**:
     - **Tự động**, qua **business rule**, hoặc
     - **Thủ công (manual)**.
  - 👉 **Phải luôn có cách giải quyết write conflict.**

### Ví dụ không có write conflict: hệ thống đặt taxi (kiểu Uber)

- **Hôm nay tôi ở APAC**, nên **mọi giao dịch của tôi diễn ra ở region APAC**. Đây là **nơi duy nhất ghi dữ liệu của tôi**.
- 👉 **Không thể có conflict** do tôi ghi đồng thời ở hai data center.
- Dữ liệu của tôi ở APAC **được nhân bản sang North America**.
- **Ngày mai tôi bay sang North America** và đặt taxi ở đó, thì dữ liệu được **ghi vào master North America**, rồi **truyền sang APAC**.
- 👉 Dù có **nhiều user**, **tại một thời điểm mỗi user chỉ ghi vào một master**, nên **không có write conflict**.

> 💡 Mẹo thiết kế: **đảm bảo mỗi bản ghi tại mỗi thời điểm chỉ được ghi ở một region**, ví dụ dữ liệu của user gắn với region user đang ở.

---

## 4. Không chuyển region vội vàng

- Nếu **một region sập**, **không được chuyển sang region kia một cách vội vàng**.
- Phải **chắc chắn tuyệt đối** rằng region đó **đã sập hoàn toàn**.
- Nếu không, ta có thể **ghi thay đổi liên tiếp, nhanh chóng** ở cả hai region, và điều đó **gây ra write conflict**.
- 👉 Khi quyết định chuyển, phải **chắc chắn region nguồn thực sự đã sập hoặc không khả dụng**.
- 👉 Đó là lý do **routing hay load balancing bằng DNS hoạt động hoàn hảo** trong kịch bản này, vì DNS vốn **chậm, thận trọng**.

### Thời gian failover

- **Phát hiện** region sập: **mất vài phút** cho đến khi DNS được cập nhật thông tin. **Cần thời gian để chắc chắn** hệ thống đã sập thật.
- **Khi DNS đã cập nhật**: failover **khá nhanh**.

---

## 5. Vì sao replication giữa hai master là Asynchronous?

❓ Async replication **có thể mất dữ liệu**. Vậy sao **không dùng synchronous** giữa hai master?

### Lý do không dùng synchronous

1. **Khoảng cách địa lý quá xa**:
   - Đồng bộ hai DB **cho mỗi transaction** sẽ **mất rất nhiều thời gian**.
   - 👉 **Hiệu năng ghi (write performance)** của mỗi transaction **giảm mạnh**.
2. **Mất kết nối giữa hai data center**:
   - Synchronous **cần cả hai master** để hoàn tất transaction.
   - Kết nối giữa hai data center **bị đứt** thì **không hoàn tất được transaction nào**.

👉 Replication **qua khoảng cách xa** thường là **asynchronous**.

👉 Muốn **ghi ở cả hai region** thì phải là **master–master**.

> **Cấu hình chuẩn giữa các region: Master–Master + Asynchronous.**

---

## 6. Cái giá: có thể mất một ít dữ liệu

- Vì là **async**, nếu **một data center sập** (ví dụ North America):
  - Nó **có thể sập cùng một số thay đổi gần nhất** **chưa kịp truyền** sang APAC.
  - Khi user **được chuyển từ North America sang APAC**, họ **có thể không thấy dữ liệu vừa ghi** ở North America.
  - 👉 **Có khả năng mất dữ liệu.**
- **Một lượng nhỏ dữ liệu luôn có thể bị mất** trong **sự kiện hiếm hoi** là **cả một region sập**.

### Cách ứng phó

- Hệ thống phải được xây dựng với **hiểu biết rõ** rằng điều này **có thể xảy ra**.
- Khi sự kiện hiếm này xảy ra:
  - **Thông báo cho user một cách phù hợp.**
  - Có **quy trình (process)** để **xử lý việc mất dữ liệu**.
- Chi tiết sẽ học ở phần **Reliability**, mục **database reliability**.

---

## 7. Tóm lại

| Thành phần | Cấu hình |
|---|---|
| **Kiểu setup** | **Active-Active**: mọi region đều active |
| **Trong mỗi region** | 1 master + **backup (sync)** + **read replica (async)** |
| **Giữa các region** | **Master–Master**, **asynchronous** |
| **Định tuyến user** | **DNS (GSLB)**: chậm, thận trọng, phù hợp để tránh conflict |
| **Rủi ro** | **Write conflict** (cần thiết kế hoặc business rule), **mất một ít dữ liệu** khi region sập |

> 💡 **Ý chính:**
> - Để **scale dữ liệu ra nhiều vùng địa lý** và **cho phép ghi đồng thời ở nhiều region**, dùng **Active-Active setup** với **Master–Master replication** giữa các region.
> - Replication giữa các region là **asynchronous**, vì khoảng cách xa (sync làm ghi chậm) và nguy cơ đứt kết nối (sync sẽ chặn mọi ghi).
> - Phải **thiết kế để tránh write conflict** (ví dụ Uber: mỗi user chỉ ghi ở region mình đang ở), hoặc có **cơ chế giải quyết** (tự động hoặc thủ công).
> - **Không chuyển region vội vàng**, để tránh conflict, và **DNS routing** phù hợp đúng vì nó chậm.
> - Chấp nhận **có thể mất một ít dữ liệu** khi cả region sập, và có **quy trình** xử lý.

---

### Ghi chú sửa lỗi transcript
- "if we have read replicas, we will generally have **a synchronous** replication" → "**asynchronous** replication" (khớp với bài 12: read replica dùng async).
- "**right** conflicts" → "**write** conflicts".
- "switch to the other **reason**" → "the other **region**".
- "my data will get **return** on North America master" → "get **written** on…".
- "till the **NS** is updated" → "till the **DNS** is updated".
- "when we have **a synchronous** replication setup between two master servers, there is a possibility of data loss" → "**asynchronous**" (async mới có nguy cơ mất dữ liệu).
- "two **database** centers" → "two **data** centers".
- "in a quick **success**" → "in quick **succession**".
