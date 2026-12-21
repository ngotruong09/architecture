# Coherence Delays (độ trễ do Coherence)

Đây là **chủ đề cuối cùng của phần Concurrency**.

## Nhắc lại

Có **2 yếu tố ảnh hưởng đến concurrency** (xem [19-universal-scalability-law.md](19-universal-scalability-law.md)):

| Yếu tố | Trạng thái |
|-------|-----------|
| **Queuing** | ✅ Đã học: nguyên nhân (bài 20) và cách tránh (bài 21 đến 26) |
| **Coherence** | ▶️ **Bài này** |

### Nội dung bài này

- **Coherence là gì**
- **Độ trễ do coherence** (coherence-related delays)
- **Visibility** và **Locking** gây ra coherence delay **như thế nào**

> ⚠️ **Không làm được nhiều** để loại bỏ coherence delay, nhưng **phải hiểu** điều gì gây ra coherence và nó **làm giảm hiệu năng ra sao**.

---

## Coherence gắn với Shared Data

> 🔑 Coherence **liên quan đến dữ liệu dùng chung (shared data)**. Khi hệ thống **multi-threaded** có **nhiều thread dùng chung dữ liệu**, đó là lúc **coherence xuất hiện**.

### Kiến trúc bộ nhớ

```
┌─────────────────────┐           ┌─────────────────────┐
│       CPU 1         │           │       CPU 2         │
│     Thread T1       │           │     Thread T2       │
│ ┌─────────────────┐ │           │ ┌─────────────────┐ │
│ │ Registers       │ │           │ │ Registers       │ │
│ │ L1 cache 0,5 ns │ │           │ │ L1 cache 0,5 ns │ │
│ │ L2 cache   7 ns │ │           │ │ L2 cache   7 ns │ │
│ │  [ data copy ]  │ │           │ │  [ data copy ]  │ │  ◀── BẢN SAO RIÊNG
│ └─────────────────┘ │           │ └─────────────────┘ │
└──────────┬──────────┘           └──────────┬──────────┘
           └───────────────┬─────────────────┘
                  ┌────────▼────────┐
                  │  MAIN MEMORY    │  100 ns
                  │  [ shared data ]│  ◀── BẢN GỐC
                  └─────────────────┘
```

- Dữ liệu nằm trong **main memory**, và có **2 thread** chạy trên **2 CPU khác nhau**.
- Khi làm việc với dữ liệu này, **mỗi thread nạp dữ liệu vào cache riêng của nó**.
- **Mỗi processor có cache riêng**: **L1, L2 cache** và **registers**.
- Đó là nơi CPU **đọc dữ liệu** và **thao tác trên dữ liệu**. **Mọi thứ CPU thao tác** đều **được lưu và xử lý ở đây**.

---

## Vấn đề: không có cơ chế đồng bộ, nên không đảm bảo Visibility

### Khi không dùng `synchronized` hay `volatile` (ví dụ Java)

- Nếu sửa hoặc đọc một object **không được bảo vệ (guarded)** bởi **`synchronized`** hay **`volatile`**:
  - Object đó sẽ **có bản sao trùng lặp ở cả hai CPU**.
  - **Thay đổi ở CPU này sẽ không được CPU kia nhìn thấy (not visible)**.

### Ví dụ: dùng shared data để ra tín hiệu (signal)

```java
// ❌ KHÔNG đảm bảo visibility
boolean stop = false;          // shared, không volatile, không synchronized

// Thread T1 (CPU 1)
while (!stop) {                // đọc "stop" từ CACHE của CPU 1
    doWork();                  // → có thể KHÔNG BAO GIỜ thấy stop = true
}

// Thread T2 (CPU 2)
stop = true;                   // chỉ ghi vào CACHE của CPU 2
                               // → KHÔNG đảm bảo khi nào T1 thấy được
```

- Đôi khi ta **dùng shared data để báo hiệu** cho thread khác làm việc gì đó.
- **T1** chạy **một vòng lặp** và **chỉ dừng** khi **một biến có giá trị nhất định**.
- **T2** có nhiệm vụ **set giá trị đó** để T1 **nhìn thấy và dừng lại**.
- Nhưng nếu code **không được bảo vệ** bởi `synchronized` hay `volatile`:
  - T2 (CPU 2) **sửa biến** thì thay đổi **chỉ nằm trong bộ nhớ riêng (cache) của CPU 2**.
  - T1 (CPU 1) **có thể không thấy ngay**.
  - **Không có gì đảm bảo khi nào** thay đổi này **hiển thị với T1**.
- 🔴 Có thể gây **hành vi sai nghiêm trọng** trong hệ thống concurrent.

---

## Giải pháp 1: `synchronized` (Locking + Visibility)

```java
// ✅ synchronized: đảm bảo LOCKING + VISIBILITY
private boolean stop = false;

synchronized void setStop()   { stop = true; }
synchronized boolean isStop() { return stop; }
```

- Đặt **mọi truy cập**, **cả đọc lẫn ghi**, vào **synchronized code**.
- Đảm bảo **mỗi lần đọc hoặc sửa**, giá trị được **đọc từ** hoặc **ghi vào main memory**, **không dùng cache**.

### Cơ chế Coherence

```
CPU 2 (T2) sửa biến trong synchronized block
       │
       ├──▶ Thay đổi được ĐẨY XUỐNG main memory (không chỉ nằm trong cache CPU 2)
       │
       └──▶ Cache của biến đó ở CPU 1 bị đánh dấu DIRTY (bẩn)
                    │
                    ▼
CPU 1 (T1) muốn đọc biến → cache đã dirty → BẮT BUỘC đọc lại từ MAIN MEMORY
```

> 🔑 **Coherence** là khi một **shared variable** được bảo vệ bởi `synchronized` **bị sửa**, thì **thay đổi ở một CPU** khiến **cache của biến đó ở CPU kia bị đánh dấu dirty**, và **CPU kia buộc phải đọc lại giá trị từ main memory**.

Ít nhất thì **Java đảm bảo** điều này: giá trị của biến/object **được đọc từ main memory**.

### 💰 Chi phí: Coherence Delay

| Truy cập | Latency |
|---------|--------:|
| **L1 cache** | **0,5 ns** |
| **L2 cache** | **7 ns** |
| **Main memory (RAM)** | **100 ns** |

- Đọc từ **main memory chậm hơn khoảng 14–15 lần** so với **L2 cache**.
- 👉 Đây là **coherence delay** gắn với shared data: ta **buộc phải đọc từ main memory** để có **giá trị nhất quán** của object/biến.

---

## Giải pháp 2: `volatile` (chỉ Visibility)

```java
// ✅ volatile: chỉ đảm bảo VISIBILITY (không có locking)
private volatile boolean stop = false;

void setStop()   { stop = true; }      // không cần synchronized
boolean isStop() { return stop; }
```

- Có thể **giảm bớt chi phí** của synchronized bằng cách **khai báo biến là `volatile`**, thay vì bảo vệ bằng synchronized.
- **Không còn phải trả**:
  - Chi phí **đồng bộ hóa (synchronization)**,
  - Chi phí **locking** gắn với synchronized code.
- **Vẫn phải trả** chi phí **visibility**:
  - Mỗi khi giá trị biến **bị sửa** ở **registers của bất kỳ processor nào**,
  - **thread khác buộc phải đọc** giá trị từ **main memory**.
- 👉 **Chi phí coherence không biến mất**, nhưng **chi phí đồng bộ hóa (synchronization overhead) thì mất**.

### So sánh `synchronized` và `volatile`

| | **`synchronized`** | **`volatile`** |
|-|-------------------|---------------|
| **Locking** (loại trừ lẫn nhau) | ✅ Có | ❌ Không |
| **Visibility** (thấy giá trị mới nhất) | ✅ Có | ✅ Có |
| **Chi phí locking/synchronization** | 🔴 Có | 🟢 **Không** |
| **Chi phí coherence (đọc từ main memory)** | 🔴 Có | 🔴 **Vẫn có** |
| Dùng khi | Cần **thao tác phức hợp nguyên tử** (đọc, sửa, ghi) | Chỉ cần **visibility**, vd: **cờ tín hiệu (flag)** |

> 🔑 **`synchronized` đảm bảo cả locking lẫn visibility. `volatile` chỉ đảm bảo visibility.**

- **Visibility vẫn có coherence delay.**
- Trong trường hợp này **ta thực sự muốn có coherence**, nhưng **coherence có giá của nó**, và **cần ý thức được điều đó**.

---

## Cách giảm Coherence Delay

> ⚠️ Khi dùng **`volatile`** hoặc **`synchronized`**, phải ý thức rằng: nếu **dùng shared data giữa nhiều thread**, và giá trị đó **được truy cập thường xuyên giữa các thread**, thì sẽ **gây coherence delay**.

| # | Cách giảm | Mô tả |
|---|----------|------|
| 1 | **Giảm việc chia sẻ dữ liệu** giữa các thread | Tìm cơ hội để **ít dùng shared data** hơn |
| 2 | **Giảm tần suất sửa và truy cập** shared variable | Càng ít sửa/đọc thì càng ít coherence delay |

- Chỗ nào **coherence là bắt buộc** thì **phải trả chi phí đó**.
- Chỗ nào **tiết kiệm được** thì **nên tiết kiệm**.

---

## Tóm tắt

```
Coherence Delays
│
├── Gắn với: SHARED DATA giữa nhiều thread chạy trên nhiều CPU
│     Mỗi CPU có cache riêng (L1/L2/registers) → mỗi CPU có BẢN SAO riêng
│
├── Không synchronized / volatile:
│     → Thay đổi ở CPU này KHÔNG đảm bảo hiển thị ở CPU kia
│     → vd: cờ "stop" → thread kia có thể không bao giờ dừng → SAI nghiêm trọng
│
├── synchronized = LOCKING + VISIBILITY
│     → Sửa ở CPU 2 → đẩy xuống main memory → cache CPU 1 bị DIRTY → đọc lại từ RAM
│     → Chi phí: lock + coherence (RAM 100 ns vs L2 7 ns, ~14–15× chậm hơn)
│
├── volatile = CHỈ VISIBILITY
│     → Bỏ được chi phí locking/synchronization
│     → VẪN còn chi phí coherence (đọc từ main memory)
│
└── Giảm coherence delay:
      ├── Giảm chia sẻ dữ liệu giữa các thread
      └── Giảm tần suất sửa/đọc shared variable
      (Bắt buộc thì chấp nhận; tiết kiệm được thì tiết kiệm)
```

> 💡 **Ý chính:** **Coherence** xuất hiện khi **nhiều thread trên nhiều CPU dùng chung dữ liệu**. Vì **mỗi CPU có cache riêng**, muốn các thread **thấy giá trị nhất quán** thì phải **buộc đọc/ghi qua main memory**, và cách này **chậm hơn khoảng 14–15 lần** so với cache. **`synchronized`** cho **cả locking lẫn visibility** (đắt nhất). **`volatile`** **chỉ cho visibility** (bỏ được chi phí lock, nhưng **vẫn còn chi phí coherence**). Không loại bỏ được hoàn toàn coherence delay, nhưng có thể **giảm bằng cách ít chia sẻ dữ liệu** và **ít sửa/đọc shared variable**.
