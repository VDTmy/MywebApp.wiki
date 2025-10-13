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

<img width="1887" height="997" alt="image" src="https://github.com/user-attachments/assets/78ace552-b3b3-4710-937b-6ea3af311377" />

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
<img width="1223" height="502" alt="image" src="https://github.com/user-attachments/assets/6e8711ee-0a26-4385-80d1-87f8a5ba0f5d" />

### 2.3 Database Migration
Migration: quản lý cấu trúc CSDL bằng code (tạo bảng, thêm cột...).

Seeder: sinh dữ liệu mẫu (user, product...).

Các lệnh Artisan:

Bash

php artisan migrate           # chạy tất cả migration
php artisan db:seed           # thêm dữ liệu mẫu
php artisan migrate:refresh   # reset lại DB và migrate



vdu:
<img width="1202" height="525" alt="image" src="https://github.com/user-attachments/assets/0ba7e5c9-aff8-49eb-832d-4f680525a1a9" />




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

vd:
<img width="1099" height="503" alt="image" src="https://github.com/user-attachments/assets/575b1d0d-4ee5-4d7e-b36a-9f5193f8829d" />


### Tóm tắt
Routing: điều hướng request tới controller hoặc view.

Controller: xử lý logic nghiệp vụ.

View (Blade): hiển thị giao diện động.

Migration: quản lý cấu trúc CSDL.

Eloquent ORM: thao tác với CSDL bằng cú pháp PHP.



