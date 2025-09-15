# Chương 2 : Laravel Cơ Bản – Routing, Controllers, Views, Migration, Eloquent ORM (Khóa Coursera – Module 2)
Khóa học: Laravel Framework and PHP – Coursera
## MODULE 2Route trong ứng dụng Web

1. Cơ sở dữ liệu và Eloquent ORM

Khái niệm: Cơ sở dữ liệu là nơi lưu trữ dữ liệu, trong khi Eloquent ORM (Object-Relational Mapping) là một công cụ giúp bạn tương tác với cơ sở dữ liệu một cách dễ dàng thông qua các mô hình.
Ví dụ: Khi bạn tạo bảng người dùng (users table) trong cơ sở dữ liệu, bạn có thể tạo một lớp mô hình Eloquent tương ứng (User model) để thực hiện các thao tác như tìm kiếm người dùng.

2. Di chuyển cơ sở dữ liệu (Migration)

Khái niệm: Di chuyển cơ sở dữ liệu cho phép bạn tạo và quản lý cấu trúc cơ sở dữ liệu một cách có tổ chức. Mỗi di chuyển có hai phương thức: up để thực hiện thay đổi và down để hoàn tác thay đổi.
Ví dụ: 

public function up()
{
    Schema::create('users', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->string('email')->unique();
        $table->timestamps();
    });
}

public function down()
{
    Schema::dropIfExists('users');
}
Trong ví dụ này, phương thức up tạo bảng người dùng với các cột như name và email, trong khi phương thức down sẽ xóa bảng đó nếu cần.

3. Seeder

Khái niệm: Seeder là một công cụ giúp bạn thêm dữ liệu mẫu vào cơ sở dữ liệu.
Ví dụ:
public function run()
{
    \App\Models\User::factory(10)->create();
}
Ví dụ này sử dụng phương thức factory để tạo ra 10 người dùng ngẫu nhiên với dữ liệu ngẫu nhiên.
4. Mẹo sử dụng Migration

Khái niệm: Một số mẹo để sử dụng di chuyển cơ sở dữ liệu hiệu quả bao gồm việc sử dụng tên mô tả cho các tệp di chuyển, tài liệu hóa các mô hình và di chuyển, và sử dụng các mối quan hệ Eloquent để mô hình hóa mối quan hệ giữa các bảng.
Ví dụ: Đặt tên cho tệp di chuyển như create_users_table để dễ dàng nhận biết chức năng của nó.