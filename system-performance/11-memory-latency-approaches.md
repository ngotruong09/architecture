# Các cách giảm Memory Latency

Bài trước ([10-memory-latency.md](10-memory-latency.md)) đã nêu các vấn đề hiệu năng do bộ nhớ. Bài này bàn **5 cách giải quyết**:

1. **Tránh Memory Bloat**: tránh phình to bộ nhớ
2. **Weak & Soft References**: tham chiếu yếu và tham chiếu mềm
3. **Nhiều process nhỏ tốt hơn một process lớn**
4. **Chọn đúng thuật toán Garbage Collection**
5. **Dùng tốt Buffer Memory của DB** (Normalization, Compute over Storage)

---

## 1. Tránh Memory Bloat (phình to bộ nhớ)

> 🔑 Process nên **chiếm càng ít bộ nhớ càng tốt**.

Có **2 khía cạnh**:

### a) Code base nhỏ gọn

- **Code base cũng được nạp vào bộ nhớ**, rồi được **thực thi trên processor**.
- **Ít lệnh (instruction) hơn** thì **dữ liệu chạy qua lại giữa RAM và processor ít hơn**.
- 👉 **Code base nhỏ là điều tốt.**

### b) Heap nhỏ gọn

Heap đang dùng **càng nhỏ càng tốt**, vì:
- **Garbage collector đỡ việc hơn**
- **Ít khả năng process bị hết bộ nhớ (out of memory)** hơn

### ⚠️ Thực tế

- Nhiều khi **hoàn toàn không kiểm soát được** kích thước code base và **số lượng object phải cấp phát**.
- Nhưng **chỗ nào kiểm soát được việc cấp phát object không cần thiết** thì **nhất định phải làm**.

---

## 2. Weak & Soft References (tham chiếu yếu và tham chiếu mềm)

### Khi nào hữu ích?

- Khi **cấp phát các object lớn** và **có nguy cơ process bị hết bộ nhớ**.
- Ví dụ: process **rất lớn** và có **cấp phát object lớn** trong quá trình chạy.

### Cơ chế (ví dụ trong Java)

Trong các ngôn ngữ như **Java** (có khái niệm này), ta có thể **khai báo một tham chiếu là weak/soft reference**.

```
Bình thường:      Strong ref ──▶ [Object lớn]   GC KHÔNG được xóa

Weak/Soft ref:    Weak ref ┄┄▶ [Object lớn]     Khi THIẾU bộ nhớ → GC ĐƯỢC PHÉP xóa
                                                → ref trở thành null
```

1. Khi **Java runtime** thấy process **sắp thiếu bộ nhớ**,
2. nó **cho phép GC hủy/dọn các object** đang được trỏ bởi **weak/soft reference**.

### Trách nhiệm của chương trình

- **Trước khi dùng** weak/soft reference, chương trình **phải kiểm tra object còn tồn tại không**:
  - Tham chiếu đang **trỏ đến null**, tức object **đã bị GC dọn**, thì phải nạp/tạo lại nếu cần.
  - Tham chiếu **vẫn trỏ đến object ban đầu**, thì dùng bình thường.

👉 Nhờ đó **bộ nhớ được quản lý tốt hơn**: **khi thiếu bộ nhớ**, Java runtime **thu hồi được** các object do weak/soft reference trỏ tới.

---

## 3. Nhiều process nhỏ tốt hơn một process lớn

### Ví dụ

- Máy có **RAM 50 GB**.
- Chạy **một JVM process** chiếm **40 GB RAM**.

❌ **Có 50 GB RAM không có nghĩa là nên để một JVM chiếm 40 GB.**

### Vì sao?

- **Heap 40 GB là quá lớn** để **thuật toán GC chạy hiệu quả**.
- Một JVM khổng lồ với heap cỡ đó khiến **GC chạy rất tệ**.

### Giải pháp

> 🔑 Thay vì **một process lớn**, hãy **chia công việc cho nhiều process nhỏ**.

```
❌ Một JVM lớn:                 ✅ Nhiều JVM nhỏ:
┌──────────────────────┐       ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
│   JVM — Heap 40 GB   │  ──▶  │ JVM    │ │ JVM    │ │ JVM    │ │ JVM    │
│   (GC chạy rất tệ)   │       │ 10 GB  │ │ 10 GB  │ │ 10 GB  │ │ 10 GB  │
└──────────────────────┘       └────────┘ └────────┘ └────────┘ └────────┘
                                     (GC mỗi JVM chạy hiệu quả)
```

### Thường gặp ở đâu?

- Vấn đề này **thường xảy ra khi chạy batch process**.
- Khi đó nên **chia việc của batch process ra nhiều node hoặc nhiều JVM**.
- 👉 Đây là cách **dễ quản lý hơn nhiều** để xử lý **lượng dữ liệu lớn**, thay vì **dồn toàn bộ dữ liệu vào một JVM**.

---

## 4. Chọn đúng thuật toán Garbage Collection

- Có **rất nhiều loại thuật toán GC**, và chúng **liên tục được nghiên cứu, cải tiến**.
- Nhưng ở góc độ kiến trúc, cần biết **2 nhóm GC chính**:

### Nhóm 1: GC cho Batch Process (ưu tiên hiệu quả tổng thể)

- **Hiệu quả hơn (more efficient)**.
- Nhưng **có những lần dừng (pause)** ở giữa:
  - **Toàn bộ process dừng lại**, **chỉ làm garbage collection**,
  - xong mới **tiếp tục công việc bình thường**.
- **Mục tiêu:** **tổng thời gian GC càng nhỏ càng tốt**.
- **Có pause cũng không sao**, vì là batch process nên **không ai quan tâm**.
- **Điều quan trọng nhất:** **dữ liệu được xử lý nhanh đến đâu** và **batch xong sớm đến đâu**.

### Nhóm 2: GC cho Live/Server Process (ưu tiên pause ngắn)

- GC **chạy liên tục song song** với process chính.
- ⚠️ **Không có GC nào hoàn toàn không pause**. Vẫn **có những lần dừng** khi process ngừng mọi việc.
- Nhưng với loại GC này, **pause ngắn hơn nhiều**, vì **phần lớn công việc GC được làm song song** với process chính.

**Vì sao server process cần loại này?**
- Server process **nhận request, trả response**, và chạy **thời gian thực (real-time)**.
- Nếu JVM đang nhận request mà **dừng vài giây**, thì với **rất nhiều request đến hệ thống đúng lúc đó**, đây là **khoảng thời gian rất dài**.
- 👉 Cần GC **chạy song song** với **pause time rất nhỏ**.

### So sánh

| Tiêu chí | **GC cho Batch Process** | **GC cho Live/Server Process** |
|---------|-------------------------|-------------------------------|
| Cách chạy | **Dừng hẳn** process để dọn rác | **Chạy song song** với process chính |
| Pause | **Có, có thể dài** | **Có, nhưng rất ngắn** |
| Ưu tiên | **Hiệu quả tổng thể (efficiency)**: tổng thời gian GC nhỏ nhất | **Tính sẵn sàng (liveness)**: phản hồi liên tục |
| Mục tiêu cuối | **Xử lý dữ liệu nhanh, batch xong sớm** | **Request không bị treo** |
| Phù hợp | **Batch / Reporting** | **Web server, API server, real-time** |

👉 Phải **chọn GC phù hợp**, và **phân biệt rõ** GC cho **live process** với GC cho **batch process**.

---

## 5. Dùng tốt Buffer Memory của Database

Có **2 việc cần làm**:

### a) Cấp phát đủ buffer memory

- Khi **cấu hình database**, phải đảm bảo nó có **đủ buffer memory**, **càng lớn càng tốt**.

### b) Dùng buffer memory hiệu quả (việc của kiến trúc sư)

Đây là điều **kiến trúc sư cần lo hơn**: **buffer memory đang được dùng như thế nào**. Có **2 kỹ thuật**:

#### (i) Normalization (chuẩn hóa dữ liệu)

- **Normalization** nghĩa là **tránh dữ liệu trùng lặp**. Ít nhất đây là **một trong các hệ quả** của normalization.
- Không trùng lặp thì **cần ít không gian hơn** để lưu cùng một lượng dữ liệu.
- Nghĩa là **chứa được nhiều dữ liệu hơn trong ít bộ nhớ hơn**, nên **database nhanh hơn**.

```
Không chuẩn hóa (trùng lặp):        Chuẩn hóa:
┌─────────────────────────┐          ┌──────────────┐   ┌──────────────┐
│ Order | Cust | Address  │          │ Order | Cust │   │ Cust|Address │
│ 1     | An   | HN ...   │   ──▶    │ 1     | An   │   │ An  | HN ... │
│ 2     | An   | HN ...   │          │ 2     | An   │   └──────────────┘
│ 3     | An   | HN ...   │          │ 3     | An   │
└─────────────────────────┘          └──────────────┘
   tốn nhiều buffer memory               tiết kiệm buffer memory
```

**⚖️ Khi nào thì Denormalize (phi chuẩn hóa)?**
- Đôi khi **denormalize** để **đọc nhanh hơn**: nếu phải làm **JOIN phức tạp** và muốn tránh, thì denormalize để tăng hiệu năng.
- Nhưng **nguyên tắc chung**: **chỗ nào không cần denormalize thì cứ normalize**.
- Normalize **không chỉ tiết kiệm disk**, mà khi **dữ liệu được nạp vào bộ nhớ** thì **cũng tiết kiệm memory**.
- 👉 **Luôn ưu tiên normalization hơn denormalization.**

#### (ii) Compute over Storage (tính toán thay vì lưu trữ)

- Nếu dữ liệu **tính được bằng business logic từ dữ liệu thô (raw data)** thì **không nên lưu** dữ liệu đó.
- ⚖️ **Đánh đổi:** tốn thêm **chi phí tính toán**.
- Nhưng nếu **database đang chịu áp lực**, đây là **cách tốt để giảm tải** cho DB, vì DB **không phải lưu dữ liệu đó nữa**.

**Vì sao?**
- **Lưu trên ổ cứng thì không thành vấn đề.**
- **Vấn đề** là khi dữ liệu được **nạp vào bộ nhớ**, phần dữ liệu **không cần thiết** (lẽ ra **tính ra được**) sẽ **chiếm buffer memory một cách lãng phí**.

```
Ví dụ: bảng Order có cột total_price = quantity × unit_price
  ❌ Lưu cả total_price  → tốn thêm buffer memory cho mỗi dòng
  ✅ Chỉ lưu quantity, unit_price → tính total_price trong business logic khi cần
```

> 🔑 **Làm được gì để giảm mức tiêu thụ buffer memory thì nhất định nên làm**, vì nó **tăng hiệu năng database**, và từ đó **tăng hiệu năng toàn hệ thống**.

---

## Bảng tổng hợp

| # | Giải pháp | Giải quyết vấn đề | Ý chính |
|---|----------|------------------|---------|
| 1 | **Tránh Memory Bloat** | Finite heap, Large heap | Code base nhỏ, heap nhỏ, tránh cấp phát object không cần thiết |
| 2 | **Weak & Soft References** | Finite heap (nguy cơ OOM) | GC được dọn object khi thiếu bộ nhớ; chương trình phải kiểm tra null trước khi dùng |
| 3 | **Nhiều process nhỏ** | Large heap | Thay một JVM 40 GB bằng nhiều JVM nhỏ, nhất là với batch |
| 4 | **Chọn đúng GC** | GC algorithm | Batch: ưu tiên efficiency (chấp nhận pause). Server: ưu tiên pause ngắn |
| 5 | **Buffer memory DB** | Finite buffer memory | Cấp đủ + **Normalization** + **Compute over Storage** |

---

## Tóm tắt

```
Giảm Memory Latency
│
├── 1. Tránh Memory Bloat
│     ├── Code base nhỏ → ít qua lại RAM ⇄ CPU
│     └── Heap nhỏ → GC đỡ việc, ít nguy cơ OOM
│
├── 2. Weak & Soft References (Java)
│     └── Thiếu bộ nhớ → GC được dọn → chương trình check null trước khi dùng
│
├── 3. Nhiều process nhỏ > một process lớn
│     └── JVM 40 GB → GC rất tệ → chia ra nhiều JVM/node (đặc biệt cho batch)
│
├── 4. Chọn đúng GC
│     ├── Batch  → GC hiệu quả, chấp nhận pause dài
│     └── Server → GC chạy song song, pause rất ngắn
│
└── 5. DB Buffer Memory
      ├── Cấp phát đủ lớn khi cấu hình DB
      ├── Normalization → không trùng lặp → tiết kiệm memory
      │     (denormalize chỉ khi cần tránh JOIN phức tạp)
      └── Compute over Storage → không lưu dữ liệu tính được → giảm buffer memory
```

> 💡 **Ý chính:** Giữ process **gọn nhẹ** (code và heap nhỏ), dùng **weak/soft reference** cho object lớn, **chia process lớn thành nhiều process nhỏ** (nhất là với batch), **chọn GC đúng loại** (batch thì ưu tiên hiệu quả, server thì ưu tiên pause ngắn), và **tối ưu buffer memory của DB** bằng cách **cấp đủ**, **normalize** và **tính toán thay vì lưu trữ**.
