# Bài 35: SQL Injection

> Bắt đầu phần **Common Vulnerabilities (lỗ hổng phổ biến)** đã nêu ở [bài 00](00-overview.md). Lỗ hổng đầu tiên là **SQL Injection**: kẻ tấn công **chèn câu lệnh SQL** vào dữ liệu đầu vào để database **thực thi lệnh ngoài ý muốn**.

---

## 1. Kịch bản tấn công

**Website `abc.com`** cho phép **xem sản phẩm theo danh mục (category)**. API (web API hay REST API đều được) chỉ cần **một tham số `category`**.

### 1.1. Request bình thường và request độc hại

```
  Bình thường:   GET https://abc.com/products?category=electronics

  Tấn công:      GET https://abc.com/products?category=electronics'; DROP TABLE products; --
                                                      └────────┘└─┘└──────────────────┘└─┘└─┘
                                                       giá trị   │   câu lệnh SQL mới  │  comment SQL
                                                                 │                     │
                                                         dấu nháy đóng chuỗi   dấu ; kết thúc lệnh
```

Ngoài category, kẻ tấn công còn gửi thêm:
1. **Dấu nháy `'`** để đóng chuỗi;
2. **Dấu chấm phẩy `;`**;
3. **Một câu lệnh SQL** và **dấu `;`** để kết thúc nó;
4. **Comment SQL `--`**.

Nếu **không ai kiểm tra (validate)** đầu vào, **không** ở web application, và **cũng không** ở service, chuỗi này sẽ **đi thẳng vào câu SQL**.

### 1.2. Câu SQL được ghép như thế nào?

**Câu query mà code định tạo:**

```sql
SELECT * FROM products WHERE category = '<category>' AND visible = true
--                                                        └── chỉ sản phẩm được phép hiển thị cho khách
```

**Code nối chuỗi (dễ bị tấn công):**

```java
String sql = "SELECT * FROM products WHERE category = '" + category + "' AND visible = true";
statement.execute(sql);
```

**Câu SQL thực sự gửi tới DB sau khi bị chèn:**

```sql
SELECT * FROM products WHERE category = 'electronics'; DROP TABLE products; --' AND visible = true
                                                   ▲  └──────────────────┘  └─────────────────────┘
                                 dấu nháy CỦA KẺ TẤN CÔNG  lệnh thứ hai        BỊ COMMENT HẾT
                                 (không phải của code)                        (kể cả dấu nháy của code
                                                                              và điều kiện visible)
```

- Dấu nháy sau `electronics` **không do code tạo ra**, mà là **dấu nháy của kẻ tấn công**.
- `--` **biến mọi thứ phía sau thành comment**: **dấu nháy đóng của code** và **điều kiện lọc** `AND visible = true` đều mất.

### 1.3. Hậu quả

DB thực sự chạy **2 lệnh**:

```sql
SELECT * FROM products WHERE category = 'electronics';   -- ① trả về CẢ sản phẩm visible = false
DROP TABLE products;                                     -- ② XÓA BẢNG products 💥
```

| # | Hậu quả |
|---|---|
| ① | Trả về **toàn bộ** sản phẩm của danh mục, **cả những sản phẩm không được phép hiển thị** (visible = false) |
| ② | **Xóa bảng `products`**, với giả định kẻ tấn công **biết cấu trúc bảng nội bộ** |

→ Điều **không ai muốn**.

---

## 2. Cách phòng chống: **Prepared Statement** (pre-compiled)

### 2.1. Nguyên lý

- Trong prepared statement, **câu query được chuẩn bị và biên dịch sẵn**.
- Thứ **duy nhất** có thể thay vào là **đối số (argument / giá trị)**, đánh dấu bằng `?`.
- Nó **không nhận phần câu lệnh (query portion)** từ tham số.

```java
// ✅ AN TOÀN: query cố định, category chỉ là GIÁ TRỊ
String sql = "SELECT * FROM products WHERE category = ? AND visible = true";
PreparedStatement ps = connection.prepareStatement(sql);   // biên dịch sẵn
ps.setString(1, category);                                 // chỉ gắn GIÁ TRỊ vào ?
ResultSet rs = ps.executeQuery();
```

```
  NỐI CHUỖI (❌)                                   PREPARED STATEMENT (✅)
  ──────────────                                   ───────────────────────
  "...= '" + input + "' AND ..."                   "...= ? AND ..."   ← cấu trúc câu lệnh CỐ ĐỊNH
        │                                                │
        ▼                                                ▼
  input trở thành MỘT PHẦN của câu lệnh            input chỉ là DỮ LIỆU gắn vào ?
  → DB phân tích lại cả câu → lệnh lạ chạy được    → DB không bao giờ phân tích input như SQL
```

### 2.2. Khi đầu vào độc hại gặp prepared statement

- Thay `?` bằng `electronics'; DROP TABLE products; --`: phần `DROP TABLE products` là **phần câu lệnh**, **không phải giá trị**.
- Prepared statement **chỉ nhận giá trị**, nên **không thể** biến chuỗi đó thành lệnh mới.
- Nhập đúng `electronics`, một **giá trị thuần túy**, thì được thay vào bình thường.

> **📝 Bổ sung, ngoài bài giảng: chính xác hóa cơ chế**
> Giảng viên nói prepared statement sẽ "**fail**" vì "trộn code đã biên dịch với code chưa biên dịch". Thực tế **không có lỗi nào xảy ra**. Toàn bộ chuỗi được coi là **một giá trị chuỗi duy nhất**:
> ```sql
> -- DB hiểu tương đương:
> SELECT * FROM products
> WHERE category = 'electronics''; DROP TABLE products; --'   -- (một chuỗi ký tự, dấu ' được xử lý như ký tự thường)
>   AND visible = true
> ```
> → Query **chạy bình thường** và **trả về 0 dòng**, vì không có danh mục nào tên như vậy. **Không có lệnh DROP nào được thực thi.** Lý do: **cấu trúc câu lệnh** được gửi và phân tích **tách biệt** với **dữ liệu**, nên dữ liệu **không bao giờ** được phân tích như SQL.

### 2.3. Khuyến nghị

- Prepared statement là **cách rất tốt** để chống SQL injection, và nên **luôn dùng** trong **đa số trường hợp**.
- Sẽ có **rất ít ngoại lệ** không dùng được nó. Ở đó phải **nhận thức rằng có mối đe dọa bảo mật**, và khắc phục bằng **các biện pháp kiểm tra (validation) khác**.

---

> **📝 Bổ sung, ngoài bài giảng: những "ngoại lệ" thường gặp và cách xử lý**
>
> Prepared statement **chỉ tham số hóa được GIÁ TRỊ**, **không** tham số hóa được **tên bảng, tên cột, từ khóa** (`ORDER BY`, `ASC/DESC`). Khi cần các phần đó động:
> ```java
> // ❌ ps = prepareStatement("SELECT * FROM products ORDER BY ?")  → không hoạt động như mong muốn
> // ✅ Dùng ALLOWLIST: chỉ chấp nhận giá trị nằm trong danh sách cố định
> Map<String, String> SORT_COLUMNS = Map.of("price", "price", "name", "product_name");
> String col = SORT_COLUMNS.get(userInput);
> if (col == null) throw new BadRequestException();
> String sql = "SELECT * FROM products WHERE category = ? ORDER BY " + col;
> ```
> Các tình huống khác **vẫn bị injection** dù tưởng là an toàn:
> - **ORM** (Hibernate, JPA) mà dùng **nối chuỗi** trong HQL/JPQL/native query. Phải dùng **named parameter** (`:category`).
> - **Stored procedure** bên trong dùng **dynamic SQL** nối chuỗi (`EXECUTE IMMEDIATE 'SELECT ... ' || p_input` trong Oracle PL/SQL). Phải dùng **bind variable** (`USING p_input`).
> - Mệnh đề **`IN (...)`** với danh sách động: sinh đúng số lượng `?` rồi gán từng giá trị.
> - **`LIKE`**: vẫn bind giá trị, nhưng cần **escape `%` và `_`** nếu không muốn người dùng dùng wildcard.

> **📝 Bổ sung, ngoài bài giảng: các dạng SQL injection khác**
>
> | Dạng | Ví dụ đầu vào | Tác hại |
> |---|---|---|
> | **Bypass đăng nhập** | username: `admin' --` hoặc password: `' OR '1'='1` | Đăng nhập **không cần password** |
> | **UNION-based** | `electronics' UNION SELECT username, password_hash FROM users --` | **Đánh cắp dữ liệu** bảng khác |
> | **Stacked queries** (như bài giảng) | `'; DROP TABLE products; --` | Chạy **lệnh tùy ý** |
> | **Blind / time-based** | `' AND 1=IF(SUBSTRING(...)='a', SLEEP(5), 0) --` | Dò dữ liệu **từng ký tự** dù không thấy kết quả |
>
> Lưu ý: **stacked queries** (nhiều lệnh nối bằng `;`) **phụ thuộc driver và DB**. Ví dụ **Oracle JDBC** và **MySQL Connector/J (mặc định)** **không** cho chạy nhiều lệnh trong một lần execute, còn **SQL Server** thì cho. Nhưng **UNION-based** và **blind** injection **vẫn hoạt động** trên mọi DB. Không có DB nào "miễn nhiễm" nếu code nối chuỗi.

> **📝 Bổ sung, ngoài bài giảng: phòng thủ nhiều lớp (defense in depth)**
>
> | Lớp | Biện pháp |
> |---|---|
> | **1. Code** (chính) | **Prepared statement / bind variable** ở mọi nơi. ORM với tham số. **Allowlist** cho phần động |
> | **2. Validation đầu vào** | Kiểm tra **kiểu, độ dài, định dạng** (category chỉ gồm chữ thường, ≤ 50 ký tự…). Validation là lớp **bổ trợ**, **không thay thế** prepared statement |
> | **3. Least privilege cho DB account** | Tài khoản ứng dụng **không có quyền `DROP`/`ALTER`/DDL**, chỉ `SELECT/INSERT/UPDATE` trên đúng schema cần ([bài 24](24-rbac-system-model.md)). Khi đó cuộc tấn công trong bài **không xóa được bảng** |
> | **4. Không lộ lỗi** | **Không trả stack trace hay lỗi SQL** cho client, vì kẻ tấn công dùng lỗi để dò **cấu trúc bảng** |
> | **5. WAF** | Chặn các mẫu tấn công phổ biến ở biên ([bài 13](13-firewall-basics.md)). Chỉ là **lưới an toàn**, có thể bị vượt qua |
> | **6. Kiểm thử** | SAST (phân tích mã nguồn), DAST, công cụ như **sqlmap** (chỉ dùng trên hệ thống **được phép kiểm thử**) |
> | **7. Giám sát** | Audit log của DB, cảnh báo query bất thường |
>
> SQL injection (nằm trong nhóm **Injection**) **luôn có mặt trong OWASP Top 10** suốt hơn hai thập kỷ. Nó cũng là nguyên nhân của nhiều vụ **rò rỉ dữ liệu** lớn.

---

## 💡 Ý chính

> - **SQL injection:** kẻ tấn công gửi đầu vào chứa **dấu nháy + `;` + câu lệnh SQL + `;` + comment `--`**. Nếu web app và service **không validate**, chuỗi đó được **nối vào câu SQL**.
> - Ví dụ `category = electronics'; DROP TABLE products; --`:
>   - **Dấu nháy của kẻ tấn công** đóng chuỗi.
>   - `--` **comment hết phần sau**, kể cả `AND visible = true`.
>   - Kết quả: **lộ cả sản phẩm ẩn** và **bảng `products` bị xóa** (nếu kẻ tấn công biết cấu trúc bảng).
> - **Phòng chống:** **prepared statement (pre-compiled)**. Query được biên dịch sẵn, `?` **chỉ nhận giá trị**, **không nhận phần câu lệnh**.
> - **Luôn dùng** prepared statement. **Ngoại lệ hiếm** thì phải **nhận thức rủi ro** và bù bằng **validation khác** (allowlist).
> - *(Bổ sung)* Prepared statement không "fail" mà coi cả chuỗi là **một giá trị**, nên trả 0 dòng. Kết hợp thêm **least privilege** cho tài khoản DB, **không lộ lỗi SQL**, WAF.

---

### Ghi chú sửa lỗi transcript

| Transcript | Sửa thành | Ghi chú |
|---|---|---|
| "a web API or a **RESt** API" | **REST** API | Viết hoa sai |
| "This **code** that is coming, that is not provided by the query" | This **quote** that is coming is not provided by the code that generated the query | Nghe nhầm quote → code |
| "because that quote is here in black, **there's the code** provided by the attacker" | …**it's the quote** provided by the attacker | Như trên |
| "all the data that was not even supposed to be visible **and both visible**" | …not supposed to be visible, **as well as the visible ones** | Nói vấp |
| "when **this this** whole query will be formed" | when **this** whole query is formed | Lặp từ |
| "**What** looks something like this" | **which** looks something like this | Sai từ nối |
| "it will reach to the services and **if there also is not validated**" | and if it is not validated there either | Ngữ pháp |
| "The prepared statement will not work because now we have a combination of pre-compiled code and uncompiled code" | (giữ nguyên ý) | **Chưa chính xác**: prepared statement không lỗi mà coi cả chuỗi là một giá trị (xem bổ sung mục 2.2) |
