# Bài 18: Những gì còn thiếu: ③ Scaling (nhân bản số instance)

> Khả năng tiếp theo cần có từ hệ thống deploy hoặc framework, sau [① Lifecycle Management](16-container-lifecycle-management.md) và [② Addressing & Naming](17-addressing-naming-components.md): **scale được số lượng instance**.

---

## 1. Từ "một instance" sang "nhiều instance"

Các sơ đồ từ đầu module tới giờ đều vẽ **mỗi tầng một instance**:

```
   CHO TỚI NAY (trên sơ đồ)                 ĐIỀU TA CẦN
   ┌──────┐                                 ┌──────┐┌──────┐   ┌──────┐
   │ Web  │ ×1                              │ Web  ││ Web  │ … │ Web  │  ×1000
   └──┬───┘                                 └──────┘└──────┘   └──────┘
      ▼                                     ┌──────┐┌──────┐   ┌──────┐
   ┌──────┐                                 │ Svc  ││ Svc  │ … │ Svc  │  ×1000
   │ Svc  │ ×1                              └──────┘└──────┘   └──────┘
   └──┬───┘                                 ┌──────┐┌──────┐┌──────┐
      ▼                                     │ DB 1 ││ DB 2 ││ DB 3 │  ×3 … ×20
   ┌──────┐                                 └──────┘└──────┘└──────┘
   │  DB  │ ×1                              (DB phân tán, vd Cassandra)
   └──────┘
```

> **Ý cốt lõi:** hệ thống **không được giới hạn ở một instance**.

---

## 2. Ba mức kỳ vọng

| Mức | Kỳ vọng | Ví dụ |
|---|---|---|
| **① Scale bằng lệnh** (manual) | Chỉ cần **gõ một lệnh** là framework tạo ra **bao nhiêu instance cũng được** | "Cho tôi 1000 instance web", "1000 instance service" |
| **② Auto-scaling** | Hệ thống **tự theo dõi tải** và **tự tăng hoặc giảm** số instance | Giờ cao điểm tự lên 50, đêm tự xuống 5 |
| **③ Scale cả thành phần stateful** | Có cơ chế để **khởi động N instance** của **DB phân tán**, qua script hoặc cấu hình | "Khởi động 20 node Cassandra" |

### Stateless và stateful khác nhau thế nào khi scale

| | **Web / Service (stateless)** | **Database phân tán (stateful)** |
|---|---|---|
| Thêm instance | **Dễ**: instance nào cũng giống nhau, thêm là chạy | **Khó hơn**: mỗi node giữ **một phần dữ liệu** |
| Tối thiểu cần gì | Lệnh "tạo N bản" | **Ít nhất** phải **khởi động được N instance** bằng script hoặc cấu hình |
| Việc phát sinh | Gần như không có | Gia nhập cluster, **phân phối lại dữ liệu**, replication |

> Giảng viên sẽ cho thấy **Kubernetes** đáp ứng các yêu cầu này như thế nào ở các bài sau.

---

> **📝 Bổ sung, ngoài bài giảng: liên hệ với bài cũ**
>
> - **Horizontal scaling** và lý do web tier phải **stateless** để scale dễ: [scalability/02](../scalability/02-vertical-vs-horizontal-scaling.md), [09](../scalability/09-stateless-replication-web-app.md), [10](../scalability/10-service-replication.md).
> - **Auto-scaling** (theo metric, cooldown, min/max): [scalability/32](../scalability/32-auto-scaling.md).
> - **DB phân tán** (partition, replication, Cassandra): [scalability/19](../scalability/19-database-partitioning.md), [20](../scalability/20-range-vs-hash-partitioning.md), [41](../scalability/41-nosql-kafka-extreme-scalability.md).
> - Scale chỉ có ý nghĩa khi đã có **② Addressing & Naming**: instance mới phải **có IP**, được **load balancer biết tới** và **truy cập qua tên**. Nếu không, thêm instance cũng chẳng ai gọi tới.

> **📝 Bổ sung, ngoài bài giảng: Kubernetes làm việc này thế nào**
>
> | Kỳ vọng | Cơ chế Kubernetes |
> |---|---|
> | ① Scale bằng lệnh | `kubectl scale deployment web --replicas=1000`, hoặc sửa `replicas:` trong YAML rồi `kubectl apply` (cách declarative, nên dùng) |
> | ② Auto-scaling instance | **HorizontalPodAutoscaler (HPA)**: tăng hoặc giảm số Pod theo CPU, memory hoặc custom metric. **KEDA**: scale theo độ dài queue (Kafka, SQS…), có thể scale **về 0** |
> | ② Auto-scaling máy | **Cluster Autoscaler** hoặc **Karpenter**: khi Pod không còn chỗ chạy thì **thêm node (VM)** |
> | ③ Stateful | **StatefulSet**: mỗi Pod có **tên cố định** (`cassandra-0`, `cassandra-1`…), **ổ đĩa riêng** (PersistentVolumeClaim), khởi động **theo thứ tự**. **Operator** (vd K8ssandra, Strimzi cho Kafka) lo phần "khó": gia nhập cluster, rebalance dữ liệu, nâng version |
>
> ```yaml
> apiVersion: autoscaling/v2
> kind: HorizontalPodAutoscaler
> metadata:
>   name: web
> spec:
>   scaleTargetRef:
>     apiVersion: apps/v1
>     kind: Deployment
>     name: web
>   minReplicas: 3
>   maxReplicas: 1000
>   metrics:
>     - type: Resource
>       resource:
>         name: cpu
>         target:
>           type: Utilization
>           averageUtilization: 70   # CPU trung bình > 70% → thêm Pod
> ```
>
> - **Lưu ý thực tế:**
>   - Gõ "1000 instance" thì vẫn phải **đủ tài nguyên** (node, quota, IP trong subnet).
>   - **Giới hạn phía sau** cũng phải chịu được: số connection tới DB, rate limit của API ngoài…
>   - Với DB stateful, **khởi động được 20 node** mới là bước đầu. **Scale xuống** (rút node) còn khó hơn vì phải **di chuyển dữ liệu ra trước**.

---

## 💡 Ý chính

> - Hệ thống deploy **không được giới hạn ở một instance** cho mỗi tầng.
> - **Mức 1:** scale **bằng một lệnh**, ví dụ 1000 instance web hoặc service. Tầng **stateless** thì làm dễ.
> - **Mức 2:** **auto-scaling**, tức hệ thống **tự theo dõi tải** và **tự co giãn**.
> - **Mức 3:** cả **DB phân tán (stateful)** như Cassandra cũng phải **khởi động được N instance** qua script hoặc cấu hình.
> - Kubernetes đáp ứng các yêu cầu này (sẽ học ở các bài sau): `replicas`, HPA, StatefulSet.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**So, so far** we have only talked about" | "**So far**, we have only talked about" | Lặp từ |
| "at least **that that's** how it was represented in our all our diagrams" | "at least **that's** how it was represented in **all our** diagrams" | Lặp từ |
| "**if we have the capability that we need** from our framework is that **we should be on a command**" | "**the capability that we need** from our framework is that we should be able to, **on a command**, …" | Câu vỡ cấu trúc, nghe nhầm |
| "spin **off** more instances" | spin **up** more instances | Thuật ngữ đúng là *spin up* (*spin off* = tách ra) |
| "that's **the another** level of expectation" | that's **another** level of expectation | Thừa mạo từ |
| "**some no SQL** databases" | **some NoSQL** databases | Tên thuật ngữ |
