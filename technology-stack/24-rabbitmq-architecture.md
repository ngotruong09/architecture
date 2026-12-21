# Bài 24: Kiến trúc RabbitMQ

> [Bài 23](23-rabbitmq-messaging-queue-intro.md) giới thiệu messaging queue và phân biệt sơ bộ RabbitMQ với Kafka. Bài này đi vào **kiến trúc RabbitMQ**: **đặc điểm**, **transient vs persistent messaging**, **exchange**, **luồng xử lý một message**, và **vì sao master–slave replication không giúp scale**.

---

## 1. Đặc điểm chính của RabbitMQ

| Đặc điểm | Chi tiết |
|---|---|
| **Loại** | **Message broker đa dụng (general purpose)** |
| **Scalability** | **Khá ổn**. **Chỉ scale dọc** được, **không scale ngang tốt** (sẽ quay lại điểm này). Dù chỉ scale dọc vẫn đạt **khoảng 50K message/giây**, **khá tốt**, đủ cho **phần lớn use case**, **trừ streaming**, nơi **Kafka tỏa sáng** |
| **Push / Pull** | Message **thường được push**. Consumer **cũng pull được**, nhưng RabbitMQ **thường dùng cho use case kiểu push** |
| **Sau khi xử lý** | Message **bị xóa** khi **đã được consumer xử lý và acknowledge** |
| **Thứ tự message** | **Được đảm bảo**: **thứ tự vào** queue và **thứ tự ra** **giống hệt nhau** |
| **Use case** | **Tích hợp service bất đồng bộ**: service nào **cần tích hợp** và **tích hợp bất đồng bộ được** |
| **Kiểu message** | Hỗ trợ cả **persistent** và **transient** |

### Message bị xóa sau khi ack → KHÔNG quay lại được

| | RabbitMQ | Kafka |
|---|---|---|
| **Quay lại message đã xử lý?** | ❌ **Không**: consumer **không thể quay lại** message đã xử lý | ✅ **Có** |

- **Có những use case cần quay lại message cũ**. Ví dụ muốn **xây reliability cho consumer**: vì mục đích đó, consumer phải **quay lại các message** để **làm lại** việc đang làm. Thường xảy ra ở **tiến trình chạy dài (long running process)**.
- Muốn **quay lại message đã xử lý** thì **RabbitMQ không làm được**.
- Nhưng use case đó **thường không phát sinh** trong **service integration**, nơi RabbitMQ **được dùng chủ yếu**.

> Ta đã thấy ở [bài 23](23-rabbitmq-messaging-queue-intro.md) **những lợi ích** đạt được nhờ **tích hợp bất đồng bộ**.

---

## 2. Transient vs Persistent messaging

```
   TRANSIENT:   Producer ──► RabbitMQ (KHÔNG lưu đĩa) ──► giao NGAY cho consumer
                             RabbitMQ sập trước khi giao? ──► message MẤT VĨNH VIỄN ❌

   PERSISTENT:  Producer ──► RabbitMQ ──► lưu xuống DISK ──► giao cho consumer
                             RabbitMQ sập? ──► khởi động lại, ĐỌC từ disk ──► giao tiếp ✅
```

| | **Transient** | **Persistent** |
|---|---|---|
| **Lưu đĩa?** | **Không**, giao **thẳng** cho consumer | **Có**, **lưu vĩnh viễn trên đĩa** |
| **RabbitMQ sập trước khi giao** | Message **mất vĩnh viễn**, **không khôi phục được** | Khởi động lại thì **lấy message từ đĩa** và **giao cho consumer** |
| **Khi nào dùng** | Cần **xử lý message tốc độ rất cao**, và **một vài message không được giao** thì **cũng không quan trọng lắm** | Phải **đảm bảo** message đưa vào queue **chắc chắn được giao** cho consumer **ít nhất một lần** |

### Persistent = AT LEAST ONCE: có thể giao TRÙNG

- Message **có thể được giao nhiều hơn một lần**, nhưng **phải được giao ít nhất một lần**.
- **Lưu ý thêm**: **luôn có khả năng** một số message **được giao hơn một lần**. Xảy ra khi **queue sập** hoặc **consumer sập**, lúc **giữa queue và consumer không rõ** message **đã được giao hay chưa**.
- Khi đó RabbitMQ có thể **giao lại message thêm một lần**, thậm chí **nhiều lần** nếu tình huống đó **lặp lại nhiều lần**. Nhưng việc này **rất hiếm**.

> 🎯 Vì message **có thể bị giao nhiều lần**, consumer **phải biết điều đó**:
> - **kiểm tra ID** của message xem **đã xử lý chưa**,
> - về cơ bản phải **có cách đảm bảo** rằng **xử lý lại message không ảnh hưởng tới hệ thống** (idempotent).

---

## 3. Exchange: bộ định tuyến

```
                                   ┌──► QUEUE / TOPIC A
   Producer ──► EXCHANGE ──────────┼──► QUEUE / TOPIC B
                (xem message,      └──► QUEUE / TOPIC C
                 áp ROUTING RULES)
```

- RabbitMQ dùng **một thành phần gọi là exchange** để **định tuyến**. Đó là **một kiểu router**.
- Trong một messaging queue **có thể có nhiều queue**, tức **nhiều topic hoặc queue**.
- Message đến thì **đi vào queue / topic nào** là do **exchange kiểm soát**: exchange **xem message**, **áp các routing rule**, rồi **route tới queue hoặc topic phù hợp**.

---

## 4. Luồng xử lý một message (persistent + replication)

```
                         ═══════ LUỒNG ĐỒNG BỘ (synchronous) ═══════
 Producer ──① publish──► EXCHANGE ──route──► MASTER QUEUE
                                                  │
                                    ② lưu xuống DISK (bỏ qua nếu TRANSIENT)
                                                  │
                                    ③ REPLICATE ──────────────► SLAVE QUEUE (lưu vào queue của nó)
                                                  │
 Producer ◄──────④ ACK: "queue nhận trách nhiệm giao message" ──┘

                         ═══════ LUỒNG BẤT ĐỒNG BỘ (asynchronous) ═══════
 MASTER QUEUE ──⑤ lấy message từ memory, PUSH ──► Consumer (chưa sẵn sàng thì CHỜ)
                                                    │ xử lý xong
 MASTER QUEUE ◄─────────⑥ ACK: "đã nhận, đã xử lý" ─┘
      │
      ⑦ XÓA message khỏi MEMORY + DISK ──► báo SLAVE ──► SLAVE cũng XÓA
```

### Luồng đồng bộ (synchronous)

| Bước | Diễn biến |
|---|---|
| **①** | Message **được giao tới exchange** |
| **②** | Message **tới queue**. Ở **persistent mode**, message được **lưu trên ổ cứng**. Bước này **bị bỏ qua** nếu là **transient messaging** |
| **③** | Nếu **có thiết lập replication**, message **được gửi sang messaging queue kia** (slave), slave **lưu message vào queue của nó** |
| **④** | Khi message **đã lưu xuống đĩa** và **đã được replicate**, message **được xác nhận (acknowledge) với producer**: **từ giờ messaging queue chịu trách nhiệm giao message**. Producer nhận ack và **yên tâm rằng message sẽ được giao**. Ack này **gửi về producer**, đây là **luồng đồng bộ** |

#### Vì sao production BẮT BUỘC có replication?

- **Trong production, replication là bắt buộc**, vì có thể có sự cố với messaging queue: **đĩa bị hỏng**, và **nhiều kiểu lỗi khác**.
- Khi đó **cách duy nhất để khôi phục** là **có một bản replica** của messaging queue.
- → Tạo replica **kiểu master–slave**: **một master messaging queue** và **một hoặc nhiều slave**.

### Luồng bất đồng bộ (asynchronous)

| Bước | Diễn biến |
|---|---|
| **⑤** | Queue **lấy message từ memory** và **thử giao cho consumer**, nếu consumer **đang sẵn sàng**. Consumer **chưa sẵn sàng** → **chờ**. Consumer **sẵn sàng** → **push message** cho nó |
| **⑥** | Consumer **xử lý xong** → gửi **acknowledgement** về queue: "**tôi đã nhận message, đã xử lý message**, đây là xác nhận" |
| **⑦** | Lúc đó queue **xóa message khỏi memory và khỏi đĩa**. **Cùng thông tin đó** được **gửi sang slave**, và **slave cũng xóa message** |

> Đó là **workflow của RabbitMQ**.

---

## 5. Tóm tắt kiến trúc

| Thành phần | Bắt buộc? |
|---|---|
| **Persistence** | **Tùy chọn**. Cần **tốc độ giao rất cao** → dùng **transient**; vẫn **có thể** dùng persistence |
| **Master–slave replication** | **Có thể** dùng |

---

## 6. Master–slave replication KHÔNG giúp scale

### Lý do duy nhất của replication: reliability / availability

- **Lý do duy nhất** làm master–slave replication: **tăng reliability** hoặc **availability** của messaging queue (ở đây là RabbitMQ).
- Ta **không nhằm đạt scale** bằng cách này.

### Vì sao không scale được?

```
   Message VÀO queue           ──► WRITE  ┐
   Message bị TIÊU THỤ (xóa)   ──► WRITE  ├──► MỌI thay đổi trạng thái xảy ra ở MASTER TRƯỚC
                                          │    rồi master mới báo cho SLAVE
   READ?  ──► KHÔNG CÓ                    ┘
                                          ⇒ SLAVE KHÔNG gánh được tải nào
                                          ⇒ TOÀN BỘ tải dồn vào MASTER
```

| Thao tác | Loại | Xảy ra ở đâu trước |
|---|---|---|
| **Message đến** queue | **Write** | **Master** |
| **Message được tiêu thụ** (consumer lấy và ack) | **Cũng là write** | Message **bị xóa ở master trước**, rồi master **báo sang slave** |
| **Read** | **Không có** read trong messaging queue | (không có) |

- **Mọi thay đổi trạng thái** đều **xảy ra ở master trước**. **Không thể** làm **thao tác thay đổi trạng thái** nào ở **slave**.
- Messaging queue **không có thao tác đọc**, nên **slave không dùng được để gánh tải đọc**, vì **không có tải đọc**.
- **Chỉ có tải ghi**, nên **toàn bộ tải dồn vào master** messaging queue.

### Một chi tiết nhỏ: client kết nối được vào slave

```
   Client ──► kết nối SLAVE ──► exchange của slave CHUYỂN message sang MASTER
                                   (slave KHÔNG tự xử lý)
                                          │
                             MASTER xử lý ──► message về lại queue của slave
                                          ──► slave làm theo đúng hành động master đã làm
```

- Có **một ngoại lệ nhỏ**: client **kết nối được vào master hoặc slave**.
- Nhưng nếu client **đưa message vào slave**, **exchange** của slave sẽ **route message sang messaging queue kia** (master). Slave **không tự xử lý message**.
- **Master xử lý message**, rồi message **về tới queue của slave**, và slave **làm đúng hành động master đã làm**.
- → Client kết nối **master hay slave đều được**, nhưng **cuối cùng toàn bộ tải do master gánh**.

> 🎯 Kiểu bố trí này **không scale ngang tốt**, thực ra **không scale theo nghĩa đó**. **Master–slave replication chỉ để high availability**. **Client kết nối node nào cũng được**, nhưng **mọi thao tác publish và consume đều đi tới master trước**.

> Tiếp theo: xem **Kafka có gì**.

---

> **📝 Bổ sung, ngoài bài giảng: RabbitMQ hiện đại**
>
> **Master–slave (classic mirrored queues) đã bị loại bỏ.** Mô hình master/mirror mà bài giảng mô tả là **classic mirrored queues**. Nó đã bị **deprecated** và **bị gỡ bỏ hoàn toàn trong RabbitMQ 4.0 (2024)**. Thay thế là:
>
> | Loại queue | Đặc điểm |
> |---|---|
> | **Quorum queue** | Replicate bằng **Raft**: một **leader** và các **follower**, message được xác nhận khi **đa số (quorum)** node đã ghi. An toàn dữ liệu tốt hơn mirrored queue. **Vẫn vậy**: mọi publish/consume của **một queue** đi qua **leader** của queue đó |
> | **Stream** (từ 3.9) | **Log append-only**, message **không bị xóa khi đọc**, consumer **đọc lại (replay) theo offset** được, giống Kafka. Vì vậy câu "RabbitMQ không quay lại message cũ được" **chỉ đúng với queue thông thường** |
> | **Classic queue** (không replicate) | Cho dữ liệu tạm, không cần HA |
>
> **Vậy RabbitMQ scale ngang thế nào?** Giới hạn ở bài giảng đúng với **một queue**: mọi tải dồn vào **một leader**. Nhưng một cluster có thể có **nhiều queue**, mỗi queue đặt **leader ở node khác nhau**, nên tải được chia đều. Các cách chia một luồng message lớn ra nhiều queue:
> - **Consistent hash exchange**: chia message theo key vào N queue.
> - **Super streams**: stream được phân vùng (partitioned), tương tự topic nhiều partition của Kafka.
>
> **Exchange chi tiết hơn.** "Topic" trong RabbitMQ thực ra là **một loại exchange**, không phải loại queue. Exchange nối với queue qua **binding** (kèm routing key / pattern):
>
> | Loại exchange | Cách route |
> |---|---|
> | **direct** | Routing key **khớp chính xác** binding key |
> | **topic** | Khớp **mẫu** với wildcard: `order.*.created`, `order.#` |
> | **fanout** | Gửi tới **mọi queue** được bind (broadcast, giao một–nhiều) |
> | **headers** | Route theo **header** của message |
>
> **Thuật ngữ của các bước trong luồng xử lý:**
> - Bước ④ (ack cho producer) là **publisher confirms**.
> - Bước ⑥ (ack từ consumer) là **consumer acknowledgement** (`basic.ack`). Nếu consumer từ chối (`basic.nack`/`reject`) hoặc chết khi chưa ack, message được **requeue** hoặc đưa sang **dead-letter exchange (DLX)**.
> - Message persistent cần **cả** `delivery_mode=2` **lẫn** queue **durable**.
>
> **Con số 50K msg/s** chỉ là **ước lượng**: throughput thực tế phụ thuộc kích thước message, persistence, replication, số consumer, và phần cứng. Benchmark trên phần cứng hiện đại cho kết quả từ vài chục nghìn đến hàng trăm nghìn msg/s mỗi node (với stream còn cao hơn nhiều).

---

## 💡 Ý chính

> - **RabbitMQ**: message broker **đa dụng**, **chỉ scale dọc** (không scale ngang tốt), nhưng vẫn đạt **~50K msg/s**, đủ cho **phần lớn use case trừ streaming** (nơi Kafka tỏa sáng).
> - Message **thường được push** (pull cũng được). Message **bị xóa sau khi consumer xử lý và ack** → **không quay lại được** (Kafka thì được), nhưng **service integration** thường không cần. **Thứ tự message được đảm bảo**.
> - **Transient**: không lưu đĩa, **rất nhanh**, nhưng RabbitMQ sập thì **mất message vĩnh viễn**. **Persistent**: **lưu đĩa**, đảm bảo giao **ít nhất một lần**; có thể **giao trùng** (hiếm) → consumer phải **kiểm tra ID**, đảm bảo **xử lý lại không ảnh hưởng hệ thống**.
> - **Exchange**: router, xem message, áp **routing rule**, đưa vào **queue/topic** phù hợp.
> - **Luồng đồng bộ**: ① tới exchange → ② tới queue, **lưu đĩa** (bỏ qua nếu transient) → ③ **replicate sang slave** (production **bắt buộc** có replication: đĩa hỏng, lỗi khác…) → ④ **ack cho producer**. **Luồng bất đồng bộ**: ⑤ **push** cho consumer (chưa sẵn sàng thì chờ) → ⑥ consumer **ack** → ⑦ **xóa khỏi memory + đĩa**, báo slave **cũng xóa**.
> - **Master–slave replication chỉ để high availability, không để scale**: cả message vào lẫn message bị tiêu thụ đều là **write**, **không có read** → slave **không gánh tải được**, **mọi tải dồn vào master**. Client kết nối **slave** thì exchange của slave **chuyển message sang master**. → **Không scale ngang**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**Rabbit MQ**" (xuyên suốt) | **RabbitMQ** | Viết đúng tên sản phẩm |
| "and **will** come back to this point" | and **we'll** come back to this point | Nghe nhầm |
| "consumers have to **for that sense, for that purpose**, they have to go back" | **for that purpose**, consumers have to go back | Nói vấp |
| "**Generally happens** in long running processes" | **This generally happens** in long-running processes | Thiếu chủ ngữ |
| "**then that we cannot do** in Rabbit MQ" | **that we cannot do** in RabbitMQ | Thừa "then" |
| "the queue **process or deliver**" | the queue **processes and delivers** | Sai chủ-vị |
| "and we have seen that **What are** the different things" | we have seen **what** the different things **are** | Viết hoa sai, sai trật tự câu hỏi gián tiếp |
| "**straight away delivers it**" (message số nhiều) | straight away delivers **them** | Sai số ít/nhiều |
| "**then** we don't really care that much **then** we can use" | **and** we don't really care that much, **then** we can use | Lặp "then" |
| "if that kind of situation **present itself**" | **presents** itself | Sai chủ-vị |
| "stored on a **disc**" / "on the **hard desk**" | stored on **disk** / on the **hard disk** | Chính tả; nghe nhầm |
| "**That's a kind of router there can be** multiple queues" | That's a kind of router. **There can be** multiple queues… | Thiếu dấu chấm |
| "**Now, if a message is coming to which queue** or topic it has to go" | **Which queue or topic an incoming message goes to** is controlled by the exchange | Câu lủng củng |
| "It looks at the message and **apply**" | and **applies** | Sai chủ-vị |
| "**There can be multiple queue and topics**" | multiple **queues** and topics | Sai số ít/nhiều |
| "**Once a message comes to a queue, so the first step is**" | **The first step is** that the message is delivered to the exchange | Câu bỏ lửng |
| "in production replication is **must**" | replication is **a must** | Thiếu mạo từ |
| "**the disc becomes corrupt of our messaging queue**" | **the disk of our messaging queue becomes corrupt** | Sai trật tự |
| "acknowledged to **it's** producer" / "back to **it's** producer" | **its** producer | Sai chính tả sở hữu cách |
| "**So that kind of message goes back** to its producer" | **So that acknowledgement goes back** to its producer | Dùng sai danh từ |
| "**architecture wise**, we have seen **that that**" | **Architecture-wise**, we have seen **that** | Thiếu gạch nối; lặp |
| "is first deleted **in in** the master" | deleted **in** the master | Lặp |
| "**So all the state change they first happened** in the master" | **All state changes first happen** in the master | Sai số ít/nhiều, sai thì |
| "**But there is a slight deviation or slight catch to that statement is that**" | **There is a slight catch to that statement:** | Sai cấu trúc |
| "**But let's say we have to put the message that message that this exchange will actually route**" | If a client puts a message **into a slave**, the **slave's exchange** routes it to the master | Nói vấp, thiếu chủ thể |
| "**all published consumer operations** first go to the master" | **all publish and consume operations** first go to the master | Nghe nhầm |
