# Làm sao tìm ra (discover) Load Balancer?

Đã biết **cách discover service** (qua Discovery service), và cũng **đã chạm tới** cách discover load balancer. Bài này **nói rõ ràng (explicit)** hơn.

Có **hai trường hợp**:
1. **Client bên ngoài** tìm **external load balancer**.
2. **Client nội bộ** tìm **internal load balancer** hoặc service.

---

## 1. Client bên ngoài: dùng DNS để tìm External Load Balancer

### External load balancer

- Muốn kết nối vào hệ thống, client **kết nối trước tiên tới external load balancer**.
- External LB có:
  - **External IP** (public IP): **client bên ngoài kết nối vào IP này**. Đây là điểm quan trọng.
  - Tất nhiên nó **cũng có internal IP**.

### Vai trò của DNS

- **Client bên ngoài không thể nhớ external IP.**
- Nên client **hỏi DNS bằng một tên (DNS name)**, và **DNS phân giải tên đó thành external IP** của load balancer.

### Luồng hoạt động

1. **Browser** hỏi **DNS** với URL `www.abc.com`.
2. DNS **trả về IP address** của external LB.
3. Browser **kết nối tới external LB** qua IP đó.

![Browser tìm External Load Balancer qua DNS](images/26-01-dns-external-lb.png)

<sub>Nguồn Mermaid: [images/26-01-dns-external-lb.mmd](images/26-01-dns-external-lb.mmd)</sub>

👉 **External LB được discover qua DNS.**

> ⚠️ **Client bên ngoài không kết nối tới internal load balancer.**

---

## 2. Client nội bộ: tìm Internal Load Balancer hoặc Service

**Services** và **web applications**, khi cần **gọi service khác**, có **hai cách**:

### Cách A: dùng Registry / Discovery service (bài trước)

- Hỏi **registry** (Discovery service) để **lấy thẳng IP address** của các instance.
- Rồi **gọi trực tiếp** instance (kèm embedded LB).

### Cách B: kết nối qua Internal Load Balancer

- Nếu có **internal load balancer** đứng trước service, client phải **biết IP của internal LB đó**.
- **Thường dùng IP address** (không dùng DNS) cho internal LB.
- Client biết IP này bằng một trong hai cách:
  - **Cấu hình (configuration)**: IP của internal LB được **khai báo sẵn trong cấu hình** của client.
  - **Hỏi registry (Discovery service)** như bài trước.

![Tìm internal LB qua registry hoặc config](images/26-02-registry-internal-lb.png)

<sub>Nguồn Mermaid: [images/26-02-registry-internal-lb.mmd](images/26-02-registry-internal-lb.mmd)</sub>

---

## 3. Tổng kết

| Loại client | Tìm gì | Cách tìm |
|---|---|---|
| **Client bên ngoài** (browser, mobile…) | **External LB** | **DNS**: tên miền phân giải thành **external IP** |
| **Client nội bộ** (web app, service) | **Internal LB** hoặc **service instance** | **Configuration** (IP của internal LB), **hoặc** **Registry/Discovery service** |

> 💡 **Ý chính:**
> - **External client dùng DNS** để tìm **external load balancer** (có public IP). External client **không bao giờ** gọi internal LB.
> - **Internal client** tìm service bằng **cấu hình** (IP của internal LB) **hoặc** bằng **registry/discovery service** (lấy thẳng IP của instance hoặc của LB).

---

### Ghi chú sửa lỗi transcript
- "**ww**.abc.com" → "**www**.abc.com".
- "external **lines**, they do not connect to internal load balancers" → "external **clients**…".
- "**registry service**" / "**local registry**": chính là **Discovery service** ở bài trước.
