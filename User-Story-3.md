# Laravel Framework Cơ Bản

## Mục tiêu
Hiểu được kiến trúc của Laravel, quy trình hoạt động MVC, tạo project mới, chạy server, và thao tác với Controller, Route, View.

---

## 3.1 Giới thiệu Laravel Framework
Laravel là một framework PHP mạnh mẽ giúp bạn xây dựng web app theo mô hình MVC (Model-View-Controller).  
Nó giúp tách biệt logic xử lý, giao diện và dữ liệu, giúp mã dễ bảo trì, dễ mở rộng và phát triển nhanh hơn.

### Tính năng chính của Laravel
- Routing đơn giản và linh hoạt: định nghĩa đường dẫn và hành động tương ứng.  
- Eloquent ORM: làm việc với cơ sở dữ liệu bằng cú pháp hướng đối tượng.  
- Blade Template Engine: tạo giao diện động dễ dàng.  
- Bảo mật tích hợp: hỗ trợ CSRF, XSS, mã hóa mật khẩu.  
- Artisan CLI: tự động hóa các tác vụ thường dùng.  
- Migration & Seeder: quản lý CSDL có version.

---

## 3.2 Cấu trúc thư mục Laravel

```php
laravel_app/
├── app/ # Chứa logic chính của ứng dụng (Models, Controllers...)
├── bootstrap/ # Khởi tạo ứng dụng
├── config/ # File cấu hình (database, mail, app, cache...)
├── database/ # Migration, seeders, factories
├── public/ # File public (index.php, CSS, JS, ảnh)
├── resources/ # Blade templates, file ngôn ngữ
├── routes/ # Định nghĩa routes (web.php, api.php)
├── storage/ # Log, cache, file upload
└── vendor/ # Các package được Composer cài đặt
```


---

## 3.3 Cài đặt và khởi tạo project

```bash
composer create-project laravel/laravel blog
cd blog
php artisan serve
 ```

## 3.4 File .env và cấu hình hệ thống

.env là nơi lưu thông tin môi trường (Environment variables):

```php
APP_NAME=BlogDemo
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=blog_demo
DB_USERNAME=root
DB_PASSWORD=
```
Laravel tự động nạp file .env qua config/app.php và config/database.php.

## 3.5 Tạo Route, Controller, View đầu tiên

Route

File: routes/web.php

```php
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\HelloController;

Route::get('/', function () {
    return view('welcome');
});

Route::get('/hello', [HelloController::class, 'index']);
```
Controller

Tạo controller bằng Artisan:

```php
namespace App\Http\Controllers;

class HelloController extends Controller
{
    public function index()
    {
        $name = "Laravel Developer";
        return view('hello', compact('name'));
    }
}
```

View

File: resources/views/hello.blade.php

```php

@extends('layouts.app')

@section('content')
<h1>Xin chào {{ $name }}!</h1>
<p>Chào mừng bạn đến với khóa học Laravel cơ bản.</p>
@endsection
```

## 3.6 Giới thiệu Blade Template
Ưu điểm

Có thể kế thừa layout.

Hỗ trợ @section, @yield, @include.

Dễ viết logic điều kiện, vòng lặp trong HTML.

File: resources/views/layouts/app.blade.php

```php
<html>
  <head><title>Demo App</title></head>
  <body>
    <header><h2>Laravel Demo</h2></header>
    <main>
      @yield('content')
    </main>
    <footer>©2025 Laravel Course</footer>
  </body>
</html>
```
## 3.7 Migration & Eloquent ORM
Tạo model + migration
```php
php artisan make:model Post -m
```
Migration mẫu:
```php
Schema::create('posts', function (Blueprint $table) {
  $table->id();
  $table->string('title');
  $table->text('content');
  $table->timestamps();
});
```

Model

File: app/Models/Post.php
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Post extends Model {
  protected $fillable = ['title', 'content'];
}

```
