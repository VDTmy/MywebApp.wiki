# Chương 2 : Laravel Cơ Bản – Routing, Controllers, Views, Migration, Eloquent ORM (Khóa Coursera – Module 2)
Khóa học: Laravel Framework and PHP – Coursera


1. Khái niệm về ORM

ORM (Object-Relational Mapping) là một kỹ thuật lập trình cho phép bạn tương tác với cơ sở dữ liệu bằng cách sử dụng các đối tượng trong ngôn ngữ lập trình, thay vì phải viết các câu lệnh SQL thủ công.
ORM giúp bạn dễ dàng quản lý và thao tác với dữ liệu trong cơ sở dữ liệu mà không cần phải lo lắng về các chi tiết của SQL.

2. Eloquent ORM trong Laravel

Eloquent là ORM được tích hợp sẵn trong Laravel. Nó cung cấp một cách đơn giản và trực quan để tương tác với cơ sở dữ liệu.
Mỗi bảng trong cơ sở dữ liệu sẽ tương ứng với một lớp mô hình trong Laravel. Ví dụ, bảng users sẽ có một lớp mô hình User.

3. Cách sử dụng Eloquent ORM

Tạo mô hình: Bạn có thể tạo một mô hình bằng lệnh Artisan:

php artisan make:model User
Cấu trúc mô hình: Mô hình User có thể trông như sau:

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    use HasFactory;

    protected $fillable = ['name', 'email']; // Các thuộc tính có thể được gán
}
ví dụ:
<img width="673" height="517" alt="image" src="https://github.com/user-attachments/assets/f22b5d2e-ded2-4d28-8380-4e06f0446091" />


4. Ví dụ về Eloquent ORM

Thêm người dùng mới:

$user = new User();
$user->name = 'John Doe';
$user->email = 'john@example.com';
$user->save();
Lấy tất cả người dùng:

$users = User::all();
Tìm kiếm người dùng theo ID:

$user = User::find(1); // Tìm người dùng có ID = 1
Cập nhật thông tin người dùng:

$user = User::find(1);
$user->email = 'john.doe@example.com';
$user->save();
Xóa người dùng:
$user = User::find(1);
$user->delete();

5. Lợi ích của việc sử dụng ORM

Giảm thiểu mã lệnh SQL: Bạn không cần phải viết nhiều câu lệnh SQL phức tạp.
Tăng tính bảo trì: Mã nguồn dễ đọc và dễ bảo trì hơn.
Tính linh hoạt: Bạn có thể dễ dàng thay đổi cấu trúc cơ sở dữ liệu mà không cần phải thay đổi mã nguồn nhiều.

6. Mối quan hệ giữa các mô hình

Eloquent cũng hỗ trợ các mối quan hệ giữa các mô hình, như một-nhiều, nhiều-nhiều, và một-một. Ví dụ:
Một người dùng có nhiều bài viết:
class User extends Model
{
    public function posts()
    {
        return $this->hasMany(Post::class);
    }
}