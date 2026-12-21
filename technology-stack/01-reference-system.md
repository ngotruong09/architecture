# Bài 01: Hệ thống tham chiếu (Reference System)

> Trước khi đi vào chi tiết, ta xem **hệ thống tham chiếu (reference system)**: đây là **hệ thống ta sẽ xây dựng**, được dùng làm **ví dụ xuyên suốt** cả module. Ta sẽ xây nó bằng **các lựa chọn platform và công nghệ** được bàn trong toàn bộ module (xem [bài 00](00-overview.md)).

---

## 1. Các lớp của hệ thống tham chiếu

```
   ┌───────────────────────────────────────────────┐
   │                  WEB LAYER                    │  ◄── người dùng truy cập
   ├───────────────────────────────────────────────┤
   │                SERVICES LAYER                 │
   ├───────────────────────────────────────────────┤
   │                DATABASE LAYER                 │
   ├───────────────────────────────────────────────┤
   │               ANALYTICS LAYER                 │
   └───────────────────────────────────────────────┘
              = MỘT HỆ THỐNG HOÀN CHỈNH
```

| Lớp | Vai trò *(diễn giải thêm)* |
|---|---|
| **Web layer** | Lớp tiếp nhận request từ người dùng |
| **Services layer** | Lớp xử lý nghiệp vụ |
| **Database layer** | Lớp lưu trữ dữ liệu |
| **Analytics layer** | Lớp phân tích dữ liệu |

- Bốn lớp này hợp lại thành **một hệ thống hoàn chỉnh**.
- Module sẽ xem **cách xây dựng hệ thống này** bằng **các platform và công nghệ đang có**.

---

## 2. Hai khía cạnh khi chọn một platform product

Khi phải chọn một **platform product** để dùng **ở bất kỳ đâu** trong hệ thống, ta quan tâm đến **2 điều**:

```
                     PLATFORM PRODUCT
                            │
          ┌─────────────────┴─────────────────┐
          ▼                                   ▼
 ① CHỨC NĂNG                         ② PHI CHỨC NĂNG
 (Functionality)                     (Non-functional)
 Có cung cấp đủ chức năng            • Có scale được không?
 cần thiết hay không?                • Có resilient (chịu lỗi, tự phục hồi) không?
                                     • Có reliable không?
                                     • Có secure không?
                                     • Có đáp ứng performance không?
```

| # | Khía cạnh | Câu hỏi | Module liên quan |
|---|---|---|---|
| ① | **Functionality** | Sản phẩm **có cung cấp chức năng cần thiết** hay không? | |
| ② | **Non-functional** | Có **scale** được không? | [scalability](../scalability/00-overview.md) |
| | | Có **resilient** không? Có **reliable** không? | [reliability](../reliability/00-overview.md) |
| | | Có **secure** không? | [security](../security/00-overview.md) |
| | | Có **perform** tốt không? | [system-performance](../system-performance/00-overview.md) |

> 🎯 Đây là **hai khía cạnh** ta sẽ **xem xét rất kỹ** khi đi vào **chi tiết từng platform product** dùng để xây dựng hệ thống.

---

> **📝 Bổ sung, ngoài bài giảng: hình dung chi tiết hơn hệ thống tham chiếu**
>
> Một hệ thống web quy mô lớn (vd e-commerce ở [bài 00](00-overview.md)) theo 4 lớp trên thường có các thành phần sau:
>
> ```
>  Client ──► DNS / CDN ──► Load Balancer ──► Web servers / Reverse proxy      (WEB)
>                                                  │
>                                                  ▼
>                          API Gateway ──► Microservices ◄──► Message queue     (SERVICES)
>                                                  │
>                                                  ▼
>                          Cache ◄──► RDBMS / NoSQL / Search engine            (DATABASE)
>                                                  │  (CDC / event stream)
>                                                  ▼
>                    Stream processing ──► Data warehouse / Data lake ──► BI   (ANALYTICS)
> ```
>
> - **Resilient** và **reliable** gần nghĩa nhưng khác nhau: **reliability** là khả năng hệ thống **hoạt động đúng liên tục**; **resilience** nhấn mạnh khả năng **chịu được lỗi và phục hồi** khi có sự cố.
> - Ngoài 5 thuộc tính phi chức năng ở trên, khi chọn sản phẩm thực tế còn hay cân nhắc thêm: **chi phí / license**, **khả năng vận hành (operability)**, **hệ sinh thái & cộng đồng**, **kỹ năng sẵn có của đội ngũ**, **vendor lock-in**.

---

## 💡 Ý chính

> - **Hệ thống tham chiếu** là ví dụ xuyên suốt module, gồm **4 lớp**: **Web**, **Services**, **Database**, **Analytics**, hợp lại thành **một hệ thống hoàn chỉnh**.
> - Module sẽ xây hệ thống này bằng **các platform và công nghệ đang có**.
> - Khi chọn **platform product** cho **bất kỳ vị trí nào** trong hệ thống, quan tâm **2 khía cạnh**:
>   1. **Chức năng**: có cung cấp **đủ chức năng cần thiết** không.
>   2. **Phi chức năng**: có **scale**, **resilient**, **reliable**, **secure**, **perform** tốt không.
> - Hai khía cạnh này sẽ được **xem xét rất kỹ** khi đi vào chi tiết từng platform product.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "the other thing that we are **interested is**" | the other thing that we are **interested in is** | Thiếu giới từ "in" |
| "**there're** two things that we are interested in" | **there are** two things… | Văn nói, viết đầy đủ |
| "This, we will take as an example and we are trying to build it" | We will take this as an example and build it… | Câu đảo, văn nói |
| "Is it reliable, secure?" | Is it reliable? Is it secure? | Văn nói, gộp hai câu hỏi |
