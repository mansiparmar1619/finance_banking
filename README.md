# Finance Backend API

A production-grade **FastAPI + PostgreSQL + SQLAlchemy (async) + JWT** backend designed for managing personal financial records.

---

## ⚙️ Tech Stack

- **Framework:** FastAPI  
- **Database:** PostgreSQL (asyncpg)  
- **ORM:** SQLAlchemy 2.0 (async)  
- **Authentication:** JWT using python-jose + bcrypt  
- **Configuration:** pydantic-settings (.env)  
- **Testing:** pytest-asyncio + httpx + SQLite (in-memory)  

---

## 📁 Project Structure

```
app/
├── api/
│   ├── dependencies.py
│   └── v1/
│       ├── router.py
│       └── endpoints/
│           ├── auth.py
│           ├── users.py
│           ├── records.py
│           └── summary.py
├── core/
│   ├── config.py
│   ├── database.py
│   ├── security.py
│   └── logging.py
├── models/
│   ├── user.py
│   └── financial_record.py
├── repositories/
│   ├── base_repository.py
│   ├── user_repository.py
│   └── record_repository.py
├── schemas/
│   ├── user.py
│   ├── auth.py
│   ├── financial_record.py
│   └── summary.py
├── services/
│   ├── auth_service.py
│   ├── user_service.py
│   ├── record_service.py
│   └── summary_service.py
└── main.py

tests/
├── conftest.py
├── test_auth.py
├── test_users.py
└── test_records.py
```

---

## 🚀 Quick Start

### 1. Clone & Create Virtual Environment

```bash
cd Zoryny
python -m venv venv
venv\Scripts\activate   # Windows
```

---

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 3. Configure Environment

```bash
cp .env.example .env
```

Update `.env` with:

```env
DATABASE_URL=postgresql+asyncpg://username:password@localhost:5432/finance_db
SECRET_KEY=your_secret_key_here
```

---

### 4. Set Up Database

Ensure PostgreSQL is running and create the database:

```sql
CREATE DATABASE finance_db;
```

Run Alembic migrations:

```bash
python -m alembic revision --autogenerate
python -m alembic upgrade head
```

👉 Alternative (without Alembic):

```python
await conn.run_sync(Base.metadata.create_all)
```

---

### 5. Run Server

```bash
uvicorn app.main:app --reload
```

Access Swagger UI:

👉 http://127.0.0.1:8000/docs

---

## 🔌 API Endpoints

### Auth

- `POST /api/v1/auth/register` → Register user  
- `POST /api/v1/auth/login` → Login and receive JWT  

---

### Users (requires auth)

- `POST /api/v1/users/` → Admin only  
- `GET /api/v1/users/` → Admin only  
- `GET /api/v1/users/me` → Current user  
- `PATCH /api/v1/users/{id}` → Self or admin  
- `DELETE /api/v1/users/{id}` → Admin only  

---

### Records (requires auth)

- `POST /api/v1/records/`  
- `GET /api/v1/records/` (filters supported)  
- `GET /api/v1/records/{id}`  
- `PATCH /api/v1/records/{id}`  
- `DELETE /api/v1/records/{id}`  

---

### Summary (requires auth)

- `GET /api/v1/summary/total-income`  
- `GET /api/v1/summary/total-expense`  
- `GET /api/v1/summary/net-balance`  
- `GET /api/v1/summary/category-wise`  
- `GET /api/v1/summary/monthly-trends`  

---

## 🧪 Running Tests

```bash
pytest tests/ -v
```

Uses SQLite in-memory (no PostgreSQL required).

---

## 🔐 Authentication Flow

1. `POST /api/v1/auth/register` → create account  
2. `POST /api/v1/auth/login` → receive JWT token  
3. Add header:

```
Authorization: Bearer <token>
```

4. Use Swagger UI → Authorize → paste token

---

## 🛡️ Security Notes

- Passwords hashed using **bcrypt (passlib)**  
- Tokens signed using **HS256 JWT**  
- Store `SECRET_KEY` securely  
- Do not commit `.env` to version control  

---

## 📝 Assumptions & Tradeoffs

### 1. Role-Based Multi-tenant Access

- `viewer` → read-only access  
- `analyst` → access to raw records  
- `admin` → full CRUD on users and records  

---

### 2. Soft Deletes

- Uses `is_deleted = True` instead of permanent deletion

---

### 3. In-Memory SQLite for Tests

- Fast and isolated testing  
- No PostgreSQL dependency  

---

### 4. Database-Level Aggregation

- Uses SQLAlchemy functions (`func.sum`, etc.)  
- Improves performance by avoiding Python-level computation

---

## ✅ Notes

- Ensure virtual environment is activated before running commands
- Use `python -m alembic` if alembic command is not recognized
- Verify PostgreSQL credentials in `.env`
