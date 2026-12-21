# Hệ thống ban đầu để thảo luận về Scalability

Phần Performance bắt đầu từ **một hệ thống ban đầu** để phân tích. Phần Scalability cũng làm như vậy: lấy **một hệ thống ban đầu** rồi bàn **cách scale nó dần lên**.

---

## Hệ thống ban đầu: kiến trúc 3 tầng (3-tier)

Đây là một **hệ thống 3 tầng điển hình**, gồm:

| Thành phần | Vai trò |
|---|---|
| **Web browser** | **Client**: người dùng truy cập qua trình duyệt |
| **Web application** | Tầng web: nhận request từ trình duyệt và trả về giao diện |
| **Business application / Service** | Tầng nghiệp vụ: xử lý logic nghiệp vụ |
| **Database** | Tầng dữ liệu: lưu trữ dữ liệu |

```
  ┌─────────────┐     ┌─────────────────┐     ┌──────────────────────┐     ┌──────────┐
  │ Web Browser │ ──► │ Web Application │ ──► │ Business App/Service │ ──► │ Database │
  └─────────────┘     └─────────────────┘     └──────────────────────┘     └──────────┘
      Client               Web tier                Business tier             Data tier
```

---

## Mục tiêu

Học các **khái niệm và kỹ thuật** để **scale hệ thống này** sao cho nó **phục vụ được hàng triệu người dùng (millions of users)**.

> 💡 Đây là **điểm xuất phát**. Các bài sau sẽ lần lượt áp dụng những kỹ thuật như replication, services, caching, asynchronous processing và partitioning lên hệ thống này.

---

### Ghi chú sửa lỗi transcript
- "a typical **entire** system" → "a typical **3-tier** system". "Three-tier" bị nhận dạng nhầm thành "entire". Hệ thống được mô tả đúng là web, business, database.
