# Bài 04: Thách thức trong vận hành (Operations) và DevOps

> Mối quan tâm **cuối cùng** trong 3 nhóm thách thức ([bài 01](01-deployment-challenges-intro.md)): **vận hành (operations)**. Operations là gì, và cần lo những gì?

---

## 1. Bức tranh tổng thể: từ Development sang Operations

```
 ════════════════ DEVELOPMENT ════════════════        ═══════════════════════════ OPERATIONS ═══════════════════════════

  ┌──────┐  ┌───────┐  ┌──────┐  ┌──────────┐  ship  ┌───────────┐  ┌───────────┐  ┌───────────────────────────────────┐
  │ Code │─►│ Build │─►│ Test │─►│ Package  │───────►│ Provision │─►│ Configure │─►│ DEPLOY (rollout)                  │
  └──────┘  └───────┘  └──────┘  │ jar/war/ │        │ HW + SW   │  │ software  │  └────────────────┬──────────────────┘
                                 │ container│        └───────────┘  └───────────┘                   │
                                 │ /VM image│                                                      ▼
                                 └──────────┘                       ┌───────────────────────────────────────────────┐
                                      ▲                             │ LOGGING  ──►  MONITORING                      │
                                      │                             │               • liveness  • load              │
                                      │  sửa lỗi (khi cần gấp)       │               • performance • security events │
                                      │  → deliverable mới → rollout │               • correctness                   │
                                      │                             └──────┬──────────────┬──────────────┬──────────┘
                                      │                                    ▼              ▼              ▼
                                      └────────────────────────────── ROLLBACK        SCALE          BACKUP /
                                                                      (khi có lỗi)    up / down      RESTORE
```

### 1.1. Phía Development (quen thuộc)

1. **Viết code** → **build** → **test** → **đóng gói (package)** sang định dạng dùng được.
2. Định dạng gói có thể là **JAR**, **WAR**, hoặc gói khác, thậm chí là **image** của **container** hay **virtual machine**.
3. Cuối cùng gói được **giao (ship)** cho đội vận hành, ở định dạng **họ dùng được dễ dàng**.

→ Đó là **sản phẩm bàn giao (deliverables)** của đội phát triển.

### 1.2. Phía Operations bắt đầu

| Bước | Nội dung |
|---|---|
| **Provision** | **Trước khi deploy**, cấp phát **phần cứng**. Provisioning bao gồm **cả phần cứng lẫn phần mềm** |
| **Configure** | **Cấu hình phần mềm** (sẽ xem chi tiết sau) |
| **Deploy** | Triển khai deliverables của đội phát triển |

---

## 2. Ngay sau khi deploy: **Logging** và **Monitoring**

### 2.1. Logging

Bắt đầu **ngay khi phần mềm được deploy**. Mọi phần mềm đang chạy đều **ghi log**. Log có hai công dụng:
- **Xem sức khỏe (health)** của hệ thống.
- **Phân tích** hệ thống tốt hơn, tìm hiểu **những gì đã xảy ra trong quá khứ**.

### 2.2. Monitoring

Cũng bắt đầu **ngay lập tức**. Có thể dựa trên **log**, hoặc **theo dõi trực tiếp sức khỏe ứng dụng** ([reliability/20: health check](../reliability/20-health-check-methods.md)).

| Mục tiêu giám sát | Câu hỏi | Hành động khi có vấn đề |
|---|---|---|
| **Liveness** | Phần mềm **còn chạy** không? | Khởi động lại, failover ([reliability/18–23](../reliability/18-fault-detection-intro.md)) |
| **Load** (tải) | Tải hệ thống bao nhiêu? | Tải cao thì **scale** tương ứng |
| **Performance** | Hiệu năng có tốt không? | Hiệu năng kém **ảnh hưởng người dùng**, nên phải **xử lý** |
| **Security events** | Hệ thống có **đang bị đe dọa** không? Có user hay ai khác **đang cố xâm nhập**? | Chặn, điều tra ([module security](../security/00-overview.md)) |
| **Correctness** | Hệ thống có **hoạt động đúng** không? | Rollback, sửa lỗi |

---

## 3. Rollout và Rollback

```
  ROLLOUT (deploy bản mới)
       │
       ▼
  MONITOR "QUYẾT LIỆT" (aggressively)
       │
       ├── ổn ✅ ──► tiếp tục vận hành
       │
       └── có lỗi ❌ ──► ROLLBACK ngay (hành động TỨC THỜI duy nhất)
                              │
                              ├── lỗi cần sửa GẤP ──► Development sửa nhanh ──► deliverable mới ──► ROLLOUT lại
                              └── không gấp ──────► Development sửa khi thuận tiện
```

- Một lần deploy gọi là **rollout**. Việc **đầu tiên** sau rollout là **giám sát hệ thống thật sát sao**.
- **Phát hiện vấn đề** thì hệ thống **rollback** về bản cũ.
- **Hành động tức thời duy nhất là rollback.** Sau đó:
  - Lỗi **cần sửa ngay**: chuyển sang **development** sửa **rất nhanh**, tạo **deliverable mới**, rồi **rollout lại**.
  - Lỗi **không gấp**: development sửa **khi thuận tiện**.

### Vì sao phải **tự động hóa**?

- Tất cả những việc trên phải diễn ra **rất nhanh** và **tự động**, vì tự động hóa làm cho **mọi lần deploy có thể dự đoán được (predictable)**.
- Nếu làm tay sẽ có **lỗi do con người (manual errors)**. Trong hệ thống **quy mô lớn**, những lỗi này **rất đắt giá**.

> → **Mọi thứ phải được tự động hóa.**

---

## 4. Các hoạt động vận hành khác

### 4.1. Scaling

Theo dõi **tải** để **scale up / scale down** ứng dụng ([scalability/32: Auto scaling](../scalability/32-auto-scaling.md)).

### 4.2. Backup và khôi phục

Liên tục **sao lưu** hệ thống:

| Loại | Ví dụ | Đã học ở |
|---|---|---|
| **Hot backup** | **Replication** | [reliability/28](../reliability/28-database-recovery-hot-standby.md), [29](../reliability/29-database-recovery-warm-standby.md) |
| **Cold backup** | Backup **kiểu truyền thống**: sao lưu **ổ đĩa** hoặc **database** | [reliability/30](../reliability/30-database-recovery-cold-backup.md) |

Khi **xảy ra sự cố**, ta **dùng các bản backup**, **deploy** chúng, và **đưa hệ thống chạy lại**.

---

## 5. Mục tiêu của deployment

> 🎯 **Thiết kế (engineer) việc deploy** sao cho **mọi hoạt động vận hành** ở trên trở nên **dễ dàng hơn**.

Các bài tiếp theo sẽ xem **cách thiết kế hoặc kiến trúc hệ thống** để **vận hành trơn tru**.

---

## 6. DevOps: khép kín vòng lặp Dev và Ops

Nếu **ghép** quy trình **phát triển** và **vận hành** lại, cho chúng chạy trong **một vòng khép kín (closed loop)** và **tự động**, ta có **DevOps**.

```
                 ┌──────────── PHÁT TRIỂN (tự động) ────────────┐
                 │  develop → test → package → ship              │
                 ▼                                               │
     ┌──────────────────────┐                        ┌───────────┴──────────┐
     │   DEV                │      VÒNG KHÉP KÍN     │   OPS                │
     │                      │◄──── phản hồi lỗi ─────│                      │
     └──────────────────────┘                        └──────────────────────┘
                 │                                               ▲
                 └──────────── VẬN HÀNH (tự động) ───────────────┘
                    deploy → log → monitor → scale → failover → rollback
```

| Bước | Tự động thế nào |
|---|---|
| Develop → **test, package, ship** | **Tự động**. **Không ai phải nhặt lên** để mang đi deploy |
| **Deploy** | Tự động lấy **image** về và deploy |
| **Logging** | Tự động |
| **Monitoring** | Tự động |
| **Scaling** | Tự động |
| **Failover** khi có lỗi | Tự động |
| **Rollback** bản deploy bị lỗi | Hệ thống phải rollback được **với rất ít can thiệp thủ công** |

> → Những gì diễn ra trong operations, và ta đang tìm **giải pháp kỹ thuật** để **hỗ trợ vận hành tự động**.

---

> **📝 Bổ sung, ngoài bài giảng: các khái niệm vận hành hiện đại**
>
> | Khái niệm | Ý nghĩa |
> |---|---|
> | **CI/CD pipeline** | Hiện thực hóa phần "develop → test → package → ship → deploy tự động" (Jenkins, GitLab CI, GitHub Actions, Azure DevOps, Argo CD) |
> | **Observability: 3 trụ cột** | **Logs** (sự kiện), **Metrics** (số đo theo thời gian: CPU, latency, error rate), **Traces** (theo dõi một request đi qua nhiều service). Chuẩn mở: **OpenTelemetry** |
> | **4 Golden Signals** (Google SRE) | **Latency, Traffic, Errors, Saturation**: bộ chỉ số tối thiểu nên giám sát cho mọi service |
> | **SLI / SLO / Error budget** | Đặt mục tiêu (vd: 99.9% request thành công, [reliability/06](../reliability/06-availability-targets.md)). Còn "ngân sách lỗi" thì tiếp tục release. Hết thì tạm dừng tính năng mới để tập trung ổn định |
> | **Rollback vs Roll-forward** | Rollback: quay về bản cũ. **Roll-forward**: sửa nhanh rồi deploy bản mới hơn. Rollback **khó** khi đã **đổi schema DB** không tương thích ngược, nên cần mẫu **expand–contract** ([bài 02](02-application-deployment-challenges.md)) |
> | **Feature flags** | Tách **deploy** (đưa code lên) khỏi **release** (bật tính năng). Có lỗi thì **tắt flag**, không cần rollback cả bản |
> | **Automated rollback** | Canary/progressive delivery (Argo Rollouts, Flagger) tự **rollback** khi metrics vượt ngưỡng. Xem các chiến lược ở cuối module |
> | **Correctness monitoring** | **Synthetic monitoring** (robot giả lập user chạy kịch bản), theo dõi **chỉ số nghiệp vụ** (số đơn hàng/phút giảm đột ngột là dấu hiệu lỗi) |
> | **Security events** | Tập trung log vào **SIEM**, cảnh báo đăng nhập bất thường, quét lỗ hổng image |
> | **Backup** | Phải **diễn tập khôi phục (restore drill)** định kỳ. Backup chưa từng restore thử thì **chưa chắc dùng được** ([reliability/32](../reliability/32-failover-best-practices.md)) |
> | **Incident management** | On-call, runbook, **postmortem không đổ lỗi (blameless)** |

---

## 💡 Ý chính

> - **Development:** code → build → test → **package** (JAR/WAR, container/VM image) → **ship** cho Ops ở dạng dễ dùng.
> - **Operations:** **provision** phần cứng và phần mềm → **configure** → **deploy**. Ngay sau đó là:
>   - **Logging**: xem sức khỏe, phân tích những gì đã xảy ra.
>   - **Monitoring**: **liveness, load, performance, security events, correctness**.
> - **Rollout** xong thì **giám sát sát sao**. Có lỗi thì **rollback**, hành động tức thời duy nhất.
>   - Lỗi gấp: dev sửa nhanh, tạo deliverable mới, **rollout lại**.
>   - Lỗi không gấp: sửa khi thuận tiện.
> - **Mọi thứ phải tự động**, để deploy **dự đoán được** và tránh **lỗi thủ công** (rất đắt ở quy mô lớn).
> - Vận hành còn gồm:
>   - **scale up/down** theo tải;
>   - **backup**: **hot** (replication) và **cold** (sao lưu đĩa/DB), dùng để **khôi phục** khi có sự cố.
> - **Mục tiêu:** thiết kế deployment để **mọi hoạt động vận hành dễ dàng**.
> - **DevOps:** ghép Dev và Ops thành **vòng khép kín tự động**: test, package, ship, deploy, log, monitor, scale, failover đều tự động, rollback với **rất ít can thiệp tay**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "they can even be **measures** of containers, virtual machines" | they can even be **images** of containers or virtual machines | Nghe nhầm images → measures |
| "the role of operations team **start**" | the role of the operations team **starts** | Sai ngữ pháp |
| "**They before deploying the provision, the hardware**" | **Before deploying, they provision the hardware** | Trật tự từ |
| "Any software that is running **is logs** some messages" | Any software that is running **logs** some messages | Thừa "is" |
| "Is our **sec** system under threat?" | Is our system under threat? | Nói vấp |
| "if **there there** is any issue" | if there is any issue | Lặp từ |
| "All these things **have to be happen**" | All these things **have to happen** | Sai ngữ pháp |
| "there can be **manual letters**… **manual letters** can be very costly" | **manual errors** | Nghe nhầm errors → letters (2 lần) |
| "we have to **scale or scale down**" | **scale up or scale down** | Thiếu "up" |
| "They can be **hard backups** like replication" | **hot backups** like replication | Nghe nhầm hot → hard |
| "backups of **hard desks** or databases **and in case whatever**" | backups of **hard disks** or databases | Nghe nhầm + câu bị cắt |
| "if something fails **fail over take happens** automatically" | if something fails, **failover happens** automatically | Nói vấp |
| "roll back any deployment… **by some little manual intervention**" | **with very little manual intervention** | Dùng từ sai |
