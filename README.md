# 🚗 Carros — Car Management & Resale System

A web application for managing and reselling cars, built with **Django** as part of the *Django Master* course. It lets you register cars, manage inventory, and handle user accounts in a clean, modular Django project.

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

- Car registration and inventory management (brand, model, year, price, photo, etc.)
- User authentication and account management
- Image upload support for car photos
- Secure configuration through environment variables
- PostgreSQL database integration

---

## 🛠 Technologies Used

| Technology | Purpose |
|---|---|
| **Python 3** | Main programming language |
| **Django 6.1** | Web framework (ORM, views, templates, admin, auth) |
| **PostgreSQL** | Relational database |
| **psycopg2** | PostgreSQL adapter for Python |
| **Pillow** | Image processing for car photo uploads |
| **python-decouple** | Managing secrets and settings via `.env` files |
| **Requests** | HTTP client library |
| **HTML / CSS** | Front-end templates |
| **Git & GitHub** | Version control and hosting |

---

## 📁 Project Structure

```
Carros/
├── accounts/          # User registration, login and authentication
├── app/               # Project core: settings, URLs, WSGI/ASGI
├── cars/              # Car models, views and business logic
├── .env.example       # Template for environment variables
├── .gitignore
├── manage.py          # Django command-line utility
└── requirements.txt   # Project dependencies
```

---

## 🏗 How It Was Built

1. **Project setup** — Created a virtual environment, installed Django and started the project with `django-admin startproject app .`.
2. **Modular apps** — Split the system into independent Django apps following the *separation of concerns* principle:
   - `cars` for the vehicle domain (models, views, templates);
   - `accounts` for everything related to users and authentication.
3. **Data modeling** — Designed the car models using the Django ORM and generated the database schema with migrations.
4. **Database** — Configured **PostgreSQL** instead of the default SQLite, using `psycopg2` as the driver.
5. **Media handling** — Used **Pillow** to support image uploads for each car.
6. **Security & configuration** — Moved sensitive data (`SECRET_KEY`, `DEBUG`, database credentials) out of the code and into environment variables using **python-decouple**, and provided a `.env.example` for easy setup.
7. **Version control** — Developed incrementally with Git, committing small, meaningful changes and ignoring sensitive/generated files through `.gitignore`.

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
- **Django ORM & migrations** — Modeling data in Python, evolving the schema safely and querying without raw SQL.
- **Authentication** — Using Django's built-in auth system to handle registration, login and permissions.
- **PostgreSQL in Django** — Connecting a production-grade database and understanding the difference from SQLite.
- **File uploads** — Handling media files and images with Pillow.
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

## 👤 Author

**nicgualberto** — [GitHub](https://github.com/nicgualberto)

---

## 📄 License

This project was developed for educational purposes.
