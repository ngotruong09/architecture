# Performance vs Scalability

Trước khi tìm hiểu scalability là gì và làm sao để hệ thống scale được, cần phân biệt rõ **performance** (hiệu năng) và **scalability** (khả năng mở rộng).

---

## 1. Performance (hiệu năng) là gì?

**Performance** được đo bằng hai đại lượng: **latency** (độ trễ) và **throughput** (thông lượng).

Một hệ thống có **performance tốt** khi:
- **Latency thấp**, tức là thời gian phản hồi request (request–response time) rất ngắn.
- **Throughput cao**, tức là tốc độ xử lý request (số request xử lý được trong một đơn vị thời gian) rất cao.

### Điểm quan trọng: performance luôn xét dưới một tải cố định

Trong toàn bộ phần Performance, ta **luôn nói về hiệu năng dưới một tải cho trước (given load)**:
- Với tải đó, latency là bao nhiêu và throughput là bao nhiêu?
- Làm sao **giảm tối đa latency**?
- Làm sao **tăng tối đa throughput**?

### Hai cách tăng throughput đã học

1. **Cải thiện concurrency** (xử lý đồng thời).
2. **Tăng capacity** (năng lực phần cứng).

### Giới hạn của phần Performance

- Concurrency trong phần Performance chủ yếu là **concurrency trên một máy (single machine concurrency)**, dựa trên **multi-threading** (đa luồng).
- Phần đó **chưa xét concurrency trên nhiều máy (multi-machine concurrency)**, gồm hai thứ:
  - **Multi-threading trên mỗi máy**, như trước.
  - **Multi-processing**: chạy **cùng một process** (vốn chạy trên một máy) **đồng thời trên nhiều máy**. Cách này gọi là **distributed processing** (xử lý phân tán).

---

## 2. Scalability (khả năng mở rộng) là gì?

### Scalability là một tập con của performance

- Khi bàn về scalability, **không bàn về latency nữa**. Ta **giả định latency đã được xử lý xong** ở phần Performance.
- Ta chỉ bàn về **các cách tăng throughput của hệ thống dưới tải thay đổi (variable load)**.

### Tải không còn cố định

| | Performance | Scalability |
|---|---|---|
| **Tải (load)** | Cố định (given load) | **Thay đổi**, tăng dần đến mức mong muốn |
| **Quan tâm** | Latency + throughput | **Chỉ throughput** (latency coi như đã xử lý) |
| **Phần cứng** | Không thêm máy | **Thêm phần cứng** (đặc biệt là thêm máy) |
| **Concurrency** | Trên một máy (multi-threading) | Trên nhiều máy (distributed processing) |

Ví dụ: ta muốn scale hệ thống để phục vụ **1 triệu** hoặc **10 triệu người dùng**. Ta **tăng tải dần** và quan sát:
- Hệ thống có **giữ được hiệu năng** không?
- Hay **hiệu năng bị suy giảm**?

Đó chính là scalability.

### Định nghĩa

> **Scalability là khả năng của hệ thống tăng throughput bằng cách thêm năng lực phần cứng (hardware capacity).**

Xuyên suốt phần này, câu hỏi trọng tâm là: **làm sao tăng throughput bằng cách thêm phần cứng?**

---

## 3. Điểm mới so với phần Performance

- Trong phần Performance, ta **không thêm phần cứng**.
- Ở mục Capacity, ta có nói đến việc **dùng phần cứng mạnh hơn (superior hardware)**. Đó là **vertical scaling** (mở rộng theo chiều dọc), sẽ nói kỹ sau.
- Còn **horizontal scaling** (mở rộng theo chiều ngang) cần **nhiều máy**. Phần Performance **chưa bàn đến** cách này.

### Scale được theo cả hai chiều

Một hệ thống scalable phải làm được cả hai việc:
- **Scale up**, tức là tăng phần cứng khi tải tăng.
- **Scale down**, tức là **bớt phần cứng khi tải giảm** để **tiết kiệm chi phí**.

> Đây là **một thuộc tính quan trọng của hệ thống scalable**: scale up khi cần và scale down khi cần.

> 📝 Ở đây giảng viên dùng "scale up / scale down" theo nghĩa **tăng hoặc giảm năng lực nói chung**. Trong thực tế, với scale theo chiều ngang, người ta thường gọi là **scale out / scale in**.

---

## 4. Tóm lại

> 💡 **Scalability chính là performance dưới tải thay đổi (performance under variable load).**
>
> Trọng tâm của phần này là **xử lý phân tán (distributed processing) thông qua horizontal scaling**.

Bài tiếp theo: **vertical scaling** và **horizontal scaling** là gì.

---

### Ghi chú sửa lỗi transcript
- "that's called **less** distributed processing" → "that's called **distributed processing**". Chữ "less" là lỗi nhận dạng giọng nói.
