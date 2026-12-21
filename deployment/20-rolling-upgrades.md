# Bài 20: Những gì còn thiếu: ⑤ Upgrades (ví dụ: Rolling Upgrade)

> Khả năng tiếp theo cần có từ deployment framework: **nâng cấp phiên bản** khi đang chạy production. Bài này dùng **rolling upgrade** làm ví dụ.

---

## 1. Nhìn lại: các khả năng vận hành đã nêu

| # | Khả năng | Bài |
|---|---|---|
| ① | **Start / stop** instance (lifecycle) | [16](16-container-lifecycle-management.md) |
| ② | **Địa chỉ và tên** (addressing & naming) | [17](17-addressing-naming-components.md) |
| ③ | **Tăng số instance** (scaling) | [18](18-scaling-instances.md) |
| ④ | **High availability**: phát hiện và thay instance hỏng | [19](19-self-healing-instances.md) |
| ⑤ | **Upgrades** | **bài này** |

> Mục tiêu: deployment framework **có sẵn** các khả năng này, để ta **không phải tự xây automation** cho chúng.

---

## 2. Có nhiều kiểu upgrade

| Kiểu | Ý tưởng ngắn |
|---|---|
| **Rolling upgrade** | Thay **dần từng instance** cũ bằng instance mới. **Hay dùng nhất** |
| **Blue-green deployment** | Dựng **nguyên một môi trường mới** (green) song song với môi trường cũ (blue), rồi **chuyển traffic một lần** |
| **A/B deployment** | Chia người dùng theo **nhóm** để so sánh hai phiên bản |
| **Canary release** | Cho **một phần nhỏ** traffic sang bản mới trước, ổn thì tăng dần |

> Bài này lấy **rolling upgrade** làm ví dụ để chứng minh ta **cần khả năng upgrade** trong môi trường deploy. Các kiểu còn lại sẽ học sau, theo [roadmap](00-overview.md).

---

## 3. Rolling upgrade hoạt động thế nào

Giả sử có **4 instance** của một thành phần, **tất cả đang chạy v1**, cần nâng lên **v2**.

```
 Bước 0 (ban đầu)   [v1] [v1] [v1] [v1]                 tổng = 4
 Bước 1 (thêm v2)   [v1] [v1] [v1] [v1] [v2]            tổng = 5  ← thêm TRƯỚC
 Bước 2 (bớt v1)    [v1] [v1] [v1]      [v2]            tổng = 4  ← rồi mới bớt
 Bước 3 (thêm v2)   [v1] [v1] [v1]      [v2] [v2]       tổng = 5
 Bước 4 (bớt v1)    [v1] [v1]           [v2] [v2]       tổng = 4
   …                         (lặp lại)
 Kết thúc                               [v2] [v2] [v2] [v2]   tổng = 4 ✅
```

| Nguyên tắc | Ý nghĩa |
|---|---|
| **Thêm trước, bớt sau** | **Không giảm** công suất hiện có: thêm vài instance **v2** trước |
| **Từng cái một, từ từ** | Gỡ dần instance **v1**, **vừa gỡ cũ vừa thêm mới** |
| **Không bao giờ dưới mức ban đầu** | **Tại mọi thời điểm**, tổng số instance **≥ số ban đầu** (4) |
| **Kết thúc** | Toàn bộ là **v2**, **số lượng bằng ban đầu** |

> Đây là việc **thường xuyên phải làm** khi đang ở production.

---

> **📝 Bổ sung, ngoài bài giảng: rolling update trong Kubernetes**
>
> Mô tả của giảng viên ("không bao giờ dưới số ban đầu") ứng với cấu hình **`maxUnavailable: 0`**, **`maxSurge: 1`**:
>
> ```yaml
> apiVersion: apps/v1
> kind: Deployment
> metadata:
>   name: order-service
> spec:
>   replicas: 4
>   strategy:
>     type: RollingUpdate
>     rollingUpdate:
>       maxSurge: 1          # được phép THÊM tối đa 1 Pod vượt 4 (→ 5)
>       maxUnavailable: 0    # KHÔNG được phép thiếu Pod nào dưới 4
>   template:
>     spec:
>       containers:
>         - name: app
>           image: registry.example.com/order-service:2.0.0   # đổi tag → bắt đầu rolling
>           readinessProbe:
>             httpGet: { path: /actuator/health/readiness, port: 8080 }
> ```
>
> - **Mặc định** của Kubernetes là `maxSurge: 25%`, `maxUnavailable: 25%`. Như vậy công suất **có thể giảm tạm thời**, khác với mô tả trong bài. Muốn đúng như giảng viên nói thì phải đặt `maxUnavailable: 0`.
> - **readinessProbe là bắt buộc**: Kubernetes chỉ gỡ Pod v1 khi Pod v2 **đã sẵn sàng**. Không có probe thì Pod v2 "chạy" nhưng chưa phục vụ được vẫn bị tính là xong.
> - Lệnh hữu ích:
>   - `kubectl rollout status deployment/order-service`: theo dõi tiến trình;
>   - `kubectl rollout undo deployment/order-service`: **rollback** về bản trước;
>   - `kubectl rollout pause` / `resume`: tạm dừng giữa chừng để quan sát.

> **📝 Bổ sung, ngoài bài giảng: điều kiện để rolling upgrade an toàn**
>
> - Trong lúc rolling, **v1 và v2 chạy song song** và cùng nhận traffic. Vì vậy:
>   - **API phải tương thích ngược**: client hoặc service khác có thể gọi lúc vào v1, lúc vào v2.
>   - **Schema DB** phải dùng được cho **cả hai phiên bản**. Áp dụng mô hình **expand → migrate → contract**: thêm cột mới trước, deploy code, **xóa cột cũ ở lần deploy sau**.
>   - **Message trong queue** (Kafka/SQS) do v1 tạo phải được v2 đọc được, và ngược lại.
> - **Graceful shutdown**: khi gỡ instance v1, phải **ngừng nhận request mới** và **xử lý xong request đang chạy**. Trong Kubernetes dùng `preStop` + `terminationGracePeriodSeconds`; trong Spring Boot dùng `server.shutdown=graceful`.
> - **Session**: nếu instance giữ session trong bộ nhớ (stateful), khi gỡ instance thì user bị đăng xuất. Đây là lý do nên để tầng web stateless ([scalability/09](../scalability/09-stateless-replication-web-app.md)).
> - **Cần thêm tài nguyên**: với `maxSurge` thì phải có chỗ cho instance thứ 5.

---

## 💡 Ý chính

> - Các khả năng vận hành đã nêu: start/stop, addressing, scaling, HA. Framework nên **có sẵn** để ta không phải tự xây automation.
> - Khả năng tiếp theo: **upgrade** khi đang production. Có nhiều kiểu: **rolling**, **blue-green**, **A/B**, **canary**.
> - **Rolling upgrade**:
>   - **thêm instance v2 trước**, rồi **gỡ dần v1**, **từng cái một**;
>   - **tại mọi thời điểm**, tổng số instance **không ít hơn ban đầu**;
>   - kết thúc: **toàn bộ v2**, **cùng số lượng**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "so **be it** starting, stopping, **the instances**" | "be it starting **or** stopping instances" | Thừa "the", thiếu liên từ |
| "we expect that our deployment framework **should have this, have those** capabilities" | "…should have those capabilities" | Lặp từ |
| "**one of the kind of, there are many kind** of upgrades" | "there are many **kinds** of upgrades" | Câu bị ngắt, sai số nhiều |
| "**AB** deployments" | **A/B** deployments | Thuật ngữ |
| "**1080 releases**" | **canary releases** | Nghe nhầm, nhiều khả năng là *canary*. Roadmap của module có canary |
| "we need to upgrade them to **their version to**" | "we need to upgrade them to **version 2**" | Nghe nhầm ("to" → "two") |
| "upgrade them … **right now** we have all instances of version one" | "**Right now**, all instances are version 1" | Tách câu |
| "At no point in time **our total number of instances become lesser**" | "At no point in time **does** our total number of instances **become less**" | Sai ngữ pháp |
| "we are left with **new all versions with new instances**" | "we are left with **all instances on the new version**" | Câu lộn xộn |
