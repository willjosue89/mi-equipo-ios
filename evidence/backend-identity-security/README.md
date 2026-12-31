# Backend Identity Security

## Overview

This section documents the implementation and validation of backend identity protection and authorization context management within Mi Equipo.

Following the implementation of transaction-scoped database authorization, I evaluated the security boundaries responsible for protecting authentication identities, authorization contexts and internal audit records.

The validation process focused on restricting direct access to sensitive database resources, separating trusted backend operations from ordinary application permissions and preventing unauthorized authorization context manipulation.

Additional testing evaluated unregistered identities, invalid coach identifiers, nonexistent coach accounts and inactive coach accounts.

The objective was to establish a controlled identity management architecture capable of supporting future integration with external authentication providers.

## Objectives

- Protect internal authentication identity records.
- Restrict direct access to authorization context records.
- Prevent unauthorized access to internal audit logs.
- Restrict identity resolution to authorized backend operations.
- Prevent unauthorized coach context assignment.
- Validate the backend identity authorization workflow.
- Prevent authorization context reassignment within a transaction.
- Reject invalid coach identifiers.
- Reject nonexistent coach accounts.
- Prevent authorization for inactive coach accounts.
- Maintain strict separation between authentication and application responsibilities.

## Technologies and Security Concepts

| Technology or Concept | Purpose |
|---|---|
| Ubuntu Server | Backend infrastructure hosting |
| Docker | Containerized application environment |
| Python | Backend database integration testing |
| FastAPI | Backend application framework |
| PostgreSQL 18 | Identity and authorization management |
| PL/pgSQL | Controlled database function implementation |
| Role-Based Access Control (RBAC) | Operational privilege separation |
| Row-Level Security (RLS) | Record-level data isolation |
| Function Execution Privileges | Restricted identity operations |
| Transaction-Scoped Authorization | Temporary coach identity management |
| Input Validation | Invalid identifier rejection |
| Account Status Validation | Inactive account restrictions |
| Principle of Least Privilege | Reduction of unnecessary permissions |
| Defense in Depth | Multiple complementary security controls |

## Identity and Authorization Architecture

The backend identity architecture separates database connection authentication, trusted identity operations and ordinary application data access.

| Database Role | Responsibility |
|---|---|
| mi_equipo_backend_login | Establish authenticated database connections |
| mi_equipo_backend | Perform trusted identity resolution and authorization operations |
| mi_equipo_app | Execute restricted application operations under RLS |
| mi_equipo_owner | Maintain database object ownership |

Two controlled database functions support the trusted identity authorization workflow.

| Function | Responsibility |
|---|---|
| login_coach | Resolve an application identity associated with a coach account |
| set_coach_context | Establish a transaction-scoped coach authorization context |

The trusted backend role receives designated function execution permissions while direct access to protected internal records remains restricted.

## 1. Direct Authentication Identity Access Prevention

I evaluated whether the backend could directly retrieve protected authentication identity records through ordinary database access.

Authentication identity records contain information used to associate external authentication identities with internal application accounts.

The attempted direct access operation was rejected by PostgreSQL.

| Security Validation | Result |
|---|---|
| Backend Database Authentication | Successful |
| Direct Identity Record Access | Denied |
| Unauthorized Identity Retrieval | Prevented |

Restricting direct identity access reduces unnecessary exposure of authentication-related information.

The backend is expected to perform identity resolution through designated database functions with controlled execution permissions.

![Backend Direct Identity Access Denied](./386-backend-direct-identity-access-denied.png)

## 2. Direct Authorization Context Access Prevention

I evaluated direct database access to the internal records responsible for maintaining transaction-scoped coach authorization contexts.

The attempted operation was rejected through the configured database privilege restrictions.

| Security Validation | Result |
|---|---|
| Authenticated Backend Connection | Established |
| Direct Authorization Context Access | Denied |
| Protected Context Records | Restricted |

Authorization contexts influence the records available through application Row-Level Security policies.

Restricting direct access to these internal records helps preserve the integrity of the authorization workflow and supports controlled context management through designated database functions.

![Backend Direct Context Access Denied](./387-backend-direct-context-access-denied.png)

## 3. Direct Audit Log Access Prevention

I performed an additional privilege validation targeting internal database audit records.

The backend attempted to directly access the protected audit log resources.

PostgreSQL rejected the attempted operation.

| Security Validation | Result |
|---|---|
| Backend Database Authentication | Successful |
| Direct Audit Log Access | Denied |
| Unauthorized Audit Record Retrieval | Prevented |

Audit records provide historical information about database activity and security-relevant events.

Restricting application-facing access to these records supports separation of duties and reduces unnecessary disclosure of internal operational information.

![Backend Direct Audit Log Access Denied](./388-backend-direct-audit-log-access-denied.png)

## 4. Unauthorized Application Role Context Assignment

I activated the restricted application role and attempted to directly establish a coach authorization context.

The application role lacked the required execution permission for the protected context assignment function.

PostgreSQL rejected the operation.

| Security Attribute | Result |
|---|---|
| Active Database Role | mi_equipo_app |
| Requested Function | set_coach_context |
| Direct Function Execution | Denied |
| Unauthorized Context Assignment | Prevented |

The application role is responsible for performing authorized business operations after the trusted backend establishes the appropriate authorization context.

Preventing the application role from independently assigning coach identities helps maintain the integrity of ownership-based access restrictions.

![Application Role Context Assignment Denied](./389-application-role-context-assignment-denied.png)

## 5. Unauthorized Application Role Identity Resolution

I evaluated whether the restricted application role could independently execute the trusted coach identity resolution function.

The application role attempted to perform an identity operation reserved for the trusted backend.

PostgreSQL rejected the function execution attempt.

| Security Attribute | Result |
|---|---|
| Active Database Role | mi_equipo_app |
| Requested Function | login_coach |
| Identity Resolution Privilege | Restricted |
| Unauthorized Execution | Denied |

This validation demonstrated the separation between application data operations and trusted identity management responsibilities.

Restricting identity resolution functions reduces unnecessary access to authentication-related operations through the ordinary application role.

![Application Role Identity Resolution Denied](./390-application-role-identity-resolution-denied.png)

## 6. Unregistered Identity Resolution Validation

I evaluated the behavior of the backend identity resolution workflow when processing an identity without an established application account association.

The validation examined how the trusted backend handled an unregistered identity before establishing an authorization context.

The tested identity did not receive authorization as an existing registered coach.

| Validation | Result |
|---|---|
| Identity Registration Status | Unregistered |
| Existing Coach Authorization | Not established |
| Unauthorized Application Access | Prevented during testing |

This validation establishes an important distinction between receiving an external identity and confirming its association with an authorized internal application account.

Future authentication provider integration will require independent token verification before processing identity resolution requests.

![Backend Unregistered Identity Resolution](./391-backend-unregistered-identity-resolution.png)

## 7. Backend Identity Authorization Workflow

I evaluated the authorized backend workflow using an existing registered identity and its associated coach account.

The validation combined trusted identity resolution, transaction-scoped authorization and restricted application data access.

The workflow included the following stages.

1. Establish an authenticated backend database connection.
2. Begin a database transaction.
3. Activate the trusted backend role.
4. Resolve the registered coach identity.
5. Establish the corresponding authorization context.
6. Activate the restricted application role.
7. Retrieve authorized application records.
8. Complete the transaction and clear temporary authorization information.

| Authorization Stage | Result |
|---|---|
| Backend Authentication | Successful |
| Trusted Role Activation | Successful |
| Registered Identity Resolution | Successful |
| Coach Context Assignment | Successful |
| Restricted Application Role Activation | Successful |
| Authorized Data Access | Successful |

The completed workflow demonstrated that the database authorization components could operate together to support legitimate coach-specific application access.

This validation established the database-side foundation for future authenticated API requests.

![Backend Identity Authorization Workflow](./392-backend-identity-authorization-workflow.png)

## 8. Authorization Context Reassignment Prevention

I evaluated whether an existing coach authorization context could be replaced with another coach identity during the same database transaction.

After establishing the initial authorization context, I attempted to assign a different coach context.

The reassignment attempt was rejected by the authorization controls.

| Security Validation | Result |
|---|---|
| Initial Coach Context | Established |
| Secondary Context Assignment | Rejected |
| Unauthorized Context Replacement | Prevented |

Preventing authorization context reassignment helps maintain a consistent identity throughout an individual transaction.

This control reduces the risk of mixing financial or application operations belonging to independent coach accounts within the same authorization workflow.

![Backend Context Reassignment Prevention](./393-backend-context-reassignment-prevention.png)

## 9. Invalid Coach Context Rejection

I evaluated the authorization context assignment function using an invalid coach identifier.

The validation examined whether the database function would reject an unsupported identifier before establishing an application authorization context.

The invalid assignment attempt was rejected.

| Validation | Result |
|---|---|
| Coach Identifier | Invalid |
| Authorization Context Assignment | Rejected |
| Unauthorized Context Established | No |

Input validation at the database function level provides an additional control against malformed authorization requests.

This validation supports predictable processing of invalid identifiers before ownership-based application operations are performed.

![Backend Invalid Coach Context Rejection](./394-backend-invalid-coach-context-rejection.png)

## 10. Nonexistent Coach Context Rejection

I evaluated the authorization workflow using a coach identifier without a corresponding coach account in the database.

The authorization function rejected the attempted context assignment.

| Validation | Result |
|---|---|
| Requested Coach Account | Nonexistent |
| Account Verification | Unsuccessful |
| Authorization Context Assignment | Rejected |
| Unauthorized Context Established | No |

The validation demonstrated that supplying a coach identifier alone was insufficient to establish an authorization context.

The referenced coach account must also satisfy the database's account existence requirements.

![Backend Nonexistent Coach Context Rejection](./395-backend-nonexistent-coach-context-rejection.png)

## 11. Inactive Coach Context Rejection

I evaluated the authorization workflow using a coach account with an inactive status.

The purpose of the validation was to determine whether an existing account could establish a new authorization context after being deactivated.

The database rejected the attempted context assignment.

| Security Validation | Result |
|---|---|
| Coach Account | Existing |
| Account Status | Inactive |
| Authorization Context Assignment | Rejected |
| New Authorized Context Established | No |

This validation demonstrated that account existence and account eligibility were independently evaluated during the tested authorization workflow.

Account status validation establishes a foundation for administrative account suspension, access revocation and future account lifecycle management.

![Backend Inactive Coach Context Rejection](./396-backend-inactive-coach-context-rejection.png)

## Identity Authorization Decision Matrix

The following matrix summarizes the tested database authorization scenarios.

| Identity or Authorization Condition | Expected Behavior | Result |
|---|---|---|
| Registered and eligible coach | Establish authorization context | Allowed |
| Unregistered identity | Prevent existing coach authorization | Restricted |
| Invalid coach identifier | Reject context assignment | Rejected |
| Nonexistent coach account | Reject context assignment | Rejected |
| Inactive coach account | Reject context assignment | Rejected |
| Existing context reassignment | Prevent identity replacement | Rejected |
| Application role identity resolution | Deny function execution | Denied |
| Application role context assignment | Deny function execution | Denied |
| Direct identity record access | Restrict access | Denied |
| Direct authorization context access | Restrict access | Denied |
| Direct audit log access | Restrict access | Denied |

## Security Validation Summary

| Security Test | Observed Result | Status |
|---|---|---|
| Direct identity record access | Permission denied | ✅ Passed |
| Direct authorization context access | Permission denied | ✅ Passed |
| Direct audit log access | Permission denied | ✅ Passed |
| Application role context assignment | Function execution denied | ✅ Passed |
| Application role identity resolution | Function execution denied | ✅ Passed |
| Unregistered identity resolution | Existing coach authorization restricted | ✅ Passed |
| Registered identity authorization | Authorized workflow completed | ✅ Passed |
| Authorization context reassignment | Rejected | ✅ Passed |
| Invalid coach identifier | Rejected | ✅ Passed |
| Nonexistent coach account | Rejected | ✅ Passed |
| Inactive coach account | Rejected | ✅ Passed |

## Security Considerations

### Identity Protection

Authentication identity records represent sensitive relationships between external authentication providers and internal application accounts.

Restricting direct access to these records helps reduce unnecessary identity exposure and supports controlled identity resolution.

### Separation of Duties

The database authorization architecture separates trusted backend functions from ordinary application operations.

The trusted backend performs designated identity and authorization operations, while the application role performs business operations subject to established database privileges and Row-Level Security policies.

### Authorization Context Integrity

The transaction-scoped authorization context determines which coach identity is associated with application operations.

Preventing unauthorized assignment and reassignment helps preserve a consistent ownership boundary throughout each transaction.

### Account Lifecycle Security

The authorization workflow evaluates whether a requested coach account exists and satisfies the applicable account status requirements.

Rejecting inactive accounts supports future account suspension and access management capabilities.

### Audit Record Protection

Restricting direct access to internal audit records helps preserve separation between operational application responsibilities and security monitoring responsibilities.

Additional controls governing audit modification, retention and administrative review remain important for comprehensive audit protection.

### Trusted Backend Boundary

The trusted backend role possesses designated identity resolution and authorization capabilities.

Future API integration must independently verify external authentication tokens before resolving an identity or establishing a coach authorization context.

Client-supplied identifiers must never independently determine the authenticated coach identity.

### Defense in Depth

The identity security architecture incorporates multiple complementary database controls.

- Dedicated backend authentication.
- Restricted operational role membership.
- Controlled function execution privileges.
- Protected internal identity records.
- Restricted authorization context access.
- Transaction-scoped coach identification.
- Authorization context reassignment prevention.
- Account existence validation.
- Account status validation.
- Row-Level Security.
- Protected audit records.

## Future Authentication Requirements

Additional implementation and validation will be required during external authentication provider integration.

- Google identity token verification.
- Token signature verification.
- Token issuer validation.
- Token audience validation.
- Token expiration validation.
- Controlled identity registration.
- Secure credential management.
- Protected API endpoint authentication.
- Account suspension and session revocation testing.
- Authentication event monitoring.
- End-to-end authorization testing.

## Technical Skills Demonstrated

- PostgreSQL identity management.
- Backend authorization architecture.
- Role-Based Access Control.
- Database function execution restrictions.
- Authentication identity protection.
- Authorization context management.
- Account lifecycle security.
- Security-sensitive input validation.
- Unauthorized access prevention.
- Transaction-scoped identity management.
- Audit record protection.
- Multi-tenant authorization.
- Separation of duties.
- Least privilege enforcement.
- Defense-in-depth implementation.
- Positive and negative security testing.
- Technical security documentation.

## Lessons Learned

During this implementation, I gained practical experience protecting the internal database resources responsible for application identity and authorization management.

I learned that allowing a backend to perform trusted identity operations does not require unrestricted access to the underlying authentication and authorization records.

Controlled database functions provide a mechanism for exposing specific operations while maintaining restrictions on direct table access.

I also developed a stronger understanding of the importance of separating trusted identity management from ordinary application permissions. Restricting the application role from assigning authorization contexts helps preserve the integrity of ownership-based data access.

Testing invalid, nonexistent and inactive coach accounts demonstrated the importance of evaluating multiple conditions before establishing an authorization context.

The context reassignment validation reinforced the requirement to maintain a consistent user identity throughout an individual database transaction.

These concepts establish a foundation for integrating external authentication providers while maintaining database-level authorization controls.

## Outcome

Successfully validated backend identity protection and transaction-scoped authorization controls within the Mi Equipo development environment.

The tested database permissions restricted direct access to authentication identity records, authorization context records and internal audit logs.

The application role was prevented from independently executing protected identity resolution and context assignment functions.

The trusted backend workflow successfully processed an authorized registered identity while the tested controls rejected unauthorized context reassignment, invalid identifiers, nonexistent accounts and inactive coach accounts.

This implementation establishes a database-side foundation for secure external identity integration, protected API endpoints and future authenticated application requests.

External authentication token verification and end-to-end API authorization remain subsequent development requirements.

---

[Return to Evidence Directory](../) | [Return to Project Overview](../../)
