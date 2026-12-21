# Các nguyên tắc của Scalability

Trước khi học các cách scale ngang một hệ thống, ta cần hiểu **nguyên tắc nền tảng**: phải làm gì để hệ thống **scale ngang được**?

> Sẽ có nhiều cách khác nhau để scale hệ thống, nhưng **"đằng sau mọi sự hỗn loạn đều có một phương pháp"** (behind all that madness, there is a method). Phương pháp đó chính là các **nguyên tắc** trong bài này.

Scalability của một hệ thống phần mềm dựa trên **2 nguyên tắc cơ bản**:

1. **Decentralization** (phi tập trung)
2. **Independence** (tính độc lập)

---

## 1. Decentralization (phi tập trung)

### Định nghĩa

**Không để một thành phần duy nhất chịu trách nhiệm cho mọi loại công việc.**

### Monolith là anti-pattern cho scalability

- Nếu **một thành phần** chịu trách nhiệm cho **mọi loại công việc** và **toàn bộ khối lượng công việc**, thì đó là một **monolith** (khối nguyên khối).
- **Monolith là anti-pattern (mẫu thiết kế xấu) đối với scalability**:
  - Nếu **một thành phần và một instance** gánh **toàn bộ tải**, thì rõ ràng hệ thống **không thể scale**.
  - **Cách duy nhất** để scale monolith là **scale dọc**, tức là mua phần cứng mạnh hơn.
  - Nhưng mục tiêu ở đây là **scale ngang** để đạt **khả năng scale cực lớn**, nên monolith là anti-pattern.

### Cần gì để scale?

Muốn scale hệ thống, ta cần:
- **Nhiều worker hơn** (more workers).
- **Worker chuyên biệt hơn** (more specialized workers): **mỗi loại công việc có một loại worker riêng**.

Nói cách khác, ta **tăng lực lượng lao động** từ **1 lên 100, 1.000**, hoặc bao nhiêu tùy khối lượng công việc.

```
   Monolith (anti-pattern)              Decentralized
   ┌─────────────────────┐        ┌────┐ ┌────┐ ┌────┐   ← worker loại A (nhiều)
   │  1 thành phần làm   │  ───►  ├────┤ ├────┤ ├────┤   ← worker loại B (nhiều)
   │  MỌI việc, MỌI tải  │        ├────┤ ├────┤ ├────┤   ← worker loại C (nhiều)
   └─────────────────────┘        └────┘ └────┘ └────┘
```

> 💡 **Decentralization:** không có thành phần nào chịu trách nhiệm cho tất cả. Có **nhiều thành phần, thuộc nhiều loại khác nhau**, và **nhiều thành phần cùng loại** cùng làm một việc.

---

## 2. Independence (tính độc lập)

### Vì sao cần?

- Decentralization cho ta **rất nhiều worker**.
- Nhưng **nhiều worker chỉ có lợi khi chúng làm việc độc lập được**.

### Vấn đề: coordinator trở thành nút thắt cổ chai

Giả sử có nhiều worker, nhưng chúng **cần một coordinator (bộ điều phối)** để phối hợp công việc. Sự phối hợp này cần thiết vì:
- Có **dữ liệu dùng chung (shared data)** mà tất cả worker đều sửa.
- Hoặc có **tài nguyên dùng chung (shared resource)** khác như **file**, **database server**, hay server nào đó cần được truy cập hoặc **thay đổi trạng thái**, và việc thay đổi trạng thái đó **cần được phối hợp**.

👉 Khi đó **coordinator cuối cùng trở thành bottleneck (nút thắt cổ chai)**.

### Ví dụ minh họa

| Số worker | Tải trên coordinator |
|---|---|
| 100 worker | X |
| 1.000 worker | **~10X**, vì cả 1.000 worker đều đẩy việc điều phối cho một coordinator |

- **Tăng tải lên worker thì tải lên coordinator cũng tăng theo.**
- Đến một lúc, **coordinator không chịu nổi tải**.
- **Hệ thống thất bại**, vì **không scale được coordinator**.

```
   Worker ─┐
   Worker ─┤
   Worker ─┼──► [ Coordinator ] ← bottleneck: tải tăng theo số worker
   Worker ─┤
   ...    ─┘
```

### Giải pháp

- Làm cho các worker **làm việc độc lập**, hoặc **giảm tối thiểu nhu cầu phối hợp** (minimize coordination).
- Khi **độc lập giữa các worker càng tăng**, hệ thống **làm được nhiều việc hơn theo cách scale tốt hơn**.

> 💡 **Independence:** các worker càng ít phụ thuộc vào coordinator hoặc tài nguyên chung, hệ thống càng scale tốt.

> 🔗 **Liên hệ với phần Performance:** điều này khớp với **Amdahl's Law** và **USL**. Phần phải phối hợp hoặc tuần tự (serial, coherence) chính là thứ giới hạn throughput khi tăng số worker.

---

## 3. Hai nguyên tắc đi cùng nhau

| Nguyên tắc | Ý nghĩa | Chống lại |
|---|---|---|
| **Decentralization** | Nhiều worker, chuyên biệt theo loại công việc | **Monolith**: một thành phần làm tất cả |
| **Independence** | Worker làm việc độc lập, ít cần phối hợp | **Coordinator bottleneck**: tài nguyên hoặc dữ liệu dùng chung |

- Hai nguyên tắc này **luôn đi cùng nhau (go hand in hand)**.
- Khi học các cách scale hệ thống ở những bài sau, ta sẽ thấy mình **luôn cố gắng**:
  - **phi tập trung hóa** hệ thống;
  - làm cho các worker **ngày càng độc lập hơn**.

> 💡 **Ý chính:** Scalability = **Decentralization** (thêm nhiều worker chuyên biệt) + **Independence** (worker không phụ thuộc vào coordinator chung). Thiếu independence thì thêm worker bao nhiêu cũng bị coordinator chặn lại.
