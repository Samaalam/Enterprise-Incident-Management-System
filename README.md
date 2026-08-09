# Enterprise Incident Management System (EIMS)

Portfolio-grade Spring Boot backend for enterprise incident workflows.

## Milestone 1
- Java 21 and Spring Boot 4.1
- MySQL persistence
- P1-P4 priority and incident lifecycle
- Create/list/get incident APIs
- Validation and Actuator
- Docker Compose database

## Run
```bash
docker compose up -d
mvn spring-boot:run
```

## APIs
- `POST /api/v1/incidents`
- `GET /api/v1/incidents`
- `GET /api/v1/incidents/{id}`

## Next Milestone
JWT security, users/roles, assignment, workflow rules, comments, SLA tracking, audit history, OpenAPI, tests and CI.
