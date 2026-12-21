# PostgreSQL Authorization Security and Protected Coach Context

## Overview

This phase focuses on establishing the authorization infrastructure required to enforce coach-specific access restrictions within the Mi Equipo application.

Following the implementation of authentication identity management, the next objective was to establish a protected mechanism for identifying the current coach and enforcing database-level authorization controls.

The implementation includes Row-Level Security enablement, protected authorization context management, coach identification functions, execution privilege verification, and automatic authorization context cleanup.

## Objectives

- Enable Row-Level Security across application tables.
- Establish a protected authorization context.
- Identify the currently authorized coach.
- Restrict direct manipulation of authorization information.
- Control access to authorization management functions.
- Implement automatic authorization context cleanup.
- Establish a foundation for dynamic access control policies.
- Support secure multi-tenant database architecture.

## Technologies Used

- Ubuntu Server
- PostgreSQL
- SQL
- PL/pgSQL
- PostgreSQL Interactive Terminal (psql)
- Row-Level Security (RLS)
- Role-Based Access Control (RBAC)
- Identity and Access Management (IAM)
- Database Functions
- Database Triggers

---

## 1. Application-Wide Row-Level Security

Row-Level Security was enabled across application tables to establish a consistent database-level authorization framework.

Enabling RLS provides the foundation for defining policies that determine which records individual application users are permitted to access or modify.

For database roles subject to RLS, tables without applicable authorization policies enforce default-deny behavior.

### Security Objectives

- Restrict unrestricted access to application records.
- Establish consistent database-level access controls.
- Protect sensitive personal and financial information.
- Support individual coach data isolation.
- Prepare application tables for dynamic authorization policies.

### Row-Level Security Enablement

![Row-Level Security All Tables Enabled](./214-postgresql-row-level-security-all-tables-enabled.png)

---

## 2. Protected Coach Authorization Context

A protected authorization context was established to support the identification of the coach associated with an application request.

The authorization context provides a mechanism for associating authenticated application activity with an internal coach identity.

Protecting this information is important because unauthorized modification of an active coach identity could result in access to another coach's resources.

### Security Objectives

- Protect authorization-related information.
- Prevent unauthorized identity substitution.
- Restrict direct manipulation of coach context.
- Establish a trusted source of authorization information.
- Support database-enforced access decisions.

### Protected Authorization Context

![Protected Coach Authorization Context](./215-postgresql-protected-coach-authorization-context.png)

---

## 3. Current Coach Identification Function

A dedicated PostgreSQL function was developed to retrieve the current coach identity from the authorization context.

Centralizing coach identification provides a consistent mechanism for future Row-Level Security policies to determine which application records are associated with the authorized coach.

The identification function is intended to support authorization decisions involving:

- Coach profiles.
- Team information.
- Player records.
- Team memberships.
- Financial obligations.
- Payment records.
- Payment allocations.
- Electronic receipts.

### Current Coach Identification

![Current Coach Identification Function](./216-postgresql-current-coach-identification-function.png)

---

## 4. Protected Coach Context Management

A dedicated function was developed to manage the protected coach authorization context.

Centralizing authorization context management within a controlled database function provides a mechanism for limiting how authorization information is established.

This architecture supports the separation of trusted backend operations from restricted application database operations.

### Security Benefits

- Centralized authorization context management.
- Controlled identity assignment.
- Reduced exposure of authorization infrastructure.
- Separation of administrative and application responsibilities.
- Consistent authorization context handling.

### Protected Coach Context Function

![Protected Coach Context Function](./217-postgresql-protected-coach-context-function.png)

---

## 5. Authorization Function Privilege Verification

Database execution privileges were reviewed to evaluate which roles could interact with the coach authorization functions.

Restricting access to authorization management functions is particularly important because these functions influence the identity used to evaluate database access decisions.

The privilege verification process focused on maintaining the principle of least privilege and separating identity resolution from authorization context management.

### Execution Privilege Verification

![Coach Context Function Privileges](./218_coach_context_function_privileges_verified.png)

---

## 6. Automatic Authorization Context Cleanup

An automated database trigger was implemented to support authorization context cleanup.

Automatic cleanup is an important consideration when managing authorization information because outdated context records may introduce inconsistent authorization behavior or unintended identity associations.

The cleanup mechanism provides a foundation for maintaining the integrity of authorization-related information.

### Security Objectives

- Reduce outdated authorization context records.
- Maintain authorization data consistency.
- Reduce the risk of unintended identity reuse.
- Automate authorization infrastructure maintenance.
- Support reliable authorization lifecycle management.

### Automatic Coach Context Cleanup Trigger

![Automatic Coach Context Cleanup Trigger](./219_automatic_coach_context_cleanup_trigger.png)

---

## Authorization Infrastructure Validation Matrix

| Security Component | Intended Security Behavior | Evidence |
|---|---|---|
| Application-wide RLS | Establish database-level row restrictions | 214 |
| Protected authorization context | Protect current coach identity information | 215 |
| Current coach identification | Retrieve the active authorization identity | 216 |
| Protected context function | Control authorization context assignment | 217 |
| Function privileges | Restrict unauthorized function execution | 218 |
| Automatic context cleanup | Manage authorization context lifecycle | 219 |

---

## Authentication and Authorization Architecture

Authentication and authorization perform different responsibilities within the application security architecture.

Authentication establishes the identity of the user, while authorization determines which resources that identity is permitted to access.

| Security Component | Responsibility |
|---|---|
| Authentication Provider | Verify user identity |
| Application Backend | Validate authentication credentials and tokens |
| Authentication Identity Records | Associate verified identities with coach accounts |
| Coach Identification Function | Resolve the current coach identity |
| Protected Authorization Context | Maintain trusted authorization information |
| Row-Level Security Policies | Enforce record-level access restrictions |
| Database Roles | Control database object and function privileges |
| Audit Infrastructure | Record monitored database modifications |

The protected authorization context provides a connection between authenticated application identities and database-level authorization decisions.

---

## Intended Authorization Workflow

The following workflow represents the intended authorization architecture for application integration.

1. A coach authenticates through a supported identity provider.
2. The application backend verifies the authentication token.
3. The verified identity is associated with an internal coach account.
4. The backend establishes a protected authorization context.
5. PostgreSQL retrieves the current coach identity.
6. Row-Level Security policies evaluate record ownership and relationships.
7. Authorized database operations are permitted.
8. Unauthorized database operations are restricted.
9. Authorization context information is cleared according to its lifecycle.

Complete enforcement of this workflow requires the remaining dynamic authorization policies and application backend integration.

---

## Cybersecurity Relevance

### Identity and Access Management

The authorization infrastructure connects authenticated user identities with database access decisions.

### Principle of Least Privilege

Restricting access to authorization management functions helps limit database operations to the permissions required by each role.

### Defense in Depth

Database-level authorization provides an additional security layer alongside application authentication and backend access controls.

### Horizontal Privilege Escalation Prevention

Coach-specific authorization policies are intended to prevent authenticated users from accessing resources belonging to other users with equivalent privileges.

### Vertical Privilege Escalation Prevention

Separating restricted application operations from trusted authorization management functions helps reduce opportunities for unauthorized elevation of privileges.

### Multi-Tenant Data Isolation

Protected authorization contexts and Row-Level Security provide a foundation for separating information belonging to different coaches within shared database infrastructure.

### Authorization Context Integrity

Protecting the current coach identity helps reduce the risk of unauthorized identity substitution and manipulation of authorization decisions.

### Secure Application Architecture

Separating authentication, identity resolution, authorization context management, and resource access supports a modular security architecture.

---

## Security Considerations

The following security principles were addressed during this implementation phase.

- Application-wide Row-Level Security enablement.
- Protected authorization context management.
- Controlled coach identity resolution.
- Restricted database function execution.
- Separation of privileges.
- Automated authorization context cleanup.
- Default-deny access control.
- Defense in depth.
- Multi-tenant security architecture.

Additional security controls and validation activities planned for subsequent development phases include:

- Dynamic coach-specific Row-Level Security policies.
- Cross-coach data isolation testing.
- Unauthorized record modification testing.
- Authorization context manipulation testing.
- Missing authorization context testing.
- Deactivated account authorization testing.
- Authorization context expiration and cleanup validation.
- Database connection reuse and session isolation testing.
- Backend authentication and authorization integration.
- Financial record ownership enforcement.

---

## Technical Skills Demonstrated

- PostgreSQL administration
- SQL development
- PL/pgSQL programming
- Database security architecture
- Identity and Access Management (IAM)
- Authentication and authorization separation
- Row-Level Security implementation
- Role-Based Access Control
- Database function development
- Database trigger development
- Access control verification
- Authorization context management
- Privilege management
- Multi-tenant database architecture
- Defense-in-depth implementation
- Least privilege enforcement
- Security automation
- Technical documentation

---

## Outcome

This phase established the foundational authorization infrastructure required for coach-specific database access control within Mi Equipo.

The implementation addressed application-wide Row-Level Security enablement, protected authorization contexts, current coach identification, controlled function execution, and automated context cleanup.

The resulting infrastructure provides a foundation for implementing dynamic Row-Level Security policies that evaluate record ownership and relationships according to the currently authorized coach.

Complete coach-specific data isolation and application-wide authorization enforcement remain subsequent implementation and validation objectives.
