# Bài 08: Virtual Machines và Hypervisor (Type 1 và Type 2)

> Ở [bài 07](07-scripted-deployment-idempotency.md), **script** và **công cụ DevOps** giúp deploy **tin cậy hơn, lặp lại được, hiệu quả hơn**, gồm cả cài đặt thành phần lẫn cấu hình môi trường. Bài này **tiến thêm một bước**: **ảo hóa (virtualization)** các thành phần ứng dụng.

---

## 1. Ý tưởng: "chụp" toàn bộ máy thành một **image**

```
  MÁY GỐC (đã cài & kiểm thử)                      MÁY ĐÍCH 1, 2, ..., 10
  ┌──────────────────────────┐                      ┌──────────────────────────┐
  │  Web App                 │                      │  Web App                 │
  │  Web container (Jetty)   │   📸 chụp IMAGE       │  Web container (Jetty)   │
  │  JVM                     │ ──────────────────►  │  JVM                     │  ← y hệt, đúng TRẠNG THÁI
  │  Guest OS + cấu hình     │   (copy image sang)  │  Guest OS + cấu hình     │    lúc chụp
  ├──────────────────────────┤                      ├──────────────────────────┤
  │  Virtual Machine software│                      │  Virtual Machine software│  ← đã có sẵn
  ├──────────────────────────┤                      ├──────────────────────────┤
  │  Phần cứng               │                      │  Phần cứng               │
  └──────────────────────────┘                      └──────────────────────────┘
                                                      ❌ KHÔNG cài đặt gì nữa → chỉ việc CHẠY image
```

1. Trên máy định chạy thành phần ứng dụng (ví dụ **web application**), **cài phần mềm máy ảo (virtual machine software)**.
2. Cài ứng dụng xong thì **chụp toàn bộ image** của máy: **mọi thứ đang chạy**, **kể cả hệ điều hành**.
3. Mang image sang **máy khác** đã có sẵn **phần mềm máy ảo**, rồi **chạy toàn bộ image** đó.
4. Trên máy mới ta có:
   - **chính xác cùng image hệ điều hành** như máy gốc;
   - ứng dụng với **mọi thành phần đã cài**, **ở đúng trạng thái** lúc chụp image.
5. → Thành phần ứng dụng **sẵn sàng chạy**. **Để lại ở trạng thái nào** thì **"hồi sinh" ở đúng trạng thái đó**.

### Ví dụ: chạy 10 instance web app

- **Cài trên 1 máy**, chụp image, mang image sang **9 máy khác** (đã có phần mềm máy ảo), rồi khởi động.
- **Không phải cài đặt gì** trên 10 máy đó.

| | Script / DevOps tool ([bài 07](07-scripted-deployment-idempotency.md)) | Virtual Machine image |
|---|---|---|
| Trên máy mới phải làm gì | **Chạy lại toàn bộ quá trình cài đặt** (tự động) | **Chỉ chuyển image** sang và **khởi động** |
| Thời gian | Có thể **lâu**: ứng dụng phức tạp cần cài **nhiều phần mềm** | **Nhanh hơn** |

---

## 2. Lợi ích lớn nhất: **Reliability** (độ tin cậy)

Khi **kiểm thử** ứng dụng trên máy gốc, ứng dụng **phụ thuộc** vào:
- **phiên bản OS**;
- **môi trường chính xác** của hệ điều hành đó;
- có thể cả **một số cấu hình** đã làm.

Với VM image:
- Ta **lấy nguyên toàn bộ cấu hình**, **không để điều gì cho may rủi**.
- **"Nhấc" toàn bộ môi trường** từ máy này sang máy khác.
- **Giảm tối đa** khả năng **không tương thích** giữa **thứ đã cài** và **nơi chạy ứng dụng**.

| Tiêu chí | Mức cải thiện |
|---|---|
| Hiệu quả, lặp lại được, ít tốn thời gian | Cải thiện **nhỏ** |
| **Tin cậy (reliability)** | ⭐ Cải thiện **lớn nhất**: **cả môi trường** được nhấc từ máy này sang chạy **y hệt** trên máy khác |

---

## 3. Hai cách chạy máy ảo: **Hypervisor Type 1** và **Type 2**

```
        HYPERVISOR TYPE 2 (hosted)                     HYPERVISOR TYPE 1 (bare-metal)
   ┌─────────────┐ ┌─────────────┐               ┌─────────────┐ ┌─────────────┐
   │   App       │ │   App       │               │   App       │ │   App       │
   │ Guest OS ②  │ │ Guest OS ②  │               │ Guest OS    │ │ Guest OS    │  ← CHỈ 1 lớp OS
   └─────────────┘ └─────────────┘               └─────────────┘ └─────────────┘
   ┌─────────────────────────────┐               ┌─────────────────────────────┐
   │ Hypervisor Type 2           │               │ Hypervisor Type 1           │
   │ (VMware Workstation,        │               │ (chạy TRỰC TIẾP trên phần   │
   │  Oracle VirtualBox)         │               │  cứng, "sát bare metal")    │
   ├─────────────────────────────┤               │                             │
   │ Host OS ① (vd: Windows)     │ ← OS thứ nhất  │                             │
   ├─────────────────────────────┤               ├─────────────────────────────┤
   │ Bare metal (máy trạm)       │               │ Bare metal (máy chủ)        │
   └─────────────────────────────┘               └─────────────────────────────┘
     ⚠️ Chạy 2 hệ điều hành chồng nhau              ✅ Hiệu quả hơn, dùng trong CLOUD
     ✅ Tiện: cài lên máy có sẵn OS
```

### 3.1. Hypervisor Type 2: tiện lợi

- Chạy trên **máy thông thường**, ví dụ **máy trạm** gồm **phần cứng (bare metal)** và **một hệ điều hành** (vd: **Windows**).
- Cài **phần mềm ảo hóa** lên đó, ví dụ **VMware Workstation** hoặc **Oracle VirtualBox** (VirtualBox là **mã nguồn mở**).

**Tự thử ngay trên máy:**
1. Cài VirtualBox.
2. Cài ứng dụng bên trong máy ảo, rồi **chụp image**.
3. **Xóa sạch** bản cài đó.
4. Chạy lại ứng dụng **từ image**. Bạn sẽ thấy cách làm này **rất tiện**.
5. Có thể **lặp lại** trên các máy khác có **cùng loại hypervisor**.

**Ưu điểm:** **tiện**. Làm được **ngay trên máy trạm** đã có OS mà OS đó **không có sẵn hypervisor**: chỉ cần **cài thêm hypervisor Type 2** là bắt đầu ảo hóa môi trường và dùng máy ảo.

### 3.2. Hypervisor Type 1: hiệu quả

- **Gần với phần cứng (bare metal)** hơn: hypervisor **chạy thẳng trên máy vật lý**.
- **Trên hypervisor** chạy **trực tiếp** image máy ảo.
- **Không có OS nằm giữa** hypervisor và máy vật lý như ở Type 2.
- Thường dùng trong **môi trường cloud**, nơi **mọi thứ** chạy trên cloud **đều chạy trên máy ảo**.

### 3.3. Vì sao Type 1 hiệu quả hơn?

| | Type 2 | Type 1 |
|---|---|---|
| Số hệ điều hành đang chạy | **Hai**: OS của **máy trạm** + OS **đi kèm image máy ảo** | **Một**: chỉ OS **đi kèm image máy ảo** |
| Tiện lợi | ✅ Cài lên máy có sẵn OS | Cần máy chủ dành riêng |
| Hiệu năng | Thấp hơn (thêm một lớp OS) | ✅ **Hiệu quả hơn** |
| Dùng ở đâu | Máy trạm của dev, học tập, thử nghiệm | **Datacenter, cloud** |

---

## 4. Kết quả đạt được

Với máy ảo, quy trình deploy đã được cải thiện:
- **Tin cậy hơn rất nhiều** so với trước.
- **Cải thiện một phần** về **khả năng lặp lại** và **thời gian** deploy.

---

> **📝 Bổ sung, ngoài bài giảng: ví dụ hypervisor thực tế**
>
> | Type 1 (bare-metal) | Type 2 (hosted) |
> |---|---|
> | **VMware ESXi** (vSphere) | **VMware Workstation** (Windows/Linux), **VMware Fusion** (macOS) |
> | **Microsoft Hyper-V** | **Oracle VirtualBox** |
> | **Xen** (AWS thế hệ cũ, Citrix Hypervisor) | Parallels Desktop (macOS) |
> | **KVM** (tích hợp trong nhân Linux; nền của **AWS Nitro**, Google Cloud, OpenStack, Proxmox) | QEMU (khi chạy không có KVM) |
>
> - **Ranh giới không tuyệt đối:**
>   - **Hyper-V** có sẵn trên Windows Pro/Enterprise. Khi bật nó, chính Windows lại chạy **phía trên** hypervisor, nên vẫn là **Type 1**.
>   - **KVM** biến **nhân Linux thành hypervisor**, thường được xếp vào **Type 1** dù có OS host.
> - **VirtualBox**: phần lõi là **mã nguồn mở (GPL)**, nhưng gói **Extension Pack** có giấy phép riêng. Dùng trong doanh nghiệp nên kiểm tra điều khoản.

> **📝 Bổ sung, ngoài bài giảng: VM image trong thực tế**
> - Thường **không "chụp tay"** một máy đang chạy. Thay vào đó, dùng công cụ như **Packer** build **golden image** tự động từ script/Ansible ([bài 07](07-scripted-deployment-idempotency.md)): **script chạy một lần lúc build**, rồi image được **dùng lại nhiều lần**. Đây chính là **immutable infrastructure**.
> - Định dạng image: **AMI** (AWS), **VHD/VHDX** (Azure/Hyper-V), **VMDK/OVA** (VMware), **qcow2** (KVM).
> - **"Đúng trạng thái lúc chụp"** thường là trạng thái **ổ đĩa**. **Snapshot** của hypervisor có thể lưu cả **bộ nhớ RAM** (máy chạy tiếp như chưa từng dừng), nhưng image dùng để deploy hàng loạt thường chỉ chứa **ổ đĩa**. Khi nhân bản cần **làm sạch** thông tin riêng của máy (hostname, SSH host key, machine ID… bằng `sysprep` hoặc `cloud-init`).
>
> **Nhược điểm của VM** (là động lực cho **container** ở bài sau):
>
> | Nhược điểm | Giải thích |
> |---|---|
> | **Image nặng** | Chứa **cả hệ điều hành**: **vài GB đến hàng chục GB**, chuyển và lưu trữ tốn kém |
> | **Khởi động chậm** | Phải **boot cả OS**: **hàng chục giây đến vài phút** |
> | **Tốn tài nguyên** | **Mỗi VM một OS riêng**: 10 VM là 10 nhân OS, 10 lần RAM cho OS |
> | **Mật độ thấp** | Mỗi máy chủ chỉ chạy được **số lượng VM hạn chế** |
> | **Vá lỗi OS** | Mỗi VM có OS riêng phải **cập nhật bảo mật** |

---

## 💡 Ý chính

> - **Ảo hóa:**
>   - Cài phần mềm máy ảo, cài ứng dụng, rồi **chụp image toàn bộ máy** (gồm **cả OS**).
>   - Mang image sang máy khác (đã có phần mềm máy ảo) và **chạy**: **cùng OS, cùng thành phần, cùng trạng thái** lúc chụp.
> - Chạy **10 instance**: cài **1 lần**, nhân image ra 10 máy, **không cài đặt gì thêm**.
> - **Lợi ích lớn nhất là độ tin cậy:**
>   - Nhấc **toàn bộ môi trường** (phiên bản OS, cấu hình…) sang máy khác, nên **giảm tối đa lỗi không tương thích**.
>   - Lặp lại được và thời gian deploy chỉ là **cải thiện nhỏ**.
> - **Hypervisor Type 2** (VMware Workstation, VirtualBox):
>   - Cài **trên một OS có sẵn**, **tiện** cho máy trạm.
>   - Nhưng chạy **2 OS** chồng nhau.
> - **Hypervisor Type 1**:
>   - Chạy **thẳng trên phần cứng**, chỉ **1 OS** (của VM).
>   - **Hiệu quả hơn**, dùng trong **cloud**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "a web application **we wants** to run" | a web application **we want** to run | Sai ngữ pháp |
| "Oracle VirtualBox is actually **an open source**" | Oracle VirtualBox is actually **open source** | Thừa mạo từ |
| "you can actually try this **pretty convenient**" | you can try this **pretty conveniently** | Sai từ loại |
| "**hypervisor one**" / "**hypervisor-I**" / "**hypervisor-II**" | **Type 1 hypervisor** / **Type 2 hypervisor** | Chuẩn hóa thuật ngữ |
| "the image **that we have taken it** from our original machine" | the image **that we have taken** from our original machine | Thừa "it" |
| "**these** hypervisor of type two" | **this** type 2 hypervisor | Sai số |
| "in terms of its **repeated repeatability**" | in terms of its **repeatability** | Lặp từ |
| "help us **doing** installation" | help us **do** the installation | Sai ngữ pháp |
| "We have lifted the entire environment from this machine **over this machine**" | …from this machine **onto that machine** | Giới từ sai |
