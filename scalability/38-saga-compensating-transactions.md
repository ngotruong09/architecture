# Compensating Transaction (SAGA Pattern)

- **Compensating transaction** (giao dịch bù trừ) **còn gọi là SAGA pattern**.
- **Không cần framework hay library đặc biệt** nào, nhưng **phải viết code đặc biệt** để làm compensating transaction.

---

## 1. Happy path: mọi thứ thành công

### Luồng đặt hàng

1. Hệ thống nhận request **đặt hàng**, và request đến **Order service**.
2. Order service **tạo một order tạm (temporary order)** trong Order DB.
3. Order service gửi request tới **Inventory service** để **giữ chỗ hàng (reserve inventory)**.
   - Inventory service **ghi reservation vào Inventory DB**.
   - Đây là **local transaction** của Inventory service, **hoàn toàn atomic**.
   - Control **quay về Order service**.
4. Order service gửi request tới **Shipment service** để **đặt giữ chỗ giao hàng (shipment reservation)**.
   - Shipment service **ghi vào Shipment DB**.
   - Control **quay về Order service**.
5. Order service **xác nhận (confirm) order** tạm đã tạo lúc đầu. Order **hoàn tất**.
6. Order service **trả response** về client.

```
   Order Service: create temp order ──► [Order DB] ✔ commit
        │
        ├──► Inventory Service: reserve inventory ──► [Inventory DB] ✔ commit
        │
        ├──► Shipment Service: create shipment    ──► [Shipment DB]  ✔ commit
        │
        └──► Order Service: confirm order         ──► [Order DB]     ✔ commit
                                                       ──► response SUCCESS
```

### Điểm khác biệt quan trọng so với 2PC

- **Từng phần** là một **local transaction atomic**.
- **Toàn bộ "book order" không được làm atomic trong một lần**, mà **làm từng phần**. Tuy vậy, **cuối cùng vẫn có hiệu ứng (effect) của atomic transaction**.
- **Không giữ lock tạm thời xuyên suốt** như 2PC:
  - Mỗi local transaction **có thể lấy lock**, nhưng **chỉ trong phạm vi local transaction đó**.
  - **Commit xong** là **record đã thực sự bị sửa** trong DB đó.

---

## 2. Khi có lỗi giữa chừng: Compensation (bù trừ)

### Tình huống

1. Nhận order request.
2. **Tạo order tạm** trong Order DB, và **đã commit**.
3. **Reserve inventory** thành công, và **đã commit** vào Inventory DB.
4. Tới **Shipment service** để tạo shipment, nhưng **vì lý do nào đó không tạo được**.
5. Shipment service **trả lỗi** về Order service.

### Vấn đề

- Transaction **đang dở dang** và **không thể tiếp tục**.
- Vì đây **không phải transaction atomic hoàn toàn**, ta **đã commit một số thay đổi** vào DB.
- 👉 Hệ thống đang ở **trạng thái "bẩn" (dirty state)**: **order chưa được tạo**, nhưng **một số DB đã bị thay đổi** liên quan tới order đó.
- 👉 Phải **hoàn tác (undo)** các thay đổi đó, và đó chính là **cách compensating transaction hoạt động**.

### Cách làm: viết "undo" cho từng bước

- **Từ điểm mà transaction không thể tiến tiếp**, ta **bắt đầu đảo ngược (reverse) tác động của các local transaction trước đó, theo chiều ngược lại**.
- **Mỗi bước tiến (forward)** phải có **một bước hoàn tác (undo/compensating) tương ứng**:

| Bước tiến (forward) | Bước bù trừ (compensating) |
|---|---|
| **Create order** | **Undo create order** |
| **Reserve inventory** | **Undo reserve inventory** |
| **Create shipment** | **Undo shipment** |

### Thực thi theo ví dụ

```
  FORWARD:   Create Order ✔ ──► Reserve Inventory ✔ ──► Create Shipment ✘ (FAIL)
                                                              │
  BACKWARD:  Undo Order ◄────── Undo Inventory ◄────── Undo Shipment
              (bước 3)            (bước 2)              (bước 1: không cần làm gì
                                                         vì shipment chưa được tạo)
```

1. **Create shipment thất bại**, nên chuyển ngay sang **undo shipment**. Ở đây **không cần làm gì**, vì shipment **chưa được tạo**.
2. Lùi về bước undo trước đó: **undo inventory**.
3. Xong thì **undo order**.
4. 👉 **Từng bước một**, hoàn tác **toàn bộ các thay đổi dở dang**.

> 💡 **Compensating transaction là việc "undo logic" (logical undo) các transaction đã commit một phần.**
>
> Phải viết **cả code tiến tới (forward)** lẫn **code lùi lại (backward/undo)**.

> 📝 Gọi là "**logical** undo" vì không phải rollback DB thật sự (dữ liệu đã commit), mà là **chạy một transaction mới để đảo ngược tác động về mặt nghiệp vụ**, ví dụ cộng trả lại số lượng hàng đã trừ.

### Linh hoạt về thứ tự undo

- Không nhất thiết phải undo **lần lượt từng bước**.
- Ví dụ có **3 bước undo**:
  - Có thể **chạy song song (parallel)**.
  - Có thể **tự chọn thứ tự undo**. Thứ tự **không nhất thiết giống thứ tự lúc tiến tới**.

---

## 3. Thách thức: lỗi trong quá trình undo hoặc tiến tới

### a. Quá trình undo cũng có thể thất bại

- Ví dụ: đang **undo ở Inventory service** thì **Inventory service sập**.
- Khi **Inventory service khôi phục**, nó phải:
  - **Nhận ra** rằng nó **đang undo dở dang**, hoặc **sắp undo** thay đổi inventory.
  - **Tiếp tục (resume) từ điểm đó** và **hoàn tất việc undo**.
- Tương tự cho **mọi service khác**.
- 👉 **Compensation có thể thất bại ở bất kỳ điểm nào**, và phải **khởi động lại (restart) được** quá trình compensation.

### b. Transaction chính (tiến tới) cũng có thể bị chặn

- Khi đang **tiến tới**, **một service có thể sập**, và transaction **bị chặn giữa chừng**.
- Lúc này **phải quyết định**:
  - **Tiếp tục tiến tới** (chờ service sống lại), **hoặc**
  - **Lùi lại** (compensate).

| Tình huống | Có lựa chọn không? |
|---|---|
| **Đang tiến tới** (forward) mà service sập | ✅ **Có lựa chọn**: **chờ service sống lại rồi tiếp tục**, **hoặc** **lùi lại (compensate)** |
| **Đang undo** (backward) mà service sập | ❌ **Không có lựa chọn**: **bắt buộc chờ service sống lại** rồi **tiếp tục undo** cho xong |

👉 Khi undo, **càng quan trọng** phải **chờ được service sập** và **resume công việc undo** khi nó sống lại.

### Ví dụ

- Đang đặt hàng: **đã tạo order tạm** trong Order DB, đang ở **Inventory service** thì **Inventory sập**.
- Order service phải quyết định: **chờ Inventory quay lại**, hay **rollback**?
- **Thông thường**: khi Inventory **sống lại**, Order service **tiếp tục với Inventory** và **đi tiếp transaction**.
- Tương tự, khi **đang undo** mà service sập, thì **phải chờ** nó sống lại để **undo hoàn toàn**.

### Hướng giải quyết (bài sau)

- Microservices là **service phân tán**, nên cần **các bước bổ sung** để transaction **available và reliable**.
- Bài sau: dùng **asynchronous processing** hoặc **event-driven mechanism** để transaction trong microservices **tin cậy hơn nhiều**.

---

## 4. Tính chất ACID của Compensating Transaction

| Tính chất | Đạt không? | Giải thích |
|---|---|---|
| **A**tomicity | ✅ **Có hiệu ứng atomic** (ở mức tổng thể) | Tự bản thân thì **không atomic**: gồm nhiều local transaction atomic, và dừng giữa chừng thì **trạng thái không nhất quán**. Nhưng nhờ cơ chế **tiến tới hoặc undo lùi lại**, **cuối cùng** thì **hoặc toàn bộ được commit thành công**, **hoặc toàn bộ được bù trừ (compensated)** |
| **C**onsistency | ⚠️ **Eventually consistent** | **Trong lúc xử lý**: có thể đã sửa Inventory DB và Order DB nhưng **chưa sửa Shipment DB**, nên **tạm thời không nhất quán**. **Khi xong**: **toàn hệ thống nhất quán** |
| **I**solation | ❌ **Không isolated** | Transaction **không atomic trong lúc chạy**, nên **thay đổi commit dở dang bị lộ ra**. Ví dụ **order 1** đã sửa Inventory DB và **đang xử lý** ở Order và Shipment, trong khi **order 2, order 3** cũng đang chạy **đồng thời** và **thấy được thay đổi dở dang của order 1**, nên **ảnh hưởng lẫn nhau** |
| **D**urability | ✅ **Có** | Những gì **đã ghi vào DB** đều **bền vững** |

> 💡 **Tổng kết ACID của SAGA:** **Atomic** (ở mức tổng thể) · **Eventually consistent** · **Không isolated** · **Durable**.

---

## 5. So sánh 2PC và SAGA

| Tiêu chí | **2PC** | **SAGA (Compensating)** |
|---|---|---|
| Lock | **Giữ lock xuyên suốt** qua mọi service | **Chỉ lock trong từng local transaction** |
| Commit | **Commit cùng lúc** ở pha 2 | **Commit từng bước** ngay lập tức |
| Khi lỗi | **Rollback** thật (chưa commit) | **Undo logic** (đã commit nên chạy transaction bù) |
| ACID | **Đầy đủ** | Atomic (hiệu ứng), **eventually consistent**, **không isolated**, durable |
| Scalability | ❌ Kém | ✅ **Tốt** |
| Code | Framework hoặc DB lo | **Phải tự viết** code forward + undo |

---

## 6. Tóm lại

> 💡 **Ý chính:**
> - **SAGA = chuỗi local transaction**, **mỗi cái commit ngay**, và **không giữ lock xuyên service**.
> - **Mỗi bước forward** phải có **một bước compensating (undo logic)** tương ứng. **Lỗi ở bước nào** thì **chạy các bước undo** cho những bước **đã commit**, theo chiều ngược lại (hoặc song song, hoặc theo thứ tự tùy chọn).
> - **Undo cũng có thể lỗi**, nên phải **resume hoặc restart** được. Khi **tiến tới** mà service sập thì có lựa chọn **chờ hoặc lùi**. Khi **đang undo** thì **bắt buộc chờ** để undo cho xong.
> - ACID: **Atomic (hiệu ứng tổng thể), Eventually consistent, Không isolated, Durable**.
> - Bài sau: dùng **async/event-driven** để SAGA **tin cậy hơn**.

---

### Ghi chú sửa lỗi transcript
- "**asset** properties" → "**ACID** properties".
- "this is the happy **part**" → "this is the happy **path**".
- "reversing the effects … **from their own words**" → "reversing the effects … **backwards**" (theo chiều ngược lại).
- "execute those **undue** steps" → "execute those **undo** steps".
- "resume our work **off** doing undo" → "resume our work **of** doing undo".
- "that's **called less** compensation" → "that's **called** compensation".
- "Whatever gets **returned** to our databases" → "Whatever gets **written** to our databases".
- "if the **end effective**" → "**in the end, effectively**".
