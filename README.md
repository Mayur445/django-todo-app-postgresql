# 📝 Django To-Do App (PostgreSQL Edition)

A clean, minimal, and modern **Task Manager Web Application** built with **Django** and powered by a **PostgreSQL** database.  
This app allows users to efficiently **add**, **update**, **delete**, and **track** their daily tasks — all in a sleek and responsive interface.

---

## 🌟 Features

- ✅ Add new tasks  
- ✏️ Edit or update tasks  
- ❌ Delete tasks  
- ☑️ Mark tasks as completed  
- 🔐 User registration and login system  
- 🎨 Elegant, responsive TailwindCSS-based design  

---

⚙️ Installation & Setup

Follow these steps to set up the project locally:
```bash

# 1️⃣ Clone this repository
git clone https://github.com/Mayur445/django-todo-app-postgresql.git

# 2️⃣ Navigate to the project folder
cd django-todo-app-postgresql

# 3️⃣ Create a virtual environment
python -m venv venv

# 4️⃣ Activate the environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# 5️⃣ Install dependencies
pip install django psycopg2

# 6️⃣ Update your PostgreSQL database settings in settings.py
# Example:
# DATABASES = {
#     'default': {
#         'ENGINE': 'django.db.backends.postgresql',
#         'NAME': 'your_db_name',
#         'USER': 'your_db_user',
#         'PASSWORD': 'your_password',
#         'HOST': 'localhost',
#         'PORT': '5432',
#     }
# }

# 7️⃣ Run migrations
python manage.py makemigration
python manage.py migrate

# 8️⃣ Start the development server
python manage.py runserver

```

---

## 📸 Screenshots

### 🏠 Home Page
![Home Page](screenshots/home.png)

### 🔐 Login Page
![Login Page](screenshots/login.png)

### 🧾 Register Page
![Register Page](screenshots/register.png)

### ✅ Tasks Dashboard
![Tasks Page](screenshots/user.png)
