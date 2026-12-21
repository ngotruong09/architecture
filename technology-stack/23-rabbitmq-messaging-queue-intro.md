# Bài 23: RabbitMQ: messaging queue, mục tiêu thiết kế và use case

> Chuyển sang phần **asynchronous processing** trong [lộ trình lớp services](18-services-platform-products-roadmap.md). **RabbitMQ** là **messaging queue đa dụng (general purpose)** và **được dùng rộng rãi nhất**. Trước khi vào kiến trúc RabbitMQ, bài này xem **use case chung** của messaging queue, **push vs pull**, **các mục tiêu thiết kế**, và **phân biệt RabbitMQ với Kafka**.

---

## 1. Khi nào dùng messaging queue?

- Giả sử từ **Service-1** muốn **gửi một message** tới **Service-2**, sao cho Service-1:
  - **không thực sự cần response**, **hoặc**
  - **có thể chờ một lúc** mới nhận response.
- **Không cần nhận response ngay** từ Service-2 → có thể dùng **messaging một chiều, bất đồng bộ (asynchronous one-way messaging)**.

> 🎯 **Ở đâu có khả năng như vậy**, hãy **nghĩ tới messaging queue**.

---

## 2. Các cách dùng messaging queue: PUSH và PULL, 1–1 và 1–nhiều

```
           PUSH (queue đẩy message tới consumer)          PULL (consumer tự kéo message)
           ─────────────────────────────────────          ──────────────────────────────
 1–1      Service-1 ──► [ QUEUE ] ──push──► Service-2     Service-1 ──► [ QUEUE ] ◄──pull── Service-2

                                    ┌─push─► Service-2                          ┌──pull── Service-2
 1–nhiều  Service-1 ──► [ QUEUE ] ──┼─push─► Service-3    Service-1 ──► [ QUEUE ] ◄─┼──pull── Service-3
                                    └─push─► Service-4                          └──pull── Service-4
```

### Push

- Đặt **messaging queue ở giữa** Service-1 và Service-2.
- Message cần gửi cho Service-2 thì Service-1 **đưa vào messaging queue**, **thay vì gửi trực tiếp** cho Service-2.
- Queue nhận message xong sẽ **đẩy (push) message đó tới Service-2** **bất cứ khi nào Service-2 sẵn sàng**.

### Một–nhiều (one-to-many)

- **Thay vì** giao message cho **chỉ một service**, có thể **giao cho nhiều service**.
- → Ngoài **giao một–một**, còn **giao một–nhiều**.
- Message được **push** nếu các service **đang sẵn sàng**, hoặc **bất cứ khi nào chúng sẵn sàng**.

### Pull

- **Biến thể khác**: **thay vì** queue **đẩy message tới subscriber**, **chính subscriber** chịu trách nhiệm **kéo (pull) message**.
- Cả **một–một** lẫn **một–nhiều**, subscriber đều **có thể pull** message từ queue.

> → Có **hai cách giao message**: **push** và **pull**. Sẽ thấy **vì sao điều này quan trọng** ở phần sau.

---

## 3. Mục tiêu thiết kế: vì sao đặt queue giữa hai service?

> **Câu hỏi**: Đặt message queue giữa hai service để **đạt được gì**? Sao **không gửi trực tiếp, đồng bộ** từ Service-1 sang Service-2?

| # | Mục tiêu | Tóm tắt |
|---|---|---|
| ① | **Đảm bảo giao message** | Message được giao **ít nhất một lần** |
| ② | **Giữ thứ tự message** | Giao theo **đúng thứ tự** đã đến queue |
| ③ | **Tách rời interface** (interface decoupling) | Hai bên **không cần biết công nghệ giao tiếp** của nhau |
| ④ | **Tách rời consumer** (consumer decoupling) | Producer **không cần biết consumer là ai, ở đâu** |
| ⑤ | **Tách rời tốc độ** (message rate decoupling) | Producer gửi **nhanh**, consumer xử lý **theo tốc độ của mình** |

### ① Đảm bảo giao message (guaranteed delivery)

```
   Service-1 ──► [ QUEUE (high availability) ] ··· Service-2 đang SẬP ❌
                         │ giữ message
                         ▼
                 Service-2 sống lại ✅ ──► queue giao message
```

- Lý do dùng queue và gửi bất đồng bộ: muốn **đảm bảo message được giao ít nhất một lần (at least once)**. Nói cách khác, **việc giao message được đảm bảo**.
- Khi message **đã tới queue**, và giả sử **queue có high availability**, thì **dù lúc đó Service-2 có sẵn sàng hay không**, **bất cứ khi nào Service-2 sẵn sàng**, queue **đều giao được message**.

### ② Giữ thứ tự message

| Được đảm bảo | KHÔNG được đảm bảo |
|---|---|
| **Thứ tự giao**: message đến queue **theo thứ tự nào** thì **được giao cho consumer theo đúng thứ tự đó** | **Việc xử lý message**: phụ thuộc vào **consumer** |

- Đây là **hệ quả phụ** của messaging queue.

### ③ Tách rời interface

```
   KHÔNG có queue:  Service-2 là RESTful ──► Service-1 BẮT BUỘC là RESTful client

   CÓ queue:        Service-1 ──► [ QUEUE ] ──► Service-2 là gì cũng được:
                    (chỉ cần đưa              RESTful? EJB? SOAP web service? ...
                     message vào queue)
```

- **Service-2**, bên **tiêu thụ message** từ Service-1, **không cần biết** Service-1 dùng **công nghệ giao tiếp** nào.
- **Không có queue**: nếu Service-2 là **RESTful service**, thì Service-1 **bắt buộc** phải là **RESTful client**, **không có lựa chọn khác**.
- **Có queue ở giữa**: Service-2 **là loại service nào cũng được**.
  - Service-1 **không cần lo** Service-2 là **RESTful**, **EJB service**, hay **SOAP web service**. Nó **chỉ cần đưa message vào queue**.
  - Service-2 cũng **không cần lo bản chất của Service-1**, **chỉ cần hiểu message** mà Service-1 gửi.

### ④ Tách rời consumer

```
   ĐỒNG BỘ:   Service-1 phải biết HOST:PORT của Service-2, Service-3, Service-4 ...

   CÓ QUEUE:  Service-1 chỉ cần biết HOST:PORT của QUEUE
              Service-1 ──► [ QUEUE ] ──┬──► Service-2
                                        ├──► Service-3      ◄── queue lo giao cho
                                        └──► Service-4          MỌI consumer
```

- Service-1 **không biết** nó đang **giao message cho service nào**.
- **Gửi đồng bộ**: Service-1 phải biết **host và port** của Service-2.
- **Có queue**: Service-1 **không cần biết host và port** của service nhận, **chỉ cần biết host và port của queue**.
- Lợi thế này **rõ hơn** khi **giao một–nhiều**: Service-1 **không cần biết** Service-2, 3, 4 là gì. Nó **chỉ quan tâm queue ở đâu** (host và port của queue). Nó giao message **cho queue**, và **queue lo việc giao tới mọi consumer**.
- → **Consumer hoàn toàn tách rời khỏi producer**.

### ⑤ Tách rời tốc độ message

```
   Message đến DỒN DẬP ──► Service-1 ──► [ QUEUE: ▓▓▓▓▓▓▓▓▓▓▓▓ ] ──► Service-2
                           ack ngay sau     hấp thụ (absorb)         xử lý THEO TỐC ĐỘ
                           khi đã vào queue mọi message              CỦA MÌNH (vd ghi DB)
```

- Giả sử **producer** (Service-1) **tạo message với tốc độ rất cao**.
- Queue **hấp thụ mọi message**, rồi **giao cho service theo tốc độ service xử lý được**.
- Kịch bản **một–một**: Service-1 nhận message **tốc độ rất cao**, nó chỉ cần **xác nhận (acknowledge)** sau khi **đưa vào queue**.
- Việc của Service-2 là **xử lý message**, có khi còn **ghi vào database** → **tốn thời gian**. **Không thể xử lý cùng tốc độ** Service-1 nhận message.
- → **Tốc độ nhận** và **tốc độ xử lý** **hoàn toàn khác nhau**.

| | Không có queue | Có queue |
|---|---|---|
| **Kết quả** | Service-2 **không chịu nổi tải**, **không xử lý kịp**, **bắt đầu từ chối message** từ Service-1, và **có lúc sẽ sập** | Queue **chỉ cần giữ message** và **xác nhận đã nhận**. **Service-1 cùng với queue** chịu được **tốc độ message cao**. Service-2 **thong thả xử lý** message trong queue |

> Đó là **toàn bộ các mục tiêu thiết kế** khi đặt messaging queue giữa hai service.

> Xem thêm: [asynchronous processing](../scalability/15-asynchronous-processing.md), [async processing và scalability](../scalability/16-async-processing-scalability.md), [back pressure](../reliability/37-fail-fast-shed-load-back-pressure.md).

---

## 4. Các use case chính

### Use case ①: Tích hợp service (service integration)

- Dùng queue để **truyền message một chiều / bất đồng bộ** giữa hai service.
- **Tích hợp bất đồng bộ thay vì đồng bộ**, **ở mọi chỗ có thể dùng messaging bất đồng bộ**.

### Use case ②: Bộ đệm message (message buffer)

```
   IoT devices ══▶══▶══▶ (tốc độ RẤT CAO) ──► [ QUEUE / KAFKA: BỘ ĐỆM ] ──┬──► Consumer 1
                                                lưu TẠM mọi message      ├──► Consumer 2   ◄── không kịp?
                                                                         └──► Consumer 3       THÊM consumer
```

- Đã bàn ở phần **tách rời tốc độ**: khi Service-1 nhận message **rất nhanh**, Service-2 **không xử lý kịp**, thì queue ở giữa đóng vai **bộ đệm message**, vì nó **lưu tạm mọi message**.
- Kể cả khi Service-2 **không theo kịp tải**, về sau **tải trên Service-1 giảm** thì Service-2 **cuối cùng cũng xử lý hết** các message **đã dồn trong queue**.
- Nếu **một mình Service-2 không xử lý nổi** → **thêm consumer**, để chúng **cùng nhau xử lý hết** message đổ vào queue.
- Đây là **use case điển hình** trong **luồng streaming**: ví dụ message **đến từ thiết bị IoT**, **tốc độ rất cao**, phải **lưu vào một queue như Kafka**, thứ **lưu được message với tốc độ rất cao**, rồi **consumer xử lý**. Có thể có **nhiều consumer**.

---

## 5. Phân biệt RabbitMQ và Kafka

Nhân lúc nói tới **streaming** và **Kafka**, ta **phân biệt sơ bộ** RabbitMQ và Kafka (chi tiết ở các bài sau).

| | **RabbitMQ** | **Kafka** |
|---|---|---|
| **Loại** | **Messaging queue đa dụng** cho **mọi use case** | Chuyên cho **streaming workload** |
| **Push / Pull** | **Cả push và pull** | **Chỉ pull**: consumer **phải tự kéo** message |
| **Thế mạnh** | **Tích hợp service**: tải message **lúc cao lúc thấp, thay đổi** | **Streaming**: tốc độ message đến **cực cao**, queue **luôn đầy**, cần **bộ đệm message** |
| **Scale** | **Không scale vượt quá một ngưỡng** | **Scale rất cao** |

### Khi nào PUSH hợp lý, khi nào PULL hợp lý?

```
   Queue LÚC CÓ LÚC KHÔNG message                Queue LUÔN ĐẦY message
   (service integration)                         (streaming)
   ─────────────────────────────                 ──────────────────────────────
   PULL: consumer kéo liên tục,                  PULL: lần nào kéo cũng có việc
   nhiều lần kéo về TAY KHÔNG                    → hợp lý, lại GIẢM TẢI cho queue
   → PHÍ CPU vô ích ❌
   PUSH: queue đẩy khi có message ✅             ✅ KAFKA tỏa sáng ở đây
   ✅ RABBITMQ hợp ở đây
```

| Tình huống | Cách hợp lý | Lý do |
|---|---|---|
| **Queue lúc có lúc không có message** | **Push** | Nếu pull, Service-2 sẽ **poll queue vô ích**, **phí CPU** |
| **Queue luôn đầy** (streaming: **message đổ vào liên tục ở tốc độ rất cao**) | **Pull** | Lần nào kéo **cũng có việc**; pull còn **giảm bớt tải cho queue** |

### Tóm lại

- **Streaming workload**: cần **queue làm bộ đệm message**, tốc độ message đến **cực cao** → **Kafka tỏa sáng**. Có thể dùng RabbitMQ, nhưng như sẽ thấy khi vào kiến trúc, **RabbitMQ không scale vượt quá một ngưỡng**.
- **Service integration**: tải message trên queue **không quá cao**, **thay đổi** (lúc cao lúc thấp) → **push** hoạt động tốt hơn → **cân nhắc RabbitMQ**.

> Các bài sau sẽ xem **kiến trúc RabbitMQ** và **kiến trúc Kafka**. Khi đó sẽ **rất rõ**:
> - Kafka có **những đánh đổi (trade-off)** gì để **đạt được scale cao**.
> - RabbitMQ có gì khiến nó là **messaging queue đa dụng**, nhưng **không scale cao được** trong kịch bản **streaming**.

---

> **📝 Bổ sung, ngoài bài giảng: những chỗ cần nói chính xác hơn**
>
> **"Đảm bảo giao message" không tự nhiên mà có.** Với RabbitMQ cần đủ các yếu tố:
> - Queue **durable** (thường dùng **quorum queue**, replicate bằng Raft).
> - Message **persistent**.
> - **Publisher confirms**: broker xác nhận đã lưu.
> - **Consumer ack thủ công**: chỉ ack sau khi xử lý xong.
>
> **At-least-once nghĩa là có thể nhận TRÙNG.** Nếu consumer xử lý xong nhưng chưa kịp ack thì sập, message sẽ được giao lại. Vì vậy consumer phải **idempotent** (xử lý lặp lại không gây sai), vd dùng message ID để bỏ qua bản trùng, hoặc dùng pattern **inbox/outbox**.
>
> **"Giữ thứ tự" có điều kiện:**
>
> | | Thứ tự được đảm bảo khi |
> |---|---|
> | **RabbitMQ** | Trong **một queue**, với **một consumer**. Có **nhiều consumer cạnh tranh** trên cùng queue, hoặc message bị **requeue / redeliver**, thì thứ tự xử lý **không còn đảm bảo** |
> | **Kafka** | Trong **một partition**. Không có thứ tự toàn cục giữa các partition. Message cùng **key** sẽ vào cùng partition |
>
> **Push vs pull thực tế:**
> - RabbitMQ hỗ trợ **pull** (`basic.get`), nhưng **khuyến nghị dùng push** (`basic.consume`) kèm **prefetch (QoS)** để giới hạn số message chưa ack mỗi consumer giữ, tức là có cơ chế **back pressure**.
> - Kafka dùng pull nhưng với **long polling** (`fetch.min.bytes`, `fetch.max.wait.ms`): broker **giữ request** tới khi có dữ liệu, nên consumer **không tốn CPU poll vô ích** như kịch bản bài giảng mô tả.
>
> **RabbitMQ đã tiến hóa:**
> - **RabbitMQ Streams** (từ bản 3.9): log **append-only, replay được**, throughput cao, gần với mô hình Kafka.
> - **RabbitMQ 4.x** hỗ trợ **AMQP 1.0** như giao thức chính, bên cạnh AMQP 0-9-1, MQTT, STOMP.
>
> **Các lựa chọn khác:** **ActiveMQ / Artemis**, **NATS**, **Apache Pulsar**. Trên cloud: **AWS SQS / SNS**, **Amazon MQ**, **Google Pub/Sub**, **Azure Service Bus**.
>
> Xem thêm: [các mô hình giao tiếp giữa microservices](../scalability/39-microservices-communication-models.md), [saga dựa trên sự kiện](../scalability/40-event-based-saga.md).

---

## 💡 Ý chính

> - **RabbitMQ**: **messaging queue đa dụng**, **được dùng rộng rãi nhất**.
> - Dùng messaging queue khi Service-1 **không cần response ngay** (hoặc không cần response) → **messaging một chiều, bất đồng bộ**.
> - **Cách giao**: **push** (queue đẩy tới consumer khi nó sẵn sàng) hoặc **pull** (consumer tự kéo); **một–một** hoặc **một–nhiều**.
> - **Mục tiêu thiết kế**: **① đảm bảo giao message** (ít nhất một lần, queue giữ message tới khi consumer sẵn sàng); **② giữ thứ tự giao** (không đảm bảo thứ tự xử lý); **③ tách rời interface** (consumer là REST, EJB, SOAP… đều được); **④ tách rời consumer** (producer chỉ cần biết host:port của queue); **⑤ tách rời tốc độ** (queue hấp thụ message tốc độ cao, consumer xử lý theo nhịp của mình, không bị quá tải mà từ chối message).
> - **Use case**: **① tích hợp service** bất đồng bộ; **② bộ đệm message** (vd IoT, streaming; xử lý không kịp thì **thêm consumer**).
> - **RabbitMQ vs Kafka**: RabbitMQ **đa dụng**, **push và pull**, hợp **service integration** (tải thay đổi → **push** tốt hơn, pull thì phí CPU). Kafka **chỉ pull**, **tỏa sáng ở streaming** (tốc độ cực cao, queue luôn đầy → **pull hợp lý**, giảm tải cho queue). RabbitMQ **không scale vượt quá một ngưỡng** cho streaming.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "it's **a most** widely used messaging queue" | it's **the most** widely used messaging queue | Sai mạo từ |
| "**service tool**" (xuất hiện nhiều lần) | **Service-2** | Nghe nhầm "Service-2" thành "service tool" |
| "**This one is push side, and this side we have all pull cases**" | (diễn giải thành bảng push/pull) | Lời chỉ vào hình |
| "**the reason** we are using message queue … **the reason is** that" | The reason we use a message queue … is that | Lặp |
| "**that it is message delivery is guaranteed**" | that **message delivery is guaranteed** | Nói vấp |
| "**in whatever sequences message come** to messaging queue. **In the same sequence message is delivered**" | messages are delivered **in the same sequence in which they arrive** at the queue | Câu bị ngắt sai, sai số ít/nhiều |
| "the interface **get** decoupled" | the interfaces **get** decoupled | Sai chủ-vị |
| "doesn't need to know **what is the communication technology**" | doesn't need to know **what communication technology is** being used | Sai trật tự câu hỏi gián tiếp |
| "Service-2 is **restful** service" / "**restful** client" | **RESTful** | Viết đúng thuật ngữ |
| "Is it an **ejb** service?" | an **EJB** service | Viết đúng thuật ngữ |
| "**host import**" (xuất hiện nhiều lần) | **host and port** | Nghe nhầm |
| "It just **need** to know" | It just **needs** to know | Sai chủ-vị |
| "**one too many** delivery" | **one-to-many** delivery | Nghe nhầm |
| "it can deliver the message to **service-2 messaging queue not service-2**" | it delivers the message to **the messaging queue, not to Service-2** | Nói nhầm rồi tự sửa |
| "Now, let's say **Service-2s** job" | **Service-2's** job | Thiếu dấu sở hữu cách |
| "**at the rate which** messages are received" | **at the rate at which** messages are received | Thiếu giới từ |
| "because **it cannot it cannot** bear the load" | because it cannot bear the load | Lặp |
| "**if we have messaging one, then message queue**" | **if we have a message queue in between** | Nói vấp |
| "**So it can Service-1 together** with messaging queue" | **So Service-1, together with** the messaging queue, can bear… | Nói vấp |
| "**what are the primary use cases of what are the main use cases**" | **what the main use cases are** | Nói vấp |
| "**we can use messaging message queue**" | we can use a message queue | Lặp |
| "not able to **cope up** with" (nhiều lần) | not able to **cope** with | "cope up" là văn nói Ấn Độ |
| "**message Service-2** will eventually be able to cope up with the load **that is there on cope up with the messages**" | **Service-2** will eventually be able to cope with **the messages** already in the queue | Nói vấp |
| "**such messages they have to be stored**" | such messages have to be stored | Thừa đại từ |
| "**Rabbit MQ**" | **RabbitMQ** | Viết đúng tên sản phẩm |
| "**whether it these are** the use cases of push" | whether these are push use cases | Nói vấp |
| "**sometimes there are no message messaging queue**" | sometimes there are **no messages in the** queue | Nói vấp |
| "Service-2 will be unnecessarily **pulling** messaging queue, **investing** its CPU cycles" | unnecessarily **polling** the queue, **wasting** its CPU cycles | Nghe nhầm / dùng sai từ |
| "**which is always in the case** of streaming" | **which is always the case** with streaming | Thừa "in" |
| "**but where in streaming workloads where** we need message buffer" | **but in streaming workloads, where** we need a message buffer | Lặp "where" |
| "RabbitMQ cannot scale beyond **the point**" | beyond **a certain point** | Sai mạo từ |
