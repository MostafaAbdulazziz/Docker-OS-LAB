# Multi-Container Application with Docker

A containerized 3-tier web application demonstrating OS-level virtualization principles including process isolation, container networking, and volume management.

## 📋 Objective

This project demonstrates the deployment of a full-stack application using Docker containers. Key learning outcomes include:

- **Process Isolation**: Managing application dependencies within isolated containers
- **Container Networking**: Enabling communication between isolated services
- **Volume Management**: Implementing data persistence and host-container file mapping
- **Container Orchestration**: Managing multi-container environments using Docker Compose

## 🏗️ Architecture

The application consists of three containerized services:

- **Frontend (React/Vite)**: User interface running on port 5173
- **Backend (Node.js/Express)**: REST API running on port 3000
- **Database (MySQL 8.0)**: Data persistence layer running on port 3306

All services communicate through a custom Docker bridge network.

## 📁 Project Structure

```
LAB6-DOCKER-LAB-MOSTAFA/
├── Backend/
│   ├── .env
│   ├── Dockerfile
│   └── server.js
├── Database/
│   ├── .env
│   ├── Dockerfile
│   └── init.sql
├── Frontend/
│   ├── frontend/
│   │   ├── src/
│   │   ├── package.json
│   │   └── vite.config.js
│   └── Dockerfile
├── exports/
├── docker-compose.yml
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Docker Engine 20.10+
- Docker Compose V2
- 2GB free disk space

### Running the Application

1. **Create the exports directory**
   ```bash
   mkdir -p exports
   ```

2. **Start all services**
   ```bash
   docker compose up -d
   ```

3. **Verify services are running**
   ```bash
   docker compose ps
   ```

4. **Access the application**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:3000/users

5. **Stop all services**
   ```bash
   docker compose down
   ```

## 🔧 Key Features

### Data Persistence
- **Database Volume**: MySQL data persists across container restarts using named volumes
- **CSV Export**: Backend exports data to the local `exports/` directory via bind mount

### Environment Configuration
Environment variables are managed through `.env` files:
- `Database/.env`: MySQL configuration
- `Backend/.env`: Database connection settings

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/users` | Retrieve all users |
| POST | `/users` | Create a new user |
| GET | `/save-csv` | Export users to CSV |

## 🐋 Docker Hub Images

Images are available at:
- `mostafaabdelazziz/db:1.0`
- `mostafaabdelazziz/backend:1.0`
- `mostafaabdelazziz/frontend:2.0`

## 📝 Common Commands

```bash
# View logs
docker compose logs -f

# Restart a service
docker compose restart backend

# Remove all containers and volumes
docker compose down -v

# Rebuild images
docker compose up -d --build
```

## 👨‍💻 Author

**Mostafa Abdelaziz**  
Docker Hub: [mostafaabdelazziz](https://hub.docker.com/u/mostafaabdelazziz)

---

**Course**: Operating Systems  
**Assignment**: Lab 6 - Multi-Container Application Deployment