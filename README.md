# VYZOR — Integrated Backend Management & AI Automation Platform

![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.116-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-Automated_Tests-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

VYZOR is a production-grade backend engine designed for multi-tenant data management, business indicator calculation, process automation, and modular external integrations. 

Built with **Python 3.11** and **FastAPI**, VYZOR handles authentication, database migrations via **Alembic**, asynchronous background task execution, and credential-encrypted connector management.

---

## 🏗️ Backend Architecture Overview

```
 ┌─────────────────────────────────────────────────────────┐
 │                   FastAPI Application                   │
 ├──────────────┬──────────────┬──────────────┬────────────┤
 │ Auth (JWT)   │ Multi-Tenant │ Connector    │ Task       │
 │ & Security   │ Data Routing │ Registry     │ Scheduler  │
 └──────┬───────┴──────┬───────┴──────┬───────┴─────┬──────┘
        │              │              │             │
 ┌──────▼──────────────▼──────────────▼─────────────▼──────┐
 │             SQLAlchemy 2.0 ORM & Alembic                │
 └─────────────────────────────┬───────────────────────────┘
                               │
 ┌─────────────────────────────▼───────────────────────────┐
 │                  PostgreSQL Database                    │
 └─────────────────────────────────────────────────────────┘
```

---

## ⚡ Core Features

- **Multi-Tenant Context Isolation:** Tenant-aware query routing (`_importacoes_por_contexto`) enforcing data isolation per client account.
- **OAuth2 & JWT Authentication:** Secure registration, password hashing (`bcrypt`), access tokens, and admin role-based authorization (`APIRouter` dependencies).
- **Modular Connector Engine:** Extensible `ConnectorRegistry` for connecting external data sources (e.g., MySQL read-only replicas, HubSpot CRM) with automated health checks.
- **Data Persistence & Migrations:** Versioned database migrations using **Alembic** and SQLAlchemy 2.0 ORM models.
- **Background Task Scheduling:** Integrated `scheduler_service` (APScheduler/lifespan management) for background indicator materialization and automated cleanup tasks.
- **Report & Document Export:** Automated PDF export (`markdown_to_pdf_bytes`) and Excel report generation (`gerar_excel_relatorio`).

---

## 🛠️ Project Structure

```text
vyzor-saas/
├── backend/
│   ├── app/                    # Primary FastAPI Application
│   │   ├── main.py             # Application entrypoint & lifespan
│   │   ├── auth.py             # JWT token generation & password security
│   │   ├── models.py           # SQLAlchemy database schemas
│   │   ├── crud.py             # Data access layer & business logic
│   │   ├── schemas.py          # Pydantic v2 validation models
│   │   ├── database.py         # DB connection pooling & session handlers
│   │   ├── scheduler_service.py # Background task execution
│   │   ├── conectores/         # Modular integration registry (HubSpot, MySQL)
│   │   └── routes/             # Isolated router endpoints
│   └── tests/                  # Pytest automated test suite
├── alembic/                    # Database migration scripts
├── alembic.ini                 # Alembic configuration
└── requirements.txt            # Python dependencies
```

---

## 🚀 Quickstart & Local Execution

### Prerequisites
- **Python 3.11+**
- **PostgreSQL Database** instance

### 1. Environment Setup

Clone the repository and install dependencies:

```bash
git clone https://github.com/luccalck/vyzor-saas.git
cd vyzor-saas
pip install -r requirements.txt
```

### 2. Database Configuration

Set your environment variables in a `.env` file:

```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/vyzor_db
SECRET_KEY=your_secure_jwt_secret_key
ENABLE_JOBS=true
```

Run migrations using Alembic:

```bash
alembic upgrade head
```

### 3. Launching the Backend Server

Start the FastAPI server via Uvicorn:

```bash
cd backend
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Access interactive API documentation at:
- **Swagger UI:** `http://127.0.0.1:8000/docs`
- **ReDoc:** `http://127.0.0.1:8000/redoc`

---

## 🧪 Testing

Execute automated test suites using `pytest`:

```bash
pytest backend/tests
```

---

## 📌 Development Status

> **Status: Core Engine Active & Under Continuous Engineering.**  
> The core authentication, relational models, multi-tenant routing, and connector pipeline are fully operational. Additional connector providers and advanced analytics endpoints are continuously added.
