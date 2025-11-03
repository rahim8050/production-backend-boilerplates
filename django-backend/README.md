# Django Backend Boilerplate

This is a minimal, production-ready Django backend template including:

- Python 3.11, Django 4.x, Django REST Framework  
- Environment-based config (`.env`)  
- Linting, type checking, security scans with Ruff, Bandit, MyPy  
- Testing with Pytest  
- GitHub Actions CI pipeline  
- Pre-commit hooks

---

## Setup

1. Create a virtual environment and activate it:

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Copy `.env.example` to `.env` and update environment variables.

4. Run migrations:

   ```bash
   python manage.py migrate
   ```

5. Run the development server:

   ```bash
   python manage.py runserver
   ```

---

## Commands

- Lint: `ruff check .`  
- Type check: `mypy .`  
- Security scan: `bandit -r .`  
- Test: `pytest`
