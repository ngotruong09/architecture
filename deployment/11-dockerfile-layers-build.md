# Bài 11: Dockerfile, layer và quá trình build image

> **Docker container rất quan trọng** với khóa học, nên giờ xem kỹ hơn **cách tạo Docker container**. Điều này hé lộ một **tính chất quan trọng** của container: **có thể quản lý phiên bản (version control) các chỉ dẫn tạo image**.

---

## 1. Dockerfile ≈ shell script cài đặt

Như đã nói ở [bài 10](10-containers-vs-virtual-machines.md), để tạo **Docker image** (container image), ta cung cấp **một tập chỉ dẫn**. Đó là **Dockerfile**.

- Dockerfile **rất giống shell script** cài đặt toàn bộ ở [bài 07](07-scripted-deployment-idempotency.md). Ta chỉ **chuyển các lệnh shell thành lệnh Docker**:

| Muốn làm | Shell script | Dockerfile |
|---|---|---|
| Chạy một lệnh | `apt-get install ...` | **`RUN`** `apt-get install ...` |
| Copy file | `cp src dest` | **`COPY`** `src dest` |

- Các lệnh **rất giống lệnh Linux/Unix** nhưng **có khác biệt nhỏ**, cần **chú ý** khi viết Dockerfile.
- **Về khái niệm**, cài đặt bằng **shell script** và bằng **Dockerfile** **gần như giống nhau**.

### Dockerfile ví dụ *(dựng lại theo slide, đã sửa lỗi slide)*

```dockerfile
# Base image (không ghi version → "latest")
FROM ubuntu
# → LAYER 1: cài JDK
RUN apt-get update && apt-get install -y openjdk-17-jdk
# → LAYER 2: cài Jetty  (slide THIẾU chữ RUN ở dòng này)
RUN apt-get install -y jetty9
# → LAYER 3: thêm ứng dụng
COPY myapp.war /var/lib/jetty9/webapps/
# Metadata: không tăng kích thước image
EXPOSE 8080
CMD ["/usr/share/jetty9/bin/jetty.sh", "run"]
```
> *(Lưu ý cú pháp: Dockerfile chỉ cho phép comment trên **dòng riêng** bắt đầu bằng `#`, không đặt comment ở cuối dòng lệnh.)*

---

## 2. Điều gì xảy ra khi chạy `docker build`?

```
  Docker Registry (vd: Docker Hub)
        │ ① tải image "ubuntu:latest"
        ▼
  ┌───────────────────────────┐
  │ BASE IMAGE: ubuntu        │  FROM ubuntu
  └─────────────┬─────────────┘
                ▼ ② RUN ... install openjdk  → image mới
  ┌───────────────────────────┐
  │ LAYER 1: + JDK            │
  └─────────────┬─────────────┘
                ▼ ③ RUN ... install jetty   → image mới
  ┌───────────────────────────┐
  │ LAYER 2: + Jetty          │
  └─────────────┬─────────────┘
                ▼ ④ COPY myapp.war          → image mới
  ┌───────────────────────────┐
  │ LAYER 3: + myapp.war      │
  └─────────────┬─────────────┘
                ▼ ⑤ EXPOSE, CMD …           → image ID mới, KHÔNG tăng kích thước
  ┌───────────────────────────┐
  │ FINAL IMAGE               │  = Docker container image
  └───────────────────────────┘
```

| Bước | Diễn giải |
|---|---|
| **① Base image** | Chọn **Ubuntu** (một bản phân phối Linux). **Không ghi phiên bản**, nên Docker **tải bản mới nhất** (`latest`) từ **Docker registry**. Đây là **điểm xuất phát** |
| **② Cài JDK** | Trên base image, **cài JDK**, tạo ra **một image mới**, gọi là **layer 1** |
| **③ Cài Jetty** | Cài web container **Jetty**, tạo ra **layer 2** |
| **Quy tắc** | **Mỗi lệnh thêm nội dung** vào image sẽ tạo ra **một image mới (layer)** |
| **Lệnh khác** | Có những lệnh **không tăng kích thước** image nhưng **tạo image ID mới** |
| **Kết thúc** | Chạy hết các lệnh thì có **image cuối cùng**, gọi là **Docker container image** |

---

## 3. Build lại hiệu quả nhờ **layer cache**

**Tình huống:** muốn **thay đổi** một lệnh, ví dụ cài **phiên bản web container khác**, hoặc thứ khác thay cho Jetty.

```
  Dockerfile sửa dòng 3 (Jetty)           docker build lần 2
  ─────────────────────────────           ──────────────────
  FROM ubuntu                    ──►  ✅ CACHED (đã có trên máy, không tải lại)
  RUN install openjdk            ──►  ✅ CACHED → dùng lại LAYER 1
  RUN install jetty  ✏️ ĐÃ SỬA    ──►  🔨 build lại từ đây (bắt đầu từ LAYER 1)
  COPY myapp.war                 ──►  🔨 build lại (vì nằm SAU lệnh bị sửa)
  CMD ...                        ──►  🔨 build lại
```

- Sửa xong, chạy **build lại**. Docker sẽ **bỏ qua** các bước **trước** chỗ sửa.
- Docker **biết** thay đổi bắt đầu từ **lệnh nào**, nên chỉ cần **bắt đầu từ layer ngay trước đó**, tức **layer 1**.
- Layer 1 **đã có sẵn trên máy**, **không cần tải lại**. Từ đó Docker build **tiếp tục đi tới**.
- → Tạo Docker image **dễ dàng và hiệu quả**.

---

## 4. Lợi thế lớn nhất: **Dockerfile đưa được vào version control**

| | **VM image** | **Container image (Dockerfile)** |
|---|---|---|
| Biết image chứa gì? | **Rất khó**: là "dump" của một máy, không rõ ai đã cài gì | **Biết chính xác**: đọc Dockerfile là thấy |
| Version control | Không thực tế (file nhị phân hàng GB) | ✅ Dockerfile là **file văn bản**, đưa vào **Git** |
| Sửa một phần | Phải làm lại máy và chụp lại image | **Sửa một dòng**, build lại, và **tái sử dụng** các layer trước |

**Hai lợi ích:**
1. **Version control:** ai đọc file cũng **biết chính xác** những gì đã vào image. Với **VM image** thì **rất khó** biết điều này.
2. **Không phải làm lại từ đầu:** khi chỉ **sửa ở giữa**, Docker **tự động** **tái sử dụng** các image (layer) trước đó.

---

## 5. Chạy container

```
  [Docker image] ──copy──► bất kỳ host nào có Docker runtime
                                 │
                                 ▼  docker run myapp:1.0
                           ┌─────────────┐
                           │ CONTAINER   │  "máy ảo rất nhẹ"
                           └─────────────┘
```

- Image xong thì có thể **copy tới bất kỳ đâu** đã **cài Docker runtime**.
- Trên host đó, chạy lệnh **`docker run`** (hoặc `docker start`) để **khởi động container**.
- Container giống **máy ảo**, nhưng là **máy ảo rất nhẹ** ([bài 10](10-containers-vs-virtual-machines.md): cùng ý tưởng, nhưng dùng chung kernel host).

---

> **📝 Bổ sung, ngoài bài giảng: `docker run` và `docker start`**
> - **`docker run <image>`**: **tạo** container mới **từ image** rồi **khởi động** nó. Đây là lệnh dùng ở đây.
> - **`docker start <container>`**: khởi động lại **một container đã có** (đã tạo trước, đang dừng). Lệnh này **không** nhận image.
> - Quy trình điển hình:
>   ```bash
>   docker build -t registry.example.com/shop/webapp:1.0.0 .    # build từ Dockerfile
>   docker push  registry.example.com/shop/webapp:1.0.0         # đẩy lên registry
>   docker run -d -p 8080:8080 registry.example.com/shop/webapp:1.0.0   # chạy trên host khác
>   ```
>   Thực tế image được chuyển qua **registry** (Docker Hub, Harbor, ECR, ACR, GitLab Registry…), không copy tay.

> **📝 Bổ sung, ngoài bài giảng: viết Dockerfile tốt**
>
> | Thực hành | Lý do |
> |---|---|
> | **Ghi rõ phiên bản base image** (`FROM ubuntu:24.04`, hoặc tốt hơn là **digest** `@sha256:…`) | `FROM ubuntu` = `latest`, **thay đổi theo thời gian**, nên build hôm nay và tháng sau ra **image khác nhau**. Dockerfile trong Git **không tự đảm bảo** tái tạo được |
> | `apt-get update && apt-get install` **trong cùng một `RUN`**, rồi xóa `/var/lib/apt/lists/*` | Tránh dùng **cache danh sách gói cũ**, giảm kích thước |
> | **Lệnh ít thay đổi đặt trước, hay thay đổi đặt sau** | Sửa lệnh N thì **lệnh N và mọi lệnh sau** phải build lại. Đặt `COPY` mã nguồn **cuối cùng** để tận dụng cache |
> | **Multi-stage build** | Stage 1 dùng **JDK + Maven** để build. Stage 2 chỉ chứa **JRE + file JAR**. Image chạy **nhỏ hơn nhiều**, không mang theo công cụ build |
> | **Image nền tối giản** (`eclipse-temurin:17-jre`, `alpine`, **distroless**) | Nhỏ, khởi động nhanh, **ít lỗ hổng** |
> | **Chạy bằng user không phải root** (`USER app`) | Giảm hậu quả nếu container bị chiếm quyền |
> | **Không đưa secret vào image** | Layer lưu **vĩnh viễn**: xóa ở layer sau thì file **vẫn còn** ở layer trước. Truyền secret lúc chạy (biến môi trường, secret mount) |
> | **`.dockerignore`** | Không đưa `.git`, file build tạm, file cấu hình cục bộ vào image |
> | **Quét lỗ hổng** (Trivy, Grype) và tạo **SBOM** | Biết image chứa gói nào, có CVE nào |
>
> Ví dụ **multi-stage** cho ứng dụng Spring Boot:
> ```dockerfile
> # Stage 1: build
> FROM maven:3.9-eclipse-temurin-17 AS build
> WORKDIR /src
> COPY pom.xml .
> # Layer phụ thuộc: cache được nếu pom.xml không đổi
> RUN mvn -q dependency:go-offline
> COPY src ./src
> RUN mvn -q package -DskipTests
>
> # Stage 2: runtime
> FROM eclipse-temurin:17-jre
> RUN useradd -r app
> USER app
> COPY --from=build /src/target/app.jar /app/app.jar
> EXPOSE 8080
> ENTRYPOINT ["java", "-jar", "/app/app.jar"]
> ```
>
> **Về layer:**
> - Chỉ **`RUN`, `COPY`, `ADD`** tạo **layer dữ liệu**. Các lệnh `ENV`, `EXPOSE`, `CMD`, `LABEL`… chỉ thay đổi **metadata**, đúng như giảng viên nói.
> - Layer được **chia sẻ** giữa các image: 10 image cùng base `eclipse-temurin:17-jre` thì base chỉ **lưu và tải một lần**.
> - Từ Docker 23, trình build mặc định là **BuildKit**: build song song, cache tốt hơn, hỗ trợ secret mount.

---

## 💡 Ý chính

> - **Dockerfile** là tập **chỉ dẫn** tạo image, **giống shell script** cài đặt. Lệnh shell trở thành lệnh Docker: **`RUN`** (chạy lệnh), **`COPY`** (copy file).
> - **Quá trình build:**
>   - **`FROM ubuntu`**: tải **base image** từ **Docker registry** (không ghi version thì lấy **latest**).
>   - **Mỗi lệnh thêm nội dung** (cài JDK, cài Jetty…) tạo ra **một layer / image mới**.
>   - Một số lệnh **không tăng kích thước** nhưng tạo **image ID mới**.
>   - Hết lệnh thì có **image cuối cùng**.
> - **Sửa một lệnh rồi build lại:** Docker **bỏ qua** các bước trước, **tái sử dụng** layer có sẵn, và chỉ build từ chỗ thay đổi. Nhờ vậy **nhanh và hiệu quả**.
> - **Lợi thế lớn nhất:** Dockerfile **đưa vào version control**, nên **biết chính xác** image chứa gì. Điều này **rất khó** với VM image.
> - Image xong thì copy tới host có Docker runtime, chạy **`docker run`** để có **container**, một "**máy ảo rất nhẹ**".

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**As** Docker containers are important for us. **So** we will look into…" | **As** Docker containers are important for us, we will look into… | Câu bị tách sai |
| "and that we will **call us** Docker container image" | and that we will **call the** Docker container image | Nghe nhầm |
| "will **result into** a new image" / "**result into** a creation of new image ID" | **result in** | Sai giới từ (2 lần) |
| "**which is called as** layer one" | **which is called** layer one | Thừa "as" |
| (slide) dòng `apt-get install` cho Jetty **thiếu `RUN`** | `RUN apt-get install …` | **Lỗi trên slide**, giảng viên đã tự chỉ ra |
| "we need to issue **Docker start or Docker run** command" | **`docker run`** (tạo + khởi động từ image) | `docker start` chỉ dùng cho container **đã tồn tại** (xem bổ sung) |
| "this container will be **exactly like** a virtual machine" | (giữ nguyên) | Chỉ giống về ý tưởng, xem [bài 10](10-containers-vs-virtual-machines.md) |
