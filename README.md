# Barcode Student Attendance System

Records student attendance by scanning barcodes.

## Features

- Generate student barcodes
- Lecturers scan attendance and view it by course
- Admins manage students, lecturers, courses and course allocation

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/Attendance_System.git
   ```
3. Extract this archive into the folder that contains it. It holds the CSS, JavaScript, image or other asset files: `extract_here.zip`.
4. Create a MySQL database named `attendance_josh` and import `sql/attendance_josh.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/Attendance_System/`.

## Database tables

`attendance`, `course`, `course_allocation`, `lecturer`, `lga`, `login`, `state`, `student`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `lecturer/` | Lecturer pages |
| `library/` | Helper functions |
| `sql/` | Database file |
