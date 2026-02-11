# Portfolio Platform

## Tech Stack
- Backend: Spring Boot (Microservices)
- Frontend: React + TypeScript
- Database: PostgreSQL
- Auth: JWT
- Gateway: Spring Cloud Gateway

## Architecture
[ DIAGRAM IMAGE HERE ]

## Services
- Auth Service
- Profile Service
- Project Service
- Content Service
- API Gateway

## How the frontend communicates
The React application communicates exclusively through the API Gateway.
JWT tokens are validated at the gateway level before routing requests to services.

## Database Design
Each microservice owns its database schema (PostgreSQL) and manages migrations using Flyway.

## Future Improvements
- Kubernetes deployment
- Observability (Prometheus / Grafana)
- CI/CD
