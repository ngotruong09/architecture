# Bài 15: Cloud Storage cho dữ liệu tĩnh (static data)

> [Bài 14](14-web-front-end-on-cloud.md) đã điểm qua **cloud storage** (vd **AWS S3**). Bài này đi sâu hơn: hệ thống của ta có **những static data file nào**, **nên lưu ở đâu**, và **các tính năng của cloud storage** cho thấy vì sao đó là **chỗ đúng** để lưu static data.

---

## 1. Hệ thống cần lưu những static data file nào?

**Hệ thống đặt hàng online (online booking system)** đang bàn có **yêu cầu lưu static data file**:

| Loại file | Ví dụ / ngữ cảnh |
|---|---|
| **Ảnh sản phẩm** | User vào hệ thống **mua sản phẩm** → phải **hiển thị ảnh sản phẩm** |
| **Web content** | **File CSS**, **file JavaScript**, **một số file HTML tĩnh** |
| **Tài liệu** | **PDF**, **Word doc**, những file **user có thể upload và download** |

- **Câu hỏi**: lưu **tất cả các file này ở đâu**?
- **Câu trả lời** nằm ở **các tính năng của cloud storage**. Xem xong các tính năng, sẽ **rõ ràng** đây là **nơi đúng để lưu static data**.

---

## 2. Tổng quan các tính năng

```
                              CLOUD STORAGE
                                    │
 ┌──────────┬──────────┬────────────┼────────────┬─────────────┬────────────┬─────────────┐
 ▼          ▼          ▼            ▼            ▼             ▼            ▼             ▼
① Dung    ② Version ③ Access    ④ Low        ⑤ High       ⑥ Chia file  ⑦ High        ⑧ Static
 lượng      control    control     latency      throughput    lớn thành    availability  website
 vô hạn                (fine-      (key-value,  (replicate,   chunk        & reliability
                       grained)    không thư    đọc song                  (nhiều nơi,
                                   mục)         song)                      nhiều region)
```

---

## 3. Chi tiết từng tính năng

### ① Dung lượng gần như VÔ HẠN

- **Thực tế**, dung lượng trên cloud storage là **không giới hạn**.
- **Có phải trả tiền**, nhưng **chỉ trả cho phần dùng** (pay for what we use).

### ② Version control

- Ví dụ **upload một ảnh sản phẩm**, rồi phát hiện đó là **ảnh upload nhầm**.
- → Có thể **dễ dàng quay lại phiên bản trước**.
- Đây là **tính năng rất quan trọng**.

### ③ Access control

- Quyết định **user nào có quyền ghi (write)**, **user nào chỉ có quyền đọc (read)**.

| Đối tượng | Quyền |
|---|---|
| **Nhân viên công ty**, những người lo **upload ảnh** hay **sửa nội dung** trên cloud storage | **Đọc + ghi** (read/write) |
| **User của website** | **Chỉ đọc** (read) |

- → Kiểm soát truy cập **rất chi tiết (fine-grained)**.

### ④ Low latency: lưu dạng KEY-VALUE, không có cấu trúc thư mục

```
   FILE SYSTEM truyền thống                 CLOUD STORAGE
   /                                        ┌─────────────────────────┐
   ├── images/                              │ KEY            → VALUE  │
   │   └── products/                        │ product-1.jpg  → <data> │
   │       └── product-1.jpg                │ style.css      → <data> │
   └── css/                                 │ guide.pdf      → <data> │
       └── style.css                        └─────────────────────────┘
   overhead duyệt cấu trúc THƯ MỤC          KHÔNG có overhead thư mục
```

- File trên cloud storage **không lưu theo cấu trúc thư mục**.
- Chúng **giống dữ liệu dạng cặp key-value** hơn.
- → **Không có overhead của cấu trúc thư mục**, giúp **giảm latency đáng kể** khi nói tới **hệ thống quy mô lớn**.

### ⑤ High throughput: replicate trên nhiều server

```
   Server A        Server B        Server C        Server D        Server E
  ┌────────┐      ┌────────┐      ┌────────┐      ┌────────┐      ┌────────┐
  │ File 1 │      │ File 1 │      │ File 2 │      │ File 1 │      │ File 3 │
  │ File 2 │      │ File 3 │      │ File 3 │      │ File 2 │      │        │
  └────────┘      └────────┘      └────────┘      └────────┘      └────────┘
       ▲                               ▲               ▲
       │                               │               │
    User 1                          User 2          User 3     ◄── cả 3 cùng đọc FILE 2
                                                                   từ 3 máy KHÁC NHAU
                                                                   → đọc SONG SONG
```

- Đạt **high throughput** nhờ **file được replicate trên nhiều server**:
  - **File 1** replicate trên **3 server**,
  - **File 2** cũng replicate trên **3 server**,
  - **File 3** cũng replicate trên **3 server**.
- Việc này do **storage tự động kiểm soát**.
- **File nào có nhiều người đọc hơn** → nó sẽ được **replicate nhiều hơn nữa**.

**Lợi ích:**
- Giả sử **3 user** cùng muốn **đọc file 2**. File 2 **có ở 3 nơi**.
- Họ **không cần cùng vào một máy** để lấy file. Mỗi người **vào một máy khác nhau** và **đọc file đó song song**.
- → **Truy cập đọc song song**, **tăng throughput đọc**.

> Xem thêm: [latency và throughput](../system-performance/05-latency-and-throughput.md), [replication](../scalability/07-replication.md).

### ⑥ Chia file lớn thành chunk

```
   FILE LỚN ──► [chunk 1] [chunk 2] [chunk 3] [chunk 4]
                    │         │         │         │
                    └── ĐỌC SONG SONG ──┴─────────┘
                                 │
                                 ▼
                          GHÉP LẠI ──► trả cho user
```

- **File lớn** có thể **chia thành các chunk**.
- → **Đọc nhanh hơn**, vì có thể **đọc song song nhiều chunk**, rồi **ghép lại** và **trả cho user**.

### ⑦ High availability và reliability

```
   Server A sập ❌ (đang giữ File 1, File 2)
        │
        ├──► File 1, File 2 vẫn còn trên 2 máy khác ──► VẪN phục vụ được
        │
        └──► sau một thời gian: File 1, File 2 được REPLICATE sang server khác
             ──► khôi phục đủ số bản sao
```

- Giả sử **một máy sập**: **vẫn còn 2 máy nữa** đang phục vụ file đó.
- **Sau một thời gian**, các file mà server sập từng giữ (vd **file 1** và **file 2**) sẽ **được replicate sang các server khác**.
- → Đem lại **high availability** và **reliability**.

#### Mở rộng qua nhiều địa điểm

| Phạm vi lưu bản sao | Ví dụ |
|---|---|
| **Nhiều data center trong một thành phố** | Lưu một file ở **3 data center trong một thành phố** |
| **Quốc gia khác** | Lưu ở **một nước khác** |
| **Châu lục / region khác** | Lưu ở **một châu lục khác**, **một region khác hẳn** |

- Có **nhiều bản sao**, và có thể **mở rộng reliability / availability** bằng cách **đặt storage ở nhiều địa điểm**.
- → Đem lại **mức availability và reliability rất cao**.

> Xem thêm: [availability](../reliability/05-availability.md), [redundancy](../reliability/10-redundancy.md), [datacenter redundancy](../reliability/17-datacenter-redundancy.md).

### ⑧ Tạo static website

- Cloud storage **cũng dùng được để tạo static website**.
- Nếu website **không có dynamic content**, có thể **đặt toàn bộ static content lên cloud storage**, và thế là **đủ để tạo một static website**.
- **Không cần gì khác** ngoài cloud storage.

---

## 4. Tổng kết

| Tính năng | Lợi ích cho static data |
|---|---|
| **Dung lượng vô hạn** | Không lo hết chỗ, **trả theo mức dùng** |
| **Version control** | **Quay lại bản trước** khi upload nhầm |
| **Access control** | Nhân viên **đọc/ghi**, user website **chỉ đọc**, **fine-grained** |
| **Low latency** | Lưu **key-value**, **không overhead thư mục** |
| **High throughput** | **Replicate** trên nhiều server (file "nóng" replicate nhiều hơn) → **đọc song song** |
| **Chia chunk** | **Đọc song song** các chunk của file lớn |
| **HA & reliability** | Nhiều bản sao, **tự replicate lại** khi máy sập, có thể trải **nhiều data center / quốc gia / châu lục** |
| **Static website** | Website không có dynamic content → **chỉ cần cloud storage** |

> 🎯 → **Cloud storage** là **nơi đúng** để lưu **static data**: ảnh sản phẩm, CSS, JavaScript, HTML tĩnh, tài liệu PDF/Word.

---

> **📝 Bổ sung, ngoài bài giảng: nói chính xác hơn với AWS S3 (và tương đương)**
>
> | Bài giảng nói | Chi tiết thực tế |
> |---|---|
> | **Không có cấu trúc thư mục** | Đúng: object storage có **namespace phẳng** (bucket → key). Dấu `/` trong key như `images/products/1.jpg` **chỉ là prefix**, console hiển thị giống thư mục cho dễ nhìn |
> | **Low latency** | "Thấp" so với file system phân tán quy mô lớn. Nhưng mỗi request S3 vẫn có **độ trễ cỡ vài chục ms** (time-to-first-byte), **cao hơn đĩa local**. Muốn user nhận nhanh thì đặt **CDN** (CloudFront) phía trước. Cần độ trễ một chữ số ms thì có **S3 Express One Zone** |
> | **Replicate 3 bản, tự tăng bản sao cho file nóng** | AWS **không công bố** chi tiết nội bộ như vậy. Cam kết công khai: S3 Standard lưu dữ liệu trên **≥ 3 Availability Zone**, độ bền thiết kế **99.999999999% (11 số 9)**. Throughput **tự scale theo prefix**: tối thiểu **3.500 PUT** và **5.500 GET mỗi giây cho mỗi prefix** |
> | **Lưu ở nước / châu lục khác** | **Không tự động**: phải bật **Cross-Region Replication (CRR)** |
> | **Version control** | Phải **bật Versioning** cho bucket. Kết hợp **Lifecycle rules** để xóa bản cũ, tránh tốn tiền |
> | **Access control** | Dùng **IAM policy**, **bucket policy**, **Block Public Access**. Để **user upload/download trực tiếp** mà không lộ quyền, dùng **presigned URL** có hạn dùng |
> | **Chia file thành chunk** | Ghi: **Multipart Upload**. Đọc: **byte-range GET** (đọc song song từng đoạn) |
> | **Static website** | S3 có **static website hosting**, nhưng endpoint website **không hỗ trợ HTTPS** → thực tế dùng **CloudFront + S3** (kèm OAC) để có HTTPS, tên miền riêng và cache |
>
> **Thêm:**
> - Từ **12/2020**, S3 có **strong read-after-write consistency**: ghi xong đọc ngay thấy bản mới.
> - **Storage classes** (Standard, Intelligent-Tiering, Standard-IA, Glacier…) cho phép **giảm chi phí** với dữ liệu ít truy cập.
> - Tương đương: **Google Cloud Storage**, **Azure Blob Storage**; on-premises/tự host: **MinIO**, **Ceph (RGW)**, đều có **API tương thích S3**.

---

## 💡 Ý chính

> - Hệ thống cần lưu **static data file**: **ảnh sản phẩm**, **CSS, JavaScript, HTML tĩnh**, **tài liệu PDF/Word** mà user upload/download. Nơi lưu đúng là **cloud storage**, vì các tính năng sau:
> 1. **Dung lượng gần như vô hạn**, **trả theo mức dùng**.
> 2. **Version control**: upload nhầm thì **quay lại bản trước**.
> 3. **Access control fine-grained**: nhân viên **đọc/ghi**, user website **chỉ đọc**.
> 4. **Low latency**: lưu dạng **key-value**, **không có overhead cấu trúc thư mục**.
> 5. **High throughput**: file **replicate trên nhiều server** (vd 3), file **nhiều người đọc** thì **replicate nhiều hơn**. User **đọc song song** từ các máy khác nhau.
> 6. **File lớn chia thành chunk**, **đọc song song** rồi **ghép lại**.
> 7. **High availability & reliability**: một máy sập vẫn còn bản sao khác phục vụ, sau đó **tự replicate lại**. Có thể đặt bản sao ở **nhiều data center, quốc gia, châu lục / region**.
> 8. **Static website**: site không có dynamic content → **chỉ cần cloud storage**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "The **online booking system** that we have been discussing" | (giữ nguyên) | Các bài trước gọi là hệ thống **e-commerce**; ví dụ ngay sau ("buy products") cho thấy vẫn là cùng hệ thống |
| "The answer to that question lies in, **what are the features**" | lies in **what the features of cloud storage are** | Sai trật tự câu hỏi gián tiếp |
| "**which are the users who** can have write access" | **which users** can have write access | Văn nói |
| "in a very **fine grain** manner" | in a very **fine-grained** manner | Sai dạng từ |
| "**they are not stored on** a directory structure" | they are not stored **in** a directory structure | Sai giới từ |
| "**File three is replicated on, again on** three servers" | File three is **also** replicated on three servers | Nói vấp |
| "So **they all need not** go to the same machine" | They **do not all need to** go to the same machine | Văn nói |
| "read that particular file **parallelly**" / "we can **parallelly** read" | read … **in parallel** | "parallelly" không chuẩn |
| "**then combine those files and then give it** to a user" | then combine **the chunks** and give **the file** to the user | Dùng sai danh từ |
| "file one and **filed** two" | file one and **file** two | Nghe nhầm |
| "**So not only we can store it, let's say a file**" | **Not only can we store a file** in three data centers… | Sai đảo ngữ |
| "**We do not need any other thing other than** cloud storage" | We do not need **anything other than** cloud storage | Lặp "other" |
