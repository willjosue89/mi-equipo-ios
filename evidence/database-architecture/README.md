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
- Apply the principle of least privilege to database resources.
- Verify database structures and security configurations.

## Technologies and Database Concepts

| Technology or Concept | Purpose |
|---|---|
| Ubuntu Server | Linux server infrastructure |
| Docker | Containerized database infrastructure |
| PostgreSQL 18 | Relational database management |
| SQL | Database definition and administration |
| PostgreSQL Interactive Terminal (psql) | Database administration and verification |
| Relational Database Design | Structured data organization |
| Primary Keys | Unique record identification |
| Foreign Keys | Referential integrity |
| Constraints | Data validation and integrity |
| Database Schemas | Logical object organization |
| Role-Based Access Control (RBAC) | Database permission management |
| Least Privilege | Restriction of unnecessary access |
| Relational Modeling | Entity relationships and data organization |

---

## Database Architecture Overview

The initial relational database architecture consists of seven core tables supporting team management and financial operations.

| Table | Responsibility |
|---|---|
| `coaches` | Stores coach account information |
| `teams` | Stores soccer team information |
| `players` | Stores player information |
| `team_memberships` | Manages relationships between players and teams |
| `fees` | Records financial obligations |
| `payments` | Records financial transactions |
| `payment_allocations` | Associates payments with outstanding fees |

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
```

### Database Relationships

| Parent Entity | Related Entity | Relationship |
|---|---|---|
| Coaches | Teams | One-to-many |
| Teams | Team Memberships | One-to-many |
| Players | Team Memberships | One-to-many |
| Team Memberships | Fees | One-to-many |
| Team Memberships | Payments | One-to-many |
| Payments | Payment Allocations | One-to-many |
| Fees | Payment Allocations | One-to-many |

The team memberships table establishes a many-to-many relationship between players and teams.

Similarly, the payment allocations table establishes a many-to-many relationship between payments and financial obligations.

These relationships provide flexibility when managing team assignments, partial payments and financial reconciliation.

---

## Database Design Decisions

### Separation of Players and Team Memberships

Player information is stored independently from team membership records.

This design allows membership information to change without requiring complete player records to be duplicated.

### Separation of Fees and Payments

Financial obligations and received payments are maintained in separate tables.

This allows the application to distinguish between the amount a player owes and the amount received.

### Dedicated Payment Allocation Table

A dedicated allocation table associates received payments with individual financial obligations.

This design supports partial payments, multiple payments toward a single fee and the distribution of one payment across multiple fees.

### Database-Level Integrity

Primary keys, foreign keys and database constraints establish integrity requirements within PostgreSQL.

Database-level validation provides an additional layer of protection against inconsistent application data.

### Security by Design

Database ownership and access permissions were reviewed throughout the implementation process to support controlled access to application resources.

---

# Database Implementation and Verification

## 1. Coaches Table

The coaches table establishes the primary entity responsible for managing teams and application resources.

I created this table to provide a centralized location for coach account information and establish a foundation for resource ownership, authentication and authorization.

### Table Creation

![Coaches Table Creation](./108-postgresql-coaches-table-creation.png)

### Table Structure Verification

I reviewed the table structure, column definitions, data types and configured constraints.

![Coaches Table Structure](./109-postgresql-coaches-table-structure-verification.png)

### Table Privileges Verification

I reviewed the database privileges associated with the coaches table to evaluate access permissions and role assignments.

![Coaches Table Privileges](./110-postgresql-coaches-table-privileges-verification.png)

---

## 2. Teams Table

The teams table stores information about soccer teams managed through the application.

The relationship between coaches and teams allows an individual coach to manage multiple teams while maintaining an association between each team and its responsible coach.

### Table Creation

![Teams Table Creation](./111-postgresql-teams-table-creation.png)

### Table Structure Verification

I reviewed the table structure and relationships established during implementation.

![Teams Table Structure](./112-postgresql-teams-table-structure-verification.png)

### Table Privileges Verification

I reviewed the permissions assigned to database roles for team-related operations.

![Teams Table Privileges](./113-postgresql-teams-table-privileges-verification.png)

### Table and Ownership Validation

I reviewed existing database tables and their associated owners to evaluate object ownership and administrative responsibility.

![Table Ownership Validation](./114-postgresql-table-and-ownership-validation.png)

---

## 3. Players Table

The players table stores individual player information independently from team memberships.

Separating player records from team assignments reduces unnecessary duplication and allows membership information to be managed independently.

### Table Creation

![Players Table Creation](./115-postgresql-players-table-creation.png)

### Table Structure Verification

I reviewed column definitions, data types and structural configuration.

![Players Table Structure](./116-postgresql-players-table-structure-verification.png)

### Table Privileges Verification

I reviewed database permissions governing access to player information.

![Players Table Privileges](./117-postgresql-players-table-privileges-verification.png)

---

## 4. Team Memberships Table

The team memberships table establishes the relationship between players and teams.

I implemented a dedicated relationship table to manage player assignments without duplicating complete player records.

This structure also provides a foundation for associating financial obligations and payments with specific team memberships.

### Table Creation

![Team Memberships Table Creation](./118-postgresql-team-memberships-table-creation.png)

### Table Structure Verification

I reviewed the membership table structure and its relationships with other database entities.

![Team Memberships Structure](./119-postgresql-team-memberships-structure-verification.png)

### Database Constraints Verification

I examined the constraints responsible for maintaining valid membership relationships and referential integrity.

![Team Memberships Constraints](./120-postgresql-team-memberships-constraints-verification.png)

### Table Privileges Verification

I reviewed access permissions associated with membership management.

![Team Memberships Privileges](./121-postgresql-team-memberships-privileges-verification.png)

---

## 5. Fees Table

The fees table records financial obligations associated with team memberships.

Separating fees from payments allows the application to distinguish between amounts owed and amounts received.

This structure supports outstanding balance calculations, financial reporting and payment reconciliation.

### Table Creation

![Fees Table Creation](./122-postgresql-fees-table-creation.png)

### Table Structure Verification

I reviewed the financial table structure, column definitions and data types.

![Fees Table Structure](./123-postgresql-fees-table-structure-verification.png)

### Database Constraints Verification

I examined the constraints governing financial records and their relationships with other entities.

![Fees Constraints](./124-postgresql-fees-constraints-verification.png)

### Financial Permissions Verification

I reviewed database privileges governing access to financial obligations, with particular attention to the principle of least privilege.

![Fees Financial Permissions](./125-postgresql-fees-financial-permissions-verification.png)

---

## 6. Payments Table

The payments table records financial transactions received through the application.

Maintaining payment records independently from fees provides flexibility when processing partial payments, multiple financial obligations and payment reconciliation.

### Table Creation

![Payments Table Creation](./126-postgresql-payments-table-creation.png)

### Table Structure Verification

I reviewed the structure and configuration of payment records.

![Payments Table Structure](./127-postgresql-payments-table-structure-verification.png)

### Database Constraints Verification

I examined the database constraints responsible for maintaining payment data integrity.

![Payments Constraints](./128-postgresql-payments-constraints-verification.png)

### Financial Permissions Verification

I reviewed role-based permissions associated with payment records and financial data access.

![Payments Financial Permissions](./129-postgresql-payments-financial-permissions-verification.png)

---

## 7. Payment Allocations Table

The payment allocations table establishes the relationship between payments received and individual financial obligations.

I implemented this table to support flexible payment processing while maintaining a record of how funds are distributed.

The design supports the following scenarios.

- Partial payment of an outstanding fee.
- Multiple payments applied to a single fee.
- Distribution of a payment across multiple fees.
- Outstanding balance calculations.
- Payment reconciliation.
- Financial transaction traceability.

### Table Creation

![Payment Allocations Table Creation](./130-postgresql-payment-allocations-table-creation.png)

### Table Structure Verification

I reviewed the allocation table structure and its relationships with payment and fee records.

![Payment Allocations Structure](./131-postgresql-payment-allocations-structure-verification.png)

### Database Constraints Verification

I examined the constraints supporting valid relationships between payments, fees and allocation records.

![Payment Allocations Constraints](./132-postgresql-payment-allocations-constraints-verification.png)

### Permissions Verification

I reviewed permissions governing access to payment allocation records.

![Payment Allocations Permissions](./133-postgresql-payment-allocations-permissions-verification.png)

---

## Financial Architecture Example

The following hypothetical example demonstrates how the database architecture supports partial payments and payment distribution across financial obligations.

### Outstanding Financial Obligations

| Fee | Original Amount | Amount Paid | Outstanding Balance |
|---|---:|---:|---:|
| Monthly Membership | $500 MXN | $500 MXN | $0 MXN |
| Uniform | $800 MXN | $300 MXN | $500 MXN |
| Tournament Registration | $400 MXN | $0 MXN | $400 MXN |
| **Total** | **$1,700 MXN** | **$800 MXN** | **$900 MXN** |

### Payment Allocation Workflow

```mermaid
flowchart TD
    A["Payment received — $800 MXN"]
    B["Payment allocation"]
    C["Membership — $500 MXN"]
    D["Uniform — $300 MXN"]
    E["Membership balance — $0 MXN"]
    F["Uniform balance — $500 MXN"]

    A --> B
    B --> C
    B --> D
    C --> E
    D --> F
```

In this example, a single payment satisfies one financial obligation completely and partially satisfies another.

The tournament registration fee remains outstanding.

The payment allocation architecture allows these relationships to be maintained without duplicating the original payment transaction.

---

## Database Implementation Summary

| Database Component | Implementation and Verification | Evidence |
|---|---|---|
| Coaches | Table creation, structure and privileges | 108–110 |
| Teams | Table creation, structure and privileges | 111–113 |
| Table Ownership | Database object ownership validation | 114 |
| Players | Table creation, structure and privileges | 115–117 |
| Team Memberships | Relationships, constraints and permissions | 118–121 |
| Fees | Financial obligations and access permissions | 122–125 |
| Payments | Financial transactions and access permissions | 126–129 |
| Payment Allocations | Payment relationships, constraints and permissions | 130–133 |

---

## Database Security Considerations

Security was incorporated into the database architecture throughout the implementation process.

### Role-Based Access Control

Database roles provide a mechanism for controlling access to database objects and permitted operations.

### Principle of Least Privilege

Database permissions were reviewed to reduce unnecessary access to application and financial resources.

### Referential Integrity

Foreign key relationships help prevent invalid associations between database records.

### Data Integrity

Database constraints provide protection against inconsistent or invalid information.

### Separation of Responsibilities

Administrative database operations, object ownership and application-level access are managed through separate database responsibilities.

### Financial Data Protection

Permissions associated with financial tables were reviewed to support controlled access to payment and fee information.

### Defense in Depth

Database-level constraints and access restrictions complement application-level validation and authorization mechanisms.

---

## Technical Skills Demonstrated

- Linux server administration
- PostgreSQL administration
- SQL database development
- Relational database design
- Entity relationship modeling
- Database normalization principles
- Primary and foreign key implementation
- One-to-many relationships
- Many-to-many relationships
- Referential integrity
- Database constraint implementation
- Database schema management
- Role-based access control
- Database ownership management
- Database privilege verification
- Financial data modeling
- Database security
- Technical documentation

---

## Lessons Learned

Throughout this implementation, I developed a better understanding of how relational database design decisions affect application security, scalability and financial accuracy.

Key lessons included:

- Separating related entities reduces unnecessary data duplication.
- Relationship tables provide flexibility when designing complex application relationships.
- Financial obligations and received payments require independent record management.
- Database constraints help enforce integrity independently of application logic.
- Database ownership and permissions require verification after creating new objects.
- Security requirements should be considered during database design.
- A well-structured relational database simplifies subsequent reporting and authorization development.

---

## Outcome

I established the seven core relational database tables responsible for managing coaches, teams, players, memberships, fees, payments and payment allocations.

The resulting architecture provides a foundation for controlled payment processing, financial reporting, electronic receipt generation, automated auditing and coach-specific authorization.

Additional implementation and security testing are documented in the following sections.

## Related Documentation

| Documentation | Description |
|---|---|
| [PostgreSQL Security](../postgresql-security/) | Database roles, ownership and privilege management |
| [Payment Processing](../payment-processing/) | Payment allocation and financial transaction validation |
| [Database Auditing](../database-auditing/) | Automated activity logging and database triggers |
| [Timestamp Automation](../timestamp-automation/) | Automated timestamp management and integrity testing |
| [Electronic Receipts](../electronic-receipts/) | Receipt generation and duplicate prevention |
| [Row-Level Security](../row-level-security/) | Record-level access restrictions |
| [Authentication Management](../authentication-management/) | Authentication identities and account management |
| [Authorization Security](../authorization-security/) | Protected coach authorization contexts |
| [Database Migrations](../database-migrations/) | Schema migration and database change management |

---

[← Return to Main Project Documentation](../../README.md)
