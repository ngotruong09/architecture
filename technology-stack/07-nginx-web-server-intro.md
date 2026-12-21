# Bài 07: Giới thiệu NGINX Web Server

> Sau Apache ([bài 04](04-apache-web-server-functions.md) đến [bài 06](06-apache-web-server-scalability.md)), sản phẩm tiếp theo là **NGINX Web Server**. Bài ngắn này so sánh **chức năng** của NGINX với Apache và chỉ ra **điểm mạnh** của nó.

---

## 1. Về chức năng: GIỐNG HỆT Apache

```
                         NGINX WEB SERVER
                                │
     ┌──────────────────┬───────┴──────────┬────────────────────┐
     ▼                  ▼                  ▼                    ▼
 ① STATIC          ② DYNAMIC          ③ REVERSE PROXY      ④ CACHE
   CONTENT            CONTENT            ⭐ XUẤT SẮC          cho content
                      (Apache nhỉnh       (được thiết kế
                       hơn một chút)       để làm việc này)
```

Về mặt chức năng, NGINX **giống hệt Apache Server**. Nó có thể:

| # | Chức năng |
|---|---|
| ① | **Phục vụ static content** |
| ② | **Sinh dynamic content** |
| ③ | **Làm reverse proxy** |
| ④ | **Làm cache cho content** |

---

## 2. So sánh NGINX và Apache

| Chức năng | NGINX | Apache | Bên nhỉnh hơn |
|---|---|---|---|
| **Reverse proxy** | ⭐ **Xuất sắc**, vì NGINX **được thiết kế để trở thành một reverse proxy xuất sắc** | **Không phải lựa chọn tốt** (xem [bài 06](06-apache-web-server-scalability.md)) | **NGINX** vượt trội |
| **Sinh dynamic content** | **Làm được** | Có **lợi thế nhỏ (marginal edge)** về **performance** | **Apache**, nhưng **chỉ nhỉnh hơn một chút** |

- **Lĩnh vực duy nhất** NGINX **vượt trội hơn** Apache là **reverse proxy**.
  - Ta đã thấy Apache **không phải lựa chọn tốt** khi làm reverse proxy, nhưng **NGINX thì có**.
  - Lý do: NGINX **được thiết kế ngay từ đầu** để làm **một reverse proxy xuất sắc**.
- NGINX **cũng sinh được dynamic content**, nhưng ở mảng này **Apache có lợi thế nhỏ** so với NGINX **về performance**.

---

## 3. Các bài tiếp theo

> Về chức năng, NGINX **giống Apache**. Các bài sau sẽ xem:
> - NGINX **vượt trội hơn hẳn** khi làm **reverse proxy** như thế nào.
> - NGINX có thể được dùng để **cache content** ra sao (nhắc lại [bài 03](03-web-platform-products-roadmap.md): đằng nào cũng dùng NGINX làm reverse proxy, nên lo luôn content caching tại đó).

---

> **📝 Bổ sung, ngoài bài giảng**
>
> - **Nguồn gốc:** NGINX do **Igor Sysoev** viết, phát hành công khai năm **2004**, nhằm giải **bài toán C10K** (phục vụ hơn 10.000 kết nối đồng thời trên một server). Nó dùng **kiến trúc event-driven, bất đồng bộ (asynchronous), non-blocking**: **một số ít worker process**, mỗi worker có **một event loop** quản lý hàng nghìn connection. Đây chính là "giải pháp tận dụng memory tối ưu" mà [bài 06](06-apache-web-server-scalability.md) nhắc tới. Ngày nay NGINX là một trong những web server **được dùng nhiều nhất** thế giới.
> - **NGINX sinh dynamic content thế nào?** Khác Apache (có thể nhúng interpreter như mod_php), NGINX **không tự chạy script** PHP/Python. Nó **chuyển request** sang tiến trình xử lý bên ngoài qua:
>   - **FastCGI** → **PHP-FPM**.
>   - **uWSGI / proxy_pass** → ứng dụng Python (Gunicorn, uWSGI), Node.js, Java…
>   - Hoặc chạy script ngay trong NGINX bằng **njs** (JavaScript) hay **OpenResty** (Lua).
>
>   Với **PHP-FPM**, chênh lệch performance giữa Apache và NGINX cho dynamic content **thường rất nhỏ**. Điều này khớp với nhận định "Apache chỉ nhỉnh hơn một chút".
> - **Cache content:** NGINX dùng các directive **proxy_cache** / **fastcgi_cache**, nên có thể **thay Varnish** trong nhiều trường hợp.
> - **Hệ sinh thái:** **NGINX Plus** (bản thương mại của F5, thêm health check chủ động, dashboard, API cấu hình động); **ingress-nginx** là Ingress controller phổ biến trên Kubernetes; **OpenResty** mở rộng NGINX bằng Lua.

---

## 💡 Ý chính

> - **NGINX** về chức năng **giống hệt Apache**: phục vụ **static content**, sinh **dynamic content**, làm **reverse proxy**, và làm **cache cho content**.
> - **Lĩnh vực NGINX vượt trội** Apache: **reverse proxy**, vì NGINX **được thiết kế** để làm **reverse proxy xuất sắc** (Apache thì **không phải lựa chọn tốt** ở mảng này).
> - **Dynamic content**: NGINX làm được, nhưng **Apache có lợi thế nhỏ về performance**.
> - Tiếp theo: NGINX **vượt trội** khi làm **reverse proxy** thế nào, và dùng để **cache content** ra sao.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "It is **exactly same as** Apache Server" | It is **exactly the same as** Apache Server | Thiếu mạo từ |
| "So **functionality wise, it is same as** Apache Web Server" | **Functionality-wise, it is the same as** Apache Web Server | Thiếu mạo từ và gạch nối |
| "The one area where it excels **more than** Apache Web Server" | The one area where it **outperforms** Apache Web Server | Diễn đạt tự nhiên hơn |
| "but NGINX Web Server is" | but NGINX Web Server **is a great choice** | Câu tỉnh lược, bổ sung cho rõ |
