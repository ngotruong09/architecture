# Bài 28: Chiến lược nâng cấp ④: Blue-Green Deployment

> Chiến lược tiếp theo sau [Rolling](25-rolling-update-strategy.md), [Canary](26-canary-deployment.md) và [Recreate](27-recreate-deployment.md): **Blue-Green**, tức là **hai môi trường song song**, **chuyển toàn bộ traffic** từ môi trường cũ sang môi trường mới, và **quay lại ngay** nếu có vấn đề.

---

## 1. Khi nào dùng Blue-Green?

| Tình huống | Giải thích |
|---|---|
| Deploy một **tính năng rủi ro** | Không chắc bản mới ổn |
| **Không chấp nhận downtime** khi **phát hiện bản mới có vấn đề** | Phải **quay lại bản cũ ngay lập tức**, không chờ deploy lại |
| Đánh đổi | **Cần thêm phần cứng** |

---

## 2. Cách hoạt động

```
 ① TRƯỚC KHI CHUYỂN
                ┌──────────────┐
   Users ──────►│  Router / LB │
                └──────┬───────┘
                       ▼
        ┌──────── BLUE (v1) ────────┐      ┌──────── GREEN (v2) ───────┐
        │ [v1] [v1] [v1] [v1]  ✅   │      │ [v2] [v2] [v2] [v2]       │ ← đã deploy,
        └───────────────────────────┘      └───────────────────────────┘   chưa nhận traffic

 ② CHUYỂN TRAFFIC (redirect)
                ┌──────────────┐
   Users ──────►│  Router / LB │──────────────────────────┐
                └──────────────┘                          ▼
        ┌──────── BLUE (v1) ────────┐      ┌──────── GREEN (v2) ───────┐
        │ [v1] [v1] [v1] [v1]  💤   │      │ [v2] [v2] [v2] [v2]  ✅   │
        │ KHÔNG tắt, chờ sẵn       │      │ đang phục vụ              │
        └───────────────────────────┘      └───────────────────────────┘
                 → hai môi trường cùng chạy = CẦN THÊM PHẦN CỨNG

 ③a MỌI THỨ ỔN ✅  → tắt BLUE (v1)
 ③b V2 CÓ VẤN ĐỀ ❌ → chuyển traffic NGƯỢC về BLUE (v1)
                     → GREEN (v2) tắt đi, hoặc giữ lại để test / điều tra
```

1. **Bản cũ (v1)** chạy trên **một môi trường**.
2. **Deploy bản mới (v2)** lên **một môi trường khác**.
3. **Chuyển hướng** request người dùng từ môi trường **v1** sang môi trường **v2**.
4. **Môi trường v1 không bị tắt**, nên lúc này **cả hai môi trường cùng tồn tại**:
   - v1 **không phục vụ request nào**;
   - v2 **đang phục vụ** request.
   - → Đó là lý do **cần thêm phần cứng**.
5. Sau đó:
   - **Mọi thứ ổn** thì **tắt v1**.
   - **v2 có vấn đề** thì **chuyển request về lại v1**. Môi trường v2 có thể **tắt đi** hoặc **dùng để test**.

---

## 3. Cách dùng phổ biến: "thăng hạng" môi trường

```
   GREEN = môi trường TEST cho production  ──► test, mọi thứ ổn ──► PROMOTE thành PRODUCTION
```

- **Một trong hai môi trường** được dùng làm **môi trường test cho production**.
- Khi **mọi thứ trên đó đều ổn**, ta **"thăng hạng" (promote)** môi trường đó thành **môi trường production**.

---

> **📝 Bổ sung, ngoài bài giảng: tên gọi và cách "chuyển công tắc"**
>
> - **Blue** và **Green** chỉ là **nhãn** của hai môi trường. Hai môi trường **luân phiên** đổi vai sau mỗi lần deploy: lần này Green là bản mới, lần sau Blue là bản mới. Martin Fowler phổ biến thuật ngữ này năm 2010.
>
> | Cơ chế chuyển | Ví dụ | Lưu ý |
> |---|---|---|
> | **Load balancer** | Đổi **target group** của listener ALB/NLB. Dùng **AWS CodeDeploy blue/green** cho ECS/EC2 | **Nhanh**, rollback **tức thì**. Nên dùng |
> | **DNS** | Route 53 đổi bản ghi hoặc trọng số. **Elastic Beanstalk "Swap environment URLs"** (đổi CNAME) | **Chậm và không chắc chắn**: client và resolver **cache DNS theo TTL**, có client giữ lâu hơn ([17](17-addressing-naming-components.md)). Rollback cũng chậm như vậy |
> | **Kubernetes Service** | Đổi `selector` từ `version: blue` sang `version: green` | Đơn giản, tức thì |
> | **Argo Rollouts** `strategy.blueGreen` | `activeService` + **`previewService`** (để test Green trước), `autoPromotionEnabled: false` | Có **cổng duyệt** trước khi promote |
> | **Azure App Service / GCP App Engine** | **Deployment slots** (swap staging ↔ production), traffic splitting | |
>
> ```yaml
> # Kubernetes: chuyển Blue → Green chỉ bằng 1 dòng
> apiVersion: v1
> kind: Service
> metadata: { name: web }
> spec:
>   selector:
>     app: web
>     version: green      # trước đó: blue  → rollback = đổi lại "blue"
>   ports: [{ port: 80, targetPort: 8080 }]
> ```

> **📝 Bổ sung, ngoài bài giảng: phần khó nhất là DATABASE**
>
> - Hai môi trường **gần như luôn dùng chung một database**. Tách hai DB và đồng bộ hai chiều thì **rất khó**. Hệ quả:
>   - Schema DB **vẫn phải tương thích** với **cả v1 và v2**: dùng **expand → contract** như [bài 27](27-recreate-deployment.md). Blue-Green **không** giải quyết được migration không tương thích.
>   - Sau khi chuyển sang v2, **dữ liệu mới do v2 ghi** phải **đọc được bởi v1**. Nếu không thì **rollback** về v1 sẽ **hỏng**.
> - **Session**: nếu lưu trong bộ nhớ instance, người dùng **mất session** khi chuyển. Nên dùng **session store chung** (Redis), hoặc **stateless JWT** ([security/21](../security/21-stateless-authentication.md)).
> - **Thành phần bất đồng bộ**: consumer queue và batch job của Blue phải **dừng**, nếu không cả hai bản **cùng xử lý** message.
> - **Warm-up**: Green **chưa có traffic** nên cache rỗng và JIT chưa tối ưu. Nên **làm nóng** trước khi chuyển, hoặc chuyển dần (kết hợp canary).
> - **Chi phí**: gấp đôi hạ tầng **trong thời gian chuyển đổi**. Trên cloud thì chỉ tốn thêm **vài giờ** rồi tắt Blue, rẻ hơn nhiều so với on-prem phải **mua sẵn** gấp đôi.

> **📝 Bổ sung, ngoài bài giảng: so sánh bốn chiến lược**
>
> | | **Rolling** | **Canary** | **Recreate** | **Blue-Green** |
> |---|---|---|---|---|
> | Downtime | Không | Không | **Có** | Không |
> | Hai phiên bản cùng **nhận traffic** | Có | Có | Không | **Không** (chuyển **toàn bộ** một lần) |
> | Cần tương thích ngược | Có | Có | Không | Có (với **DB dùng chung**) |
> | Tài nguyên thêm | Vài instance | Vài instance | Không | **Gấp đôi** (tạm thời) |
> | **Tốc độ rollback** | Chậm | Nhanh | Chậm (deploy lại + restore) | **Tức thì** (bật công tắc) |
> | Test trên **hạ tầng production** trước khi mở traffic | Không | Một phần | Không | **Có** |
> | Phạm vi ảnh hưởng nếu lỗi | Tăng dần | **Nhỏ** | Toàn bộ | **Toàn bộ** (nhưng rollback ngay) |
>
> - **Canary** **giới hạn số người** bị ảnh hưởng. **Blue-Green** **giới hạn thời gian** bị ảnh hưởng. Thực tế hay **kết hợp**: dựng Green, cho **1%, 10%, 50%** traffic qua, rồi 100%. Kiểu này gọi là "**blue-green có canary**".

---

## 💡 Ý chính

> - **Blue-Green** dùng khi deploy **tính năng rủi ro** và **không chấp nhận downtime** nếu bản mới có vấn đề.
> - Cách làm:
>   - v1 chạy ở **môi trường cũ**, v2 deploy lên **môi trường mới**;
>   - **chuyển toàn bộ request** sang v2;
>   - **v1 vẫn giữ nguyên** (không phục vụ, chờ sẵn), nên **cần thêm phần cứng**.
> - **Ổn** thì **tắt v1**. **Lỗi** thì **chuyển request về v1 ngay**, còn v2 tắt đi hoặc giữ để test.
> - Cách dùng phổ biến: dùng một môi trường làm **môi trường test cho production**, khi ổn thì **promote** nó thành production.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "and we cannot afford any downtime**. Once** we discover that there is some problem" | "and we cannot afford any downtime **once** we discover that there is some problem" | Ngắt câu sai: đây là **một câu** |
| "we have old **versions** running in one environment" | "we have **the** old **version** running in one environment" | Sai số nhiều, thiếu mạo từ |
| "The user requests which were earlier going to version one environment **they** are redirected" | "The user requests which were earlier going to the version 1 environment are redirected" | Thừa chủ ngữ |
| "So **they are no longer directed** towards version two, they go back to version one" | "They are no longer sent to version 2; they go back to version 1" | Diễn đạt lại |
| "one of the **environment** is used" | "one of the **environments** is used" | Sai số nhiều |
| "**and** everything looks fine on that environment. Then we promote…" | "**once** everything looks fine on that environment, we promote…" | Liên từ sai nghĩa |
