# 🚀 Django Learning Journey

Welcome to my personal repository dedicated to mastering the Django web framework! This project serves as a centralized hub where I document my progress, store practical code examples, and build web applications using various educational resources.

---

## 📚 Learning Resources

I am actively building and learning from a mix of high-quality materials:
* **Websites:** Official Django Documentation, tutorials, and developer blogs.
* **Books:** Comprehensive guides on Django architecture and best practices.
* **Articles:** Technical deep-dives into specific topics like optimization, security, and REST APIs.

---

## ⚙️ Tech Stack & Features

* **Framework:** Django 5.x / Python 3.13+
* **Database:** SQLite3 (Development default)
* **Architecture:** Model-View-Template (MVT)
* **Key Implementations:** Custom modular apps (e.g., `pages`), URL routing, and dynamic template rendering.

---

## 💻 Local Setup Instructions

Follow these steps to set up and run this project locally on your machine:

### 1. Clone the Repository
```bash
git clone https://github.com/hemkhatri/django_learning
cd django_learning
```

### 2. Set Up a Virtual Environment
Create and activate an isolated Python environment to keep dependencies clean:
* **Windows (PowerShell):**
  ```powershell
  python -m venv .venv
  Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
  & ".venv\Scripts\Activate.ps1"
  ```
* **macOS / Linux:**
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  ```

### 3. Install Dependencies
*(Once a `requirements.txt` file is added, run this command)*
```bash
pip install -r requirements.txt
```

### 4. Run Database Migrations
Initialize your local database tables:
```bash
python manage.py migrate
```

### 5. Start the Development Server
Launch the application locally:
```bash
python manage.py runserver
```
Open your browser and navigate to `http://127.0.0`.

---

## 🛠️ Project Structure

An overview of how this repository is organized:
* `manage.py` — Django's command-line utility for administrative tasks.
* `db.sqlite3` — Local development database file.
* `pages/` — A modular Django app handling static/landing pages (URLs, Views, Templates).
* `.venv/` — Isolated Python virtual environment *(Note: should be excluded from Git via `.gitignore`)*.

---

## 📝 Roadmap & Goals
- [x] Set up initial Django project and a custom app (`pages`).
- [ ] Create a comprehensive `.gitignore` file to clean up python caches (`__pycache__`).
- [ ] Implement robust user authentication and registration workflows.
- [ ] Connect and configure a production-ready database (e.g., PostgreSQL).
- [ ] Build and document a fully functional REST API using Django REST Framework (DRF).
