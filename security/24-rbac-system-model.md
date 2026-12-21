# Bài 24: Áp dụng RBAC vào hệ thống ví dụ

> Tiếp nối [bài 23: Role-Based Access Control](23-role-based-access-control.md). Giờ ta **cài đặt mô hình RBAC** cho chính hệ thống e-commerce đã bàn suốt khóa học: web app, gateway, các service Order, Catalog, Inventory, cùng database, cache, message queue.

---

## 1. Toàn cảnh mô hình

```
  USERS            USER GROUPS            ROLES                  PERMISSIONS                 RESOURCES (services)
  ─────            ───────────            ─────                  ───────────                 ────────────────────
  Alice ─┐
         ├──► Customer Group ───────► Customer Role ───┬──► Read Catalog ─────────────► Catalog Service (R)
  Bob   ─┘                       ┌──►                  └──► CRUD Order ───────────────► Order Service (CRUD)
                                 │
  Carol ─┐                       │ (dùng lại Customer Role)
         ├──► Support Group ─────┤
  David ─┘                       └──► Support Role ──────► Read Inventory ───────────► Inventory Service (R)

  Eve ───────► Inventory Mgr ────────► Inventory Manager ┬─► CRUD Catalog ────────────► Catalog Service (CRUD)
               Group                   Role              └─► CRUD Inventory ──────────► Inventory Service (CRUD)
```

Chuỗi liên kết giống [bài 23](23-role-based-access-control.md): **User → Group → Business Role → Permission → Resource**.
- **Resource** có thể là **tài nguyên nghiệp vụ**, tức các service cung cấp chức năng nghiệp vụ.
- Hoặc là **tài nguyên không có chức năng nghiệp vụ** nhưng **vẫn cần bảo vệ truy cập**, tức **system resources** (mục 5).

---

## 2. Users → Groups

| User | Là ai | Group |
|---|---|---|
| **Alice**, **Bob** | Khách hàng | **Customer Group** |
| **Carol**, **David** | Nhân viên chăm sóc khách hàng | **Support Group** |
| **Eve** | Quản lý kho | **Inventory Manager Group** |

**Vì sao dùng group?** Để **quản lý user dễ dàng**.
> Ví dụ: có **nhân viên support mới**, chỉ cần **thêm người đó vào Support Group**. Họ **tự động** có **mọi role** đã gán cho Support Group, không phải cấp quyền từng cái.

---

## 3. Groups → Roles: **dùng lại role**

Ta **không gán permission trực tiếp** cho group hay user. Ta tạo **role ở giữa** và gán permission cho role.

**Lợi ích:** role có thể **tái sử dụng**. Ví dụ, **Support Group có 2 role**:

```
  Support Group ──┬──► Customer Role   →  làm được mọi việc của một khách hàng
                  └──► Support Role    →  + những việc CHỈ support mới làm được
```

→ **Customer Role** được **dùng lại** cho **cả** Customer Group **lẫn** Support Group.

---

## 4. Roles → Permissions → Services

| Role | Permission | Service | Thao tác được phép |
|---|---|---|---|
| **Customer** | Read Catalog | Catalog Service | **R** (chỉ đọc) |
| **Customer** | CRUD Order | Order Service | **C R U D** |
| **Support** | Read Inventory | Inventory Service | **R**: xem hàng còn không, đơn có giao được không… |
| **Inventory Manager** | CRUD Catalog | Catalog Service | **C R U D** |
| **Inventory Manager** | CRUD Inventory | Inventory Service | **C R U D** |

> **CRUD** = **C**reate, **R**ead, **U**pdate, **D**elete.

**Một permission cho biết 2 điều:**

```
        Permission "Read Inventory"
                 │
     ┌───────────┴────────────┐
     ▼                        ▼
  ① Service nào?          ② Thao tác nào?
  Inventory Service       chỉ READ
                          (không Create / Update / Delete)
```

### Ma trận quyền tổng hợp (user → service)

| User | Catalog | Order | Inventory |
|---|---|---|---|
| Alice, Bob (Customer) | R | CRUD | – |
| Carol, David (Customer + Support) | R | CRUD | R |
| Eve (Inventory Manager) | **CRUD** | – | **CRUD** |

---

## 5. Còn Web App và Gateway thì sao?

**Không** tạo permission nào cho **web application** và **gateway service**, vì:
- **Role nào cũng phải dùng được** hai thành phần này để **đi tới các business service**.
- Các role ở đây là **business role**. Chúng **cho phép hoặc cấm** thao tác trên **business service**.
- → **Không cần** tạo role cho web app/gateway, **trừ khi có use case** cụ thể.

```
  Mọi user đã đăng nhập ──► Web App ──► Gateway ──► [ kiểm tra permission tại đây ]
                            (không cần     (không cần    Order / Catalog / Inventory
                             role riêng)    role riêng)
```

> **📝 Bổ sung, ngoài bài giảng:** "không cần role" **không** có nghĩa là "không cần xác thực". Web app và gateway vẫn yêu cầu **token hợp lệ** (authentication, [bài 21](21-stateless-authentication.md), [bài 22](22-single-sign-on-stateless.md)). Chúng chỉ **không kiểm tra permission nghiệp vụ**. Một số trang hoặc API **công khai** (xem danh mục sản phẩm khi chưa đăng nhập) có thể cho cả khách vãng lai.

---

## 6. System Resources: phân quyền theo **service**, không theo **user**

```
       ┌──────────────┐   credentials   ┌────────────────┐
       │ Order Service│ ──────────────► │  Order DB      │
       └──────────────┘                 └────────────────┘
       ┌──────────────┐   credentials   ┌────────────────┐
       │Catalog Svc   │ ──────────────► │  Cache         │
       └──────────────┘                 └────────────────┘
       ┌──────────────┐   credentials   ┌────────────────┐
       │Inventory Svc │ ──────────────► │  Message Queue │
       └──────────────┘                 └────────────────┘
   "Service này có credentials để truy cập tài nguyên đó không?"
     (KHÔNG quan tâm user nào đang gửi request)
```

- **System resources** gồm **database, cache, message queue**.
- Quyền truy cập chúng **không gắn với user** hay **user role**.
- Quyền được **gắn với từng service**: câu hỏi là **"service này có credentials để truy cập tài nguyên hệ thống đó không?"**

| | Business resources | System resources |
|---|---|---|
| Ví dụ | Order, Catalog, Inventory Service | Database, Cache, Message Queue |
| Quyền gắn với | **User** (qua group → role → permission) | **Service** (credentials của service) |
| Câu hỏi kiểm tra | "User có permission thao tác này không?" | "Service có credentials truy cập tài nguyên này không?" |

> **📝 Bổ sung, ngoài bài giảng: quản lý credentials cho service**
> - **Mỗi service một tài khoản riêng** (service account), với **quyền tối thiểu**. Ví dụ:
>   - Order Service chỉ có quyền trên schema `ORDERS`, không đọc được bảng `USERS`.
>   - Report Service chỉ có quyền **SELECT**.
> - **Không hard-code** password DB trong code hay file cấu hình trong Git. Dùng **secrets manager** như HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, Kubernetes Secrets (nên mã hóa), và **xoay vòng (rotate)** định kỳ.
> - Tốt hơn nữa là **không dùng password**, mà dùng **workload identity**:
>   - **IAM role** gắn vào máy hoặc pod (AWS IRSA, Azure Managed Identity, GCP Workload Identity).
>   - **mTLS** với danh tính service (**SPIFFE/SPIRE**, service mesh, xem [bài 12](12-tls-termination-in-practice.md)).
> - Kết hợp với **firewall zones** ([bài 14](14-firewall-network-zones.md)): DB chỉ nhận kết nối từ subnet services. Đây là **hai lớp bảo vệ độc lập**: **mạng** và **credentials**.

> **📝 Bổ sung, ngoài bài giảng: những điểm cần lưu ý trong mô hình này**
> - **"CRUD Order" cho khách hàng** phải hiểu là **CRUD trên đơn hàng của chính mình**. RBAC chỉ trả lời "được gọi Order Service không". Việc "Alice **không được** xem đơn của Bob" phải kiểm tra **theo quyền sở hữu dữ liệu** trong service (ownership check, chống **IDOR**, xem [bài 23](23-role-based-access-control.md)).
> - Tương tự, **Support** có Customer Role, nhưng thao tác **thay khách** (xem hoặc sửa đơn của khách khác) cần quyền **riêng** và **ghi audit log**, không nên dựa vào Customer Role.
> - **Eve** không thuộc Customer Group nên **không** có quyền trên Order Service. Đây là **least privilege** đúng nghĩa: quản lý kho không cần đụng tới đơn hàng.

---

## 💡 Ý chính

> - Áp dụng RBAC vào hệ thống: **User → Group → Business Role → Permission → Resource**.
> - **Groups:**
>   - Customer: Alice, Bob.
>   - Support: Carol, David.
>   - Inventory Manager: Eve.
>   - Người mới chỉ cần **thêm vào group** là có đủ role.
> - **Role ở giữa** giúp **tái sử dụng**. Support Group có **Customer Role + Support Role**.
> - **Permissions:**
>   - Customer: Read Catalog, CRUD Order.
>   - Support: Read Inventory.
>   - Inventory Manager: CRUD Catalog, CRUD Inventory.
>   - Mỗi permission xác định **service nào** và **thao tác nào**.
> - **Web app và gateway** không cần permission. Mọi business role đều phải đi qua chúng để tới business service.
> - **System resources** (DB, cache, message queue): quyền truy cập gắn với **service** ("service có credentials không"), **không** gắn với user.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "**Let's have** a new user joins customer support group" | **Let's say** a new user joins the customer support group | Nghe nhầm |
| "all the roles that **were, that are** assigned to support groups" | all the roles **that are** assigned to the support group | Giảng viên tự sửa |
| "we have **used, reused** this customer role" | we have **reused** this customer role | Giảng viên tự sửa |
| "support role has got **inventory permission**" | support role has got **read inventory** permission | Thiếu "read" (giảng viên nói rõ ở đoạn sau) |
| "these databases, **cash** and message queue" | databases, **cache** and message queue | Nghe nhầm cache → cash |
| "Does that service **has** credentials" | Does that service **have** credentials | Sai ngữ pháp |
| "Actually, access to these system resources **are** not tied" | access … **is** not tied | Sai ngữ pháp |
