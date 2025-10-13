1.API GET
- API GET là phương thức dùng để lấy dữ liệu từ máy chủ.
- Dữ liệu được gửi qua URL dưới dạng tham số truy vấn (query parameters).
- Phương thức này không làm thay đổi dữ liệu trên server.
- Thường được dùng để xem, truy xuất hoặc hiển thị thông tin.
- Kết quả trả về thường ở dạng JSON hoặc XML để client dễ xử lý
eg:
```php
route::get('view_product', [AdminController::class, 'view_product'])->middleware(['auth', 'admin']);
```
<img width="1374" height="35" alt="image" src="https://github.com/user-attachments/assets/1667476d-3e8b-48d1-afa1-499dbc9de360" />

2.API POST
-API POST là phương thức dùng để gửi dữ liệu từ client lên máy chủ.
-Dữ liệu được gửi trong phần thân (body) của yêu cầu, không hiển thị trên URL.
-Phương thức này thường được dùng để tạo mới dữ liệu trên server.
-POST có thể gửi dữ liệu dưới nhiều định dạng như JSON, XML hoặc form-data.
-Khi thành công, server sẽ trả về phản hồi (response) xác nhận hoặc dữ liệu vừa tạo.

```php
route::post('edit_product/{id}', [AdminController::class, 'edit_product'])->middleware(['auth', 'admin']);
```
<img width="1254" height="46" alt="image" src="https://github.com/user-attachments/assets/caec26eb-2180-46a2-abc8-7cb108ddee3c" />
