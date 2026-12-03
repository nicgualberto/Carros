# 🚗 Carros — Car Management & Resale System

A web application for managing and reselling cars, developed while following the **Django Master** course by **[PyCodeBR](https://github.com/pycodebr)**. This repository documents my hands-on practice and learning progress with Django.

---

## 📋 Table of Contents

- [Features](#-features)
- [Technologies Used](#-technologies-used)
- [Project Structure](#-project-structure)
- [How It Was Built](#-how-it-was-built)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [What I Learned](#-what-i-learned)
- [Next Steps](#-next-steps)

---

## ✨ Features

- Car registration and inventory management
- User authentication (registration, login and logout)
- Access control with decorators
- Data entry and validation through Django Forms
- Views organized with Class-Based Views
- PostgreSQL database integration
- Secure configuration through environment variables

---

## 🛠 Technologies Used

| Technology | Purpose |
|---|---|
| **Python 3** | Main programming language |
| **Django 6.1** | Web framework (ORM, views, templates, admin, auth) |
| **Class-Based Views** | Reusable, organized view logic (list, create, update, delete) |
| **Django Forms** | Data input, rendering and validation |
| **Decorators** | Access control and view behavior (e.g. login required) |
| **PostgreSQL** | Relational database |
| **psycopg2** | PostgreSQL adapter for Python |
| **python-decouple** | Managing secrets and settings via `.env` files |
| **HTML / CSS** | Front-end templates |
| **Git & GitHub** | Version control and hosting |

---

## 📁 Project Structure

```
Carros/
├── accounts/          # User registration, login and authentication
├── app/               # Project core: settings, URLs, WSGI/ASGI
├── cars/              # Car models, views, forms and business logic
├── .env.example       # Template for environment variables
├── .gitignore
├── manage.py          # Django command-line utility
└── requirements.txt   # Project dependencies
```

---

## 🏗 How It Was Built

This project was developed step by step following the Django Master course from PyCodeBR, applying each concept as it was taught:

1. **Project setup** — Created a virtual environment, installed Django and started the project with `django-admin startproject app .`.
2. **Modular apps** — Split the system into independent Django apps following the *separation of concerns* principle: `cars` for the vehicle domain and `accounts` for users and authentication.
3. **Data modeling** — Designed the car models with the Django ORM and generated the database schema through migrations.
4. **Database** — Configured **PostgreSQL** instead of the default SQLite, using `psycopg2` as the driver.
5. **Class-Based Views** — Implemented the application's views using Django's class-based approach, reducing repetition and keeping the code organized.
6. **Forms** — Used Django Forms to handle data entry and validation for the system's records.
7. **Decorators** — Applied decorators to restrict access and control view behavior.
8. **Security & configuration** — Moved sensitive data (`SECRET_KEY`, `DEBUG`, database credentials) out of the code and into environment variables with **python-decouple**, and provided a `.env.example` for easy setup.
9. **Version control** — Committed progress incrementally with Git and kept sensitive/generated files out of the repository through `.gitignore`.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.12+
- PostgreSQL installed and running
- Git

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/nicgualberto/Carros.git
cd Carros

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Linux/macOS
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up environment variables
cp .env.example .env            # then edit .env with your values

# 5. Create the database (in PostgreSQL)
#    CREATE DATABASE carros;

# 6. Apply migrations
python manage.py migrate

# 7. Create an admin user
python manage.py createsuperuser

# 8. Run the development server
python manage.py runserver
```

The app will be available at **http://127.0.0.1:8000/**.

---

## 🔐 Environment Variables

Copy `.env.example` to `.env` and fill in your own values:

```env
SECRET_KEY=replace-with-your-secret-key
DEBUG=False
DB_NAME=carros
DB_USER=postgres
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=5432
```

> ⚠️ Never commit your real `.env` file. Set `DEBUG=True` only in local development.

---

## 📚 What I Learned

- **Django architecture** — How the MVT (Model-View-Template) pattern works and how projects are organized into reusable apps.
- **Class-Based Views** — Building views with classes, leveraging Django's generic views and inheritance to write less code.
- **Forms** — Creating forms, rendering them in templates and validating user input.
- **Decorators** — Understanding how decorators work in Python and using them to protect views and control access.
- **Django ORM & migrations** — Modeling data in Python, evolving the schema safely and querying without raw SQL.
- **Authentication** — Using Django's built-in auth system to handle registration, login and permissions.
- **PostgreSQL in Django** — Connecting a production-grade database and understanding the difference from SQLite.
- **Security best practices** — Keeping secrets out of the repository with environment variables and `python-decouple`.
- **Dependency management** — Using virtual environments and `requirements.txt` for reproducible setups.
- **Git workflow** — Making clear, incremental commits and structuring a project for sharing on GitHub.

---

## 🔮 Next Steps

- [ ] Add search and filters (brand, price range, year)
- [ ] Build a REST API with Django REST Framework
- [ ] Add automated tests
- [ ] Deploy to a cloud platform
- [ ] Add pagination and a favorites/wishlist feature

---

## 🙏 Acknowledgments

This project was developed as part of the **Django Master** course by **PyCodeBR**. Thanks for the excellent teaching material.

---

## 👤 Author

**nicgualberto** — [GitHub](https://github.com/nicgualberto)

---

## 📄 License

This project was developed for educational purposes.
