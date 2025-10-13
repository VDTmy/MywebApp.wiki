1. Khái niệm

Authentication (xác thực) là quá trình kiểm tra xem người dùng có thực sự là ai — thường bằng cách đăng nhập bằng email và mật khẩu.
Laravel cung cấp hệ thống Authentication mạnh mẽ và tự động, giúp:

Đăng ký, đăng nhập, đăng xuất

Kiểm tra người dùng đang đăng nhập

Bảo vệ các route chỉ dành cho người dùng hợp lệ

2. Ví dụ
```php
app/Http/Requests/Auth/LoginRequest.php
```

Đây là nơi Laravel xử lý logic đăng nhập và giới hạn số lần thử sai.


<img width="1188" height="426" alt="image" src="https://github.com/user-attachments/assets/59b9e569-b724-4fe2-b599-01f211327eae" />

Hàm authenticate() dùng để xác thực đăng nhập người dùng trong Laravel.

Nó kiểm tra xem người dùng có vượt quá giới hạn đăng nhập (Rate Limit) không, rồi thử đăng nhập với email và mật khẩu.

Nếu sai, nó tăng bộ đếm lỗi và báo "auth.failed"; nếu đúng, nó xóa giới hạn và cho phép đăng nhập.
