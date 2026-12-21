# Các loại lỗi cần phát hiện (Failure Types)

Khi nói **"phát hiện lỗi trong hệ thống"**, ta **thực sự tìm kiếm điều gì**?
- **Response nào** từ server process được coi là **lỗi**?
- Hay khi có lỗi, ta **có nhận được response nào không**?

Bài này **phân loại** các **response, hoặc việc không có response**, được coi là **lỗi**.

---

## 1. Response Failure (không liên lạc được)

- **Client không thể kết nối tới server.**
- Server **không nhận được message**, hoặc client **không tới được server**.
- 👉 **Không có giao tiếp** giữa client và server.

## 2. Timeout Failure (quá thời gian chờ)

- Client **tới được server**, nhưng có thể vì **server quá tải** nên **response bị chậm**.
- 👉 Client **hết thời gian chờ (timeout)**.

## 3. Incorrect Response Failure (response sai)

- **Nhận được response** từ server, nhưng **không phải response mong đợi**.
- **Ví dụ**: mong đợi **HTTP 200** (OK) nhưng nhận **HTTP 501** (Not Implemented).
- 👉 Bị coi là **response sai**, vì **không như kỳ vọng**.

## 4. Crash Failure (sập)

- Đang làm việc với server **bình thường**, client **nhận đủ response**, mọi thứ **ổn**.
- **Đột nhiên** **server process biến mất**, hoặc **máy chạy server sập**.
- 👉 Bị coi là **crash failure**, và **cần phát hiện**.

## 5. Arbitrary Response Failure (response tùy tiện hoặc độc hại)

- Server process **bị xâm nhập (compromised)** và **cố ý hoặc ác ý** trả về **kết quả sai**.
- ⚠️ **Không phải trọng tâm của module này**. Nó được đưa vào **cho đầy đủ**.

> 📝 **Bổ sung, ngoài bài giảng:** loại lỗi này trong lý thuyết hệ phân tán gọi là **Byzantine failure**. Xử lý nó cần các thuật toán đồng thuận chịu lỗi Byzantine (BFT), thường gặp trong blockchain hay hệ thống hàng không và quân sự.

---

## 2. Tổng hợp

| # | Loại lỗi | Có response không? | Mô tả | Trong phạm vi module? |
|---|---|---|---|---|
| 1 | **Response Failure** | ❌ Không | Client **không tới được** server | ✅ |
| 2 | **Timeout Failure** | ⏳ Có nhưng **quá chậm** | Server **quá tải**, client **timeout** | ✅ |
| 3 | **Incorrect Response** | ✅ Có nhưng **sai** | Ví dụ mong đợi **200** mà nhận **501** | ✅ |
| 4 | **Crash Failure** | ❌ Đột ngột mất | Đang chạy tốt thì **process hoặc máy biến mất** | ✅ |
| 5 | **Arbitrary Response** | ✅ Có nhưng **cố ý sai** | Server **bị xâm nhập**, trả kết quả **độc hại** | ❌ (chỉ để đầy đủ) |

```
   Client ──✘──► Server                    ① Response Failure  (không tới được)
   Client ──►    Server ⏳⏳⏳ (quá tải)     ② Timeout Failure
   Client ──►    Server ──► 501 (≠ 200)     ③ Incorrect Response
   Client ◄─OK─  Server ... 💥 biến mất      ④ Crash Failure
   Client ◄─"kết quả giả"─ Server 😈         ⑤ Arbitrary (Byzantine) – ngoài phạm vi
```

> 💡 **Ý chính:** Khi phát hiện lỗi, ta tìm **4 loại chính**: **không liên lạc được (response failure)**, **timeout**, **response sai** (ví dụ 501 thay vì 200) và **crash**. Loại thứ 5 là **arbitrary failure** (server bị xâm nhập, cố ý trả sai), **nằm ngoài phạm vi** module.

---

### Ghi chú sửa lỗi transcript
- "**STTP** response code of 200" / "**STTP** 501" → "**HTTP** 200" / "**HTTP** 501".
