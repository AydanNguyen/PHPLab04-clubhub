# ClubHub — Sự kiện CLB sinh viên

Bài thực hành PHP-Lab04 (OOP, MVC, Routing).
Sinh viên: Nguyễn Hoàng Long — MSSV: 23110099

Trang web để các câu lạc bộ đăng sự kiện và sinh viên đăng ký tham gia.
Viết bằng PHP thuần theo mô hình MVC, không dùng framework.

## Chức năng
- **Khách:** xem, tìm kiếm, lọc, sắp xếp sự kiện; đăng ký tài khoản.
- **Sinh viên:** chọn loại vé, đăng ký tham gia, xem và huỷ đăng ký của mình.
- **Admin:** tạo, sửa, xoá sự kiện, upload ảnh bìa, xem người tham gia và doanh thu.

| Loại vé | Điều kiện | Giá |
|---|---|---|
| Vé thường | Luôn áp dụng | Giá gốc |
| Vé sớm | Có thu phí, còn ít nhất 7 ngày | Giảm 20% |
| Vé nhóm CLB | Có thu phí, sức chứa từ 20 người | Giảm 10% |

## Yêu cầu
PHP 8.1 trở lên và MySQL/MariaDB (đã chạy trên XAMPP, PHP 8.2).

## Cài đặt
1. Tải source:
   ```bash
   git clone https://github.com/AydanNguyen/PHPLab04-clubhub.git clubhub
   cd clubhub
   ```
2. Tạo file cấu hình, sửa phần `db` nếu MySQL có mật khẩu hoặc dùng cổng khác 3306:
   ```bash
   cp config/config.example.php config/config.php
   ```
3. Mở phpMyAdmin, tab **Import**, chọn `database/schema.sql`.
   File này tạo database `clubhub` kèm dữ liệu mẫu. Chạy lại sẽ xoá dữ liệu cũ.

## Chạy
**Cách 1 — PHP built-in server:**
```bash
php -S localhost:8001 -t public
```
Mở http://localhost:8001

**Cách 2 — XAMPP:** đặt thư mục `clubhub` trong `htdocs`, mở http://localhost/clubhub/

Trên macOS, nếu upload ảnh báo "Không lưu được ảnh", cấp quyền ghi (chỉ dùng trên máy cá nhân):
```bash
chmod 777 public/uploads/events
```

## Tài khoản mẫu
| Username | Mật khẩu | Vai trò |
|---|---|---|
| admin | Admin@123 | Admin |
| student | Student@123 | Sinh viên |
| binh | Student@123 | Sinh viên |

## Cấu trúc
```
app/controllers/       nhận request, kiểm tra quyền, chọn view
app/core/              Router, View, Controller, Model, Database, Auth, Csrf, Flash
app/models/            entity (Event, User) và các truy vấn SQL
app/services/tickets/  interface TicketPricing và các loại vé
app/views/             giao diện HTML
config/                cấu hình và bảng route
database/schema.sql    tạo bảng và dữ liệu mẫu
public/                web root: index.php, CSS, ảnh upload
```

## Bảo mật
- Chỉ `public/` là web root; `config/config.php` không được đẩy lên GitHub.
- SQL có dữ liệu người dùng dùng prepared statement; output được escape bằng `htmlspecialchars`.
- Form POST có CSRF token; mật khẩu lưu bằng `password_hash`.
- Đăng ký sự kiện chạy trong transaction có khoá dòng, không vượt sức chứa.
