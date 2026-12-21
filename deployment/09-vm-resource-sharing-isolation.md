# Bài 09: Chia sẻ tài nguyên phần cứng và cô lập ứng dụng bằng Virtual Machine

> Ngoài lợi ích **deploy tin cậy** ([bài 08](08-virtual-machines-hypervisors.md)), máy ảo còn giải quyết bài toán **dùng phần cứng hiệu quả** mà **không để các ứng dụng ảnh hưởng lẫn nhau**.

---

## 1. Khó khăn thực tế: không biết trước cần bao nhiêu tài nguyên

Khi **mua phần cứng** để chạy ứng dụng, ta **không biết chính xác** năng lực cần dùng, vì **nhu cầu của ứng dụng thay đổi theo thời gian**:

| | Hôm nay | Ngày mai |
|---|---|---|
| **App 1** | RAM **5 GB** | RAM **10 GB** ↑ |
| **App 2** | RAM **8 GB** | RAM **4 GB** ↓ |

- CPU cũng vậy.
- → **Không ứng dụng nào** có nhu cầu **cố định** về **tài nguyên hệ điều hành** như **CPU, RAM, disk…**

---

## 2. Chiến lược: mua **một máy lớn**, chạy **nhiều ứng dụng** trên đó

```
   Mỗi app 1 máy riêng (lãng phí)              Gộp nhiều app trên 1 máy lớn (hiệu quả)
   ┌──────┐ ┌──────┐ ┌──────┐                   ┌────────────────────────────────┐
   │App 1 │ │App 2 │ │App 3 │                   │  App 1 + App 2 + App 3         │
   │▓▓░░░░│ │▓▓▓▓▓░│ │▓░░░░░│                   │  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░        │
   └──────┘ └──────┘ └──────┘                   └────────────────────────────────┘
   nhiều phần ░ bỏ trống                        nhu cầu TỔNG HỢP sát với năng lực máy
```

- **Gộp** nhu cầu của nhiều ứng dụng trên **một máy**.
- Ứng dụng này **tăng** thì ứng dụng kia có thể **giảm**, nên **nhu cầu tổng hợp** **khớp hơn nhiều** với **năng lực phần cứng thật** của máy vật lý.
- → **Tận dụng phần cứng hiệu quả hơn nhiều**.

---

## 3. Vấn đề: tài nguyên **dùng chung**, nên các ứng dụng **giành giật** nhau

Phần cứng giờ được **chia sẻ giữa nhiều ứng dụng**. **Về năng lực** thì chia sẻ hiệu quả, nhưng:

```
                    MỘT HỆ ĐIỀU HÀNH, 12 CPU dùng chung
   ┌──────────────────────────────────────────────────────────────────┐
   │  App 1 (nội bộ)           App 2 (khách hàng)    App 3 (khách hàng)│
   │  ⏰ batch mỗi 2–3 giờ                                              │
   │  ████████████████████     ░                     ░                 │
   │  CHIẾM GẦN HẾT CPU 🐷      thiếu CPU → CHẬM 🐌    thiếu CPU → CHẬM 🐌│
   └──────────────────────────────────────────────────────────────────┘
```

- **App 1** **thường xuyên** chạy **batch process**, ví dụ **mỗi 2–3 giờ**.
- Khi batch chạy, nó có thể **chiếm toàn bộ CPU** của hệ điều hành.
- **App 2** và **App 3** đang **phục vụ request khách hàng** nên **không đủ CPU**.
- → Một **ứng dụng nội bộ** (App 1) có thể **làm chậm các ứng dụng phục vụ khách hàng**.

---

## 4. Giải pháp: **Virtual Machines**, mỗi VM một **hạn mức tài nguyên cố định**

```
                       MÁY VẬT LÝ: 12 CPU
   ┌────────────────────┬────────────────────┬────────────────────┐
   │ VM 1: 4 CPU        │ VM 2: 4 CPU        │ VM 3: 4 CPU        │
   │ Guest OS 1         │ Guest OS 2         │ Guest OS 3         │
   │ App 1 (batch)      │ App 2 (khách hàng) │ App 3 (khách hàng) │
   │ ████ (dùng hết 4)  │ ██░░  vẫn đủ CPU ✅ │ █░░░  vẫn đủ CPU ✅ │
   ├────────────────────┴────────────────────┴────────────────────┤
   │                 Hypervisor (Type 1 hoặc Type 2)              │
   ├──────────────────────────────────────────────────────────────┤
   │                       Phần cứng                              │
   └──────────────────────────────────────────────────────────────┘
```

- **Ảo hóa** môi trường: đưa vào **hypervisor Type 1 hoặc Type 2** ([bài 08](08-virtual-machines-hypervisors.md)), chạy mỗi ứng dụng như **một ứng dụng trong máy ảo**.
- Trên máy giờ có **3 hệ điều hành** khác nhau, **mỗi cái được cấp hạn mức tài nguyên cố định (fixed quota)**.
- **Ví dụ:** máy có **12 CPU**, cấp **4 CPU cho VM 1**, **4 cho VM 2**, **4 cho VM 3**. Cách chia **tùy ý**.
- **Mỗi ứng dụng**, thông qua máy ảo của nó, **chỉ truy cập được hạn mức của mình**.
- → Dù **batch** chạy trên **VM 1**, nó **không chiếm** tài nguyên đã cấp cho **VM 2** và **VM 3**.

### Kết quả

| Mục tiêu | Đạt được |
|---|---|
| **Tận dụng năng lực hiệu quả** | ✅ Nhiều ứng dụng trên một máy lớn |
| **Cô lập (isolation)** | ✅ Ứng dụng **không ảnh hưởng hiệu năng** của nhau |

---

> **📝 Bổ sung, ngoài bài giảng: thuật ngữ và đánh đổi**
> - Vấn đề ở mục 3 có tên là **"noisy neighbor"** (hàng xóm ồn ào). Đây là liên hệ với [Bulkhead pattern ở reliability](../reliability/38-reliability-recap.md): **ngăn cách tài nguyên** để sự cố một phần không lan ra toàn bộ.
> - **Đánh đổi của hạn mức cố định:** nếu VM 1 đang rảnh mà VM 2 quá tải, VM 2 **không mượn được** CPU của VM 1. Một phần lợi ích "gộp nhu cầu" ở mục 2 **bị mất**. Hypervisor giảm bớt vấn đề này bằng:
>   - **Overcommit**: tổng vCPU cấp cho các VM **lớn hơn** số CPU vật lý, dựa trên giả định không phải VM nào cũng bận cùng lúc.
>   - **Shares / reservations / limits** (VMware): đảm bảo mức tối thiểu, cho phép dùng thêm khi máy còn rảnh.
>   - **Memory ballooning**: thu hồi RAM VM không dùng.
> - **Cô lập không chỉ là hiệu năng:**
>   - **Lỗi**: một VM crash hoặc kernel panic không kéo theo VM khác.
>   - **Bảo mật**: ranh giới giữa các VM **mạnh**, vì mỗi VM có kernel riêng.
>   - **Phụ thuộc**: mỗi app có thể dùng phiên bản OS hoặc thư viện khác nhau mà không xung đột.
> - **Cloud chính là ý tưởng này ở quy mô khổng lồ:** nhà cung cấp mua máy chủ rất lớn rồi **chia thành VM** bán cho nhiều khách hàng. Các loại VM "burstable" (vd: AWS T-series) cho dùng vượt hạn mức trong thời gian ngắn bằng **CPU credit**.
> - **Báo trước bài sau:** **container** đạt được **cô lập tài nguyên tương tự** (qua **cgroups** của Linux) mà **không cần mỗi app một hệ điều hành riêng**, nên nhẹ hơn nhiều. Trong Kubernetes, hạn mức được khai báo bằng **`requests`** và **`limits`**:
>   ```yaml
>   resources:
>     requests: { cpu: "500m", memory: "512Mi" }   # mức đảm bảo, dùng để xếp lịch
>     limits:   { cpu: "2",    memory: "1Gi" }     # mức trần, chặn "noisy neighbor"
>   ```

---

## 💡 Ý chính

> - **Không biết trước** ứng dụng cần bao nhiêu **CPU, RAM, disk**, vì nhu cầu **thay đổi theo thời gian** (App 1 tăng, App 2 giảm…).
> - **Chiến lược:** mua **một máy lớn**, chạy **nhiều ứng dụng**. **Nhu cầu tổng hợp** sát với năng lực máy, nên **dùng phần cứng hiệu quả**.
> - **Vấn đề:** tài nguyên **dùng chung**. Ví dụ App 1 (nội bộ) chạy **batch** mỗi 2–3 giờ, **chiếm hết CPU**, làm **chậm App 2, App 3** đang phục vụ khách hàng.
> - **Giải pháp:** **Virtual Machines**.
>   - Mỗi ứng dụng chạy trong **VM riêng** với **hạn mức tài nguyên cố định** (vd: 12 CPU chia 4/4/4).
>   - Batch trong VM 1 **không lấn** sang VM 2, VM 3.
> - → Vừa **tận dụng năng lực hiệu quả**, vừa **cô lập** ứng dụng để **không ảnh hưởng hiệu năng** của nhau.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "and four **two** VM three" | and four **to** VM three | Nghe nhầm to → two |
| "let's say these three applications, they're running on this **virtual machine**" | …running on this **(physical) machine** | Dùng nhầm từ: lúc này chưa ảo hóa |
| "**Although the capacity-wise** it is shared efficiently, **but**" | **Although capacity-wise** it is shared efficiently, | Thừa mạo từ và "but" |
