<div align="center">
 
# 🎓 Student Attendance Management System
 
**Manage students, record daily attendance and review history from one simple dashboard.**
 
![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
 
[Features](#-features) •
[Screenshots](#-screenshots) •
[Getting Started](#-getting-started) •
[Usage](#-how-to-use) •
[Troubleshooting](#-troubleshooting)
 
</div>
 
---
 
## ✨ Features
 
| | Feature | Description |
|---|---|---|
| 🏠 | **Dashboard** | Navigate to all the main sections |
| 👥 | **Student list** | View all registered students |
| ➕ | **Add students** | Register with name, roll number and department |
| ✅ | **Mark attendance** | Record a student's attendance |
| 🚫 | **No duplicates** | One entry per student per date |
| 📋 | **Attendance records** | View history with student information |
| 🗑️ | **Safe deletion** | On-page confirmation popup before deleting a student |
| 🔗 | **Data integrity** | Attendance rows are removed first to satisfy the foreign key |
| 💬 | **Flash messages** | Clear success and error feedback |
 
---
 
## 📸 Screenshots
 
<table>
  <tr>
    <th width="50%">Dashboard</th>
    <th width="50%">Dasboard</th>
  </tr>
  <tr>
    <td><img src="screenshots\Screenshot 2026-12-10 104036.png" alt="Dashboard"></td>
    <td><img src="screenshots\Screenshot 2026-12-10 104050.png" alt="Dashborad"></td>
  </tr>
  <tr>
    <th>Student Record</th>
    <th>Student Record</th>
  </tr>
  <tr>
    <td><img src="screenshots\Screenshot 2026-12-10 112218.png" alt="Student Record"></td>
    <td><img src="screenshots\Screenshot 2026-12-10 112315.png" alt="Student Record"></td>
  </tr>
  <tr>
    <th>Mark Student Attendance</th>
    <th>Attendance Record</th>
  </tr>
  <tr>
    <td><img src="screenshots\Screenshot 2026-12-10 112332.png" alt="Mark Student Attendance"></td>
    <td><img src="screenshots\Screenshot 2026-12-10 112343.png" alt="Attendance Record"></td>
  </tr>
    <tr>
    <th>Attendance Record</th>
    <th>New Student Register</th>
  </tr>
  <tr>
    <td><img src="screenshots\Screenshot 2026-12-10 112407.png" alt="Attendance Record"></td>
    <td><img src="screenshots\Screenshot 2026-12-10 112431.png" alt="New Student Register"></td>
  </tr>
</table>
 

---
 
## 🧰 Tech Stack
 
| Layer | Technology |
|---|---|
| **Language** | Python |
| **Web framework** | Flask |
| **Templating** | Jinja |
| **Database** | MySQL |
| **Database connector** | `mysql-connector-python` |
| **Frontend** | HTML, CSS |
| **Interactivity** | JavaScript (delete popup and notifications) |
 
---
 
## 📁 Project Structure
 
```text
Student_attendance/
│
├── app.py
├── requirements.txt                  
├── .gitignore
│
├── templates/
│   ├── index.html
│   ├── students.html
│   ├── attendance.html
│   ├── attendance_records.html
│   └── add_student.html
│
├── static/
│   └── style.css
│
└── screenshots/
```
 

 
---
 
## 🚀 Getting Started
 
### Prerequisites
 
- Python 3
- MySQL Server
- MySQL Workbench *(optional, for managing the database)*
- Git *(optional, for version control)*
 
### 1. Clone the repository
 
```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Student_attendance
```
 
Replace `YOUR_GITHUB_REPOSITORY_URL` with your GitHub repository URL.
 
### 2. Create a virtual environment *(recommended)*
 
On Windows:
 

 
### 3. Install dependencies
 
```bash
pip install -r requirements.txt
```
 
If a dependency is missing from `requirements.txt`, install it and update the file. Common packages for this project:
 
```bash
pip install Flask mysql-connector-python python-dotenv
```
 
If you use Gunicorn for deployment, include it in `requirements.txt` too.
 
### 4. Set up the database
 
> [!TIP]
> Already have these tables? Skip the `CREATE TABLE` statements and use your existing database.
 
<details>
<summary><b>Show SQL setup script</b></summary>
 
<br>
 
Run this in MySQL Workbench. Adjust the column definitions if your project uses different ones.
 
```sql
CREATE DATABASE student_attendance;
USE student_attendance;
 
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    roll_no VARCHAR(50) NOT NULL UNIQUE,
    department VARCHAR(50) NOT NULL
);
 
CREATE TABLE attendance (
    id INT AUTO_INCREMENT PRIMARY KEY,
    student_id INT NOT NULL,
    attendance_date DATE NOT NULL,
    status VARCHAR(10) NOT NULL,
    FOREIGN KEY (student_id) REFERENCES students(id)
);
```
 
</details>
 
---
 
## 💻 Run the Application
 
With your virtual environment activated:
 
```bash
python app.py
```
 
Then open the address shown in the terminal, usually **http://127.0.0.1:5000/**
 
---
 
## 📖 How to Use
 
1. Open the **Dashboard**.
2. Go to **Add Student** to register a student.
3. Open **Students** to view student details.
4. Open **Attendance** to select a student and mark attendance.
5. Open **Attendance Records** to review saved records.
6. Use **Delete** on the Students page to remove a student. You will be asked to confirm.
 
---
 
## 🔧 Troubleshooting
 
| Problem | Solution |
|---|---|
| **Can't connect to MySQL** | Check that the MySQL service is running and that the host, port, username, password and database name are correct |
| **Missing Python package** | Activate your virtual environment and run `pip install -r requirements.txt` |
| **Duplicate roll number** | `roll_no` is unique, so each student needs a different one |
| **Foreign key error on delete** | The delete route should remove the student's attendance rows before the student, committing both in one transaction |
| **Changes not visible** | Save your files and refresh the browser. Restart Flask if needed |
 
---
 
## 🔮 Future Improvements
 
- [ ] Edit student details
- [ ] Dashboard statistics
- [ ] Search and filter students
- [ ] Attendance percentage reports
- [ ] Export attendance records to PDF or Excel
- [ ] User authentication and admin roles
 
---