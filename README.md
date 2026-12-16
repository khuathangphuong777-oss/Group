# HỆ THỐNG QUẢN LÝ KHÓA HỌC VÀ ĐĂNG KÝ HỌC PHẦN

## 1. Giới thiệu dự án

Hệ thống quản lý khóa học và đăng ký học phần là website được xây dựng nhằm hỗ trợ nhà trường quản lý thông tin khóa học, học phần, sinh viên và quá trình đăng ký học phần.

Hệ thống giúp sinh viên dễ dàng theo dõi các học phần, xem thông tin khóa học và thực hiện đăng ký học phần trực tuyến. Đồng thời, quản trị viên có thể quản lý dữ liệu và theo dõi tình hình đăng ký của sinh viên.

## 2. Công nghệ sử dụng

- Frontend: HTML, CSS, JavaScript.
- Backend: PHP.
- Database: MySQL.
- Web Server: Apache.
- Môi trường phát triển: XAMPP.
- Công cụ lập trình: Visual Studio Code.
- Quản lý mã nguồn: Git và GitHub.

## 3. Yêu cầu cài đặt

Trước khi chạy dự án, máy tính cần có:

- XAMPP.
- PHP.
- MySQL.
- Trình duyệt web (Google Chrome, Microsoft Edge...).
- Visual Studio Code (khuyến nghị).

## 4. Hướng dẫn chạy dự án trên Local

### Bước 1: Tải mã nguồn

Clone repository từ GitHub bằng lệnh:

```bash
git clone https://github.com/USERNAME/WebProgramming_Group.git
```

Hoặc tải mã nguồn bằng cách chọn Code → Download ZIP trên GitHub và giải nén.

### Bước 2: Đưa mã nguồn vào XAMPP

Sao chép thư mục `WebProgramming_Group` vào thư mục:

```text
C:\xampp\htdocs\
```

Đường dẫn đầy đủ:

```text
C:\xampp\htdocs\WebProgramming_Group
```

### Bước 3: Khởi động XAMPP

- Mở XAMPP Control Panel.
- Nhấn Start tại Apache.
- Nhấn Start tại MySQL.
- Đảm bảo cả hai dịch vụ hoạt động bình thường.

### Bước 4: Tạo cơ sở dữ liệu

- Mở trình duyệt và truy cập:

```text
http://localhost/phpmyadmin
```

- Chọn New để tạo cơ sở dữ liệu.
- Đặt tên database: `quanly_khoahoc`.
- Chọn kiểu mã hóa `utf8mb4_unicode_ci` nếu được yêu cầu.
- Nhấn Create.
- Import file SQL trong thư mục `database` nếu dự án đã có file dữ liệu.

### Bước 5: Cấu hình kết nối database

Mở file cấu hình kết nối MySQL trong thư mục `config`.

Thiết lập thông tin kết nối:

```php
<?php
$host = "localhost";
$username = "root";
$password = "";
$database = "quanly_khoahoc";

$conn = new mysqli(
    $host,
    $username,
    $password,
    $database
);

if ($conn->connect_error) {
    die("Kết nối thất bại: " . $conn->connect_error);
}

$conn->set_charset("utf8mb4");
?>
```

Lưu ý: Thông tin trên phù hợp với cấu hình XAMPP mặc định. Cần điều chỉnh nếu MySQL trên máy tính sử dụng mật khẩu khác.

### Bước 6: Chạy website

Mở trình duyệt và truy cập địa chỉ:

```text
http://localhost/WebProgramming_Group/
```

Trang giới thiệu nhóm:

```text
http://localhost/WebProgramming_Group/about.php
```

### Bước 7: Kiểm tra hệ thống

Sau khi chạy website, kiểm tra các chức năng dự kiến:

- Hiển thị danh sách khóa học.
- Xem thông tin chi tiết học phần.
- Đăng ký học phần.
- Quản lý thông tin sinh viên.
- Quản lý danh sách học phần.
- Theo dõi và quản lý đăng ký học phần.

## 5. Cấu trúc thư mục dự án

```text
WebProgramming_Group/
│
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
│
├── config/
│   └── database.php
│
├── includes/
│   ├── header.php
│   └── footer.php
│
├── pages/
│   └── home.php
│
├── database/
│   └── database.sql
│
├── index.php
├── about.php
└── README.md
```

## 6. Lưu ý khi sử dụng

- Apache và MySQL phải được khởi động trước khi truy cập website.
- Mã nguồn phải được đặt trong thư mục `htdocs`.
- Cần tạo database và cấu hình kết nối chính xác.
- Không truy cập file PHP trực tiếp bằng cách mở file trên máy tính, cần chạy thông qua localhost.

## 7. Mục tiêu dự án

Xây dựng một hệ thống quản lý khóa học và đăng ký học phần trực tuyến có giao diện thân thiện, dễ sử dụng, hỗ trợ sinh viên và nhà trường trong quá trình quản lý, tra cứu và đăng ký học phần.
