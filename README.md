# 🏥 ShifoMed

<h3 align="center">Hospital Appointment Booking & Management Platform</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Backend-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Flask-3.0.3-000000?style=for-the-badge&logo=flask" />
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite" />
</p>

---

## 📌 Overview

ShifoMed is a Flask-based hospital appointment booking and management platform designed to simplify doctor discovery, appointment scheduling, and administrative workflows.

The project demonstrates backend development, relational database design, authentication, and JSON API development.

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,flask,sqlite,html,css,git,github&theme=dark" />
</p>

| Category | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask 3.0.3 |
| ORM | Flask-SQLAlchemy 3.1.1 |
| Database | SQLite |
| Authentication | Flask-Login 0.6.3 |
| Password Hashing | Werkzeug 3.0.4 |
| Template Engine | Jinja |
| WSGI Server | Gunicorn 22.0.0 |
| Version Control | Git & GitHub |

---

## 🚀 Key Features

### Patient Interface

- Doctor search by name and specialization
- Doctor profile pages
- Weekly doctor schedules
- Dynamic appointment time slots
- Online appointment booking
- Appointment confirmation
- JSON API for available time slots

### Administration Panel

- Administrator login and logout
- Dashboard with appointment statistics
- Add, edit, and delete doctor profiles
- View and filter appointments
- Update appointment statuses
- Automatic initial schedule creation

### Backend Features

- Object-oriented programming
- SQLAlchemy ORM integration
- Relational database architecture
- One-to-many relationships
- Password hashing
- Database-level booking uniqueness constraint
- Required-field validation
- Database transaction rollback

---

## 🏗️ System Architecture

```
+-------------------+     +-------------------+
| Patient Interface |     |    Admin Panel    |
+---------+---------+     +---------+---------+
          |                         |
          +------------+------------+
                       |
              +--------v--------+
              | Flask Backend   |
              +--------+--------+
                       |
              +--------v--------+
              | SQLAlchemy ORM  |
              +--------+--------+
                       |
              +--------v--------+
              | SQLite Database |
              +--------+--------+
                       |
       +---------+-----+-----+---------+
       |         |           |         |
    Doctors   Schedules   Bookings   Admins
```

The application separates request handling, database models, configuration, and HTML templates.

---

## 🗄️ Database Design

```
DOCTOR
  |
  +------ 1:N ------ SCHEDULE
  |
  +------ 1:N ------ APPOINTMENT

ADMIN
  |
  +------ Administrator Authentication
```

### Database Models

| Model | Responsibility |
|---|---|
| Admin | Administrator accounts and authentication |
| Doctor | Doctor profiles and professional information |
| Schedule | Weekly availability and time slot generation |
| Appointment | Patient bookings and appointment statuses |

### Database Relationships

- One doctor can have multiple schedules.
- One doctor can have multiple appointments.
- Each appointment belongs to one doctor.
- Each schedule belongs to one doctor.
- Administrator passwords are stored as password hashes.

### Database Integrity

A unique constraint on doctor ID, date, and time slot prevents duplicate booking records.

---

## 📂 Project Structure

```
project_loyiha/
├── static/
├── templates/
├── app.py
├── models.py
├── config.py
├── requirements.txt
├── seed_data.py
├── build.sh
├── .gitignore
└── README.md
```

| File | Description |
|---|---|
| app.py | Application logic and routes |
| models.py | Database models and relationships |
| config.py | Application configuration |
| requirements.txt | Python dependencies |
| seed_data.py | Initial database data |
| build.sh | Deployment build script |
| templates/ | HTML templates |
| static/ | Static assets |

---

## 🔗 Public Routes

| Method | Route | Description |
|---|---|---|
| GET | `/` | Home page |
| GET | `/doctors` | Doctor directory |
| GET | `/doctor/<doctor_id>` | Doctor details |
| GET, POST | `/booking/<doctor_id>` | Appointment booking |
| GET | `/booking/success/<appointment_id>` | Booking confirmation |

---

## 🔐 Administration Routes

| Method | Route | Description |
|---|---|---|
| GET, POST | `/admin/login` | Administrator login |
| GET | `/admin/logout` | Administrator logout |
| GET | `/admin` | Admin dashboard |
| GET | `/admin/doctors` | Doctor management |
| GET, POST | `/admin/doctor/add` | Add a doctor |
| GET, POST | `/admin/doctor/edit/<doctor_id>` | Edit doctor details |
| POST | `/admin/doctor/delete/<doctor_id>` | Delete a doctor |
| GET | `/admin/appointments` | View appointments |
| POST | `/admin/appointment/<appt_id>/status` | Update appointment status |

---

## ⚡ JSON API

### Available Appointment Slots

```
GET /api/available-slots/<doctor_id>/<selected_date>
```

Returns appointment time slots and their availability for a selected doctor and date.

### Example Response

```json
{
  "slots": [
    {
      "time": "09:00",
      "available": true
    },
    {
      "time": "09:30",
      "available": false
    },
    {
      "time": "10:00",
      "available": true
    }
  ]
}
```

---

## 📅 Appointment Workflow

```
Browse Doctors
      |
      v
Select Doctor
      |
      v
Select Appointment Date
      |
      v
Check Available Time Slots
      |
      v
Enter Booking Information
      |
      v
Submit Appointment
      |
      v
Booking Confirmation
      |
      v
Administrator Review
```

### Appointment Statuses

| Status | Description |
|---|---|
| Pending | Waiting for administrator review |
| Confirmed | Appointment approved |
| Cancelled | Appointment cancelled |
| Completed | Appointment completed |

---

## ⚙️ Installation & Local Development

### 1. Clone the repository

```bash
git clone https://github.com/Zuhriddin07-01/project_loyiha.git
cd project_loyiha
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

Windows:

```bash
venv\Scripts\activate
```

Linux or macOS:

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Environment Configuration

Generate a unique SECRET_KEY and configure it as an environment variable.

Never commit secret keys or credentials to GitHub.

### 6. Run the application

```bash
python app.py
```

### 7. Open the application

```
http://127.0.0.1:5000/
```

Database tables are created automatically when the application starts.

---

## ☁️ Deployment

The repository includes Gunicorn and a build script for Render deployment.

Production deployment requires additional security configuration, persistent database storage, and testing.

---

## 📈 Development Roadmap

- [ ] PostgreSQL integration
- [ ] Docker containerization
- [ ] Automated unit and integration testing
- [ ] Improved appointment validation
- [ ] Improved cancelled appointment handling
- [ ] CSRF protection
- [ ] Enhanced patient data privacy
- [ ] Secure production configuration
- [ ] API documentation
- [ ] CI/CD pipeline

---

## 📌 Project Status

Educational backend development and portfolio project.

This application is not intended for processing real patient data without further security, privacy, and reliability improvements.

Local execution and production deployment require verification.

---

## 👨‍💻 Author

### Zuhriddin Nosirov

**Python Backend Developer**

Python | Django | FastAPI | Flask | SQL | REST API

<p>
  <a href="https://github.com/Zuhriddin07-01">
    <img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github" />
  </a>
</p>

---

<p align="center">
  <b>Built with Python and Flask.</b>
</p>

<p align="center">
  <i>Build. Learn. Improve. Repeat.</i>
</p>


