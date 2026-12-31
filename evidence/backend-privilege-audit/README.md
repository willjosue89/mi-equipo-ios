# Backend Privilege Audit

## Overview

This section documents the final database privilege assessment conducted during the initial backend security implementation for Mi Equipo.

Following the deployment of the FastAPI backend, database authentication configuration, transaction-scoped authorization and identity security validation, I performed a comprehensive PostgreSQL privilege audit to evaluate the effective permissions available to the trusted backend role.

The assessment covered application tables, individual columns, administrative table operations, database schemas, sequences and stored functions.

The objective was to verify that the trusted backend role possessed only the permissions required to perform its designated identity and authorization responsibilities.

## Objectives

- Audit effective backend database privileges.
- Verify restrictions across all application tables.
- Identify unauthorized column-level permissions.
- Validate restrictions on administrative table operations.
- Prevent unauthorized database schema modifications.
- Restrict direct access to database sequences.
- Inventory database function execution permissions.
- Confirm separation between backend and application responsibilities.
- Validate adherence to the principle of least privilege.
- Establish a security baseline for future backend development.

## Technologies and Security Concepts

| Technology or Concept | Purpose |
|---|---|
| Ubuntu Server | Backend infrastructure hosting |
| Docker | Containerized backend and database services |
| PostgreSQL 18 | Database security and privilege management |
| SQL | Database security auditing |
| Role-Based Access Control (RBAC) | Operational permission management |
| PostgreSQL System Catalogs | Database object and privilege inspection |
| Information Schema | Database metadata analysis |
| Table-Level Privileges | Data operation restrictions |
| Column-Level Privileges | Individual attribute access restrictions |
| Schema-Level Privileges | Database namespace protection |
| Sequence Privileges | Identifier generation protection |
| Function Execution Privileges | Controlled backend operations |
| Principle of Least Privilege | Restriction of unnecessary capabilities |
| Separation of Duties | Independent operational responsibilities |

## Backend Security Architecture

The database security architecture separates connection authentication, trusted authorization operations, application data access and database administration.

| Database Role | Responsibility |
|---|---|
| mi_equipo_backend_login | Establish authenticated backend connections |
| mi_equipo_backend | Perform trusted identity and authorization operations |
| mi_equipo_app | Execute authorized application operations under RLS |
| mi_equipo_owner | Maintain database object ownership |
| postgres | Perform administrative database operations |

The primary subject of this privilege assessment was the trusted `mi_equipo_backend` role.

The role requires access to designated authorization functions while direct application data manipulation remains restricted.

## 1. Backend Table-Level Privilege Restrictions

I performed a database privilege audit across the eleven application tables to evaluate the trusted backend role's effective data access permissions.

The assessment evaluated the four primary data manipulation operations.

- SELECT
- INSERT
- UPDATE
- DELETE

| Database Operation | Effective Permission |
|---|---|
| SELECT | Denied |
| INSERT | Denied |
| UPDATE | Denied |
| DELETE | Denied |

The audit confirmed that the trusted backend role lacked direct CRUD privileges across the eleven application tables.

This configuration restricts the backend role's direct ability to retrieve, create, modify or remove application records through ordinary table operations.

Application data access requires the appropriate operational role and remains subject to the corresponding database authorization controls.

![Backend Table Privilege Restrictions](./397-backend-table-privilege-restrictions.png)

## 2. Backend Column-Level Privilege Restrictions

Following the table-level assessment, I conducted a column-level privilege audit to identify permissions that could independently allow access to individual database attributes.

PostgreSQL supports granular permissions that can be assigned directly to individual columns.

Evaluating these permissions separately was necessary to establish a more complete understanding of the backend role's effective access.

The assessment evaluated the following privilege categories.

| Column Privilege | Effective Permission |
|---|---|
| Column SELECT | Denied |
| Column INSERT | Denied |
| Column UPDATE | Denied |
| Column REFERENCES | Denied |

The audit confirmed that the trusted backend role possessed no direct column-level access among the evaluated application attributes.

This validation reduced the possibility of overlooking granular permissions that could provide unintended access despite restricted table-level privileges.

![Backend Column Privilege Restrictions](./398-backend-column-privilege-restrictions.png)

## 3. Additional Table Privilege Restrictions

I extended the privilege assessment beyond standard data manipulation operations to evaluate additional PostgreSQL capabilities associated with application tables.

The assessment covered privileges capable of affecting database records, relationships and automated database behavior.

| Database Privilege | Security Consideration | Result |
|---|---|---|
| TRUNCATE | Removal of all records from a table | Denied |
| REFERENCES | Creation of foreign key relationships | Denied |
| TRIGGER | Creation of database triggers | Denied |

The trusted backend role lacked the evaluated additional table privileges.

### TRUNCATE Protection

Restricting the TRUNCATE privilege prevents the backend role from directly removing all records from protected tables through truncation.

### REFERENCES Protection

Restricting the REFERENCES privilege limits the role's ability to establish new foreign key relationships involving protected database objects.

### TRIGGER Protection

Restricting the TRIGGER privilege prevents the role from directly introducing new automated trigger behavior on application tables.

These restrictions extend the security assessment beyond ordinary application data operations.

![Backend Additional Table Privilege Restrictions](./399-backend-additional-table-privilege-restrictions.png)

## 4. Backend Schema-Level Privilege Restrictions

I evaluated the trusted backend role's privileges within the application database schema.

The assessment focused on distinguishing access to authorized schema objects from permission to create additional database objects.

| Schema Privilege | Configuration |
|---|---|
| USAGE | Allowed |
| CREATE | Denied |

The backend role retained the schema usage permission required to reference authorized application functions.

Schema creation privileges remained restricted.

This configuration allows the backend to access designated database interfaces while preventing it from directly creating additional objects within the application schema.

Restricting object creation supports database object integrity and reduces unnecessary opportunities for unauthorized schema modification.

![Backend Schema Privilege Restrictions](./400-backend-schema-privilege-restrictions.png)

## 5. Backend Sequence Privilege Restrictions

I conducted an additional privilege audit targeting the database sequences associated with application record identifiers.

The assessment evaluated ten database sequences and their effective access permissions.

| Sequence Privilege | Effective Permission |
|---|---|
| USAGE | Denied |
| SELECT | Denied |
| UPDATE | Denied |

The trusted backend role possessed no direct privileges across the ten evaluated sequences.

| Validation Metric | Result |
|---|---:|
| Sequences Audited | 10 |
| Sequences With Direct Backend Access | 0 |
| Sequences With Unauthorized Privileges Identified | 0 |

Restricting sequence privileges limits direct interaction with database-managed identifier generation mechanisms.

These controls complement the previously established table and column privilege restrictions.

![Backend Sequence Privilege Restrictions](./401-backend-sequence-privilege-restrictions.png)

## 6. Final Backend Function Privilege Inventory

I completed the privilege assessment by performing an inventory of database function execution permissions.

The audit evaluated nine application database functions to determine which operations were available to the trusted backend role.

The final configuration authorized execution of two designated functions.

| Authorized Function | Operational Responsibility |
|---|---|
| login_coach | Resolve registered coach identities |
| set_coach_context | Establish transaction-scoped coach authorization |

The remaining seven audited functions were unavailable for direct execution through the trusted backend role.

| Function Privilege Metric | Result |
|---|---:|
| Total Functions Audited | 9 |
| Authorized Functions | 2 |
| Restricted Functions | 7 |
| Percentage of Functions Restricted | 77.78% |

The percentage represents the proportion of audited functions unavailable for direct execution by the trusted backend role.

The authorized function inventory aligns with the designated backend responsibilities of identity resolution and authorization context establishment.

Ordinary application operations remain separated from these trusted authorization responsibilities.

![Final Backend Function Privilege Inventory](./402-final-backend-function-privilege-inventory.png)

## Consolidated Backend Privilege Matrix

The following matrix summarizes the effective privileges evaluated during the final backend security assessment.

| Resource | Privilege | Backend Access |
|---|---|---|
| Application Tables | SELECT | Denied |
| Application Tables | INSERT | Denied |
| Application Tables | UPDATE | Denied |
| Application Tables | DELETE | Denied |
| Application Tables | TRUNCATE | Denied |
| Application Tables | REFERENCES | Denied |
| Application Tables | TRIGGER | Denied |
| Application Columns | SELECT | Denied |
| Application Columns | INSERT | Denied |
| Application Columns | UPDATE | Denied |
| Application Columns | REFERENCES | Denied |
| Application Schema | USAGE | Allowed |
| Application Schema | CREATE | Denied |
| Database Sequences | USAGE | Denied |
| Database Sequences | SELECT | Denied |
| Database Sequences | UPDATE | Denied |
| login_coach | EXECUTE | Allowed |
| set_coach_context | EXECUTE | Allowed |
| Remaining Audited Functions | EXECUTE | Denied |

The trusted backend role retains the schema access and function execution capabilities required for its designated authorization workflow.

## Security Audit Summary

| Security Assessment | Result | Status |
|---|---|---|
| Application table inventory | 11 tables evaluated | ✅ Verified |
| Direct table retrieval | Restricted | ✅ Passed |
| Direct record creation | Restricted | ✅ Passed |
| Direct record modification | Restricted | ✅ Passed |
| Direct record deletion | Restricted | ✅ Passed |
| Column-level permissions | Restricted | ✅ Passed |
| Table truncation | Restricted | ✅ Passed |
| Foreign key reference privileges | Restricted | ✅ Passed |
| Trigger creation privileges | Restricted | ✅ Passed |
| Application schema usage | Authorized | ✅ Passed |
| Application schema object creation | Restricted | ✅ Passed |
| Sequence inventory | 10 sequences evaluated | ✅ Verified |
| Direct sequence access | Restricted | ✅ Passed |
| Database function inventory | 9 functions evaluated | ✅ Verified |
| Authorized function execution | 2 designated functions | ✅ Passed |
| Restricted function execution | 7 functions restricted | ✅ Passed |

## Security Considerations

### Principle of Least Privilege

The trusted backend role receives the permissions necessary to resolve coach identities and establish authorization contexts.

Direct application data manipulation, schema modification and sequence access remain restricted.

This configuration reduces unnecessary privileges associated with trusted backend operations.

### Separation of Duties

The database architecture separates authentication, authorization, application processing and database administration responsibilities.

Each operational role is assigned permissions aligned with its designated responsibilities.

The separation supports more predictable authorization behavior and simplifies future privilege assessments.

### Restricted Database Interfaces

The backend interacts with designated identity and authorization functions through controlled execution privileges.

These interfaces provide specific operational capabilities while restricting direct access to internal database records.

The security of these functions remains dependent on their implementation, ownership, input validation and execution configuration.

### Database Object Protection

The privilege assessment included database objects beyond ordinary application tables.

Evaluating schemas, columns, sequences and database functions provided broader coverage of potential access paths.

This approach helps identify permissions that may be overlooked during a standard CRUD privilege assessment.

### Privilege Escalation Prevention

Restricting application schema object creation, trigger creation and administrative permissions reduces the capabilities available through the trusted backend role.

These restrictions complement the previously validated protections against unauthorized database ownership and superuser role assumption.

### Trusted Backend Security Boundary

The trusted backend can execute functions responsible for identity resolution and authorization context establishment.

These capabilities remain security-sensitive even when direct table access is restricted.

The application backend must independently verify external user identities before establishing database authorization contexts.

Secure credential management, identity token validation and controlled application logic remain essential components of the overall security architecture.

### Defense in Depth

The completed backend database security architecture combines multiple complementary controls.

- Dedicated database login authentication.
- SCRAM-SHA-256 password authentication.
- Restricted role membership.
- Disabled automatic privilege inheritance.
- Transaction-scoped role switching.
- Row-Level Security.
- Protected identity records.
- Restricted table and column privileges.
- Restricted schema creation.
- Restricted sequence access.
- Controlled database function execution.
- Authorization context cleanup.

## Technical Skills Demonstrated

- PostgreSQL database administration.
- Database security auditing.
- Effective privilege analysis.
- Role-Based Access Control.
- Table-level privilege assessment.
- Column-level privilege assessment.
- Schema security validation.
- Database sequence security.
- Stored function execution auditing.
- PostgreSQL system catalog inspection.
- Privilege escalation prevention.
- Least privilege enforcement.
- Separation of duties.
- Backend security architecture.
- Defense-in-depth implementation.
- Security baseline establishment.
- Technical documentation and evidence collection.

## Lessons Learned

During this assessment, I developed a more comprehensive understanding of PostgreSQL privilege management and backend database security.

I learned that evaluating standard table-level permissions alone provides an incomplete assessment of database access. Individual columns, sequences, schemas and stored functions can independently provide operational capabilities that require separate validation.

The privilege inventory demonstrated how a backend role can perform trusted authorization operations through designated database functions while maintaining restrictions on direct application data access.

I also learned the importance of evaluating effective permissions after role membership and privilege configuration changes.

Documenting the final privilege configuration provides a reference point for future security assessments, database migrations and application development.

Future privilege changes can be compared against this baseline to identify unintended permission expansion.

## Outcome

Successfully completed the initial backend database privilege assessment for Mi Equipo.

The assessment evaluated eleven application tables, individual column permissions, additional table privileges, application schema permissions, ten database sequences and nine application functions.

The trusted backend role retained permission to use the application schema and execute two designated authorization functions.

Direct application table access, column-level data manipulation, schema object creation, sequence access and the remaining seven audited database functions were restricted.

The completed assessment establishes a documented least privilege baseline for subsequent backend development.

Future implementation phases include secure credential management, database connection pooling, reusable transaction management, Google identity token verification and protected API endpoints.

---

[Return to Evidence Directory](../) | [Return to Project Overview](../../)
