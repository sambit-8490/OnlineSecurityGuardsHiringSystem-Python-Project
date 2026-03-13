# Online Security Guards Hiring System

A Django-based web application for managing security guard hiring, customer requests, and admin operations.  

---

## 🛠️ Features

- User signup and login (Customers and Service/Guard accounts)  
- Admin login and dashboard  
- Manage service categories, cities, and bookings  
- Order management and status tracking  
- Messaging/notifications for new requests  
- Profile editing for users, guards, and admin  

---

## 📦 Project Structure


OnlineSecurityGuardsHiringSystem/
├── OnlineSecurityGuardsHiringSystem/
│ ├── init.py
│ ├── settings.py
│ ├── urls.py
│ ├── wsgi.py
│ └── asgi.py
├── securityapp/
│ ├── models.py
│ ├── views.py
│ ├── urls.py
│ ├── templates/
│ └── static/
├── media/
├── db.sqlite3
├── manage.py
└── Dockerfile


---

## ⚡ Requirements

- Docker & Docker Compose (optional)  
- Python 3.10 (if running locally without Docker)  
- Django (installed via `requirements.txt`)  

---

## 🚀 Running with Docker

1. **Build the Docker image**

```bash
docker build -t online:latest .

Run the container

docker run -d -p 8000:8000 --name online-container online:latest

The app will be accessible at http://localhost:8000


Creating the Admin User

Inside the container shell:
docker exec -it vibrant_hamilton /bin/bash

python manage.py createsuperuser

Then log in at:

http://localhost:8000/admin
