# PostgreSQL Database Architecture

## Overview

This phase focuses on designing and implementing the relational database architecture for Mi Equipo, a soccer team management application designed to help coaches manage teams, players, memberships, fees, and payments.

The database architecture separates operational and financial information into related tables, supporting data integrity, controlled access, scalability, and financial accountability.

## Objectives

- Design a relational database architecture.
- Establish relationships between application entities.
- Implement database constraints to maintain data integrity.
- Verify table structures and ownership.
- Review role-based access permissions.
- Separate financial transactions from payment allocations.
- Establish a foundation for secure application development.

## Technologies Used

- Ubuntu Server
- PostgreSQL
- SQL
- PostgreSQL Interactive Terminal (psql)
- Role-Based Access Control (RBAC)
- Relational Database Management Systems (RDBMS)

## Database Architecture

The database consists of seven core tables during this implementation phase.

| Table | Purpose |
|---|---|
| coaches | Stores coach account information |
| teams | Stores teams managed by coaches |
| players | Stores individual player information |
| team_memberships | Associates players with teams |
| fees | Tracks financial obligations |
| payments | Records payments received |
| payment_allocations | Associates payments with specific fees |

---

## 1. Coaches Table

The coaches table establishes the primary entity responsible for managing teams and application resources.

Separating coach information into its own table provides a foundation for account management, resource ownership, and future authorization policies.

### Table Creation

![Coaches Table Creation](./108-postgresql-coaches-table-creation.png)

### Table Structure Verification

Reviewed the table structure, column definitions, data types, and configured constraints.

![Coaches Table Structure](./109-postgresql-coaches-table-structure-verification.png)

### Table Privileges Verification

Reviewed database privileges associated with the coaches table to evaluate access permissions.

![Coaches Table Privileges](./110-postgresql-coaches-table-privileges-verification.png)

---

## 2. Teams Table

The teams table stores information about soccer teams managed through the application.

This design supports coaches managing multiple teams while maintaining a relationship between each team and its responsible coach.

### Table Creation

![Teams Table Creation](./111-postgresql-teams-table-creation.png)

### Table Structure Verification

Reviewed the table structure and relationships established during implementation.

![Teams Table Structure](./112-postgresql-teams-table-structure-verification.png)

### Table Privileges Verification

Reviewed the permissions assigned to database roles for team-related operations.

![Teams Table Privileges](./113-postgresql-teams-table-privileges-verification.png)

### Table and Ownership Validation

Reviewed existing database tables and their associated owners to evaluate object ownership and administrative responsibility.

![Table Ownership Validation](./114-postgresql-table-and-ownership-validation.png)

---

## 3. Players Table

The players table stores individual player information independently from team memberships.

Separating player records from team assignments reduces unnecessary duplication and allows membership information to be managed independently.

### Table Creation

![Players Table Creation](./115-postgresql-players-table-creation.png)

### Table Structure Verification

Reviewed column definitions, data types, and structural configuration.

![Players Table Structure](./116-postgresql-players-table-structure-verification.png)

### Table Privileges Verification

Reviewed database permissions governing access to player information.

![Players Table Privileges](./117-postgresql-players-table-privileges-verification.png)

---

## 4. Team Memberships Table

The team memberships table establishes the relationship between players and teams.

Using a dedicated relationship table allows the application to manage player assignments without duplicating complete player records.

This structure also provides a foundation for associating financial obligations with specific team memberships.

### Table Creation

![Team Memberships Table Creation](./118-postgresql-team-memberships-table-creation.png)

### Table Structure Verification

Reviewed the membership table structure and its relationships with other database entities.

![Team Memberships Structure](./119-postgresql-team-memberships-structure-verification.png)

### Database Constraints Verification

Examined the constraints responsible for maintaining valid membership relationships and referential integrity.

![Team Memberships Constraints](./120-postgresql-team-memberships-constraints-verification.png)

### Table Privileges Verification

Reviewed access permissions associated with membership management.

![Team Memberships Privileges](./121-postgresql-team-memberships-privileges-verification.png)

---

## 5. Fees Table

The fees table records financial obligations associated with team memberships.

Separating fees from payments allows the application to distinguish between amounts owed and amounts received.

This structure supports future outstanding balance calculations and financial reporting.

### Table Creation

![Fees Table Creation](./122-postgresql-fees-table-creation.png)

### Table Structure Verification

Reviewed the financial table structure, column definitions, and data types.

![Fees Table Structure](./123-postgresql-fees-table-structure-verification.png)

### Database Constraints Verification

Examined the constraints governing financial records and their relationships with other entities.

![Fees Constraints](./124-postgresql-fees-constraints-verification.png)

### Financial Permissions Verification

Reviewed database privileges governing access to financial obligations, with particular attention to the principle of least privilege.

![Fees Financial Permissions](./125-postgresql-fees-financial-permissions-verification.png)

---

## 6. Payments Table

The payments table records financial transactions received through the application.

Maintaining payment records independently from fees provides flexibility when processing partial payments, multiple financial obligations, and payment reconciliation.

### Table Creation

![Payments Table Creation](./126-postgresql-payments-table-creation.png)

### Table Structure Verification

Reviewed the structure and configuration of payment records.

![Payments Table Structure](./127-postgresql-payments-table-structure-verification.png)

### Database Constraints Verification

Examined the database constraints responsible for maintaining payment data integrity.

![Payments Constraints](./128-postgresql-payments-constraints-verification.png)

### Financial Permissions Verification

Reviewed role-based permissions associated with payment records and financial data access.

![Payments Financial Permissions](./129-postgresql-payments-financial-permissions-verification.png)

---

## 7. Payment Allocations Table

The payment allocations table establishes the relationship between payments received and individual financial obligations.

This architecture provides a foundation for flexible payment processing while maintaining a record of how funds are distributed.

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

Reviewed the allocation table structure and its relationships with payment and fee records.

![Payment Allocations Structure](./131-postgresql-payment-allocations-structure-verification.png)

### Database Constraints Verification

Examined the constraints supporting valid relationships between payments, fees, and allocation records.

![Payment Allocations Constraints](./132-postgresql-payment-allocations-constraints-verification.png)

### Permissions Verification

Reviewed permissions governing access to payment allocation records.

![Payment Allocations Permissions](./133-postgresql-payment-allocations-permissions-verification.png)

---

## Database Security Considerations

Security was incorporated into the database design throughout this implementation phase.

The following areas were addressed during the design and verification process.

- Database object ownership.
- Role-based access control.
- Principle of least privilege.
- Financial data access permissions.
- Referential integrity.
- Database constraint validation.
- Separation of operational and financial data.
- Separation of administrative and application responsibilities.

Additional security controls, including row-level security, transaction safeguards, and automated auditing, are documented in subsequent implementation phases.

---

## Technical Skills Demonstrated

- PostgreSQL administration
- Relational database design
- SQL schema development
- Database normalization
- Primary and foreign key relationships
- Referential integrity
- Database constraint verification
- Role-based access control
- Database ownership management
- Financial data modeling
- Database security
- Technical documentation

---

## Outcome

This implementation established the seven core relational tables responsible for managing coaches, teams, players, memberships, fees, payments, and payment allocations.

The resulting architecture provides the foundation for controlled payment processing, financial reporting, electronic receipt generation, automated auditing, and application-level authorization.
