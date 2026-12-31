# Backend Database Authentication

## Overview

This section documents the configuration and validation of secure communication between the Mi Equipo FastAPI backend and PostgreSQL database.

Following the deployment of the containerized backend infrastructure, I implemented a dedicated PostgreSQL login role to authenticate backend database connections while maintaining strict separation between authentication, application permissions and database ownership.

The implementation follows the principle of least privilege by restricting the backend login account, controlling database role membership and limiting access to authorized database functions.

The validation process included authentication rule inspection, unauthorized connection testing, authenticated database connectivity, schema access restrictions and database role membership verification.

## Objectives

- Establish a dedicated PostgreSQL backend login role.
- Implement secure password-based database authentication.
- Restrict direct database access privileges.
- Prevent automatic inheritance of privileged database permissions.
- Validate PostgreSQL authentication rules.
- Reject unauthenticated database connections.
- Verify authenticated backend database connectivity.
- Restrict unauthorized schema access.
- Validate database function execution permissions.
- Establish controlled database role membership.
- Separate authentication responsibilities from application authorization.

## Technologies and Security Concepts

| Technology or Concept | Purpose |
|---|---|
| Ubuntu Server | Backend and database hosting |
| Docker | Containerized service deployment |
| Python | Backend database connectivity testing |
| FastAPI | Backend application framework |
| PostgreSQL 18 | Relational database management |
| SCRAM-SHA-256 | Password-based database authentication |
| Role-Based Access Control (RBAC) | Database authorization management |
| PostgreSQL Host-Based Authentication | Database connection policy enforcement |
| NOINHERIT | Prevention of automatic privilege inheritance |
| Role Membership | Controlled access to database roles |
| Schema Privileges | Database object access restrictions |
| Function Execution Privileges | Controlled database operations |
| Principle of Least Privilege | Reduction of unnecessary permissions |

## Database Role Architecture

The backend authentication architecture separates database ownership, application access, trusted backend operations and connection authentication.

| Database Role | Responsibility |
|---|---|
| mi_equipo_owner | Database object ownership and administration |
| mi_equipo_app | Application operations subject to authorization policies |
| mi_equipo_backend | Trusted backend authorization functions |
| mi_equipo_backend_login | Backend database connection authentication |

This separation allows the backend to establish an authenticated database connection without automatically receiving unrestricted application or administrative privileges.

## 1. Backend Login Role Security Verification

I configured a dedicated PostgreSQL login role named `mi_equipo_backend_login` to support authenticated database connections from the backend environment.

The account was configured with restricted administrative capabilities and a limited number of concurrent database connections.

| Security Attribute | Configuration |
|---|---|
| Login Capability | Enabled |
| Superuser | Disabled |
| Create Database | Disabled |
| Create Roles | Disabled |
| Replication | Disabled |
| Bypass Row-Level Security | Disabled |
| Automatic Privilege Inheritance | Disabled |
| Connection Limit | 10 |

The dedicated login role provides an authentication identity for backend connections while maintaining separation from database ownership and application permissions.

The connection limit also establishes an initial resource restriction for backend database sessions.

![Backend Login Role Security Verification](./368-backend-login-role-security-verification.png)

## 2. Backend Login Privilege Isolation

I evaluated the database privileges available directly to the backend login role.

The authorization model restricts the login account to establishing database connections and explicitly assuming authorized operational roles.

| Database Capability | Access |
|---|---|
| Database Connection | Allowed |
| Automatic Role Privilege Inheritance | Restricted |
| Direct Application Schema Access | Restricted |
| Direct Application Data Access | Restricted |
| Database Ownership | Restricted |
| Administrative Privileges | Restricted |

The `NOINHERIT` configuration prevents the login account from automatically acquiring the privileges associated with its granted operational roles.

This separation establishes a controlled initial database session before application-specific permissions are activated.

![Backend Login Privilege Isolation](./369-backend-login-privilege-isolation.png)

## 3. PostgreSQL Authentication Rule Verification

I inspected the PostgreSQL host-based authentication configuration to verify the authentication requirements applicable to backend database connections.

The assessment evaluated the configured authentication rules and the use of SCRAM-SHA-256 password authentication.

SCRAM-SHA-256 provides a challenge-response authentication mechanism that avoids transmitting the original password directly during authentication.

| Security Control | Purpose |
|---|---|
| Host-Based Authentication | Evaluate incoming database connection requirements |
| SCRAM-SHA-256 | Authenticate database credentials |
| Database Role Identification | Establish the connecting database identity |
| Network Connection Rules | Determine applicable authentication requirements |

This verification established the authentication requirements for subsequent backend connectivity testing.

Transport encryption remains a separate security consideration from password authentication.

![PostgreSQL Authentication Rule Verification](./370-postgresql-authentication-rule-verification.png)

## 4. Unauthenticated Backend Connection Prevention

I attempted to establish a database connection from the backend environment without providing the required authentication credentials.

PostgreSQL rejected the connection attempt.

This negative security test demonstrated that network connectivity between the backend and database containers was insufficient to establish an authenticated database session without the required credentials.

| Validation | Result |
|---|---|
| Backend Network Connectivity | Available |
| Required Authentication Credentials | Absent |
| Database Authentication | Rejected |
| Unauthorized Database Session | Prevented |

The result confirmed that PostgreSQL authentication requirements remained effective across the internal Docker network.

![Unauthenticated Backend Connection Denied](./371-unauthenticated-backend-connection-denied.png)

## 5. Authenticated Backend Database Connectivity

Following the unsuccessful unauthenticated connection attempt, I established a database connection using the dedicated backend login role and valid authentication credentials.

The authenticated connection confirmed that the backend could communicate with PostgreSQL through the internal Docker network.

| Connection Attribute | Configuration |
|---|---|
| Source Container | mi-equipo-backend |
| Destination Container | mi-equipo-postgres |
| Database | mi_equipo |
| Database Port | 5432 |
| Authentication Role | mi_equipo_backend_login |
| Authentication Method | SCRAM-SHA-256 |
| Connection Result | Successful |

This validation confirmed the functionality of the configured authentication mechanism and established the foundation for subsequent authorization testing.

![Authenticated Backend Database Connectivity](./372-authenticated-backend-database-connectivity.png)

## 6. Unauthorized Backend Schema Access Prevention

After establishing an authenticated database connection, I evaluated whether the backend login role could directly access protected application schema resources.

The attempted operation was rejected because the login role lacked the necessary schema privileges.

This validation demonstrated the separation between successful database authentication and authorization to access application resources.

| Security Validation | Result |
|---|---|
| Database Authentication | Successful |
| Direct Application Schema Access | Denied |
| Automatic Application Privilege Inheritance | Restricted |
| Unauthorized Application Data Access | Prevented |

The restriction requires the backend to establish the appropriate operational role before accessing authorized database resources.

![Backend Unauthorized Schema Access Denied](./373-backend-unauthorized-schema-access-denied.png)

## 7. Backend Function Execution Privilege Verification

I audited database function execution permissions to evaluate which operations were available to the trusted backend role.

The intended backend authorization workflow requires controlled access to functions responsible for coach identity resolution and transaction-scoped authorization.

| Database Function | Intended Responsibility |
|---|---|
| login_coach | Resolve an authorized coach identity |
| set_coach_context | Establish the transaction-scoped coach context |

Restricting database function execution reduces unnecessary access to internal database operations.

The dedicated backend role provides a controlled mechanism for performing trusted authorization operations while maintaining separation from ordinary application data access.

Additional function privilege verification is documented in the final backend privilege audit.

![Backend Function Execution Privilege Verification](./374-backend-function-execution-privilege-verification.png)

## 8. Backend Role Membership Verification

I evaluated the membership relationship between the backend login account and the trusted backend database role.

The configuration allows the login account to explicitly assume the authorized backend role while restricting automatic privilege inheritance and role administration capabilities.

| Membership Attribute | Configuration |
|---|---|
| Login Role | mi_equipo_backend_login |
| Authorized Role | mi_equipo_backend |
| Explicit Role Assumption | Allowed |
| Automatic Privilege Inheritance | Disabled |
| Role Administration | Disabled |

The controlled membership relationship allows trusted backend operations to be performed within an explicitly established authorization context.

This configuration supports restricted database sessions and reduces unnecessary privilege exposure during ordinary connection establishment.

![Backend Role Membership Verification](./375-backend-role-membership-verification.png)

## 9. Backend Application Role Membership Verification

I additionally configured and verified the relationship between the backend login account and the restricted application database role.

The application role provides access to authorized business operations subject to the previously implemented database privileges and Row-Level Security policies.

| Membership Attribute | Configuration |
|---|---|
| Login Role | mi_equipo_backend_login |
| Authorized Role | mi_equipo_app |
| Explicit Role Assumption | Allowed |
| Automatic Privilege Inheritance | Disabled |
| Role Administration | Disabled |

This configuration enables the backend to transition between trusted authorization operations and restricted application operations.

The application role remains subject to ownership-based access restrictions and database-level authorization policies.

![Backend Application Role Membership Verification](./376-backend-application-role-membership-verification.png)

## Database Role Separation

The backend authentication architecture establishes distinct responsibilities for each database identity.

| Capability | Backend Login | Trusted Backend | Application Role |
|---|---|---|---|
| Establish Backend Database Connection | Yes | No | No |
| Resolve Coach Identity | No direct access | Authorized | Restricted |
| Establish Coach Context | No direct access | Authorized | Restricted |
| Access Application Records | No direct access | Restricted | Subject to RLS |
| Automatically Inherit Operational Roles | No | — | — |
| Assume Database Ownership | Restricted | Restricted | Restricted |
| Superuser Privileges | No | No | No |

The backend login account establishes the database session, while explicitly selected operational roles determine the permissions available during application processing.

## Security Validation Summary

| Security Test | Observed Result | Status |
|---|---|---|
| Dedicated backend login role | Configured | ✅ Passed |
| Administrative privilege restrictions | Restricted | ✅ Passed |
| Connection limit | 10 connections | ✅ Passed |
| Automatic privilege inheritance | Disabled | ✅ Passed |
| Direct login privilege isolation | Restricted | ✅ Passed |
| PostgreSQL authentication rules | Inspected | ✅ Verified |
| SCRAM-SHA-256 authentication | Configured | ✅ Verified |
| Unauthenticated database connection | Rejected | ✅ Passed |
| Authenticated database connection | Successful | ✅ Passed |
| Unauthorized schema access | Denied | ✅ Passed |
| Function execution permissions | Audited | ✅ Verified |
| Trusted backend role membership | Verified | ✅ Passed |
| Application role membership | Verified | ✅ Passed |

## Security Considerations

### Authentication and Authorization Separation

The backend login role establishes the identity responsible for connecting to PostgreSQL.

Additional database permissions are activated through explicitly authorized role transitions.

This separation allows database authentication requirements and application authorization policies to be managed independently.

### Principle of Least Privilege

The backend login account receives limited direct database privileges.

Administrative capabilities remain restricted, and application operations require explicitly authorized role selection.

### Controlled Role Assumption

The database login role is authorized to assume designated operational roles without automatically inheriting their privileges.

This configuration supports transaction-scoped role management and predictable database session behavior.

### Credential Management

Database credentials require protection throughout development and deployment.

Future backend integration will incorporate secure credential storage, restricted access to authentication material and controlled credential rotation procedures.

Authentication credentials must remain excluded from public source control and portfolio evidence.

### Network Security

The backend communicates with PostgreSQL through the internal Docker network.

Database authentication provides an additional security control when network connectivity is available.

Future production deployment will require evaluation of transport encryption, network segmentation and connection monitoring.

### Connection Resource Management

The backend login role has a connection limit of ten simultaneous sessions.

This restriction establishes an initial boundary for database connection consumption.

Future connection pooling will require configuration aligned with this limit and the available PostgreSQL resources.

## Technical Skills Demonstrated

- PostgreSQL database administration.
- Backend database integration.
- SCRAM-SHA-256 authentication.
- PostgreSQL host-based authentication auditing.
- Role-Based Access Control.
- Database login role configuration.
- Database privilege isolation.
- Role membership administration.
- Schema access restrictions.
- Function execution privilege auditing.
- Authentication and authorization separation.
- Docker inter-container communication.
- Positive and negative authentication testing.
- Least privilege implementation.
- Connection resource management.
- Technical security documentation.

## Lessons Learned

During this implementation, I gained practical experience establishing authenticated communication between a containerized backend and a PostgreSQL database.

I learned that successful network connectivity, successful database authentication and authorization to access application records represent separate stages of backend communication.

Testing an unauthenticated connection allowed me to verify that PostgreSQL required valid authentication credentials even when the backend could reach the database service through the internal Docker network.

I also learned how restricted login roles and controlled role membership can separate connection authentication from application privileges.

The NOINHERIT configuration introduced an additional requirement for explicit operational role selection, allowing greater control over the permissions available during database transactions.

Finally, testing unauthorized schema access reinforced the importance of validating effective permissions after successful authentication.

## Outcome

Successfully configured and validated a dedicated backend database authentication architecture within the Mi Equipo development environment.

The FastAPI backend environment established authenticated communication with PostgreSQL using a restricted login role and SCRAM-SHA-256 authentication.

Unauthenticated connection attempts were rejected, direct application schema access remained restricted and controlled membership relationships were established for the trusted backend and application roles.

The implementation establishes the foundation for transaction-scoped role switching, coach authorization, cross-coach data isolation and secure application database access.

Subsequent validation evaluates privilege escalation prevention, authorization context management and database role restoration following transaction completion.

---

[Return to Evidence Directory](../) | [Return to Project Overview](../../)
