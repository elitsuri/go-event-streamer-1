# go-event-streamer-1

> Go Event Streamer 1: Event streaming service with Go, Kafka, and consumer groups

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
Go, Chi, PostgreSQL, sqlx

## 🏗️ Architecture
Three-tier architecture: Go, Chi backend, native frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/go-event-streamer-1
cd go-event-streamer-1

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
