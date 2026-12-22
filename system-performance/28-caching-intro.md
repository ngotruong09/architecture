# Mở đầu phần Caching

## Chuyển phần

| # | Phần | Câu hỏi | Trạng thái |
|---|-----|--------|-----------|
| 1 | **Serial request latency** | Làm sao **giảm latency của một request**? | ✅ Đã học (bài 07 → 16) |
| 2 | **Concurrent request latency** | Làm sao **giảm latency của các request đồng thời**? | ✅ Đã học (bài 17 → 27) |
| 3 | **Caching** | Một **khía cạnh khác** của performance | ▶️ **Bắt đầu từ đây** |

## Caching là gì trong bối cảnh này?

> 🔑 Làm request **hiệu quả hơn** bằng cách **cache một số dữ liệu**, rồi **phục vụ request từ cache**, **thay vì thực sự thực thi chúng**.

![Không cache so với có cache](images/28-01-cache-vs-no-cache.png)

<sub>Nguồn Mermaid: [images/28-01-cache-vs-no-cache.mmd](images/28-01-cache-vs-no-cache.mmd)</sub>

## Lộ trình toàn module

![Tiến độ khóa học: bắt đầu Caching](images/28-02-course-progress-caching.png)

<sub>Nguồn Mermaid: [images/28-02-course-progress-caching.mmd](images/28-02-course-progress-caching.mmd)</sub>

> 💡 **Ý chính:** Sau khi học cách **giảm latency cho từng request** và **cho nhiều request đồng thời**, khóa học chuyển sang **Caching**: thay vì **thực thi request mỗi lần**, ta **lưu sẵn kết quả/dữ liệu** và **trả về trực tiếp từ cache**, khiến request **hiệu quả hơn rất nhiều**.
