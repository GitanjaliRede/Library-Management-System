# Library-Management-System
Library Management System

A web-based Library Management System developed to automate and simplify library operations such as book management, user management, book issue/return, and report generation.

This project is designed as an academic project for BBA (Computer Application) and built using Python (Django Framework) with a relational database.

🚀 Project Overview

The Library Management System (LMS) replaces traditional manual record-keeping with a centralized digital platform that improves efficiency, accuracy, and accessibility for both librarians and students.

🎯 Objectives

Automate library operations

Reduce manual paperwork and errors

Track books, users, issues, returns, and fines

Provide role-based access (Admin / Student)

Generate useful library reports

🛠️ Technologies Used
Layer	Technology
Backend	Python, Django
Frontend	HTML, CSS, JavaScript
Database	MySQL / SQLite
Server	Django Development Server
Tools	VS Code / PyCharm
✨ Features
👤 User Management

Admin and Student authentication

User registration and profile management

Password change functionality

📖 Book Management

Add, update, delete, and view books

Manage book categories and authors

Track book availability

🔁 Issue & Return System

Issue books to students

Return books with fine calculation

Maintain issue history

📊 Reports

Issued books report

Returned books report

Student activity records

🗂️ Database Structure

CustomUser

Student

Book

Author

Category

IssuedBookDetails

(Relational structure using primary and foreign keys)

🧪 Testing

Unit Testing

Functional Testing

End-to-End Testing

Tested scenarios include:

Login & authentication

Book CRUD operations

Issue and return workflow

Fine calculation

⚙️ System Requirements
Hardware

Processor: Intel i3 or above

RAM: 4 GB or higher

Disk Space: 20 GB+

Software

Python 3.10+

Django Framework

MySQL / SQLite

Web Browser (Chrome / Firefox)

▶️ How to Run the Project
# Clone the repository
git clone https://github.com/your-username/library-management-system.git

# Navigate to project directory
cd library-management-system

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Start the server
python manage.py runserver


Open browser and visit:
👉 http://127.0.0.1:8000/

🚧 Limitations

Limited mobile responsiveness

No advanced analytics or recommendations

Notification system depends on external services

🔮 Future Enhancements

Mobile-friendly UI or mobile app

Email/SMS notifications

Barcode scanner integration

Advanced reports and analytics

Cloud deployment with backups

👩‍💻 Project Team

Rede Gitanjali Arun

Gavhane Priyanka Krishna

Guide: Mrs. Madhavi Chavan
Institute: Ahmednagar College, Ahilyanagar
University: Savitribai Phule Pune University

🙌 Acknowledgements

Django Documentation

Python Official Docs

MySQL Documentation

🔹 Customize this README for Java / MySQL version

🔹 Add screenshots section

🔹 Make it more attractive for GitHub stars
