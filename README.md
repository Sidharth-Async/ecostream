# EcoStream — Logistics Tracking API

Java · Spring Boot · PostgreSQL · Redis · Docker

A RESTful API for managing shipment routes and logistics tracking data.

---

## What it solves

Logistics platforms need to track shipments and routes efficiently. Read-heavy location endpoints can hammer the database, and malformed input can corrupt shipment records. EcoStream caches frequent lookups in Redis and validates every request before it reaches the database.

---

## Key features

| Area | Implementation | Why |
|------|---------------|-----|
| **Shipment & route CRUD** | REST endpoints with Spring Data JPA | Create, query, and update logistics data through standard HTTP verbs |
| **Read caching** | Redis layer in front of location endpoints | Reduces redundant database queries for frequently accessed routing data |
| **Input validation** | Spring Validation annotations | Blocks malformed payloads at the controller layer |
| **Error handling** | `@ControllerAdvice` | Centralized, standardized API error responses across all endpoints |
| **Architecture** | Controller → Service → Repository | Clean separation of concerns; easy to test and maintain |
| **Local dev** | Docker Compose | One-command startup for PostgreSQL + Redis + API |

---

## Tech stack

**Backend:** Java 17+, Spring Boot, Spring Data JPA, Hibernate
**Database:** PostgreSQL
**Caching:** Redis
**DevOps:** Docker, Docker Compose
**Testing:** JUnit 5, Mockito

---

## API overview

```http
# Create a route
POST   /api/v1/routes

# List all routes
GET    /api/v1/routes

# Get route by ID
GET    /api/v1/routes/{id}

# Create a shipment
POST   /api/v1/shipments

# Get shipment by ID
GET    /api/v1/shipments/{id}

# Update shipment status
PATCH  /api/v1/shipments/{id}

Exact paths and request bodies depend on your controller mappings — update this section to match your code.

---

Run locally

git clone https://github.com/Sidharth-Async/ecostream.git
cd ecostream

# Start PostgreSQL, Redis, and the API
docker compose up --build -d

- API: http://localhost:8080

Or run without Docker:

./mvnw spring-boot:run

Make sure PostgreSQL and Redis are running on their default ports (5432 and 6379) and configured in application.properties.

---
