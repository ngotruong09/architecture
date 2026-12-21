# Mục tiêu của Performance: Latency và Throughput

## 2 mục tiêu khi tối ưu hiệu năng

Mọi bài toán tối ưu hiệu năng hệ thống đều có **2 mục tiêu**:

1. **Giảm tối đa độ trễ request/response** (Minimize request-response **Latency**)
2. **Tăng tối đa thông lượng** (Maximize **Throughput**)

---

## 1. Latency (Độ trễ)

### Định nghĩa

- Latency được **đo bằng đơn vị thời gian** (ms, s...).
- Nó đo **một request/response mất bao nhiêu thời gian trong hệ thống**.

### Latency gồm những gì?

Khi đi qua hệ thống, một request mất thời gian ở **nhiều điểm khác nhau**, theo 2 cách:
- **Được xử lý** ở các điểm đó: đây là **Processing time**.
- **Chờ được xử lý** ở các điểm đó: đây là **Wait time**.

> 🔑 **Latency = Wait time + Processing time**

👉 Muốn **giảm latency** thì phải giảm **cả processing time lẫn wait time**.

---

## 2. Throughput (Thông lượng)

### Định nghĩa

- Throughput đo **hệ thống xử lý được bao nhiêu request trong một khoảng thời gian**.
- Nó là một **tốc độ (rate)**, nên được đo bằng **tốc độ xử lý request** (ví dụ: request/giây).

### Throughput phụ thuộc vào gì?

Throughput phụ thuộc vào **2 yếu tố**:

| Yếu tố | Ảnh hưởng |
|--------|----------|
| **Latency** | Throughput phụ thuộc gián tiếp, thậm chí có thể nói là **trực tiếp**, vào latency. **Giảm latency thì throughput tăng** |
| **Capacity** (năng lực phần cứng) | Muốn tăng throughput thì còn phải **tăng capacity** |

> 🔑 **Latency + Capacity ➜ quyết định Throughput**

Mục tiêu luôn là **tối đa hóa throughput**.

---

## Áp dụng cho từng loại thành phần

### Thành phần kiểu Request/Response

- Đây là các thành phần **nhận request và trả response**, ví dụ:
  - **Web application**
  - **Business service**
  - **Database**
- 👉 Với nhóm này, ta quan tâm **cả Latency lẫn Throughput**.

### Thành phần Batch Processing (xử lý theo lô)

- Đây là các thành phần **không theo mô hình request/response**.
- Ví dụ: **tạo báo cáo**, tức là đọc dữ liệu từ DB, xử lý, tạo báo cáo, rồi **ghi lại vào DB hoặc ra file**.
- Ở đây **không có khái niệm request/response**, nên **không nói đến request-response latency**.
- Có thể nói đến **tổng thời gian xử lý batch (total batch processing time)**.
- 👉 Với nhóm này, ta thường **chỉ quan tâm đến Throughput**.

| Loại thành phần | Latency | Throughput |
|----------------|:-------:|:----------:|
| Request/Response (Web app, Service, DB) | ✅ | ✅ |
| Batch processing (Reporting) | ❌ | ✅ |

---

## Vậy cần học gì?

- Throughput phụ thuộc vào **Latency** và **Capacity**.
- **Tăng capacity (capacity augmentation)** thì **không cần học**: khi cần thì cứ làm.
- 👉 Điều **kiến trúc sư hoặc developer cần học** là **cách giảm latency của hệ thống**.

### Logic

```
Giảm Latency
   │
   ├──▶ Đạt mục tiêu 1: Minimize Latency ✅
   │
   └──▶ (+ đủ Capacity) ──▶ Đạt mục tiêu 2: Maximize Throughput ✅
```

Nếu **giảm được latency**:
- **Mục tiêu 1 đạt được** ngay.
- **Mục tiêu 2 cũng đạt được**, **với điều kiện có đủ capacity và triển khai được nó**.

### Trọng tâm học

> 🎯 Tập trung vào **cách giảm Latency**. Việc này **tự động tăng Throughput**, **với giả định luôn có đủ capacity cần thiết**.

---

## Tóm tắt

```
Performance Objectives
│
├── 1. Minimize LATENCY (đơn vị: thời gian)
│     ├── = thời gian request/response ở trong hệ thống
│     └── = Wait time + Processing time
│
└── 2. Maximize THROUGHPUT (đơn vị: tốc độ, vd req/s)
      ├── = số request xử lý được trong một khoảng thời gian
      └── phụ thuộc: Latency + Capacity

Áp dụng:
  ├── Request/Response (Web, Service, DB) → quan tâm Latency + Throughput
  └── Batch processing                    → chỉ quan tâm Throughput

Trọng tâm học: GIẢM LATENCY → tự động tăng Throughput (nếu đủ Capacity)
```

> 💡 **Ý chính:** Hai mục tiêu của tối ưu hiệu năng là **giảm Latency** (= thời gian chờ + thời gian xử lý) và **tăng Throughput** (= số request xử lý được trên một đơn vị thời gian, phụ thuộc vào Latency và Capacity). Vì tăng capacity thì không cần học, **trọng tâm là học cách giảm Latency**. Giảm được latency thì throughput sẽ tự tăng, miễn là có đủ capacity.
