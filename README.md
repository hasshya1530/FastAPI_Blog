# FastAPI Blog

A full-stack backend-focused blogging application built with **FastAPI**, **PostgreSQL**, **SQLAlchemy 2.0**, **Alembic**, **Pydantic**, and **AWS S3**.

The project includes user authentication, blog post CRUD operations, pagination, profile-picture uploads, password-reset functionality, automated tests, database migrations, and Docker support.

---
Deployed At:  https://fastapi-blog-qkt4.onrender.com
## 🚀 Features

### Authentication & Users

- User registration
- User login with JWT authentication
- Password hashing
- Protected API endpoints
- User profile management
- Profile-picture upload
- Password reset flow
- Email utilities

### Blog Posts

- Create posts
- Read posts
- Update posts
- Delete posts
- Pagination
- Post ownership authorization
- Like tracking
- User-specific posts

### Storage

- AWS S3 integration for profile images
- Image upload handling
- Image deletion
- S3-based image URLs

### Database

- PostgreSQL
- SQLAlchemy 2.0
- Async database operations
- Alembic migrations
- Foreign-key relationships
- Database schema management

### API

- RESTful API
- Automatic OpenAPI documentation
- Swagger UI
- ReDoc
- Request validation with Pydantic
- Proper HTTP status codes
- Exception handling

### Testing

- Pytest
- Async API tests
- Database test isolation
- AWS S3 mocking with Moto
- HTTP testing with HTTPX
- Authentication testing

### Deployment

- Dockerized application
- Multi-stage Docker build
- Non-root Docker user
- UV package manager
- Neon PostgreSQL
- AWS S3
- Ready for cloud deployment

---

# 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.14 | Programming language |
| FastAPI | Web framework |
| Uvicorn | ASGI server |
| SQLAlchemy 2.0 | ORM |
| PostgreSQL | Database |
| Psycopg 3 | PostgreSQL driver |
| Alembic | Database migrations |
| Pydantic | Data validation |
| JWT | Authentication |
| AWS S3 | Image storage |
| Pytest | Testing |
| HTTPX | Async API testing |
| Moto | AWS mocking |
| Docker | Containerization |
| UV | Python package/dependency management |
| Neon | Managed PostgreSQL |

---

# 📁 Project Structure

```text
fastapi_blog/
│
├── alembic/
│   ├── versions/
│   ├── env.py
│   └── script.py.mako
│
├── media/
│
├── populate_images/
│
├── src/
│   └── fastapi_blog/
│       │
│       ├── routers/
│       │   ├── __init__.py
│       │   ├── posts.py
│       │   └── users.py
│       │
│       ├── __init__.py
│       ├── auth.py
│       ├── check_s3.py
│       ├── config.py
│       ├── database.py
│       ├── email_utils.py
│       ├── images_utils.py
│       ├── main.py
│       ├── models.py
│       ├── populate_db.py
│       └── schemas.py
│
├── static/
│
├── templates/
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_demo.py
│   ├── test_image.py
│   ├── test_posts.py
│   └── test_users.py
│
├── .dockerignore
├── .env
├── .gitignore
├── alembic.ini
├── Dockerfile
├── pyproject.toml
├── uv.lock
└── README.md
