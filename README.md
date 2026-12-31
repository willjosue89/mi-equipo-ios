# ⚽ Mi Equipo — iOS Soccer Team Financial Management

![Status](https://img.shields.io/badge/Status-In%20Development-blue)
![Platform](https://img.shields.io/badge/Platform-iOS-black?logo=apple)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420?logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white)
![Security](https://img.shields.io/badge/Focus-Cybersecurity-228B22)
![Documentation](https://img.shields.io/badge/Documentation-SDLC-purple)

## Project Overview

Mi Equipo is an iOS application under development designed to help soccer coaches manage multiple teams, organize player information, track financial obligations, record payments, monitor expenses and maintain accurate financial records.

The application is intended primarily for Spanish-speaking soccer coaches operating in Mexico, with planned support for Mexican pesos (MXN), regional payment methods and electronic payment confirmations.

I am developing this project to address a real-world financial management problem while gaining practical experience in Linux system administration, networking, virtualization, containerization, relational database development, cybersecurity and software engineering.

This repository documents the Software Development Life Cycle (SDLC), beginning with requirements gathering and infrastructure deployment and progressing through database engineering, security implementation, application development, testing and deployment.

> **Current development phase:** Database-wide security validation and default privilege hardening completed in the laboratory environment; preparing for backend API development and integration.

> **Documentation milestone:** 362 technical evidence screenshots documenting infrastructure deployment, database engineering, cybersecurity implementation and controlled testing.

---

## Project Navigation

- [Project Objectives](#project-objectives)
- [Development Progress](#development-progress)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Database Architecture](#database-architecture)
- [Cybersecurity and Access Control](#cybersecurity-and-access-control)
- [Financial Management Architecture](#financial-management-architecture)
- [Technical Documentation and Evidence](#technical-documentation-and-evidence)
- [Security and Functional Testing](#security-and-functional-testing)
- [Development Roadmap](#development-roadmap)
- [Technical Skills Demonstrated](#technical-skills-demonstrated)
- [Lessons Learned](#lessons-learned)
- [Author](#author)

---

## Project Objectives

- Develop an iOS application for soccer team financial management.
- Support coaches managing multiple teams.
- Maintain centralized player and membership records.
- Track outstanding fees, payments and financial balances.
- Support partial payments and payment reconciliation.
- Generate electronic payment receipts.
- Protect personal and financial information.
- Implement authentication and authorization controls.
- Establish secure and reproducible server infrastructure.
- Implement encrypted backup and recovery capabilities.
- Document implementation, troubleshooting and security testing throughout development.

---

## Development Progress

| Development Phase | Status |
|---|---|
| Software Requirements Specification | ✅ Documented |
| Application Requirements Analysis | ✅ Documented |
| Virtualized Server Infrastructure | ✅ Implemented |
| Ubuntu Server Deployment | ✅ Implemented |
| SSH Configuration and Hardening | ✅ Implemented |
| Firewall Configuration | ✅ Implemented |
| Docker Installation | ✅ Implemented |
| Docker Network Segmentation | ✅ Implemented |
| PostgreSQL Deployment | ✅ Implemented |
| Database Roles and Permissions | ✅ Implemented |
| Relational Database Architecture | ✅ Implemented |
| Database Payment Allocation Logic | ✅ Implemented and Tested |
| Automated Database Auditing | ✅ Implemented and Tested |
| Timestamp Automation | ✅ Implemented and Tested |
| Database Receipt Generation | ✅ Implemented and Tested |
| Authentication Identity Infrastructure | ✅ Implemented |
| Protected Authorization Context | ✅ Implemented and Tested |
| Initial Row-Level Security | ✅ Implemented |
| Database Migration Management | 🟡 In Progress |
| Dynamic Coach-Specific Authorization | ✅ Implemented and Tested |
| Coach-Specific Financial Data Isolation | ✅ Implemented and Tested |
| Fee Access Security | ✅ Implemented and Tested |
| Payment Access Security | ✅ Implemented and Tested |
| Payment Allocation Security | ✅ Implemented and Tested |
| Receipt Access Security | ✅ Implemented and Tested |
| Financial Dashboard Security | ✅ Implemented and Tested |
| Financial Security Audit | ✅ Completed |
| Database-Wide Security Validation | ✅ Completed |
| Default Privilege Hardening | ✅ Implemented and Tested |
| Backend API Development | ⏳ Planned |
| iOS Application Development | ⏳ Planned |
| External Authentication Integration | ⏳ Planned |
| Payment Gateway Integration | ⏳ Planned |
| Encrypted Backup and Recovery | ⏳ Planned |
| Production Deployment | ⏳ Planned |

Implementation status reflects development and controlled testing within a laboratory environment. Production readiness and end-to-end application security validation remain future milestones.

---

## Technology Stack

### Infrastructure and Systems Administration

| Technology | Implementation |
|---|---|
| Ubuntu Server | Linux server infrastructure |
| Oracle VirtualBox | Server virtualization |
| OpenSSH | Remote server administration |
| SSH Public Key Authentication | Administrative access control |
| UFW | Host-based firewall management |
| Linux CLI | System configuration and administration |
| Docker | Containerized application infrastructure |
| Docker Networking | Container communication and segmentation |

### Database Engineering

| Technology | Implementation |
|---|---|
| PostgreSQL 18 | Relational database management |
| SQL | Database definition and administration |
| PL/pgSQL | Database functions and business logic |
| PostgreSQL Schemas | Database object organization |
| Database Constraints | Data integrity enforcement |
| Database Triggers | Automated auditing and timestamp management |
| Database Transactions | Financial consistency and recovery |
| Row-Level Security | Record-level authorization |

### Security and Development

| Technology or Concept | Implementation |
|---|---|
| Role-Based Access Control | Database privilege management |
| Identity and Access Management | Authentication identity architecture |
| Principle of Least Privilege | Restricted access to database resources |
| Network Segmentation | Infrastructure isolation |
| Automated Auditing | Database activity monitoring |
| Git | Version control |
| GitHub | Repository and documentation management |
| Markdown | Technical documentation |
| Mermaid | Architecture visualization |

---

## System Architecture

Mi Equipo follows a planned client-server architecture designed to separate the mobile application, backend services and database infrastructure.

The current development environment consists of a virtualized Ubuntu Server environment, Docker infrastructure and a PostgreSQL relational database.

### Current Infrastructure

```mermaid
flowchart TD
    A["Ubuntu Host Workstation"]
    B["VirtualBox"]
    C["Ubuntu Server"]
    D["OpenSSH"]
    E["UFW Firewall"]
    F["Docker Engine"]
    G["Docker Networks"]
    H["PostgreSQL 18"]
    I["Application Database"]
    J["Database Security Controls"]

    A --> B
    B --> C
    A -->|"SSH Administration"| D
    D --> C
    C --> E
    C --> F
    F --> G
    G --> H
    H --> I
    I --> J
```

### Intended Application Architecture

```mermaid
flowchart TD
    A["iOS Application"]
    B["Backend API"]
    C["Authentication Provider"]
    D["Authorization Layer"]
    E["PostgreSQL Database"]
    F["Payment Services"]
    G["Electronic Receipts"]
    H["Encrypted Backups"]
    I["Audit Records"]

    A -->|"HTTPS"| B
    B --> C
    B --> D
    D --> E
    B --> F
    B --> G
    E --> H
    E --> I
```

The intended architecture keeps database access behind a trusted backend service. The mobile application will communicate with the backend API without requiring direct access to PostgreSQL.

Backend services, external integrations and mobile application components remain under development or planning.

---

## Database Architecture

The relational database was designed to support multiple coaches, teams, players and financial transactions while maintaining referential integrity.

### Core Database Entities

| Table | Responsibility |
|---|---|
| `coaches` | Coach account information |
| `teams` | Soccer team management |
| `players` | Player information |
| `team_memberships` | Player and team relationships |
| `fees` | Financial obligations |
| `payments` | Received payments |
| `payment_allocations` | Distribution of payments across fees |
| `receipts` | Electronic payment documentation |
| `audit_logs` | Historical database activity |
| `auth_identities` | Authentication identity associations |
| `coach_context` | Protected transaction-scoped authorization context |

### Core Entity Relationship Diagram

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

### Database Engineering Highlights

- Relational database modeling.
- Primary and foreign key relationships.
- One-to-many and many-to-many relationships.
- Referential integrity enforcement.
- Database-level input validation.
- Controlled financial transaction processing.
- Automated activity logging.
- Transaction rollback and recovery.
- Database function execution restrictions.
- Initial schema migration management.

[View Database Architecture Documentation](./evidence/database-architecture/)

---

## Cybersecurity and Access Control

Security is incorporated throughout the development lifecycle, beginning with server infrastructure and extending into database architecture, authentication and authorization.

### Infrastructure Security

- SSH public key authentication.
- Remote administration hardening.
- Host-based firewall configuration.
- Linux security patch management.
- Container network segmentation.
- Service availability verification.
- Database network exposure restrictions.

### Database Security

- Role-Based Access Control (RBAC).
- Principle of least privilege.
- Database ownership separation.
- Restricted database object privileges.
- Function execution permissions.
- Row-Level Security (RLS).
- Default-deny row access behavior.
- Protected authorization contexts.
- Automated database auditing.
- Timestamp integrity controls.
- Dynamic coach-specific Row-Level Security policies.
- Ownership-based access control for coaches, teams, players and memberships.
- Cross-coach personal and financial data isolation.
- Ownership-based fee, payment, allocation and receipt access controls.
- Restricted direct financial record insertion, modification and deletion.
- Financial dashboard authorization and reporting isolation.
- Financial function execution privilege auditing.
- Financial table privilege auditing.
- Post-security financial reconciliation and integrity validation.
- Transaction-scoped authorization isolation and reassignment prevention.
- Restricted SECURITY DEFINER function search paths.
- Schema privilege isolation and database role privilege review.
- Default privilege hardening for future tables, sequences and functions.

## Backend Infrastructure and Security

Following the implementation and validation of the PostgreSQL database security architecture, I began developing the backend infrastructure responsible for supporting communication between the Mi Equipo iOS application and its database.

The backend was developed using Python and FastAPI, deployed within Docker and integrated with PostgreSQL through a restricted database authentication architecture.

This development phase focused on container security, database authentication, transaction-scoped authorization, identity protection and least privilege enforcement.

### Backend Technology Stack

| Technology | Purpose |
|---|---|
| Ubuntu Server | Backend infrastructure hosting |
| VMware | Server virtualization |
| Docker | Application containerization |
| Python | Backend application development |
| FastAPI | REST API framework |
| Uvicorn | ASGI application server |
| PostgreSQL 18 | Relational database management |
| SCRAM-SHA-256 | Database authentication |
| Row-Level Security | Coach-specific data isolation |
| Role-Based Access Control | Database privilege management |

### Backend Architecture

The backend architecture separates application processing, database authentication, trusted identity management and restricted business operations.

The following diagram illustrates the intended application architecture, including components that remain under development.

```mermaid
flowchart TD
    A[Mi Equipo iOS Application] --> B[FastAPI Backend]
    B --> C[Identity Verification]
    C --> D[PostgreSQL Backend Login]
    D --> E[Trusted Backend Role]
    E --> F[Coach Authorization Context]
    F --> G[Restricted Application Role]
    G --> H[Row-Level Security]
    H --> I[(PostgreSQL Database)]
```

The containerized backend and database authorization components have been validated within the development environment. External identity verification and iOS application integration remain under development.

### Backend Deployment

I built and deployed a containerized FastAPI backend within the existing Ubuntu Server infrastructure.

The deployment included restricted API port publication, non-root container execution, application health verification and internal PostgreSQL network connectivity testing.

- Docker image creation and versioning.
- FastAPI container deployment.
- HTTP endpoint availability verification.
- Non-root execution under UID 999.
- Internal Docker DNS resolution.
- PostgreSQL TCP connectivity validation.

[View Backend Deployment Documentation and Evidence](./evidence/backend-deployment/)

### Backend Database Authentication

I implemented a dedicated PostgreSQL backend login role with restricted privileges and controlled operational role membership.

The authentication architecture separates database connection establishment from application authorization.

- SCRAM-SHA-256 database authentication.
- Dedicated backend login role.
- Restricted connection privileges.
- Disabled automatic privilege inheritance.
- Unauthorized connection prevention.
- Controlled database role membership.

[View Backend Database Authentication Documentation and Evidence](./evidence/backend-database-authentication/)

### Backend Authorization Security

I implemented and validated transaction-scoped database authorization to support independent coach accounts within a shared database environment.

- Controlled database role switching.
- Database ownership escalation prevention.
- Superuser privilege escalation prevention.
- Cross-coach data isolation.
- Authorization context isolation.
- Role restoration following transaction rollback.

[View Backend Authorization Security Documentation and Evidence](./evidence/backend-authorization-security/)

### Backend Identity Security

I evaluated the security controls responsible for protecting authentication identities, authorization contexts and internal audit records.

- Restricted authentication identity access.
- Protected authorization context records.
- Internal audit log protection.
- Controlled identity resolution.
- Authorization context reassignment prevention.
- Invalid and nonexistent account rejection.
- Inactive account authorization prevention.

[View Backend Identity Security Documentation and Evidence](./evidence/backend-identity-security/)

### Backend Privilege Audit

I performed a comprehensive database privilege assessment to verify that the trusted backend role operated within its designated authorization responsibilities.

| Security Assessment | Result |
|---|---|
| Application Tables Audited | 11 |
| Database Sequences Audited | 10 |
| Database Functions Audited | 9 |
| Authorized Backend Functions | 2 |
| Restricted Backend Functions | 7 |
| Direct Backend CRUD Privileges | Restricted |
| Direct Column-Level Access | Restricted |
| Schema Object Creation | Restricted |
| Direct Sequence Access | Restricted |
| Superuser Privileges | Disabled |
| RLS Bypass Privileges | Disabled |

The assessment established a documented security baseline for future backend development and privilege management.

[View Backend Privilege Audit Documentation and Evidence](./evidence/backend-privilege-audit/)

### Backend Security Milestones

| Milestone | Status |
|---|---|
| FastAPI Backend Deployment | ✅ Complete |
| Docker Container Security Validation | ✅ Complete |
| API Health Validation | ✅ Complete |
| PostgreSQL Network Connectivity | ✅ Complete |
| Database Authentication | ✅ Complete |
| Restricted Backend Login Configuration | ✅ Complete |
| Transaction-Scoped Authorization | ✅ Complete |
| Privilege Escalation Prevention Testing | ✅ Complete |
| Cross-Coach Data Isolation Testing | ✅ Complete |
| Identity Protection Validation | ✅ Complete |
| Backend Privilege Auditing | ✅ Complete |
| Secure Credential Management | Planned |
| Database Connection Pooling | Planned |
| Reusable Transaction Management | Planned |
| Google Identity Token Verification | Planned |
| Protected API Endpoints | Planned |
| End-to-End API Security Testing | Planned |
| iOS Application Integration | Planned |

### Technical Skills Demonstrated

- Linux server administration.
- Docker container deployment and hardening.
- Python backend development.
- REST API infrastructure.
- Database authentication and authorization.
- PostgreSQL privilege auditing.
- Role-Based Access Control.
- Multi-tenant data isolation.
- Identity and access management.
- Transaction lifecycle management.
- Network connectivity troubleshooting.
- Least privilege enforcement.
- Defense-in-depth architecture.
- Positive and negative security testing.
- Technical documentation.

### Current Development Status

Mi Equipo has a functioning containerized backend environment and a validated PostgreSQL authorization architecture.

The completed infrastructure supports authenticated database connectivity, restricted operational roles, transaction-scoped authorization and coach-specific database access.

The next development phase will focus on secure credential management, reusable database connections, external identity verification and protected API endpoints before integrating the iOS application.
### Database Security Validation Baseline

- All 11 application tables have RLS enabled, with 16 configured policies.
- Three internal tables have no RLS policies; no DELETE policies are configured.
- FORCE ROW LEVEL SECURITY is not enabled; table owners retain normal RLS bypass behavior.
- Direct financial writes are restricted, with explicitly granted column-level fee insertion subject to RLS.
- Unnecessary automatic application grants on future tables and sequences were removed, and default PUBLIC function execution was revoked for objects created by the application owner.
- Controlled tests verified cross-coach isolation and the hardened default privilege configuration.

[View Database Security Validation](./evidence/database-security-validation/)
### Identity and Access Management

- Authentication identity management.
- Multiple authentication provider identity support.
- Duplicate identity prevention.
- Inactive account validation.
- Atomic coach registration.
- Protected coach identification.
- Unauthorized identity switching prevention.
- Authorization context cleanup.

### Security Architecture

```mermaid
flowchart TD
    A["Authenticated Application Request"]
    B["Backend Identity Verification"]
    C["Coach Identity Resolution"]
    D{"Active Coach Account?"}
    E["Protected Authorization Context"]
    F["Row-Level Security Policies"]
    G{"Authorized Resource?"}
    H["Permitted Database Operation"]
    I["Access Denied"]
    J["Audit Logging for Monitored Changes"]

    A --> B
    B --> C
    C --> D
    D -->|"Yes"| E
    D -->|"No"| I
    E --> F
    F --> G
    G -->|"Yes"| H
    G -->|"No"| I
    H --> J
```

This diagram represents the intended end-to-end authorization workflow. Database-level coach-specific Row-Level Security policies, protected authorization contexts and ownership-based financial access controls have been implemented and tested within the controlled laboratory environment.

Backend identity verification, secure database connection reuse and end-to-end application authorization remain subject to further implementation and validation.

### Security Principles

| Principle | Application |
|---|---|
| Confidentiality | Restrict access to personal and financial information |
| Integrity | Enforce constraints and financial validation |
| Availability | Maintain server infrastructure and plan recovery capabilities |
| Least Privilege | Limit unnecessary administrative and application permissions |
| Defense in Depth | Combine infrastructure, database and application security controls |
| Accountability | Maintain historical records of monitored database changes |
| Separation of Duties | Separate administrative, ownership and application responsibilities |
| Default Deny | Restrict access unless an applicable authorization policy permits it |

---

## Financial Management Architecture

The financial architecture separates financial obligations, received payments and payment allocations.

This design supports flexible payment management while maintaining the ability to reconcile financial records.

### Implemented Database Capabilities

- Fee registration.
- Payment recording.
- Partial payment allocation.
- Multiple payment allocation.
- Outstanding balance calculation.
- Insufficient balance rejection.
- Fee overpayment prevention.
- Negative allocation rejection.
- Cross-membership allocation rejection.
- Financial reporting.
- Payment reconciliation.
- Electronic receipt generation.
- Duplicate receipt prevention.

### Payment Processing Workflow

```mermaid
flowchart TD
    A["Recorded Payment"]
    B["Validate Membership"]
    C["Validate Available Balance"]
    D["Validate Outstanding Fee"]
    E{"Valid Allocation?"}
    F["Record Payment Allocation"]
    G["Calculate Remaining Balance"]
    H["Reject Invalid Allocation"]
    I["Financial Reporting"]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|"Yes"| F
    E -->|"No"| H
    F --> G
    G --> I
```

The current implementation focuses on database-level financial processing using controlled test records. Live banking transactions and external payment gateway integrations remain planned features.

[View Payment Processing Documentation](./evidence/payment-processing/)

[View Electronic Receipt Documentation](./evidence/electronic-receipts/)

---

## Technical Documentation and Evidence

The following sections contain detailed implementation procedures, configuration evidence, screenshots, verification results and controlled testing documentation.

Each directory represents a specific development or infrastructure milestone.

### 01 — Infrastructure and Systems Administration

| Documentation | Technical Focus |
|---|---|
| [Server Setup](./evidence/server-setup/) | Virtualization, Ubuntu Server, SSH hardening and firewall configuration |
| [Docker Installation](./evidence/docker-installation/) | Docker deployment, container management and verification |
| [Server Maintenance](./evidence/server-maintenance/) | Security updates, patch management and service availability |
| [Docker Networking](./evidence/docker-networking/) | Network segmentation, container communication and DNS resolution |

### 02 — Database Deployment and Engineering

| Documentation | Technical Focus |
|---|---|
| [PostgreSQL Deployment](./evidence/postgresql-deployment/) | Containerized PostgreSQL deployment and validation |
| [PostgreSQL Security](./evidence/postgresql-security/) | Database authentication, ownership, privileges and access restrictions |
| [Database Architecture](./evidence/database-architecture/) | Relational modeling, constraints and entity relationships |
| [Database Migrations](./evidence/database-migrations/) | Initial schema migration and database change management |

### 03 — Financial Processing and Database Automation

| Documentation | Technical Focus |
|---|---|
| [Payment Processing](./evidence/payment-processing/) | Financial validation, payment allocations and transaction recovery |
| [Database Auditing](./evidence/database-auditing/) | Automated activity logging and database triggers |
| [Timestamp Automation](./evidence/timestamp-automation/) | Timestamp integrity and automatic modification tracking |
| [Electronic Receipts](./evidence/electronic-receipts/) | Receipt generation, idempotency and payment validation |

### 04 — Cybersecurity and Identity Management

| Documentation | Technical Focus |
|---|---|
| [Row-Level Security](./evidence/row-level-security/) | Default-deny policies and selective record access |
| [Authentication Management](./evidence/authentication-management/) | Identity management, account validation and atomic registration |
| [Authorization Security](./evidence/authorization-security/) | Protected authorization contexts and identity manipulation prevention |

### 05 — Ownership-Based Authorization

| Documentation | Technical Focus |
|---|---|
| [Coach Access Security](./evidence/coach-access-security/) | Coach profile authorization and account isolation |
| [Team Management Security](./evidence/team-management-security/) | Team ownership and lifecycle authorization |
| [Player Management Security](./evidence/player-management-security/) | Player access restrictions and ownership validation |
| [Team Membership Security](./evidence/team-membership-security/) | Membership authorization and cross-coach isolation |

### 06 — Financial Security and Integrity

| Documentation | Technical Focus |
|---|---|
| [Financial Transaction Security](./evidence/financial-transaction-security/) | Financial transaction access controls |
| [Financial Integrity Validation](./evidence/financial-integrity-validation/) | Financial consistency and integrity testing |
| [Financial Privilege Security](./evidence/financial-privilege-security/) | Financial database privilege restrictions |
| [Fee Access Security](./evidence/fee-access-security/) | Fee ownership policies and authorization controls |
| [Payment Access Security](./evidence/payment-access-security/) | Payment ownership policies and transaction protection |
| [Payment Allocation Security](./evidence/payment-allocation-security/) | Allocation authorization and financial data isolation |
| [Receipt Access Security](./evidence/receipt-access-security/) | Electronic receipt authorization and integrity protection |
| [Financial Dashboard Security](./evidence/financial-dashboard-security/) | Coach-specific financial reporting isolation |
| [Financial Security Audit](./evidence/financial-security-audit/) | Final RLS audit, privilege review and financial reconciliation |

### 07 — Database Security Validation

| Documentation | Technical Focus |
|---|---|
| [Database Security Validation](./evidence/database-security-validation/) | Database-wide role and privilege review, transaction authorization, cross-coach isolation, default privilege hardening and final RLS inventory |

### 08 — Software Requirements and Planning

| Documentation | Technical Focus |
|---|---|
| [Project Documentation](./docs/) | Software requirements, application planning and technical specifications |

[Browse All Technical Evidence](./evidence/)

---

## Security and Functional Testing

Controlled testing has been performed throughout development to evaluate financial business rules, database integrity and access control behavior.

### Financial Integrity Testing

| Test Scenario | Expected Behavior |
|---|---|
| Valid payment allocation | Accept transaction |
| Insufficient payment balance | Reject transaction |
| Negative payment allocation | Reject transaction |
| Fee overpayment | Reject transaction |
| Cross-membership allocation | Reject unrelated payment allocation |
| Partial payment | Accept valid partial allocation |
| Duplicate receipt request | Prevent duplicate receipt creation |
| Nonexistent payment reference | Reject receipt generation |
| Transaction rollback | Remove uncommitted test records |

### Access Control and Identity Testing

| Test Scenario | Expected Behavior |
|---|---|
| Unauthorized database modification | Deny modification |
| Default-deny RLS | Restrict unauthorized record access |
| Duplicate authentication identity | Reject duplicate identity |
| Inactive coach account | Reject authorization |
| Unauthorized identity switching | Preserve original authorized identity |
| Direct authorization context modification | Deny unauthorized modification |
| Duplicate authorization context | Prevent conflicting authorization |
| Authorization cleanup | Remove expired transaction context |

### Ownership-Based Authorization Testing

| Test Scenario | Expected Behavior |
|---|---|
| Authorized coach profile access | Permit access to owned profile |
| Cross-coach profile access | Restrict unauthorized access |
| Team ownership validation | Permit authorized team operations |
| Cross-coach team access | Deny unauthorized access |
| Player ownership validation | Restrict access to authorized players |
| Membership ownership validation | Restrict access to authorized memberships |
| Unauthenticated resource access | Prevent unauthorized data exposure |

### Financial Security Testing

| Test Scenario | Expected Behavior |
|---|---|
| Fee ownership validation | Restrict access to authorized fees |
| Cross-coach fee creation | Deny unauthorized creation |
| Payment ownership validation | Restrict access to authorized payments |
| Direct payment insertion | Deny unauthorized insertion |
| Payment allocation ownership | Enforce coach-specific isolation |
| Direct allocation insertion | Deny unauthorized insertion |
| Electronic receipt ownership | Restrict access to authorized receipts |
| Direct receipt insertion | Deny unauthorized insertion |
| Unauthorized financial modification | Deny modification |
| Unauthorized financial deletion | Deny deletion |
| Financial timestamp manipulation | Prevent unauthorized changes |
| Fee currency override | Prevent unauthorized changes |
| Financial dashboard access | Display authorized financial information only |
| Unauthenticated financial reporting | Prevent unauthorized data exposure |
| Financial function privilege audit | Restrict execution to authorized roles |
| Financial table privilege audit | Enforce least privilege |
| Post-security financial reconciliation | Preserve financial consistency |
| Final financial integrity audit | Preserve financial data integrity |

### Database-Wide Security Validation

| Test Scenario | Observed Result |
|---|---|
| Application role administrative privileges | Restricted |
| Authorization context across transactions | Isolated |
| Context reassignment within a transaction | Denied |
| Direct application context assignment | Denied |
| Protected record access without context | No visible records |
| Cross-coach resource access | Restricted |
| Authorized fee insertion | Accepted; test rolled back |
| Cross-coach or missing-context fee insertion | Denied |
| Future table and sequence application privileges | Unnecessary automatic grants removed |
| Future function PUBLIC execution | Revoked by default |
| Temporary privilege test objects | Removed through rollback |
| Final RLS inventory | 11 enabled tables; 16 policies |

### Database Automation Testing

| Test Scenario | Expected Behavior |
|---|---|
| Record creation | Generate an audit event |
| Record modification | Generate an update audit event |
| Record deletion | Generate a deletion audit event |
| Meaningful record update | Update modification timestamp |
| No-change update | Preserve modification timestamp |
| Manual timestamp manipulation | Prevent unauthorized timestamp changes |

Detailed testing evidence is available within the corresponding technical documentation directories.

---

## Development Roadmap

### Phase 1 — Requirements and Planning

- [x] Identify the application requirements.
- [x] Define the target users.
- [x] Document functional requirements.
- [x] Document non-functional requirements.
- [x] Establish the GitHub repository.
- [x] Develop the Software Requirements Specification.

### Phase 2 — Infrastructure Deployment

- [x] Configure virtualized infrastructure.
- [x] Deploy Ubuntu Server.
- [x] Configure remote administration.
- [x] Implement SSH security controls.
- [x] Configure firewall restrictions.
- [x] Install Docker.
- [x] Configure Docker networking.
- [x] Deploy PostgreSQL.

### Phase 3 — Database Engineering

- [x] Configure database roles and privileges.
- [x] Design relational database architecture.
- [x] Implement financial database tables.
- [x] Develop payment allocation functions.
- [x] Implement database auditing.
- [x] Automate timestamp management.
- [x] Implement electronic receipt generation.
- [x] Prepare initial schema migration.
- [ ] Validate database recreation from migration files.

### Phase 4 — Authentication and Authorization

- [x] Implement authentication identity infrastructure.
- [x] Implement atomic coach registration.
- [x] Evaluate default-deny Row-Level Security.
- [x] Enable Row-Level Security across application tables.
- [x] Implement protected authorization contexts.
- [x] Test unauthorized identity switching.
- [x] Test authorization context cleanup.
- [x] Implement dynamic coach-specific security policies.
- [x] Implement coach profile access controls.
- [x] Implement team ownership security.
- [x] Implement player access security.
- [x] Implement team membership authorization.
- [x] Implement ownership-based fee access policies.
- [x] Implement ownership-based payment access policies.
- [x] Implement payment allocation security.
- [x] Implement electronic receipt access security.
- [x] Validate financial dashboard authorization.
- [x] Test cross-coach data isolation at the database level.
- [x] Audit financial function execution privileges.
- [x] Audit financial table privileges.
- [x] Conduct post-security financial reconciliation.
- [x] Complete the financial database security audit.
- [ ] Validate authorization during database connection reuse.
- [x] Complete application-wide database privilege review in the laboratory.
- [x] Validate transaction-scoped authorization isolation.
- [x] Validate schema privilege isolation and restricted function search paths.
- [x] Harden and test default privileges for future database objects.
- [x] Complete final database RLS policy inventory.
- [ ] Validate end-to-end application authorization.

### Phase 5 — Backend Development

- [ ] Define backend API architecture and database connection roles.
- [ ] Develop the backend API.
- [ ] Implement external authentication verification.
- [ ] Implement secure session management.
- [ ] Develop application endpoints.
- [ ] Implement request validation.
- [ ] Integrate database authorization controls.
- [ ] Implement application-level error handling.
- [ ] Conduct API integration and security testing.

### Phase 6 — iOS Application Development

- [ ] Develop the Spanish-language user interface.
- [ ] Implement coach registration and login.
- [ ] Implement team management.
- [ ] Implement player management.
- [ ] Develop payment tracking interfaces.
- [ ] Implement expense management.
- [ ] Develop financial reporting dashboards.
- [ ] Implement electronic receipt delivery.

### Phase 7 — External Services and Data Protection

- [ ] Integrate external authentication providers.
- [ ] Integrate payment processing services.
- [ ] Implement bank transfer verification.
- [ ] Implement WhatsApp receipt sharing.
- [ ] Implement encrypted backup functionality.
- [ ] Validate backup restoration and disaster recovery.

### Phase 8 — Testing and Deployment

- [ ] Conduct end-to-end application testing.
- [ ] Perform application security reviews.
- [ ] Validate production infrastructure.
- [ ] Implement centralized monitoring.
- [ ] Conduct performance testing.
- [ ] Prepare iOS application distribution.
- [ ] Complete production deployment.

---

## Technical Skills Demonstrated

| Domain | Practical Experience |
|---|---|
| Linux Administration | Ubuntu Server deployment, maintenance and CLI administration |
| Virtualization | Virtual machine configuration and infrastructure deployment |
| Networking | TCP/IP, SSH, firewall rules, DNS and network segmentation |
| Containerization | Docker installation, container lifecycle and networking |
| Database Administration | PostgreSQL deployment, roles, ownership and privilege management |
| Database Development | SQL, PL/pgSQL, relational modeling, functions and triggers |
| Cybersecurity | Access control, least privilege, auditing and security validation |
| Identity Management | Authentication identities, authorization contexts and account lifecycle |
| Financial Systems | Payment allocation, transaction integrity and reconciliation |
| Troubleshooting | Configuration verification, controlled testing and error recovery |
| Version Control | Git, GitHub and database migration management |
| Technical Documentation | Markdown, architecture diagrams and implementation evidence |
| Software Engineering | Requirements analysis, system design and SDLC documentation |

---

## Lessons Learned

This project has provided practical experience connecting multiple areas of information technology within a single application development environment.

Key lessons include:

- Secure infrastructure requires deliberate configuration and continuous verification.
- Network segmentation helps limit unnecessary communication between services.
- Database permissions must be evaluated independently from application authentication.
- Financial operations require validation of both valid and invalid transaction scenarios.
- Database constraints and transactions are essential for maintaining data consistency.
- Authentication and authorization serve different security responsibilities.
- Automated auditing improves visibility into database modifications.
- Security controls require testing to establish whether they behave as intended.
- Version-controlled documentation improves reproducibility and troubleshooting.
- Application security should be incorporated throughout the development lifecycle.

---

## Project Limitations

Mi Equipo is an active development project operating within a controlled laboratory environment.

The current implementation focuses on infrastructure deployment, database engineering, financial processing logic and database security.

The following capabilities have not yet been deployed into production:

- Public-facing backend services.
- A completed iOS application.
- Live external payment processing.
- Production authentication provider integration.
- Production backup and recovery infrastructure.
- Complete end-to-end authorization enforcement.

Testing and development are conducted using simulated financial scenarios and controlled test records.

---

## Author

**William Salvador**

Cybersecurity Student | U.S. Army Veteran | CompTIA A+ | CompTIA Network+

Currently pursuing a bachelor's degree in Cybersecurity at University of Maryland Global Campus (UMGC).

My professional interests include cybersecurity, infrastructure security, Linux system administration, networking, cloud computing and secure application development.

[GitHub Profile](https://github.com/willjosue89)

---

*Mi Equipo is an independently developed project documenting the practical application of information technology, cybersecurity and software engineering throughout the Software Development Life Cycle.*
