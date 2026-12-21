# Bài 10: Containers và Virtual Machines

> Đã thấy lợi ích của việc deploy bằng **virtual machine** ([bài 08](08-virtual-machines-hypervisors.md), [09](09-vm-resource-sharing-isolation.md)). Giờ **tiến thêm một bước**: deploy bằng **container**.

---

## 1. So sánh trực quan

```
        VIRTUAL MACHINE DEPLOYMENT                        CONTAINER DEPLOYMENT
  ┌──────────────┐ ┌──────────────┐               ┌──────────────┐ ┌──────────────┐
  │ Web App      │ │ Web App      │               │ Web App      │ │ Web App      │
  │ Web container│ │ Web container│               │ Web container│ │ Web container│
  │ JVM          │ │ JVM          │               │ JVM          │ │ JVM          │
  │ ┌──────────┐ │ │ ┌──────────┐ │               │ System libs  │ │ System libs  │
  │ │ GUEST OS │ │ │ │ GUEST OS │ │ ← nặng         │ (vd: Linux)  │ │ (vd: Linux)  │ ← KHÔNG có OS
  │ └──────────┘ │ │ └──────────┘ │               └──────────────┘ └──────────────┘
  └──────────────┘ └──────────────┘               ┌───────────────────────────────┐
  ┌───────────────────────────────┐               │      Container Runtime        │
  │      Hypervisor               │               ├───────────────────────────────┤
  ├───────────────────────────────┤               │      Host OS                  │
  │      Phần cứng                │               ├───────────────────────────────┤
  └───────────────────────────────┘               │      Phần cứng                │
                                                  └───────────────────────────────┘
```

> Có thể coi **container** như **máy ảo hạng nhẹ (lightweight virtual machine)**. Về ý tưởng chúng giống VM, nhưng có **những khác biệt đáng kể**, và chính những khác biệt đó khiến ta **dùng container thay cho VM**.

---

## 2. Khác biệt ①: cách **tạo image**

| | **VM image** | **Container image** |
|---|---|---|
| Nguồn | Một **máy đang chạy** đã cài ứng dụng, có **phần mềm ảo hóa** | **Không cần máy đang chạy**. Chỉ cần **các chỉ dẫn (instructions)** |
| Cách tạo | **"Dump" toàn bộ máy** thành image | **Docker** (hoặc container engine khác) **chuyển chỉ dẫn thành image** |
| Chứa gì | **Cả hệ điều hành (guest OS)** | **Không có guest OS**, chỉ có **thư viện hệ thống** của OS đó |
| Kích thước | **Rất nặng** | **Rất nhẹ** |

```
  VM:         [máy đang chạy + app] ──dump toàn bộ──► VM image (có cả OS)

  Container:  [file CHỈ DẪN] ──docker build──► container image (chỉ thư viện hệ thống + app)
              (bài sau sẽ xem chi tiết)
```

> ✅ **Điểm cộng lớn:** tạo container image **không cần máy chủ đang chạy** như VM. Chỉ cần **viết chỉ dẫn**.

Ví dụ trước một file chỉ dẫn (**Dockerfile**) *(bổ sung, bài sau sẽ học kỹ)*:

```dockerfile
# Base image: thư viện hệ thống Linux + JRE
FROM eclipse-temurin:17-jre
# Đưa ứng dụng vào
COPY target/myapp.jar /app/myapp.jar
CMD ["java", "-jar", "/app/myapp.jar"]
```

---

## 3. Khác biệt ②: cách **khởi động**

- Trên **host machine**, **container runtime** **đã chạy sẵn**.
- Mang image tới và chạy: runtime **chỉ cần khởi động image**. Trong image **không có hệ điều hành**, nên **không phải boot OS**.
- → Container **khởi động rất nhanh**.

| | VM | Container |
|---|---|---|
| Khi khởi động | **Boot cả guest OS** rồi mới chạy ứng dụng | **Không boot OS**, chỉ khởi động **các thành phần bên trong** container |
| Thời gian | Lâu | **Chỉ bằng thời gian khởi động các thành phần** trong container |

---

## 4. System call đi đâu? *(theo lời giảng)*

Giảng viên mô tả:
- Image được tạo với **Linux làm base image**, nên container chạy **trong môi trường Linux**, như thể đang chạy trên một hệ điều hành Linux.
- Các thành phần (web container, JVM, web app) khi cần **system call** sẽ gọi **system call Linux**, thông qua **thư viện có sẵn** trong image.
- **Container runtime** **chuyển đổi** chúng thành **system call của OS host**. Nếu host là **Windows** còn container là **Linux**, runtime sẽ **chuyển system call Linux sang Windows**.

> ⚠️ **Mô tả này chưa chính xác.** Xem phần bổ sung ngay bên dưới.

> **📝 Bổ sung, ngoài bài giảng: container thực sự hoạt động thế nào**
>
> **1. Container dùng CHUNG KERNEL với host, không có "dịch" system call:**
> ```
>   Process trong container ──system call──► KERNEL LINUX của host (gọi TRỰC TIẾP)
>                                              ▲
>   Container runtime (runc) chỉ làm việc lúc KHỞI TẠO:
>     • Namespaces → cô lập "tầm nhìn": PID, mạng, mount (filesystem), hostname, user, IPC
>     • cgroups    → giới hạn tài nguyên: CPU, RAM, I/O  (đúng vai trò "hạn mức" ở bài 09)
>   rồi "đứng ngoài": KHÔNG nằm trên đường đi của system call
> ```
> Container thực chất là **một process bình thường** của host, được **cô lập** bằng namespaces và **giới hạn** bằng cgroups. Vì không có lớp trung gian nên hiệu năng **gần như bằng chạy trực tiếp**.
>
> **2. Container Linux trên Windows/macOS chạy thế nào?** **Không** phải nhờ dịch system call Linux sang Windows. **Docker Desktop** chạy **một máy ảo Linux nhẹ**: trên Windows là **WSL 2** hoặc Hyper-V, trên macOS là Apple Virtualization framework. Container Linux chạy trên **kernel Linux của máy ảo đó**.
> ```
>   Windows host
>   └── WSL 2 / Hyper-V (VM Linux nhẹ) ── kernel Linux
>         └── container Linux A, container Linux B …
> ```
> Ngược lại, **Windows container** (image gốc Windows Server) chỉ chạy được trên **host Windows**. Quy tắc chung: **container phải khớp kernel với host** (Linux với Linux, Windows với Windows).
>
> **3. "Container giống hệt VM" là chưa đúng về cô lập:**
>
> | | VM | Container |
> |---|---|---|
> | Kernel | **Riêng** cho mỗi VM | **Dùng chung** kernel host |
> | Ranh giới cô lập | **Mạnh** (phần cứng ảo hóa) | **Yếu hơn**: lỗ hổng kernel có thể cho phép "thoát" container (container escape) |
> | Chạy OS khác loại | ✅ (Windows VM trên host Linux) | ❌ phải cùng loại kernel |
> | Kích thước image | GB | **MB** đến vài trăm MB |
> | Khởi động | Hàng chục giây đến phút | **Mili-giây đến vài giây** |
> | Mật độ trên 1 máy | Hàng chục VM | **Hàng trăm container** |
>
> **4. "Chỉ dùng container" cũng là nói quá.** Thực tế **VM và container đi cùng nhau**:
> - Trên cloud, **container chạy bên trong VM** (node Kubernetes là VM).
> - **Đa khách hàng (multi-tenant)**, cần cô lập mạnh: dùng **microVM** như **Firecracker** (nền của AWS Lambda/Fargate), **Kata Containers**, hoặc **gVisor** (chặn system call trong user space).
> - Ứng dụng cần **kernel riêng**, OS khác, hoặc phần mềm cũ: vẫn dùng VM.
>
> **5. Image "không có OS" nghĩa là gì?** Image **không chứa kernel**, nhưng **có userland** của một bản phân phối: thư viện C (glibc/musl), shell, công cụ, trình quản lý gói. Ví dụ `alpine` chỉ vài MB, `ubuntu` vài chục MB. Có loại tối giản như **distroless** (chỉ thư viện cần thiết, không có shell) giúp **nhẹ hơn** và **ít bề mặt tấn công** hơn.

---

## 5. Hai lợi ích rõ rệt của container so với VM

| # | Lợi ích | Giải thích |
|---|---|---|
| ① | **Image nhẹ** | **Dễ copy** từ máy này sang máy khác, **chiếm ít dung lượng đĩa** |
| ② | **Khởi động nhanh** | **Không phải boot OS**, nên **tiết kiệm** thời gian đó. Chỉ tốn thời gian **khởi động các thành phần** trong container |

> **Tóm lại:** container **giống máy ảo** nhưng có **những lợi thế riêng**. Vì vậy, theo giảng viên, **bất cứ khi nào cần ảo hóa**, ta sẽ **dùng container**.

---

## 💡 Ý chính

> - **Container** là **máy ảo hạng nhẹ**, giống VM về ý tưởng, nhưng khác ở hai điểm then chốt.
> - **Tạo image:**
>   - **VM image** = **dump cả một máy đang chạy**, **có guest OS**, nên **nặng**.
>   - **Container image** = tạo từ **chỉ dẫn** (Dockerfile), **không cần máy đang chạy**, **không có guest OS** (chỉ có **thư viện hệ thống**), nên **nhẹ**.
> - **Khởi động:**
>   - Container runtime **chạy sẵn** trên host. Chạy image thì **không boot OS**, nên **rất nhanh**.
> - **Lợi ích:** image **nhẹ** (dễ copy, ít dung lượng) và **khởi động nhanh**.
> - ⚠️ *Ngoài bài giảng:*
>   - Container **dùng chung kernel host** và **gọi system call trực tiếp**, **không** có runtime "dịch" system call.
>   - Container Linux trên Windows chạy qua **VM Linux nhẹ (WSL 2)**.
>   - Cô lập của container **yếu hơn** VM, nên thực tế **container thường chạy bên trong VM**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "Two very distinct **advantage**" | Two very distinct **advantages** | Thiếu số nhiều |
| "smaller amount of **disc** space" | smaller amount of **disk** space | Chính tả |
| "So they are **exactly the same** as virtual machines" | They are **conceptually similar to** virtual machines | Nói quá: cô lập và kernel khác nhau (xem bổ sung) |
| "any system calls… **needs** to make, they all **go through container runtime**" | …**need** to make go **directly to the host kernel** | Sai ngữ pháp, và **sai kỹ thuật**: runtime không nằm trên đường đi của system call |
| "this container runtime will **convert it into the host operating system system calls**… Linux system calls are converted into Windows system calls" | (giữ nguyên ý trong mục 4, có ghi chú) | **Sai kỹ thuật**: container Linux trên Windows chạy trong VM Linux (WSL 2), không dịch system call |
| "we take a dump of the entire machine and that is what we **call as** virtual machine image" | that is what we **call a** virtual machine image | Thừa "as" |
| "we will **only** use containers" | (giữ nguyên) | Nói quá: VM vẫn cần cho cô lập mạnh, kernel khác (xem bổ sung) |
