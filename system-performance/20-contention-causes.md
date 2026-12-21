# Các nguyên nhân gây Contention (tranh chấp tài nguyên)

## Nhắc lại

> 🔑 **Contention** (tranh chấp, dẫn đến **queuing**) và **Coherence** là **hai "sát thủ" lớn nhất của concurrency**.

Bài này đi sâu vào **các nguyên nhân gây ra contention**.

### Bối cảnh

- Ta **không còn giả định** chỉ có **một request** trong hệ thống.
- **Nhiều request** có thể đang **được xử lý đồng thời**, và **đã có sẵn** trong hệ thống khi một request mới đến.

---

## Hành trình của một request và các điểm contention

```
Request mới
    │
    ▼
┌─────────────────────────┐
│ 1. Listen Queue         │ ◀── contention ở cửa ngõ mạng
│    Accept Queue         │
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│ 2. Thread Pool          │ ◀── tranh nhau thread (thay cho CPU)
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│    Thực thi trên CPU    │ ◀── context switching (do I/O, lock)
│    ┌─────────────────┐  │
│    │ 5. LOCKS        │  │ ◀── nguồn contention LỚN NHẤT
│    └─────────────────┘  │
│    Disk I/O  (4)        │ ◀── tranh nhau disk
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│ 3. Connection Pool      │ ◀── tranh nhau connection đến backend
└───────────┬─────────────┘
            ▼ Network (4) ◀── tranh nhau băng thông mạng
        Backend (Service / DB)
```

---

## 1. Network Queue: Listen Queue và Accept Queue

Đây là **chỗ đầu tiên hàng đợi có thể dồn ứ**: ngay **cổng vào mạng** của server.

| Hàng đợi | Khi nào request bị kẹt |
|---------|----------------------|
| **Listen Queue** | Server đang lắng nghe request. Nếu **server quá tải** vì bất kỳ lý do gì (**backend chậm**, hoặc **chính server chậm**, **không gánh nổi tải**), thì request **bị xếp hàng ngay tại listen queue** |
| **Accept Queue** | Nếu **không đủ processor** thì có thêm một hàng đợi nữa. Request **đã qua listen queue** nhưng **chưa được nhận (accept) để xử lý** |

- Có thể coi đây là **các hàng đợi mạng (network queues)**.
- **Kích thước** các hàng đợi này **có giới hạn**:
  - **Vượt quá giới hạn** thì request **bị từ chối**: **không được nhận**, và client **thấy lỗi ngay lập tức**.
  - **Được nhận nhưng hàng đợi dài** thì request **chịu latency lớn hơn nhiều** so với request không phải chờ, vì **thời gian xếp hàng bị cộng thêm vào**.

> 🔑 **Hàng đợi là latency không mong muốn**, là **"sát thủ" của concurrency**.
> - **Tăng concurrency** thì **hàng đợi biến mất**.
> - **Concurrency không đủ** thì **hàng đợi dồn ứ**.

---

## 2. Thread Pool: contention cho CPU

- Request **qua được tầng mạng** thì giờ **cần được xử lý**, và muốn xử lý thì **cần CPU**.
- Trong các **server process ngày nay**, thiết kế là:
  - **Request phải được cấp một thread**,
  - và **chính thread đó chạy trên CPU**.
- 👉 Muốn có CPU thì **trước hết request phải được cấp thread**.
- Số thread trong một server process là **có hạn**, tùy theo **số processor trên máy**.
- Nếu **hệ thống quá tải** thì sẽ có **contention cho thread** từ một **thread pool có kích thước cố định**.

### Context switching khi đang chạy

- Request **đã có thread** và **đang chạy trên processor** thì vẫn có thể **tăng context switching do contention**.
- Nếu **giữ thread pool trong giới hạn hợp lý**, sẽ **không có contention** vì "quá nhiều request cùng chạy".
- Context switching **chỉ xuất hiện** khi process **phải chờ I/O** hoặc **chờ lock**.
- ⚠️ Thực tế cho thấy: khi có **nhiều contention**, process **phải chờ nhiều lock**, và điều đó **làm tăng cả chi phí context switching**.

---

## 3. Connection Pool: contention khi gọi backend

- Process đang chạy thì **cần gọi backend** (service hoặc database).
- **Không thể có vô hạn connection** đến bất kỳ backend nào, dù ở **phía web** hay **phía service**.
- Chỉ có **một số connection nhất định** trong **connection pool**.
- 👉 Các thread **phải tranh nhau connection** từ connection pool.

> ⚠️ **Khi nào thấy rõ?** Khi **backend chạy chậm hơn tốc độ các thread xử lý request**, thì sẽ thấy **contention ở connection pool**.

---

## 4. Tài nguyên cơ bản: CPU, Disk, Network

| Tài nguyên | Contention dưới dạng | Ghi chú |
|-----------|--------------------|--------|
| **CPU** | **Tranh nhau thread** | Đã bàn ở mục 2 |
| **Disk** | **Tranh nhau truy cập disk** | Số thread truy cập disk cùng lúc **tùy vào loại disk controller**. 👉 **Khi thiết kế, cứ giả định là truy cập disk tuần tự (serial)**, vì **nhiều hệ thống thực tế đúng là vậy**. Làm **nhiều I/O** thì disk thành nguồn contention, và điều này **luôn đúng với database** khi **lấy nhiều dữ liệu từ disk** |
| **Network** | **Tranh nhau băng thông mạng** | Khi **mạng bị nghẽn (choked)**. Đôi khi xảy ra trong **kiến trúc microservices**: **chính mạng nội bộ bị nghẽn** vì **quá nhiều lời gọi** giữa các service |

---

## 5. Locks: nguồn contention LỚN NHẤT

> 🔑 **Nguồn contention lớn nhất trong mọi workflow là việc lấy lock.**

- Lock chính là thứ **tạo ra serial portion** của code.
- **Lock là "người gác cổng" (gatekeeper)** của các đoạn code tuần tự.
- Trong **Java**, chúng còn được gọi là **synchronized code**.
- Nếu **nhiều thread cùng cố lấy một lock**, thì **lock đó thành nguồn contention**.

```
Thread A ──┐
Thread B ──┼──▶ [ 🔒 LOCK ] ──▶ Serial portion (chỉ 1 thread mỗi lúc)
Thread C ──┤         ▲
Thread D ──┘    CONTENTION
```

---

## Contention trong Database

- Có **rất nhiều chi tiết** có thể đi sâu về database, nhưng **ở góc độ system performance**, **chừng này là đủ**.
- **Tình huống trong database tương tự**: cũng gặp **các loại contention giống vậy**.
- ⚠️ Chỉ khác là **contention cho Disk và CPU trong database rất nặng**.

---

## Bảng tổng hợp

| # | Điểm contention | Tranh chấp cái gì | Khi nào xảy ra |
|---|----------------|------------------|---------------|
| 1 | **Listen / Accept Queue** | Chỗ trong hàng đợi mạng | Server quá tải, backend chậm, thiếu processor. **Vượt kích thước thì bị từ chối** |
| 2 | **Thread Pool** | Thread (để được chạy trên CPU) | Hệ thống quá tải, thread pool cố định |
| 3 | **Connection Pool** | Connection đến backend | Backend **chậm hơn** tốc độ xử lý của thread |
| 4a | **Disk** | Truy cập disk | Nhiều I/O, **nhất là database**. Nên giả định truy cập tuần tự |
| 4b | **Network** | Băng thông mạng | Mạng nghẽn, **microservices gọi nhau quá nhiều** |
| 5 | **Locks** ⭐ | Quyền vào serial portion | Nhiều thread cùng lấy một lock. **Lớn nhất** |
| – | **Database** | Tương tự, **Disk và CPU rất nặng** | |

---

## Tóm tắt

```
Nguyên nhân gây Contention
│
├── 1. Network queues (Listen / Accept)
│     ├── Server quá tải / backend chậm / thiếu processor
│     ├── Vượt kích thước → request bị TỪ CHỐI, client thấy lỗi
│     └── Hàng đợi dài → cộng thêm thời gian chờ vào latency
│
├── 2. Thread pool → request phải có thread mới được chạy trên CPU
│     └── Nhiều lock → tăng cả context switching
│
├── 3. Connection pool → backend chậm hơn tốc độ xử lý của thread
│
├── 4. Tài nguyên cơ bản
│     ├── CPU     → qua thread pool
│     ├── Disk    → giả định truy cập tuần tự; rất nặng ở DB
│     └── Network → nghẽn mạng nội bộ (microservices)
│
├── 5. LOCKS ⭐ → nguồn contention LỚN NHẤT, gatekeeper của serial portion
│
└── Database: tương tự, nhưng contention Disk + CPU rất nặng

Hàng đợi = latency không mong muốn = sát thủ của concurrency
```

> 💡 **Ý chính:** Trên hành trình của một request, contention có thể xảy ra ở **nhiều điểm**: **hàng đợi mạng** (listen/accept, và có thể bị từ chối khi đầy), **thread pool** (để được chạy trên CPU), **connection pool** (khi backend chậm), các **tài nguyên cơ bản** (disk, network), và **nguồn lớn nhất là lock**. Database cũng chịu các contention tương tự, nhưng **disk và CPU rất nặng**. **Hàng đợi ở đâu cũng là latency không mong muốn**: concurrency đủ thì hàng đợi biến mất, thiếu thì hàng đợi dồn ứ.
