# phpmyadmin
📸 نتائج المشروع
وفيما يلي بعض اللقطات الواقعية للمشروع أثناء العمل:

لوحة xampp:

<img width="1366" height="768" alt="{CC342AE1-5177-4C48-9877-950C0485E009}" src="https://github.com/user-attachments/assets/fbf2e098-3df3-4cb7-84be-78905f9ccfbe" />
قاعدة بيانات sql:

<img width="1366" height="768" alt="{9AE908E4-DC69-4676-833A-FDE5652AF6DA}" src="https://github.com/user-attachments/assets/7f83e757-31d3-42e3-a9a0-7aa9d426a1ef" />

واجهة الموقع:

<img width="1280" height="535" alt="image" src="https://github.com/user-attachments/assets/567887f3-9404-4a61-9d5e-eae2458a85ec" />
الواجهة الخلفية للموقع:

<img width="1280" height="447" alt="image" src="https://github.com/user-attachments/assets/5df76de6-6fdc-446b-a8bd-061e45489091" />
تطبيق ويب لإدارة المستخدمين
تطبيق ويب بسيط وواضح لإدارة المستخدمين باستخدام PHP وMySQL و XAMPP .
أضف المستخدمين ➕، واعرضهم 👁، وغيّر حالتهم 🔁 - كل ذلك من واجهة بسيطة.

✨ المميزات
📝 إضافة المستخدمين : أدخل الاسم والعمر لحفظ مستخدم جديد في قاعدة البيانات.
📋 عرض السجلات : يعرض جدول المستخدمين مع المعرف والاسم والعمر والحالة.
🔄 تبديل الحالة : التبديل بين 0 (غير نشط) و1 (نشط) بنقرة واحدة.
⚡ التحديث الفوري : تظهر التحديثات فورًا بعد التبديل.
⚙ المتطلبات
XAMPP 🧰 (Apache + MySQL)
PHP 💻
MySQL 🗄
متصفح الويب 🌐
🚀 البدء
1. تثبيت XAMPP
قم بتنزيل XAMPP وتثبيته على نظام التشغيل الخاص بك.
افتح لوحة التحكم XAMPP .
ابدأ تشغيل خدمات Apache و MySQL .
2. إعداد قاعدة البيانات عبر phpMyAdmin
افتح http://localhost/phpmyadmin 🌐
إنشاء قاعدة بيانات جديدة تسمى: userdb
قم بتشغيل SQL هذا لإنشاء الجدول:
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    status TINYINT(1) DEFAULT 0
);
<?php
// DB connection
$conn = new mysqli("localhost", "root", "", "userdb");

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

// Insert data
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['name'], $_POST['age'])) {
    $name = $conn->real_escape_string($_POST['name']);
    $age = (int) $_POST['age'];

    $conn->query("INSERT INTO users (name, age) VALUES ('$name', $age)");
}

// Toggle status
if (isset($_GET['toggle'])) {
    $id = (int) $_GET['toggle'];
    $result = $conn->query("SELECT status FROM users WHERE id = $id");
    if ($row = $result->fetch_assoc()) {
        $newStatus = $row['status'] == 1 ? 0 : 1;
        $conn->query("UPDATE users SET status = $newStatus WHERE id = $id");
    }
    header("Location: index.php");
    exit;
}
?>

<!DOCTYPE html>
<html>
<head>
    <title>User Form</title>
    <style>
        body { font-family: Arial; margin: 20px; }
        input[type="text"], input[type="number"] { padding: 5px; }
        table { border-collapse: collapse; margin-top: 20px; width: 50%; }
        th, td { border: 1px solid #ccc; padding: 8px; text-align: center; }
    </style>
</head>
<body>

<h3>Add User</h3>
<form method="POST">
    Name: <input type="text" name="name" required>
    Age: <input type="number" name="age" required>
    <input type="submit" value="Submit">
</form>

<h3>Users List</h3>
<table>
    <tr>
        <th>ID</th><th>Name</th><th>Age</th><th>Status</th><th>Action</th>
    </tr>
    <?php
    $result = $conn->query("SELECT * FROM users");
    while ($row = $result->fetch_assoc()) {
        echo "<tr>
            <td>{$row['id']}</td>
            <td>{$row['name']}</td>
            <td>{$row['age']}</td>
            <td>{$row['status']}</td>
            <td><a href='?toggle={$row['id']}'>Toggle</a></td>
        </tr>";
    }
    ?>
</table>

</body>
</html>
