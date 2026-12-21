# Bài 23: Role-Based Access Control (RBAC): Phân quyền theo vai trò

> Sau **authentication** (biết **bạn là ai**, các bài 17–22), giờ đến **authorization** (**bạn được làm gì**, xem [bài 16](16-authentication-vs-authorization.md)). Mục tiêu: cho phép người dùng **chỉ thực hiện đúng những chức năng** mà ta muốn cho phép.

**Câu hỏi:** quản lý **mối liên kết giữa người dùng và các chức năng** họ được dùng như thế nào? Câu trả lời là định nghĩa một **mô hình Role-Based Access Control (RBAC)** cho hệ thống.

---

## 1. Các thực thể trong mô hình RBAC

```
   PHÍA NGƯỜI DÙNG                                       PHÍA TÀI NGUYÊN

   User IDs ──gom vào──► User Groups                     Resources
   (alice, bob,          (Customers,                     (service functions,
    carol, ...)           Catalog Admins, ...)            APIs)

                          Permissions ──gom vào──► Roles
                          (xem catalog,             (CatalogViewer,
                           sửa sản phẩm, ...)        ProductEditor, ...)
```

| Thực thể | Là gì | Ghi chú |
|---|---|---|
| **User ID** | Thực thể **cần truy cập** hệ thống, được nhận diện bằng **ID** | ID được **xác thực** khi user đăng nhập |
| **User Group** | **Nhóm** các user ID | Để **thuận tiện quản trị**: gán quyền cho **ít nhóm** thay vì **rất nhiều user**. Một user có thể thuộc **nhiều nhóm** để nhận **nhiều bộ quyền** |
| **Permission** | **Chức năng / thao tác** mà user được thực hiện | Ví dụ: xem catalog, tạo sản phẩm |
| **Role** | **Tập hợp logic các permission** | Thường đại diện cho **vai trò nghiệp vụ** hoặc **persona**. Role là "nhóm" của permission, giống như Group là "nhóm" của user |
| **Resource** | Thứ cần được bảo vệ | Trong hệ thống cung cấp dịch vụ, đó là các **service function / API** |

---

## 2. Kết nối các thực thể

```
  ┌─────────┐   thuộc    ┌────────────┐  được gán  ┌────────┐  gồm    ┌──────────────┐  bảo vệ   ┌──────────┐
  │ User ID │──────────► │ User Group │──────────► │  Role  │───────► │  Permission  │──────────►│ Resource │
  └─────────┘   (N:N)    └────────────┘   (N:N)    └────────┘  (N:N)  └──────────────┘           │  (API)   │
                                                                                                └──────────┘
        ╳ tránh: gán Role trực tiếp cho User ID         (gánh nặng quản trị)
        ╳ tránh: gán Permission trực tiếp cho Group/User (gánh nặng quản trị)
```

1. **Gom User ID vào Group**.
2. **Gom Permission vào Role**.
3. **Gán Role cho User Group**. Đây là cách làm chuẩn.
   - **Tránh** gán role **trực tiếp cho user ID**, vì đó là **gánh nặng quản trị**.
   - **Có thể** gán permission trực tiếp cho group hoặc user ID, nhưng **cũng nên tránh** vì lý do tương tự.
4. **Role được gắn với resource**: resource **chỉ cho phép** những user **có role đó**.

Khi đã xây xong mô hình RBAC, ta dùng nó để **authorization**.

> **📝 Bổ sung, ngoài bài giảng: role gắn với resource hay permission gắn với resource?**
> Lời giảng nói "roles are assigned to resources", nhưng **ví dụ code** bên dưới lại gắn **permission** vào từng API, rồi **kiểm tra role có chứa permission đó không**. Cách trong code là cách **tốt hơn**:
> - **API khai báo permission** nó cần (ví dụ `catalog-viewer`). Permission ổn định, ít thay đổi.
> - **Role → permission** được cấu hình **bên ngoài code**. Thêm role mới, hoặc đổi quyền của role, **không phải sửa và deploy lại** code.
> - Nếu gắn **thẳng tên role** vào API (`@RolesAllowed("ADMIN")`) thì mỗi lần đổi chính sách phân quyền phải sửa code.

### Ví dụ cụ thể cho hệ thống e-commerce

```
  User IDs         Groups               Roles              Permissions           Resources (API)
  ────────         ──────               ─────              ───────────           ───────────────
  alice ─┐
  bob   ─┼──► Customers ───────────► Shopper ────────► catalog-viewer ──────► GET  /products
         │                                        └──► order-creator ───────► POST /orders
  carol ─┼──► Catalog Team ────────► Merchandiser ─┬─► catalog-viewer
         │                                         └─► product-editor ──────► PUT  /products
  dave  ─┘──► Customers + Catalog Team  (thuộc 2 nhóm → có quyền của cả 2 role)
```

---

## 3. Ví dụ code: RBAC trong Java REST API

> Giảng viên lưu ý:
> - **Không quen Java cũng không sao**. Chỉ cần hiểu sơ **HTTP container xử lý request thế nào**. **Nắm được khái niệm RBAC là đủ.**
> - Đây **không phải code hoàn chỉnh**, chỉ là **bản rút gọn** của những gì có trong hệ thống thật.

*(Code dưới đây được **dựng lại theo mô tả** trong bài giảng, theo phong cách JAX-RS / Jakarta REST.)*

### 3.1. Resource: gắn **permission** cho từng API bằng annotation `@Secured`

```java
@Path("/products")
public class ProductResource {

    @GET
    @Secured("catalog-viewer")          // ← permission cần có để gọi API này
    public List<Product> getProducts() { ... }

    @PUT
    @Secured("product-editor")          // ← permission cần có để gọi API này
    public Response createProduct(Product p) { ... }
}
```

- Có **2 resource** (2 HTTP API):
  - `getProducts()`: gọi bằng **HTTP GET**, gắn permission **`catalog-viewer`**.
  - `createProduct()`: gọi bằng **HTTP PUT**, gắn permission **`product-editor`**.
- Permission **chỉ là chuỗi ký tự (string token)**, được gắn vào hàm qua một **annotation tự định nghĩa tên `@Secured`**.
- Khi hàm được gọi, ta **đọc được giá trị** của annotation này.

### 3.2. Interceptor / Filter: kiểm tra **trước khi** API được gọi

Trong Java container, **trước khi** bất kỳ HTTP API nào được gọi, ta có thể chạy một **interceptor (filter)** để làm những việc cần làm trước.

```java
@Provider
public class AuthorizationFilter implements ContainerRequestFilter {

    @Context
    private ResourceInfo resourceInfo;   // biết request này sẽ gọi method nào

    @Override
    public void filter(ContainerRequestContext request) {
        // ① Lấy header Authorization từ HTTP request
        String authHeader = request.getHeaderString("Authorization");

        // ② Tách token ra:  "Bearer <token>"  →  "<token>"
        String token = authHeader.substring("Bearer ".length());

        // ③ Parse token, lấy thông tin phân quyền: ROLE của user
        String role = TokenParser.parse(token).getRole();

        // ④ Xác định method sắp được gọi, đọc giá trị @Secured → PERMISSION cần có
        Method method = resourceInfo.getResourceMethod();
        String requiredPermission = method.getAnnotation(Secured.class).value();

        // ⑤ Kiểm tra: role này có chứa permission đó không?
        if (!RoleRegistry.hasPermission(role, requiredPermission)) {
            request.abortWith(Response.status(Response.Status.FORBIDDEN).build());  // 403
        }
        // có quyền → request đi tiếp vào getProducts() / createProduct()
    }
}
```

### 3.3. Luồng xử lý

```
  HTTP request
  Authorization: Bearer <token>
         │
         ▼
  ┌──────────────────────────── AuthorizationFilter ────────────────────────────┐
  │ ① lấy header Authorization                                                  │
  │ ② tách token                                                                │
  │ ③ parse token → role = "Shopper"                                            │
  │ ④ method sắp gọi = createProduct() → @Secured = "product-editor"            │
  │ ⑤ Role "Shopper" có permission "product-editor"?                            │
  └──────────────────────────────────┬──────────────────────────────────────────┘
                     ┌───────────────┴───────────────┐
                     ▼ CÓ                            ▼ KHÔNG
           gọi createProduct() ✅               403 Forbidden ❌
```

Tóm lại, ta kiểm tra: **user có role không**, và **role đó có permission mà resource yêu cầu không**. Đó là cách **mô hình hóa RBAC** và dùng nó cho **authorization**.

> **📝 Bổ sung, ngoài bài giảng: hoàn thiện đoạn code cho thực tế**
> - Code rút gọn bỏ qua nhiều kiểm tra:
>   - **Không có header** hoặc **token sai/hết hạn** → **401**. Có token hợp lệ nhưng **thiếu quyền** → **403** ([bài 18](18-credential-transfer-methods.md), [bài 16](16-authentication-vs-authorization.md)).
>   - **Verify chữ ký token** trước khi tin role trong đó ([bài 21](21-stateless-authentication.md)).
>   - User có **nhiều role** (thuộc nhiều group), nên phải kiểm tra **bất kỳ role nào** có permission.
>   - API **quên gắn `@Secured`** thì phải **từ chối mặc định (deny by default)**, không được cho qua.
> - **Tạo mới** sản phẩm theo quy ước REST thường dùng **POST**. **PUT** dùng để tạo/thay thế tại một URI đã biết.
> - Trong **Spring Security** có sẵn tương đương: `@PreAuthorize("hasAuthority('product-editor')")`. Jakarta EE có `@RolesAllowed`.
> - **Token chứa role** thì quyền bị "đóng băng" tới khi token hết hạn. Nếu thu hồi role của user, họ vẫn còn quyền cho tới lúc token mới được cấp. Đây là một lý do nữa để token **ngắn hạn**.

---

> **📝 Bổ sung, ngoài bài giảng: nguyên tắc và giới hạn của RBAC**
> - **Least privilege** (đặc quyền tối thiểu): chỉ cấp đúng quyền cần thiết.
> - **Separation of duties** (tách biệt nhiệm vụ): ví dụ người **tạo** yêu cầu chi tiền không được tự **duyệt** nó. Điều này rất quan trọng trong ngành tài chính, bảo hiểm.
> - **Role explosion**: khi quy tắc phụ thuộc vào **ngữ cảnh** (chỉ sửa đơn của **chi nhánh mình**, chỉ duyệt hồ sơ **dưới 100 triệu**, chỉ trong **giờ hành chính**), RBAC thuần phải tạo **rất nhiều role**. Lúc đó cần các mô hình khác:
>
> | Mô hình | Quyết định dựa trên | Ví dụ |
> |---|---|---|
> | **RBAC** | **Vai trò** của user | Merchandiser được sửa sản phẩm |
> | **ABAC** (Attribute-Based) | **Thuộc tính** của user, tài nguyên, môi trường | Được duyệt nếu `user.branch == claim.branch` và `amount < 100tr` |
> | **ReBAC** (Relationship-Based) | **Quan hệ** giữa user và tài nguyên | Chỉ chủ đơn hàng mới xem được đơn (kiểu Google Zanzibar, OpenFGA) |
>
> - Hệ thống thật thường **kết hợp**: RBAC để kiểm tra **thô** ("có được gọi API này không"), còn kiểm tra **chi tiết theo dữ liệu** ("có được xem **đơn hàng #42** không") làm trong service. Bỏ sót kiểm tra chi tiết này gây lỗ hổng **IDOR / Broken Object Level Authorization**, **lỗi số 1** trong OWASP API Security Top 10.
> - Có thể tách logic phân quyền ra **policy engine** riêng như **OPA (Open Policy Agent)**, Cedar, OpenFGA.

---

## 💡 Ý chính

> - **RBAC** quản lý **ai được làm gì** bằng cách nối **người dùng** với **tài nguyên** qua **role**.
> - Bốn thực thể (cộng thêm group):
>   - **User ID**, gom vào **Group** cho dễ quản trị. Một user có thể thuộc nhiều group.
>   - **Permission** (thao tác), gom vào **Role** (vai trò nghiệp vụ, persona).
>   - **Resource**: các service function / API.
> - Cách nối chuẩn: **Role gán cho Group**. **Tránh** gán role hoặc permission trực tiếp cho user, vì đó là gánh nặng quản trị. Resource chỉ cho phép user **có role phù hợp**.
> - **Code ví dụ (Java):**
>   - Mỗi API gắn **permission** bằng annotation `@Secured("...")`.
>   - Một **interceptor/filter** chạy **trước** API: lấy header `Authorization`, tách **token**, parse lấy **role**, đọc **permission** từ `@Secured` của method sắp gọi, rồi **kiểm tra role có permission đó không**.
>   - Có thì cho gọi, không thì **403**.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "So this is **TTP put** request" | this is an **HTTP PUT** request | Mất chữ H |
| "what is the value of **ad secured** annotation" | value of the **`@Secured`** annotation | "@" đọc thành "at", nghe nhầm thành "ad" |
| "the value of this annotation **secure**" | annotation **`@Secured`** | Thiếu "d" |
| "So these are **the the** different entities" | these are the different entities | Lặp từ |
| "Users are those entities which **needs** access" | which **need** access | Sai ngữ pháp |
| "we can verify it **against with** this role" | verify it **against** this role | Thừa giới từ |
| "functions that we want **them to allow to**" | functions that we want **to allow them** to perform | Sai trật tự từ |
| "These roles are assigned to resource or resources" | (giữ nguyên ý) | Lời giảng nói role gắn với resource, còn code gắn **permission** với resource. Xem phần bổ sung ở mục 2 |
