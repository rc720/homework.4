# 📚 PHP Homework 4 Project

## 📌 Description
This project is created for PHP practical homework. It includes basic concepts of PHP, file handling, forms, OOP, and database connectivity.

---

## 🚀 Features
- 📂 File Handling (Read, Write, Append, Delete)
- 📝 Student Form with Redirect
- 👨‍💻 OOP Concepts:
  - Class & Object
  - Abstract Class
  - Interface
- 🗄️ MySQL Database Connection
- 🔄 Insert and View Data

---

## 🛠️ Technologies Used
- PHP
- MySQL
- HTML
- XAMPP Server

---

## 📂 Project Structure
homework4/
│── file.php
│── form.php
│── process.php
│── thankyou.php
│── student.php
│── abstract.php
│── course.php
│── db.php
│── insert.php
│── view.php
│── students.txt
│── README.md


---

## ⚙️ How to Run

1. Install XAMPP  
2. Start Apache and MySQL  
3. Copy project folder to:


---

## 🗄️ Database Setup

Run the following SQL:

```sql
CREATE DATABASE student;

USE student;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    age INT,
    course VARCHAR(50)
);

👨‍💻 Author

Rahul Chaurasiya