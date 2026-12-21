# PostgreSQL Security and Access Control

## Overview

This section documents the implementation and validation of PostgreSQL security controls for the Mi Equipo financial management application.

Following the successful deployment of PostgreSQL 18, I established a database security baseline focused on authentication, authorization, role separation, object ownership and the principle of least privilege.

The objective was to reduce unnecessary database privileges and establish a controlled environment before creating application tables and introducing financial records.

## Objectives

- Inspect existing database authentication policies.
- Test authorized and unauthorized database connections.
- Validate SCRAM password authentication.
- Implement role-based access control (RBAC).
- Establish application schema ownership.
- Audit database and schema privileges.
- Identify privileges inherited through PUBLIC.
- Configure default privileges for future database objects.
- Separate administrative responsibilities from application access.

## Technologies and Security Concepts

| Technology or Concept | Purpose |
|---|---|
| PostgreSQL 18 | Relational database management |
| Docker | Containerized database environment |
| Ubuntu Server | Database hosting infrastructure |
| SCRAM-SHA-256 | Password authentication |
| Role-Based Access Control | Permission management |
| Principle of Least Privilege | Restriction of unnecessary access |
| Database Schemas | Logical object organization |
| Access Control Lists | Database permission management |
| Default Privileges | Permission configuration for future objects |

---

## 1. Authentication Policy Inspection

I inspected the PostgreSQL authentication configuration to identify the existing authentication methods and access requirements.

This assessment established a baseline for understanding how PostgreSQL handles connection requests and enforces authentication requirements.

### Areas Reviewed

- Authentication methods.
- Local and network connection rules.
- Password authentication requirements.
- Database access restrictions.
- Existing authentication policies.

![PostgreSQL Authentication Policy Inspection](./93-postgresql-authentication-policy-inspection.png)

---

## 2. Passwordless Network Access Rejection

I performed a negative authentication test by attempting to establish a network connection without supplying the required password.

The purpose of this test was to evaluate whether PostgreSQL enforced authentication requirements for the tested network connection.

### Security Validation

| Property | Result |
|---|---|
| Test Type | Negative authentication testing |
| Authentication Credentials | Not supplied |
| Expected Behavior | Connection rejected |
| Test Result | Access denied |

Testing unsuccessful authentication attempts helped verify that the configured security controls were being enforced.

![PostgreSQL Passwordless Network Access Rejection](./94-postgresql-passwordless-network-access-rejection.png)

---

## 3. SCRAM Authentication Verification

Following the unsuccessful passwordless connection attempt, I tested database connectivity using valid authentication credentials.

The authentication configuration used SCRAM-SHA-256, a challenge-response password authentication mechanism.

This positive authentication test complemented the previous negative test by verifying that authorized database connectivity remained functional.

### Authentication Test Comparison

| Test | Result |
|---|---|
| Network connection without password | Rejected |
| Network connection with valid credentials | Successful |

![PostgreSQL SCRAM Authentication Success](./95-postgresql-scram-authentication-success.png)

---

## 4. Least-Privilege Role Creation

I created dedicated PostgreSQL roles to separate database ownership, application access and backend responsibilities.

This approach supports role-based access control and reduces dependence on administrative database accounts.

### Database Role Architecture

| Role | Intended Responsibility |
|---|---|
| mi_equipo_owner | Ownership of application database objects |
| mi_equipo_app | Restricted application-level access |
| mi_equipo_backend | Backend service permissions |

### Security Objectives

- Separate administrative and operational responsibilities.
- Restrict unnecessary administrative privileges.
- Prevent routine application operations from requiring superuser access.
- Establish a foundation for controlled permission assignment.
- Support future backend integration.

![PostgreSQL Least Privilege Role Creation](./96-postgresql-least-privilege-role-creation.png)

---

## 5. Application Schema and Ownership

I created a dedicated application schema to organize database objects associated with Mi Equipo.

The application schema provides a logical separation between application-specific objects and other database namespaces.

Ownership was assigned to a dedicated database owner role to establish controlled management of application objects.

### Schema Configuration

| Property | Configuration |
|---|---|
| Database | mi_equipo |
| Application Schema | app |
| Schema Owner | mi_equipo_owner |
| Application Role | mi_equipo_app |
| Backend Role | mi_equipo_backend |

![PostgreSQL Application Schema and Ownership](./97-postgresql-application-schema-and-ownership.png)

---

## 6. Database Privilege Baseline

I inspected existing database privileges to determine which operations were available to the application roles.

Establishing a privilege baseline allowed me to identify unnecessary permissions before implementing additional restrictions.

### Privileges Reviewed

| Privilege | Purpose |
|---|---|
| CONNECT | Establish a database connection |
| CREATE | Create schemas and certain database objects |
| TEMPORARY | Create temporary tables |

This review supported the implementation of least-privilege access controls.

![PostgreSQL Database Privilege Baseline](./98-postgresql-database-privilege-baseline.png)

---

## 7. PUBLIC Privilege Source Audit

I investigated database privileges associated with the PostgreSQL PUBLIC role.

PUBLIC represents all database roles, including roles created in the future. Certain permissions may therefore remain available even when they have not been granted directly to an individual role.

This investigation helped identify the source of effective database permissions and informed subsequent access-control decisions.

### Security Considerations

- Identify permissions available through PUBLIC.
- Review privileges available to application roles.
- Distinguish direct grants from privileges available through PUBLIC.
- Identify unnecessary database capabilities.
- Reduce unintended privilege exposure.

![PostgreSQL Public Privilege Source Audit](./99-postgresql-public-privilege-source-audit.png)

---

## 8. Database Least-Privilege Verification

Following the database privilege review, I verified the effective permissions associated with the application roles.

The objective was to confirm that database access aligned with the intended responsibilities of each role.

This validation helped establish a restricted privilege baseline before application development continued.

![PostgreSQL Database Least Privilege Verification](./100-postgresql-database-least-privilege-verification.png)

---

## 9. Schema Permissions Verification

I inspected schema-level permissions to determine whether the application role could access existing database namespaces or create new objects within them.

The distinction between USAGE and CREATE permissions was particularly important when establishing restricted application access.

### Schema Permission Types

| Permission | Description |
|---|---|
| USAGE | Allows access to objects within a schema, subject to individual object permissions |
| CREATE | Allows the creation of new objects within a schema |

The application role was configured to use the existing schemas without receiving unnecessary object creation privileges.

![PostgreSQL Schema Permissions Verification](./101-postgresql-schema-permissions-verification.png)

---

## 10. Table Ownership Audit

Before creating the application tables, I performed an ownership audit of the public and application schemas.

The audit established whether existing tables were present and identified potential ownership inconsistencies before continuing database development.

### Application Role Permission Results

| Schema | USAGE | CREATE |
|---|---|---|
| public | Allowed | Denied |
| app | Allowed | Denied |

### Ownership Audit Results

| Property | Result |
|---|---|
| Schemas Inspected | public and app |
| Existing Tables | 0 |
| Application Object Creation Privileges | Restricted |

The audit confirmed that no tables existed within the inspected schemas at this stage of development.

![PostgreSQL Table Ownership Audit](./102-postgresql-table-ownership-audit.png)

---

## 11. Schema Ownership Verification

I verified the ownership of the application schema before creating database tables and other application objects.

Proper ownership establishes which role is responsible for managing database structures and assigning object-level permissions.

This verification supported the separation of administrative responsibilities from routine application operations.

![PostgreSQL Schema Ownership Verification](./103-postgresql-schema-ownership-verification.png)

---

## 12. Default Privileges Audit

I inspected PostgreSQL default privileges to understand how permissions would be assigned to newly created database objects.

Default privilege configuration is particularly important during application development because new tables, sequences and functions are introduced as the database evolves.

### Areas of Review

- Existing default privilege assignments.
- Object creator responsibilities.
- Application access requirements.
- Permissions available through PUBLIC.
- Future database object permissions.

![PostgreSQL Default Privileges Audit](./104-postgresql-default-privileges-audit.png)

---

## 13. Default Privileges Configuration

I configured default privileges to establish a consistent access-control baseline for future database objects created by the designated owner role.

This configuration helped reduce the risk of inconsistent permission assignments during subsequent database development.

### Security Objectives

- Establish predictable permission assignments.
- Restrict unnecessary access to future database objects.
- Reduce repetitive manual permission configuration.
- Maintain separation between ownership and application access.
- Support consistent least-privilege implementation.

![PostgreSQL Default Privileges Configuration](./105-postgresql-default-privileges-configuration.png)

---

## 14. Default Privileges Verification

After configuring default privileges, I reviewed the resulting permission assignments.

This verification established a reference point for evaluating the privileges of database objects created during subsequent development phases.

Additional object-level permission testing was performed as individual application tables and functions were introduced.

![PostgreSQL Default Privileges Verification](./106-postgresql-default-privileges-verification.png)

---

## 15. Database Owner Role Switching

Before creating application tables, I switched the active PostgreSQL role to the designated database owner.

This allowed subsequent database objects to be created under the intended ownership structure and associated default privilege configuration.

### Role Responsibilities

| Role | Responsibility |
|---|---|
| postgres | Database administration |
| mi_equipo_owner | Application object ownership |
| mi_equipo_app | Restricted application operations |
| mi_equipo_backend | Backend service operations |

Using a dedicated ownership role supported consistent database object management throughout the development process.

![PostgreSQL Database Owner Role Switch](./107-postgresql-database-owner-role-switch.png)

---

## Security Controls Implemented

| Security Control | Implementation |
|---|---|
| Password Authentication | SCRAM-SHA-256 |
| Negative Authentication Testing | Passwordless network connection rejection |
| Positive Authentication Testing | Successful authenticated connection |
| Role-Based Access Control | Dedicated database roles |
| Principle of Least Privilege | Restricted database and schema permissions |
| Separation of Duties | Dedicated ownership and application roles |
| Schema Management | Dedicated application schema |
| Privilege Auditing | Database and schema permission inspection |
| PUBLIC Privilege Review | Identification of shared permissions |
| Object Ownership | Dedicated database owner role |
| Default Permissions | Default privilege configuration |

---

## Skills Demonstrated

| Category | Skills |
|---|---|
| Database Administration | PostgreSQL role management and schema administration |
| Cybersecurity | Least privilege, authentication and authorization |
| Identity and Access Management | Role separation and permission assignment |
| Security Auditing | Effective privilege analysis and ownership verification |
| Access Control | Database, schema and object-level permissions |
| Security Testing | Positive and negative authentication testing |
| Troubleshooting | Identification of unexpected privilege sources |
| Technical Documentation | Security configuration and validation evidence |

---

## Lessons Learned

This implementation strengthened my understanding of PostgreSQL authentication, authorization and database access management.

One important lesson was that reviewing directly assigned privileges alone does not provide a complete understanding of effective database permissions. Permissions available through PUBLIC must also be considered when evaluating database access.

I also learned how schema permissions, object ownership and default privileges influence the security of newly created database objects.

Performing both successful and unsuccessful authentication tests reinforced the importance of validating security controls through practical testing.

Establishing a dedicated database owner before creating application tables provided a consistent foundation for managing object ownership and future privilege assignments.

---

## Implementation Status

**Completed — Initial PostgreSQL authentication, role management and database privilege baseline established.**

Additional security measures, including row-level security policies, application authorization and cross-coach data isolation, are addressed during subsequent development phases.

## Next Phase

Relational database architecture, table creation, primary and foreign key relationships, data integrity constraints and financial database structures.

---

[Previous Section — PostgreSQL Deployment](../postgresql-deployment/README.md)

[Return to Main Project README](../../README.md)
