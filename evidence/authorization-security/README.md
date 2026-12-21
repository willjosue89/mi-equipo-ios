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
## 7. Transaction-Based Coach Authorization Testing

A controlled transaction was used to evaluate the establishment and retrieval of a coach authorization context.

The objective was to determine whether the database could maintain the authorized coach identity throughout the transaction.

Transaction-based authorization provides a foundation for limiting the lifetime of authorization information and reducing the risk of unintended identity persistence.

### Transaction Authorization Context Verification

![Coach Transaction Authorization Context](./220_coach_transaction_authorization_context_verified.png)

---

## 8. Unauthorized Coach Identity Switching Prevention

A negative security test was conducted to evaluate whether an existing authorization context could be replaced with a different coach identity without appropriate authorization.

Unauthorized identity switching represents a potential horizontal privilege escalation vulnerability in multi-tenant applications.

Preventing this behavior is essential for protecting information belonging to other coaches.

### Unauthorized Identity Switch Rejection

![Unauthorized Coach Identity Switch Denied](./221_unauthorized_coach_identity_switch_denied.png)

---

## 9. Authorization Context Integrity Verification

Following the unauthorized identity switching attempt, the active authorization context was reviewed to evaluate whether the original coach identity remained intact.

This verification helps establish whether rejected authorization operations preserve the integrity of existing authorization information.

### Authorization Context Integrity

![Coach Authorization Context Integrity](./222_coach_authorization_context_integrity_verified.png)

---

## 10. Direct Authorization Context Modification Prevention

A controlled security test was conducted to evaluate whether the restricted application role could directly modify protected authorization information.

Direct modification of authorization records could allow application-level restrictions to be bypassed and introduce unauthorized access to protected resources.

The testing process evaluated database-level enforcement of authorization context restrictions.

### Direct Modification Rejection

![Direct Authorization Context Modification Denied](./223_direct_authorization_context_modification_denied.png)

---

## 11. Duplicate Authorization Prevention

The authorization infrastructure was evaluated against attempts to establish duplicate coach authorization contexts.

Preventing conflicting authorization information helps maintain consistent identity resolution and predictable access control decisions.

### Duplicate Authorization Testing

![Duplicate Coach Authorization Prevention](./224_duplicate_coach_authorization_prevention.png)

---

## 12. Inactive Coach Authorization Rejection

A controlled test was conducted to evaluate authorization requests associated with inactive coach accounts.

Account deactivation must be considered during authorization to prevent inactive users from establishing new authorized contexts.

This control supports account lifecycle management and access revocation.

### Inactive Coach Authorization Testing

![Inactive Coach Authorization Rejected](./225_inactive_coach_authorization_rejected.png)

---

## 13. Automatic Authorization Context Cleanup Verification

The authorization context cleanup mechanism was evaluated following controlled authorization testing.

The objective was to determine whether authorization information was removed when its intended transaction lifecycle ended.

Proper context cleanup is particularly important when database connections may be reused across multiple application requests.

### Authorization Context Cleanup Verification

![Coach Authorization Context Cleanup](./226_coach_authorization_context_cleanup_verified.png)

---

## Authorization Security Testing Matrix

| Security Test | Expected Behavior | Evidence |
|---|---|---|
| Transaction authorization | Establish the authorized coach context | 220 |
| Unauthorized identity switching | Reject identity substitution | 221 |
| Authorization context integrity | Preserve the original authorized identity | 222 |
| Direct context modification | Deny unauthorized modification | 223 |
| Duplicate authorization | Prevent conflicting authorization contexts | 224 |
| Inactive coach authorization | Reject inactive accounts | 225 |
| Automatic context cleanup | Remove expired transaction context | 226 |

---
## 7. Transaction-Based Coach Authorization Testing

A controlled transaction was used to evaluate the establishment and retrieval of a coach authorization context.

The objective was to determine whether the database could maintain the authorized coach identity throughout the transaction.

Transaction-based authorization provides a foundation for limiting the lifetime of authorization information and reducing the risk of unintended identity persistence.

### Transaction Authorization Context Verification

![Coach Transaction Authorization Context](./220_coach_transaction_authorization_context_verified.png)

---

## 8. Unauthorized Coach Identity Switching Prevention

A negative security test was conducted to evaluate whether an existing authorization context could be replaced with a different coach identity without appropriate authorization.

Unauthorized identity switching represents a potential horizontal privilege escalation vulnerability in multi-tenant applications.

Preventing this behavior is essential for protecting information belonging to other coaches.

### Unauthorized Identity Switch Rejection

![Unauthorized Coach Identity Switch Denied](./221_unauthorized_coach_identity_switch_denied.png)

---

## 9. Authorization Context Integrity Verification

Following the unauthorized identity switching attempt, the active authorization context was reviewed to evaluate whether the original coach identity remained intact.

This verification helps establish whether rejected authorization operations preserve the integrity of existing authorization information.

### Authorization Context Integrity

![Coach Authorization Context Integrity](./222_coach_authorization_context_integrity_verified.png)

---

## 10. Direct Authorization Context Modification Prevention

A controlled security test was conducted to evaluate whether the restricted application role could directly modify protected authorization information.

Direct modification of authorization records could allow application-level restrictions to be bypassed and introduce unauthorized access to protected resources.

The testing process evaluated database-level enforcement of authorization context restrictions.

### Direct Modification Rejection

![Direct Authorization Context Modification Denied](./223_direct_authorization_context_modification_denied.png)

---

## 11. Duplicate Authorization Prevention

The authorization infrastructure was evaluated against attempts to establish duplicate coach authorization contexts.

Preventing conflicting authorization information helps maintain consistent identity resolution and predictable access control decisions.

### Duplicate Authorization Testing

![Duplicate Coach Authorization Prevention](./224_duplicate_coach_authorization_prevention.png)

---

## 12. Inactive Coach Authorization Rejection

A controlled test was conducted to evaluate authorization requests associated with inactive coach accounts.

Account deactivation must be considered during authorization to prevent inactive users from establishing new authorized contexts.

This control supports account lifecycle management and access revocation.

### Inactive Coach Authorization Testing

![Inactive Coach Authorization Rejected](./225_inactive_coach_authorization_rejected.png)

---

## 13. Automatic Authorization Context Cleanup Verification

The authorization context cleanup mechanism was evaluated following controlled authorization testing.

The objective was to determine whether authorization information was removed when its intended transaction lifecycle ended.

Proper context cleanup is particularly important when database connections may be reused across multiple application requests.

### Authorization Context Cleanup Verification

![Coach Authorization Context Cleanup](./226_coach_authorization_context_cleanup_verified.png)

---

## Authorization Security Testing Matrix

| Security Test | Expected Behavior | Evidence |
|---|---|---|
| Transaction authorization | Establish the authorized coach context | 220 |
| Unauthorized identity switching | Reject identity substitution | 221 |
| Authorization context integrity | Preserve the original authorized identity | 222 |
| Direct context modification | Deny unauthorized modification | 223 |
| Duplicate authorization | Prevent conflicting authorization contexts | 224 |
| Inactive coach authorization | Reject inactive accounts | 225 |
| Automatic context cleanup | Remove expired transaction context | 226 |

---

## Security Threats Addressed

| Security Threat | Implemented or Evaluated Control |
|---|---|
| Horizontal privilege escalation | Protected coach identity context |
| Identity impersonation | Restricted identity assignment |
| Authorization data manipulation | Direct modification restrictions |
| Conflicting authorization identities | Duplicate authorization prevention |
| Unauthorized inactive account access | Account status validation |
| Stale authorization information | Automatic context cleanup |
| Cross-request identity leakage | Transaction-scoped authorization |
| Excessive database privileges | Restricted function execution |

---

## Security Threats Addressed

| Security Threat | Implemented or Evaluated Control |
|---|---|
| Horizontal privilege escalation | Protected coach identity context |
| Identity impersonation | Restricted identity assignment |
| Authorization data manipulation | Direct modification restrictions |
| Conflicting authorization identities | Duplicate authorization prevention |
| Unauthorized inactive account access | Account status validation |
| Stale authorization information | Automatic context cleanup |
| Cross-request identity leakage | Transaction-scoped authorization |
| Excessive database privileges | Restricted function execution |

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
