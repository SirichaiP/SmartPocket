# 💰 SmartPocket Finance System

Enterprise-grade Personal Finance Management Web Application built with:

- Angular 20
- .NET 9 Web API
- SQL Server
- Clean Architecture
- CQRS Pattern
- JWT Authentication
- Docker Ready

---

# 📌 Project Overview

SmartPocket is a modern enterprise-grade personal finance management platform designed to help users:

✅ Track income and expenses  
✅ Manage savings goals  
✅ Visualize financial health  
✅ Generate reports and analytics  
✅ Securely manage financial data

This project follows modern enterprise software architecture practices and clean coding principles.

---

# 🏗️ System Architecture

```txt
┌──────────────────────────────────────────────┐
│               Angular 20 SPA                 │
│       AdminLTE + Bootstrap 5 UI              │
└──────────────────────┬───────────────────────┘
                       │ HTTPS / REST API
┌──────────────────────▼───────────────────────┐
│              .NET 9 Web API                  │
│         Clean Architecture + CQRS            │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│               SQL Server 2022                │
└──────────────────────────────────────────────┘
```

---

# 🧠 Architecture Principles

This project implements:

- Clean Architecture
- CQRS Pattern
- Repository Pattern
- SOLID Principles
- JWT Authentication
- Signal-based State Management
- Enterprise Folder Structure

---

# 🧱 Technology Stack

## Frontend

| Technology | Version |
|---|---|
| Angular | 20 |
| TypeScript | Latest |
| Bootstrap | 5 |
| AdminLTE | 3 |
| RxJS | Latest |

---

## Backend

| Technology | Version |
|---|---|
| .NET | 9 |
| ASP.NET Core Web API | 9 |
| Entity Framework Core | 9 |
| MediatR | Latest |
| FluentValidation | Latest |
| AutoMapper | Latest |
| Serilog | Latest |

---

## Database

| Technology |
|---|
| SQL Server 2022 |

---

# 📂 Solution Structure

```txt
SmartPocket/
│
├── backend/
│   ├── SmartPocket.Domain/
│   ├── SmartPocket.Application/
│   ├── SmartPocket.Infrastructure/
│   └── SmartPocket.API/
│
├── frontend/
│   └── smartpocket-frontend/
│
└── tests/
    ├── SmartPocket.Domain.Tests/
    ├── SmartPocket.Application.Tests/
    └── SmartPocket.API.Integration.Tests/
```

---

# 🔥 Features

# 🔐 Authentication Module

- Register
- Login
- JWT Authentication
- Refresh Token
- Change Password
- User Profile
- Role-based Authorization

---

# 📊 Dashboard Module

- Income Summary
- Expense Summary
- Current Balance
- Savings Progress
- Expense Pie Chart
- Monthly Income/Expense Chart

---

# 💵 Income Management

- Add Income
- Edit Income
- Delete Income
- Pagination
- Search
- Filtering
- Category Management

---

# 💸 Expense Management

- Add Expense
- Edit Expense
- Delete Expense
- Expense Categories
- Payment Methods
- Search & Filtering

---

# 🏦 Savings Goal Management

- Create Goal
- Deposit Money
- Withdraw Money
- Goal Progress Tracking
- Savings Transaction History

---

# 📈 Reports Module

- Daily Report
- Monthly Report
- Yearly Report
- Category Analytics
- Export Report

---

# 👨‍💼 Admin Module

- User Management
- Audit Logs
- System Configuration
- Role Management

---

# 🔐 Security Features

- JWT Access Token
- Refresh Token Rotation
- HTTPS Only
- Input Validation
- SQL Injection Protection
- XSS Protection
- Soft Delete
- Audit Logging
- Role-based Access Control

---

# 🚀 Getting Started

# 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/smartpocket.git
cd smartpocket
```

---

# 2️⃣ Setup Backend

## Create Solution

```bash
dotnet new sln -n SmartPocket
```

---

## Restore NuGet Packages

```bash
dotnet restore
```

---

## Configure Database Connection

Update:

```txt
SmartPocket.API/appsettings.json
```

Example:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=.;Database=SmartPocketDb;Trusted_Connection=True;TrustServerCertificate=True;"
}
```

---

## Run Database Migration

```bash
dotnet ef database update \
--project SmartPocket.Infrastructure \
--startup-project SmartPocket.API
```

---

## Run API

```bash
cd SmartPocket.API
dotnet run
```

API URL:

```txt
https://localhost:5001
```

Swagger URL:

```txt
https://localhost:5001/swagger
```

---

# 3️⃣ Setup Frontend

```bash
cd smartpocket-frontend
npm install
```

---

## Install UI Dependencies

```bash
npm install bootstrap admin-lte @fortawesome/fontawesome-free
```

---

## Start Angular Application

```bash
ng serve
```

Frontend URL:

```txt
http://localhost:4200
```

---

# 🗃️ Database Tables

Main Tables:

- Users
- Incomes
- Expenses
- IncomeCategories
- ExpenseCategories
- PaymentMethods
- SavingsGoals
- SavingsTransactions
- AuditLogs
- SystemConfigurations

---

# 🔄 CQRS Structure

```txt
Controller
   │
   ├── Command → Handler → Repository → Database
   │
   └── Query   → Handler → DbContext → Database
```

---

# 📌 API Standards

Base URL:

```txt
/api/v1/
```

Example API Response:

```json
{
  "success": true,
  "message": "Operation completed",
  "data": {},
  "errors": null,
  "timestamp": "2025-01-01T00:00:00Z"
}
```

---

# 🧪 Testing

Test Projects:

```txt
tests/
├── SmartPocket.Domain.Tests
├── SmartPocket.Application.Tests
└── SmartPocket.API.Integration.Tests
```

Testing Types:

- Unit Tests
- Integration Tests
- API Tests

---

# 🐳 Docker Support

## Build Docker Image

```bash
docker build -t smartpocket-api .
```

---

## Run Docker Container

```bash
docker run -p 8080:8080 smartpocket-api
```

---

# 🔄 CI/CD Recommendation

Recommended Platforms:

- GitHub Actions
- Azure DevOps
- GitLab CI/CD

Pipeline Suggestions:

✅ Build  
✅ Test  
✅ Docker Build  
✅ Deploy

---

# 📚 Recommended Learning Topics

This project is suitable for learning:

- Clean Architecture
- CQRS
- Repository Pattern
- JWT Authentication
- Angular Signals
- EF Core
- Docker
- CI/CD
- Enterprise Project Structure
- SOLID Principles

---

# 📌 Development Workflow

```txt
Feature
 → Entity
 → Repository
 → Command/Query
 → Validator
 → API
 → Frontend Service
 → UI Component
 → Testing
```

---

# 🌍 Future Enhancements

- Mobile Application
- AI Spending Recommendation
- Notification System
- Open Banking Integration
- Multi-language Support
- Dark Mode
- Microservices Architecture

---

# 👨‍💻 Recommended Tools

| Tool | Purpose |
|---|---|
| Visual Studio 2022 | Backend Development |
| VS Code | Frontend Development |
| SSMS | Database Management |
| Postman | API Testing |
| Docker Desktop | Containerization |

---

# 📄 License

This project is intended for:

- Educational Purposes
- Portfolio Projects
- Enterprise Architecture Learning
- Full Stack Development Practice

---

# ⭐ Recommended Starting Point

Start implementing:

```txt
Authentication Module
```

Because authentication is the foundation of the entire system.

---

# 👨‍🏫 Author

## Mr. Sirichai Phonsuwan

Enterprise Full Stack Developer

SmartPocket Finance System  
Enterprise Full Stack Architecture Learning Project

Built with ❤️ using:

- Angular 20
- .NET 9
- SQL Server
- Clean Architecture
- CQRS