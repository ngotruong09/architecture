# Bài 01: Giới thiệu các thách thức khi triển khai hệ thống lớn

> Bài chuyển tiếp ngắn. Trước khi bàn **chiến lược và giải pháp** triển khai hệ thống lớn (VM, Docker, Kubernetes…, xem [bài 00](00-overview.md)), cần hiểu **những thách thức** gặp phải khi triển khai.

---

## Chia bài toán thành 3 phần

```
                    THÁCH THỨC KHI DEPLOY HỆ THỐNG LỚN
                                  │
       ┌──────────────────────────┼──────────────────────────┐
       ▼                          ▼                          ▼
 ① APPLICATION              ② INFRASTRUCTURE            ③ OPERATIONS
    DEPLOYMENT                 DEPLOYMENT                  (Vận hành)
 Triển khai CHỨC NĂNG       Triển khai NỀN TẢNG         Đội vận hành DUY TRÌ
 mà ta muốn host            để host ứng dụng            giải pháp thế nào?
                            (cloud / on-premises)       • bảo trì
                                                        • nâng cấp
                                                        • scale up / down
                                                        • vận hành tin cậy
```

| # | Phần | Câu hỏi trọng tâm |
|---|---|---|
| ① | **Application deployment** | Thách thức khi **triển khai ứng dụng**, tức **phần chức năng** ta muốn host |
| ② | **Infrastructure deployment** | Thách thức khi triển khai **hạ tầng**, nơi **ứng dụng chạy trên đó** |
| ③ | **Operations** | Khi **bàn giao giải pháp cho đội vận hành**, họ sẽ **bảo trì** thế nào, **nâng cấp** thế nào, **scale lên / xuống** thế nào, và **vận hành ổn định (reliably)** ra sao |

> Các bài tiếp theo sẽ đi lần lượt **từng nhóm thách thức**, bắt đầu từ **application deployment**.

> **📝 Bổ sung, ngoài bài giảng:** ba phần này ứng với ba "lớp" thường thấy trong một quy trình DevOps:
> - **Application** ↔ **CI/CD pipeline**: build, test, đóng gói, phát hành.
> - **Infrastructure** ↔ **Infrastructure as Code**: Terraform, Ansible…
> - **Operations** ↔ **Day-2 operations / SRE**: giám sát, scale, vá lỗi, nâng cấp, xử lý sự cố.
>
> Phần **Operations** liên quan chặt chẽ với những gì đã học ở [reliability](../reliability/00-overview.md) (phát hiện lỗi, phục hồi) và [scalability: auto scaling](../scalability/32-auto-scaling.md).

---

## 💡 Ý chính

> Thách thức khi triển khai hệ thống lớn được chia làm **3 phần**:
> 1. **Application deployment**: triển khai **chức năng** cần host.
> 2. **Infrastructure deployment**: triển khai **hạ tầng** để host ứng dụng.
> 3. **Operations**: đội vận hành **bảo trì, nâng cấp, scale lên/xuống** và **vận hành ổn định** giải pháp.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "How do they **scale it or scale it down**" | How do they **scale it up or scale it down** | Thiếu "up" |
| "This is something that we need to host our application on" | (giữ nguyên) | Ý: hạ tầng là thứ ta cần để host ứng dụng |
