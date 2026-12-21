# Bài 22: Ứng dụng mẫu chạy trên Kubernetes: Pod và mạng logic

> Quay lại **ứng dụng mẫu** với 3 thành phần **Web application**, **Service** và **Database**. Bài này cho thấy hệ thống **trông như thế nào** khi chạy **Kubernetes trên nền cloud**.
>
> ⚠️ Sơ đồ đã được **đơn giản hóa**, nhưng đủ để **nắm khái niệm**.

---

## 1. Mỗi thành phần được đóng gói thành một **Pod**

```
 ┌──────────────────── Mạng LOGIC do Kubernetes tạo ────────────────────┐
 │                                                                       │
 │   ┌──── Pod: Web ────┐     ┌─── Pod: Service ──┐    ┌──── Pod: DB ────┐
 │   │ IP 10.244.1.5    │────►│ IP 10.244.2.7     │───►│ IP 10.244.3.9   │
 │   │ ┌──────────────┐ │     │ ┌──────────────┐  │    │ ┌─────────────┐ │
 │   │ │ Web app      │ │     │ │ Service app  │  │    │ │ Database    │ │
 │   │ │ (container   │ │     │ │ (container)  │  │    │ │ (container) │ │
 │   │ │  chính)      │ │     │ └──────────────┘  │    │ └─────────────┘ │
 │   │ ├──────────────┤ │     └───────────────────┘    └─────────────────┘
 │   │ │ Log shipper  │ │ ◄── sidecar (phụ trợ)
 │   │ └──────────────┘ │
 │   └──────────────────┘
 │                                                                       │
 └───────────────────────────────────────────────────────────────────────┘
        ▲ ỨNG DỤNG chỉ thấy phần trên. KHÔNG biết gì về phần dưới
 ───────┼─────────────────────────────────────────────────────────────────
        │ HẠ TẦNG thật: VM / máy chủ cloud (IP 172.31.x.x), mạng vật lý…
```

- **Mỗi thành phần ứng dụng** được **đóng gói thành một Pod**. Cách cấu hình để có kết quả này sẽ học ở bài sau.
- 3 thành phần → **3 Pod**: Web, Service, Database.

---

## 2. Pod là gì?

> **Pod = (ít nhất) một container + một địa chỉ IP riêng**

| Thuộc tính | Mô tả |
|---|---|
| **IP riêng** | Mỗi Pod có **địa chỉ IP của chính nó** |
| **Container chính** | Thường có **một** container thực hiện **mục đích chính**, ví dụ web app |
| **Container phụ (sidecar)** | **Có thể** có thêm container khác, nhưng chỉ cho **mục đích phụ trợ** |

### Ví dụ sidecar: gửi log đi xa

```
 ┌──────────── Pod: Web ────────────┐
 │  ┌──────────┐   ghi log   ┌─────┐│
 │  │ Web app  │ ──────────► │ 📄  ││  (log lưu trong Pod)
 │  └──────────┘             └──┬──┘│
 │  ┌──────────────┐  đọc log   │   │
 │  │ Log shipper  │ ◄──────────┘   │
 │  │  (sidecar)   │ ───────────────┼──► máy chủ log từ xa
 │  └──────────────┘                │
 └──────────────────────────────────┘
```

- Web app ghi log vào Pod. Log cần được **chuyển tới một máy khác**.
- Ta đặt **thêm một container** (sidecar) **trong cùng Pod** để làm việc đó.

### Quy tắc gom container vào Pod

| Trường hợp | Đặt ở đâu |
|---|---|
| Hai container **không thể hoạt động tách rời** | **Cùng một Pod** |
| Hai container **có thể hoạt động độc lập** | **Hai Pod riêng** |

---

## 3. Pod như một **"máy ảo" logic**, và mạng riêng của Kubernetes

- Vì có **địa chỉ riêng**, ta có thể **coi Pod như một máy (ảo)**.
- Kubernetes **tạo mạng riêng của nó**:
  - Khi **Pod Web gọi Pod Service**, nó **không dùng IP của VM** đang chứa Pod Service, mà dùng **IP của chính Pod**.
  - Các Pod nằm trong **mạng riêng**, **hoàn toàn khác** mạng bên dưới.
  - Mạng này tất nhiên **được xây trên mạng bên dưới**, nhưng **từ góc nhìn ứng dụng**, **mạng bên dưới coi như không tồn tại**.
  - Ứng dụng chỉ dùng **mạng logic** mà Kubernetes tạo.

| Góc nhìn | Thấy gì |
|---|---|
| **Ứng dụng** | Các "máy" (Pod) với IP riêng, trong một mạng riêng |
| **Hạ tầng** | VM / máy chủ, mạng vật lý, cloud |

---

## 4. "Vẻ đẹp" của Kubernetes

> Kubernetes tạo ra **một lớp ngăn cách logic**:
> - **phía trên**: **ứng dụng**, **hoàn toàn không biết** gì về framework hay hạ tầng bên dưới mà nó đang chạy;
> - **phía dưới**: hạ tầng thật.
>
> Các bài sau sẽ đi vào chi tiết hơn.

---

> **📝 Bổ sung, ngoài bài giảng: chính xác hơn về Pod**
>
> - Các container **trong cùng Pod** dùng chung:
>   - **network namespace**: **chung IP**, gọi nhau qua **`localhost`**, nên **không được trùng port**;
>   - **volume**: ví dụ thư mục log dùng chung giữa web app và log shipper (dạng `emptyDir`);
>   - **vòng đời**: được **lên lịch cùng nhau** trên **cùng một node**, sống chết cùng nhau.
> - **Sidecar "native"** (Kubernetes 1.29+, GA từ 1.33): khai báo trong `initContainers` với `restartPolicy: Always`. Kiểu này đảm bảo sidecar **khởi động trước** và **tắt sau** container chính.
> - Các sidecar phổ biến khác:
>   - **service mesh proxy** (Envoy trong Istio, Linkerd), dùng cho mTLS và retry;
>   - **Vault Agent** (bơm secrets);
>   - **Cloud SQL Proxy**.
> - **"Docker container"**: từ Kubernetes **1.24**, dockershim đã bị gỡ. Kubernetes chạy container qua **containerd** hoặc **CRI-O**. **Image build bằng Docker vẫn chạy bình thường**, vì đều theo chuẩn **OCI**.

> **📝 Bổ sung, ngoài bài giảng: những chỗ "đã đơn giản hóa"**
>
> | Trong bài | Thực tế |
> |---|---|
> | Mỗi thành phần **một Pod** | Thường **nhiều Pod** (replicas) do **Deployment** quản lý ([18](18-scaling-instances.md)). Hầu như **không tạo Pod trực tiếp** |
> | Pod Web gọi **IP của Pod Service** | **IP Pod thay đổi** mỗi lần Pod được tạo lại. Thực tế gọi qua **Service** (tên + ClusterIP ổn định) ([17](17-addressing-naming-components.md)) |
> | Database cũng là một Pod | Dùng **StatefulSet** + **PVC** ([21](21-kubernetes-capabilities-overview.md)), hoặc để DB **ngoài cluster** (RDS…) |
> | Mạng Pod **hoàn toàn khác** mạng bên dưới | **Tùy CNI plugin**. **Overlay** (Flannel VXLAN, Calico IPIP) đúng là một dải IP riêng. Nhưng **AWS VPC CNI** (mặc định trên EKS) cấp **IP thật trong VPC** cho Pod. Dù vậy, **ứng dụng vẫn không cần biết** điều này |
>
> - **Mô hình mạng Kubernetes** đặt ra 3 quy tắc:
>   1. **Mọi Pod** gọi được **mọi Pod khác** trực tiếp bằng IP, **không qua NAT**, kể cả khi ở **khác node**;
>   2. agent trên node (kubelet…) gọi được mọi Pod trên node đó;
>   3. IP mà Pod **tự thấy** cũng chính là IP mà **Pod khác thấy**.
> - "Pod gọi được mọi Pod" nghĩa là **mặc định không có tường lửa giữa các Pod**. Muốn giới hạn thì dùng **NetworkPolicy** (ví dụ chỉ Pod Service được gọi Pod DB). Điều này liên hệ với **defense in depth** trong [security/34](../security/34-security-recap-system.md).

---

## 💡 Ý chính

> - Trên Kubernetes, **mỗi thành phần** (Web, Service, DB) được **đóng gói thành một Pod**.
> - **Pod = container (chính) + IP riêng**.
>   - Có thể thêm **container phụ (sidecar)**, ví dụ để **gửi log đi xa**.
>   - Chỉ gom vào cùng Pod những container **không thể tách rời**. Container độc lập thì để **Pod riêng**.
> - Có thể **coi Pod như một máy ảo**. Pod gọi nhau bằng **IP của Pod**, **không phải IP của VM**.
> - Kubernetes tạo **mạng logic riêng** (xây trên mạng bên dưới). **Ứng dụng không biết gì về hạ tầng** phía dưới: đó là **"vẻ đẹp" của Kubernetes**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "packaged in a **port**", "that **port** has one docker container", "within the same **port**", "stored on this **port**", "in a **port** which cannot work separately", "executed within a **port**", "what defines a **port**? **Port** is basically…", "if this **port**, web application **port**, has to call service **port**", "on which this **port** is" | **pod** | Nghe nhầm *pod* → *port*, lặp lại khắp bài |
| "this is how it will **look like**" | "this is **what** it will look like" / "how it will look" | Lỗi ngữ pháp phổ biến |
| "but **that that's** helpful" | "but that's helpful" | Lặp từ |
| "**Their** main purpose **there** will be only one container" | "**For the** main purpose, there will be only one container" | Nghe nhầm |
| "it will have some **side car** kind of purpose" | "…a **sidecar** purpose" | Thuật ngữ viết liền |
| "So **they have to, those** log messages have to be sent remotely" | "Those log messages have to be sent remotely" | Câu bị ngắt |
| "**Port is** basically something in Kubernetes that has an IP address" | "**A pod is** basically something in Kubernetes that has its own IP address" | Nghe nhầm và thiếu mạo từ |
| "So a docker container plus an IP address **that will define** a pod" | "A Docker container plus an IP address **is what defines** a pod" | Câu lủng củng |
