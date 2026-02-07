# HRIS Project Structure

This repository contains the structure of the HRIS project covering backend, frontend, and database, along with the requested features.

## Directory Structure

```plaintext
hris/
├── backend/
│   ├── app/
│   │   ├── models/
│   │   │   ├── employee.js
│   │   │   ├── payroll.js
│   │   │   ├── leave.js
│   │   │   ├── performance.js
│   │   │   ├── benefits.js
│   │   │   └── attendance.js
│   │   ├── routes/
│   │   │   ├── employeeRoutes.js
│   │   │   ├── payrollRoutes.js
│   │   │   ├── leaveRoutes.js
│   │   │   ├── performanceRoutes.js
│   │   │   ├── benefitsRoutes.js
│   │   │   └── attendanceRoutes.js
│   │   ├── controllers/
│   │   ├── middleware/
│   │   └── app.js
│   ├── config/
│   ├── tests/
└── frontend/
    ├── public/
    ├── src/
    │   ├── components/
    │   │   ├── EmployeeManagement.js
    │   │   ├── Payroll.js
    │   │   ├── LeaveManagement.js
    │   │   ├── PerformanceReviews.js
    │   │   ├── Benefits.js
    │   │   └── AttendanceTracking.js
    │   ├── pages/
    │   ├── styles/
    │   └── App.js
    ├── package.json
    └── README.md
```  

## Features
### Employee Management
- Create, read, update, and delete employee records.

### Payroll
- Manage employee payroll including salary calculations and payslips.

### Leave Management
- Track employee leaves and approvals.

### Performance Reviews
- Conduct and manage employee performance evaluations.

### Benefits
- Manage employee benefits information and enrollment.

### Attendance Tracking
- Record and track employee attendance.