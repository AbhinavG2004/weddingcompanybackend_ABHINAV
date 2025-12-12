# weddingcompanybackend_ABHINAV
# Organization Management Service

A Backend REST API service built with **FastAPI** and **MongoDB** designed to manage organizations in a multi-tenant style architecture. This service supports dynamic collection creation, admin authentication, and organization lifecycle management.

## 🛠️ Tech Stack

* **Framework:** Python FastAPI
* **Database:** MongoDB (using `motor` for async driver)
* **Authentication:** JWT (JSON Web Tokens) with Bcrypt hashing
* **Server:** Uvicorn (ASGI)

## 🚀 Setup & Installation

### 1. Prerequisites
* Python 3.8+ installed
* MongoDB installed and running locally on default port (`27017`)

### 2. Install Dependencies
Navigate to the project directory and install the required packages:
```bash
pip install -r requirements.txt
