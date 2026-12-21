# Vấn đề hiệu năng (Performance Problem) trông như thế nào?

## Cách tiếp cận

Mục tiêu cuối cùng là **phần mềm không có vấn đề hiệu năng**. Muốn vậy, trước hết cần hiểu:

1. **Vấn đề hiệu năng trông như thế nào?**
2. **Nguyên nhân gây ra nó là gì?**

Sau đó mới đến bước **thiết kế hệ thống sao cho không có vấn đề hiệu năng**.

---

## Bản chất: Performance problem = Hàng đợi bị dồn ứ (Queue buildup)

> 🔑 **Một vấn đề hiệu năng là kết quả của việc có một hàng đợi request (queue of requests) bị dồn ứ ở đâu đó trong hệ thống.**

Khi ta gửi request vào hệ thống, các request có thể **bị xếp hàng chờ** ở nhiều chỗ:

| Nơi dồn ứ | Mô tả |
|-----------|-------|
| **Network socket** | Có quá nhiều request nên bị chặn lại, gây **tắc nghẽn ở network socket** |
| **Database** | Có quá nhiều request gửi tới DB mà **DB không xử lý kịp** |
| **OS run queue** | Cho biết **còn bao nhiêu CPU** và **hệ thống chạy được bao nhiêu thread** trên các CPU đó |
| **IO queue** | Hàng đợi các thao tác đọc/ghi (I/O) |

Nói chung, các hàng đợi này phản ánh **tài nguyên hệ thống (system resources)** trên mỗi máy và cho biết **tài nguyên đó có đang bị tắc nghẽn hay không**.

👉 Dù là network socket queue, IO queue hay OS run queue, **vấn đề hiệu năng luôn mang dạng một hàng đợi**.

### 🚗 Hình ảnh so sánh: Kẹt xe

Vấn đề hiệu năng **giống hệt một vụ kẹt xe**:
- Mỗi chiếc xe là **một request**.
- Các xe bị **chặn lại ở một điểm thắt cổ chai (bottleneck)**.
- Nguyên nhân có thể là bất cứ thứ gì, nhưng kết quả chung là **tất cả đều bị chặn và đứng yên, không làm được gì**.

---

## Vì sao hàng đợi bị dồn ứ? 3 nguyên nhân chính

Có nhiều lý do, nhưng đều xếp được vào **3 nhóm**:

### 1. Xử lý chậm, kém hiệu quả (Inefficient slow processing)

- Ví dụ: có một **thuật toán chạy chậm**.
- **Mọi request** đều phải đi qua đoạn code chậm đó, nên **tất cả request đều bị chậm theo**.

### 2. Truy cập tài nguyên tuần tự (Serial resource access)

- Có những đoạn code **bắt buộc chạy tuần tự**: **mỗi lúc chỉ một thread** được chạy.
- Ví dụ: **nạp hoặc rút tiền** từ một tài khoản ngân hàng.
  - Khi một thread đang nạp/rút tiền, **các thread khác phải chờ**.
  - **Mỗi lúc chỉ một thread** được truy cập tài khoản đó.
- Kiểu truy cập tuần tự này làm **hàng đợi dồn lại** và gây ra vấn đề hiệu năng.

### 3. Năng lực tài nguyên có hạn (Limited resource capacity)

- Giả sử thuật toán **cho phép xử lý song song tất cả request**.
- Nhưng **số CPU có hạn**, nên dù thuật toán song song được bao nhiêu thì vẫn **bị giới hạn bởi số CPU**.
- 🛣️ **Ví dụ con đường:**
  - Có rất nhiều xe cần qua đường nhưng đường **chỉ có 2 làn**, nên dễ dồn ứ.
  - Đường **6 làn** cho **nhiều xe đi qua cùng lúc hơn**.
- Ví dụ này mô tả đúng tình huống **phần cứng có năng lực hạn chế**.

---

## Mục tiêu

| Tình huống | Việc cần làm |
|-----------|-------------|
| **Hệ thống đang chạy** | **Tìm ra chỗ hàng đợi đang dồn ứ**, rồi sửa vấn đề hiệu năng ở đó |
| **Thiết kế/xây hệ thống mới** | **Xác định trước những chỗ có thể dồn ứ** và **tránh chúng ngay từ thiết kế**, để hệ thống **ít có khả năng gặp vấn đề hiệu năng** |

---

## Tóm tắt

```
Performance Problem = Queue buildup (hàng đợi request bị dồn ứ)
   │
   ├── Xảy ra ở đâu?
   │     ├── Network socket queue
   │     ├── Database
   │     ├── IO queue
   │     └── OS run queue (CPU / threads)
   │
   └── Vì sao?
         ├── 1. Inefficient slow processing  → code/thuật toán chậm
         ├── 2. Serial resource access       → chỉ 1 thread được truy cập mỗi lúc
         └── 3. Limited resource capacity    → phần cứng có hạn (đường 2 làn vs 6 làn)
```

> 💡 **Ý chính:** Mọi vấn đề hiệu năng đều là **một hàng đợi bị dồn ứ ở đâu đó**, giống như **kẹt xe**. Nguyên nhân thuộc 3 nhóm: **xử lý chậm**, **truy cập tuần tự**, và **tài nguyên có hạn**. Việc cần làm là **tìm ra hàng đợi đó để sửa** (với hệ thống đang chạy), hoặc **tránh nó ngay từ khi thiết kế** (với hệ thống mới).
