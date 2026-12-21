# Datacenter Redundancy (Dự phòng ở mức Data Center)

---

## 1. Những sự cố ảnh hưởng cả data center

- **Mạng (network) sập**
- **Cháy (fire outbreak)** trong data center
- **Lũ lụt (floods)** trong thành phố

👉 Những sự cố này **dừng hoạt động** trong khoảng **vài giờ tới vài ngày**.

- Chúng **không chỉ ảnh hưởng một hai thành phần**, mà **ảnh hưởng MỌI THỨ** trong data center.
- 👉 **Cách duy nhất** để xử lý là **Datacenter Redundancy**.

---

## 2. Datacenter Redundancy cho Fault Isolation hoàn toàn

- Các data center **hoàn toàn cách ly (completely isolated)**:
  - **Không dùng chung gì cả**: **không chung máy**, **không chung phần cứng**.
  - Chúng có **hạ tầng độc lập (independent infrastructure)**.
- Ví dụ **cả LAN sập** thì **chỉ ảnh hưởng data center đó**, và **không lan (percolate) sang data center khác**.
- 👉 **Cô lập lỗi (fault isolation) hoàn toàn** trong phạm vi một data center.

---

## 3. Hai cách: Zonal Redundancy và Regional Redundancy

- Có thể có **2, 3, 4 hay nhiều data center**, nhưng **2 là đủ** để hiểu khái niệm.
- **Khác biệt chính** là **khoảng cách giữa các data center**, và **mục tiêu** của mỗi cách khác nhau.

| | **Zonal Redundancy** | **Regional Redundancy** |
|---|---|---|
| **Khoảng cách** | **< 10 miles** (~16 km), **cùng thành phố**, khác khu vực (zone) | **Khác thành phố, quốc gia, hoặc châu lục** |
| **Replication** | **Synchronous** khả thi | **Asynchronous** (xa quá nên sync không khả thi) |
| **Setup** | **Active–Active** | **Active–Passive** |
| **Switchover** | ⚡ **Cực nhanh** | Chậm hơn |
| **Chống được** | Cháy, mất mạng, mất điện **ở một data center** | Thêm cả **thảm họa cả thành phố hoặc quốc gia** (động đất, chiến tranh) |
| **Tên khác** | **High Availability** | **Disaster Recovery (DR)** |

---

## 4. Zonal Redundancy

### Đặc điểm

- Hai data center **cách nhau dưới 10 dặm**, **có thể cùng một thành phố**, chỉ **khác khu vực (zone)**.
- **Thuật ngữ "zone"** được **các cloud vendor làm phổ biến**, vì họ **chia data center thành nhiều zone** trong **cùng một thành phố** (ví dụ AWS Availability Zones).

### Cloud giúp giảm chi phí đáng kể

- **Tự xây** zonal redundancy thì **rất tốn kém**.
- Trên **public cloud**:
  - Tạo **zonal redundancy chỉ mất vài phút**.
  - **Không còn là chuyện chi phí cực cao.**
  - Kể cả **regional redundancy** (data center **khác quốc gia, khác châu lục**) **cũng tốn gần như ngang** việc chạy **cùng số máy đó trong một data center**.
- 👉 **Cloud rất hấp dẫn** khi **ngân sách hạn chế** mà **vẫn cần redundancy ở mức data center**.

### Vì sao phải gần nhau (< 10 miles)? Để giao tiếp và đồng bộ dữ liệu

- Hai data center **cần giao tiếp với nhau**, vì **dữ liệu (state)**.
- Thường **không dùng master–master** (như ở module Scalability), vì **không muốn write conflict**.
- 👉 **Một master duy nhất**, đặt ở **một data center**.

**Ví dụ: Inventory service**
- **Master Inventory DB** ở **data center A**, **replica** ở **data center B**.
- Inventory service ở **data center B** phải **kết nối sang data center A** để làm **transaction trên master**.
- Vì **gần nhau**, có thể làm **synchronous backup**: transaction trên master được **truyền đồng bộ** sang replica. Master sập thì **chuyển sang replica** mà không mất dữ liệu.

> 📝 Không phải mọi DB đều phải đặt master ở cùng một data center. Mỗi service có thể đặt master ở data center khác nhau.

```
   ┌─────────── ZONE A ───────────┐   < 10 miles   ┌─────────── ZONE B ───────────┐
   │ Web · Inventory Svc          │ ◄────────────► │ Web · Inventory Svc          │
   │      │                       │                │      │ (ghi sang master ở A) │
   │      ▼                       │   SYNC         │      │                       │
   │ [Inventory DB MASTER] ═══════╪═══════════════►│ [Inventory DB REPLICA]       │
   └──────────────────────────────┘  replication   └──────────────────────────────┘
          ACTIVE                                          ACTIVE
```

### State (dữ liệu) làm mọi thứ phức tạp

- **Về khái niệm**, có nhiều zone là **rất đơn giản**, **nhất là trên cloud**.
- **Cái làm phức tạp** là **giữ dữ liệu đồng bộ**.
- Phải quyết định **sync hay async replication**, và **quyết định đó quyết định khoảng cách** giữa hai data center:
  - **Sync replication** thì data center phải **đặt gần nhau**.

### Gần nhau mà vẫn cô lập lỗi

- **Cháy ở một data center** thì **không ảnh hưởng data center kia**, vì **rất khó cháy đồng thời cả hai**.
- 👉 **Vẫn đạt fault isolation** dù đặt gần nhau.

### Hạn chế của Zonal Redundancy

- **Động đất cả thành phố**: nếu hai data center **cùng thành phố**, thì **cả hai sập cùng lúc**.

### Ưu điểm

- **Availability rất cao**, vì **có thể dùng sync replication**.
- **Cả hai setup đều active (Active–Active).**
- Một data center hỏng thì **switchover cực nhanh**.

---

## 5. Regional Redundancy (Disaster Recovery)

### Đặc điểm

- **Ngoài** hai data center ở hai zone, còn đặt data center ở **region khác**.
- **Ví dụ**: **3 zone ở một thành phố**, và **3 zone ở quốc gia hoặc châu lục khác**.
- Nếu **mọi data center ở một thành phố cùng sập**, vẫn **còn data center ở thành phố, quốc gia hoặc châu lục khác** để **gánh tải**.
- 👉 **Chịu lỗi được cả thảm họa** như **động đất** hay **chiến tranh** ở một quốc gia.
- 👉 Còn gọi là **Disaster Recovery**.

### Setup: Active–Passive

- Hai data center **cách xa nhau**, nên replication giữa chúng là **asynchronous** (sync qua khoảng cách xa thì quá chậm).
- 👉 **Active–Passive setup**: region chính **active**, region dự phòng **passive**.

```
   ┌──────── REGION 1 (City A) ────────┐                 ┌──────── REGION 2 (Country/Continent B) ────────┐
   │ Zone 1   Zone 2   Zone 3          │   ASYNC         │ Zone 1   Zone 2   Zone 3                        │
   │ (Active–Active, sync giữa zones)  │ ═══════════════►│ (PASSIVE / standby cho DR)                      │
   └───────────────────────────────────┘  replication    └─────────────────────────────────────────────────┘
            ACTIVE                                                  PASSIVE
   Động đất cả City A ⇒ chuyển sang Region 2
```

---

## 6. Phân phối tải giữa các data center: DNS

- Nếu **cả hai data center đều active**, **DNS** có thể **trả về ngẫu nhiên IP** của **bất kỳ data center nào** cho user.
- User **được chuyển tới bất kỳ data center nào**.
- **Một data center sập** thì **DNS biết** data center đó sập, **không chuyển user tới đó nữa**, và **mọi request chỉ đi tới data center còn khỏe**.
- 👉 Cách này **dùng được cho cả multi-zone lẫn multi-region**.

> 🔗 Xem thêm [Scalability bài 30 – GSLB](../scalability/30-global-server-load-balancing.md) và [bài 31 – Active-Active](../scalability/31-active-active-multi-region-data-sync.md).

---

## 7. Vì sao nên luôn cân nhắc Datacenter Redundancy?

- **Rất có thể trong 3, 4 hoặc 5 năm** sẽ có **sự cố** **làm sập cả một data center**.
- Khi đó, có data center ở **nhiều thành phố hay quốc gia** sẽ **rất hữu ích**, **nếu business đòi hỏi**.
- **Ràng buộc duy nhất có thể là chi phí**, nhưng **cloud giúp vượt qua** điều đó.

---

## 8. Tóm lại

> 💡 **Ý chính:**
> - Các sự cố như **mất mạng, cháy, lũ** ảnh hưởng **toàn bộ data center** trong nhiều giờ tới nhiều ngày. **Cách duy nhất** để xử lý là **Datacenter Redundancy**: các data center **không dùng chung gì**, nên **cô lập lỗi hoàn toàn**.
> - **Zonal Redundancy** (< 10 miles, cùng thành phố): có **sync replication**, **Active–Active**, **switchover cực nhanh**, nên đạt **High Availability**. Nhưng **không chống được thảm họa cả thành phố**.
> - **Regional Redundancy** (khác thành phố, quốc gia, châu lục): dùng **async replication**, **Active–Passive**, nên phục vụ **Disaster Recovery** (động đất, chiến tranh).
> - **Dữ liệu** là thứ làm mọi thứ phức tạp: thường dùng **một master** để **tránh write conflict**. **Sync hay async quyết định khoảng cách** giữa các data center.
> - **DNS** phân phối user giữa các data center và **ngừng chuyển user tới data center đã sập**.
> - **Cloud** khiến zonal và regional redundancy **rẻ và nhanh** để thiết lập.

---

### Ghi chú sửa lỗi transcript
- "Active-Passive Setup, because we will have to set up **a synchronous** replication between these two data centers, which are located at a distance" → phải là "**asynchronous** replication". Khoảng cách xa thì không dùng sync được, và đó chính là lý do setup là Active–Passive.
- "we do not want **right** conflicts" → "**write** conflicts".
- "we may like to have **Database One**, which we are going to write through" → ý là "**a database** that we write our transactions to" (master DB).
- "**Datacenter**" → "data center".
