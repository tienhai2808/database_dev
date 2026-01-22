
# Multi-Database Docker Compose Environment

This project provides a robust, production-ready Docker Compose setup for running multiple popular database systems and a database browser (WhoDB) in isolated containers. It is ideal for development, testing, and educational purposes, enabling seamless access to PostgreSQL, MySQL, MongoDB, Redis, Microsoft SQL Server, and WhoDB with minimal configuration.

## Table of Contents

- [Features](#features)
- [Services](#services)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Volumes](#volumes)
- [Network](#network)
- [Healthchecks](#healthchecks)
- [Accessing Services](#accessing-services)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Features

- **Multiple Databases**: PostgreSQL, MySQL, MongoDB, Redis, and Microsoft SQL Server.
- **Database Browser**: WhoDB for visual database management.
- **Persistent Storage**: Data is stored in Docker volumes for durability.
- **Healthchecks**: Automatic health monitoring for all core services.
- **Environment Configuration**: Centralized via `.env` file.
- **Easy Startup**: One command to launch all services.

---

## Services

| Service    | Image                                      | Port (Host:Container) | Volume Mount                        | Healthcheck | Description                       |
|------------|--------------------------------------------|-----------------------|--------------------------------------|-------------|-----------------------------------|
| postgres   | `postgres:17.7`                            | 5432:5432             | `postgres_data:/var/lib/postgresql/data` | Yes         | PostgreSQL 17 database            |
| mysql      | `mysql:8.4.8`                              | 3306:3306             | `mysql_data:/var/lib/mysql`          | Yes         | MySQL 8 database                  |
| mongo      | `mongo:7.0.28`                             | 27017:27017           | `mongo_data:/data/db`                | Yes         | MongoDB 7 database                |
| redis      | `redis:7.4.7`                              | 6379:6379             | `redis_data:/data`                   | Yes         | Redis 7 in-memory store           |
| mssql      | `mcr.microsoft.com/mssql/server:2022-latest` | 1433:1433             | `mssql_data:/var/opt/mssql`          | No*         | Microsoft SQL Server 2022         |
| whodb      | `clidey/whodb:0.88.0`                      | 8888:8080             | `./sample.db:/db/sample.db`           | N/A         | WhoDB database browser            |

*Note: The MSSQL healthcheck is present but commented out due to potential startup issues. See [Troubleshooting](#troubleshooting).

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/tienhai2808/database_dev.git database
cd database
```

### 2. Configure Environment Variables

Copy the example environment file and edit as needed:

```bash
cp .env.example .env
# Edit .env to set your desired credentials and settings
```

### 3. Start All Services

```bash
docker compose up -d
```

All services will be started in the background. Healthchecks ensure each service is ready before dependent services (like WhoDB) start.

### 4. Stop All Services

```bash
docker compose down
```

---

## Environment Variables

All sensitive credentials and configuration are managed via the `.env` file. See `.env.example` for all available variables:

| Variable                  | Description                                 |
|---------------------------|---------------------------------------------|
| MYSQL_ROOT_PASSWORD       | MySQL root password                         |
| MYSQL_DATABASE            | Default MySQL database name                 |
| POSTGRES_DATABASE         | PostgreSQL database name                    |
| POSTGRES_USER             | PostgreSQL username                         |
| POSTGRES_PASSWORD         | PostgreSQL password                         |
| POSTGRES_HOST             | PostgreSQL host (default: postgres)         |
| POSTGRES_PORT             | PostgreSQL port (default: 5432)             |
| MONGO_INITDB_ROOT_USERNAME| MongoDB root username                       |
| MONGO_INITDB_ROOT_PASSWORD| MongoDB root password                       |
| REDIS_PASSWORD            | Redis password                              |
| REDIS_HOST                | Redis host (default: redis)                 |
| REDIS_PORT                | Redis port (default: 6379)                  |
| MSSQL_SA_PASSWORD         | MSSQL SA password (must meet policy)        |
| ACCEPT_EULA               | Set to 'Y' to accept MSSQL EULA             |
| MSSQL_PID                 | MSSQL edition (e.g., Developer)             |

---

## Volumes

Docker volumes are used for persistent storage. Data will survive container restarts and `docker compose down` (unless you use `docker compose down -v`).

| Volume         | Used By   | Host Path / Docker Volume                  |
|----------------|-----------|-------------------------------------------|
| postgres_data  | postgres  | Docker volume                             |
| mysql_data     | mysql     | Docker volume                             |
| mongo_data     | mongo     | Docker volume                             |
| redis_data     | redis     | Docker volume                             |
| mssql_data     | mssql     | Docker volume                             |
| ./sample.db    | whodb     | Local file mapped to container            |

---

## Network

All services are attached to a custom Docker bridge network named `network` for internal communication and isolation.

---

## Healthchecks

Each core database service includes a healthcheck to ensure it is ready before dependent services start. WhoDB depends on all databases being healthy before it launches.

---

## Accessing Services

| Service    | Host Port | Default Credentials (from .env.example)      |
|------------|-----------|---------------------------------------------|
| PostgreSQL | 5432      | user: root / password: Abcxyz123            |
| MySQL      | 3306      | user: root / password: Abcxyz123            |
| MongoDB    | 27017     | user: root / password: Abcxyz123            |
| Redis      | 6379      | password: Abcxyz123                         |
| MSSQL      | 1433      | user: SA / password: Abcxyz123@             |
| WhoDB      | 8888      | Web UI (no auth by default)                 |

### WhoDB Web UI

Open your browser and navigate to: [http://localhost:8888](http://localhost:8888)

---

## Troubleshooting

- **MSSQL Healthcheck**: The healthcheck for MSSQL is commented out due to potential startup timing issues. If you need to enable it, uncomment the section in `docker-compose.yml` and ensure the password meets SQL Server's complexity requirements.
- **Port Conflicts**: Ensure the host ports (5432, 3306, 27017, 6379, 1433, 8888) are not in use by other applications.
- **Environment Variables**: Double-check your `.env` file for typos or missing values if containers fail to start.
- **Data Persistence**: To reset all data, run `docker compose down -v` to remove all volumes.
- **Logs**: View logs for a service with `docker compose logs <service>` (e.g., `docker compose logs postgres`).

---

## License

This project is provided for educational and development use. Please review the licenses of the individual Docker images for production use.
