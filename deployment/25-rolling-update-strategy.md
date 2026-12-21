# Bài 25: Chiến lược nâng cấp ①: Rolling Update

> Ta đã gặp **rolling update** ở [bài 20](20-rolling-upgrades.md), trong phần **các khả năng của Kubernetes**. Từ bài này, khóa học **bàn đầy đủ từng chiến lược nâng cấp** (upgrade strategy), nên rolling update được **trình bày lại**, kèm thêm **điều kiện áp dụng** và **cơ chế với load balancer**.

---

## 1. Khi nào dùng rolling update?

| Điều kiện | Giải thích |
|---|---|
| **Bản cũ và bản mới chạy song song được** | Trong lúc nâng cấp, **v1 và v2 cùng phục vụ request** |
| **Tương thích ngược với database** | **Database hiện có** phải dùng được cho **cả hai phiên bản** |

> Nếu **thỏa cả hai** điều kiện thì dùng được rolling update.

### Ưu điểm chính

> ✅ **Không có downtime**: hệ thống phục vụ liên tục trong suốt quá trình nâng cấp.

---

## 2. Diễn biến: thêm trước, bớt sau

```
 Ban đầu      [v1] [v1] [v1] [v1]                    4 node  (steady state)
 +1 v2        [v1] [v1] [v1] [v1] [v2]               5
 −1 v1        [v1] [v1] [v1]      [v2]               4
 +1 v2        [v1] [v1] [v1]      [v2] [v2]          5  ← "3 node v1, 2 node v2" (trên slide)
 −1 v1        [v1] [v1]           [v2] [v2]          4
   …
 Kết thúc                         [v2] [v2] [v2] [v2]   4  (steady state)
```

- **Thêm một node v2**, rồi **gỡ một node v1**. Lặp lại cho tới hết.
- Trong lúc thay, có **nhiều node hơn mức cần thiết**, để **năng lực xử lý request không giảm**.
- Cho tới khi **kết thúc**, số node **luôn nhiều hơn** lúc **ổn định** (steady state).

### Số node "dư" có thể cấu hình

| Cấu hình | Hệ quả |
|---|---|
| Cho phép dư **1 node** | Chậm hơn, tốn ít tài nguyên thêm |
| Cho phép dư **2–3 node** | **Nâng cấp nhanh hơn** (thay nhiều node cùng lúc), nhưng cần thêm tài nguyên tạm thời |

---

## 3. Cơ chế: thay node trong **pool của load balancer**

```
                 ┌──────────────── Load Balancer ────────────────┐
                 │                    POOL                        │
                 │  [v1][v1][v1][v1][v1][v1][v1][v1][v1][v1]      │  10 node v1
                 └───────────────────────────────────────────────┘
   Bước:   ① THÊM 1 node v2 vào pool    ② GỠ 1 node v1 khỏi pool
                 │  [v1][v1][v1][v1][v1][v1][v1][v1][v1] [v2]     │
                 │                     …                          │
   Kết thúc:     │  [v2][v2][v2][v2][v2][v2][v2][v2][v2][v2]      │  toàn bộ v2
```

1. LB đang gắn với một **số node nhất định**, ví dụ **10 node bản cũ**.
2. **Thêm một node bản mới** vào **pool** của LB.
3. **Gỡ một node bản cũ** khỏi pool.
4. **Lặp lại** cho tới khi **mọi node** trong pool đều là **bản mới**.

---

> **📝 Bổ sung, ngoài bài giảng: các tham số tương ứng trên từng nền tảng**
>
> | Ý trong bài | Kubernetes | AWS (VM) |
> |---|---|---|
> | "Số node dư được phép" | **`maxSurge`** | ASG Instance Refresh: `MaxHealthyPercentage` (> 100%). Elastic Beanstalk: *Rolling with additional batch* |
> | "Năng lực không giảm" | **`maxUnavailable: 0`** | `MinHealthyPercentage: 100` |
> | "Thêm vào / gỡ khỏi pool LB" | **EndpointSlice** tự cập nhật theo **readinessProbe** | Đăng ký / hủy đăng ký **target** trong **Target Group** của ALB/NLB |
>
> - Trong Kubernetes, "node" trong bài thực ra là **Pod** (instance). Còn **node** trong Kubernetes là **máy** ([24](24-kubernetes-architecture.md)).
> - Ví dụ YAML đầy đủ có ở [bài 20](20-rolling-upgrades.md).

> **📝 Bổ sung, ngoài bài giảng: gỡ khỏi pool sao cho không rớt request**
>
> - **Connection draining / deregistration delay**: khi gỡ node v1, LB **ngừng gửi request mới**, nhưng **chờ request đang dở hoàn tất**. Trên AWS ALB, `deregistration_delay` mặc định là **300s**; nên **giảm** xuống bằng thời gian xử lý request dài nhất.
> - Ở **phía ứng dụng** thì cần **graceful shutdown**: Spring Boot `server.shutdown=graceful`; Kubernetes dùng `preStop` + `terminationGracePeriodSeconds`.
> - **Thứ tự đúng:** **gỡ khỏi pool trước → chờ drain → rồi mới tắt process**. Làm ngược lại thì request **đang bay** sẽ lỗi 502/503.

> **📝 Bổ sung, ngoài bài giảng: ưu và nhược điểm**
>
> | ✅ Ưu | ❌ Nhược |
> |---|---|
> | Không downtime | **Hai phiên bản cùng tồn tại**: API, schema DB, message đều phải **tương thích ngược** ([20](20-rolling-upgrades.md)) |
> | Chỉ cần **ít tài nguyên thêm** (vài node dư), rẻ hơn blue-green | **Rollback chậm**: phải "rolling" ngược lại từng node |
> | Có sẵn trong Kubernetes, ASG, Beanstalk | **Không kiểm soát được ai dùng bản mới**: traffic chia ngẫu nhiên theo tỷ lệ node. Muốn kiểm soát thì dùng **canary** |
> | | **Sticky session** có thể làm phân bổ lệch, và user bị "nhảy" phiên bản giữa chừng |
>
> - **Khi KHÔNG dùng được rolling update:** schema DB thay đổi **không tương thích**, hoặc hai phiên bản **không thể** chạy cùng lúc (ví dụ đổi định dạng message). Khi đó dùng **Recreate** (chấp nhận downtime) hoặc **Blue-Green**. Các chiến lược này sẽ học ở các bài sau ([roadmap](00-overview.md)).

---

## 💡 Ý chính

> - **Rolling update** dùng được khi **bản cũ và mới chạy song song được** và **tương thích ngược với DB**.
> - Ưu điểm lớn nhất: **không downtime**.
> - Cách làm:
>   - **thêm node bản mới**, rồi **gỡ node bản cũ**, lặp lại;
>   - trong lúc thay, **số node luôn nhiều hơn mức ổn định**, để **năng lực không giảm**.
> - **Số node dư cấu hình được**: dư nhiều thì **nâng cấp nhanh hơn**.
> - Thực hiện bằng cách **thêm/gỡ node trong pool của load balancer**, cho tới khi **toàn bộ pool là bản mới**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "So rolling upgrade **strategies used** when…" | "The rolling upgrade **strategy is used** when…" | Nghe nhầm *strategy is* → *strategies* |
| "So if they can coexist simultaneously **there is** backward compatibility" | "So if they can coexist simultaneously **and there is** backward compatibility" | Thiếu liên từ |
| "So what we have done over here is **we have when we added**" | "What we have done here is: when we added…" | Câu bị ngắt |
| "we will have actually **more number of nodes that are present during a steady state**" | "we will actually have **more nodes than in the steady state**" | Diễn đạt sai |
| "**So, and** we can configure" | "And we can configure" | Từ đệm |
| "and **that what that will do** is" | "and **what that will do** is" | Lặp từ |
| "So load balancer is associated with certain number of nodes" | "The load balancer is associated with **a** certain number of nodes" | Thiếu mạo từ |
| "we will remove one node **off from** this pool" | "we will remove one node **from** this pool" | Thừa giới từ |
| "all the nodes in this **load balance and node pool**" | "all the nodes in this **load balancer's node pool**" | Nghe nhầm |
