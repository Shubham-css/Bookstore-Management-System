# 📚 Bookstore Management System

A beginner-friendly **Django-based Bookstore Management System** that allows users to browse books, view details, and manage a session-based shopping cart.
The project also includes a **custom admin panel**, and is integrated with **Docker and Jenkins** for DevOps practice.

---

## 🚀 Features

### 👨‍💻 User Features

* User Registration
* User Login & Logout
* View list of available books
* View detailed book information
* Add books to shopping cart (session-based)

### 🛠️ Admin Features

* Custom Admin Login
* Add new books
* Edit existing books
* Delete books
* Manage book inventory
* Fully custom admin panel (No Django Admin)

---

## ⚙️ Technical Implementation Rules

* ✅ Only **Class-Based Views (CBV)** used
* ❌ No Function-Based Views (FBV)
* ❌ No Django Forms (manual HTML forms)
* ✅ Session-based cart implementation
* ✅ Custom admin panel (no Django admin)
* ✅ Dockerized application
* ✅ Jenkins CI/CD pipeline

---

## 🧰 Tech Stack

* **Backend:** Django 5.2
* **Language:** Python 3.13
* **Frontend:** HTML5, CSS3
* **Database:** SQLite (default Django DB)
* **Containerization:** Docker, Docker Compose
* **CI/CD:** Jenkins
* **Version Control:** Git, GitHub

---

## 📂 Project Structure

```id="0txpdt"
.
├── bookstore/        # Django project settings
├── store/            # Main bookstore application
├── templates/        # HTML templates
├── static/           # CSS, JS, Images
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── manage.py
└── requirements.txt
```

---

## ▶️ How to Run Locally

### 1. Clone the repository

```bash id="a2z9s7"
git clone https://github.com/Shubham-css/Bookstore-Management-System.git
```

### 2. Navigate to project directory

```bash id="5gkmrd"
cd Bookstore-Management-System
```

### 3. Install dependencies

```bash id="kwt5qg"
pip install -r requirements.txt
```

### 4. Run migrations

```bash id="o9hqvb"
python manage.py migrate
```

### 5. Run development server

```bash id="pb9k5g"
python manage.py runserver
```

---

## 🐳 Run with Docker

```bash id="5rpd35"
docker-compose up --build
```

---

## 🧠 Key Highlights

* Session-based shopping cart implementation
* Custom admin panel without Django Admin
* Class-Based Views only architecture
* Manual HTML forms (no Django Forms)
* Dockerized Django application
* Jenkins CI/CD integration

---

## 🎯 Use Cases

* Online bookstore systems
* E-commerce learning project
* Django CBV practice
* DevOps integration practice

---

## 🔗 Repository Link

https://github.com/Shubham-css/Bookstore-Management-System

---

## 👨‍💻 Author

**Shubham Fulwani**

---

## ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub!
