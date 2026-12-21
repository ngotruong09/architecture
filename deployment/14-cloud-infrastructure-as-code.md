# Bài 14: Chuyển hạ tầng lên Cloud: Infrastructure as Code

> Ở [bài 13](13-on-premises-deployment-vagrant.md), triển khai on-premises **giả định phải có sẵn máy và kỹ sư dựng mạng**. Bài này xem điều gì thay đổi khi **chuyển hạ tầng lên cloud**.

---

## 1. Thay phần cứng vật lý bằng tài nguyên ảo trên cloud

```
        ON-PREMISES (bài 13)                               CLOUD
  ┌───────────────────────────────┐            ┌────────────────────────────────────┐
  │ 🖥️ Máy chủ VẬT LÝ              │            │ ☁️ Virtual cloud machines (VM)       │
  │ 🔌 Switch, router, cáp VẬT LÝ  │   ──────►  │ ☁️ Virtual cloud network (VPC/VNet)  │
  │ 👷 kỹ sư lắp đặt, cấu hình tay │            │ 📜 tạo bằng LỆNH / SCRIPT (code)     │
  └───────────────────────────────┘            └────────────────────────────────────┘
```

- **Toàn bộ phần cứng vật lý**, gồm **phần cứng tính toán** và **phần cứng mạng**, được thay bằng **máy ảo trên cloud** và **mạng ảo trên cloud**.
- Cách này **đơn giản hơn nhiều** so với quản lý **máy vật lý** và **mạng vật lý**, vì:
  - Máy ảo **tạo được chỉ bằng một lệnh**.
  - Có thể viết **script** tạo **hàng nghìn máy ảo** trên cloud **trong nháy mắt**.
  - **Mạng ảo** cũng **tạo được bằng script**.

---

## 2. Infrastructure as Code (IaC)

> Toàn bộ hạ tầng **trước đây là vật lý** giờ được thay bằng hạ tầng **tạo ra từ script**, hay gọi là **code**. Đó là **Infrastructure as Code**.

### Ví dụ IaC *(bổ sung: Terraform trên AWS)*

```hcl
# Mạng ảo
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "web" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}

# 10 máy ảo, dùng image ĐÃ CÀI SẴN container runtime
resource "aws_instance" "web" {
  count         = 10
  ami           = var.container_ready_ami
  instance_type = "t3.medium"
  subnet_id     = aws_subnet.web.id
  tags = {
    Name        = "web-${count.index}"
    Environment = var.environment
  }
}
```

```bash
terraform apply -var-file=test.tfvars   # dựng môi trường TEST
terraform apply -var-file=prod.tfvars   # dựng môi trường PRODUCTION giống hệt
terraform destroy -var-file=test.tfvars # xóa khi không dùng → hết tốn tiền
```

---

## 3. Lợi ích lớn nhất: **dựng lại môi trường trong nháy mắt**

```
                       CÙNG MỘT BỘ CODE HẠ TẦNG
                                │
          ┌─────────────────────┼─────────────────────┐
          ▼                     ▼                     ▼
   ┌─────────────┐       ┌─────────────┐       ┌─────────────┐
   │    TEST     │       │   STAGING   │       │ PRODUCTION  │
   │ (bản sao)   │       │ (bản sao)   │       │             │
   └─────────────┘       └─────────────┘       └─────────────┘
       chỉ tốn CHI PHÍ cho máy đang chạy, nhưng TẠO RA ngay lập tức
```

- Có thể **dựng lại môi trường** ngay lập tức. Cần **một môi trường giống hệt**? **Rất dễ**.
- **Chỉ tốn chi phí** cho các máy **khởi tạo** trên cloud, nhưng việc tạo thì **gần như tức thì**.
- → Đây là **lợi ích lớn nhất** khi chuyển lên cloud.

**Hai chiều đều được:**

| Hướng | Cách làm |
|---|---|
| **Production → Test** | Đã có production thì tạo **môi trường test bản sao** |
| **Test → Production** | **Dựng test trước**. Khi mọi thứ ổn thì tạo **production tương tự** trên cloud |

> Lên cloud còn **nhiều lợi ích khác**. **Sự đơn giản trong deployment** chỉ là **một** trong số đó.

---

## 4. Máy ảo có **sẵn container runtime**

```
   ┌──────────────────────────────┐
   │  Container    Container  ... │  ← deploy ứng dụng dưới dạng container (bài 10, 11)
   ├──────────────────────────────┤
   │  Container runtime (Docker)  │  ← CÓ SẴN trong image của VM
   ├──────────────────────────────┤
   │  Cloud VM                    │  ← chỉ cần chọn ĐÚNG IMAGE khi tạo VM
   ├──────────────────────────────┤
   │  Hạ tầng của nhà cung cấp     │
   └──────────────────────────────┘
```

- Thay cho máy vật lý, giờ có **máy ảo**, và **phía trên** là **container runtime**.
- Chọn **image đã cài sẵn container runtime** (Docker) thì chỉ cần **khởi tạo một VM** với **đúng image đó**.
- Việc này cũng **đơn giản hóa deployment đáng kể**.

→ Sẵn sàng chuyển sang **mức đơn giản hóa deployment tiếp theo**.

---

> **📝 Bổ sung, ngoài bài giảng: công cụ IaC và image có sẵn container runtime**
>
> | Loại | Ví dụ |
> |---|---|
> | IaC đa cloud | **Terraform / OpenTofu**, **Pulumi** (viết bằng TypeScript, Python, Go…) |
> | IaC riêng từng cloud | **AWS CloudFormation / CDK**, **Azure Bicep / ARM**, Google Cloud Deployment Manager / Infrastructure Manager |
> | Image tối ưu cho container | **Bottlerocket**, **Amazon ECS-optimized AMI** (AWS), **Container-Optimized OS** (GCP), **Flatcar** |
> | Cấu hình lúc khởi động VM | **cloud-init / user-data**: script chạy **lần đầu** khi VM boot (cài Docker, kéo image, chạy container) |
>
> **Thực hành tốt với IaC:**
> - **Lưu code trong Git**, review qua pull request, chạy `terraform plan` để **xem trước thay đổi** trước khi `apply`.
> - **State** của Terraform lưu ở **backend dùng chung có khóa** (S3 + DynamoDB, Azure Storage, Terraform Cloud). Không lưu trên máy cá nhân.
> - **Module hóa**: một module "web tier" dùng lại cho mọi môi trường, chỉ khác **biến**.
> - **Không sửa tay trên console**. Sửa tay gây **drift**: code và thực tế lệch nhau.
> - Quét IaC tìm cấu hình sai bảo mật (**Checkov**, tfsec/Trivy): bucket public, security group mở `0.0.0.0/0`…

> **📝 Bổ sung, ngoài bài giảng: những điều "trong nháy mắt" chưa nói hết**
> - **Hạn mức (quota)**: tài khoản cloud mặc định **giới hạn** số vCPU/instance theo region. Muốn "hàng nghìn máy" phải **xin nâng quota** trước.
> - **Chi phí**: dựng nhanh thì **quên tắt cũng nhanh**. Cần gắn **tag** (môi trường, chủ sở hữu), đặt **budget alert**, và **tự động tắt** môi trường test ngoài giờ.
> - **Vẫn cần chuyên môn mạng**: VPC, subnet, routing, NAT, security group, kết nối on-prem (VPN/Direct Connect/ExpressRoute) vẫn phải **thiết kế đúng**. Chỉ là không còn phải **đi dây và lắp máy**.
> - **Mô hình trách nhiệm chia sẻ (shared responsibility)**: nhà cung cấp lo **phần cứng, datacenter**. **Bạn** lo **cấu hình, dữ liệu, quyền truy cập, vá OS** trong VM ([security](../security/00-overview.md)).
> - **Môi trường bản sao không có nghĩa dữ liệu bản sao**: môi trường test **không** được chứa dữ liệu khách hàng thật chưa che giấu ([security/33](../security/33-data-at-rest-security.md)).

---

## 💡 Ý chính

> - **Lên cloud**: thay **máy vật lý** và **mạng vật lý** bằng **máy ảo cloud** và **mạng ảo cloud**, **tạo được bằng lệnh/script**. Có thể tạo **hàng nghìn VM** và **mạng ảo** **trong nháy mắt**.
> - **Infrastructure as Code**: hạ tầng (trước là vật lý) giờ được **tạo từ code**.
> - **Lợi ích lớn nhất:** **dựng lại môi trường tức thì**.
>   - Tạo **bản sao** (production → test, hoặc test → production) rất dễ.
>   - Chỉ tốn **chi phí** cho máy đang chạy.
> - **VM dùng image có sẵn container runtime** (Docker): chỉ cần khởi tạo VM với **đúng image**, nên deploy **đơn giản hơn nhiều**.
> - Đây là **một trong nhiều lợi ích** của cloud. Tiếp theo là **mức đơn giản hóa deployment cao hơn**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "the machines that we are **spinning off** in the cloud" / "just **spin off** a virtual machine" | **spinning up** / **spin up** | Thành ngữ: *spin up* = khởi tạo. *Spin off* = tách ra (nghĩa khác) |
| "which we **call it as** infrastructure as code" | which we **call** infrastructure as code | Thừa "it as" |
| "lots of other advantages **on going on** cloud" | lots of other advantages **of going to the** cloud | Sai giới từ |
| "container **run time**" | container **runtime** | Viết liền |
| "docker container runtime" | **Docker** container runtime | Viết hoa tên riêng |
