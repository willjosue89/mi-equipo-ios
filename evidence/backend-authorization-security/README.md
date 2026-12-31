# Backend Authorization Security

## Overview

This section documents the implementation and validation of transaction-scoped database authorization within the Mi Equipo backend infrastructure.

Following the establishment of authenticated communication between the FastAPI backend environment and PostgreSQL, I evaluated how database roles, application permissions and coach authorization contexts interact during database transactions.

The validation focused on controlled role switching, privilege escalation prevention, unauthorized data access restrictions, cross-coach isolation and authorization context cleanup.

The objective was to establish a secure database authorization workflow capable of supporting multiple independent coach accounts while maintaining strict access boundaries.

## Objectives

- Implement transaction-scoped database role switching.
- Validate authorized operational role transitions.
- Prevent unauthorized database ownership assumption.
- Prevent PostgreSQL superuser privilege escalation.
- Verify database role restoration following transaction rollback.
- Restrict application data access without a valid coach context.
- Validate authorized coach-specific data retrieval.
- Enforce cross-coach data isolation.
- Prevent authorization context persistence across transactions.
- Establish a foundation for secure backend connection pooling.

## Technologies and Security Concepts

| Technology or Concept | Purpose |
|---|---|
| Ubuntu Server | Backend infrastructure hosting |
| Docker | Containerized application deployment |
| Python | Backend database connectivity testing |
| FastAPI | Backend application framework |
| PostgreSQL 18 | Database management and authorization |
| Role-Based Access Control (RBAC) | Operational permission management |
| Row-Level Security (RLS) | Record-level data isolation |
| Transaction-Scoped Authorization | Temporary authorization context management |
| Role Switching | Controlled activation of database permissions |
| NOINHERIT | Prevention of automatic privilege inheritance |
| Transaction Rollback | Recovery and authorization cleanup |
| Principle of Least Privilege | Restriction of unnecessary permissions |
| Defense in Depth | Multiple authorization controls |

## Database Authorization Architecture

The backend authorization architecture separates database connection authentication, trusted identity operations, application data access and database ownership.

| Database Role | Responsibility |
|---|---|
| mi_equipo_backend_login | Establish authenticated database connections |
| mi_equipo_backend | Perform trusted identity and authorization operations |
| mi_equipo_app | Access authorized application records under RLS |
| mi_equipo_owner | Maintain database object ownership |
| postgres | Perform administrative database operations |

The backend login role can explicitly assume designated operational roles while remaining restricted from assuming database ownership or superuser identities.

Operational privileges are activated within controlled database transactions.

## 1. Transaction-Scoped Role Switching

I validated the ability of the authenticated backend login account to explicitly assume its authorized operational database roles within a transaction.

The testing process evaluated transitions between the backend login identity, the trusted backend role and the restricted application role.

| Database Identity | Operational Purpose |
|---|---|
| mi_equipo_backend_login | Connection authentication |
| mi_equipo_backend | Trusted authorization operations |
| mi_equipo_app | Restricted application data access |

The authorized role transitions demonstrated that the backend could activate the permissions required for individual processing stages.

Transaction-scoped role switching limits the duration of active operational privileges and supports predictable database session management.

![Backend Transaction-Scoped Role Switching](./377-backend-transaction-scoped-role-switching.png)

## 2. Database Ownership Privilege Escalation Prevention

I attempted to assume the dedicated database ownership role through the authenticated backend login account.

The database ownership role maintains ownership of application database objects and possesses elevated capabilities associated with those objects.

PostgreSQL rejected the unauthorized role transition.

| Security Validation | Result |
|---|---|
| Authenticated Database Login | mi_equipo_backend_login |
| Requested Role | mi_equipo_owner |
| Role Assumption | Denied |
| Ownership Privileges Acquired | No |

Preventing unauthorized ownership assumption is particularly important because database object owners possess administrative capabilities that may exceed ordinary application permissions.

This validation confirmed that the backend login account could not directly assume the database ownership role through the tested mechanism.

![Backend Owner Role Escalation Denied](./378-backend-owner-role-escalation-denied.png)

## 3. PostgreSQL Superuser Privilege Escalation Prevention

I conducted an additional negative authorization test by attempting to assume the PostgreSQL administrative superuser role.

The backend login account was authenticated successfully but lacked authorization to assume the requested administrative identity.

PostgreSQL rejected the role transition.

| Security Validation | Result |
|---|---|
| Authenticated Database Login | mi_equipo_backend_login |
| Requested Role | postgres |
| Superuser Role Assumption | Denied |
| Administrative Privileges Acquired | No |

This validation demonstrated that the configured operational role memberships did not authorize direct escalation to the PostgreSQL superuser account.

Restricting administrative role assumption helps preserve the separation between backend application operations and database administration.

![Backend Superuser Role Escalation Denied](./379-backend-superuser-role-escalation-denied.png)

## 4. Database Role Restoration Following Rollback

I evaluated database role restoration after activating an operational role within a transaction and subsequently performing a rollback.

The purpose of this validation was to determine whether temporary operational privileges remained active after transaction termination.

The database restored the original authenticated login identity following the rollback.

| Transaction Stage | Expected Behavior |
|---|---|
| Initial Connection | Backend login identity active |
| Authorized Role Transition | Operational role active |
| Transaction Rollback | Temporary role assignment terminated |
| Post-Rollback Verification | Original login identity restored |

The successful restoration demonstrated that transaction-scoped role changes were automatically reversed when the transaction ended through rollback.

This behavior is important for future connection pooling because database connections may be reused across independent application requests.

![Backend Role Restoration After Rollback](./380-backend-role-restoration-after-rollback.png)

## 5. Data Access Without an Authorization Context

I evaluated application data visibility after activating the restricted application role without establishing a coach authorization context.

Although the backend had successfully authenticated with PostgreSQL and assumed the application role, no coach identity had been established for the transaction.

The applicable Row-Level Security policies restricted access to protected application records.

| Security Validation | Result |
|---|---|
| Database Authentication | Successful |
| Application Role Activation | Successful |
| Coach Authorization Context | Absent |
| Protected Data Visibility | Restricted |

This test demonstrated the distinction between database authentication, operational role authorization and individual record ownership.

The absence of a valid coach authorization context resulted in default-deny behavior for the tested application records.

![Backend Contextless Data Access Isolation](./381-backend-contextless-data-access-isolation.png)

## 6. Authorized Context-Based Data Access

Following the contextless access validation, I established a valid coach authorization context through the trusted backend workflow.

I subsequently activated the restricted application role and evaluated the application records available within the transaction.

The database returned records associated with the authorized coach.

| Authorization Stage | Result |
|---|---|
| Backend Database Authentication | Successful |
| Trusted Backend Role Activation | Successful |
| Coach Context Establishment | Successful |
| Application Role Activation | Successful |
| Authorized Data Retrieval | Successful |

This validation demonstrated that legitimate backend operations remained functional under the combined database authorization controls.

The workflow established a foundation for associating future authenticated API requests with the appropriate coach-specific database permissions.

![Backend Authorized Context Data Access](./382-backend-authorized-context-data-access.png)

## 7. Cross-Coach Data Isolation

I evaluated application data visibility across independent coach authorization contexts.

The validation tested whether the same backend database login infrastructure could support separate coach identities while maintaining ownership-based access restrictions.

Each tested coach context was restricted to its authorized team records.

The database prevented the tested application queries from exposing team records belonging to another coach.

| Security Validation | Result |
|---|---|
| Authorized Coach Data Retrieval | Successful |
| Unauthorized Coach Data Visibility | Restricted |
| Independent Authorization Contexts | Validated |
| Ownership-Based Isolation | Enforced |

This validation demonstrated the effectiveness of PostgreSQL Row-Level Security when combined with transaction-scoped backend authorization.

The implementation supports a multi-tenant architecture in which independent coaches share database infrastructure while maintaining logical data separation.

![Backend Cross-Coach Data Isolation](./383-backend-cross-coach-data-isolation.png)

## 8. Authorization Context Isolation Across Transactions

I evaluated whether an established coach authorization context persisted beyond the completion of its original database transaction.

After completing an authorized transaction, I initiated another transaction and inspected the available authorization context.

The previous coach identity was no longer active.

| Validation Stage | Result |
|---|---|
| Initial Authorization Context | Established |
| Authorized Transaction | Completed |
| Subsequent Transaction | Initiated |
| Previous Coach Context | Cleared |
| Previous Authorization Reuse | Prevented during testing |

This behavior helps prevent application requests from unintentionally inheriting the authorization context of previously completed transactions.

The validation establishes an important prerequisite for future database connection reuse and connection pooling.

![Backend Transaction Context Isolation](./384-backend-transaction-context-isolation.png)

## 9. Authorization Context Cleanup Following Rollback

I performed an additional authorization lifecycle test to evaluate context cleanup following a transaction rollback.

A valid coach authorization context was established before terminating the transaction through rollback.

I subsequently verified that the previous authorization context was no longer available.

| Security Validation | Result |
|---|---|
| Coach Context Establishment | Successful |
| Transaction Rollback | Successful |
| Previous Coach Context | Cleared |
| Authorization Context Persistence | Prevented during testing |

This validation demonstrated that authorization cleanup remained effective when a transaction was rolled back.

Handling unsuccessful transactions is particularly important because application errors, rejected operations and database exceptions can interrupt normal processing.

The tested rollback behavior supports predictable authorization cleanup following these conditions.

![Backend Authorization Context Rollback Isolation](./385-backend-authorization-context-rollback-isolation.png)

## Authorization Workflow

The validated database authorization workflow establishes the following sequence for future backend request processing.

| Stage | Operation | Security Purpose |
|---|---|---|
| 1 | Establish database connection | Authenticate backend identity |
| 2 | Begin database transaction | Establish an isolated processing boundary |
| 3 | Activate trusted backend role | Enable authorized identity operations |
| 4 | Establish coach context | Associate the transaction with a coach |
| 5 | Activate application role | Apply restricted application privileges |
| 6 | Perform authorized operations | Enforce ownership-based RLS policies |
| 7 | Commit or roll back transaction | Complete or reverse database operations |
| 8 | Verify authorization cleanup | Prevent unintended context persistence |

Future API integration will require independent verification of the requesting user's identity before establishing the corresponding coach context.

## Security Validation Summary

| Security Test | Observed Result | Status |
|---|---|---|
| Transaction-scoped role switching | Authorized transitions successful | ✅ Passed |
| Trusted backend role activation | Authorized | ✅ Passed |
| Restricted application role activation | Authorized | ✅ Passed |
| Database ownership escalation | Denied | ✅ Passed |
| PostgreSQL superuser escalation | Denied | ✅ Passed |
| Role restoration following rollback | Original identity restored | ✅ Passed |
| Contextless application access | Restricted | ✅ Passed |
| Authorized context-based retrieval | Successful | ✅ Passed |
| Cross-coach data exposure | Prevented during testing | ✅ Passed |
| Transaction context isolation | Previous context cleared | ✅ Passed |
| Authorization cleanup following rollback | Previous context cleared | ✅ Passed |

## Security Considerations

### Principle of Least Privilege

The backend login role establishes an authenticated connection without automatically inheriting operational database privileges.

Explicit role transitions allow the application to activate designated permissions during controlled processing stages.

### Vertical Privilege Escalation Prevention

The backend login account was tested against unauthorized attempts to assume database ownership and superuser roles.

Both attempted transitions were rejected.

These restrictions help maintain separation between application responsibilities and administrative database capabilities.

### Horizontal Access Control

Independent coach authorization contexts were evaluated to verify ownership-based application data isolation.

Row-Level Security restricted the tested queries according to the active coach identity.

This protection is particularly important when multiple independent users share the same application infrastructure.

### Transaction-Scoped Authorization

Authorization contexts are associated with individual database transactions.

The tested contexts were cleared following transaction completion and rollback.

This behavior reduces the risk of authorization information remaining active during subsequent processing.

### Connection Pooling Readiness

Future backend connection pooling will allow database connections to be reused across multiple API requests.

The transaction-scoped authorization model provides a foundation for managing temporary role assignments and coach identities during connection reuse.

Additional validation will be required using the actual connection pool implementation.

### Trusted Backend Boundary

The backend possesses permission to activate designated operational roles and establish coach authorization contexts.

The backend must therefore independently validate user identity before selecting the corresponding database authorization context.

Future authentication integration must prevent client-controlled identifiers from independently determining database authorization.

### Defense in Depth

The implementation combines multiple complementary security controls.

- Dedicated database login authentication.
- Restricted role membership.
- Disabled automatic privilege inheritance.
- Transaction-scoped role switching.
- Administrative role restrictions.
- Coach authorization contexts.
- Row-Level Security.
- Transaction completion and rollback cleanup.

## Technical Skills Demonstrated

- PostgreSQL authorization administration.
- Backend database integration.
- Role-Based Access Control.
- Database role membership management.
- Transaction-scoped role switching.
- Row-Level Security validation.
- Vertical privilege escalation prevention.
- Horizontal access control validation.
- Multi-tenant data isolation.
- Authorization context lifecycle management.
- Database transaction management.
- Rollback and recovery testing.
- Least privilege implementation.
- Positive and negative security testing.
- Defense-in-depth architecture.
- Technical security documentation.

## Lessons Learned

During this implementation, I gained practical experience managing database authorization within a backend application architecture.

I learned how a dedicated database login role can establish authenticated connections while explicitly selected operational roles determine the permissions available during individual transactions.

Testing unauthorized ownership and superuser role transitions demonstrated the importance of evaluating administrative privilege boundaries alongside ordinary application permissions.

I also developed a stronger understanding of the security risks associated with persistent database connections. A connection previously used by one authenticated user must be prepared safely before processing another user's request.

The transaction context isolation and rollback tests demonstrated how temporary authorization information can be cleared following both successful and unsuccessful transaction completion.

Cross-coach testing reinforced the importance of enforcing record ownership directly within PostgreSQL while maintaining a trusted backend responsible for establishing verified user identities.

These concepts provide a foundation for implementing secure connection pooling and reusable authorization workflows during subsequent backend development.

## Outcome

Successfully validated transaction-scoped database authorization within the Mi Equipo backend development environment.

The backend login account demonstrated the ability to activate authorized operational roles while remaining restricted from assuming database ownership and PostgreSQL superuser privileges.

The completed validation demonstrated authorized coach-specific data retrieval, cross-coach data isolation and restricted application access when an authorization context was absent.

Database role restoration and authorization context cleanup were verified following transaction termination and rollback.

This implementation establishes a foundation for secure identity resolution, protected backend operations, database connection pooling and future authenticated API endpoints.

End-to-end API authentication and connection pool isolation remain additional development and validation requirements.

---

[Return to Evidence Directory](../) | [Return to Project Overview](../../)
