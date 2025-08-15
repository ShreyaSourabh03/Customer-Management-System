# Customer-Management-System
Built a Python+MySQL customer management system with role-based workflows for Admin/Monitor users.

# 🗂️ Customer Management System (CMS) — Python + MySQL

A console-based Customer/Prospect Management System that demonstrates end-to-end CRUD on prospects, role-based user flows (Admin vs Monitor), and direct SQL integration in Python using PyMySQL. Built to showcase database design, input-driven operations, and separation of concerns for a placement-ready portfolio.

***

## ✨ What this project showcases
- Full prospect lifecycle: Create, Read, Update, Search.
- Role-based operations:
  - Admin: create/disable user accounts, view employees, change passwords (self/others), view/search prospects.
  - Monitor: add/search/update/view prospects, change own password.
- Python + MySQL integration using PyMySQL with commit/rollback behavior.
- Function-based modules for clean organization and reuse.
- Console menus for quick demo without a UI framework.

***

## 🧰 Tech Stack
- Language: Python 3.x
- Database: MySQL (schema: encore)
- Driver: PyMySQL
- Paradigm: Procedural modules with function controllers, menu-driven CLI
- OS: Cross-platform (Windows/Linux/Mac) with MySQL server access

***

## 🗂️ Repo Structure
```
cms-python-mysql/
├─ encore_pros.py    # Prospect management + Monitor workflow
├─ encore_emp.py     # Employee management + Admin workflow
├─ README.md         # This document
└─ requirements.txt  # pymysql
```

***

## 🗄️ Database Model 

Table: prospect
- prospId INT PRIMARY KEY
- prospName VARCHAR(100)
- prospPhone VARCHAR(20)
- prospAddress VARCHAR(255)
- interestedModel VARCHAR(100)
- interestedColor VARCHAR(50)
- dateOfVisit DATE
- priority ENUM('High','Medium','Low')
- gender ENUM('Male','Female','Other')

Table: employee
- userName VARCHAR(50) PRIMARY KEY
- userPass VARCHAR(255)          — plain text in demo, hash in production
- userType ENUM('Admin','Monitor')
- fullName VARCHAR(100)
- phone VARCHAR(20)
- email VARCHAR(120)
- status ENUM('Activated','Deactivated')

***

## 🔎 Feature Breakdown (by module)

### 1) Prospects (encore_pros.py) — Monitor flow
- viewlogic()
  - SELECT * FROM prospect and prints rows in tabular format.

- insertlogic()
  - Prompt user for all prospect fields (ID, name, phone, address, model, color, visit date, priority, gender).
  - INSERT INTO prospect (...) VALUES (...).
  - conn.commit() and refresh list.

- searchlogic()
  - Choose mode:
    - By Prospect Id → SELECT * FROM prospect WHERE prospId=...
    - By Priority → SELECT * FROM prospect WHERE priority='...'
  - Print results inline.

- updatelogic()
  - View all → choose field to update (Phone/Model/Color/Priority) for a given prospId.
  - UPDATE prospect SET field=... WHERE prospId=...
  - Commit and re-render.

- login() + passchange() (Monitor)
  - Login prompt; intended check: status='Activated', userType='Monitor'.
  - Menu for Monitor:
    - 1) Add New Prospect
    - 2) Search Prospect
    - 3) Update Prospect
    - 4) View All Prospect
    - 5) Change Own Password
    - 6) Signout


### 2) Employees (encore_emp.py) — Admin flow
- viewlogic_emp()
  - SELECT * FROM employee and print rows.

- insertlogic_emp()
  - Create account for Monitor or Admin:
    - INSERT INTO employee (userName, userPass, userType, fullName, phone, email, status).
  - Commit and re-render employees.

- passwordlogic()
  - 1) Self: change own password (for Monitor scenario)
  - 2) Other: Admin changes any employee’s password
  - UPDATE employee SET userPass=... WHERE userName=...

- acti_deacti()
  - Deactivate an employee: UPDATE employee SET status='Deactivated' WHERE userName=...

- Admin Menu (login simulated)
  - 1) Create User Account
  - 2) View All Users (Employees)
  - 3) View All Prospects
  - 4) Change Password
  - 5) Search Prospect
  - 6) Signout


## 📊 Sample Console Journeys

Admin journey
- Login → Choose:
  - 1) Create User (Monitor/Admin) → commit
  - 2) View Employees → print table
  - 4) Change Password (Self/Other) → commit
  - 3/5) View/Search Prospects → reuse SELECT logic
  - 6) Signout → close cursor/conn

Monitor journey
- Login → Choose:
  - 1) Add New Prospect → INSERT + commit
  - 2) Search by ID/Priority → SELECT
  - 3) Update fields → UPDATE + commit
  - 4) View All → SELECT
  - 5) Change Own Password → UPDATE employee (fix needed)
  - 6) Signout

***

## ✅ What I implemented (technical highlights)

- Python-MySQL integration via PyMySQL cursor:
  - Executed raw SQL for SELECT/INSERT/UPDATE
  - Managed transactions using conn.commit()
- Modular, function-based design:
  - Separate functions for view/insert/search/update/login/password flows
  - Separated Admin vs Monitor responsibilities across files
- Console menus:
  - Simple, clear navigation to demo features rapidly
- Data iteration and formatting:
  - Row/column loops for printable tables without external libs




## 🧩 requirements.txt
pymysql>=1.1.0

***

## 👩💻 Author
- Shreya Sourabh
- Areas: Backend Python, SQL, authentication, CRUD systems, and API design
- Feedback and contributions welcome
