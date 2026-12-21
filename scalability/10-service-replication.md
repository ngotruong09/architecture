# Replication ở tầng Service

Đã hiểu replication ở tầng web thì **replication ở tầng service cũng dễ hiểu**, vì hai tầng **khá giống nhau, không khác biệt nhiều**.

---

## 1. Service layer: chọn Stateless Replication

- Ở đây cũng chọn **stateless replication**, vì **những lý do tương tự** như tầng web.
- **Không có nhiều động lực** để chọn **kiến trúc stateful** ở tầng service.
- **Dùng cache để bù latency**: dữ liệu nào **đọc thường xuyên** và **ít bị sửa đổi** thì lưu vào **shared cache**. Như vậy ta **khắc phục được latency** vốn có của kiến trúc stateless.

```
                 ┌─ Service #1 ─┐
   Web tier ──►  ┼─ Service #2 ─┼──► Database
                 └─ Service #3 ─┘
                        │
                        ▼
                 Shared Cache  ← dữ liệu đọc nhiều, ít sửa
```

---

## 2. Lưu ý quan trọng: replication làm phức tạp việc dùng tài nguyên chung

> Khi **nhân bản bất kỳ thành phần nào**, ta **thêm độ phức tạp** liên quan đến **tài nguyên dùng chung (shared resources)**.

### Ví dụ: ghi vào một file dùng chung

- **Trước đây** chỉ có **1 instance**. Một phần chức năng của nó là **ghi vào một file** nằm ở **vị trí dùng chung (shared location)**.
- Mỗi khi có **transaction**, instance **ghi vào file** như một phần của transaction đó.
- **Bây giờ** transaction có thể **xảy ra đồng thời trên tất cả các instance**, nên phải **thực hiện transaction theo cách khác**.

### Vì sao cách cũ không còn dùng được?

| | 1 instance, nhiều thread | Nhiều instance (replication) |
|---|---|---|
| **Cách đồng bộ** | Dùng **cơ chế lock của hệ điều hành hoặc ngôn ngữ lập trình** (mutex, `synchronized`…) để đồng bộ các thread khi ghi file | ❌ **Lock dựa trên tài nguyên OS không còn hoạt động**, vì các instance là **các process trên các máy khác nhau**, không chung bộ nhớ hay OS |

👉 **Cơ chế đồng bộ dựa trên thread (thread-based synchronization) sẽ ngừng hoạt động khi replicate.**

### Giải pháp: lấy lock trên một tài nguyên chung

**Kỹ thuật phổ biến** là dùng **lock table trong database**:

1. Tạo một **lock table** trong database.
2. Tạo **một row (dòng) tương ứng với file đó**.
3. Instance muốn ghi file thì **lấy lock trên row đó**.
4. **Ghi (modify) file.**
5. **Commit** transaction trên row. Commit sẽ **giải phóng lock**.
6. **Các instance khác** lúc đó mới **lấy được lock**.

```
  Service #1 ──┐                   ┌───────────────── Database ─────────────────┐
  Service #2 ──┼──► lock row ────► │ LOCK_TABLE                                  │
  Service #3 ──┘    (chỉ 1 thắng)  │  resource = 'shared_file.txt'  ← row lock  │
                                   └─────────────────────────────────────────────┘
        │ instance giữ lock
        ▼
   ghi vào shared file ──► COMMIT (nhả lock) ──► instance khác mới được lấy lock
```

> 🔗 **Liên hệ phần Performance:** đây chính là **pessimistic locking** trên row, ví dụ `SELECT ... FOR UPDATE`. Lock được giữ cho đến khi transaction **commit**.

> 📝 **Bổ sung, ngoài bài giảng:** ngoài lock table trong DB, thực tế còn dùng **distributed lock** như **Redis** (Redlock) hay **ZooKeeper/etcd**. Bản chất vẫn giống nhau: **lock phải nằm ở một tài nguyên mà mọi instance cùng truy cập được**.

---

## 3. Tóm lại

> 💡 **Ý chính:**
> - Tầng service **giống tầng web**: chọn **stateless replication** và dùng **shared cache** cho dữ liệu đọc nhiều, ít sửa, để bù latency.
> - **Replication phá vỡ cơ chế đồng bộ dựa trên thread** (lock của OS hoặc ngôn ngữ lập trình). Khi nhiều instance cùng truy cập tài nguyên chung, phải **lấy lock trên một tài nguyên chung**, thường là **row lock trong lock table của database**, rồi commit để nhả lock.
>
> ⚠️ Lock chung này chính là một **"coordinator"**. Nó **đi ngược nguyên tắc Independence** và có thể thành **bottleneck**, nên càng ít dùng càng tốt.

---

### Ghi chú sửa lỗi transcript
- "multiple **threats**" / "synchronized our **threats**" → "multiple **threads**" / "synchronized our **threads**".
