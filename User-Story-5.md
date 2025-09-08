# Chương 2 : Laravel Cơ Bản – Routing, Controllers, Views, Migration, Eloquent ORM (Khóa Coursera – Module 2)
Khóa học: Laravel Framework and PHP – Coursera
## MODULE 2Route trong ứng dụng Web

### 2.1 Routing trong Laravel
 - Routing: Trong Laravel, Route (tuyến đường) là cơ chế để xác định đường đi của một request từ trình duyệt đến phần xử lý trong ứng dụng. Khi người dùng gõ một URL, Laravel sẽ dựa vào Route để quyết định nên trả về nội dung gì.

 - Các file định nghĩa route:
    
    + web.php: cho giao diện web (có session, CSRF).

    + api.php: cho API (stateless, thường dùng cho mobile/app).

Ví dụ:

PHP
// Route cơ bản
Route::get('/', function () {
    return "Xin chào Laravel!";
});

// Route trả về View
Route::get('/user', function () {
    return view('user');
});
Route trong ứng dụng Web

 - thiết lập đường dẫn để bộ điều khiển (Controller) lấy, và hoặc xử lý và hoặc gửi dữ liệu (Model) ra bộ hiển thị (View)
 - thiết lập đường dẫn để thực hiện yêu cầu từ bộ hiển thị View (tương tác/dữ liệu người dùng) để bộ điều khiển, nhận và gửi các dữ liệu và hoặc thực hiện các logic của doanh nghiệp.
### 2.2 Controllers & Views
Controller: xử lý logic (lấy dữ liệu, xác thực, thao tác DB...).

View: phần giao diện hiển thị cho người dùng (HTML/Blade).

Tách logic ra khỏi file route bằng Artisan:

Bash

php artisan make:controller UserController
Ví dụ Controller:

PHP
class UserController extends Controller {
    public function getUser($id) {
        $user = User::find($id);
        return view('user.profile', ['user' => $user]);
    }
}
Ví dụ View (resources/views/user/profile.blade.php):

HTML
<!DOCTYPE html>
<html>
<head>
  <title>Thông tin người dùng</title>
</head>
<body>
   <h1>Xin chào {{ $user->name }}</h1>
</body>
</html>
### 2.3 Database Migration
Migration: quản lý cấu trúc CSDL bằng code (tạo bảng, thêm cột...).

Seeder: sinh dữ liệu mẫu (user, product...).

Các lệnh Artisan:

Bash

php artisan migrate           # chạy tất cả migration
php artisan db:seed           # thêm dữ liệu mẫu
php artisan migrate:refresh   # reset lại DB và migrate
Ví dụ Migration:

PHP
public function up() {
    Schema::create('users', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->string('email')->unique();
        $table->timestamps();
    });
}

public function down() {
    Schema::dropIfExists('users');
}
### 2.4 Eloquent ORM
Eloquent: ORM trong Laravel, ánh xạ mỗi bảng DB thành một Model.

Tạo model bằng Artisan:

Bash

php artisan make:model Course
Ví dụ thao tác Eloquent:

PHP
// Lấy tất cả bản ghi
$courses = Course::all();

// Tìm theo ID
$course = Course::find(1);

// Thêm bản ghi
Course::create(['name' => 'Laravel cơ bản']);

// Cập nhật
$course->update(['name' => 'Laravel nâng cao']);

// Xóa
$course->delete();
### Tóm tắt
Routing: điều hướng request tới controller hoặc view.

Controller: xử lý logic nghiệp vụ.

View (Blade): hiển thị giao diện động.

Migration: quản lý cấu trúc CSDL.

Eloquent ORM: thao tác với CSDL bằng cú pháp PHP.
