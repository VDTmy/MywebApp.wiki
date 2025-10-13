### Chương 1: Giới thiệu về PHP và Lavravel khóa Coursera (Khóa 1)
https://www.coursera.org/learn/laravel-framework-and-php/home/module/1

**1.1 Giới thiệu về PHP**
* PHP là một ngôn ngữ lập trình kịch bản mã nguồn mở, chiếm 40% thị phần trong phát triển website.
* Nó cho phép lập trình phía máy chủ và có một hệ sinh thái thư viện rộng lớn cùng với sự hỗ trợ từ cộng đồng.

**1.2 Cú pháp PHP**
* PHP Tags: Mỗi chương trình PHP bắt đầu và kết thúc bằng các thẻ PHP. Thẻ bắt đầu là <?php và thẻ kết thúc là ?>.

* Inbuilt Function: Ví dụ, để in thông tin máy chủ, bạn có thể sử dụng hàm phpinfo().

* Sử dụng echo: Để in ra một chuỗi văn bản, bạn sử dụng lệnh echo. Ví dụ:

* echo "Great things are under construction.";
* Comments: Bạn có thể thêm chú thích vào mã của mình:

* Chú thích một dòng: Sử dụng // hoặc #.
* Chú thích nhiều dòng: Sử dụng /* ... */.
* Biến: Mỗi biến trong PHP bắt đầu bằng dấu $. Ví dụ:

* $message = "Great things are under construction.";
* Câu lệnh điều kiện: Sử dụng if, else if, và else để kiểm tra điều kiện. Ví dụ:
 if ($number > 50) {
    echo "Number is greater than 50.";
 } else {
     echo "Number is less than or equal to 50.";
 }

**1.3 Cấu trúc điều khiển**
* Câu lệnh điều kiện (if, else if, else):
  - Kiểm tra điều kiện và thực hiện mã tương ứng.
  - if ($number > 50) { /* ... */ } else { /* ... */ }

* Câu lệnh switch:

 - Kiểm tra một biến với nhiều giá trị khác nhau.
 - switch ($color) { case "red": /* ... */ break; }

* Vòng lặp (for, while, do while):
 - for: Lặp với số lần xác định.
   for ($i = 0; $i < 5; /* ... */) {}
 - while: Lặp khi điều kiện đúng.
   while ($number < 10) { /* ... */ }
 - do while: Lặp ít nhất một lần.
   do { /* ... */ } while ($number < 10);

**1.4 Hàm **
* Định nghĩa hàm
Dùng từ khóa function:

function sayHello() {
    echo "Hello, World!";
}

* Gọi hàm
Chỉ cần gọi tên hàm kèm dấu ngoặc ():

sayHello(); 
// Kết quả: Hello, World!

* Hàm có tham số
Truyền giá trị vào hàm qua tham số:

function greet($name) {
    echo "Hello, $name!";
}
greet("Alice"); 
// Kết quả: Hello, Alice!

* Hàm trả về giá trị
Dùng từ khóa return để trả về kết quả:

function add($a, $b) {
    return $a + $b;
}
$result = add(5, 10); 
// $result = 15

**1.5 Vai trò của PHP trong phát triển ứng dụng web**
* Lập trình phía máy chủ:
PHP là một ngôn ngữ lập trình phía máy chủ, có nghĩa là mã PHP được thực thi trên máy chủ và kết quả được gửi đến trình duyệt của người dùng. Điều này cho phép tạo ra các trang web động, nơi nội dung có thể thay đổi dựa trên tương tác của người dùng.

* Tương tác với cơ sở dữ liệu:
PHP dễ dàng kết nối và tương tác với các hệ quản trị cơ sở dữ liệu như MySQL, PostgreSQL, và SQLite. Điều này cho phép các ứng dụng web lưu trữ, truy xuất và quản lý dữ liệu một cách hiệu quả.

* Hỗ trợ phát triển nhanh:
Với nhiều framework như Laravel, CodeIgniter, và Symfony, PHP giúp tăng tốc quá trình phát triển ứng dụng web. Các framework này cung cấp các công cụ và thư viện sẵn có, giúp lập trình viên tiết kiệm thời gian và công sức.

* Tính linh hoạt và dễ học:
PHP có cú pháp đơn giản và dễ hiểu, giúp người mới bắt đầu dễ dàng tiếp cận. Nó cũng hỗ trợ lập trình hướng đối tượng, giúp tổ chức mã một cách hiệu quả.

* Cộng đồng lớn và tài nguyên phong phú:
PHP có một cộng đồng lớn và nhiều tài nguyên học tập, từ tài liệu, diễn đàn đến các khóa học trực tuyến. Điều này giúp lập trình viên dễ dàng tìm kiếm sự hỗ trợ và giải pháp cho các vấn đề gặp phải.
