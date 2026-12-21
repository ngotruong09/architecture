# Auto Scaling (tự động co giãn)

Một thứ nữa **cần có để scale hệ thống** là **auto scaling**.

---

## 1. Auto Scaling là gì?

- Thuật ngữ **được các nhà cung cấp cloud (cloud vendors) làm cho phổ biến**.
- Thực chất nó chỉ là **một framework** **tự động scale ứng dụng** khi **phát hiện ứng dụng đang chịu tải cao**.
- Có thể:
  - **Tự xây dựng (homegrown)** hệ thống riêng, hoặc
  - Nếu chạy trên **cloud**, **dùng auto scaling framework** có sẵn.
- 👉 **Thực sự cần** loại hệ thống này nếu đang xây **ứng dụng có khả năng scale cao**.

### Vì sao không làm thủ công?

1. **Tốc độ**:
   - Ví dụ: ứng dụng đang chạy **15 instance**, và **trong 5 phút tới** tải sẽ cao tới mức cần **gấp đôi số instance**.
   - **Quy trình thủ công không kịp** trong khung thời gian đó.
   - 👉 Phải **tự động hóa rất nhiều**.
2. **Tránh lỗi con người (human error)**: tự động hóa giúp **loại bỏ khả năng mắc lỗi thủ công**.

---

## 2. Các thành phần của Auto Scaling framework

| Thành phần | Vai trò |
|---|---|
| **Load Balancer** | Phân phối request tới các instance của ứng dụng |
| **Monitoring & Health Check system** | **Giám sát** các chỉ số: **CPU**, **network traffic**, **disk usage**… (tùy tham số phù hợp). Xác định **hệ thống đang chịu bao nhiêu tải** và **instance có khỏe không** |
| **Autoscaler** | **Nhận thông tin liên tục** từ monitoring. **Khởi chạy hoặc tắt instance** và **đăng ký hoặc hủy đăng ký** chúng với load balancer |
| **Image repository** | Nơi lưu **image chuẩn**: **container image** hoặc **virtual machine image** |

```
                          ┌──────────────────────────────┐
   Admin ── thresholds ──►│          AUTOSCALER          │◄── metrics ──┐
   (vd: CPU > 70–80%)     └───┬──────────────┬───────────┘              │
                              │ (1) pull     │ (3) register /           │
                              ▼    image     │     deregister           │
                     ┌────────────────┐      ▼                          │
                     │ Image Repo     │  ┌──────────────┐               │
                     │ (VM/container) │  │ Load Balancer│               │
                     └───────┬────────┘  └──────┬───────┘               │
                             │ (2) launch       │ phân phối request     │
                             ▼                  ▼                       │
                     ┌────────────────────────────────────────┐         │
   Requests ────────►│ Instance 1 | Instance 2 | ... | NEW     │─────────┘
                     └────────────────────────────────────────┘   Monitoring &
                                                                  Health Check
                                                                  (CPU, network, disk)
```

---

## 3. Luồng hoạt động

### Scale out (khi tải tăng)

1. **System administrator cấu hình ngưỡng tải (load threshold)**, ví dụ: *"Không muốn tải trên mỗi instance vượt quá **70–80%**. Vượt ngưỡng thì khởi chạy instance mới."* Cấu hình này được đưa vào **Autoscaler**.
2. **Monitoring system liên tục gửi feedback** về tải cho Autoscaler.
3. Khi Autoscaler **phát hiện cần scale** (vượt ngưỡng), nó **lấy (pull) image** từ **vị trí chuẩn**:
   - Có thể là **VM image** hoặc **container image**, loại nào cũng được.
4. **Khởi chạy instance mới** từ image.
5. Instance mới **được gán IP address mới** và **có thể có tên mới**, và **Autoscaler cần biết thông tin này**.
6. Khi **Health Check báo instance đã khỏe** và **sẵn sàng phục vụ**, Autoscaler **đăng ký (register) instance với load balancer**.
7. 👉 Traffic đến LB **giờ được chia cho cả instance mới**. LB **có thêm instance để gánh tải**.

### Scale in (khi tải giảm)

1. **Monitoring và health check** báo rằng **tải đã giảm**.
2. Autoscaler **đợi thêm một thời gian** để **chắc chắn tải thực sự đã giảm**, không phải chỉ giảm thoáng qua.
3. **Hủy đăng ký (deregister)** một số instance **khỏi load balancer**.
4. **Tắt (bring down)** các instance đó.

---

## 4. Vì sao cần dùng Image?

- **Mục đích**: **khởi động instance mới với độ trễ tối thiểu**.
- Nếu phải **tạo instance mới từ đầu** (cài OS, cài phần mềm…) thì **rất mất thời gian**.
- **Image đã có sẵn phần mềm được cài đặt**, nên **không phải provisioning lúc runtime**.
- Chỉ cần **pull image và khởi chạy**, với **cấu hình tối thiểu**.
- **Cấu hình duy nhất ở runtime**: instance mới **được gán IP mới** và **tên mới**.

---

## 5. Tóm lại

> 💡 **Ý chính:**
> - **Auto scaling** là framework **tự động thêm hoặc bớt instance theo tải**. Nó **cần thiết** cho hệ thống scale lớn, vì **thủ công không kịp** và **dễ lỗi**.
> - Thành phần gồm **Monitoring & Health Check** (CPU, network, disk), **Autoscaler** (ra quyết định theo **ngưỡng** do admin cấu hình), **Image** (VM hoặc container, có sẵn phần mềm nên **khởi động nhanh**), và **Load Balancer**.
> - **Scale out**: vượt ngưỡng thì pull image, launch instance, chờ health check OK, rồi **register vào LB**.
> - **Scale in**: tải giảm thì **chờ một lúc để chắc chắn**, rồi **deregister khỏi LB** và tắt instance.
>
> 🔗 Đây chính là cách hiện thực hóa yêu cầu **"scale được cả hai chiều"** ở [bài 01](01-performance-vs-scalability.md) và lợi thế **dễ scale down trên cloud** của horizontal scaling ở [bài 02](02-vertical-vs-horizontal-scaling.md).

> 📝 **Bổ sung, ngoài bài giảng:** ví dụ thực tế gồm **AWS Auto Scaling Group**, **GCP Managed Instance Group**, **Azure VM Scale Sets**, và trên Kubernetes là **Horizontal Pod Autoscaler (HPA)** cùng **Cluster Autoscaler**.

---

### Ghi chú sửa lỗi transcript
- "you'd like to **develop** your instances" → "you'd like to **double** your instances".
- "**disc** usage" → "**disk** usage".
- "an image which has **already software involved**" → "an image which has **software already installed**".
