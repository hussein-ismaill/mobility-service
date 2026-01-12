---

# 4️⃣ SEBA Mobility Services Backend (Spring Boot)

```md
# SEBA Mobility Services Backend

## Description
Backend implementation for a mobility services application developed using Spring Boot. The system manages rentals, invoices, vehicles, users, and service points with persistent storage, REST APIs, and security features.

## Features
- Persistent entities using JPA
- Inheritance strategies:
- Mapped Superclass for User hierarchy
- Joined Table for Vehicle hierarchy
- CRUD services and repositories
- REST API with controllers for core entities
- JPQL queries:
- Completed rentals
- Customers with unpaid invoices
- Vehicles by service point
- Data validation with Bean Validation
- Global exception handling (404 on missing entities)
- Spring Security with basic user management

## Tech Stack
- Java
- Spring Boot
- Spring Data JPA
- H2 Database
- REST APIs
- Spring Security

## Architecture
- Controller layer for REST endpoints
- Service layer for business logic
- Repository layer using JpaRepository
- Centralized exception and validation handling

## How to Run
Run main in SebaMobilityServicesApplication