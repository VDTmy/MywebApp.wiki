1.API GET
- API GET là phương thức dùng để lấy dữ liệu từ máy chủ.
- Dữ liệu được gửi qua URL dưới dạng tham số truy vấn (query parameters).
- Phương thức này không làm thay đổi dữ liệu trên server.
- Thường được dùng để xem, truy xuất hoặc hiển thị thông tin.
- Kết quả trả về thường ở dạng JSON hoặc XML để client dễ xử lý
eg:
```php
route::get('view_product', [AdminController::class, 'view_product'])->middleware(['auth', 'admin']);
```php