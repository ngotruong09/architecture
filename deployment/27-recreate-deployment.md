# Bài 27: Chiến lược nâng cấp ③: Recreate Deployment

> Chiến lược tiếp theo sau [Rolling](25-rolling-update-strategy.md) và [Canary](26-canary-deployment.md): **Recreate**, tức là **tắt hết bản cũ rồi mới bật bản mới**. Đây là cách deploy **đơn giản hơn**, nhưng **có downtime**.

---

## 1. Khi nào cần Recreate?

| Tình huống | Giải thích |
|---|---|
| Cần **migration** hoặc **biến đổi dữ liệu** (data transformation) mà **không làm được khi hệ thống đang chạy production** | Ví dụ: đổi cấu trúc dữ liệu lớn, không thể vừa đổi vừa phục vụ |
| **Bản cũ và bản mới không thể cùng tồn tại** | **Không thỏa** điều kiện của rolling update hay canary ([25](25-rolling-update-strategy.md)) |

---

## 2. Các bước

```
 ① Ban đầu          [v1] [v1] [v1] [v1]          ← đang phục vụ
                          │
 ② TẮT toàn bộ v1   [ ✖ ] [ ✖ ] [ ✖ ] [ ✖ ]       ┐
                          │                        │
 ③ CHỜ mọi request  ⏳ request trong hệ thống      │
    được xử lý hết       được "xả" hết (flush)     │  ⛔ DOWNTIME
                          │                        │
 ④ MIGRATION        🗄️ migrate database /          │
                       biến đổi dữ liệu,           │
                       hoàn tất mọi cấu hình       │
                          │                        ┘
 ⑤ BẬT v2           [v2] [v2] [v2] [v2]          ← phục vụ trở lại
```

1. Ví dụ có **4 node** đang chạy **v1** (bản cũ).
2. **Tắt toàn bộ** các node đó.
3. **Chờ** cho tới khi **mọi request** trong hệ thống **được xử lý xong** (flush).
4. Tiến hành **migration database** hoặc **biến đổi dữ liệu**, cùng mọi việc cần thiết khác.
5. Khi **mọi cấu hình đã xong**, **bật hệ thống với v2**.

---

## 3. Đánh giá

| ✅ Ưu | ❌ Nhược |
|---|---|
| **Đơn giản** | **Có downtime** |
| **Không bao giờ** có hai phiên bản chạy cùng lúc, nên **không cần tương thích ngược** | |

> Đôi khi Recreate là **bắt buộc**: khi **bản cũ và bản mới không thể cùng tồn tại**.

---

> **📝 Bổ sung, ngoài bài giảng: Recreate trong Kubernetes**
>
> ```yaml
> apiVersion: apps/v1
> kind: Deployment
> spec:
>   replicas: 4
>   strategy:
>     type: Recreate        # xóa HẾT Pod cũ → rồi mới tạo Pod mới
> ```
>
> - Migration DB thường chạy bằng một **Job** riêng, hoặc qua **Helm hook** (`pre-upgrade`), hoặc dùng **Flyway / Liquibase** chạy trước khi Pod v2 khởi động.
> - Ngoài migration, còn vài lý do kỹ thuật khiến **phải** dùng Recreate:
>   - ứng dụng **chỉ được chạy một instance** (singleton, giữ **khóa độc quyền** trên file hoặc tài nguyên);
>   - Pod dùng **ổ đĩa `ReadWriteOnce`**, nên chỉ gắn được vào một Pod mỗi lúc;
>   - **license** giới hạn số instance.

> **📝 Bổ sung, ngoài bài giảng: làm Recreate cho "đàng hoàng"**
>
> | Việc | Vì sao |
> |---|---|
> | **Thông báo trước** và chọn **cửa sổ bảo trì** (maintenance window) vào giờ thấp điểm | Người dùng và đối tác biết trước. Có thể **SLA** đã quy định |
> | Hiển thị **trang bảo trì**: HTTP **503** + header `Retry-After` | Người dùng không thấy lỗi lạ. Bot và crawler biết quay lại sau |
> | **Xả (drain) đúng cách**: ngừng nhận request mới ở **LB**, **dừng consumer** đọc queue, chờ **job / transaction** đang chạy kết thúc | "Chờ request flush" **không chỉ** là HTTP mà còn cả **message** và **batch** |
> | **Backup trước khi migrate** | Migration lỗi thì còn đường lùi |
> | **Kế hoạch rollback** đã **diễn tập** | Rollback sau migration thường nghĩa là **restore backup**, nên phải **ước lượng thời gian** trước |
> | Có **smoke test** sau khi bật v2, **trước khi** mở lại traffic | Tránh mở cửa cho người dùng vào một hệ thống hỏng |

> **📝 Bổ sung, ngoài bài giảng: tránh downtime cho migration được không?**
>
> Nhiều migration **tưởng** bắt buộc downtime nhưng thực ra **có thể chia nhỏ** để dùng rolling:
>
> - **Expand → Migrate → Contract** (parallel change):
>   1. **thêm** cột hoặc bảng mới;
>   2. code **ghi cả hai** nơi, **backfill** dữ liệu cũ dần dần;
>   3. code chuyển sang **đọc nơi mới**;
>   4. ở **lần deploy sau** mới **xóa** cột cũ.
> - **Công cụ online schema change**:
>   - MySQL: **gh-ost**, **pt-online-schema-change**;
>   - PostgreSQL: `CREATE INDEX CONCURRENTLY`;
>   - **Oracle**: **Online Table Redefinition** (`DBMS_REDEFINITION`), và **Edition-Based Redefinition (EBR)** cho phép **hai phiên bản PL/SQL và view** cùng tồn tại. EBR được thiết kế chính cho **nâng cấp ứng dụng không downtime**.
>
> | | **Rolling** | **Canary** | **Recreate** |
> |---|---|---|---|
> | Downtime | Không | Không | **Có** |
> | Hai phiên bản cùng chạy | Có | Có | **Không** |
> | Cần tương thích ngược | Có | Có | **Không** |
> | Tài nguyên thêm | Vài node | Vài node | **Không** |
> | Độ phức tạp | Trung bình | Cao (cần metric, chia traffic) | **Thấp** |
> | Dùng khi | Nâng cấp thường ngày | Thay đổi rủi ro, cần kiểm chứng thật | **Migration không tương thích**, hai bản **không thể** cùng tồn tại |

---

## 💡 Ý chính

> - **Recreate** là cách deploy **đơn giản**, dùng khi cần **migration hoặc biến đổi dữ liệu** mà **không làm được khi đang chạy production**, hoặc khi **bản cũ và mới không thể cùng tồn tại**.
> - Các bước:
>   1. **tắt toàn bộ v1**;
>   2. **chờ mọi request được xử lý hết**;
>   3. **migrate DB / biến đổi dữ liệu**;
>   4. **bật v2**.
> - Ưu: **đơn giản**, **không cần tương thích ngược**. Nhược: **có downtime**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "which cannot be done **during the production**" | "which cannot be done **while the system is running in production**" | Diễn đạt chưa rõ |
| "we'll wait till all the requests in the system, **they were** flushed out" | "we'll wait till all the requests in the system **are** flushed out" | Sai thì, thừa chủ ngữ |
| "we will start doing our migration **of our database**" | "we will start our database migration" | Lặp từ |
| "when old version and new version, **they** cannot coexist **with each other**" | "when **the** old **and new versions** cannot coexist" | Thừa chủ ngữ, thiếu mạo từ |
