# Bài 19: Những gì còn thiếu: ④ Self-healing (phát hiện và thay instance hỏng)

> Khả năng tiếp theo cần có từ deployment framework, sau [① Lifecycle](16-container-lifecycle-management.md), [② Addressing & Naming](17-addressing-naming-components.md) và [③ Scaling](18-scaling-instances.md): **tự phát hiện instance hỏng và thay bằng instance khỏe**.

---

## 1. Vấn đề

Khi ứng dụng đang chạy **production**, **một vài instance** của một thành phần **có thể gặp sự cố**:

- **sập (down)**;
- **không khỏe (unhealthy)**;
- **không phản hồi (unresponsive)**.

## 2. Framework cần làm hai việc

```
   ┌────────┐ ┌────────┐ ┌────────┐
   │ Svc #1 │ │ Svc #2 │ │ Svc #3 │      ① PHÁT HIỆN
   │  ✅    │ │  ❌    │ │  ✅    │  ──► "Svc #2 unhealthy / không phản hồi"
   └────────┘ └────────┘ └────────┘
                   │
                   ▼                   ② THAY THẾ
              loại Svc #2       ──►  tạo Svc #2' (instance khỏe)
                                        ┌────────┐
                                        │ Svc #2'│ ✅
                                        └────────┘
```

| # | Việc | Ý nghĩa |
|---|---|---|
| ① | **Phát hiện (detect)** | Nhận ra **instance nào** đã unhealthy hoặc không phản hồi |
| ② | **Thay thế (replace)** | **Thay instance lỗi** bằng **một instance khỏe** |

## 3. Tự làm hay dùng framework?

| Cách | Mô tả |
|---|---|
| **Tự automation** | **Có thể** tự viết script hoặc tooling để có khả năng này |
| **Dùng framework (Kubernetes)** | Có **sẵn** khả năng này |

> Đây là khả năng mà **bất kỳ deployment nào** cũng **được kỳ vọng** phải có, và Kubernetes cung cấp được.

---

> **📝 Bổ sung, ngoài bài giảng: liên hệ với bài cũ**
>
> - Bài này là **phiên bản tự động hóa** của cả phần fault detection và fault recovery trong module Reliability:
>   - **Phát hiện:** [reliability/18](../reliability/18-fault-detection-intro.md) (giới thiệu), [19](../reliability/19-failure-types-to-detect.md) (các loại lỗi), [20](../reliability/20-health-check-methods.md) (phương pháp health check), [22](../reliability/22-internal-cluster-monitoring.md) (giám sát nội bộ cluster).
>   - **Phục hồi:** [reliability/25](../reliability/25-stateless-recovery.md) (instance stateless: chỉ cần **khởi động bản mới**), [26](../reliability/26-stateful-failover-mechanisms.md) (instance stateful: phức tạp hơn).
> - Nó cũng **mở rộng** bài [① Lifecycle](16-container-lifecycle-management.md). Ở bài đó là **monitor và restart** **một** container. Ở bài này là **thay thế** instance hỏng **trong một nhóm**, kể cả khi **cả máy chết** thì phải dựng instance ở **máy khác**.

> **📝 Bổ sung, ngoài bài giảng: Kubernetes "tự chữa lành" thế nào**
>
> | Tình huống | Kubernetes phát hiện bằng | Phản ứng |
> |---|---|---|
> | Process chết hoặc crash | kubelet thấy container thoát | **Restart** container (theo `restartPolicy`, có backoff) |
> | Còn chạy nhưng **treo** (deadlock…) | **livenessProbe** thất bại | **Kill + restart** container |
> | Chưa sẵn sàng hoặc tạm quá tải | **readinessProbe** thất bại | **Rút khỏi load balancer** (EndpointSlice), **không** restart |
> | **Cả node (máy) chết** | Node mất heartbeat → `NotReady` | Sau vài phút, Pod bị **evict** và **tạo lại trên node khác** |
> | Số Pod ít hơn mong muốn | **ReplicaSet controller** so sánh `replicas` | **Tạo thêm Pod** cho đủ số lượng |
>
> ```yaml
> livenessProbe:            # "còn sống không?" → không: restart
>   httpGet: { path: /actuator/health/liveness, port: 8080 }
>   periodSeconds: 10
>   failureThreshold: 3
> readinessProbe:           # "nhận traffic được chưa?" → không: rút khỏi LB
>   httpGet: { path: /actuator/health/readiness, port: 8080 }
>   periodSeconds: 5
> ```
>
> - Tất cả đều dựa trên **reconciliation loop**: liên tục **so sánh trạng thái mong muốn** (desired state) với **trạng thái thực** (actual state), rồi sửa chênh lệch.
> - **Cạm bẫy thường gặp:**
>   - livenessProbe **gọi tới DB hoặc service khác**: khi DB chậm, **tất cả** Pod bị restart cùng lúc, gây **sự cố dây chuyền**. Liveness chỉ nên kiểm tra **bản thân process**.
>   - Timeout của probe **quá ngắn** khi app khởi động chậm (JVM): Pod bị kill liên tục. Dùng **startupProbe** cho giai đoạn khởi động.
>   - Self-healing **không sửa được bug**: nếu lỗi nằm trong code, Pod sẽ rơi vào vòng **CrashLoopBackOff**. Vẫn cần **logging và alerting** cho con người.

---

## 💡 Ý chính

> - Trong production, instance có thể **down, unhealthy hoặc không phản hồi**.
> - Deployment framework phải:
>   1. **phát hiện** instance lỗi;
>   2. **thay** nó bằng **instance khỏe**.
> - Có thể **tự automation**, nhưng **Kubernetes có sẵn**: probe, restart, ReplicaSet, dời Pod sang node khác.
> - Đây là **kỳ vọng tiêu chuẩn** với **mọi** deployment framework.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "So **it** may become unhealthy, unresponsive" | "**It** may become unhealthy **or** unresponsive" | Thừa "So", thiếu liên từ |
| "So our deployment should be such that we should be able to identify that some of our **instance has** become unhealthy" | "…identify that some of our **instances have** become unhealthy" | Sai số nhiều |
| "We can either do some automation to have that capability but with a framework like Kubernetes we can get that capability" | "We can **either** build some automation ourselves **or** get that capability **out of the box** with a framework like Kubernetes" | "either" thiếu vế "or", câu lủng củng |
