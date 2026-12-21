# Đo lường Performance: 4 chỉ số quan trọng và Tail Latency

## Câu hỏi đặt ra

Có rất nhiều chỉ số (metrics) để đo hiệu năng. Nếu **chỉ được chọn 4 chỉ số quan trọng nhất** thì chọn gì?

> 🔑 **4 chỉ số quan trọng:** **Latency**, **Throughput**, **Errors**, **Resource Saturation**

---

## 1. Latency (Độ trễ)

- **Ảnh hưởng đến:** **trải nghiệm người dùng (user experience)**.
- Latency **cao** thì trải nghiệm người dùng **tệ**. Đơn giản vậy thôi.
- 🎯 **Mục tiêu:** latency **càng thấp càng tốt**.

---

## 2. Throughput (Thông lượng)

- **Ảnh hưởng đến:** **số lượng người dùng mà hệ thống phục vụ được**.
- Throughput **càng cao** thì **phục vụ được càng nhiều người dùng**.
- 🎯 **Mục tiêu:**
  - throughput **càng cao càng tốt**,
  - và **ít nhất phải cao hơn số người dùng lúc cao điểm (peak)** mà hệ thống cần phục vụ.

---

## 3. Errors (Lỗi)

- **Đo bằng:** **tỷ lệ phần trăm lỗi (% errors)**.
- **Cho biết:** giải pháp có **đúng về mặt chức năng (functionally correct)** hay không.
- 🎯 **Lý tưởng:** **không có lỗi** trong bài test hiệu năng.

### Lỗi nào chấp nhận được, lỗi nào không?

| Loại lỗi | Chấp nhận? | Giải thích |
|---------|:---------:|-----------|
| **Timeout** | ✅ Được | Hệ thống mất quá lâu để xử lý một số request, có thể vì bị đặt dưới **tải rất nặng** trong lúc test |
| **Functional error** (lỗi chức năng) | ❌ Không | Nếu có lỗi chức năng thì **mọi số liệu về latency và throughput đều vô nghĩa**, vì giải pháp này **không thể đưa lên production** |

👉 Vì vậy **luôn phải đo errors** trong mọi bài test hiệu năng.

---

## 4. Resource Saturation (Mức bão hòa tài nguyên)

- **Cho biết:** **năng lực (capacity) đã bị dùng hết đến mức nào**.
- **Dấu hiệu bão hòa**, ví dụ:
  - **CPU dùng 100%**
  - **Network bị nghẽn hoàn toàn (choked)**
  - → **capacity đã bị dùng hết**.
- Nếu **không đo** resource saturation thì sẽ **không bao giờ biết** phần cứng đang **bị dùng quá tải (over-utilized)** hay **dùng chưa hết (under-utilized)**.

### Quyết định rút ra từ chỉ số này

| Tình trạng phần cứng | Quyết định |
|---------------------|-----------|
| Bão hòa, dùng gần hết capacity | **Tăng capacity** (augment) |
| Dùng chưa hết, còn dư nhiều | **Giảm capacity** (take away) |

---

## Bảng tổng hợp 4 chỉ số

| Chỉ số | Đơn vị đo | Ảnh hưởng / Ý nghĩa | Mục tiêu |
|-------|----------|--------------------|---------|
| **Latency** | Thời gian | Trải nghiệm người dùng | Càng thấp càng tốt |
| **Throughput** | Tốc độ (req/s) | Số người dùng phục vụ được | Càng cao càng tốt, > số user lúc cao điểm |
| **Errors** | % lỗi | Tính đúng đắn về chức năng | 0% lỗi chức năng (chỉ chấp nhận timeout) |
| **Resource Saturation** | % sử dụng | Capacity đã dùng hết đến đâu | Biết để quyết định tăng hay giảm capacity |

---

## Tail Latency (Độ trễ phần đuôi)

### Vì sao Tail Latency quan trọng?

- Như đã bàn: **có đủ capacity và kiểm soát được latency** thì sẽ đạt **throughput mong muốn**.
- Vậy **latency là chìa khóa** của toàn bộ việc tối ưu hiệu năng.
- Nhưng latency **chỉ thực sự được kiểm soát** khi ta **chú ý đến tail latency**.

### Tail Latency là gì? Giải thích qua biểu đồ

Biểu đồ phân bố latency:
- **Trục Y:** **số lượng request** (1.000, 2.000, 3.000...)
- **Trục X:** **latency** (3.000 ms, 6.000 ms, 9.000 ms, 12.000 ms...)

```
Số request
  │
3000 ┤   ▄█▄
     │  ▄███▄
2000 ┤ ▄█████▄
     │ ███████▄
1000 ┤ ████████▄▄
     │ ██████████▄▄▄▂▂▁▁▁▁ ▁  ▁         ◀── "đuôi" (tail)
   0 └─┬────────┬──┬──────────┬──────────┬───▶ Latency (ms)
       0      3000 4000      9000      12000
                   ▲
                 p99
       ◀── 99% request ──▶│◀── 1% request (tail) ──▶
```

**Đọc biểu đồ:**
- Ví dụ: ở khoảng **1.500 – 2.000 ms**, có **hơn 3.000 request**.
- Ở mức **3.000 ms**, có **dưới 1.000 request**.
- 👉 **Phần lớn request có latency khá tốt**.
- 👉 Nhưng có **một tỷ lệ nhỏ request có latency rất cao**:
  - Có **một số rất ít request** có latency **trên 9.000 ms**, thậm chí **lên tới khoảng 12.000 ms**.
  - So với **latency trung bình** thì những con số này **rất tệ**.
  - Điểm tốt là **số request bị như vậy rất ít**.

### Phân vị 99 (99th percentile, p99)

- Tại vạch **p99** (~**4.000 ms**):
  - **99% request** có latency **dưới 4.000 ms**
  - **1% request còn lại** có latency **trên 4.000 ms**
- 👉 Nghĩa là **cứ 100 request thì có 1 request** phải chịu latency **trên 4.000 ms**, và mức này có thể **từ 4.000 ms đến tận 12.000 ms**.

### Khi nào cần quan tâm?

- Nếu với sản phẩm của bạn, việc **cứ 100 người dùng thì có 1 người** phải chịu mức latency đó là **không chấp nhận được**, thì **phải chú ý đến tail latency**.
- Khi đó, đặt yêu cầu dạng: **"p99 latency phải dưới 3.000 ms"** (nếu điều đó quan trọng với bạn).
- 👉 Phải có cách **đo latency mà nhóm vài phần trăm người dùng cuối cùng gặp phải**, vì điều này **đôi khi rất quan trọng với business**.

### 🔥 Tail Latency là dấu hiệu cảnh báo hiệu năng sắp xấu đi

**Lý do quan trọng thứ hai:**

- Nếu thấy **tail latency đáng kể**, thì khi **tăng workload**, tail latency sẽ **càng tệ hơn**.
- Nghĩa là **ngày càng nhiều request dịch sang bên phải** biểu đồ, tức có latency kém.

**Vì sao vậy?**
- Tail latency **thực chất sinh ra do queuing (xếp hàng) của request**.
- Một số request có latency kém **không phải vì bản thân chúng có vấn đề**.
- Mà vì **các request khác đã chiếm tài nguyên**, nên những request này **không giành được tài nguyên để chạy**, và bị **trễ bất thường**.

👉 Do đó:
- Tail latency là **dấu hiệu cho thấy nếu tăng workload thì tình hình sẽ tệ hơn**.
- Nếu **dự kiến workload sẽ cao hơn hiện tại** thì **cần xử lý ngay**.
- Tail latency là **chỉ báo rất tốt** về việc **tăng workload sẽ ảnh hưởng thế nào** đến sản phẩm/giải pháp.

### Cách đo Tail Latency

| Phân vị | Khi nào đo |
|--------|-----------|
| **p99** (99th percentile) | **Luôn đo** |
| **p99.9** (99.9th percentile) | Đo thêm nếu **business đòi hỏi cao hơn** |

> ⚠️ Vì latency là chỉ số quan trọng, **không chỉ dựa vào latency trung bình (average latency)** mà **phải đo cả tail latency**.

---

## Tóm tắt

```
Đo lường Performance
│
├── 4 chỉ số quan trọng
│     ├── Latency            → trải nghiệm người dùng   → càng thấp càng tốt
│     ├── Throughput         → số user phục vụ được     → càng cao càng tốt (> peak)
│     ├── Errors (%)         → đúng chức năng?          → chỉ chấp nhận timeout, không có lỗi chức năng
│     └── Resource Saturation→ capacity dùng đến đâu?   → quyết định tăng/giảm capacity
│
└── Tail Latency
      ├── = latency của nhóm vài % request chậm nhất (phần "đuôi" phân bố)
      ├── Đo bằng p99, p99.9 (KHÔNG chỉ dùng average)
      ├── Quan trọng với business (cứ 100 user có 1 user chậm)
      └── Cảnh báo sớm: sinh ra do queuing → tăng workload sẽ càng tệ
```

> 💡 **Ý chính:** 4 chỉ số cần đo là **Latency**, **Throughput**, **Errors** và **Resource Saturation**. Riêng latency thì **không được chỉ nhìn số trung bình** mà **phải đo tail latency (p99, p99.9)**. Tail latency vừa ảnh hưởng đến một nhóm người dùng, vừa là **dấu hiệu sớm của queuing**: nó báo rằng hiệu năng sẽ **xấu đi nhanh khi workload tăng**.
