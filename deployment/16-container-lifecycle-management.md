# Bài 16: Những gì còn thiếu: ① Lifecycle Management (quản lý vòng đời container)

> Hệ thống giờ đã dùng **Docker container** cho ứng dụng ([bài 10](10-containers-vs-virtual-machines.md), [11](11-dockerfile-layers-build.md)) và **cloud** làm hạ tầng ([bài 14](14-cloud-infrastructure-as-code.md), [15](15-aws-full-system-deployment.md)). Nhưng deployment **vẫn còn thiếu** một số khả năng. Khóa học sẽ liệt kê **từng khả năng còn thiếu**, rồi xem **Kubernetes** cung cấp chúng thế nào. Khả năng **đầu tiên** là **Lifecycle Management**.

---

## 1. "Container" = "ứng dụng"

Khi nói **container**, ý thực sự là **ứng dụng**, vì ứng dụng **được chứa (contained)** trong các container đó. Về bản chất, container **đại diện cho chính ứng dụng**.

---

## 2. Các khả năng quản lý vòng đời cần có

```
                ┌─────────┐   start    ┌─────────┐
                │ STOPPED │──────────► │ RUNNING │◄───────────────┐
                └─────────┘ ◄───────── └────┬────┘                │
                               stop         │ 👁️ MONITOR           │ RESTART
                                            │ (còn chạy không?)    │ (tự động)
                                            ▼                     │
                                       ┌─────────┐                │
                                       │ CRASHED │────────────────┘
                                       └─────────┘
```

| Khả năng | Nội dung |
|---|---|
| **Start** | Muốn khởi động ứng dụng thì phải **khởi động các container** |
| **Stop** | Muốn dừng thì phải **dừng các container** |
| **Monitor** | **Giám sát** container để biết **ứng dụng có đang chạy** và **hệ thống có ổn** không |
| **Restart** | Phát hiện container **bị crash** thì phải **khởi động lại** nó |

---

## 3. Lấy những khả năng này từ đâu?

| Cách | Đánh giá |
|---|---|
| **Tự xây automation** (script, công cụ DevOps) | Tốn công, khó làm đúng trên **hàng trăm container, nhiều máy** |
| **Dùng một framework** cung cấp sẵn | ✅ Đây là hướng của khóa học: **Kubernetes** |

> Bài này chưa đi vào Kubernetes. Trước hết sẽ xem **tất cả các khả năng** deployment còn thiếu.

---

> **📝 Bổ sung, ngoài bài giảng: Docker đơn lẻ làm được tới đâu?**
> - Trên **một máy**, Docker có **restart policy**:
>   ```bash
>   docker run -d --restart=unless-stopped myapp:1.0   # tự khởi động lại khi crash hoặc khi máy reboot
>   ```
>   Có thêm `HEALTHCHECK` trong Dockerfile để đánh dấu container **unhealthy**.
> - **Nhưng Docker đơn lẻ không giải quyết được:**
>   - **Máy chết** thì container trên máy đó **không tự chuyển** sang máy khác.
>   - Container **"sống" nhưng treo** (deadlock, hết kết nối DB): Docker chỉ **đánh dấu unhealthy**, **không tự restart**.
>   - Không quản lý **"luôn có đúng 3 bản"** trên **nhiều máy**.
>
>   → Đó là lý do cần **container orchestrator**.
>
> **Kubernetes sẽ giải quyết bằng** (sẽ học ở các bài sau):
>
> | Nhu cầu | Cơ chế Kubernetes |
> |---|---|
> | Start / stop | Khai báo **Deployment** với số `replicas`. Đặt `replicas: 0` là dừng |
> | Monitor | **Liveness probe** (còn sống không?), **readiness probe** (sẵn sàng nhận request chưa?), **startup probe** |
> | Restart khi crash / treo | `restartPolicy`. Liveness probe thất bại thì kubelet **tự khởi động lại** container |
> | Máy chết | Controller **tạo lại Pod trên máy khác** để giữ đủ số replica |
>
> Nguyên lý cốt lõi: **reconciliation loop** (vòng lặp điều hòa). Bạn **khai báo trạng thái mong muốn** ("3 bản đang chạy"), còn Kubernetes **liên tục so sánh** với thực tế và **tự sửa** khi lệch. Đây chính là cách tiếp cận **declarative** đã nói ở [bài 05](05-devops-automation-tools.md) và [bài 07](07-scripted-deployment-idempotency.md). Nó cũng là cách hiện thực hóa **fault detection + recovery** của [reliability/18–25](../reliability/18-fault-detection-intro.md).

---

## 💡 Ý chính

> - Hệ thống đã có **Docker container** + **cloud**, nhưng còn thiếu một số khả năng. Khả năng đầu tiên là **Lifecycle Management**.
> - **Container = ứng dụng** (ứng dụng nằm trong container).
> - Cần:
>   - **start** và **stop** container;
>   - **giám sát** xem ứng dụng còn chạy không;
>   - **khởi động lại** container bị **crash**.
> - **Tự xây automation** hoặc dùng **framework**. Khóa học sẽ dùng **Kubernetes**, sau khi liệt kê đủ các khả năng còn thiếu.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "the first one that we are looking **at at**" | the first one that we are looking **at** | Lặp từ |
| "after using **docker** containers" | after using **Docker** containers | Viết hoa tên riêng |
| "if they're running, basically our application, if it is running or not" | to check whether they, i.e. our application, are running or not | Câu lủng củng |
