# PostgreSQL Authentication and Identity Management

## Overview

This phase focuses on implementing the database-level authentication and identity management infrastructure for the Mi Equipo application.

The architecture separates coach account information from authentication identities, allowing multiple authentication providers to be associated with application accounts while maintaining centralized identity management.

The implementation also introduces identity uniqueness enforcement, restricted access to authentication records, account status validation, automated auditing, and atomic coach registration.

## Objectives

- Establish a centralized authentication identity architecture.
- Separate application profiles from authentication identities.
- Support multiple authentication providers.
- Prevent duplicate authentication identities.
- Restrict unauthorized access to authentication information.
- Validate coach account status during identity resolution.
- Implement atomic coach registration.
- Prevent incomplete account registration.
- Integrate authentication activity with database auditing.

## Technologies Used

- Ubuntu Server
- PostgreSQL
- SQL
- PL/pgSQL
- PostgreSQL Interactive Terminal (psql)
- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Database Functions
- Database Constraints
- Transaction Management
- Automated Database Auditing

---

## 1. Authentication Identity Infrastructure

A dedicated authentication identities table was created to establish the relationship between application accounts and external authentication identities.

Separating authentication identities from coach profiles allows the application to support different authentication providers without requiring separate coach accounts for each login method.

This architecture provides a foundation for future integration with external identity providers.

### Authentication Identities Table Creation

![Authentication Identities Table Creation](./203-postgresql-authentication-identities-table-creation.png)

---

## 2. Authentication Identity Auditing

The authentication identity infrastructure was integrated with the existing database auditing system.

Monitoring changes to authentication identity records provides historical visibility into account-related modifications and supports security investigations.

Authentication identity auditing can assist with identifying:

- Newly registered authentication identities.
- Changes to existing identity relationships.
- Removal of authentication identities.
- Unexpected account modifications.
- Potential unauthorized identity associations.

### Authentication Identity Audit Integration

![Authentication Identity Audit Integration](./204-postgresql-authentication-identity-audit-integration.png)

---

## 3. Duplicate Authentication Identity Prevention

Database uniqueness controls were evaluated to prevent the creation of duplicate authentication identities.

Duplicate identity records could introduce account resolution conflicts, incorrect account associations, and inconsistent authentication behavior.

A controlled negative test was conducted to evaluate the database response when attempting to register an existing authentication identity.

### Duplicate Authentication Identity Rejection

![Duplicate Authentication Identity Rejection](./205-postgresql-duplicate-authentication-identity-rejection.png)

---

## 4. Authentication Identity Access Restrictions

Authentication-related database records require additional protection because they establish relationships between external identities and internal application accounts.

Database access restrictions were evaluated to determine how authentication identity information could be protected from unauthorized access and modification.

### Security Objectives

- Restrict direct access to authentication identity records.
- Prevent unauthorized identity modifications.
- Reduce unnecessary exposure of authentication information.
- Support controlled identity management operations.
- Enforce the principle of least privilege.

### Authentication Identity Access Restrictions

![Authentication Identity Access Restrictions](./206-postgresql-authentication-identity-access-restrictions.png)

---

## 5. Coach Login Identity Resolution

A dedicated PostgreSQL function was developed to resolve authentication identities to their associated coach accounts.

The identity resolution process establishes a database-level mechanism for identifying the application account associated with a previously verified authentication identity.

Centralizing this logic provides a consistent method for resolving coach accounts across supported authentication providers.

### Coach Login Identity Function

![Coach Login Identity Function](./207-postgresql-coach-login-identity-function.png)

---

## 6. Multiple Authentication Provider Support

The identity management architecture was evaluated using multiple authentication provider identities.

Supporting multiple providers allows an application account to be associated with different authentication methods while maintaining a centralized coach profile.

This architecture provides a foundation for future integration with authentication services such as:

- Sign in with Apple.
- Google Sign-In.
- Other supported external identity providers.

External provider authentication and token verification are handled separately from database identity resolution.

### Multiple Provider Login Verification

![Multiple Provider Coach Login Verification](./208-postgresql-multi-provider-coach-login-verification.png)

---

## 7. Deactivated Account Login Prevention

Account status validation was evaluated to determine how the identity resolution function handles deactivated coach accounts.

A previously registered authentication identity should not automatically provide access to an account that has been administratively deactivated.

This security control supports account lifecycle management and access revocation.

### Security Objectives

- Prevent access through deactivated coach accounts.
- Enforce account status during identity resolution.
- Support administrative account suspension.
- Reduce the risk of continued access following deactivation.
- Maintain consistent account status enforcement.

### Deactivated Coach Login Rejection

![Deactivated Coach Login Rejection](./209-postgresql-deactivated-coach-login-rejection.png)

---

## 8. Atomic Coach Registration

A dedicated PostgreSQL registration function was developed to manage the creation of coach accounts and their associated authentication identities within a controlled operation.

Atomic registration ensures that related database operations succeed together or are rolled back together when an error occurs.

This approach helps prevent incomplete registrations and inconsistent relationships between authentication identities and application accounts.

### Registration Workflow

1. Receive the required registration information.
2. Validate the supplied identity information.
3. Create the coach account.
4. Associate the authentication identity with the coach.
5. Complete the registration operation.
6. Roll back related changes if registration fails.

### Atomic Coach Registration Function

![Atomic Coach Registration Function](./210-postgresql-atomic-coach-registration-function.png)

---

## 9. Automated Coach Registration Testing

The registration function was evaluated using controlled test information to simulate the creation of a new application account.

The objective was to evaluate whether coach account creation and authentication identity association could be completed through a centralized database operation.

### Automatic Coach Registration Test

![Automatic Coach Registration Test](./211-postgresql-automatic-coach-registration-test.png)

---

## 10. Duplicate Registration Prevention

A controlled negative test was conducted to evaluate the registration function when presented with an authentication identity that was already registered.

Preventing duplicate registration helps protect existing account associations and maintain consistent identity relationships.

The testing process also evaluated how registration errors affected related database operations.

### Duplicate Registration Rejection

![Atomic Registration Duplicate Identity Rejection](./212-postgresql-atomic-registration-duplicate-identity-rejection.png)

---

## 11. Atomic Registration Rollback Verification

Transaction rollback behavior was evaluated following registration testing.

The objective was to determine whether unsuccessful registration operations could leave incomplete coach accounts or inconsistent authentication identity relationships.

Atomic transaction handling supports database consistency by preventing partial completion of related registration operations.

### Registration Rollback Verification

![Atomic Registration Rollback Verification](./213-postgresql-atomic-registration-rollback-verification.png)

---

## Authentication Validation Matrix

| Test Scenario | Expected Behavior | Evidence |
|---|---|---|
| Authentication identity table creation | Establish centralized identity storage | 203 |
| Authentication audit integration | Record identity-related modifications | 204 |
| Duplicate authentication identity | Reject duplicate identity | 205 |
| Unauthorized identity access | Restrict unauthorized operations | 206 |
| Coach identity resolution | Identify the associated coach account | 207 |
| Multiple authentication providers | Resolve supported identities to associated accounts | 208 |
| Deactivated coach account | Reject access to inactive account | 209 |
| Atomic registration function | Establish controlled account registration | 210 |
| Valid coach registration | Create related account and identity records | 211 |
| Duplicate registration | Reject existing authentication identity | 212 |
| Registration rollback | Prevent incomplete registration records | 213 |

---

## Authentication Architecture

The application architecture separates identity verification, identity resolution, and resource authorization into distinct responsibilities.

| Component | Responsibility |
|---|---|
| External Identity Provider | Verify the user's identity |
| Application Backend | Validate authentication tokens and manage trusted requests |
| Authentication Identities Table | Associate external identities with internal accounts |
| Coach Identity Function | Resolve verified identities to coach accounts |
| Coaches Table | Maintain application account information |
| Account Status Validation | Restrict access to deactivated accounts |
| Authorization Policies | Determine accessible application resources |
| Audit Infrastructure | Record monitored identity-related modifications |

This separation supports a modular security architecture and provides a foundation for integrating external authentication services.

---

## Cybersecurity Relevance

### Identity and Access Management (IAM)

The authentication infrastructure establishes centralized management of relationships between authentication identities and application accounts.

### Account Lifecycle Management

Account registration, identity association, and account deactivation support the management of user access throughout the account lifecycle.

### Authentication Integrity

Identity uniqueness enforcement helps prevent conflicting identity associations and duplicate registrations.

### Access Revocation

Account status validation supports the restriction of access to deactivated accounts during identity resolution.

### Principle of Least Privilege

Restricting direct access to authentication records reduces unnecessary exposure of identity-related information.

### Defense in Depth

Combining database constraints, controlled functions, access restrictions, and automated auditing establishes multiple layers of protection.

### Transactional Integrity

Atomic registration protects database consistency by preventing incomplete account creation when related operations fail.

### Security Auditing

Monitoring authentication identity modifications provides historical information that can support incident investigations and administrative reviews.

---

## Security Considerations

The following security principles were addressed during this implementation phase.

- Centralized identity management.
- Separation of authentication identities and application profiles.
- Authentication identity uniqueness.
- Restricted authentication record access.
- Account status enforcement.
- Controlled identity resolution.
- Atomic account registration.
- Duplicate account prevention.
- Automated identity auditing.
- Transaction rollback and recovery.

Additional security controls required for future application integration include:

- External identity provider integration.
- Authentication token signature verification.
- Token expiration and audience validation.
- Secure session management.
- Session revocation.
- Authentication rate limiting.
- Secure account linking and recovery.
- Protected authorization context management.
- Dynamic Row-Level Security policies.

---

## Technical Skills Demonstrated

- PostgreSQL administration
- SQL development
- PL/pgSQL programming
- Identity and Access Management (IAM)
- Authentication architecture
- Account lifecycle management
- Database function development
- Authentication identity resolution
- Role-based access control
- Database constraint implementation
- Duplicate record prevention
- Database auditing
- Transaction management
- Atomic transaction processing
- Input validation
- Negative security testing
- Error handling
- Database rollback and recovery
- Technical documentation

---

## Outcome

This phase established the database-level authentication identity management infrastructure for Mi Equipo.

The implementation addressed multiple authentication provider support, identity uniqueness enforcement, account status validation, restricted authentication record access, automated auditing, and atomic coach registration.

The resulting architecture provides a foundation for integrating external authentication providers and implementing protected coach authorization contexts.

Live external authentication, token verification, session management, and complete application-level authorization remain subsequent development objectives.
