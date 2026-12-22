# Mở đầu phần Concurrency: Parallel Request Latency

## Chuyển phần

| | Phần trước (đã xong ✅) | Phần này (bắt đầu ▶️) |
|-|----------------------|---------------------|
| **Loại request** | **Single / Serial request**: từng request một | **Parallel / Concurrent request**: nhiều request cùng lúc |
| **Nguyên tắc** | **Efficiency** | **Concurrency** |
| **Câu hỏi** | Làm sao **giảm latency của một request**? | Khi có **nhiều request trong hệ thống**, làm sao **giảm latency** của chúng và **tăng mức đồng thời (concurrency)**? |
| **Đã/sẽ học** | Network, Memory, Disk, CPU latency + Latency numbers | **Cách tăng concurrency cho parallel request** |

## Lộ trình

![Tiến độ học giảm latency](images/17-01-reduce-latency-progress.png)

<sub>Nguồn Mermaid: [images/17-01-reduce-latency-progress.mmd](images/17-01-reduce-latency-progress.mmd)</sub>

> 💡 **Ý chính:** Phần **Efficiency cho từng request riêng lẻ** đã xong. Từ đây khóa học chuyển sang **Concurrency**: khi **nhiều request cùng có mặt trong hệ thống**, làm sao **giảm latency** và **tăng mức đồng thời** của chúng. Như đã giới thiệu ở [04-performance-principles.md](04-performance-principles.md), trọng tâm sẽ là **Queuing** và **Coherence**.
