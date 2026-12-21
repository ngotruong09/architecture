# Memory Latency: các vấn đề hiệu năng do bộ nhớ gây ra

Bài này bàn về các **vấn đề hiệu năng có nguyên nhân từ bộ nhớ (memory)**. Có **4 vấn đề chính**:

1. **Finite heap memory**: bộ nhớ heap có giới hạn
2. **Large heap memory**: bộ nhớ heap quá lớn
3. **GC algorithm**: chọn thuật toán dọn rác (Garbage Collection) chưa phù hợp
4. **Finite buffer memory trên Database**: bộ nhớ đệm của DB có giới hạn

---

## 1. Finite Heap Memory (Bộ nhớ heap có giới hạn)

### Vấn đề cơ bản

- Dù process **có dùng heap để cấp phát object hay không**, thì **mọi process** chạy trên máy **chỉ dùng được một lượng bộ nhớ có hạn**, vì **bộ nhớ của máy chỉ có chừng đó**.
- Process nào **vượt quá giới hạn** đó thì **chắc chắn sẽ lỗi và bị crash**.

### Vấn đề tinh vi hơn với runtime dùng Garbage Collector

Xảy ra ở các process chạy **Garbage Collector (GC)**, ví dụ:
- **Java** process
- **.NET** process

**Diễn biến:**

```
Process sắp hết bộ nhớ (gần out of memory)
        │
        ▼
GC chạy RẤT RÁO RIẾT (aggressively) để cố dọn bộ nhớ
        │
        ▼
CPU bị GC chiếm → hiệu năng xử lý request GIẢM MẠNH
        │
        ▼
Nếu kéo dài → người dùng chịu hiệu năng RẤT TỆ suốt khoảng thời gian đó
```

⚠️ Đây là **trạng thái rất tệ**, vì nếu nó **kéo dài đáng kể** thì **trong suốt khoảng thời gian đó**, người dùng sẽ gặp **hiệu năng rất kém**.

---

## 2. Large Heap Memory (Bộ nhớ heap quá lớn)

### Trường hợp 1: Heap lớn hơn bộ nhớ vật lý

- Process chiếm **heap lớn** có thể nghĩa là nó đang chiếm **nhiều bộ nhớ hơn mức máy có**, tức **heap > bộ nhớ vật lý (physical memory/RAM)**.
- Khi đó **hệ điều hành phải dùng ổ cứng (hard disk)** để chứa phần heap dư ra.
- Việc này dẫn đến **swapping**: dữ liệu bị **đổi qua lại** giữa **bộ nhớ vật lý** và **ổ cứng**.
- 🔴 Hiệu năng của process **giảm nghiêm trọng**.

```
┌──────────────── Heap (rất lớn) ────────────────┐
│   phần nằm trong RAM      │  phần tràn ra Disk  │
└───────────────────────────┴─────────────────────┘
              ▲     swapping (đổi qua lại)    ▼
              └───────────── CHẬM ────────────┘
```

### Trường hợp 2: RAM đủ lớn, nhưng runtime dùng GC

- Kể cả khi **bộ nhớ vật lý rất lớn**, **đủ chứa** heap, thì **vẫn có vấn đề** với các **runtime dùng garbage collection**.
- Heap **càng lớn** thì **GC càng phải làm nhiều việc**:
  - GC phải **quét qua (sweep) một vùng heap rất lớn** để dọn các object **không còn được dùng**.
  - Việc này **làm thuật toán GC chạy chậm lại**,
  - và **kéo theo hiệu năng của cả hệ thống giảm**.

👉 **Heap quá lớn** là thứ **luôn cần để mắt tới**.

---

## 3. GC Algorithm (Thuật toán Garbage Collection)

- Các **runtime dùng GC** có **nhiều loại thuật toán GC** khác nhau.
- **Mỗi thuật toán chuyên cho một tình huống cụ thể**.
- 👉 Cần **xác định đúng tình huống** của mình và **chọn thuật toán GC phù hợp**.
- ⚠️ Nếu **không làm vậy**, các process **xử lý lượng dữ liệu lớn** sẽ **bị giảm hiệu năng**.

---

## 4. Finite Buffer Memory trên Database (Bộ nhớ đệm của DB có giới hạn)

### Cách Database xử lý đọc/ghi

> 🔑 **Mọi thao tác đọc/ghi trên database đều diễn ra trong bộ nhớ của database.**

Ví dụ, **ghi (write)** một bản ghi:

```
1. Đọc bản ghi:  Hard Disk ──────▶ DB Buffer Memory
2. Sửa bản ghi:  thay đổi ngay TRONG bộ nhớ
3. Ghi lại:      DB Buffer Memory ──────▶ Hard Disk
```

### Vì sao buffer memory cực kỳ quan trọng?

- **Mức sử dụng bộ nhớ đệm (buffer memory)** của DB là **cực kỳ quan trọng**.
- Vì nó **quyết định DB làm được bao nhiêu thao tác mỗi giây**.
- 👉 Tức là nó **quyết định throughput của database**.

### Nguyên nhân thiếu buffer memory

| Nguyên nhân | Mô tả |
|------------|-------|
| **Cấp phát bộ nhớ kém** | **Lượng bộ nhớ cấp cho DB ngay từ đầu** không đủ |
| **Schema không hiệu quả** | Thiết kế **schema kém** khiến tốn buffer memory |
| *...và các lý do khác* | |

🔴 Dù vì lý do gì, thiếu buffer memory sẽ **ảnh hưởng nghiêm trọng đến hiệu năng của toàn hệ thống**.

👉 **Phải đặc biệt chú ý đến buffer memory của database.**

---

## Bảng tổng hợp

| # | Vấn đề | Nguyên nhân / Biểu hiện | Hậu quả |
|---|-------|------------------------|---------|
| 1 | **Finite heap memory** | Process dùng vượt giới hạn bộ nhớ. Với GC runtime: sắp hết bộ nhớ thì GC chạy ráo riết | **Crash**, hoặc hiệu năng rất tệ kéo dài |
| 2 | **Large heap memory** | (a) Heap > RAM, nên **swapping** với disk. (b) Heap lớn thì **GC phải quét nhiều hơn** | Hiệu năng **giảm nghiêm trọng** |
| 3 | **GC algorithm** | Chọn thuật toán GC **không phù hợp** với tình huống | Process xử lý **dữ liệu lớn** bị chậm |
| 4 | **DB buffer memory** | Cấp phát thiếu, **schema kém**... | **Giảm throughput DB**, kéo theo **cả hệ thống** bị chậm |

---

## Tóm tắt

```
Memory-related Performance Issues
│
├── 1. Finite heap memory
│     ├── Vượt giới hạn → crash
│     └── (GC runtime: Java, .NET) sắp hết bộ nhớ → GC chạy ráo riết → chậm kéo dài
│
├── 2. Large heap memory
│     ├── Heap > RAM → swapping RAM ⇄ Disk → rất chậm
│     └── RAM đủ nhưng heap lớn → GC quét nhiều → chậm
│
├── 3. GC algorithm
│     └── Mỗi thuật toán hợp một tình huống → chọn sai → chậm với dữ liệu lớn
│
└── 4. DB buffer memory
      ├── Mọi đọc/ghi DB đều diễn ra trong bộ nhớ (Disk → Memory → sửa → Disk)
      ├── Quyết định số thao tác/giây = throughput DB
      └── Thiếu (cấp phát kém, schema kém) → cả hệ thống chậm
```

> 💡 **Ý chính:** Bộ nhớ gây vấn đề hiệu năng theo 4 cách: **heap có giới hạn** (crash, hoặc GC chạy ráo riết khi sắp hết bộ nhớ), **heap quá lớn** (swapping với disk, hoặc GC phải quét nhiều), **chọn sai thuật toán GC**, và **thiếu buffer memory trên DB** (giảm throughput của DB và của cả hệ thống). Bài tiếp theo sẽ bàn **các cách giải quyết** những vấn đề này.
