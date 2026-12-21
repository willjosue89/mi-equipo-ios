# Relational Database Architecture

## Overview

This section documents the design and implementation of the core relational database architecture for Mi Equipo, an iOS financial management application designed for soccer coaches.

Following the implementation of PostgreSQL authentication, role-based access control and database privilege restrictions, I developed the relational database structures responsible for managing coaches, teams, players, memberships, fees, payments and payment allocations.

The database architecture was designed to support multiple teams, maintain financial records, enforce data integrity and establish a foundation for application-level authorization.

## Objectives

- Design a relational database capable of supporting multiple soccer teams.
- Establish relationships between coaches, teams and players.
- Implement primary and foreign key relationships.
- Enforce referential integrity.
- Configure table ownership and access permissions.
- Separate financial obligations from payment transactions.
- Support partial payments and payment allocation.
- Establish a foundation for financial reporting and reconciliation.

## Technologies and Database Concepts

| Technology or Concept | Purpose |
|---|---|
| PostgreSQL 18 | Relational database management |
| SQL | Database definition and administration |
| Relational Database Design | Structured data organization |
| Primary Keys | Unique record identification |
| Foreign Keys | Referential integrity |
| Constraints | Data validation and integrity |
| Database Schemas | Logical object organization |
| Role-Based Access Control | Database permission management |
| Least Privilege | Restriction of unnecessary access |
| Relational Modeling | Entity relationships and data organization |

---

## Database Architecture Overview

The initial relational database architecture consists of seven core tables supporting team management and financial operations.

| Table | Responsibility |
|---|---|
| coaches | Stores coach account information |
| teams | Stores soccer team information |
| players | Stores player information |
| team_memberships | Manages relationships between players and teams |
| fees | Records financial obligations |
| payments | Records financial transactions |
| payment_allocations | Associates payments with outstanding fees |

### Conceptual Entity Relationship Diagram

The following diagram represents the intended logical relationships between the core application entities.

```mermaid
erDiagram
    COACHES ||--o{ TEAMS : manages
    TEAMS ||--o{ TEAM_MEMBERSHIPS : contains
    PLAYERS ||--o{ TEAM_MEMBERSHIPS : participates_in
    TEAM_MEMBERSHIPS ||--o{ FEES : incurs
    TEAM_MEMBERSHIPS ||--o{ PAYMENTS : receives
    PAYMENTS ||--o{ PAYMENT_ALLOCATIONS : distributes
    FEES ||--o{ PAYMENT_ALLOCATIONS : settles
