# Bài 07: Tự động hóa deploy bằng script và công cụ DevOps (Idempotency)

> Bước **đơn giản hóa đầu tiên** cho các vấn đề ở [bài 06](06-single-component-deployment.md): việc deploy thủ công thì dễ sai, tốn thời gian và lặp lại. Cách giải quyết đầu tiên là **viết script** để cài đặt tự động.

---

## 1. Dùng script (Perl, shell…)

Script có thể là **bất kỳ loại nào**, như **Perl** hay **shell script**. Ở đây dùng **shell script**.

### Script ví dụ *(dựng lại theo mô tả trong bài giảng)*

```bash
#!/bin/bash
# ① Cài JDK
sudo apt-get install -y openjdk-17-jdk

# ② Cài web container Jetty
wget https://<mirror>/jetty-home-<version>.tar.gz
tar -xzf jetty-home-<version>.tar.gz -C /opt/
mkdir /opt/jetty-base/webapps

# ③ Copy file WAR từ vị trí staging sang thư mục WAR của Jetty
cp /staging/myapp.war /opt/jetty-base/webapps/

# ④ (Tùy chọn) Khởi động JVM / chạy web container
cd /opt/jetty-base && java -jar /opt/jetty-home-<version>/start.jar &
```

| Bước | Việc làm |
|---|---|
| ① | Cài **JDK** |
| ② | Cài web container **Jetty** |
| ③ | **Copy file WAR** từ **vị trí staging** sang **thư mục WAR của Jetty** |
| ④ | **Tùy chọn:** khởi động **JVM** / chạy web container nếu cần |

### Cải thiện so với làm tay

| Vấn đề ([bài 06](06-single-component-deployment.md)) | Script giúp gì |
|---|---|
| Dễ sai sót | **Tự động** nên **ít lỗi hơn**, quy trình **tin cậy hơn** |
| Lặp đi lặp lại | **Lặp lại dễ dàng** bao nhiêu lần cũng được |
| Tốn thời gian | **Tiết kiệm thời gian** |

→ **Cải thiện** đáng kể so với tình trạng ban đầu khi **chưa có tự động hóa**.

---

## 2. Tốt hơn nữa: dùng **Chef, Ansible, Puppet**

Với loại tự động hóa này, **thường nên dùng** công cụ như **Chef, Ansible, Puppet** ([bài 05](05-devops-automation-tools.md)). Chúng mang lại **3 lợi ích**:

### Lợi ích ①: **Idempotency** (tính lũy đẳng)

> **Idempotent** = chạy **một lần hay nhiều lần** đều cho **cùng kết quả**, và **không gây lỗi** khi chạy lại.

**Ví dụ vấn đề với shell script:**

```
  Lần chạy 1:  ① cài JDK ✅  →  ② mkdir /opt/jetty-base/webapps ✅  →  ③ tải file ... 💥 MẤT MẠNG / MÁY SẬP
                                                                         │
  Lần chạy 2 (chạy lại script từ đầu):                                    │
               ① cài JDK ✅  →  ② mkdir /opt/jetty-base/webapps ❌ LỖI: "File exists"
                                  (thư mục ĐÃ được tạo ở lần 1)
```

- Script cần **tạo một thư mục**. Đang chạy thì **bị lỗi giữa chừng**, ví dụ **mất kết nối Internet** hay **máy sập**.
- Muốn **chạy lại** quy trình. Script **lại cố tạo thư mục** đã tạo trước đó, nên **báo lỗi**.
- → Cần **lệnh idempotent**, và đây là thứ **Chef, Ansible hỗ trợ dễ dàng**.

```bash
# Shell: phải tự lo idempotency cho TỪNG lệnh
mkdir -p /opt/jetty-base/webapps          # -p: đã tồn tại thì không báo lỗi
[ -f /opt/jetty-base/webapps/myapp.war ] || cp /staging/myapp.war /opt/jetty-base/webapps/
```

### Lợi ích ②: **Declarative** thay vì **Imperative**

| | **Imperative** (shell script) | **Declarative** (Chef, Ansible…) |
|---|---|---|
| Mô tả | **"Làm gì"**: từng lệnh, theo thứ tự | **"Muốn trạng thái gì"**: thư mục phải tồn tại, gói phải được cài |
| Chạy lại | Tự xử lý từng trường hợp | Công cụ **tự kiểm tra trạng thái hiện tại** và chỉ làm phần còn thiếu |
| Độ dễ viết | Khó hơn | **Dễ hơn** |

Ví dụ **Ansible playbook** tương đương *(bổ sung)*:

```yaml
- hosts: webservers
  become: true
  tasks:
    - name: JDK được cài
      apt: { name: openjdk-17-jdk, state: present }

    - name: Thư mục webapps tồn tại
      file: { path: /opt/jetty-base/webapps, state: directory }   # chạy lại không lỗi

    - name: File WAR có mặt
      copy: { src: /staging/myapp.war, dest: /opt/jetty-base/webapps/myapp.war }

    - name: Jetty đang chạy
      service: { name: jetty, state: started }
```

→ Mỗi task mô tả **trạng thái mong muốn** (`present`, `directory`, `started`). Chạy lại **bao nhiêu lần cũng an toàn**. Task nào **đã đạt** sẽ báo `ok` và **bỏ qua**.

### Lợi ích ③: **Thực thi trên máy từ xa**

Có thể chạy script/lệnh của các công cụ này **trên máy từ xa**, nhờ **agent** cài trên các máy đó.

```
            Máy điều khiển
           (Chef server / Puppet master / Ansible control node)
                      │
       ┌──────────────┼──────────────┬──────────────┐
       ▼              ▼              ▼              ▼
    Server 1       Server 2       Server 3   ...  Server N
    (agent)        (agent)        (agent)         (agent)
```

---

## 3. Khuyến nghị

> Với **dự án quy mô lớn**, thay vì viết shell script, **nên dùng một trong các công cụ DevOps** này để tự động hóa **quy trình deploy liên quan tới cài đặt phần mềm**.

| | Thủ công | Shell script | Chef / Ansible / Puppet |
|---|---|---|---|
| Sai sót | Nhiều | Ít hơn | Ít |
| Lặp lại | Khó | Dễ | Dễ |
| Chạy lại khi lỗi giữa chừng | — | ❌ Dễ lỗi | ✅ **Idempotent** |
| Phong cách | — | Imperative | **Declarative** |
| Nhiều máy từ xa | Rất khó | Phải tự lo (SSH loop) | ✅ Có sẵn |

**Bài tiếp theo:** **đơn giản hóa** quy trình này **hơn nữa**.

---

> **📝 Bổ sung, ngoài bài giảng: chính xác hóa vài điểm**
> - **Ansible không cần agent:** khác Chef và Puppet, Ansible chạy **agentless**, kết nối tới máy đích qua **SSH** (Linux) hoặc **WinRM** (Windows). Đây là một lý do khiến Ansible phổ biến.
> - **Idempotency không tự có:** module chuẩn của Ansible (`apt`, `file`, `copy`, `service`…) **idempotent sẵn**. Nhưng nếu dùng `shell`/`command` để chạy lệnh tùy ý thì **phải tự đảm bảo**, bằng `creates:`, `when:`, `changed_when:`.
> - **Vẫn còn giới hạn:** script hay Ansible vẫn **cài đặt trên từng máy, mỗi lần một ít**:
>   - Mỗi lần deploy vẫn **tải và cài lại**, nên **chậm**.
>   - Máy dù cùng playbook vẫn có thể **lệch nhau** (bản vá OS, repo gói thay đổi theo thời gian).
>   - Phụ thuộc **mạng** và **repo bên ngoài** lúc deploy.
>
>   → Hướng tiếp theo là **đóng gói sẵn mọi thứ vào một image** (VM image, rồi container image). Khi deploy chỉ **chạy image**, không cài gì nữa. Đó là chủ đề của các bài sau.
> - **Idempotency là khái niệm xuyên suốt:** đã gặp ở [reliability/35: Retries](../reliability/35-retries.md) (idempotency token cho API). Ở đây cùng ý tưởng: **làm lại không gây hại**.

---

## 💡 Ý chính

> - **Bước 1:** viết **script** (shell, Perl…) để cài đặt:
>   - cài **JDK**;
>   - cài **Jetty**;
>   - **copy WAR** từ staging vào thư mục của Jetty;
>   - (tùy chọn) **khởi động**.
>
>   Script giúp **ít lỗi hơn**, **lặp lại dễ**, **tiết kiệm thời gian**.
> - **Tốt hơn:** dùng **Chef, Ansible, Puppet**:
>   - **Idempotency**: chạy lại sau khi **lỗi giữa chừng** mà **không báo lỗi** (vd: không lỗi khi tạo thư mục đã tồn tại).
>   - **Declarative**: mô tả trạng thái mong muốn, **dễ viết hơn** cách imperative của shell script.
>   - **Thực thi từ xa** trên nhiều máy (qua agent).
> - **Dự án lớn: dùng công cụ DevOps thay cho shell script.** Bài sau sẽ đơn giản hóa **hơn nữa**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "somewhere it **fail**" | somewhere it **fails** | Sai ngữ pháp |
| "it will **result into** an error" | it will **result in** an error | Sai giới từ |
| "makes writing scripts **a little more easier**" | makes writing scripts **a little easier** | Thừa "more" |
| "we **can, we need** to have idempotent commands" | we **need** to have idempotent commands | Giảng viên tự sửa |
| "We can easily repeat this process **as many times**" | …as many times **as needed** | Thiếu vế so sánh |
| "by having their agents on those remote machines" | (giữ nguyên) | Đúng với Chef/Puppet. **Ansible không cần agent** (dùng SSH), xem bổ sung |
