# Deadlocks (Khóa chết)

## Vì sao Deadlock quan trọng?

- Deadlock **rất phổ biến** trong **mọi hệ thống concurrent**.
- Deadlock có thể:
  - **Bóp nghẹt (throttle)** hiệu năng hệ thống, hoặc
  - **Làm hệ thống đứng hoàn toàn (standstill)**.
- 👉 **Phải bảo vệ hệ thống** khỏi deadlock.

## 2 loại Deadlock

| # | Loại | Nguyên nhân |
|---|-----|-----------|
| 1 | **Lock Ordering Deadlock** | **Thứ tự lấy lock** khác nhau giữa các thread |
| 2 | **Load-Induced Deadlock** | **Tải request quá cao**, dẫn đến **cạn tài nguyên** (thread, connection) |

---

# 1. Lock Ordering Deadlock (deadlock do thứ tự lấy lock)

## Ví dụ: chuyển tiền giữa 2 tài khoản

- **2 tài khoản**: **X** và **Y**
- **2 thread**:
  - **T1**: chuyển tiền **X → Y**
  - **T2**: chuyển tiền **Y → X**
- Nếu T1 và T2 chạy **đồng thời** thì **có thể gây deadlock**.

### Diễn biến

```
Thời gian ───────────────────────────────────────────────▶

T1:  🔒 lock(X) ✅ ────────▶ lock(Y) ⏳ chờ T2 nhả Y...  ∞
                                │
                                ✖  DEADLOCK  ✖
                                │
T2:  🔒 lock(Y) ✅ ────────▶ lock(X) ⏳ chờ T1 nhả X...  ∞
```

```
         giữ               muốn
   T1 ──────────▶ [X] ◀────────── T2
    │                              │
    │ muốn                    giữ  │
    ▼                              ▼
   [Y] ◀──────────────────────────┘
        ↻ chờ vòng tròn = DEADLOCK
```

1. **T1 lock X**, và **cùng lúc**, **T2 lock Y**.
2. **T1 cố lock Y** nhưng **không được**, vì **Y đang bị T2 giữ**.
3. **T2 cố lock X** nhưng **không được**, vì **X đang bị T1 giữ**.
4. 👉 **Cả hai chờ nhau mãi mãi**: transaction **không hoàn thành** và **bị deadlock**.
5. Các thread **kẹt trong trạng thái deadlock** **cho đến khi** deadlock **được phát hiện và phá bỏ**.

### Ảnh hưởng đến hiệu năng

```
Server có 20 threads:
[T][T][T][T][T][T][T][T][T][T][T][T][T][T][T][T][T][T][💀][💀]
                                                       ▲ 2 thread deadlock
→ Thực tế chỉ còn 18 thread hoạt động

Càng nhiều deadlock → càng mất nhiều thread → hiệu năng GIẢM NGHIÊM TRỌNG
```

- Ví dụ server có **20 thread**, **2 thread bị deadlock**, thì thực tế **chỉ còn 18 thread**.
- Nếu có **thêm deadlock**, ta **tiếp tục mất thêm thread**, và **hiệu năng giảm nghiêm trọng**.

## Giải pháp: Global Order (thứ tự toàn cục)

> 🔑 Đặt ra **một quy ước (protocol) về thứ tự toàn cục**: **mọi thread phải lấy lock theo cùng một thứ tự**.

### Cách làm

Khi chuyển tiền giữa 2 tài khoản, **mỗi thread sắp xếp (sort) các tài khoản theo ID** rồi **lấy lock theo đúng thứ tự đó**:

| Thread | Muốn chuyển | Sau khi sort theo ID | Thứ tự lấy lock |
|-------|-----------|---------------------|----------------|
| **T1** | X → Y | **X, Y** | lock(**X**) → lock(**Y**) → chuyển tiền |
| **T2** | Y → X | **X, Y** | lock(**X**) → lock(**Y**) → chuyển tiền |

```
Thời gian ───────────────────────────────────────────────▶

T1:  🔒 lock(X) ✅ → 🔒 lock(Y) ✅ → chuyển tiền → 🔓 nhả X, Y
T2:  lock(X) ⏳ chờ T1 nhả X ................................ → 🔒 lock(X) ✅ → 🔒 lock(Y) ✅ → ...

→ KHÔNG còn deadlock: T2 không giữ Y trong lúc chờ X
```

- Nếu **T1 đã lock X** thì **T2 không lock được X**, nên **T2 chờ**.
- Lần này **T2 không đi lấy lock Y**, vì **theo thứ tự sort, nó phải lấy X trước**.
- 👉 **Không còn chờ vòng tròn**, nên **không còn deadlock**.

```java
// Ví dụ code
void transfer(Account from, Account to, int amount) {
    Account first  = from.getId() < to.getId() ? from : to;   // sort theo ID
    Account second = from.getId() < to.getId() ? to   : from;

    synchronized (first) {          // luôn lock ID nhỏ trước
        synchronized (second) {     // rồi mới lock ID lớn
            from.debit(amount);
            to.credit(amount);
        }
    }
}
```

> 🔑 **Có global order thì tránh được ordering-related deadlock.**

---

# 2. Load-Induced Deadlock (deadlock do tải cao)

## Ví dụ: Microservices gọi nhau qua Gateway

### Kiến trúc

```
                        ┌─────────────────────┐
Users ────────────────▶ │  Gateway Service    │
                        │  (proxy ở giữa)     │
                        └──┬───────────▲───┬──┘
                    ①proxy │      ③gọi │   │ ④proxy
                           ▼   (qua GW)│   ▼
                     ┌───────────┐     │ ┌───────────┐
                     │ Service 1 │─────┘ │ Service 2 │
                     └───────────┘       └───────────┘
```

- **2 microservice**: **Service 1** và **Service 2**.
- **Users** gọi **Gateway Service** để đến Service 1 và Service 2. **Gateway đóng vai trò proxy ở giữa**.
- Để phục vụ một API, **Service 1 cần gọi Service 2**.
- ⚠️ Lời gọi **Service 1 → Service 2** **cũng được định tuyến qua Gateway**.

### Luồng xử lý một API của Service 1

```
User → Gateway → Service 1 → Gateway → Service 2
                                            │
User ← Gateway ← Service 1 ← Gateway ←──────┘
```

1. User gọi Service 1, và lời gọi **đi qua Gateway trước**.
2. Gateway **proxy** lời gọi đến **Service 1**.
3. Service 1, để tính toán xong, **gọi Service 2 qua Gateway**.
4. Gateway **proxy** lời gọi đến **Service 2**.
5. Service 2 trả về Gateway, Gateway trả về Service 1, Service 1 trả về Gateway, và Gateway trả về User.

👉 **Tải thấp thì mọi thứ ổn.** **Tải tăng cao thì có thể deadlock.**

### Vì sao deadlock khi tải cao?

Giả sử **Gateway có thread pool = 10**, tức **chỉ phục vụ được 10 request cùng lúc**.

#### ✅ Tải thấp: 2 user

```
Gateway thread pool (10):
[U1][U2][S1→][S1→][ ][ ][ ][ ][ ][ ]
 ▲ 2 thread cho user  ▲ 2 thread cho lời gọi nội bộ từ Service 1
→ Dùng 4/10 thread → còn dư → KHÔNG deadlock ✅
```

- **2 request** của user dùng **2 thread**.
- Service 1 gọi lại Gateway thì cần **thêm 2 thread**, lấy từ **8 thread còn lại**.
- 👉 Tổng chỉ dùng **4/10 thread**, nên **không có vấn đề**.

#### ❌ Tải cao: 10 user đồng thời

```
Gateway thread pool (10):
[U1][U2][U3][U4][U5][U6][U7][U8][U9][U10]  ← HẾT thread
  │   │   │   │   │   │   │   │   │   │
  ▼   ▼   ▼   ▼   ▼   ▼   ▼   ▼   ▼   ▼     (mỗi thread chờ Service 1 trả về)
Service 1: [10 threads] ── mỗi thread gọi lại Gateway ──▶ ⏳ KHÔNG CÓ THREAD TRỐNG
                                                             │
         ◀────────────── chờ nhau vòng tròn ─────────────────┘
                        💀 DEADLOCK 💀
```

1. **10 user** đến **cùng lúc**, và **cả 10 request** được cấp **10 thread** của Gateway. **Hết thread.**
2. 10 thread này **gọi Service 1**, và Service 1 cũng **cấp 10 thread**.
3. 10 thread của Service 1 **cùng lúc gọi lại Gateway** (để đến Service 2).
4. Gateway **không còn thread trống** trong **worker thread pool**.
5. Các lời gọi từ Service 1 đến Gateway **bị chặn mãi**, vì Gateway **không bao giờ nhận được** các connection này.
6. 👉 **10 lời gọi này mãi mãi kẹt trong deadlock**:
   - Thread của Gateway **chờ Service 1 trả về**,
   - Service 1 **chờ Gateway cấp thread**,
   - và **chờ nhau vòng tròn**.

> ⚠️ **Đặc điểm:** loại deadlock này **chỉ lộ ra khi tải cao**, khi hệ thống **cạn tài nguyên**. Ở tải thấp **không thấy**, nên **rất khó phát hiện khi test thông thường**.

## Trường hợp tương tự: nhiều database

- Khi **kết nối đến nhiều database**, nếu **cạn connection** của các database đó **do tải cao**:
  - **Kết nối được tới một số database**,
  - nhưng **không kết nối được tới các database khác**, vì **connection pool đã hết**,
  - nên **không hoàn thành được transaction**.
- Các transaction **lơ lửng (limbo)**, **không bao giờ hoàn tất**, và **hệ thống bị deadlock**.

```
Transaction cần DB-A và DB-B:
Thread 1: 🔗 DB-A ✅ (giữ) → 🔗 DB-B ⏳ (pool hết)
Thread 2: 🔗 DB-B ✅ (giữ) → 🔗 DB-A ⏳ (pool hết)
...
→ Mỗi thread giữ 1 connection, chờ connection kia → DEADLOCK
```

## Giải pháp cho Load-Induced Deadlock

> 🔑 Phải **thiết kế sao cho deadlock không xảy ra khi tải cao**.

Với ví dụ Gateway, có **2 cách**:

| # | Giải pháp | Mô tả |
|---|----------|------|
| **1** | **Không đi qua Gateway cho lời gọi nội bộ** | Service 1 **gọi thẳng Service 2**, **không đi vòng qua Gateway** |
| **2** | **Dành riêng tài nguyên cho lời gọi nội bộ** | **Dự đoán workload** từ các internal service (ở đây là Service 1), và **dành riêng thêm thread hoặc connection** cho các lời gọi nội bộ này |

```
Giải pháp 1: gọi trực tiếp            Giải pháp 2: tách pool
Users → Gateway → Service 1           Gateway:
                     │                  ├── Pool cho User (10 threads)
                     ▼ (trực tiếp)      └── Pool RIÊNG cho internal call (N threads)
                  Service 2
```

---

## Bảng tổng hợp

| | **Lock Ordering Deadlock** | **Load-Induced Deadlock** |
|-|--------------------------|--------------------------|
| **Nguyên nhân** | Các thread **lấy lock theo thứ tự khác nhau** | **Tải cao**, **cạn tài nguyên** (thread pool, connection pool) |
| **Ví dụ** | T1: X→Y, T2: Y→X (chuyển tiền) | Service 1 gọi Service 2 **qua Gateway**, thread pool Gateway cạn. Hoặc nhiều DB, connection pool cạn |
| **Khi nào xuất hiện** | Khi có **truy cập đồng thời** | **Chỉ khi tải cao**. Tải thấp **không thấy** |
| **Giải pháp** | **Global order**: sort theo ID, mọi thread lấy lock **cùng thứ tự** | **Gọi nội bộ trực tiếp** (không qua Gateway), hoặc **dành riêng thread/connection** cho internal call |

---

## Tóm tắt

```
Deadlocks
│
├── Hậu quả: bóp nghẹt hiệu năng HOẶC làm hệ thống đứng hoàn toàn
│     vd: 20 threads, 2 deadlock → còn 18; càng nhiều deadlock càng mất thread
│
├── 1. LOCK ORDERING DEADLOCK
│     ├── T1: lock X → chờ Y  |  T2: lock Y → chờ X  → chờ vòng tròn
│     └── Giải pháp: GLOBAL ORDER (sort theo ID, mọi thread lock cùng thứ tự)
│
└── 2. LOAD-INDUCED DEADLOCK
      ├── Gateway (pool 10) ← 10 user chiếm hết → Service 1 gọi lại Gateway → hết thread
      ├── Nhiều DB: giữ connection DB-A, chờ connection DB-B (pool cạn)
      ├── CHỈ lộ ra khi TẢI CAO → khó phát hiện
      └── Giải pháp:
            ├── Internal call gọi TRỰC TIẾP, không qua Gateway
            └── Dành riêng thread/connection cho internal call
```

> 💡 **Ý chính:** Deadlock có thể **bóp nghẹt** hoặc **làm đứng hẳn** hệ thống, vì mỗi deadlock **"nuốt mất" vài thread**. Có **2 loại**. **Lock ordering deadlock** xảy ra khi các thread lấy lock theo thứ tự khác nhau, và được giải quyết bằng **global order** (sort theo ID, mọi thread lấy lock cùng thứ tự). **Load-induced deadlock** **chỉ lộ ra khi tải cao** do cạn thread hoặc connection (ví dụ service gọi nhau vòng qua Gateway), và được giải quyết bằng cách **gọi nội bộ trực tiếp** hoặc **dành riêng tài nguyên cho lời gọi nội bộ**. Trong hệ thống concurrent, **luôn phải ý thức** rằng deadlock có thể xảy ra.
