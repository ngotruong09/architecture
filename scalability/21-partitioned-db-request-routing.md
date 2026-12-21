# Định tuyến request (Request Routing) trên database phân vùng ngang

---

## 1. Vấn đề

- Database có **bảng order đã phân vùng ngang** trên nhiều node.
- Có nhiều loại request: **get**, **update**, **delete**, **insert**.
- **Ví dụ**: client, chẳng hạn **Order service**, muốn **lấy order có ID = 256**.

❓ **Làm sao client biết dữ liệu nằm trên node nào?**

👉 Có **3 cách**. **Mỗi database chọn một trong các cách** này để cung cấp quyền truy cập dữ liệu.

---

## 2. Cách 1: Client Library (thư viện phía client, cluster-aware)

### Cách hoạt động

- Database cung cấp **một thư viện client (client library)**.
- Thư viện này **biết về cluster (cluster-aware)**:
  - Biết **cluster có bao nhiêu node**.
  - Khi query, nó **áp dụng thuật toán hash** để **xác định dữ liệu nằm trên node nào**.
- Nhờ vậy client **tự tìm được đúng node** và **gọi thẳng tới node đó**.

### Ví dụ database

- **Couchbase**
- **Memcached**

```
  ┌───────────────────────────┐
  │ Order Service             │
  │  ┌─────────────────────┐  │   hash(256) → Node 3
  │  │ Client Library      │──┼──────────────────────────► [ Node 3 ]
  │  │ (cluster-aware)     │  │
  │  └─────────────────────┘  │       [ Node 1 ] [ Node 2 ] [ Node 3 ] ...
  └───────────────────────────┘
```

---

## 3. Cách 2: Router (thành phần định tuyến riêng)

### Cách hoạt động

- Database cung cấp **một thành phần router**, **chạy như một server application riêng**.
- **Mọi client gửi request tới router.**
- Router **xác định node** có thể phục vụ request:
  - Phân vùng theo **hash hay range đều được**.
  - Router **biết về cluster (cluster-aware)** và **biết sơ đồ phân vùng (partitioning scheme)**.
- Router **chuyển request tới đúng partition**.

### Ví dụ database

- **MongoDB**. Router của MongoDB tên là **`mongos`**.

```
  Order Service ──► [ ROUTER ] ──(biết partition scheme)──► [ Node 3 ]
                   (cluster-aware)
                                     [ Node 1 ] [ Node 2 ] [ Node 3 ] ...
```

---

## 4. Cách 3: Gọi bất kỳ node nào (Any Node / Peer-to-peer)

### Cách hoạt động

- **Client liên lạc với bất kỳ node nào** trong cluster.
- **Node đó chịu trách nhiệm chuyển tiếp (forward) request** tới **node thực sự chứa dữ liệu**.

### Ví dụ database

- **DynamoDB**
- **Cassandra**

```
  Order Service ──► [ Node 1 ] (node bất kỳ, gọi là coordinator)
                        │ forward
                        ▼
                    [ Node 3 ]  ← node chứa id = 256
```

---

## 5. So sánh 3 cách

| Cách | Ai xác định node? | Số hop | Ví dụ |
|---|---|---|---|
| **1. Client library** | **Thư viện phía client** (cluster-aware, tự hash) | **1 hop**: gọi thẳng node đúng | Couchbase, Memcached |
| **2. Router** | **Router riêng** (biết cluster và partition scheme) | **2 hop**: client → router → node | MongoDB (`mongos`) |
| **3. Any node** | **Node nhận request** forward tới node đúng | 1–2 hop: client → node bất kỳ → node đúng | DynamoDB, Cassandra |

> 📝 **Bổ sung, ngoài bài giảng:**
> - **Client library** nhanh nhất, vì client tự biết node (như bài trước: với hash partitioning, client tự tính được node). Đổi lại, client phải **cập nhật thông tin cluster** khi node thay đổi.
> - **Router** giúp client **đơn giản**, nhưng thêm một hop và router có thể trở thành bottleneck, nên thường chạy nhiều router.
> - **Any node** (kiến trúc peer-to-peer, không có master) giúp **availability cao**, vì node nào cũng nhận request được.

> 💡 **Ý chính:** Trên database phân vùng ngang, request được định tuyến tới đúng node theo **một trong 3 cách**:
> 1. **Client library cluster-aware** tự hash ra node (Couchbase, Memcached).
> 2. **Router** riêng biết partition scheme rồi chuyển tiếp (MongoDB).
> 3. **Gọi node bất kỳ**, node đó forward tới node chứa dữ liệu (DynamoDB, Cassandra).

---

### Ghi chú sửa lỗi transcript
- "**couch database**" → "**Couchbase**".
- "**mem cash**" → "**Memcached**".
- "on which node **are** data resides" → "on which node **our** data resides".
- "Cassandra **DB**" → "**Cassandra**".
