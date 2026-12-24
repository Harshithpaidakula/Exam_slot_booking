# Academic Examination Management Portal

A web-based examination management system for students, examiners, and administrators. Students can find and book examination slots, examiners can manage slots and evaluate students, and administrators can manage courses and exams and publish results.

## Features

- **Admin:** manage courses, examiners, examinations, evaluation criteria, and published results.
- **Examiner:** manage assigned examinations, create slots, view bookings, and record marks and remarks.
- **Student:** register, browse examinations and available slots, book or cancel a slot, and view booking history and results.
- **Access control:** separate permissions for admin, examiner, and student roles.
- **Evaluation:** record marks and remarks, then publish reviewed results for students.

## Technology

- Python and FastAPI
- PostgreSQL and SQLAlchemy
- Jinja2 templates and HTML forms
- JWT authentication and password hashing with Passlib

## Run locally

### Requirements

Python, PostgreSQL, and pip.

### 1. Clone the repository and create a virtual environment

```bash
git clone https://github.com/Harshithpaidakula/Exam_slot_booking.git
cd Exam_slot_booking
python -m venv .venv
```

Activate the environment:

```bash
# macOS/Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```bash
pip install fastapi uvicorn sqlalchemy psycopg2-binary python-dotenv "python-jose[cryptography]" passlib jinja2 python-multipart
```

### 3. Configure PostgreSQL and environment variables

Create a PostgreSQL database named `exam_guard`, then create a `.env` file in the project directory:

```env
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/exam_guard
JWT_SECRET_KEY=YOUR_SECRET_KEY
ADMIN_NAME=admin
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=YOUR_ADMIN_PASSWORD
```

Use your own credentials and secret values. Do not commit `.env`.

### 4. Create an admin and start the application

```bash
python create_admin.py
uvicorn main:app --reload
```

Open [http://127.0.0.1:8000/login](http://127.0.0.1:8000/login) and sign in with the admin credentials you configured.
