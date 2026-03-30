# Task Manager API

> A production-ready REST API for managing tasks and projects with real-time updates, background jobs, and role-based access control.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | FastAPI + Python 3.12 |
| Database | PostgreSQL 16 (async via SQLAlchemy + asyncpg) |
| Migrations | Alembic |
| Cache / Broker | Redis 7 |
| Background Jobs | Celery |
| Real-time | WebSockets |
| Authentication | JWT (access + refresh tokens) |
| Containerization | Docker + docker-compose |
| Testing | Pytest + pytest-asyncio |
| CI/CD | GitHub Actions |

---

## Features

- **Authentication** — registration, login, token refresh, logout
- **Role-based access** — `admin`, `manager`, `user` roles with fine-grained permissions
- **Projects** — create projects, manage members, archive
- **Tasks** — full CRUD, assignees, deadlines, statuses, priorities
- **Comments** — per-task comments with mention support
- **Real-time** — live task status updates via WebSocket
- **Notifications** — deadline email reminders via Celery

---

## Getting Started

### Prerequisites

- Docker + Docker Desktop
- Python 3.12+

### 1. Clone the repository

```bash
git clone https://github.com/username/task-manager.git
cd task-manager
```

### 2. Configure environment variables

```bash
cp .env.example .env
# Edit .env with your values
```

### 3. Start infrastructure

```bash
docker compose up -d
```

### 4. Set up the virtual environment

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 5. Run database migrations

```bash
alembic upgrade head
```

### 6. Start the application

```bash
uvicorn app.main:app --reload
```

### 7. Start the Celery worker (separate terminal)

```bash
celery -A app.core.celery worker --loglevel=info
```

App is running at: **http://localhost:8000**

Swagger docs: **http://localhost:8000/docs**

---

## Project Structure

```
task-manager/
├── app/
│   ├── api/
│   │   ├── v1/
│   │   │   ├── auth.py        # Authentication endpoints
│   │   │   ├── users.py       # User endpoints
│   │   │   ├── projects.py    # Project endpoints
│   │   │   ├── tasks.py       # Task endpoints
│   │   │   └── websockets.py  # WebSocket endpoints
│   │   ├── deps.py            # Dependencies (get_current_user, etc.)
│   │   └── router.py          # Main API router
│   ├── core/
│   │   ├── config.py          # Settings via pydantic-settings
│   │   ├── security.py        # JWT, password hashing
│   │   └── celery.py          # Celery configuration
│   ├── models/                # SQLAlchemy models
│   ├── schemas/               # Pydantic schemas
│   ├── services/              # Business logic
│   ├── db/
│   │   └── tasks.py           # Celery tasks
│   └── main.py                # Application entry point
├── tests/
│   ├── test_auth.py
│   ├── test_tasks.py
│   └── conftest.py
├── alembic/                   # Database migrations
├── .env.example
├── docker-compose.yml
├── Dockerfile
└── requirements.txt
```

---

## API Reference

### Auth
```
POST   /api/v1/auth/register          Register a new user
POST   /api/v1/auth/login             Obtain access + refresh tokens
POST   /api/v1/auth/refresh           Refresh access token
POST   /api/v1/auth/logout            Revoke token
```

### Users
```
GET    /api/v1/users/me               Get current user profile
PATCH  /api/v1/users/me               Update current user profile
GET    /api/v1/users/{id}             Get user by ID (admin only)
```

### Projects
```
GET    /api/v1/projects               List projects
POST   /api/v1/projects               Create a project
GET    /api/v1/projects/{id}          Get project details
PATCH  /api/v1/projects/{id}          Update a project
DELETE /api/v1/projects/{id}          Delete a project
POST   /api/v1/projects/{id}/members  Add a member
```

### Tasks
```
GET    /api/v1/tasks                  List tasks (with filters)
POST   /api/v1/tasks                  Create a task
GET    /api/v1/tasks/{id}             Get task details
PATCH  /api/v1/tasks/{id}             Update a task
DELETE /api/v1/tasks/{id}             Delete a task
POST   /api/v1/tasks/{id}/assign      Assign a user to a task
```

### WebSocket
```
WS     /api/v1/ws/{project_id}        Real-time project updates
```

---

## Running Tests

```bash
pytest                    # Run all tests
pytest -v                 # Verbose output
pytest tests/test_auth.py # Single file
pytest --cov=app          # With coverage report
```

---

## Environment Variables

Copy `.env.example` to `.env` and fill in the values:

```env
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/taskmanager
REDIS_URL=redis://localhost:6379
SECRET_KEY=your-super-secret-key-change-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

# Email (for Celery notifications)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your@email.com
SMTP_PASSWORD=your-app-password
```

---

## Design Decisions

- **Fully async** — all database queries use `asyncpg` for non-blocking I/O
- **Dependency injection** — auth and DB sessions injected via FastAPI `Depends()`
- **Service layer** — business logic is separated from route handlers
- **Pydantic v2** — strict input validation and response serialization
- **Alembic** — versioned database schema with rollback support

---

## License

MIT
