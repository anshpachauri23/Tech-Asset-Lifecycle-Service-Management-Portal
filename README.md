# Tech Asset & Service Management Portal

An internal business application for managing company technology assets and service requests.

## Architecture
- **Frontend**: Angular 17+
- **Backend**: Spring Boot 3.2.x (Java 21)
- **Database**: PostgreSQL 16
- **Architecture Details**: See [Architecture Docs](docs/architecture.md)

## Requirements
- Docker and Docker Compose
- Node.js 20+ (for local frontend dev)
- Java 21 (for local backend dev)

## Quick Start (Dockerized)
The easiest way to run the entire stack locally is using `docker-compose`.

```bash
docker-compose up -d --build
```

This will boot:
- **Frontend**: http://localhost:4200
- **Backend API**: http://localhost:8080
- **Database**: Port 5432
- **pgAdmin**: http://localhost:5050 (If the `pgadmin` profile is active)

## Detailed Documentation
- [Architecture & Design](docs/architecture.md)
- [API Reference](docs/api.md)
- [Deployment to GCP](docs/deployment.md)
- [Testing Strategy](docs/testing.md)
- [Data Model & schema](docs/data-model.md)
