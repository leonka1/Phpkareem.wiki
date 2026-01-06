<?php
$conn = new mysqli("localhost", "root", "", "students");

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

$id = $_POST['id'] ?? '';
$name = $_POST['name'] ?? '';
$email = $_POST['email'] ?? '';
$date = $_POST['date'] ?? '';

$sql = "INSERT INTO students (id, name, email, date)
        VALUES ('$id', '$name', '$email', '$date')";

if ($conn->query($sql) === TRUE) {
    echo "New record created successfully";
} else {
    echo "Error: " . $conn->error;
}

$conn->close();





<!DOCTYPE html>
<html lang="en">
<head>
<title> students  </title>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
</head>
<body>
  <h2> Form </h2>
  <form action="student.php" method="POST" >
  <label>ID:</label>
  <input type="text" name="id" required /><br>
   <label>Name:</label>
  <input type="text" name="name" required /><br>
 <label>Email:</label>
  <input type="email" name="email" required /><br>
    <label>date:</label>
  <input type="text" name="date" required /><br>
     
  <input type="submit" value="Submit">  
  <input type="reset" value="Cancel">
 
</form>
</body>
</html>