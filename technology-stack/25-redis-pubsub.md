# Bài 25: Redis Pub/Sub: messaging nhanh, không lưu trữ

> Ta đã biết **Redis** là lựa chọn **xuất sắc** cho **in-memory data store** ([bài 21](21-redis-cache.md)). Redis còn một chức năng nữa: **Pub/Sub**. Đây chính là **"trường hợp đặc biệt"** dùng Redis làm messaging queue đã nhắc ở [bài 18](18-services-platform-products-roadmap.md). Bài này xem **kiến trúc Redis Pub/Sub**, **use case leaderboard**, và **so sánh với RabbitMQ và Kafka**.

---

## 1. Redis Pub/Sub dùng cho bài toán nào?

- Redis Pub/Sub là **một messaging queue xuất sắc** cho **một số loại bài toán nhất định**: **messaging nhanh**, **không cần lưu trữ (persistence)**.

> 🎯 Nếu cần messaging queue **chỉ để chuyển message tới subscriber**, **không cần persistence** → **phải cân nhắc Redis**.

- **Vì sao** dùng Redis và **dùng chính xác ở đâu** sẽ **rõ hơn** khi hiểu **kiến trúc** của Redis Pub/Sub.

---

## 2. Các khái niệm

| Khái niệm | Trong Redis |
|---|---|
| **Publisher** | Bên gửi message |
| **Subscriber** | Bên nhận message |
| **Topic** | Trong Redis **gọi là channel** |

---

## 3. Kiến trúc Redis Pub/Sub

```
                               REDIS CLUSTER
            ┌──────────────────────────┬──────────────────────────┐
            │         NODE 1           │         NODE 2           │
            │       channel 1          │       channel 1          │
            │                          │                          │
            │                          │ ◄══ ① PUBLISH ══ Publisher
            │ ◄═══ ③ relay message ════│     "channel 1 message"
            │                          │                          │
            └───┬──────────────┬───────┴───┬──────────────┬───────┘
         ② push │       ② push │    ② push │       ② push │
                ▼              ▼           ▼              ▼
          Subscriber 1   Subscriber 2  Subscriber 3  Subscriber 4
          (long-lived TCP connection)       ✗ Subscriber 5 KHÔNG kết nối
                                               lúc publish → MẤT message
```

### Kết nối TCP sống lâu (long-lived)

- Ví dụ có **một channel**: **channel 1**, nằm trên **Redis cluster** gồm **hai node**: **node 1** và **node 2**.
- **Node 1** có **hai subscriber** kết nối. **Node 2** có **hai subscriber khác**: **subscriber 3** và **subscriber 4**.
- Chúng kết nối qua **TCP connection sống lâu (long-lived)**:

| Loại kết nối | Khi nào ngắt? |
|---|---|
| **HTTP** | Request xong thì **sau một lúc** bị ngắt (persistent connection), hoặc **ngắt ngay** (các trường hợp khác) |
| **TCP long-lived** (Redis) | **Chỉ ngắt** khi **client** hoặc **server** **chủ động đóng** |

- Redis cho phép các TCP connection này, và chúng là kết nối **sống lâu** giữa **subscriber với Redis**, cũng như giữa **publisher với Redis**.

### Luồng gửi message

1. Khi publisher cần **gửi message** cho subscriber, nó **publish message vào channel**. Ví dụ một **message của channel 1**, publisher **publish vào node 2**.
2. Message **lập tức được giao** cho các subscriber **đang kết nối** với Redis **lúc đó**.
3. **Không chỉ subscriber của node 2** nhận message, mà **subscriber của channel 1 trên các node khác** cũng nhận:
   - **node 2 chuyển tiếp (relay)** cùng message đó sang **node 1**,
   - **node 1** cũng **giao message** cho **subscriber của channel 1** trên node đó.

### KHÔNG có đảm bảo giao: subscriber vắng mặt thì mất message

| Tình huống | Kết quả |
|---|---|
| Subscriber **đang kết nối** lúc publish | **Nhận** được message |
| Subscriber **không kết nối** lúc publish | **Không nhận**. Kết nối lại sau thì **đã lỡ mất** message |
| Subscriber **sập** đúng lúc đó | **Không nhận**. **Dù Redis biết** không giao được, Redis **không thử giao lại** → **message mất** |

- → Message được giao **giống như một lời gọi đồng bộ**: publisher **publish**, nếu lúc đó subscriber **đang kết nối** thì **nhận được**.
- **Chừng nào subscriber còn kết nối** với Redis Pub/Sub, message **sẽ được giao**.

---

## 4. Dùng cho message SỐNG NGẮN, không cần lưu trữ

- Kiểu messaging này dùng cho **message sống ngắn (short-lived)**: chỉ **có ý nghĩa trong thời gian rất ngắn**, và **không cần persistence**.
- **Không giao được thì bỏ qua**, **chuyển sang loạt message tiếp theo**.

### Use case: LEADERBOARD trong game

```
   10.000 người chơi ──► server tính điểm liên tục
                              │ leaderboard (TOP 10) đổi MỖI GIÂY
                              ▼
                       PUBLISH "leaderboard mới" ──► Redis Pub/Sub ──► PUSH tới mọi người chơi
                                                                        (đang kết nối)

   Lỡ 1 bản cập nhật? ──► KHÔNG SAO: bản tiếp theo đến ngay và MỚI HƠN
   Giao lại bản CŨ?   ──► VÔ NGHĨA: cái cần là TRẠNG THÁI MỚI NHẤT
```

- Kiểu này **rất phổ biến** với **leaderboard**.
- Ví dụ một game **liên tục hiển thị top 10 người dẫn đầu**. Giả sử **10.000 người đang chơi**, có **những người dẫn đầu** với **điểm cao nhất**, và ta **hiển thị họ trên màn hình của mỗi người chơi**.
- Leaderboard **thay đổi liên tục**: **mỗi giây**, hay **mỗi đơn vị thời gian nhỏ nhất** trên server, thứ hạng lại **thay đổi**.
- Thay đổi này phải **truyền real-time** tới **mọi người đang chơi**. Họ phải thấy leaderboard **rất sống động**: **vừa đổi là thấy ngay**.

| Đặc điểm của leaderboard | Hệ quả |
|---|---|
| **Không giao được** một message / bản cập nhật tới **một node** nào đó | **Không sao**, nhất là khi **kết nối kém** hay **node đó sập** |
| Hệ thống messaging | **Chuyển sang message tiếp theo**, thứ **có ý nghĩa hơn** message vừa bị mất |
| Trọng tâm | **Luôn là giao message HIỆN TẠI** cho các subscriber **nhận được vào lúc đó** |
| Giao lại message cũ | **Vô nghĩa**, vì cái cần là **trạng thái mới** |

> → Trong những trường hợp như vậy, **Redis là giải pháp xuất sắc**: **bắn message đi rồi quên (fire and forget)**.

---

## 5. Đánh đổi: KHÔNG đảm bảo giao ↔ HÀNG TRIỆU thao tác/giây

| Mất gì | Được gì |
|---|---|
| **Không có đảm bảo giao** (no delivery guarantee) | Redis làm được **hàng triệu thao tác mỗi giây** |

> 🎯 Cân nhắc Redis Pub/Sub **ở bất cứ đâu cần chức năng kiểu fire and forget**, **giống lời gọi đồng bộ**, nơi **không quá chú trọng đảm bảo giao**.

---

## 6. So sánh với RabbitMQ (transient mode)

```
   RABBITMQ TRANSIENT                              REDIS PUB/SUB
   ──────────────────                              ─────────────
   • Không ghi đĩa                                 • Không ghi đĩa
   • NHƯNG vẫn có overhead:                        • Fire and forget
     - delivery phải được ACK                      • Subscriber vắng = mất message
       (vẫn là giao TIN CẬY)                       • Không ack, không xóa
     - subscriber vắng → message GIỮ LẠI,
       vào lại sẽ được GIAO BẢN CŨ  ✗ (vô ích cho leaderboard)
     - giao xong phải XÓA message
```

- Chạy RabbitMQ ở **transient mode** thì **không có persistence**: message **vào memory** của RabbitMQ rồi **được giao** cho subscriber.
- **Nhưng vẫn có một số overhead**:

| Overhead của RabbitMQ transient | Vì sao vô ích với leaderboard |
|---|---|
| **Việc giao phải được ack**, vì đây là **giao tin cậy (reliable delivery)**. Chỉ là message **không ghi đĩa**: RabbitMQ sập thì **không đọc gì từ đĩa** để giao, vì đang ở transient mode | Không cần độ tin cậy này |
| Message **đang nằm trong memory** của RabbitMQ được **cố hết sức giao đi**. Subscriber **vắng mặt** lúc đó, **tham gia lại sau**, RabbitMQ **sẽ thử giao lại** message đó | Leaderboard **không muốn nhận message cũ** → chức năng này **vô dụng** mà **lại tốn overhead** |
| **Mỗi khi giao xong**, message **phải bị xóa**, vì RabbitMQ **hoạt động như vậy** | Thêm overhead không cần thiết |

> → Từ góc độ kiến trúc: với **leaderboard** và **mọi use case giống leaderboard**, **phải cân nhắc Redis Pub/Sub**.

---

## 7. So sánh với Kafka

| Vấn đề của Kafka | Giải thích |
|---|---|
| **Không có push** | **Không thể so sánh**, vì Kafka **không có chức năng push**: client **phải poll**. Điều này **không ổn** ở đây vì sẽ **làm quá tải server**: nếu **cả triệu client poll một server**, **không thể chịu nổi**, server **sẽ sập** |
| **Ghi mọi message vào log** | Mọi message đến Kafka đều **được ghi vào log file** → **có overhead**. Overhead này **hợp lý** cho **streaming**, nơi **cần các đảm bảo đó**. Nhưng **ở đâu không cần đảm bảo**, overhead này **vô nghĩa** |

> 🎯 Trong **mọi trường hợp như vậy**, **Redis Pub/Sub là lựa chọn xuất sắc**.

---

## 8. Bảng so sánh tổng hợp

| | **Redis Pub/Sub** | **RabbitMQ (transient)** | **Kafka** |
|---|---|---|---|
| **Persistence** | Không | Không ghi đĩa | **Ghi log** |
| **Đảm bảo giao** | **Không** (fire and forget) | **Có** (ack, giao lại khi subscriber quay lại) | **Có** |
| **Subscriber vắng mặt** | **Mất message** | Message được **giữ và giao lại** | Message **vẫn còn trong log** |
| **Push / Pull** | **Push** | Push | **Chỉ pull** |
| **Overhead** | **Rất thấp**, hàng triệu thao tác/giây | Ack, xóa message | Ghi log |
| **Hợp với** | **Leaderboard**, cập nhật real-time **chỉ cần bản mới nhất** | Service integration | Streaming |

---

> **📝 Bổ sung, ngoài bài giảng**
>
> **Pub/Sub trong Redis Cluster:**
> - Với **`PUBLISH`** thông thường, message được **broadcast tới MỌI node** qua cluster bus (đúng như "node 2 relay sang node 1" trong bài). Cluster càng lớn thì **càng tốn băng thông nội bộ**, nên Pub/Sub thường **không scale tuyến tính** theo số node.
> - **Redis 7.0** thêm **Sharded Pub/Sub** (`SPUBLISH` / `SSUBSCRIBE`): mỗi channel được gán vào **một shard** theo hash slot, message **chỉ đi trong shard đó**, nên scale tốt hơn nhiều.
>
> **Subscriber chậm cũng có thể bị ngắt.** Redis giữ message chờ gửi trong **output buffer** của từng client. Nếu subscriber đọc không kịp và buffer vượt ngưỡng `client-output-buffer-limit pubsub` (mặc định `32mb 8mb 60`), Redis **ngắt kết nối** subscriber đó. Đây là một cơ chế **bảo vệ server** khác ngoài việc "subscriber vắng thì mất message".
>
> **Leaderboard thực tế thường kết hợp hai thứ:**
> - **Sorted Set** (`ZINCRBY`, `ZREVRANGE ... 0 9`) để **lưu và tính** bảng xếp hạng.
> - **Pub/Sub** để **thông báo** có thay đổi.
>
> Người chơi (browser / app) thường **không kết nối thẳng tới Redis**. Họ kết nối tới **tầng WebSocket / SSE gateway** (vd Socket.IO, Node.js, Spring WebSocket). Các gateway này **subscribe Redis** rồi **push xuống client**. Như vậy Redis chỉ có **vài chục subscriber** (các gateway) chứ không phải hàng triệu.
>
> **Về so sánh với Kafka:** consumer của Kafka thường là **service backend**, không phải hàng triệu end-user. Kafka cũng dùng **long polling**, nên poll không tốn như mô tả. Lập luận chính vẫn đúng: Kafka **không hợp** cho fan-out real-time tới số lượng lớn client, và overhead ghi log là thừa khi không cần lưu trữ.
>
> **"Hàng triệu thao tác/giây"** là mức của **cluster** hoặc pipeline. Một node Redis thường đạt **vài trăm nghìn** thao tác/giây tùy phần cứng và kích thước message.
>
> **Khi cần Redis mà vẫn muốn KHÔNG mất message:** dùng **Redis Streams** (`XADD`, `XREADGROUP`, consumer group, ack). Các lựa chọn fire-and-forget khác: **NATS Core** (NATS JetStream nếu cần lưu trữ), **MQTT** với QoS 0 (hay dùng cho IoT).

---

## 💡 Ý chính

> - **Redis Pub/Sub**: messaging queue xuất sắc cho **messaging nhanh, không cần persistence**. Chỉ cần **chuyển message tới subscriber**, không cần lưu → **cân nhắc Redis**.
> - Khái niệm: **publisher**, **subscriber**, **channel** (tương đương topic). Kết nối là **TCP long-lived**, chỉ ngắt khi **client hoặc server đóng**.
> - Publisher **publish vào channel** trên một node → message **lập tức giao** cho subscriber **đang kết nối**; node đó **relay** sang **node khác** để giao cho subscriber của cùng channel ở đó.
> - **Không có đảm bảo giao**: subscriber **không kết nối / sập** lúc publish thì **mất message**, Redis **không giao lại**. Giống **lời gọi đồng bộ**, **fire and forget**.
> - Hợp với **message sống ngắn**: **leaderboard** game (vd 10.000 người chơi, top 10 đổi mỗi giây). Lỡ một bản thì **không sao**; giao lại bản **cũ** thì **vô nghĩa**, vì cái cần là **trạng thái mới nhất**.
> - **Đánh đổi**: không đảm bảo giao ↔ **hàng triệu thao tác/giây**.
> - **So với RabbitMQ transient**: vẫn có overhead **ack**, **giao lại message cũ** khi subscriber quay lại (vô ích cho leaderboard), **xóa message** sau khi giao.
> - **So với Kafka**: **không có push** (triệu client poll sẽ **làm sập server**), và **ghi mọi message vào log** (overhead **vô nghĩa** khi không cần đảm bảo).
> - → Với **leaderboard** và **use case tương tự**, **Redis Pub/Sub là lựa chọn xuất sắc**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "an **in memory** data store" | an **in-memory** data store | Thiếu gạch nối |
| "**Why we should use Redis** and where exactly we can use Redis, will become more clear" | **Why we should use Redis** and where exactly to use it **will** become clearer | Thừa dấu phẩy giữa chủ ngữ và động từ |
| "On Node two, we have **other two subscribers**" | **two other subscribers** | Sai trật tự |
| "They are connected **to** long lived connections" | They are connected **via** long-lived TCP connections | Sai giới từ |
| "**So I say them long lived**" | **I call them long-lived** | Dùng sai động từ |
| "**or either that's in the case of persistent connection**, but in other cases it is disconnected immediately" | (diễn giải): with persistent connections it is disconnected after some time; otherwise immediately | Câu lủng củng |
| "closed by **decline**" | closed by **the client** | Nghe nhầm |
| "And publisher will **subscribe** it to node two" | the publisher will **publish** it to node two | **Nói nhầm** subscribe/publish |
| "**So this node will, node two will** relay" | **Node two will** relay | Nói vấp |
| "**Now there are 10. There are leaders** in the game" | There are **10 leaders** in the game | Nói vấp |
| "So **there** this leaderboard constantly changes" | This leaderboard constantly changes | Thừa |
| "We can fire the message and forget about **them**" | fire the message and forget about **it** | Sai số ít/nhiều |
| "what we get **in return to that**" | what we get **in return** | Thừa |
| "**Where we do not focus** that much on delivery guarantees" | (gộp vào câu trước): …**where we do not focus** much on delivery guarantees | Câu bị ngắt sai |
| "written to **disc**" / "from **disc**" | **disk** | Chính tả |
| "**they are coming into RabbitMQ's memory Redis will try** its best to deliver" | they are in RabbitMQ's memory, **and RabbitMQ will try** its best to deliver | **Nói nhầm** Redis thành RabbitMQ |
| "**Where clients, if that many, let's say a million clients if they poll** a server" | **If that many clients, say a million, poll** a server | Nói vấp |
| "**Now there is something which will have an overhead which works in case of** streaming" | **That has an overhead, which is acceptable for** streaming | Câu lủng củng |
