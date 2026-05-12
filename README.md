# 🎓 BLU HOME - School Report Card Management Portal

A comprehensive, fully automated **multi-user school report card management system** with payments, customization, and hierarchical access control.

## 🌟 Key Features

### 👥 User Roles & Permissions
| Role | Permissions |
|------|------------|
| **BLU HOME Operator** | Full platform control, manage subscriptions, monitor schools, analytics |
| **School Admin** | Register school, manage teachers, customize templates, view payments |
| **Teacher** | Upload student scores, view class data, submit reports |
| **Classmaster/Result Officer** | Approve reports, generate & print report cards |
| **Student** | View personal scores, download report cards |
| **Parent** | Access child's report, pay school fees |

### ✨ Core Functionalities
- ✅ School Registration & Customization
- ✅ Student Database Management (CSV Upload, Manual Entry)
- ✅ Automated Report Card Generation with Grade Calculation
- ✅ Payment Integration (Paystack, Flutterwave)
- ✅ Parent Fee Payment Portal
- ✅ Multi-format Export (PDF, Email, Download)
- ✅ Role-Based Access Control (RBAC)
- ✅ Email & SMS Notifications
- ✅ Analytics Dashboard
- ✅ Audit Logs & Security

## 🏗️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Frontend** | React.js, Axios, Redux, Tailwind CSS |
| **Backend** | Node.js, Express.js, JWT |
| **Database** | PostgreSQL 12+ |
| **File Storage** | AWS S3 / Local Storage |
| **PDF Generation** | PDFKit, jsPDF |
| **Payments** | Paystack, Flutterwave API |
| **Email** | Nodemailer |
| **Containerization** | Docker, Docker Compose |

## 🚀 Quick Start

### Prerequisites
- Node.js v14+
- PostgreSQL 12+
- npm or yarn

### Backend Setup
```bash
cd backend
npm install
cp .env.example .env
npm run migrate
npm start
