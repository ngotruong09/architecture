# Fault Detection (Phát hiện lỗi): giới thiệu

---

## Đã làm xong: Bước 1, Provision Redundancy

Đã học **cách cung cấp redundancy** cho từng loại thành phần:

| Thành phần | Bài |
|---|---|
| Stateless (web app, services) | [13](13-redundancy-stateless-components.md) |
| Stateful (DB, queue, cache, content server) | [14](14-redundancy-stateful-components.md) |
| Load balancer | [15](15-redundancy-load-balancers.md) |
| Hạ tầng và Data center | [16](16-redundancy-infrastructure.md), [17](17-datacenter-redundancy.md) |

---

## Tiếp theo: Bước 2, Detect Faults

> 🔗 Theo [bài 09](09-fault-tolerant-design-steps.md): **(1) Provision redundancy → (2) Detect faults → (3) Recover**.

- **Khi lỗi xảy ra** trong hệ thống, phải **phát hiện được lỗi**.
- **Tốt nhất là phát hiện tự động (automatically).**
- Phát hiện được lỗi rồi thì mới **khôi phục hệ thống** (bước 3).

![Các bước fault tolerance, bước 2 detect faults](images/18-01-fault-tolerance-steps.png)

<sub>Nguồn Mermaid: [images/18-01-fault-tolerance-steps.mmd](images/18-01-fault-tolerance-steps.mmd)</sub>

> 💡 **Ý chính:** Xong phần **redundancy**, các bài tiếp theo tập trung vào **fault detection**: **phát hiện lỗi tự động**, làm tiền đề cho **recovery**.
