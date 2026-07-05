# Employee Task Manager

A full-stack admin-only web application to manage employees and their assigned tasks.
Built with **Python FastAPI** (backend), **React + Vite** (frontend), and **MySQL / TiDB Cloud** (database).

---

## Table of Contents

1. [Features](#features)
2. [Tech Stack](#tech-stack)
3. [Project Structure](#project-structure)
4. [Prerequisites](#prerequisites)
5. [Database Setup](#database-setup)
6. [Backend Setup](#backend-setup)
7. [Frontend Setup](#frontend-setup)
8. [Running on Replit](#running-on-replit)
9. [Environment Variables Reference](#environment-variables-reference)
10. [API Reference](#api-reference)
11. [Default Credentials](#default-credentials)

---

## Features

- 🔒 **Admin-only login** — JWT-authenticated, no public registration
- 👥 **Employee management** — Add, view, and remove employees
- ✅ **Task tracking** — Assign tasks per employee with type and completion status
- 📋 **Task types** — Development, Testing, Design, Documentation, Bug Fix, Code Review, Deployment, Meeting, Research, Other
- 🗄️ **Auto-schema** — Database tables are created automatically on first run

---

## Tech Stack

| Layer    | Technology                                      |
|----------|-------------------------------------------------|
| Backend  | Python 3.11, FastAPI, Uvicorn, SQLAlchemy (ORM) |
| Frontend | React 18, Vite, Tailwind CSS, React Query       |
| Database | MySQL 8 / TiDB Cloud (free tier supported)      |
| Auth     | JWT (HS256), token stored in localStorage       |
| Monorepo | pnpm workspaces                                 |

---

## Project Structure

```
.
├── backend/                  # FastAPI Python server
│   ├── main.py               # App entry point
│   ├── database.py           # SQLAlchemy engine + session
│   ├── models.py             # ORM models (Employee, Task)
│   ├── schemas.py            # Pydantic request/response schemas
│   ├── auth.py               # JWT creation & verification
│   ├── routers/
│   │   ├── employees.py      # /api/employees CRUD
│   │   └── tasks.py          # /api/tasks CRUD
│   ├── requirements.txt      # Python dependencies
│   ├── setup_and_run.sh      # ← One-command setup + run script
│   └── .env.example          # Environment variable template
│
├── artifacts/frontend/       # React + Vite frontend
│   └── src/
│       ├── pages/
│       │   ├── login.tsx     # Login page
│       │   └── dashboard.tsx # Main dashboard
│       └── components/
│           ├── task-item.tsx
│           ├── add-employee-modal.tsx
│           └── add-task-modal.tsx
│
└── lib/
    └── api-spec/openapi.yaml # OpenAPI contract (source of truth)
```

---

## Prerequisites

| Tool       | Minimum Version | Install                          |
|------------|-----------------|----------------------------------|
| Python     | 3.9+            | https://www.python.org/downloads |
| Node.js    | 18+             | https://nodejs.org               |
| pnpm       | 8+              | `npm install -g pnpm`            |
| MySQL      | 8+              | or use TiDB Cloud (free)         |

---

## Database Setup

### Option A — TiDB Cloud (recommended, free)

1. Sign up at [tidbcloud.com](https://tidbcloud.com) → create a **Serverless** cluster (free tier).
2. In the cluster dashboard, click **Connect** → copy the **Host**, **Port** (4000), **User**, and **Password**.
3. The app will create the `taskmanager` database and tables automatically on first start.

### Option B — Local MySQL

```bash
# Start MySQL and create the database
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS taskmanager;"
```

Tables (`employees`, `tasks`) are created automatically by SQLAlchemy on server startup — no manual SQL needed.

---

## Backend Setup

### Quick start (one command)

```bash
cd backend
chmod +x setup_and_run.sh
./setup_and_run.sh
```

The script will:
1. Check Python 3.9+ is installed
2. Create a `.venv` virtual environment
3. Install all dependencies from `requirements.txt`
4. Check required environment variables (loads `.env` if present)
5. Start the FastAPI server on `http://0.0.0.0:8000`

### Manual setup

```bash
# 1. Create and activate virtual environment
cd backend
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure environment
cp .env.example .env
nano .env                        # Fill in your MySQL credentials

# 4. Run the server
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Server will be available at:
- API base: `http://localhost:8000/api`
- Interactive docs: `http://localhost:8000/docs`

---

## Frontend Setup

```bash
# From the project root
pnpm install

# Start the frontend dev server
pnpm --filter @workspace/frontend run dev
```

Frontend runs at `http://localhost:5173` (or the port shown in the terminal).

> **Note:** In production/Replit, the proxy routes `/api/*` to the FastAPI backend automatically. In local dev, configure `VITE_API_BASE_URL` or update `vite.config.ts` to proxy `/api` to `http://localhost:8000`.

---

## Running on Replit

Everything is pre-configured. After cloning:

1. **Set secrets** in the Replit Secrets panel (sidebar → 🔒):

   | Secret Key       | Value                        |
   |------------------|------------------------------|
   | `MYSQL_HOST`     | Your cloud DB hostname       |
   | `MYSQL_PORT`     | `4000` (TiDB) or `3306`      |
   | `MYSQL_USER`     | Your DB username             |
   | `MYSQL_PASSWORD` | Your DB password             |
   | `MYSQL_DATABASE` | `taskmanager`                |
   | `SESSION_SECRET` | A long random string         |

2. **Start workflows** — Replit starts them automatically, or hit ▶ Run.

3. Open the preview pane → login with `admin` / `admin123`.

---

## Environment Variables Reference

| Variable         | Required | Default      | Description                              |
|------------------|----------|--------------|------------------------------------------|
| `MYSQL_HOST`     | ✅ Yes   | —            | MySQL/TiDB hostname                      |
| `MYSQL_PORT`     | ✅ Yes   | `3306`       | MySQL port (TiDB uses 4000)              |
| `MYSQL_USER`     | ✅ Yes   | —            | Database username                        |
| `MYSQL_PASSWORD` | ✅ Yes   | —            | Database password                        |
| `MYSQL_DATABASE` | ✅ Yes   | `taskmanager`| Database name                            |
| `SESSION_SECRET` | ✅ Yes   | —            | JWT signing key (use a long random value)|
| `ADMIN_USERNAME` | ⚠️ Opt  | `admin`      | Login username                           |
| `ADMIN_PASSWORD` | ⚠️ Opt  | `admin123`   | Login password — **change in production**|
| `PORT`           | ⚠️ Opt  | `8000`       | Server port                              |
| `HOST`           | ⚠️ Opt  | `0.0.0.0`   | Server bind address                      |

> ⚠️ Never commit your `.env` file. It is listed in `.gitignore`.

---

## API Reference

| Method | Endpoint                  | Auth | Description              |
|--------|---------------------------|------|--------------------------|
| POST   | `/api/auth/login`         | —    | Login → returns JWT      |
| GET    | `/api/employees`          | ✅   | List all employees+tasks |
| POST   | `/api/employees`          | ✅   | Add employee             |
| PUT    | `/api/employees/{id}`     | ✅   | Update employee          |
| DELETE | `/api/employees/{id}`     | ✅   | Remove employee + tasks  |
| GET    | `/api/tasks`              | ✅   | List tasks (filterable)  |
| POST   | `/api/tasks`              | ✅   | Create task              |
| PATCH  | `/api/tasks/{id}`         | ✅   | Update task status/type  |
| DELETE | `/api/tasks/{id}`         | ✅   | Delete task              |

Full interactive docs available at `http://localhost:8000/docs` when the server is running.

---

## Default Credentials

| Field    | Value      |
|----------|------------|
| Username | `admin`    |
| Password | `admin123` |

> Change these via the `ADMIN_USERNAME` and `ADMIN_PASSWORD` environment variables before going to production.

---

## License

MIT
