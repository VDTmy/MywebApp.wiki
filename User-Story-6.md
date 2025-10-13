

## 1 Controllers 

**Controller (Bộ điều khiển)** là nơi chứa **logic xử lý chính** của ứng dụng Laravel.  
Nó nằm giữa **Route** (định tuyến) và **View** (giao diện).  

>  Quy trình:  
> Người dùng → **Route** → **Controller** → (Model nếu cần) → **View**

---

## 2 Vị trí Controllers trong dự án

Tất cả các controller được lưu tại: app/Http/Controllers/

<img width="726" height="296" alt="image" src="https://github.com/user-attachments/assets/068ce156-438e-4b19-816a-3b30435eea56" />


---

## 3 Tạo mới Controller

Dùng lệnh Artisan:

```bash
php artisan make:controller ProductController

Tạo file:  app/Http/Controllers/ProductController.php
```
---

## 4 Gọi Controller trong Route

File: routes/web.php

<img width="1324" height="59" alt="image" src="https://github.com/user-attachments/assets/637080ff-062d-4f30-9c66-1e3bde3d46b7" />

---

## 5 Controller làm việc với View
<img width="1137" height="174" alt="image" src="https://github.com/user-attachments/assets/2ce9fad2-a397-402c-929b-44d5b715dcb3" />





