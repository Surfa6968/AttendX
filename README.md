# AttendX – QR Code Attendance Management System

<p align="center">
  <strong>A Smart, Digital, and Efficient Attendance Management Platform</strong>
</p>

AttendX is a web-based **QR Code Attendance Management System** designed to simplify and modernize attendance tracking in educational institutions. The platform enables administrators, lecturers, and students to manage and monitor attendance through an intuitive interface and QR-based attendance workflows.

The system aims to reduce manual attendance recording, improve accuracy, and provide an efficient digital attendance experience.

---

## 🚀 Key Features

### 👨‍💼 1. Admin Dashboard
- Manage student and lecturer accounts.
- Manage courses and academic information.
- Monitor overall attendance statistics.
- View institutional attendance activities.

### 👨‍🏫 2. Lecturer Dashboard
- Manage assigned courses.
- Generate QR codes for attendance sessions.
- Monitor student attendance records.
- View course-related attendance information.

### 🎓 3. Student Dashboard
- Access personal dashboard.
- Participate in QR-based attendance sessions.
- View attendance records and attendance history.

### 📱 4. QR Code Attendance System
- Generate QR codes for attendance sessions.
- Support QR-based attendance recording.
- Simplify the attendance process.
- Reduce manual attendance management.

### 📊 5. Attendance Management
- Maintain digital attendance records.
- Monitor attendance statistics.
- Organize attendance information by courses and sessions.

### 📤 6. Data Management
- Centralized MySQL database.
- Backend API integration.
- Structured management of users, roles, courses, and attendance records.

---

## 💻 Technology Stack

### Frontend
- React.js
- Vite
- JavaScript (ES6+)
- HTML5
- CSS3
- React Router DOM
- Axios
- React QR Code
- XLSX
- File Saver

### Backend
- PHP
- REST API
- MySQL
- PHP Session Management

### Database
- MySQL
- phpMyAdmin

### Development Tools
- Visual Studio Code
- Git
- GitHub
- XAMPP
- Node.js
- npm

---

## 🏗️ Project Architecture

```text
AttendX/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── layouts/
│   │   ├── context/
│   │   ├── services/
│   │   └── assets/
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── api/
│   ├── config/
│   └── uploads/
│
├── database/
│
├── .gitignore
└── README.md
```

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Node.js (v18 or higher)
- npm
- PHP
- MySQL
- XAMPP
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Surfa6968/AttendX.git

cd AttendX
```

### 2. Configure the Database

1. Start Apache and MySQL using XAMPP.
2. Open phpMyAdmin:

   `http://localhost/phpmyadmin`

3. Create a MySQL database named:

```sql
CREATE DATABASE seusl_qr_attendx;
```

4. Import the SQL database file provided in the `database/` directory.
5. Configure the backend database connection settings with your local MySQL credentials.

### 3. Configure and Run the Backend

Place the project inside your XAMPP `htdocs` directory if you are using the local Apache server.

Example:

```text
C:\xampp\htdocs\AttendX
```

Configure the database connection and start Apache and MySQL.

The backend API should be accessible through:

```text
http://localhost/AttendX/backend/api
```

Adjust the API URL according to your local project configuration.

### 4. Configure and Run the Frontend

Open a new terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Configure the frontend API base URL to point to your backend:

```env
VITE_API_BASE_URL=http://localhost/AttendX/backend/api
```

Start the development server:

```bash
npm run dev
```

Open the application:

```text
http://localhost:5173
```

---

## 🔐 User Roles

AttendX provides role-based access for three main user categories.

| Role | Responsibilities |
|---|---|
| Admin | User, lecturer, student, and course management |
| Lecturer | Course management and attendance sessions |
| Student | QR attendance participation and attendance history |

---

## 🎯 Project Objectives

- Digitize traditional attendance management processes.
- Reduce paperwork and manual attendance errors.
- Improve attendance monitoring and record management.
- Provide role-based access for institutional users.
- Introduce QR technology into educational attendance workflows.

---

## 🔮 Future Enhancements

- Enhanced QR code validation and session security.
- Real-time attendance notifications.
- Advanced attendance analytics and reporting.
- Mobile-friendly attendance experience.
- Improved reporting and export functionality.

---

## 👨‍💻 Developer

**Surfa Sahthi**

GitHub: [@Surfa6968](https://github.com/Surfa6968)

Project: [AttendX – QR Code Attendance Management System](https://github.com/Surfa6968/AttendX)

---

## 📄 License

This project is available under the MIT License if the repository's LICENSE file specifies that license.

---

<p align="center">
  <strong>AttendX – Making Attendance Smarter, Faster, and Easier.</strong>
</p>
