# External Monitoring Service (Dịch vụ giám sát bên ngoài): chi tiết

---

## 1. Mục tiêu

- **Health check** các service instance.
- **Ví dụ**: **Service 1** có **3 instance**, **Service 2** cũng có **3 instance**.

### Có được external monitoring service từ đâu?

| Môi trường | Cách có |
|---|---|
| **Cloud** | **Có sẵn (out of the box)** |
| **On-premises** | **Dùng tool** có sẵn, **hoặc tự viết service** |

---

## 2. Cách hoạt động

### a. Gửi request kiểm tra định kỳ

- Monitoring service **định kỳ ping hoặc gửi request** tới các service instance nó giám sát.
- **Loại request**:
  - **HTTP request**: xem **HTTP response** trả về.
  - Nếu **không phải ứng dụng HTTP**: gửi **TCP request** và **chờ TCP response**.

### b. Sinh ra Alert hoặc Event

Nhận response xong, monitoring service **sinh ra một trong hai thứ**:

#### Alert dùng cho Recovery

- Ví dụ: **một service instance sập**, nên **sinh alert** *"instance X đã sập"*.
- Có **một service riêng**, là **Recovery service**, **xử lý alert**.
- Recovery service **khởi động quy trình khôi phục** cho **instance được chỉ ra trong alert**.

#### Event dùng cho Auto Scaling

- Việc này **hơi khác** health check, nhưng **làm được** vì monitoring service **dù sao cũng đang giám sát**.
- Monitoring service có thể **giám sát tải**, ví dụ **CPU usage** của một service:
  - **CPU > 90%**: cần **thêm instance** để chia tải, nên **sinh event**, và **Auto Scaling service** **scale up** (thêm instance).
  - **CPU rất thấp**: **sinh event**, và Auto Scaling service **giảm số instance**.

![External monitoring sinh alert và event](images/21-01-monitoring-alert-event.png)

<sub>Nguồn Mermaid: [images/21-01-monitoring-alert-event.mmd](images/21-01-monitoring-alert-event.mmd)</sub>

👉 Health check service dùng được cho **cả recovery lẫn scaling**.

> 🔗 Liên hệ [Scalability bài 32 – Auto scaling](../scalability/32-auto-scaling.md).

---

## 3. Cấu hình health check (ví dụ trên public cloud)

Trên public cloud, cấu hình **rất dễ**. Ví dụ giám sát **HTTP service** thì cần cung cấp:

| Tham số | Ý nghĩa |
|---|---|
| **HTTP URL** | Endpoint của service instance để ping, ví dụ `/health` |
| **Expected response** | **Response code** (ví dụ 200) hoặc **nội dung** mong đợi |
| **Timeout** | **Thời gian phản hồi tối đa**. Vượt quá thì coi là **timeout** |
| **Retry count** | **Số lần thử lại** trước khi **kết luận** service **down hay up** |

> Nếu **tự viết** monitoring service, thì đây là **những thứ nên làm thành cấu hình**.

> 📝 **Bổ sung, ngoài bài giảng:** thường còn có **interval** (bao lâu kiểm tra một lần), **unhealthy threshold** (fail liên tiếp bao nhiêu lần thì coi là down) và **healthy threshold** (pass liên tiếp bao nhiêu lần thì coi là up lại). Retry và threshold giúp **tránh báo động giả** khi mạng chập chờn.

---

## 4. Vấn đề: ai giám sát chính monitoring service?

### Vấn đề

- Nếu **tự xây** monitoring service: **nếu nó sập thì làm sao biết**?
- **Không ai báo** thì **vài ngày sau** khi **một service instance sập**, ta **không hề biết**.

### Giải pháp sai: thêm một health check service để giám sát health check service

![Health check giám sát health check: lỗi dây chuyền không ai biết](images/21-02-monitor-the-monitor.png)

<sub>Nguồn Mermaid: [images/21-02-monitor-the-monitor.mmd](images/21-02-monitor-the-monitor.mmd)</sub>

- **Chạy được một thời gian**, chừng nào **health check service mới còn sống**.
- Nhưng **một ngày nó sập** thì **không ai báo**, vì **không ai giám sát nó**, trừ khi **làm thủ công**.
- **Thủ công** thì **không đáng tin cậy**.
- **Chuỗi hậu quả**: health check mới sập (không ai biết), rồi health check gốc sập (không ai biết), rồi service instance sập (không ai biết). Cuối cùng **chỉ biết khi request của khách hàng không được đáp ứng**, và lúc đó **quá muộn**.
- 👉 Đây là bài toán **"ai giám sát người giám sát"**. Thêm tầng giám sát **chỉ đẩy vấn đề lên một tầng**.

### Giải pháp đúng: cluster các health check instance tự giám sát lẫn nhau

- **Không** dựng thêm health check service để giám sát health check service gốc.
- **Mà** dựng **một cluster các health check service instance** **tự giám sát lẫn nhau (self-monitor)** **trong cluster**.

![Health check cluster với heartbeat](images/21-03-health-check-cluster.png)

<sub>Nguồn Mermaid: [images/21-03-health-check-cluster.mmd](images/21-03-health-check-cluster.mmd)</sub>

- Cách tiếp cận này sẽ được bàn ở bài sau: **internal cluster monitoring**.

---

## 5. Tóm lại

> 💡 **Ý chính:**
> - **External monitoring service** **ping định kỳ** (HTTP/TCP) các instance. Trên **cloud** thì có sẵn, còn **on-prem** thì dùng tool hoặc tự viết.
> - Nó sinh ra:
>   - **Alert** (instance sập) cho **Recovery service**, để khôi phục.
>   - **Event** (CPU cao hoặc thấp) cho **Auto Scaling service**, để thêm hoặc bớt instance.
> - **Cấu hình**: **URL**, **response mong đợi**, **timeout**, **số lần retry**.
> - ⚠️ **Ai giám sát monitoring service?** Thêm một tầng monitor **chỉ đẩy vấn đề lên**. Giải pháp đúng là **cluster các health check instance tự giám sát lẫn nhau** (internal cluster monitoring).

---

### Ghi chú sửa lỗi transcript
- "because they are **anywhere** monitoring services" → "because they are **anyway** monitoring services".
- "till the above health check service **services** alive" → "till the above health check service **is** alive".
