# Architecture Overview

## Technology Stack
- **Frontend**: Angular 17+, Angular Material, RxJS.
- **Backend**: Java 21, Spring Boot 3.2, Spring Security (JWT), Spring Data JPA, Flyway, Lombok.
- **Infrastructure**: PostgreSQL, Docker, GitHub Actions, GCP (Cloud Run & Firebase).

## Backend Design (Strict Layering)
The backend adheres to a highly strict Controller-Service-Repository pattern.
- **Controller**: Web boundary only. Maps HTTP status codes to DTOs.
- **Service**: Core business logic, validation, approval engines, and audit interactions. State transitions are strictly encapsulated here.
- **Repository**: Spring Data JPA.
- **Entity**: ORM definitions mapping directly to tables via Flyway scripts.

## Core Workflows
1. **Approval Workflow**: Submitting a request triggers a review gate in the `approval_steps` table. A manager updates their decision, which advances the state machine within `ServiceRequestService`.
2. **Auditing**: The `AuditService` catches state mutations (Assets, User provisioning, Requests) via the Service Layer directly. Nothing changes without a system log.

## Environment Config
`application.yml` is overridden by environment variables and `.env` securely fed via `spring-dotenv`.
