
# Enterprise HR & Payroll Management System

A full-stack, database-driven Human Resource Management and Payroll System designed to streamline HR operations, automate salary processing, and manage employee records through a centralized platform.

Developed as a university Database Management Systems (DBMS) semester project.

## 🚀 Project Highlights

- 51 interconnected relational database tables
- 8 role-based user access levels
- Automated payroll calculation engine
- Interactive dashboards and analytics
- Employee lifecycle management
- Secure authentication and authorization
- PDF payslip generation
- Excel report generation
- Centralized audit trail

## ✨ Key Features

### Employee Management
- Employee registration and profile management
- Department and designation management
- Employee documents and banking details
- Promotions and departmental transfers

### Attendance & Leave Management
- Employee check-in and check-out
- Shift scheduling
- Overtime management
- Leave applications and approvals
- Automatic leave balance calculation

### Payroll Management
- Automated salary calculations
- Allowances, bonuses, and deductions
- Tax calculations
- Payroll approval and finalization
- Downloadable PDF payslips

### Recruitment Management
- Job postings
- Candidate management
- Application tracking
- Interview scheduling and evaluation

### Performance & Training
- Employee performance evaluations
- KPI and goal tracking
- Training programs
- Employee certifications

### Security & Audit Trail
- Role-Based Access Control (RBAC)
- Password hashing
- CSRF protection
- Login history
- Old and new value tracking
- Automated audit logs

## 🛠️ Technology Stack

| Category | Technologies |
|----------|-------------|
| Frontend | HTML5, CSS3, Bootstrap, JavaScript |
| Backend | Python, Flask |
| Database | MySQL 8.0, SQLite |
| ORM | SQLAlchemy |
| Visualization | Chart.js |
| Authentication | Flask-Login, Werkzeug |
| PDF Generation | ReportLab |
| Excel Reports | OpenPyXL |
| Template Engine | Jinja2 |

## 👥 User Roles

| Role | Responsibilities |
|------|-----------------|
| Super Admin | Complete system management |
| HR Manager | HR operations and employee management |
| HR Officer | Employee records and attendance |
| Payroll Manager | Salary processing and payroll |
| Accountant | Financial records and reports |
| Department Manager | Department and team management |
| Employee | Self-service portal |
| Recruiter | Recruitment and candidate management |

## 🗄️ Database Architecture

The system consists of 51 interconnected relational database tables organized into 10 major functional modules.

Database concepts implemented:

- Primary and Foreign Keys
- Relational Database Design
- Database Normalization
- Referential Integrity
- CRUD Operations
- Many-to-Many Relationships
- Database Indexing
- Transaction Management
- Audit Trail
- Role-Based Access Control

## 📂 Project Structure

```text
enterprise_hr_payroll/
├── app/
│   ├── admin/
│   ├── auth/
│   ├── models/
│   ├── employees/
│   ├── departments/
│   ├── attendance/
│   ├── leaves/
│   ├── payroll/
│   ├── recruitment/
│   ├── performance/
│   ├── training/
│   ├── movement/
│   ├── reports/
│   ├── audit/
│   ├── api/
│   ├── templates/
│   └── static/
├── docs/
├── tests/
├── config.py
├── requirements.txt
├── schema.sql
├── seed.py
├── run.py
├── .env.example
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/enterprise-hr-payroll-system.git
cd enterprise-hr-payroll-system
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Database

For local development, SQLite is configured by default when DATABASE_URL is not set.

For MySQL, import the `schema.sql` file and configure the database connection in a local `.env` file.

```env
DATABASE_URL=mysql+pymysql://username:password@localhost:3306/enterprise_hr_db
SECRET_KEY=your_secure_secret_key
```

### 5. Seed the Database

```bash
python seed.py
```

### 6. Run the Application

```bash
python run.py
```

Open the application in your browser:

http://127.0.0.1:5000/

## 📊 System Documentation

The `docs/` directory includes:

- Entity Relationship Diagram (ERD)
- Database Schema
- System Architecture
- Use Case Diagram
- Data Flow Diagrams (DFD)
- Project Modules
- Testing Report

## 🧪 Testing

The project includes automated tests covering:

- Authentication
- Role-Based Access Control
- Payroll calculations
- Audit trail functionality

```bash
python -m unittest discover -s tests
```

## 🎯 Project Objectives

- Automate traditional HR operations.
- Reduce manual payroll calculation errors.
- Centralize employee and organizational data.
- Implement relational database concepts in a real-world application.
- Improve operational efficiency through reporting and analytics.

## 🔮 Future Enhancements

- AI-powered resume screening
- Employee performance prediction
- Biometric attendance integration
- Automated email notifications
- AI-powered HR chatbot
- Cloud deployment

## 👩‍💻 Developer

**Aiza Noor**

BS Artificial Intelligence  
The Superior University, Lahore

## 📌 Project Purpose

This project was developed for academic and educational purposes to demonstrate practical implementation of database management, full-stack web development, and enterprise-level HR workflows.

---

⭐ If you find this project useful, consider giving the repository a star!
