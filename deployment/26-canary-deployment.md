# Bài 26: Chiến lược nâng cấp ②: Canary Deployment

> Chiến lược tiếp theo sau [Rolling Update](25-rolling-update-strategy.md): **Canary deployment**, tức là **thả bản mới cho một phần nhỏ traffic trước**.

---

## 1. Khi nào dùng canary?

| Tình huống | Giải thích |
|---|---|
| Có một **bản sửa lỗi (fix)** hoặc **tính năng (feature)** mà ta **không thật sự tự tin** | |
| **Không thể test kỹ** trong môi trường test | Dữ liệu, tải và hành vi người dùng thật **không tái hiện được** |
| → **Cách duy nhất** để test | Cho **một lượng request thật** trên **production** đi vào tính năng hoặc bản sửa đó |

---

## 2. Cách làm

```
 Giai đoạn 1: THẢ THỬ (canary)
   Load Balancer ──► [v1][v1][v1][v1][v1][v1][v1][v1][v1] [v2]
                      └──────────── ~90% request ─────────┘ └ ~10% ┘
                                          │
                       theo dõi … cho tới khi TỰ TIN tính năng chạy tốt
                                          │
                 ┌────────────────────────┴────────────────────────┐
             CÓ VẤN ĐỀ ❌                                       ỔN ✅
     thiệt hại chỉ ở ~10% request                 Giai đoạn 2: MỞ RỘNG dần
     → gỡ v2, quay về v1                [v1]…[v2][v2][v2] → … → [v2] × toàn bộ
                                         nhiều request hơn → TẤT CẢ request
```

1. Trong **node pool** hiện có, **chỉ release tính năng mới trên vài node**.
2. **Giữ** bản mới trên **số node rất hạn chế** đó **cho tới khi tự tin** tính năng chạy ổn.
3. Trong thời gian đó, **chỉ một phần nhỏ request** đi vào **phiên bản mới**.
4. Khi chắc chắn **không có gì sai**, **triển khai lên các node khác**: **nhiều request hơn**, rồi tới **toàn bộ request**.

---

## 3. Lợi ích: giới hạn thiệt hại

| Nếu bản mới có lỗi | |
|---|---|
| **Không** phải **mọi request** hay **số đông người dùng** bị ảnh hưởng | |
| Thiệt hại **chỉ giới hạn** ở **một số ít request** | → chỉ **số ít khách hàng** gặp phải bản sửa hoặc tính năng lỗi |

> **Tóm lại:** canary = **thử bản mới trên production với một phần nhỏ traffic**, **ổn thì mở rộng dần**, **lỗi thì thiệt hại nhỏ**.

---

> **📝 Bổ sung, ngoài bài giảng: nguồn gốc tên gọi**
>
> - **"Canary"** là **chim hoàng yến**. Thợ mỏ than xưa mang chim hoàng yến xuống hầm. Chim **nhạy với khí độc** (CO), nên **chết trước** người, và đó là **tín hiệu cảnh báo sớm**.
> - Phần nhỏ instance chạy bản mới **đóng vai "con chim"**: nếu có vấn đề, nó **lộ ra trước** khi ảnh hưởng tới cả hệ thống.

> **📝 Bổ sung, ngoài bài giảng: chia traffic theo số node hay theo trọng số**
>
> | Cách | Ví dụ | Ưu / nhược |
> |---|---|---|
> | **Theo tỷ lệ node** (như bài giảng) | 1/10 node chạy v2 → ~10% traffic | Đơn giản. Nhưng **muốn 1% thì cần 100 node** |
> | **Theo trọng số (weight) ở LB / mesh** | 1% traffic tới v2, **bất kể** số instance | Linh hoạt. Cần LB, Ingress hoặc service mesh hỗ trợ |
> | **Theo đặc điểm request** | Header `X-Canary: true`, **nhân viên nội bộ**, **một vùng địa lý**, **% user cố định** (hash userId) | Kiểm soát **ai** dùng bản mới. **Cùng một user luôn vào cùng phiên bản**, nên trải nghiệm nhất quán |
>
> | Nền tảng | Công cụ canary |
> |---|---|
> | Kubernetes (cơ bản) | **Hai Deployment** (v1, v2) có **cùng nhãn** sau một Service. Tỷ lệ traffic xấp xỉ **tỷ lệ replicas** |
> | Kubernetes (nâng cao) | **Argo Rollouts**, **Flagger**: tăng dần % và **tự rollback** theo metric. **Istio / Linkerd / Gateway API** `HTTPRoute` dùng weight |
> | AWS | **ALB weighted target groups**. **CodeDeploy** (`Canary10Percent5Minutes`…) cho ECS và Lambda. **Lambda alias** chia traffic theo trọng số. **API Gateway canary stage** |

> **📝 Bổ sung, ngoài bài giảng: "tự tin" bằng cách nào? Theo dõi metric**
>
> - **So sánh canary với baseline** (bản v1 **đang chạy cùng lúc**):
>   - **tỷ lệ lỗi** (HTTP 5xx, exception);
>   - **độ trễ** (p95, p99, liên hệ [system-performance](../system-performance/00-overview.md));
>   - **tài nguyên** (CPU, memory, GC);
>   - **chỉ số nghiệp vụ**: tỷ lệ chuyển đổi, số đơn hàng, thanh toán thành công…
> - Đặt **ngưỡng tự động rollback**. Ví dụ: error rate của canary > baseline + 1% thì **tự gỡ**. Đây là **automated canary analysis** (Kayenta, Argo Rollouts AnalysisTemplate).
> - Cần **đủ traffic và đủ thời gian** để kết luận có ý nghĩa thống kê. Với hệ thống ít traffic, **1%** trong 5 phút có thể chỉ là **vài request**.

> **📝 Bổ sung, ngoài bài giảng: các lưu ý**
>
> - Canary vẫn là **hai phiên bản chạy song song**. Vì vậy **mọi yêu cầu tương thích ngược** của rolling update (API, **schema DB**, message) **vẫn áp dụng** ([20](20-rolling-upgrades.md), [25](25-rolling-update-strategy.md)). Lỗi **làm hỏng dữ liệu** trong DB dùng chung **không** bị "giới hạn" bởi canary.
> - Canary **không thay thế** việc test. Nó là **lớp phòng thủ cuối**, sau unit, integration và staging test.
> - **Feature flag** là cách bổ sung: deploy code cho **mọi node** nhưng **tắt** tính năng, rồi **bật dần** theo % user, và **tắt ngay** khi có lỗi mà **không cần deploy lại**. Công cụ: LaunchDarkly, Unleash, OpenFeature.
>
> | | **Rolling** | **Canary** |
> |---|---|---|
> | Mục đích chính | Nâng cấp **không downtime** | **Giảm rủi ro**: thử với ít người trước |
> | Tốc độ | Thay **liên tục** tới hết | **Dừng ở mức nhỏ** một thời gian để quan sát |
> | Kiểm soát traffic | Theo tiến độ thay node | **Có chủ đích** (% hoặc nhóm user) |
> | Rollback | Chậm (rolling ngược) | **Nhanh**: chỉ gỡ vài instance canary |

---

## 💡 Ý chính

> - **Canary** dùng khi có **fix hoặc feature chưa chắc chắn**, **không test kỹ được** ở môi trường test. **Cách duy nhất** là thử với **request thật trên production**.
> - Cách làm:
>   - **chỉ release lên vài node** trong pool, nên **chỉ một phần nhỏ request** vào bản mới;
>   - **giữ** như vậy **cho tới khi tự tin**;
>   - sau đó **mở rộng dần** lên các node khác, tới **toàn bộ request**.
> - Lợi ích: nếu có lỗi, **thiệt hại chỉ giới hạn ở số ít request và khách hàng**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "a feature **about which** we are not very confident **about**" | "a feature **that** we are not very confident about" | Lặp giới từ |
| "on **few** nodes, we release that feature" | "on **a few** nodes, we release that feature" | *few* (gần như không) ≠ *a few* (một vài) |
| "on **very limited number** of nodes" | "on **a very limited number** of nodes" | Thiếu mạo từ |
| "**for that much time till** we are confident" | "**until** we are confident" | Diễn đạt lủng củng |
| "the damage is not exposed to every request **to large number** of users" | "the damage is not exposed to every request **or to a large number** of users" | Thiếu liên từ và mạo từ |
| "The damage is basically restricted to **smaller** number of requests" | "…restricted to **a small** number of requests" | Thiếu mạo từ, so sánh hơn không có đối tượng |
| "**small number of customers** are exposed" | "**only a small number of** customers are exposed" | Thiếu mạo từ |
| "which will expose it to **larger number** of requests" | "…to **a larger number** of requests" | Thiếu mạo từ |
