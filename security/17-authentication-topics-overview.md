# 17. Lộ trình phần Authentication

> Trước khi đi sâu vào **Authentication**, bài này **liệt kê các chủ đề** sẽ học. Sau đó từng chủ đề sẽ được đào sâu.

---

## 1. Các chủ đề sẽ học

```
                                 AUTHENTICATION
                                       │
      ┌───────────────────┬────────────┼─────────────────┬───────────────────────┐
      ▼                   ▼            ▼                 ▼                       ▼
 ① HAI KIỂU          ② TRUYỀN       ③ XÁC MINH       ④ LƯU CREDENTIALS     ⑤ LƯU TOKEN
    AUTHENTICATION      CREDENTIALS    CREDENTIALS      PHÍA SERVER           PHÍA CLIENT
 • Stateful          Client ──►     Server kiểm tra  Các lựa chọn lưu trữ  Cơ chế lưu
 • Stateless         System         credentials      credentials           security token
                     (gửi thế nào?) thế nào?                               phù hợp
```

| # | Chủ đề | Câu hỏi then chốt |
|---|--------|-------------------|
| ① | **Stateful và Stateless authentication** | Hai kiểu xác thực khác nhau thế nào? |
| ② | **Truyền credentials** | Credentials được gửi **từ client tới hệ thống** ra sao? |
| ③ | **Xác minh credentials** | Nhận được credentials rồi, hệ thống **kiểm tra** thế nào? |
| ④ | **Lưu credentials phía server** | Muốn xác minh thì hệ thống phải **lưu** credentials ở đâu đó. Có những **lựa chọn lưu trữ** nào? |
| ⑤ | **Lưu token phía client** | Phía client cũng phải lưu credentials dưới dạng **token**. Đâu là **cơ chế lưu trữ phù hợp** cho **security token**? |

---

## 2. Luồng tổng thể

```
   CLIENT                                                         SERVER / SYSTEM
   ┌────────────────────┐                                         ┌──────────────────────────┐
   │ user nhập          │ ── ② truyền credentials (qua TLS) ────► │ ③ xác minh credentials    │
   │ username/password  │                                         │    so với ④ credentials   │
   │                    │                                         │    đã lưu (DB, LDAP...)  │
   │ ⑤ lưu TOKEN an toàn │ ◄── cấp token / session ─────────────── │                          │
   │ (cookie? storage?) │                                         │ ① stateful: nhớ session   │
   │                    │ ── các request sau: gửi kèm token ────► │   stateless: tự kiểm token│
   └────────────────────┘                                         └──────────────────────────┘
```

---

## 3. Liên hệ các bài trước

| Chủ đề | Liên hệ |
|--------|---------|
| ① Stateful / Stateless | Giống khái niệm stateful/stateless ở [scalability/07–09](../scalability/07-replication.md) (sticky session, shared session store) |
| ② Truyền credentials | Phải đi qua **kênh TLS** ([bài 05](05-secure-communication-ssl-tls.md)–[bài 12](12-tls-termination-in-practice.md)) |
| ④ Lưu credentials | Dùng **hashing** ([bài 07](07-hashing.md)), mối quan tâm ⑩ ở [bài 01](01-security-concerns.md) |
| ⑤ Lưu token | Mối quan tâm ⑪ ở [bài 01](01-security-concerns.md) |

---

> 📝 **Bổ sung, ngoài bài giảng:** Một cách hình dung nhanh về ①, chi tiết sẽ học ở bài sau:
> - **Stateful:** server **lưu session** (trong bộ nhớ, Redis, DB), và client chỉ giữ **Session ID** (thường trong cookie). Mỗi request, server **tra cứu** session.
> - **Stateless:** server **không lưu gì**. Client giữ một **token tự chứa thông tin** (ví dụ **JWT**, có chữ ký số). Server chỉ cần **xác minh chữ ký** của token.

---

## 💡 Ý chính

> Phần Authentication sẽ học:
> 1. **Stateful** và **Stateless** authentication.
> 2. Cách **truyền credentials** từ client tới hệ thống.
> 3. Cách hệ thống **xác minh credentials**.
> 4. Các lựa chọn **lưu credentials phía server**.
> 5. Cơ chế **lưu security token phía client**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Đúng là | Giải thích |
|-----------|---------|-----------|
| "then how does our system **verifies** those credentials?" | how does our system **verify** | Sau "does" dùng động từ nguyên mẫu |
