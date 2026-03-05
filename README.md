# FastAPI Backend Project

## Overview

This project is a backend API built using **FastAPI**.
It implements user authentication, role-based access control, and task management.

## Features

* User registration and login
* Password hashing using **bcrypt**
* **JWT authentication** with token expiration
* **Protected routes**
* **Admin-only access control**
* CRUD operations for tasks
* MySQL database integration using **SQLAlchemy ORM**
* Environment variable configuration using **.env**

## Tech Stack

* FastAPI
* Python
* MySQL
* SQLAlchemy
* JWT (python-jose)
* Passlib (bcrypt)
* OAuth2 Password Flow

## Setup Instructions

1. Clone the repository
2. Create virtual environment

```
python -m venv venv
```

3. Activate environment

```
venv\Scripts\activate
```

4. Install dependencies

```
pip install -r requirements.txt
```

5. Create `.env` file

```
SECRET_KEY=your_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
```

6. Run the server

```
uvicorn main:app --reload
```

7. Open API docs

```
http://127.0.0.1:8000/docs
```

## API Endpoints

### Authentication

* POST `/users/register`
* POST `/users/login`

### User

* GET `/users/me`

### Admin

* GET `/users/admin-only`

### Tasks

* POST `/tasks`
* GET `/tasks/{task_id}`
* PUT `/tasks/{task_id}`
* DELETE `/tasks/{task_id}`
