Dayflow HRMS
A lightweight Human Resource Management System (HRMS) built with Python (Flask) and SQLite for the backend, paired with a single-page JavaScript frontend.

Features
Authentication & Authorization: Role-based JWT setup distinguishing standard Employee roles from Admin (HR) roles.

Attendance Management: Daily check-in and check-out tracking with persistent SQLite storage.

Leave Management System:

Employees can apply for leave and view real-time status (Pending, Approved, Disapproved).

Admins can view all leave applications across the company and approve/disapprove requests directly.

Admin Dashboard: System-wide access to monitor all employee attendance logs and leave requests.

Tech Stack
Layer	Technology
Backend	Python 3, Flask, PyJWT, Flask-CORS
Database	SQLite3
Frontend	Vanilla JavaScript, HTML5, CSS3
Project Structure
Plaintext
dayflow-hrms/
├── app.py              # Flask server, DB initialization, REST API endpoints
├── templates/
│   └── index.html      # Frontend web portal (Login & Dashboard UI)
└── dayflow.db          # Auto-generated SQLite database file
Getting Started
1. Prerequisites
Ensure you have Python installed on your system.

2. Installation & Setup
Clone or create your project directory:

Bash
mkdir dayflow-hrms
cd dayflow-hrms
Set up a virtual environment (Optional but Recommended):

Bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
Install required dependencies:

Bash
pip install Flask flask-cors PyJWT
Organize your application files:

Save your Python script as app.py.

Create a folder named templates and save your HTML/JS code as templates/index.html.

Run the Application:

Bash
python app.py
Access the Application:
Open your browser and navigate to [http://127.0.0.1:5000](http://127.0.0.1:5000).

Default Test Credentials
The database automatically seeds with default test accounts upon initial execution:

Role	Email	Password	Employee ID	Name
Admin	admin@dayflow.com	admin123	EMP001	Sarah Jenkins (HR)
Employee	emp1@dayflow.com	emp123	EMP002	Alex Rivera
Employee	emp2@dayflow.com	emp123	EMP003	Michael Chen
Employee	emp3@dayflow.com	emp123	EMP004	Sophia Patel
API Documentation
Authentication
POST /api/login - Authenticate user credentials and return JWT token and role details.

Attendance Routes
POST /api/attendance/check-in - Log check-in timestamp for today.

POST /api/attendance/check-out - Log check-out timestamp for today.

GET /api/attendance/logs/<emp_id> - Fetch individual attendance history.

GET /api/attendance/admin/all-logs - Fetch all employee attendance logs (Admin only).

Leave Management Routes
POST /api/leave/apply - Submit a new leave application.

GET /api/leave/employee/<emp_id> - Fetch an employee's personal leave status.

GET /api/leave/admin/all-requests - Fetch all pending and historical leave requests (Admin only).

POST /api/leave/admin/update-status - Update leave request status to Approved or Disapproved (Admin only).
