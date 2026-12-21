# CPU Latency: Context Switching (chuyển ngữ cảnh)

Đây là mục **cuối cùng** trong phần **Serial request latency**.

## 2 nguyên nhân gây CPU latency

| # | Nguyên nhân | Đặc điểm |
|---|------------|---------|
| 1 | **Inefficient algorithms** (thuật toán kém hiệu quả) | **Developer xử lý được**, và nhiều khi **khá hiển nhiên** |
| 2 | **Context switching** (chuyển ngữ cảnh) | Nhiều khi **không hiển nhiên**. 👉 **Đây là trọng tâm của bài này** |

**Lộ trình bài học:**
1. Context switching **làm giảm hiệu năng như thế nào** *(bài này)*
2. **Cách giảm thiểu** context switching *(bài sau)*

---

## Context switching ảnh hưởng đến đâu?

- Context switching **ảnh hưởng đến toàn hệ thống**, nên **phải chú ý đến nó ở mọi thành phần**.
- Nó xảy ra ở môi trường **chạy nhiều process** hoặc **nhiều thread** trên một máy.
- **Ngày nay, hầu như máy nào chạy ứng dụng cũng vậy**, nên nó ảnh hưởng **gần như mọi thành phần** trong hệ thống.

> 📌 Bài học giải thích qua **process**, nhưng **áp dụng y hệt cho thread** (2 thread trong cùng một process). Tình huống **gần như giống nhau**, nên không bàn riêng.

---

## Context switching diễn ra như thế nào?

### Bối cảnh

- Máy có **1 CPU**.
- Chạy **2 process**: **Process 1 (P1)** và **Process 2 (P2)**.
- **P1 đang chiếm CPU**, nên **P2 phải chờ** P1 nhả CPU ra. **Hệ điều hành (OS) quản lý** tất cả việc này.

### Diễn biến

```
CPU timeline:
│◀──── P1 chạy ────▶│◀── Context Switch ──▶│◀──── P2 chạy ────▶
                    │   (THỜI GIAN MẤT)    │
                    ▲                      ▲
             P1 cần I/O              P2 bắt đầu chạy
        (disk / network call)

Trong khoảng Context Switch, OS làm:
  1. EVICT P1:   lấy P1 ra khỏi CPU → LƯU Process Control Block (PCB) của P1 vào Main Memory
  2. RESTORE P2: NẠP PCB của P2 từ Memory → đưa P2 lên CPU
```

1. **P1 đang chạy** thì **cần làm I/O**: **truy cập disk** hoặc **gọi network**.
2. **OS đẩy P1 ra khỏi CPU (evict)**.
3. OS **nhường CPU** cho **P2 đang chờ** để P2 bắt đầu chạy.
4. ⚠️ Từ lúc **P1 dừng** đến lúc **P2 bắt đầu** có **một khoảng trễ**.

### Vì sao có khoảng trễ đó?

Vì OS phải làm **2 việc**:

| Bước | Việc OS làm |
|-----|------------|
| **1. Evict P1** | Lấy P1 ra khỏi CPU, **lưu Process Control Block (PCB)** của P1 vào **main memory** |
| **2. Restore P2** | **Nạp PCB** của P2 **từ memory**, đưa P2 **lên CPU** để chạy |

👉 Khoảng thời gian giữa lúc **P1 kết thúc** và **P2 bắt đầu** là **thời gian bị mất**. Đây là **lãng phí**, nếu lẽ ra **có thể tránh được context switch đó**.

---

## Gốc rễ: vì sao context switch xảy ra?

> 🔑 Context switch xảy ra **vì P1 quyết định làm I/O**.

- Nếu I/O đó **tránh được** thì **đã không phải chịu chi phí** context switch.
- Nếu process **liên tục làm I/O** trong lúc chạy, thì **mỗi lần** nó lại:
  1. **Nhả CPU** một lúc,
  2. **chờ I/O xong**,
  3. rồi **quay lại trạng thái chạy**.
- 👉 Process có thể **lãng phí rất nhiều thời gian** theo cách này.

---

## Mức độ ảnh hưởng

```
Không bị context switch:   [████████████ 100 ms ████████████]  ✅ xong sau 100 ms

Bị evict 2–3 lần:          [████]─CS─[████]─CS─[████]─CS─[████]  ❌ có thể ~200 ms
                                 ▲         ▲         ▲
                           (mỗi lần: lưu PCB + nạp PCB + chờ I/O)
```

- Một process **lẽ ra xong trong 100 ms**,
- nếu bị **evict 2–3 lần**, thì có thể **cộng thêm khoảng 100 ms** vào thời gian chạy.
- 👉 **CPU context switching thực sự làm giảm hiệu năng** của process.

---

## Tóm tắt

```
CPU Latency
│
├── 1. Inefficient algorithms → developer xử lý, thường hiển nhiên
│
└── 2. Context switching (TRỌNG TÂM, không hiển nhiên)
      ├── Xảy ra khi: nhiều process/thread trên một máy (gần như mọi máy)
      ├── Kích hoạt bởi: process làm I/O (disk, network call)
      ├── OS phải:
      │     ├── Evict P1: lưu PCB vào memory
      │     └── Restore P2: nạp PCB từ memory lên CPU
      ├── → Khoảng trễ giữa P1 dừng và P2 chạy = THỜI GIAN LÃNG PHÍ
      └── Hậu quả: process 100 ms bị evict 2–3 lần → có thể thêm ~100 ms
```

> 💡 **Ý chính:** CPU latency có 2 nguyên nhân: **thuật toán kém** (developer tự xử lý được) và **context switching** (khó thấy hơn). Context switch xảy ra khi **process làm I/O** khiến **OS phải đẩy nó khỏi CPU**: **lưu PCB** của process cũ, **nạp PCB** của process mới. Khoảng thời gian đó là **lãng phí**. Process càng bị evict nhiều lần thì càng chậm. Bài tiếp theo sẽ bàn **cách giảm context switching**.
