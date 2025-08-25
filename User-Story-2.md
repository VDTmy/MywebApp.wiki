##  Ghép nối những kiến thức  trong phần User Story 1 và minh  cụ thể các phần code trong Laravel Framwork rong Laravel Framwork 
# Laravel Framework web App (repo Project)
* install Composer
```php
 composer create-project --prefer-dist laravel/laravel bookManagement
```
# Ghép nối kiến thức của User Story 1 với minh họa cụ thể từ Project vừa tạo 
* Điều kiện:
```php 
<?php
$age = 20;

if ($age >= 18) {
    echo "Bạn đã đủ 18 tuổi, có thể đi bầu cử.";
} else {
    echo "Bạn chưa đủ tuổi.";
}
?>
```
```php
<?php
$score = 85;

if ($score >= 90) {
    echo "Xếp loại: Xuất sắc";
} elseif ($score >= 75) {
    echo "Xếp loại: Giỏi";
} elseif ($score >= 50) {
    echo "Xếp loại: Trung bình";
} else {
    echo "Xếp loại: Yếu";
}
?>
```
```php
<?php
$day = "Monday";

switch ($day) {
    case "Monday":
        echo "Hôm nay là Thứ 2";
        break;
    case "Friday":
        echo "Hôm nay là Thứ 6";
        break;
    default:
        echo "Một ngày nào đó trong tuần";
}
?>
```
* Vòng lặp
```php
<?php
for ($i = 1; $i <= 5; $i++) {
    echo "Số: $i <br>";
}
?>
```
```php
<?php
$count = 1;
while ($count <= 3) {
    echo "Đếm: $count <br>";
    $count++;
}
?>
```
```php
<?php
$num = 1;
do {
    echo "Số hiện tại: $num <br>";
    $num++;
} while ($num <= 3);
?>
```
```php
// foreach
<?php
$fruits = ["Táo", "Cam", "Chuối"];

foreach ($fruits as $fruit) {
    echo "Trái cây: $fruit <br>";
}
?>
```
* Hàm 
```php
//Hàm không tham số
<?php
function sayHello() {
    echo "Xin chào!";
}
sayHello(); // Gọi hàm
?>
```
```php
//Hàm có tham số
<?php
function greet($name) {
    echo "Xin chào, $name!";
}

greet("An"); // Kết quả: Xin chào, An!
?>
```
```php
//Hàm trả về giá trị
<?php
function add($a, $b) {
    return $a + $b;
}

$result = add(5, 7);
echo "Tổng là: $result"; // Kết quả: Tổng là: 12
?>
```


# Phân tích Project Framework



