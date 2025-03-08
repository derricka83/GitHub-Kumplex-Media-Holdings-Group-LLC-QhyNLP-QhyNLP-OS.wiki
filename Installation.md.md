# 🔽 Installation Guide for QhyNLP-OS

Welcome to the **QhyNLP-OS Installation Guide**! This document will walk you through the step-by-step process to install and set up QhyNLP-OS on your system.

---

## 📌 Prerequisites

Before you begin, make sure your system meets the following requirements:

### ✅ System Requirements
- **OS:** Ubuntu 20.04+/macOS/Windows (WSL2 recommended)
- **Processor:** x86_64 or ARM64
- **RAM:** Minimum 8GB (16GB recommended)
- **Storage:** At least 20GB free space
- **Internet:** Required for installation & updates

### 🔧 Required Dependencies
- **Git** (Version Control System)
- **Python 3.8+** (Runtime Environment)
- **Node.js 16+** (UI Components & Development Tools)
- **Docker & Docker Compose** (For Containerized Deployment)
- **PostgreSQL or MongoDB** (Database Management)
- **Redis** (Caching & Message Queues)

#### Install Dependencies (Ubuntu Example)
```bash
sudo apt update && sudo apt install -y git python3 python3-pip nodejs npm
sudo apt install -y docker.io docker-compose postgresql postgresql-contrib redis
```
For macOS or Windows, follow the official installation guides for each dependency.

---

## 🔽 Installation Steps

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/GitHub-Kumplex-Media-Holdings-Group-LLC/QhyNLP-QhyNLP-OS.git
cd QhyNLP-QhyNLP-OS
```

### 2️⃣ Set Up Virtual Environment (Recommended)
```bash
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3️⃣ Configure Environment Variables
```bash
cp .env.example .env
nano .env  # Update your database and API keys
```
Ensure all required settings like database credentials, API keys, and authentication settings are configured properly.

### 4️⃣ Database Setup
For **PostgreSQL:**
```bash
sudo -u postgres psql
CREATE DATABASE qhynlp;
CREATE USER qhynlp_user WITH PASSWORD 'securepassword';
ALTER ROLE qhynlp_user SET client_encoding TO 'utf8';
ALTER ROLE qhynlp_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE qhynlp_user SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE qhynlp TO qhynlp_user;
```
For **MongoDB:**
```bash
sudo systemctl start mongod
mongo
use qhynlp
db.createUser({ user: "qhynlp_user", pwd: "securepassword", roles: [{ role: "readWrite", db: "qhynlp" }] });
```

### 5️⃣ Running the Application
#### Using Docker (Recommended)
```bash
docker-compose up --build
```
#### Running Manually
```bash
python manage.py migrate  # Apply database migrations
python manage.py runserver  # Start the development server
```
The system should now be running at `http://localhost:8000/`.

---

## 🛠️ Troubleshooting

### Common Issues & Fixes

**1️⃣ Docker permission denied**
```bash
sudo usermod -aG docker $USER
newgrp docker
```

**2️⃣ Virtual environment not activating**
```bash
source venv/bin/activate  # Windows: venv\Scripts\activate
```

**3️⃣ Database connection issues**
- Ensure PostgreSQL/MongoDB services are running: `sudo systemctl start postgresql` or `sudo systemctl start mongod`
- Verify `.env` configurations are correct.

---

## 🚀 Next Steps

✔️ [[Configuration Guide](https://chatgpt.com/c/Configuration.md)](Configuration.md) - Fine-tune system settings  
✔️ [[Core Modules](https://chatgpt.com/c/Core-Modules.md)](Core-Modules.md) - Learn about QhyNLP-OS architecture  
✔️ [[Deployment Guide](https://chatgpt.com/c/Deployment.md)](Deployment.md) - Deploy in production  
✔️ [[Contributing Guidelines](https://chatgpt.com/c/Contributing.md)](Contributing.md) - Get involved in development  

For support, check the [[FAQ](https://chatgpt.com/c/FAQ.md)](FAQ.md) or open an issue in the [[Issue Tracker](https://chatgpt.com/issues)](../../issues).  

🚀 **Enjoy building with QhyNLP-OS!** 🔥