# 31. Tổng hợp: High Availability trong hệ thống quy mô lớn

> Bài này **ghép tất cả** những gì đã học về High Availability lại với nhau để xem một **hệ thống quy mô lớn** đạt HA như thế nào: redundancy ([bài 10–17](10-redundancy.md)), phát hiện lỗi ([bài 18–23](18-fault-detection-intro.md)), failover ([bài 26](26-stateful-failover-mechanisms.md)), và hot/warm/cold ([bài 28](28-database-recovery-hot-standby.md)–[30](30-database-recovery-cold-backup.md)).

---

## 1. Bức tranh tổng thể: 3 Data Center

```
                              USERS
                                │
                       ┌────────┴────────┐
                       │       DNS       │  (bình thường: chia cho Mumbai 1 & 2)
                       └───┬─────────┬───┘  (thảm họa: chuyển hết sang Singapore)
                           │         │                         ┆
          ┌────────────────▼──┐   ┌──▼────────────────┐   ┌────▼─────────────────┐
          │   MUMBAI 1 (DC1)  │   │   MUMBAI 2 (DC2)  │   │  SINGAPORE 1 (DR)    │
          │     🟢 ACTIVE      │   │     🟢 ACTIVE      │   │  ⚪ KHÔNG active      │
          │                   │   │                   │   │                      │
          │ Services (N+1)    │   │ Services (N+1)    │   │ Services: 🧊 COLD    │
          │ DB PRIMARY ●──────┼SYNC┼──► DB SECONDARY  │   │ (chỉ provision, tắt) │
          │ Queue PRIMARY ●───┼SYNC┼──► Queue SECOND. │   │                      │
          └────────┬──────────┘   └────────┬──────────┘   │ DB: 🌡️ WARM (chạy)   │
                   │      ≤ 10 dặm (~16 km)  │              │ Queue: 🌡️ WARM (chạy)│
                   └──────────────┬─────────┘              └──────────▲───────────┘
                                  │          ASYNC (xa, hàng nghìn km)  │
                                  └─────────────────────────────────────┘
```

| Data Center | Vai trò | Trạng thái |
|-------------|---------|-----------|
| **Mumbai 1** | Active | Phục vụ tải |
| **Mumbai 2** | Active | Phục vụ tải. **Rất gần Mumbai 1, không quá 10 dặm (~16 km)** |
| **Singapore 1** | **Chỉ dùng cho Disaster Recovery** | **Không active**, không phục vụ tải lúc bình thường |

**Vì sao Mumbai 1 và Mumbai 2 phải rất gần nhau?** Vì giữa hai DC này ta sẽ thiết lập **synchronous replication**, và sync chỉ khả thi khi lag thấp (xem [bài 28](28-database-recovery-hot-standby.md)).

---

## 2. Ba tầng bảo vệ của thiết lập này

### 🛡️ Tầng 1: HA ở **mức component** (trong cùng DC)

- Nếu **một instance** của một component sập, đã có **replica trong cùng DC** đảm nhận (N+1, xem [bài 13](13-redundancy-stateless-components.md)).
- Nếu **tất cả instance** của component đó trong DC sập, vẫn còn **instance của cùng component ở DC kia**.

### 🛡️ Tầng 2: HA ở **mức Data Center** (Mumbai 1 và Mumbai 2)

- Request của user có thể đi tới **bất kỳ DC nào** trong hai DC, vì cả hai đều **active**.
- Nếu **cả Mumbai 1 sập hoàn toàn**, Mumbai 2 **đảm nhận toàn bộ**.
- Thiết lập này cho ta **fault isolation** (cô lập lỗi): sự cố một DC không kéo sập cả hệ thống.

### 🛡️ Tầng 3: **Disaster Recovery** (Singapore)

- Nếu **cả Mumbai 1 và Mumbai 2 cùng sập**, ví dụ do **thiên tai ở thành phố Mumbai**:
  1. Hệ thống **phát hiện** cả hai DC đã sập.
  2. **DNS chuyển toàn bộ request** sang Singapore.
  3. Singapore **bật máy** và phục vụ tải.

---

## 3. Singapore DR site: Cold và Warm kết hợp

| Loại component | Mức redundancy ở Singapore | Trạng thái lúc bình thường |
|----------------|---------------------------|---------------------------|
| **Database** | 🌡️ **Warm** | **Luôn chạy**, nhận async replication |
| **Message Queue** (stateful) | 🌡️ **Warm** | **Luôn chạy**, nhận async replication |
| **Mọi component khác** (service, LB, web...) | 🧊 **Cold** | **Chỉ provision capacity**, máy/VM **không chạy** |

**Khi xảy ra thảm họa:**
1. Mất cả Mumbai 1 và Mumbai 2.
2. State đã được **replicate async** sẵn sang DB và Queue ở Singapore.
3. **Nhanh chóng bật** các máy còn lại (service, LB...). Chúng **kết nối** tới DB và Queue đang chạy sẵn.
4. User request được **chuyển hướng** sang Singapore, và hệ thống bắt đầu phục vụ.

> 💡 Vì sao DB/Queue phải **warm** còn service có thể **cold**? Service là **stateless** nên bật lên từ image là chạy được ngay ([bài 25](25-stateless-recovery.md)). DB/Queue là **stateful**: nếu cold thì phải restore từ backup, rất lâu và mất nhiều dữ liệu ([bài 30](30-database-recovery-cold-backup.md)). Giữ chúng **chạy sẵn và nhận replication liên tục** giúp DR nhanh hơn nhiều.

---

## 4. Thách thức chính: giữ **trạng thái nhất quán** giữa 3 DC

Giống mọi thiết lập HA, thách thức lớn nhất là **duy trì state nhất quán**:
- Mumbai 1 sập và chuyển sang Mumbai 2, thì Mumbai 2 phải có **đúng dữ liệu** Mumbai 1 đang có.
- Cả hai Mumbai sập, thì Singapore phải có **đúng dữ liệu** hai DC Mumbai đang có.

👉 Giải pháp: **Replication**.

### Distributed DB và RDBMS

| | Distributed DB (master–master / multi-master) | RDBMS |
|---|---|---|
| Ghi | Ghi được vào **bất kỳ** node nào | Chỉ ghi vào **Primary** |
| Đồng bộ | Các node **tự đồng bộ** state với nhau | Phải **tự thiết lập** primary/secondary và replication |
| Độ khó | Dễ hơn | **Khó hơn**, cần làm nhiều thứ hơn |

👉 Bài giảng tập trung vào **RDBMS**, vì đây là kịch bản **khó hơn**.

---

## 5. Thiết lập replication cho RDBMS giữa 3 DC

| Cặp DC | Kiểu replication | Lý do |
|--------|------------------|-------|
| **Mumbai 1 ↔ Mumbai 2** | **Synchronous** | Hai DC **active, rất gần nhau**, nên sync được: không mất dữ liệu |
| **Mumbai → Singapore** | **Asynchronous** | Singapore **ở rất xa** (cố ý chọn xa để đáp ứng yêu cầu DR), nên **không thể** sync. Trong kịch bản xấu nhất, ta **chấp nhận mất một ít dữ liệu** |

### 5.1. Bố trí Primary và Secondary (ví dụ Inventory DB)

```
       MUMBAI 1                                   MUMBAI 2
 ┌──────────────────────┐                  ┌──────────────────────┐
 │ Inventory Service    │                  │ Inventory Service    │
 │        │ ghi         │                  │        │ ghi         │
 │        ▼             │ ◄────────────────┼────────┘ (ghi sang   │
 │ ┌──────────────────┐ │                  │           M1, KHÔNG  │
 │ │ Inventory DB     │ │   SYNC           │           ghi vào    │
 │ │ ● PRIMARY        │─┼─────────────────►│ ┌──────────────────┐ │
 │ └──────────────────┘ │  (cùng 1 trans-  │ │ Inventory DB     │ │
 │ (+ read replicas –   │   action)        │ │ ○ SECONDARY      │ │
 │   không dùng để      │                  │ └──────────────────┘ │
 │   failover)          │                  │                      │
 └──────────────────────┘                  └──────────────────────┘
```

**Nguyên tắc:**

1. **Read replica không dùng để failover.** Có thể có read replica, nhưng khi Primary sập ta **fail over sang Secondary replica**, không phải sang read replica.
2. **Fault isolation:** **không đặt** Secondary trong **cùng DC** với Primary. Primary ở Mumbai 1 thì Secondary đặt ở **Mumbai 2**.
3. **Có thể phân bố Primary khác nhau cho từng service:**
   - Order DB có thể đặt Primary ở Mumbai 1 hoặc Mumbai 2.
   - Nếu Primary ở Mumbai 2 thì Secondary ở Mumbai 1.
   - Để đơn giản, bài giảng giả sử **mọi Primary ở Mumbai 1, mọi Secondary ở Mumbai 2**.

### 5.2. Luồng ghi

| Request tới | Cần ghi Inventory DB | Đi đâu? |
|-------------|---------------------|---------|
| Inventory Service ở **Mumbai 1** | ✅ | Ghi thẳng vào **Primary** (Mumbai 1) |
| Inventory Service ở **Mumbai 2** | ✅ | **Không** ghi vào Secondary (cùng DC). Ghi **sang Primary ở Mumbai 1** |

- Ghi xuyên DC như vậy **chỉ khả thi** khi hai DC **rất gần nhau**.
- Mọi thay đổi trên Primary được **replicate đồng bộ** sang Secondary **trong cùng một transaction**.
- **Message Queue** cũng được replicate **giống hệt** như vậy.

👉 Kết quả:
- State giữa Mumbai 1 và Mumbai 2 **đồng bộ hoàn toàn**.
- **Mumbai 1 sập** thì đã có Secondary ở Mumbai 2 sẵn sàng (nâng lên Primary qua cơ chế ở [bài 26](26-stateful-failover-mechanisms.md)).
- **Cả hai DC đều có thể hoạt động như active.**

### 5.3. Sang Singapore

- Mọi thay đổi trên DB và Queue ở hai DC Mumbai được gửi **bất đồng bộ** sang DB và Queue ở Singapore.
- Tại Singapore, **chỉ có DB và Queue (stateful) luôn sống**. Các component khác chỉ được **provision capacity**, VM **không chạy**.
- Khi cả hai Mumbai sập, ta có thể **mất một ít dữ liệu** do **replication lag** của async. Đây là điều **đã được chấp nhận trước**.

---

## 6. Tổng kết mức redundancy trong kiến trúc

| Thành phần | Trong Mumbai 1 / Mumbai 2 | Giữa M1 ↔ M2 | Ở Singapore (DR) |
|------------|--------------------------|--------------|------------------|
| Stateless services | Hot (N+1) | Active–Active | 🧊 Cold |
| Database | Primary (M1) / Secondary (M2) | 🔥 **Sync** (hot standby) | 🌡️ **Warm** (async) |
| Message Queue | Primary / Secondary | 🔥 **Sync** | 🌡️ **Warm** (async) |
| Định tuyến user | DNS chia cho 2 DC | | DNS chuyển hết khi thảm họa |

✅ Những hệ thống như vậy **vẫn hoàn toàn available** trước các **thảm họa tự nhiên**, ở quy mô từ **một DC** tới **cả thành phố** hay **cả quốc gia**.

> Liên hệ: [bài 17 – Datacenter Redundancy](17-datacenter-redundancy.md) (zonal sync, regional async) và [scalability/31 – Active-Active Multi-Region](../scalability/31-active-active-multi-region-data-sync.md).

---

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Ánh xạ sang cloud:** "Mumbai 1 + Mumbai 2 cách nhau ≤ 10 dặm" tương ứng **2 Availability Zone trong cùng một Region** (ví dụ AWS `ap-south-1` Mumbai). Singapore là **một Region khác** (`ap-southeast-1`), cách khoảng 3.900 km, với round-trip latency vài chục ms. Đó là lý do chỉ dùng được async.
> - **Split-brain giữa 2 DC:** nếu **đường mạng giữa Mumbai 1 và Mumbai 2 đứt** nhưng cả hai vẫn sống, ai được làm Primary? Với chỉ 2 bên thì **không có quorum**. Thực tế cần một **witness / arbiter ở địa điểm thứ ba** để phân xử: ví dụ Oracle Data Guard **Observer**, SQL Server **File Share / Cloud Witness**, MongoDB **arbiter**. Đó cũng là lý do cloud thường khuyến nghị **3 AZ**. Xem quorum ở [bài 22](22-internal-cluster-monitoring.md).
> - **Ghi xuyên DC:** service ở Mumbai 2 ghi sang Primary ở Mumbai 1 thì mỗi lần ghi phải đi qua mạng giữa hai DC, **cộng thêm** độ trễ sync replication. Đó là lý do cần mạng giữa hai DC rất tốt. Một số hệ phân bố Primary của các DB khác nhau **xen kẽ** giữa hai DC để chia tải ghi.
> - **Rủi ro của cold compute ở DR:**
>   - Khi thảm họa diện rộng, **nhiều khách hàng cùng failover** về một region, nên **capacity có thể khan hiếm**. Có thể dùng **capacity reservation**.
>   - Cần **Infrastructure as Code** (Terraform, CloudFormation) và **image dựng sẵn** để bật nhanh. Mô hình này còn gọi là **"Pilot Light"**: chỉ giữ phần lõi (DB) cháy sẵn.
> - **Diễn tập DR (DR drill)** định kỳ: một quy trình DR chưa từng chạy thử thì gần như chắc chắn **sẽ hỏng** khi cần thật. Cũng cần kế hoạch **failback** (quay về Mumbai khi đã khôi phục) và xử lý dữ liệu phát sinh ở Singapore trong thời gian đó.
> - **Đừng quên Cold Backup** ([bài 30](30-database-recovery-cold-backup.md)): toàn bộ kiến trúc này **không** bảo vệ khỏi **hỏng dữ liệu logic**, vì lệnh sai sẽ được replicate sang cả 3 DC. Vẫn phải có backup và PITR.

---

## 💡 Ý chính

> - Kiến trúc HA quy mô lớn điển hình có **3 DC**:
>   - **2 DC active ở rất gần nhau** (≤ 10 dặm), replicate **sync**.
>   - **1 DC DR ở xa** (khác thành phố hoặc quốc gia), replicate **async**.
> - **Ba tầng bảo vệ:**
>   - **Component** (replica trong DC).
>   - **Data center** (DC còn lại gánh toàn bộ, tức fault isolation).
>   - **Disaster** (DNS chuyển sang DR site).
> - **DR site:** DB và Queue là **warm** (luôn chạy, nhận async). Các thứ khác là **cold** (chỉ provision, bật khi cần).
> - **Thách thức chính:** giữ **state nhất quán** giữa các DC. Với RDBMS:
>   - Primary ở một DC, Secondary ở DC kia (**không cùng DC**).
>   - Mọi ghi đi về **Primary**.
>   - **Read replica không dùng để failover.**
> - **Chấp nhận mất một ít dữ liệu** khi DR (do async lag). Đổi lại, hệ thống sống sót qua thảm họa ở mức **DC, thành phố, thậm chí quốc gia**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "replication becomes easier if we have **master** kind of setup" | **master–master / multi-master** setup | Ngữ cảnh mô tả DB phân tán "ghi vào bất kỳ DB nào và tự đồng bộ", tức multi-master |
| "we may lose some data as part of **a synchronous** replication" | **asynchronous** replication | Đồng âm "a synchronous" / "asynchronous". Singapore dùng async |
| "there is a lag between **the application**" | lag **của replication** (giữa các DC) | Lỗi nhận dạng. Ý là replication lag |
| "we just have **provision capacities**" | **provisioned capacity** | Đã cấp phát sẵn tài nguyên nhưng không chạy |
| "**In** both these data centers can function as active" | **Both** these data centers can function as active | Thừa "In" |
| "functioning in **this data centers**" | **this data center** (Singapore) | Lỗi số ít/số nhiều |
| "Singapore one is a far located **data centers**" | far located **data center** | Lỗi số ít/số nhiều |
| "10 miles" | khoảng **16 km** | Quy đổi để tham khảo |
