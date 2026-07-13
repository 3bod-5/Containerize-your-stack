# Docker + PostgreSQL Persistence Task

## Overview

This project demonstrates how to replace an in-memory data store with a persistent PostgreSQL database while maintaining a clean layered architecture. The application uses Docker to run PostgreSQL with persistent storage, environment variables for configuration, and a repository pattern that allows swapping the storage implementation without modifying the service or route layers.

---

## Objectives

* Run PostgreSQL inside Docker.
* Persist database data using Docker volumes.
* Store configuration securely using environment variables.
* Initialize the database with a SQL script.
* Implement a PostgreSQL repository that follows the same interface as the in-memory repository.
* Demonstrate that only the repository layer changes when switching storage.
* Run the entire application using Docker Compose.
* Verify that data persists after restarting the application and database containers.

---

## Technologies

* Node.js
* Express.js
* PostgreSQL
* Docker
* Docker Compose
* pg (PostgreSQL client)
* dotenv

---

## Project Structure

```text
project/
│
├── docker-compose.yml
├── .env
├── .env.example
├── .gitignore
│
├── sql/
│   └── init.sql
│
├── src/
│   ├── config/
│   │   └── db.js
│   │
│   ├── repositories/
│   │   ├── TaskRepository.js
│   │   ├── MemoryTaskRepository.js
│   │   └── PostgresTaskRepository.js
│   │
│   ├── services/
│   ├── routes/
│   └── app.js
│
├── test-db.js
└── package.json
```

---

## Environment Variables

Create a `.env` file in the project root.

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=password123
POSTGRES_DB=mydatabase

DATABASE_URL=postgres://postgres:password123@localhost:5432/mydatabase
```

Create a `.env.example` file:

```env
POSTGRES_USER=your_username
POSTGRES_PASSWORD=your_password
POSTGRES_DB=your_database

DATABASE_URL=postgres://username:password@localhost:5432/database
```

> **Note:** When the Node.js application runs inside Docker, replace `localhost` with the Docker service name (`db`) in `DATABASE_URL`.

---

## Running PostgreSQL

Start PostgreSQL using Docker Compose:

```bash
docker compose up -d
```

Verify that the container is running:

```bash
docker ps
```

---

## Database Initialization

Create the database schema using the SQL script:

```sql
CREATE TABLE IF NOT EXISTS tasks (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    completed BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

On Windows PowerShell:

```powershell
Get-Content .\sql\init.sql | docker exec -i postgres-db psql -U postgres -d mydatabase
```

Verify the table:

```bash
docker exec -it postgres-db psql -U postgres -d mydatabase
```

Inside PostgreSQL:

```sql
\dt
```

Exit:

```sql
\q
```

---

## Testing the Database Connection

Install dependencies:

```bash
npm install pg dotenv
```

Run the connection test:

```bash
node test-db.js
```

Expected output:

```text
Connected!
{ now: 2026-07-13T12:00:00.000Z }
```

---

## Persistence Test

1. Start PostgreSQL.
2. Insert data into the `tasks` table.
3. Stop the containers.
4. Start them again using:

```bash
docker compose up -d
```

5. Query the database.

If the data is still present, the Docker volume is working correctly and the database is persistent.

---

## Architecture

The application follows a layered architecture:

```
Routes
   │
   ▼
Services
   │
   ▼
Repository Interface
   ├── Memory Repository
   └── PostgreSQL Repository
```

The service and route layers depend only on the repository interface. Switching from an in-memory implementation to PostgreSQL requires changing only the repository implementation, demonstrating proper separation of concerns.

---

## Learning Outcomes

By completing this project, you will learn how to:

* Use PostgreSQL with Node.js.
* Manage databases using Docker.
* Configure applications with environment variables.
* Create database schemas using SQL.
* Use Docker volumes for persistent storage.
* Implement the Repository Pattern.
* Build maintainable, layered backend applications.
