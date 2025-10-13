1. Khái niệm

Middleware trong Laravel là các “lớp trung gian” nằm giữa request (yêu cầu từ người dùng) và response (phản hồi từ ứng dụng).

Nó được dùng để lọc, kiểm tra hoặc xử lý logic trước khi request đến Controller hoặc trước khi response gửi về client.

2. Ví Dụ:
<img width="1420" height="271" alt="image" src="https://github.com/user-attachments/assets/d273780a-1b26-4bfb-8ba0-efdd254e2048" />

3.Sử dụng Middleware trong Route hoặc Controller

<img width="1288" height="47" alt="image" src="https://github.com/user-attachments/assets/73e64970-6f21-40e9-8636-70b07a84b3f6" />

```php
class AdminController extends Controller
{
    public function __construct()
    {
        $this->middleware('admin');
    }
}
```