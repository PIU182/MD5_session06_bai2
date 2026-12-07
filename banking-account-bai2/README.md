# Bài 2 – Account Service (Quản lý tài khoản)

## 1. Mục tiêu và thiết kế

Bài này kế thừa project `banking-compose-bai1`: giữ nguyên PostgreSQL 16 Alpine, service `core-db`, database `banking_db`, user `postgres`, cổng 5432 và named volume `banking_data`. Đổi `banking-app` thành `account-service` (cổng 8080). Cấu hình Compose dùng `name: banking-compose-bai1` để tái sử dụng đúng project và volume mặc định của Bài 1, kể cả khi mở thư mục Bài 2 riêng.

Công nghệ: Java 17, Spring Boot 3.5.7, Maven, Spring Web, Spring Data JPA, Validation, PostgreSQL Driver. Các lớp được phân chia: Controller nhận HTTP; DTO kiểm tra dữ liệu và định dạng response; Service xử lý nghiệp vụ; Repository thao tác DB; Entity ánh xạ bảng `accounts`; Exception Handler xử lý lỗi. API kiểm tra kết nối `/api/health/db` của Bài 1 vẫn được giữ lại.

Giả định nghiệp vụ của bài tập: số tài khoản do client nhập, gồm 6–20 chữ số, duy nhất; tên chủ tài khoản tối đa 100 ký tự; số dư lúc tạo bằng 0 (BigDecimal, không dùng double). Chỉ triển khai Create/Read theo yêu cầu cụ thể, không thêm xóa tài khoản, sửa số dư hay giao dịch tiền. Đây là bản demo local, không có xác thực/phân quyền, không dùng cho dữ liệu ngân hàng thật. `ddl-auto=update` chỉ dùng để thực hành; production cần migration và bảo mật phù hợp.

## 2. Cấu trúc project

```text
banking-account-bai2/
├── pom.xml
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .gitignore
├── .env.example
├── README.md
├── AccountService.postman_collection.json
└── src/main/
    ├── java/vn/banking/app/
    │   ├── AccountApplication.java
    │   ├── controller/AccountController.java
    │   ├── controller/DatabaseController.java
    │   ├── service/AccountService.java
    │   ├── service/DatabaseService.java
    │   ├── entity/Account.java
    │   ├── repository/AccountRepository.java
    │   ├── dto/CreateAccountRequest.java
    │   ├── dto/AccountResponse.java
    │   └── exception/ApiExceptionHandler.java
    └── resources/application.properties
```

## 3. Mở dự án và chạy Docker

1. Giải nén, mở IntelliJ IDEA Ultimate > File > Open > chọn `pom.xml` hoặc thư mục `banking-account-bai2`. Chọn Project SDK 17, import Maven. Nếu tự tạo bằng Initializr: chọn Maven, Java 17, Spring Web, Spring Data JPA, Validation, PostgreSQL Driver.
2. Bật Docker Desktop (WSL integration nếu dùng Ubuntu WSL).
3. Kiểm tra project Bài 1 đang có tên nào bằng `docker compose ls`. File Compose Bài 2 đặt tên mặc định `banking-compose-bai1` giống thư mục Bài 1 đã gửi. Nếu đã dùng tên khác hoặc `-p` khác, thay `name:` bằng tên project Bài 1 thực tế (hoặc dùng cùng `-p` cho tất cả lệnh). Nếu có `.env` riêng ở Bài 1 thì sao chép sang Bài 2, giữ nguyên DB_PASSWORD; không commit file này. Mặc định mật khẩu local là `123456`.
4. Trong terminal tại thư mục Bài 2:

```bash
docker compose config --quiet
docker compose up -d --build --remove-orphans
docker compose ps
docker compose logs --tail=80 account-service
```

`--remove-orphans` dọn container `banking-app` cũ thuộc cùng project để giải phóng cổng 8080; không xóa volume. Chỉ sử dụng với đúng Compose project của bài tập. Không chạy `down -v`. Nếu `core-db` đang hoạt động với cấu hình giống Bài 1, Compose có thể giữ nguyên container; nếu tạo lại thì volume vẫn được giữ. Nếu dùng một project khác, phải xác định đúng volume cũ trước khi chạy, tránh tạo nhầm database trống. `docker compose ps` mong đợi có `core-db` healthy và `account-service` Up. Log HikariCP và dòng `Database connection successful: banking_db` là dấu hiệu ứng dụng kết nối thật.

## 4. Test bằng Postman

Có thể import file `AccountService.postman_collection.json` qua nút Import của Postman hoặc tự tạo request. Mọi request dùng `http://localhost:8080`, không cần token trong bài demo.

### Case 1 – Tạo tài khoản thành công

- Method: POST
- URL: `http://localhost:8080/api/accounts`
- Body > raw > JSON (Content-Type: application/json):

```json
{
  "accountNumber": "1000000001",
  "ownerName": "Nguyen Van An"
}
```

Mong đợi HTTP **201 Created** và header Location `/api/accounts/<id>`.

```json
{
  "id": 1,
  "accountNumber": "1000000001",
  "ownerName": "Nguyen Van An",
  "balance": 0.00
}
```

ID là giá trị thực do DB sinh, không nhất thiết bằng 1. Lưu lại id trả về. Nếu đã tạo số này trước đó, dùng số khác cho case thành công và thay trong câu SQL kiểm chứng. Chụp Postman hiển thị URL, JSON request, mã 201 và JSON response, lưu `create_account.png`.

### Case 2 – Xem tài khoản theo ID

- GET `http://localhost:8080/api/accounts/1` (thay 1 bằng ID đã nhận).
- Body: None. Mong đợi HTTP 200 và dữ liệu tài khoản vừa tạo.

### Case 3 – Xem danh sách

- GET `http://localhost:8080/api/accounts`
- Mong đợi HTTP 200, JSON array có tài khoản đã tạo.

### Case 4 – Tạo trùng số tài khoản

- POST cùng URL và JSON Case 1. Mong đợi HTTP 409 Conflict.
- Unique constraint ở DB đảm bảo không tạo trùng kể cả khi hai request chạy đồng thời.

### Case 5 – Dữ liệu không hợp lệ

- POST cùng URL, Body:

```json
{"accountNumber":"abc", "ownerName":""}
```

- Mong đợi HTTP 400 Bad Request, JSON có `message` và `errors` mô tả các trường không hợp lệ.

### Case 6 – ID không tồn tại

- GET `http://localhost:8080/api/accounts/9223372036854775807` (giả định ID này chưa tồn tại).
- Mong đợi HTTP 404 Not Found.

### Case 7 – Kiểm tra DB

- GET `http://localhost:8080/api/health/db`.
- Mong đợi HTTP 200 với `{"status":"UP","database":"banking_db"}`.

## 5. Xác minh dữ liệu trong DBeaver

1. Mở DBeaver > New Database Connection > PostgreSQL.
2. Host `localhost`, Port `5432`, Database `banking_db`, Username `postgres`, Password `123456` (hoặc mật khẩu đã dùng ở Bài 1).
3. Test Connection > Finish. Nếu được hỏi tải JDBC driver, đồng ý tải.
4. Mở SQL Editor của database `banking_db`, chạy:

```sql
SELECT id, account_number, owner_name, balance
FROM public.accounts
WHERE account_number = '1000000001';
```

Kết quả mong đợi: một dòng có số tài khoản `1000000001`, tên `Nguyen Van An`, số dư `0.00`, ID giống response Postman. Nếu dùng số khác hãy sửa điều kiện WHERE. Chụp ảnh kết quả thật và lưu `account_database.png`.

Có thể kiểm chứng thêm bằng terminal:

```bash
docker compose exec core-db psql -U postgres -d banking_db -c "SELECT id, account_number, owner_name, balance FROM public.accounts ORDER BY id;"
```

## 6. Nộp bài và xử lý lỗi

Push source code, Dockerfile, Compose, pom.xml, README và Postman collection lên cùng repo Bài 1. Nếu cập nhật trực tiếp thư mục Bài 1, xóa file `BankingApplication.java` cũ vì đã đổi thành `AccountApplication.java`. Không commit `.env` hoặc `target/`. Nộp link repo và hai ảnh thật `create_account.png`, `account_database.png`.

- Port 8080 bị chiếm: kiểm tra container `banking-app` cũ và tên Compose project; không chạy thêm ứng dụng IntelliJ cùng cổng.
- Password authentication failed: dùng lại mật khẩu đã khởi tạo volume Bài 1; thay biến môi trường không tự đổi mật khẩu DB cũ.
- Chưa thấy bảng accounts: xem log account-service, kiểm tra `spring.jpa.hibernate.ddl-auto=update` và `banking_db`, sau đó refresh schema DBeaver.
- Cần dừng: `docker compose stop` (giữ container và volume); `docker compose down` (giữ named volume mặc định).

**Phạm vi kiểm tra:** đã kiểm tra cấu hình và tính nhất quán tĩnh; môi trường tạo file không có Maven/Docker nên chưa biên dịch, chạy container hay gọi Postman/DBeaver thật. Các response trên là kết quả mong đợi, không phải bằng chứng thực thi.
