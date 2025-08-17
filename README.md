# REST API with Authentication

A RESTful API built with **FastAPI**, **SQLAlchemy**, and **Alembic**, providing authentication (JWT) and CRUD operations for managing notes and tags. This project demonstrates secure user management, token-based authentication, and structured API design.

## Features

- User registration and login with JWT authentication
- Token-based session management (access & refresh tokens)
- CRUD operations for **Notes** and **Tags**
- SQLAlchemy ORM with Alembic migrations
- Pydantic models for validation
- Modular project structure (routes, repository, services)
- Poetry for dependency management

## Tech Stack

- [FastAPI](https://fastapi.tiangolo.com/) - Web framework
- [SQLAlchemy](https://www.sqlalchemy.org/) - ORM
- [Alembic](https://alembic.sqlalchemy.org/) - Database migrations
- [Pydantic](https://pydantic-docs.helpmanual.io/) - Data validation
- [Poetry](https://python-poetry.org/) - Dependency management
- [JWT](https://jwt.io/) - Authentication

## Project Structure

REST-API-AUTH-main/
│── main.py                # Application entry point
│── alembic.ini            # Alembic config
│── pyproject.toml         # Poetry dependencies
│── migrations/            # Database migrations
│── src/
│   ├── schemas.py         # Pydantic models
│   ├── database/
│   │   ├── db.py          # Database connection
│   │   ├── models.py      # SQLAlchemy models
│   ├── repository/        # Database access layer
│   │   ├── users.py
│   │   ├── notes.py
│   │   ├── tags.py
│   ├── routes/            # API routes
│   │   ├── auth.py
│   │   ├── notes.py
│   │   ├── tags.py
│   ├── services/
│       ├── auth.py        # Authentication logic
```

---

## Installation & Setup

### 1️. Clone the repository
```bash
git clone https://github.com/yourusername/REST-API-AUTH.git
cd REST-API-AUTH-main
```

### 2️. Install dependencies
Using Poetry:
```bash
poetry install
```

### 3️. Configure environment variables
Create a `.env` file in the project root with:
```env
DATABASE_URL=postgresql+psycopg2://user:password@localhost:5432/dbname
SECRET_KEY=your_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

### 4️. Run migrations
```bash
alembic upgrade head
```

### 5️. Start the server
```bash
poetry run uvicorn main:app --reload
```

API will be available at:  
http://127.0.0.1:8000  
Docs: http://127.0.0.1:8000/docs

## Authentication Flow

- Register a new user (`/auth/signup`)
- Login to receive an **access token**
- Use `Authorization: Bearer <token>` in headers for protected endpoints

## API Endpoints

### Auth
- `POST /auth/signup` → Register a new user
- `POST /auth/login` → Login & get JWT token
- `GET /auth/me` → Get current user (protected)

### Notes
- `GET /notes/` → List all notes (protected)
- `POST /notes/` → Create a new note (protected)
- `GET /notes/{id}` → Retrieve note by ID
- `PUT /notes/{id}` → Update note by ID
- `DELETE /notes/{id}` → Delete note by ID

### Tags
- `GET /tags/` → List all tags
- `POST /tags/` → Create a new tag
- `GET /tags/{id}` → Retrieve tag by ID
- `PUT /tags/{id}` → Update tag by ID
- `DELETE /tags/{id}` → Delete tag by ID
