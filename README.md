# Personal Finance Tracker

A full-stack personal finance application for tracking accounts, transactions, budgets, and spending insights. The project pairs an Angular client with a Java Spring Boot REST API and a MySQL database, with optional Python-based AI utilities.

## Features

- JWT-based registration and login
- Create and manage accounts, transactions, and budgets
- Dashboard summaries, analytics, and budget alerts
- Responsive Angular interface with charts
- API documentation generated with OpenAPI/Swagger
- Optional chatbot, MCP, and multi-agent experiments

## Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | Angular 21, TypeScript, Angular Material, Chart.js |
| Backend | Java 21, Spring Boot 3.5, Spring MVC, Spring Security, Spring Data JPA |
| Database | MySQL 8+ |
| API documentation | Springdoc OpenAPI / Swagger UI |
| Optional AI | Python, LangChain, ChromaDB, Streamlit |

## Architecture

```text
Browser
  └── Angular SPA (localhost:4200)
        └── /api proxy
              └── Spring Boot REST API (localhost:8080)
                    └── Spring Data JPA
                          └── MySQL (localhost:3306)

Optional: Spring Boot chatbot integration ── Python RAG bridge (rag/)
```

The main application is in `Frontend/` and `Backend/`. The `rag/`, `mcp_server/`, and `multi_agent/` folders contain optional AI-related components and are not required to run the core finance tracker.

## Setup

### Prerequisites

- Git
- Java 21
- Maven 3.9.9 or newer
- Node.js 22.12+ and npm 10+
- MySQL 8+ running locally on port `3306`
- Python 3.11+ only if you want to use the optional RAG chatbot

### 1. Clone the repository

```bash
git clone <repository-url>
cd <repository-directory>
```

### 2. Configure the backend

Create a MySQL user/password for local development. The application creates the `finance_tracker` database on first startup when the configured MySQL account has permission to do so.

In PowerShell, set the backend configuration in the same terminal used to start the backend. Replace the database values with your local MySQL credentials:

```powershell
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "your-local-mysql-password"
$rng = [Security.Cryptography.RandomNumberGenerator]::Create()
$bytes = New-Object byte[] 48
$rng.GetBytes($bytes)
$env:JWT_SECRET = [Convert]::ToBase64String($bytes)
$rng.Dispose()

Set-Location Backend
mvn spring-boot:run
```

The backend listens on `http://localhost:8080`. `DB_USERNAME`, `DB_PASSWORD`, and `JWT_SECRET` are read from the environment; do not commit real credentials. The backend configuration uses local MySQL at `localhost:3306` and the `finance_tracker` schema.

### 3. Start the frontend

In a second terminal:

```powershell
Set-Location Frontend
npm ci
npm start
```

Open `http://localhost:4200`. The Angular development server proxies `/api` requests to the backend at `http://localhost:8080`.

### 4. Optional Python RAG chatbot

The core application does not need the Python packages. To enable the optional RAG component, install Python 3.11+ and the dependencies listed in `rag/requirements.txt`, then configure any provider credentials required by the AI service. See `rag/.env.example` for the supported optional settings; keep actual credentials in a local, untracked environment file.

## API Information

All primary endpoints use the `/api/v1` prefix. Authenticated endpoints require a bearer token returned by the login/register endpoints.

| Resource | Endpoints |
| --- | --- |
| Authentication | `POST /api/v1/auth/register`, `POST /api/v1/auth/login` |
| Dashboard | `GET /api/v1/dashboard` |
| Accounts | `GET`, `POST /api/v1/accounts`; `GET`, `PUT`, `DELETE /api/v1/accounts/{id}`; `GET /api/v1/accounts/{id}/summary` |
| Transactions | `GET`, `POST /api/v1/transactions`; `PUT`, `DELETE /api/v1/transactions/{id}` |
| Budgets | `GET`, `POST /api/v1/budgets`; `PUT`, `DELETE /api/v1/budgets/{id}` |
| User profile | `GET`, `PUT /api/v1/users/profile` |
| Analytics | `GET /api/v1/analytics/query` |
| Chatbot | `POST /api/v1/chatbot/ask` |
| MCP integration | `/api/v1/mcp/*` |

Interactive API documentation is available at `http://localhost:8080/swagger-ui/index.html`; the OpenAPI document is at `http://localhost:8080/api-docs`.

## Screenshots

_Add application screenshots here after capturing the current UI._

<!-- Example: ![Dashboard](docs/screenshots/dashboard.png) -->

## Repository Layout

```text
Backend/                 Spring Boot API and Maven build
Frontend/                Angular application and npm lockfile
rag/                     Optional Python RAG integration
mcp_server/              Optional MCP server components
multi_agent/             Optional multi-agent components
tests/                   Project test assets
Phasewise - UserStories/ Supporting project documentation
```

Generated dependencies, build output, caches, local environments, logs, editor state, and generated ZIP archives are excluded from source control. The checked-in frontend lockfile supports reproducible installation with `npm ci`; Maven resolves backend dependencies from `pom.xml`.

## Future Enhancements

- Add automated end-to-end coverage for key finance workflows
- Add containerized local development for the API and MySQL
- Improve API examples and expand endpoint-level documentation
- Add deployment automation and production observability
- Continue developing the optional RAG, MCP, and multi-agent integrations
