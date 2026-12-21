# Bài 13: Triển khai on-premises theo cách truyền thống với Vagrant

> **Tình huống:** phải deploy hệ thống trên **môi trường on-premises** (datacenter của chính tổ chức) theo **cách truyền thống**, tức **không dùng Docker container**, nhưng vẫn muốn **tự động hóa**. Làm thế nào?

---

## 1. Bài toán: deploy web app lên **10 máy**

Có một **web application** cần deploy lên **10 node** (10 host machine). Một cách làm là dùng công cụ **Vagrant** ([bài 05](05-devops-automation-tools.md)).

- Vagrant yêu cầu viết cấu hình bằng **Ruby** (file `Vagrantfile`), trong đó **mô tả hạ tầng dưới dạng code (Infrastructure as Code)**.

### Vagrantfile ví dụ *(dựng lại theo mô tả trong bài giảng)*

```ruby
Vagrant.configure("2") do |config|
  (1..10).each do |i|                                   # vòng lặp tạo 10 máy
    config.vm.define "web-#{i}" do |node|
      node.vm.box      = "ubuntu/jammy64"               # VM image dùng cho máy
      node.vm.hostname = "web-#{i}"                     # tên instance
      node.vm.network "private_network",                # mạng máy sẽ tham gia
                      ip: "192.168.56.#{10 + i}"        # địa chỉ IP
      node.vm.provider "virtualbox" do |vb|
        vb.memory = 2048                                # yêu cầu bộ nhớ (MB)
      end
      node.vm.provision "shell", path: "install-webapp.sh"   # script cài đặt
      # hoặc: node.vm.provision "ansible", playbook: "webapp.yml"
      # hoặc: node.vm.provision "chef_solo" do |chef| ... end
    end
  end
end
```

| Phần cấu hình | Ý nghĩa |
|---|---|
| **Vòng lặp** | Tạo **10 máy** khác nhau |
| **Image** | **VM image** dùng cho máy |
| **Tên** | Tên của từng **instance** |
| **Network + IP** | Máy **tham gia mạng nào**, **địa chỉ IP** là gì |
| **Memory** | **Yêu cầu bộ nhớ** |
| **Script (provision)** | Script **cài đặt mọi thành phần** sau khi node/VM được cấp phát |

---

## 2. Vagrant làm **hai việc**: Provisioning và Configuration

```
   Host machine CÓ HYPERVISOR
            │
            │ ① PROVISIONING: Vagrant TẠO máy ảo (image, tên, mạng, IP, RAM)
            ▼
   ┌──────────────────┐
   │   VM (trống)     │
   └────────┬─────────┘
            │ ② CONFIGURATION: chạy script cài đặt phần mềm
            │    • Shell script (Bash)   • Chef   • Ansible   (tùy sở thích)
            ▼
   ┌──────────────────┐
   │ VM: JDK + Jetty  │
   │     + Web App ✅  │
   └──────────────────┘
```

| Việc | Nội dung |
|---|---|
| **① Provisioning** | Có **host machine có hypervisor** ([bài 08](08-virtual-machines-hypervisors.md)), Vagrant **tạo máy ảo** trên đó |
| **② Configuration** | **Cấu hình** máy ảo bằng script: **shell script**, **file cấu hình Chef**, hoặc **file cấu hình Ansible** ([bài 07](07-scripted-deployment-idempotency.md)), để **cài đặt và deploy** các phần mềm cần cho web application |

→ Đây là **hình dung** về cách deploy một hệ thống lớn trong **môi trường on-premises**.

---

## 3. Giả định lớn: **phải có sẵn mạng và máy**

Cách làm này **giả định một điều lớn**:

```
  ĐIỀU KIỆN TIÊN QUYẾT (làm thủ công, cần chuyên môn)           SAU ĐÓ mới tự động hóa được
  ───────────────────────────────────────────────────          ─────────────────────────────
  👷 Có KỸ SƯ ĐƯỢC ĐÀO TẠO dựng MẠNG cho các host machine   ──►  Vagrant, Chef, Ansible
  🖥️ Có sẵn HOST MACHINE để đưa vào mạng đó                       → provisioning + configuration
```

- Phải có **kỹ sư được đào tạo** để **dựng mạng** cho tất cả host machine.
- Phải có **sẵn host machine** để **đưa vào mạng** đó.
- **Chỉ khi** mạng đã dựng xong và máy đã vào mạng, mới dùng được **công cụ DevOps** (Vagrant, Chef, Ansible) để **provisioning và configuration**.

**Bài tiếp theo:** provisioning và configuration trong **môi trường kiểu cloud**, mối quan tâm **chính** của khóa học.

---

> **📝 Bổ sung, ngoài bài giảng: Vagrant có phù hợp cho production?**
> - **Vagrant được thiết kế chủ yếu cho môi trường phát triển và thử nghiệm** (dựng nhanh vài VM trên máy dev bằng VirtualBox, VMware, Hyper-V). Nó **ít khi dùng để quản lý hạ tầng production** quy mô lớn.
> - Lưu ý giấy phép: từ **2023**, HashiCorp chuyển Vagrant, Terraform, Packer… sang giấy phép **BSL** (Business Source License). Dùng nội bộ thường không sao, nhưng doanh nghiệp nên kiểm tra. Có **OpenTofu** là bản fork mã nguồn mở của Terraform.
> - **On-premises production** hiện nay thường dùng:
>
> | Việc | Công cụ phổ biến |
> |---|---|
> | Nền tảng ảo hóa | **VMware vSphere**, **Proxmox VE**, **OpenStack**, Hyper-V / Azure Stack HCI, Nutanix |
> | **Provisioning** VM, mạng, storage | **Terraform / OpenTofu** (provider vSphere, OpenStack, Proxmox) |
> | Image chuẩn | **Packer** build golden image ([bài 08](08-virtual-machines-hypervisors.md)) |
> | **Configuration** | **Ansible** (phổ biến nhất), Chef, Puppet, Salt |
> | Máy vật lý (bare metal) | PXE boot, **MAAS**, **Tinkerbell**, Ironic |
> | Container on-prem | Kubernetes tự dựng (kubeadm), **OpenShift**, Rancher/RKE2, Tanzu |
>
> - **Phân biệt hai khái niệm** (sẽ còn gặp nhiều):
>   - **Provisioning**: **tạo ra** tài nguyên (máy, mạng, IP, ổ đĩa). Trả lời câu hỏi "**có cái gì**".
>   - **Configuration (management)**: **cấu hình bên trong** tài nguyên đã có (cài gói, sửa file, khởi động dịch vụ). Trả lời câu hỏi "**bên trong nó thế nào**".
> - Giả định "**phải có kỹ sư dựng mạng và có sẵn máy**" chính là **điểm yếu lớn** của on-premises: mua máy mất **hàng tuần đến hàng tháng**, cấu hình switch, VLAN, firewall làm tay. **Cloud** xóa bỏ điểm nghẽn này, vì mạng, máy, IP đều tạo được **bằng API trong vài phút**. Đây là chủ đề bài sau.

---

## 💡 Ý chính

> - **On-premises, cách truyền thống (không container), có tự động hóa:** dùng **Vagrant**.
> - **Vagrantfile** (viết bằng **Ruby**) mô tả **hạ tầng dưới dạng code**:
>   - **vòng lặp** tạo **10 máy**;
>   - mỗi máy có **VM image**, **tên instance**, **mạng**, **IP**, **bộ nhớ**;
>   - và **script cài đặt**.
> - Vagrant làm **2 việc**:
>   1. **Provisioning**: tạo **VM** trên host có **hypervisor**.
>   2. **Configuration**: chạy **shell script / Chef / Ansible** để cài phần mềm cho web app.
> - **Giả định lớn:**
>   - phải có **kỹ sư được đào tạo dựng mạng**;
>   - phải có **sẵn host machine** trong mạng đó.
>
>   Sau đó mới dùng Vagrant, Chef, Ansible để provisioning và configuration.
> - **Bài sau:** provisioning và configuration trong **môi trường cloud**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "this tool requires writing **a ruby application**" | this tool requires writing **a Ruby-based configuration file (Vagrantfile)** | Vagrantfile là cấu hình dùng cú pháp Ruby, không phải "ứng dụng" |
| "So this particular script does two things. **One, it is, so if we provided a host machine**…" | Vagrant does two things: (1) on a host machine **with a hypervisor**, it **creates a VM**; (2) it **provisions/configures** that VM with a script | Giảng viên nói vấp. Hai việc là của **Vagrant**, không phải của script |
| "on an **on premises** environment" | **on-premises** environment | Chính tả chuẩn (có gạch nối, có "s") |
| "**Devops** tools" | **DevOps** tools | Viết hoa chuẩn |
| "**and there** we have these host machines available" | and **that** we have these host machines available | Nghe nhầm |
