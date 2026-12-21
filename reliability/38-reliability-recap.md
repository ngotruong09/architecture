# 38. Tổng kết module Reliability (Reliability Recap)

> 🎉 Chúc mừng bạn đã hoàn thành chủ đề **Reliability**! Bài này điểm lại nhanh mọi thứ đã học. Cuối bài có **mục lục đầy đủ** dẫn tới tất cả các bài trong module.

---

## 1. Bản đồ tư duy toàn module

```
                                 HỆ THỐNG CÓ KHẢ NĂNG PHỤC HỒI CAO
                                    (HIGHLY RESILIENT SYSTEM)
                                              │
        ┌──────────────────┬──────────────────┼──────────────────┬──────────────────┐
        ▼                  ▼                  ▼                  ▼                  ▼
  ① KHÁI NIỆM       ② REDUNDANCY      ③ FAULT DETECTION   ④ FAILOVER /       ⑤ STABILITY
  Availability,     (dự phòng)        (phát hiện lỗi –    RECOVERY           PATTERNS
  Reliability,      • Tìm SPOF         TỰ ĐỘNG)           (TỰ ĐỘNG)          • Client:
  Fault Tolerance   • Hot / Warm /    • External monitor  • Stateless          Timeout, Retry,
                      Cold            • Heartbeat/cluster • Stateful: VIP,     Circuit Breaker
                    • Stateless vs                          Registry, DNS,   • Server:
                      Stateful                              Router             Fail Fast,
                                                          • LB, DB (hot/       Shed Load,
                                                            warm/cold)         Back Pressure
```

---

## 2. Những gì đã học

### ① Availability, Reliability và Fault Tolerance
- Hiểu **Availability** (sẵn sàng) và **Reliability** (tin cậy) là gì.
- Cách **thiết kế Fault Tolerance** (chịu lỗi) vào hệ thống để đạt **high availability** và **high reliability**.

### ② Redundancy (Dự phòng): bước đầu tiên
- Muốn hệ thống chịu lỗi, việc **đầu tiên** là **provision redundancy**:
  1. **Xác định mọi Single Point of Failure (SPOF)**.
  2. **Cấp redundancy** cho từng SPOF.

| Loại redundancy | Dùng khi | Ghi chú |
|-----------------|----------|---------|
| 🔥 **Hot / Active** | Cần **availability cực cao** | Đắt nhất |
| 🌡️ **Warm** | **Đủ tốt** khi không cần availability cực cao | Thường là lựa chọn cân bằng, vì hot thì **tốn kém** |
| 🧊 **Cold backup** | **Chống thảm họa**. **Bắt buộc** cho DB phòng khi **dữ liệu bị hỏng** | Khi DB hỏng dữ liệu, hot hay warm **không cứu được** (replica hỏng theo) |

**Stateless và Stateful redundancy:**

| | Stateless | Stateful |
|---|-----------|----------|
| Độ khó | **Rất dễ** | **Khó hơn một chút** |
| Hệ quả thiết kế | Thêm một lý do để **giữ service stateless** | Làm được, nhưng cần replication và failover phức tạp hơn |

### ③ Fault Detection (Phát hiện lỗi)
- Có redundancy rồi thì việc tiếp theo là **phát hiện lỗi**.
- Phải phát hiện **tự động**. Chỉ khi đó mới **phát hiện nhanh** và **chuyển sang failover** kịp thời.

### ④ Failover (Chuyển đổi dự phòng): bước cuối
- Có redundancy, đã phát hiện lỗi, thì bước cuối là **failover**.
- Failover cho **stateless component** và cho **stateful component**, và đã học cách xây dựng các cơ chế này.
- ⭐ **Điểm quan trọng nhất:** failover phải **tự động**. Phát hiện vấn đề là **failover ngay lập tức**.

### ⑤ Stability Patterns (Các mẫu ổn định)

| Phía | Pattern |
|------|---------|
| **Client** | **Timeouts**, **Retries**, **Circuit Breaker** |
| **Server** | **Fail Fast**, **Shed Load**, **Back Pressure** |

---

## 3. Công thức tổng quát

```
   Redundancy  +  Tự động phát hiện lỗi  +  Tự động failover  +  Stability patterns
   (loại SPOF)    (monitor, heartbeat)      (stateless/stateful)  (client + server)
        │                 │                        │                     │
        └─────────────────┴────────────┬───────────┴─────────────────────┘
                                       ▼
                 HIGH AVAILABILITY + HIGH RELIABILITY
                                       =
                        🛡️ HIGHLY RESILIENT SYSTEM
```

> Làm **tất cả** những việc trên, ta có hệ thống **highly available** và **highly reliable**. Gộp lại, gọi là **hệ thống có khả năng phục hồi cao (highly resilient system)**.

---

## 4. Mục lục đầy đủ module Reliability

### Phần A: Failures và các khái niệm nền tảng
| # | Bài |
|---|-----|
| 00 | [Tổng quan module Reliability](00-overview.md) |
| 01 | [Failures trong hệ thống quy mô lớn](01-failures-in-large-scale-systems.md) |
| 02 | [Các loại Partial Failure](02-partial-failure-types.md) |
| 03 | [Giới thiệu Reliability Engineering](03-reliability-engineering-intro.md) |
| 04 | [Reliability](04-reliability.md) |
| 05 | [Availability](05-availability.md) |
| 06 | [Mục tiêu Availability (số 9, SLA)](06-availability-targets.md) |
| 07 | [Fault Tolerance](07-fault-tolerance.md) |
| 08 | [Giới thiệu thiết kế Fault Tolerance](08-fault-tolerance-design-intro.md) |
| 09 | [Các bước thiết kế Fault-Tolerant](09-fault-tolerant-design-steps.md) |

### Phần B: Redundancy
| # | Bài |
|---|-----|
| 10 | [Redundancy](10-redundancy.md) |
| 11 | [Các loại Redundancy: Hot / Warm / Cold](11-redundancy-types-hot-warm-cold.md) |
| 12 | [Single Points of Failure](12-single-points-of-failure.md) |
| 13 | [Redundancy cho Stateless Components](13-redundancy-stateless-components.md) |
| 14 | [Redundancy cho Stateful Components](14-redundancy-stateful-components.md) |
| 15 | [Redundancy cho Load Balancers](15-redundancy-load-balancers.md) |
| 16 | [Redundancy cho Infrastructure](16-redundancy-infrastructure.md) |
| 17 | [Datacenter Redundancy](17-datacenter-redundancy.md) |

### Phần C: Fault Detection
| # | Bài |
|---|-----|
| 18 | [Giới thiệu Fault Detection](18-fault-detection-intro.md) |
| 19 | [Các loại lỗi cần phát hiện](19-failure-types-to-detect.md) |
| 20 | [Các phương pháp Health Check](20-health-check-methods.md) |
| 21 | [External Monitoring Service](21-external-monitoring-service.md) |
| 22 | [Internal Cluster Monitoring (Heartbeat)](22-internal-cluster-monitoring.md) |
| 23 | [Tổng kết Fault Detection](23-fault-detection-recap.md) |

### Phần D: Fault Recovery / High Availability
| # | Bài |
|---|-----|
| 24 | [Giới thiệu Fault Recovery](24-fault-recovery-intro.md) |
| 25 | [Stateless Recovery](25-stateless-recovery.md) |
| 26 | [Cơ chế Stateful Failover (VIP, Registry, DNS, Router)](26-stateful-failover-mechanisms.md) |
| 27 | [Khôi phục Load Balancer](27-load-balancer-recovery.md) |
| 28 | [Khôi phục Database – Hot Standby](28-database-recovery-hot-standby.md) |
| 29 | [Khôi phục Database – Warm Standby](29-database-recovery-warm-standby.md) |
| 30 | [Khôi phục Database – Cold Backup](30-database-recovery-cold-backup.md) |
| 31 | [Tổng hợp: HA trong hệ thống quy mô lớn](31-high-availability-large-scale-architecture.md) |
| 32 | [Best Practices cho Failover](32-failover-best-practices.md) |

### Phần E: System Stability
| # | Bài |
|---|-----|
| 33 | [Giới thiệu System Stability](33-system-stability-intro.md) |
| 34 | [Timeouts](34-timeouts.md) |
| 35 | [Retries](35-retries.md) |
| 36 | [Circuit Breaker](36-circuit-breaker.md) |
| 37 | [Fail Fast, Shed Load, Back Pressure](37-fail-fast-shed-load-back-pressure.md) |
| 38 | **Tổng kết module Reliability** (bài này) |

---

> 📝 **Bổ sung, ngoài bài giảng:** **Bulkhead** (chia ngăn tài nguyên) là một stability pattern phổ biến mà khóa học **không đề cập**. Ý tưởng: dành **pool thread hoặc connection riêng** cho từng dependency, để một dependency chậm (như B1 ở [bài 34](34-timeouts.md)) chỉ làm cạn **ngăn của nó**, không kéo sập toàn bộ service. Tên gọi lấy từ **vách ngăn kín nước** trên thân tàu: một khoang thủng thì tàu vẫn không chìm. Bulkhead thường dùng cùng Timeout và Circuit Breaker, ví dụ trong Resilience4j.

---

## 💡 Ý chính

> - Ba bước thiết kế chịu lỗi:
>   1. **Redundancy**: tìm SPOF, chọn hot, warm hoặc cold.
>   2. **Phát hiện lỗi tự động**.
>   3. **Failover tự động**, cho cả stateless và stateful.
> - **Hot** cho availability cực cao. **Warm** đủ tốt trong đa số trường hợp và rẻ hơn. **Cold backup** chống thảm họa và **bắt buộc** cho DB (chống hỏng dữ liệu).
> - **Giữ service stateless** để redundancy và recovery dễ dàng.
> - **Stability patterns:**
>   - **Client:** Timeout, Retry, Circuit Breaker.
>   - **Server:** Fail Fast, Shed Load, Back Pressure.
> - Tất cả cộng lại tạo nên **hệ thống highly resilient**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "Once we have **provision** the redundancy" | have **provisioned** | Thiếu "-ed" |
| "**we want to keep our services, or that's one more reason** to keep our services stateless" | ...đó là **thêm một lý do** để giữ service stateless | Giảng viên tự sửa lời giữa câu |
| "detect them in an automated fashion. **Then only** we'll be able to..." | **Only then** will we be able to... | Cấu trúc kiểu nói Ấn Độ, nghĩa là "chỉ khi đó" |
| "reliability **topic**" | reliability **module** | Giảng viên dùng "topic" cho cả module |
