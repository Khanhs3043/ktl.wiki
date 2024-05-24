# LARAVEL
### Laravel là một framework PHP mã nguồn mở, hoạt động dựa trên kiến trúc MVC, trong đó:
### Controller:
Xử lý logic ứng dụng, nhận yêu cầu từ Router và trả về phản hồi (thường là view hoặc JSON). Các controller được đặt trong app/Http/Controllers.
### Model:
Định nghĩa cấu trúc dữ liệu và cách tương tác với cơ sở dữ liệu. Các model được đặt trong thư mục app/Models.
### View:
Hiển thị dữ liệu cho người dùng, thường được viết bằng Blade template và đặt trong thư mục resources/views.
## Cấu Trúc Của Một Project Laravel
**app/:** Chứa mã nguồn ứng dụng, bao gồm các thành phần MVC:

    Http/: các controller, middleware, và các lớp request

    Models/: Chứa các lớp model tương tác với cơ sở dữ liệu

    Providers/: Chứa các service provider, giúp khởi tạo các dịch vụ và ràng buộc vào container

**bootstrap/:** Chứa file app.php khởi tạo ứng dụng

**config/:** Chứa các file cấu hình của ứng dụng

**database/:** Chứa các file migration, factory và seeders

**public/:** Chứa file index.php, là điểm vào của ứng dụng, và các tài nguyên công cộng như hình ảnh, CSS, JavaScript

**resources/:** Chứa các tài nguyên như view Blade, file ngôn ngữ, và tài nguyên tĩnh (CSS, JS)

**routes/:** Chứa các file định tuyến web (web.php), API (api.php), console (console.php), và kênh (channels.php)

**storage/:** Chứa các file lưu trữ, bao gồm logs, cache, và file đã upload

**tests/:** Chứa các file kiểm thử

**vendor/:** Chứa các gói thư viện của Composer

## **Blade templating engine**:
Blade là công cụ template giúp tạo các giao diện động dễ dàng, cho phép sử dụng các cấu trúc điều kiện, vòng lặp, và include các template khác một cách đơn giản.

## **Artisan CLI**
Artisan CLI là một công cụ dòng lệnh tích hợp sẵn trong Laravel, giúp quản lý và phát triển ứng dụng dễ dàng hơn. Artisan hỗ trợ các tác vụ từ quản lý cơ sở dữ liệu, tạo và quản lý các thành phần của ứng dụng, đến quản lý cache, hàng đợi, và nhiều hơn nữa.

## **Eloquent ORM**
Eloquent là hệ thống ORM của Laravel, giúp làm việc với cơ sở dữ liệu dễ dàng bằng cách ánh xạ các bảng cơ sở dữ liệu thành các lớp PHP.
Hỗ trợ các quan hệ giữa các bảng như One-to-One, One-to-Many, Many-to-Many, và Polymorphic Relations.

## Khi một yêu cầu HTTP đến ứng dụng Laravel, quá trình sau sẽ diễn ra:
**Public/index.php:** Tất cả các yêu cầu đến sẽ được chuyển đến tệp này. Đây là điểm vào của ứng dụng Laravel.

**Bootstrap/app.php:** Tệp này tạo một instance của ứng dụng Laravel.

**Configuring the Application:** Các tệp cấu hình trong thư mục config sẽ được tải.

**HTTP Kernel:** Ứng dụng sẽ chuyển yêu cầu đến HTTP Kernel (app/Http/Kernel.php), nơi các middleware toàn cục sẽ được xử lý.

**Routing:** HTTP Kernel chuyển yêu cầu đến Router để xác định controller cần gọi dựa trên định nghĩa trong routes/web.php hoặc routes/api.php.



