# Personal Finance Tracker

A full-stack financial management application designed to help users track income, expenses, budgets, and spending patterns through an intuitive and modern dashboard.

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-green)
![Angular](https://img.shields.io/badge/Angular-21-red)
![MySQL](https://img.shields.io/badge/MySQL-8-blue)
![JWT](https://img.shields.io/badge/JWT-Authentication-yellow)
![License](https://img.shields.io/badge/Status-Active-success)


---

## Overview

Personal Finance Tracker enables users to manage their finances efficiently by tracking transactions, monitoring budgets, analyzing spending behavior, and viewing financial insights through a clean and responsive interface.

The application follows a modern full-stack architecture using Angular, Spring Boot, and MySQL, with additional support for AI-powered extensions.

---

## Key Features

✅ Secure User Authentication (JWT)

✅ Account Management

✅ Income & Expense Tracking

✅ Budget Creation and Monitoring

✅ Interactive Financial Dashboard

✅ Spending Analytics & Visual Reports

✅ User Profile Management

✅ Swagger API Documentation

✅ AI-Powered Finance Assistant (Optional)

✅ Responsive UI for Desktop and Mobile

---

## Project Preview

### Banner

![Dashboard](screenshot/banner.png)

### Dashboard

![Dashboard](screenshot/dashboard.png)

### Accounts

![Dashboard](screenshot/accounts.png)

### Transactions Management

![Transactions](screenshot/transactions.png)

### Budget Tracking

![Budget](screenshot/budgets.png)

### AI Assistant

![Analytics](screenshot/Ai-Assistant.png)

### MCP Assistant

![Analytics](screenshot/mcp.png)

### Multi-Agent System

![Analytics](screenshot/multi-agent.png)

---

## Technology Stack

| Layer | Technology |
|---------|------------|
| Frontend | Angular 21, TypeScript, Angular Material |
| Backend | Java 21, Spring Boot 3.5 |
| Security | Spring Security, JWT |
| Database | MySQL 8 |
| API Docs | Swagger UI, OpenAPI |
| Charts | Chart.js |
| Build Tools | Maven, npm |
| Optional AI | Python, LangChain, ChromaDB, Streamlit |

---

## Application Architecture

```text
┌─────────────────────┐
│     Angular UI      │
└─────────┬───────────┘
          │ REST API
          ▼
┌─────────────────────┐
│  Spring Boot API    │
└─────────┬───────────┘
          │ JPA
          ▼
┌─────────────────────┐
│      MySQL DB       │
└─────────────────────┘
```

---

## Folder Structure

```text
Personal-Finance-Tracker
│
├── Frontend
├── Backend
├── rag
├── mcp_server
├── multi_agent
├── tests
└── Phasewise - UserStories
```

---

## Getting Started

### Prerequisites

- Java 21
- Maven 3.9+
- Node.js 22+
- MySQL 8+
- Git

### Clone Repository

```bash
git clone https://github.com/SurendraPatidar1/Personal-Finance-Tracker.git
cd Personal-Finance-Tracker
```

### Run Backend

```bash
cd Backend
mvn spring-boot:run
```

### Run Frontend

```bash
cd Frontend
npm install
npm start
```

### Application URLs

```text
Frontend : http://localhost:4200
Backend  : http://localhost:8080
Swagger  : http://localhost:8080/swagger-ui/index.html
```

---

## API Modules

| Module | Description |
|----------|-------------|
| Authentication | Login & Registration |
| Accounts | Manage Financial Accounts |
| Transactions | Income & Expense Tracking |
| Budgets | Budget Monitoring |
| Dashboard | Financial Overview |
| Analytics | Spending Analysis |
| Profile | User Information |
| Chatbot | AI Assistant |

---

## Future Enhancements

- Financial Goal Tracking
- Recurring Transactions
- Email Notifications
- PDF Report Generation
- Docker Support
- Cloud Deployment
- Advanced AI Insights
- Multi-user Collaboration

---

## Author

**Surendra Patidar**

GitHub: https://github.com/SurendraPatidar1

LinkedIn: Add your LinkedIn Profile

---

## Project Status

Actively maintained and continuously enhanced with new features, performance improvements, and AI-powered capabilities.
