# Bài 29: Chiến lược nâng cấp ⑤ (cuối): A/B Testing

> Chiến lược nâng cấp **cuối cùng**, sau [Rolling](25-rolling-update-strategy.md), [Canary](26-canary-deployment.md), [Recreate](27-recreate-deployment.md) và [Blue-Green](28-blue-green-deployment.md): **A/B testing**.

---

## 1. A/B testing **giống** cái gì?

| So với | Kết luận |
|---|---|
| **Blue-Green** | Nghe **có vẻ giống**, nhưng **hoàn toàn KHÔNG phải** Blue-Green |
| **Canary** | **Giống canary hơn**, nhưng **không hẳn là một cách deploy**, vì nó **cần viết thêm code**, **tinh vi hơn** canary |

---

## 2. Cách hoạt động

### 2.1. Code cũ và code mới **cùng nằm trong một bản deploy**

```
 ┌──────────────────── MỘT instance (cùng bản deploy) ───────────────────┐
 │                                                                       │
 │   Request ──► [ Feature toggle / "smart logic": user này là ai? ] ───┐ │
 │                         │                                         │  │ │
 │                  nhóm A (đa số)                           nhóm B (đã chọn)
 │                         ▼                                         ▼    │
 │                 ┌──────────────┐                        ┌──────────────┐
 │                 │  CODE CŨ (A) │                        │ CODE MỚI (B) │
 │                 │  nút XANH    │                        │  nút XANH    │
 │                 │  DƯƠNG 🔵    │                        │  LÁ 🟢       │
 │                 └──────────────┘                        └──────────────┘
 └───────────────────────────────────────────────────────────────────────┘
                          │                                         │
                          └──────── ĐO HÀNH VI người dùng ──────────┘
                                   (click rate, doanh thu…)
```

- **Viết feature toggle**: các **cờ (flag)** hoặc **logic thông minh** để **theo dõi** **user nào** được **chuyển sang code mới**.
- **Code cũ và code mới chạy đồng thời** **trong cùng một bản deploy**: **mỗi instance** đều **chứa cả hai**.
- **Code mới chỉ bật** trong **một số điều kiện**, thường là khi **một user** hoặc **một nhóm user** cụ thể gửi request.
- Request được **chia** dựa trên **logic thông minh** **phân biệt user là ai**.

### 2.2. Mục đích: đo **hành vi** và **giá trị kinh doanh**

- Với những **user chạy code mới**, ta **kiểm tra hành vi** của họ: hành vi đó có **mang lại nhiều giá trị kinh doanh hơn** cho tổ chức không?
- A/B testing **so sánh hành vi** của **hai biến thể tính năng** (feature variants).

---

## 3. Ví dụ: màu nút

| Biến thể | Giao diện | Click rate |
|---|---|---|
| **A** (cũ) | Nút **xanh dương** 🔵 | **52%** |
| **B** (mới) | Nút **xanh lá** 🟢 | **72%** |

> Tổ chức **nghiên cứu tỷ lệ click** của hai nút, từ đó biết **phiên bản nào hiệu quả hơn**. Ở đây là **B**.

---

## 4. A/B testing khác Canary ở đâu?

| Điểm khác | A/B testing |
|---|---|
| ① **Logic thông minh** | Cần **viết code** (toggle, phân nhóm user) **ngay trong ứng dụng** |
| ② **Theo dõi user nhất quán** | **Theo dõi một nhóm user cố định** **liên tục** để **nghiên cứu hành vi** của họ |

> "**Một kiểu canary**", nhưng **rất khác**.

---

> **📝 Bổ sung, ngoài bài giảng: Canary và A/B testing**
>
> | | **Canary** | **A/B testing** |
> |---|---|---|
> | **Câu hỏi cần trả lời** | Bản mới có **chạy đúng không** (lỗi, độ trễ)? | Biến thể nào **tốt hơn cho kinh doanh**? |
> | **Metric** | Kỹ thuật: error rate, p99 latency, CPU | **Nghiệp vụ**: click rate, chuyển đổi, doanh thu, giữ chân user |
> | **Chia traffic ở đâu** | **Hạ tầng** (LB, số instance, mesh) | **Trong code** (feature flag) |
> | **Số phiên bản deploy** | **Hai** bản (v1, v2) | **Một** bản chứa **cả hai** biến thể |
> | **Gán user** | Thường **ngẫu nhiên** theo request | **Cố định theo user**: cùng user luôn thấy cùng biến thể |
> | **Kết thúc** | Mở rộng lên 100% hoặc rollback | **Chọn biến thể thắng**, **xóa** biến thể thua khỏi code |
> | **Ai quyết định** | Kỹ sư / SRE | **Product / Business** (dựa trên dữ liệu) |

> **📝 Bổ sung, ngoài bài giảng: chia nhóm user nhất quán**
>
> ```java
> // Gán biến thể CỐ ĐỊNH theo userId: cùng user → luôn cùng nhóm, giữa mọi instance
> String variantFor(String userId, String experiment) {
>     int bucket = Math.floorMod(
>         Hashing.murmur3_32_fixed().hashString(experiment + ":" + userId, UTF_8).asInt(), 100);
>     return bucket < 10 ? "B_GREEN_BUTTON" : "A_BLUE_BUTTON";   // 10% vào B
> }
> ```
>
> - Hash theo **`experiment + userId`**, để mỗi thí nghiệm có cách chia **độc lập**.
> - **Không** dùng `Random` trên mỗi request: user sẽ thấy nút **đổi màu liên tục**, và **dữ liệu bị nhiễu**.
> - Công cụ có sẵn:
>   - **LaunchDarkly**, **Optimizely**, **Statsig**, **GrowthBook**, **Unleash**;
>   - **Firebase A/B Testing** (mobile);
>   - **AWS CloudWatch Evidently** đã bị AWS **ngừng** (2025). AWS gợi ý chuyển sang **AppConfig** feature flags.
>   - **OpenFeature** là **chuẩn API** trung lập (CNCF), giúp không phụ thuộc một nhà cung cấp.

> **📝 Bổ sung, ngoài bài giảng: con số 52% và 72% cần đọc cẩn thận**
>
> - Ví dụ trong bài **mang tính minh họa**. Thực tế, khác biệt thường chỉ **vài phần trăm hoặc nhỏ hơn**.
> - Để kết luận **B tốt hơn A thật sự**, cần:
>   - **Đủ cỡ mẫu**, tính **trước** khi chạy (power analysis). 10 user thì 72% và 52% **không nói lên gì**.
>   - **Ý nghĩa thống kê**: p-value hoặc khoảng tin cậy. **Không dừng sớm** khi "thấy B thắng" (lỗi *peeking*).
>   - Chạy **đủ chu kỳ**, thường **≥ 1–2 tuần**, để tính cả **ngày thường lẫn cuối tuần**.
>   - Kiểm tra **SRM** (Sample Ratio Mismatch): chia 50/50 mà thực tế ra 45/55 nghĩa là **có lỗi** trong logic chia.
>   - Chọn **một metric chính** từ trước. Thêm **guardrail metrics**: nút xanh lá tăng click nhưng **giảm doanh thu** thì không thắng.
> - **Biến thể mở rộng**:
>   - **Multivariate testing**: thử nhiều yếu tố cùng lúc;
>   - **Multi-armed bandit**: **tự động dồn traffic** về biến thể đang thắng.

> **📝 Bổ sung, ngoài bài giảng: rủi ro của feature flag**
>
> - **Nợ kỹ thuật**: flag cũ **không xóa** sẽ tích tụ, code **rẽ nhánh chằng chịt**, và **số tổ hợp cần test** tăng theo cấp số nhân. Nên đặt **hạn xóa** cho mỗi flag thí nghiệm.
> - **Bài học Knight Capital (2012)**: một flag **cũ** bị **tái sử dụng** cho tính năng mới. Một server **chưa được deploy code mới** đã chạy **code chết** gắn với flag đó, gây **thiệt hại ~440 triệu USD trong 45 phút**.
> - **Quyền riêng tư**: A/B testing **theo dõi hành vi user**, nên cần tuân thủ quy định bảo vệ dữ liệu cá nhân (GDPR; tại Việt Nam là **Nghị định 13/2023/NĐ-CP** và **Luật Bảo vệ dữ liệu cá nhân 2025**). Chỉ thu thập dữ liệu **cần thiết**, ưu tiên **ẩn danh hoặc định danh giả** (pseudonymous ID), và có **consent** khi cần. Với ngành **bảo hiểm và tài chính**, nên phối hợp bộ phận **pháp chế / compliance** trước khi chạy thí nghiệm trên khách hàng.

> **📝 Bổ sung, ngoài bài giảng: tổng hợp năm chiến lược**
>
> | | **Rolling** | **Canary** | **Recreate** | **Blue-Green** | **A/B testing** |
> |---|---|---|---|---|---|
> | Mục đích | Nâng cấp thường ngày | Giảm rủi ro kỹ thuật | Migration không tương thích | Rollback tức thì | **Đo giá trị kinh doanh** |
> | Downtime | Không | Không | **Có** | Không | Không |
> | Chia traffic ở | LB (theo instance) | LB / mesh | — | LB / DNS (toàn bộ) | **Code** (theo user) |
> | Tài nguyên thêm | Ít | Ít | Không | **Gấp đôi** | Không |
> | Cần code thêm | Không | Không | Không | Không | **Có** (feature flag) |

---

## 💡 Ý chính

> - **A/B testing** **không phải** Blue-Green. Nó **giống canary hơn**, nhưng **không hẳn là một cách deploy**, vì **cần viết thêm code** (tinh vi hơn).
> - Dùng **feature toggle hoặc logic thông minh** để **chọn user** nào chạy **code mới**. **Code cũ và mới cùng nằm trong một bản deploy**, trên **mỗi instance**.
> - Mục đích: **so sánh hành vi** của **hai biến thể tính năng**, xem biến thể nào **mang lại nhiều giá trị kinh doanh hơn**. Ví dụ: nút xanh dương **52%** click, nút xanh lá **72%**.
> - Khác canary ở hai điểm:
>   1. **logic thông minh trong code**;
>   2. **theo dõi nhất quán** một **nhóm user cố định** để nghiên cứu hành vi.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "The new code **is toggle** or new code gets enabled" | "The new code **is toggled**, i.e. it gets enabled" | Thiếu *-ed* |
| "certain group of users, **they** send a request" | "a certain group of users send**s** a request" | Thừa chủ ngữ |
| "those users **for which** new code is executed" | "those users **for whom** the new code is executed" | Đại từ quan hệ chỉ người |
| "whether their behavior **means** more business" | "whether their behavior **brings** more business" | Dùng từ chưa đúng |
| "both new code and old code are running and **they are toggle**" | "…and **they are toggled**" | Thiếu *-ed* |
| "we may divert them **to, we may execute** a new version" | "we may **execute** either the new or the old version" | Câu bị ngắt |
| "**as it is shown that it's** a very simple example" | "**as shown, it's** a very simple example" | Thừa từ |
| "**wherein** a website has got a blue button" | "**where** a website has a blue button" | Văn phong |
| "we are getting **click rate** of 52% … **click rates** of 72%" | "a click rate of 52% … a click rate of 72%" | Thiếu mạo từ, không thống nhất số ít/nhiều |
| "you may track **certain number** of users" | "you may track **a certain number** of users" | Thiếu mạo từ |
