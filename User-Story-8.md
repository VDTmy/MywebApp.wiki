# Chương 2 : Laravel Cơ Bản – Routing, Controllers, Views, Migration, Eloquent ORM (Khóa Coursera – Module 2)
Khóa học: Laravel Framework and PHP – Coursera
## MODULE 2Route trong ứng dụng Web

1. Khái niệm về Migration

Migration là một cách để quản lý cấu trúc cơ sở dữ liệu của bạn theo cách có tổ chức và có thể theo dõi. Nó cho phép bạn tạo, sửa đổi và xóa bảng trong cơ sở dữ liệu một cách dễ dàng.

2. Cấu trúc của Migration

Mỗi tệp migration thường có hai phương thức chính:
up(): Phương thức này được sử dụng để thực hiện các thay đổi trong cơ sở dữ liệu, như tạo bảng hoặc thêm cột.
down(): Phương thức này được sử dụng để hoàn tác các thay đổi được thực hiện trong phương thức up(), như xóa bảng hoặc xóa cột.

3. Cách tạo Migration

Bạn có thể tạo một migration mới bằng cách sử dụng lệnh Artisan:
php artisan make:migration create_users_table
Lệnh này sẽ tạo ra một tệp migration mới trong thư mục database/migrations.

4. Ví dụ về Migration

Dưới đây là một ví dụ về cách tạo một bảng người dùng:

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateUsersTable extends Migration
{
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
}

5. Chạy Migration

Để chạy tất cả các migration chưa được thực hiện, bạn sử dụng lệnh:
php artisan migrate

6. Hoàn tác Migration

Nếu bạn cần hoàn tác migration, bạn có thể sử dụng lệnh:
php artisan migrate:rollback