# MediCare – MERN Patient Management System

A full-stack healthcare management platform designed to simplify hospital operations through patient management, doctor scheduling, appointment booking, prescription management, and role-based access control.

🌐 **Live Demo:** https://medicare-seven-phi.vercel.app/

💻 **Repository:** https://github.com/vanshvj2005/Medi-Care

---

## Overview

MediCare is a MERN-based Patient Management System that streamlines interactions between patients, doctors, and administrators.

The platform provides secure authentication, organized patient records, doctor availability management, appointment workflows, and prescription tracking through a centralized application.

## Features

- **Authentication:** JWT-based authentication and authorization.
- **Role-Based Access:** Separate access for Admins, Doctors, and Patients.
- **Doctor Management:** Doctor schedules and availability management.
- **Appointment Management:** Book, view, and cancel appointments.
- **Prescription Management:** Generate and track patient prescriptions.
- **Patient Records:** Secure management of patient information.
- **Input Validation:** Request validation using express-validator.
- **Error Handling:** Centralized error handling and logging.
- **API Documentation:** Swagger documentation and Postman-ready endpoints.
- **CI/CD:** GitHub Actions workflow integration.

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | Node.js, Express.js |
| Frontend | React.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt |
| Validation | express-validator |
| Configuration | dotenv |
| Development | nodemon |
| API Documentation | Swagger, Postman |
| CI/CD | GitHub Actions |

## Project Structure

```text
Medi-Care/
│
├── backend/
│   ├── models/
│   ├── routes/
│   ├── createAdmin.js
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── ml-model-api/
│   ├── index.html
│   └── package.json
│
├── .github/
│   └── workflows/
│
├── assets/
├── Requirements.txt
└── README.md
```

## Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/vanshvj2005/Medi-Care.git
cd Medi-Care
```

### 2. Setup the backend

```bash
cd backend
npm install
```

### 3. Configure environment variables

Create a `.env` file inside the `backend/` directory:

```env
PORT=5001
MONGODB_URI=mongodb://localhost:27017/doctor_meds
JWT_SECRET=your_jwt_secret
```

Replace the example values with your actual configuration. Never commit credentials or secrets.

### 4. Start the backend

```bash
npm run dev
```

### 5. Setup the frontend

Open another terminal:

```bash
cd frontend
npm install
```

### 6. Start the frontend

```bash
npm run dev
```

Open the local frontend URL provided by Vite.

## Application Workflow

1. Users authenticate through the login system.
2. Access is controlled according to user roles.
3. Patients can manage appointments and view their records.
4. Doctors manage schedules and patient-related workflows.
5. Administrators manage hospital operations.
6. Prescriptions and appointment information are maintained through the platform.

## Security & Backend Design

- JWT-based authentication.
- Password hashing using bcrypt.
- Role-based authorization.
- Input validation using express-validator.
- Centralized error handling.
- Environment-based configuration.

## Future Improvements

- Appointment conflict prevention and concurrency handling.
- Automated appointment reminders.
- Enhanced patient analytics.
- Improved doctor availability management.
- Expanded automated integration testing.

## Live Application

**MediCare:** https://medicare-seven-phi.vercel.app/

**GitHub:** https://github.com/vanshvj2005/Medi-Care

---

## Project Attribution

This repository is maintained and extended by **Vansh Jain**.

The project builds upon an existing implementation. Original source-code attribution and applicable licence terms should be retained.
