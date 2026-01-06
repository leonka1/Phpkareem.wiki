<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Cybersecurity Training Platform</title>
    <link rel="stylesheet" href="stylee.css">
</head>

<body>

<header>
    <img src="sd_workshop.jpg" alt="Workshop Logo">
    <h1>Cybersecurity Training Platform</h1>

    <nav>
        <ul>
            <li><a href="#">Home</a></li>
            <li><a href="#">Programs</a></li>
            <li><a href="#">Join Now</a></li>
            <li><a href="#">FAQs</a></li>
            <li><a href="#">Contact</a></li>
        </ul>
    </nav>
</header>

<main>

    <section>
        <h2>Overview</h2>
        <p>
            This workshop provides an introduction to cybersecurity concepts and
            best practices. Participants will learn how to protect systems,
            networks, and data from cyber threats while understanding common
            security risks and prevention techniques.
        </p>
    </section>

    <section>
        <h2>Platform Image</h2>
        <img src="sd_workshop.jpg" alt="Cybersecurity Workshop" class="overview-img">
    </section>

    <section>
        <h2>Key Features</h2>
        <ul>
            <li>Homepage with workshop branding and clear navigation</li>
            <li>Workshop information page showing cybersecurity topics and objectives</li>
            <li>Participant registration form</li>
            <li>Links to FAQs and workshop contact details</li>
            <li>Awareness of common cyber threats and attacks</li>
            <li>Secure access and multi-platform availability</li>
        </ul>
    </section>

    <section>
        <h2>Workshop Details</h2>
        <table>
            <tr>
                <td>WorkshopID</td>
                <td>WorkshopName</td>
                <td>WorkshopCode</td>
                <td>Level</td>
                <td>DeliveryMode</td>
                <td>Location</td>
                <td>DurationWeeks</td>
                <td>StartDate</td>
                <td>EndDate</td>
                <td>Schedule</td>
                <td>SeatsAvailable</td>
                <td>Description</td>
            </tr>
            <tr>
                <td>1</td>
                <td>Cybersecurity Awareness</td>
                <td>CSW01</td>
                <td>Beginner</td>
                <td>Online</td>
                <td>Qatif</td>
                <td>4</td>
                <td>2026-01-10</td>
                <td>2026-02-07</td>
                <td>Mon & Wed 6:00–8:00</td>
                <td>25</td>
                <td>Learn the basics of cybersecurity and how to protect digital information.</td>
            </tr>
        </table>
    </section>

    <section>
        <h2>User Enquiry Form</h2>
        <form>
            <label for="name">Name:</label><br>
            <input type="text" id="name" required><br><br>

            <label for="email">Email:</label><br>
            <input type="email" id="email" required><br><br>

            <label for="message">Message:</label><br>
            <textarea id="message" rows="4" required></textarea><br><br>

            <button type="submit">Submit</button>
        </form>
    </section>

</main>

<footer>
    <p>Workshop Coordinator: Ms. Hawra</p>
    <p>Email: Halseef@ic.edu.sa</p>
</footer>

</body>
</html>




* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background-color: #f4f6f8;
    color: #333;
    line-height: 1.6;
}

header {
    background-color: #2c3e50;
    color: white;
    padding: 20px;
    text-align: center;
}

header img {
    width: 80px;
    margin-bottom: 10px;
}

nav ul {
    list-style: none;
    margin-top: 10px;
}

nav ul li {
    display: inline;
    margin: 0 10px;
}

nav ul li a {
    color: white;
    text-decoration: none;
    font-weight: bold;
}

nav ul li a:hover {
    text-decoration: underline;
}

main {
    padding: 20px;
}

section {
    background-color: white;
    padding: 20px;
    margin-bottom: 20px;
    border-radius: 6px;
}

.overview-img {
    max-width: 100%;
    height: auto;
    border-radius: 6px;
}

form label {
    font-weight: bold;
}

form input,
form textarea {
    width: 100%;
    padding: 8px;
    margin-top: 5px;
}

button {
    background-color: #2c3e50;
    color: white;
    border: none;
    padding: 10px 15px;
    cursor: pointer;
    border-radius: 4px;
}

button:hover {
    background-color: #1a252f;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 10px;
}

th {
    background-color: #2c3e50;
    color: white;
}

td, th {
    border: 1px solid #ccc;
    padding: 10px;
    text-align: center;
}

footer {
    background-color: #2c3e50;
    color: white;
    text-align: center;
    padding: 15px;
    margin-top: 20px;
}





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




<?php
$conn = new mysqli("localhost", "root", "", "taskc");
  
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

$id = $_post['id']??'';
$name = $_post['name']??'' ;
$email = $_post['email']??'';
$Workshopname = $_post['Workshopname']??'' ;
$date = $_post['date']??'' ;

$sql="INSERT INTO workshop(id, name, email,Workshopname,date )
VALUES ('$id', '$name', '$email' , '$Workshopname', '$date')";


if ($conn->query($sql) === TRUE) {
  echo "New record created successfully";
} else {
  echo "Error: " . $sql . "<br>" . $conn->error;
}
$conn->close();
?>