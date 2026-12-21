# Các nguyên tắc của Performance: Efficiency, Concurrency, Capacity

## Nhắc lại

- Mọi vấn đề hiệu năng đều là **một hàng đợi request bị dồn ứ (queue buildup)**.
- Hàng đợi dồn ứ vì **3 nguyên nhân**:
  1. **Xử lý request kém hiệu quả** (inefficient request processing)
  2. **Mức đồng thời thấp** (low concurrency)
  3. **Năng lực phần cứng không đủ** (inadequate capacity)

## 3 nguyên tắc để đạt hiệu năng cao

Đảo ngược 3 nguyên nhân trên, ta có ngay **3 nguyên tắc**:

| Nguyên nhân gây chậm | ➜ | Nguyên tắc cần đạt |
|---------------------|---|-------------------|
| Xử lý kém hiệu quả | ➜ | **Efficiency** (hiệu quả cao) |
| Mức đồng thời thấp | ➜ | **Concurrency** (mức đồng thời cao) |
| Năng lực không đủ | ➜ | **Capacity** (năng lực đủ dùng) |

---

## Bối cảnh: 2 loại request

Trước khi đi vào từng nguyên tắc, cần phân biệt **2 kiểu xử lý request**:

### 1. Serial request processing (xử lý tuần tự / từng request một)

- Các request được xử lý **lần lượt, cái này xong mới đến cái kia**.
- Request 1 đi vào hệ thống và nhận response xong, **thì request 2 mới được vào**.
- **Tại mỗi thời điểm, hệ thống chỉ có một request**.
- Còn gọi là **single request processing**.

```
Req 1 ──▶ [System] ──▶ Resp 1
                          │
                          ▼
                Req 2 ──▶ [System] ──▶ Resp 2
```

### 2. Concurrent request processing (xử lý đồng thời)

- **Tại một thời điểm có thể có nhiều request** trong hệ thống.
- Các request có thể được xử lý **cùng lúc (simultaneously)** hoặc **tuần tự (serially)**.
- Thông thường ta **muốn chúng được xử lý cùng lúc**.
- Nhưng nếu dùng **locking** để **cố ý ép một phần xử lý chạy tuần tự**, thì một phần của luồng xử lý song song cũng trở thành tuần tự.
  - Bài học **vẫn coi đây là xử lý đồng thời**.
  - **Phần tuần tự (serial component)** sẽ được bàn ở bài sau.

```
Req 1 ──▶ ┐
Req 2 ──▶ ├─ [System] ──▶ Resp 1, 2, 3
Req 3 ──▶ ┘
```

### Gắn nguyên tắc với loại request

| Nguyên tắc | Được xét trong bối cảnh |
|-----------|------------------------|
| **Efficiency** | **Serial / single request processing** |
| **Concurrency** | **Concurrent request processing** |
| **Capacity** | Được bàn cuối cùng |

> Lý do **chỉ xét efficiency với serial request** (mà không xét với concurrent request) sẽ rõ ràng khi đi vào chi tiết bên dưới.

---

## Nguyên tắc 1: Efficiency (hiệu quả)

### Bối cảnh: một request duy nhất trong hệ thống

Một request được xử lý **nhanh hay chậm** phụ thuộc **chủ yếu vào đoạn code đang xử lý request đó**.

- Nó **cũng phụ thuộc một phần vào capacity**, tức loại phần cứng. Ví dụ, chọn **CPU tốt** thay vì CPU chậm thì hiệu năng sẽ khác.
- Nhưng nếu **giữ capacity cố định**, thì yếu tố **quyết định hoàn toàn** hiệu năng của request là **code xử lý nó hiệu quả đến mức nào**.

### Những yếu tố tạo nên efficiency

#### a) Efficient Resource Utilization (dùng tài nguyên hiệu quả)

Request chạy trên một máy, và máy đó có:
- **Tài nguyên I/O:** **Memory**, **Network**, **Disk**
- **Tài nguyên tính toán (Compute):** **CPU**

Các tài nguyên này phải được **dùng thật hiệu quả**. *(Sẽ được bàn chi tiết ở các bài sau.)*

#### b) Efficient Logic (logic hiệu quả)

- Chú ý đến **thuật toán (algorithms)** và **câu truy vấn DB (DB queries)**.
- Mục tiêu là viết sao cho chúng **làm ít việc nhất có thể**:
  - **dùng ít CPU nhất**
  - **làm ít I/O nhất**
- ⚠️ Viết logic hiệu quả **không nhất thiết là việc của kiến trúc sư (architect)**. Việc này **giao cho developer** được, nên **khóa học không bàn phần này**.

#### c) Efficient Data Storage (lưu trữ dữ liệu hiệu quả)

- **Cấu trúc dữ liệu (data structure):**
  - Ví dụ: nếu cần **tìm kiếm** thì nên dùng **Map** thay vì **List**.
- **DB Schema:**
  - Nếu cần **tìm kiếm** một bản ghi, phải đảm bảo bản ghi đó **có index (được đánh chỉ mục)**,
  - và **câu query lấy/tìm dữ liệu đó thực sự dùng index**.

#### d) Caching (bộ nhớ đệm)

- Đây là phần **cực kỳ quan trọng**, vì caching:
  - chỉ cần **sửa code rất ít**,
  - nhưng **cải thiện hiệu năng rất nhiều**.
- Caching sẽ được **bàn kỹ trong khóa học**.

### Kết quả

Làm tốt các yếu tố trên thì **response time (latency) của các request xử lý tuần tự, tức từng request một, sẽ giảm mạnh**. Kết quả này **phụ thuộc hoàn toàn vào efficiency**.

---

## Nguyên tắc 2: Concurrency (đồng thời)

### Concurrency là gì?

Concurrency là **xử lý/thực thi nhiều request cùng lúc** trong hệ thống. Muốn làm được điều đó cần:
- **Phần cứng hỗ trợ:** cho phép request được xử lý đồng thời.
- **Code và hệ điều hành (OS) hỗ trợ:** cho phép request chạy song song.

### Vì sao không cần lo về efficiency ở đây nữa?

- Ở nguyên tắc 1, ta đã đảm bảo **mỗi request khi chạy một mình đều hiệu quả**.
- Vì vậy, khi xét concurrency, **không cần lo về sự kém hiệu quả bên trong mỗi request** nữa, vì phần đó **đã được xử lý rồi**.
- 👉 Với concurrency, ta **chỉ quan tâm đến những yếu tố thuần túy liên quan đến concurrency**.

> Đây là lý do efficiency chỉ được xét trong bối cảnh serial request.

### Các yếu tố thuần túy của concurrency

**2 yếu tố**, sẽ được **bàn kỹ trong khóa học**:

1. **Queuing (xếp hàng)**
2. **Coherence (tính nhất quán)**

### Queuing ở đây là gì?

- Là việc xếp hàng sinh ra **vì có nhiều request cùng lúc trên một máy**.
- **Không phải** việc xếp hàng sinh ra khi request **gọi ra một dịch vụ bên ngoài (external call)** rồi bị chặn chờ kết quả.
- Ở đây, request **bị chặn bởi các request khác**: các request khác **đang chiếm tài nguyên hệ thống** mà request bị chặn cần dùng, nên tài nguyên đó **không còn trống**.

Khóa học sẽ bàn về **loại queuing này** và **cách giải quyết nó**.

---

## Nguyên tắc 3: Capacity (năng lực phần cứng)

### Vì sao không bàn kỹ?

- Vì nó **khá hiển nhiên**: nếu **nâng cấp phần cứng**, **dùng loại phần cứng tốt hơn** hoặc **tăng năng lực phần cứng**, và nếu **phần cứng đúng là thứ đang kìm hiệu năng**, thì **tăng capacity sẽ giúp ích**.
- Khi cần, khóa học sẽ **nhắc rằng vấn đề đó cải thiện được bằng cách tăng capacity**, nhưng đây **không phải trọng tâm**.

### Điều quan trọng nhất về capacity

> 🔑 **Nhận diện được vấn đề đang gặp là vấn đề CAPACITY**, chứ **không phải** vấn đề **concurrency** hay **efficiency**.

Khi gặp trường hợp như vậy, khóa học mới bàn đến capacity. Còn lại sẽ **tập trung vào concurrency và efficiency**.

---

## Trọng tâm của khóa học

| Nội dung | Mức độ |
|---------|--------|
| Cải thiện **efficiency** của **serial request** | ⭐ Trọng tâm chính |
| Cải thiện **concurrency** của **simultaneous request** | ⭐ Trọng tâm chính |
| **Capacity** | Chỉ nhắc khi cần, và chủ yếu là **cách nhận diện vấn đề capacity** |
| Viết **logic/thuật toán hiệu quả** | ❌ Không bàn (giao cho developer) |

---

## Tóm tắt

```
3 Nguyên tắc Performance
│
├── 1. EFFICIENCY  ── bối cảnh: Serial / Single request
│     ├── Efficient Resource Utilization (CPU, Memory, Network, Disk)
│     ├── Efficient Logic (algorithms, DB queries) → giao cho developer
│     ├── Efficient Data Storage (Map vs List, DB index)
│     └── Caching (sửa ít code, tăng hiệu năng nhiều)
│     ➜ Kết quả: giảm Latency / Response time
│
├── 2. CONCURRENCY ── bối cảnh: Concurrent requests
│     ├── Cần: hardware + code + OS hỗ trợ chạy song song
│     ├── Không cần lo efficiency nữa (đã xử lý ở nguyên tắc 1)
│     └── Chỉ quan tâm: Queuing + Coherence
│         (Queuing = bị chặn vì request KHÁC đang chiếm tài nguyên,
│          không phải vì external call)
│
└── 3. CAPACITY
      ├── Tăng/nâng cấp phần cứng → cải thiện nếu phần cứng là bottleneck
      ├── Không phải trọng tâm khóa học
      └── Quan trọng: nhận diện đúng đây là vấn đề capacity
```

> 💡 **Ý chính:** Có **3 nguyên tắc** cần nhớ suốt khóa học: **Efficiency** (làm từng request chạy nhanh), **Concurrency** (xử lý nhiều request cùng lúc mà không bị dồn ứ, tập trung vào **Queuing** và **Coherence**), và **Capacity** (đủ phần cứng). Khóa học **tập trung vào Efficiency và Concurrency**. Với Capacity, điều quan trọng là **nhận diện đúng khi nào vấn đề thực sự nằm ở phần cứng**.
