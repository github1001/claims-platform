# Claims Platform

An enterprise-style Claims Management Platform built using a microservices architecture.

The project demonstrates modern backend architecture using ASP.NET Core, Clean Architecture, Domain Driven Design, Entity Framework Core, SQL Server, Transactional Outbox and Angular.

The solution was intentionally built as a Minimum Viable Product (MVP) to establish a solid foundation for future enterprise enhancements.

---

## Current Features

### Backend

- ASP.NET Core (.NET 10)
- Clean Architecture
- Domain Driven Design
- CQRS-ready application layer
- SQL Server
- Entity Framework Core
- Transactional Outbox Pattern
- Integration Events
- Unit Tests
- Architecture Tests

### Frontend

- Angular
- Standalone Components
- Reactive Forms
- Responsive UI
- Officer Workspace
- Claim Tracking
- Claim Submission

---

## Architecture

ClaimsPlatform

├── Gateway

├── BuildingBlocks

│ ├── Contracts

│ ├── EventBus

│ └── Observability

├── Services

│ ├── Claims

│ ├── Notifications

│ ├── Reporting

│ └── WorkManagement

└── Web

    └── Angular Portal

---

## Current Claim Workflow

Claim Submitted

↓

Officer Review

↓

Request Information (optional)

↓

Claimant Provides Information

↓

Officer Review

↓

Approve / Reject

↓

Settlement

---

## Technologies

Backend

- ASP.NET Core
- C#
- Entity Framework Core
- SQL Server
- REST APIs

Frontend

- Angular
- SCSS
- TypeScript

Architecture

- Clean Architecture
- DDD
- Repository Pattern
- Outbox Pattern
- Event Driven Architecture

Testing

- xUnit

---

## Running

### Backend

dotnet restore

dotnet build

dotnet run --project src/Services/Claims/Claims.Api

Backend runs on

http://localhost:5142

### Angular

cd src/Web/claims-portal

npm install

ng serve

Angular runs on

http://localhost:4200

---

## Database

SQL Server

Database

ClaimsDb

Migration

dotnet ef database update

---

## Current REST APIs

POST /api/claims

GET /api/claims/reference/{claimNumber}

POST /api/claims/{id}/start-review

POST /api/claims/{id}/request-information

POST /api/claims/{id}/information-requests/{requestId}/response

POST /api/claims/{id}/approve

POST /api/claims/{id}/reject

POST /api/claims/{id}/settle

---

## Current MVP Scope

✔ Submit Claim

✔ Track Claim

✔ Officer Workspace

✔ Review Workflow

✔ Information Requests

✔ Approval

✔ Rejection

✔ Settlement

✔ SQL Persistence

✔ Transactional Outbox

---

## Future Enhancements

Authentication & Authorization

- JWT Authentication
- Refresh Tokens
- Identity Server
- Azure AD / Entra ID
- Role Based Access Control

Workflow

- Multi-level Approval
- SLA Management
- Escalation Rules
- Claim Assignment
- Fraud Review

Messaging

- Apache Kafka
- RabbitMQ
- Dead Letter Queue
- Retry Policies

Notifications

- Email
- SMS
- Push Notifications

Reporting

- Power BI
- Operational Dashboards
- Claim Analytics
- KPIs

Observability

- Serilog
- OpenTelemetry
- Prometheus
- Grafana
- Jaeger

Cloud

- Docker
- Kubernetes
- Helm
- Azure AKS
- AWS EKS

Security

- API Gateway
- Rate Limiting
- Secrets Management
- Encryption
- Audit Trail

CI/CD

- GitHub Actions
- Azure DevOps
- Jenkins

Testing

- Integration Tests
- Contract Tests
- Load Testing
- Playwright
- End-to-End Tests


## Application Walkthrough

### Backend API Workflow

![Backend Postman API calls](./docs/Backend_showcase.gif)

### Frontend Claims Workflow

![Claims Platform frontend](./docs/Frontend_showcase.gif)
