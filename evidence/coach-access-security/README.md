# Coach Access Control and Authorization Validation

## Overview

This section documents the implementation and validation of coach-level access controls within Mi Equipo, an iOS financial management application designed for soccer coaches.

Following the implementation of PostgreSQL authentication infrastructure and database authorization mechanisms, I performed a series of security assessments to verify application privileges, role membership, Row-Level Security (RLS), transaction-scoped authorization and coach profile isolation.

The objective was to establish a secure foundation for a multi-tenant application in which individual coaches can access and manage their own information while remaining restricted from accessing or modifying another coach's records.

## Objectives

- Audit existing PostgreSQL application privileges.
- Verify database role memberships and privilege separation.
- Inspect Row-Level Security configurations.
- Validate default-deny authorization behavior.
- Verify coach registration and identity management.
- Prevent duplicate coach registrations.
- Validate transaction-scoped authorization.
- Verify automatic authorization context cleanup.
- Prevent unauthorized authentication context replacement.
- Enforce coach profile isolation.
- Restrict modifications to protected database columns.
- Validate authorized and unauthorized database operations.

## Technologies and Database Concepts

| Technology or Concept | Purpose |
|---|---|
| PostgreSQL 18 | Relational database management |
| Ubuntu Server | Database hosting environment |
| Docker | Containerized database deployment |
| SQL | Database administration and security validation |
| PL/pgSQL | Database authorization functions |
| Role-Based Access Control (RBAC) | Database privilege separation |
| Row-Level Security (RLS) | Record-level access restrictions |
| Column-Level Privileges | Protection of sensitive database fields |
| Transaction Management | Authorization lifecycle management |
| Deferred Triggers | Transaction-related cleanup |
| Data Integrity Constraints | Prevention of inconsistent records |
| Principle of Least Privilege | Restriction of unnecessary permissions |

---

## 1. Application Privilege Audit

Before implementing additional authorization controls, I reviewed the existing privileges assigned to the restricted application role.

This assessment established a baseline for identifying excessive permissions and determining which database operations were available to the application.

### Security Objectives

- Identify existing application permissions.
- Verify restricted database access.
- Establish a baseline for privilege hardening.
- Identify potential authorization weaknesses.

![PostgreSQL Application Privilege Audit](./228-postgresql-application-privilege-audit.png)

---

## 2. Database Role Membership Audit

I inspected PostgreSQL role memberships to evaluate privilege inheritance and verify the separation of administrative and application responsibilities.

Role membership is an important consideration because inherited permissions can introduce additional access beyond privileges granted directly to an application role.

### Security Objectives

- Review database role relationships.
- Identify inherited privileges.
- Evaluate administrative privilege separation.
- Reduce the risk of unintended privilege escalation.

![PostgreSQL Role Membership Audit](./229-postgresql-role-membership-audit.png)

---

## 3. Row-Level Security Configuration Audit

I reviewed the Row-Level Security configuration of the application database to determine which tables were protected by row-level access restrictions.

This audit established the existing security configuration before performing authorization tests against application records.

![PostgreSQL Row-Level Security Audit](./230-postgresql-row-level-security-audit.png)

---

## 4. Default-Deny Authorization Validation

I tested the behavior of Row-Level Security when the restricted application role attempted to retrieve records without an established coach authorization context.

The objective was to verify that missing authorization information prevented access to protected records.

### Security Principle

Default-deny authorization reduces the risk of unintended data exposure when an application request lacks the required authorization context.

![PostgreSQL RLS Default Deny Validation](./231-postgresql-rls-default-deny-validation.png)

---

## 5. Coach Registration and Identity Validation

I validated the coach registration process and the creation of database records associated with coach identities.

This established the test identities required for subsequent ownership verification and multi-tenant authorization testing.

### Validation Objectives

- Verify coach identity registration.
- Confirm the creation of associated database records.
- Establish test identities for authorization testing.
- Maintain consistent relationships between identities and coach profiles.

![PostgreSQL Coach Registration Identity Validation](./232-postgresql-coach-registration-identity-validation.png)

---

## 6. Row-Level Security Validation with Populated Data

After creating test records, I repeated the Row-Level Security validation against a populated database.

Testing with existing records was important because a query returning zero results against an empty table would provide limited evidence of effective access restrictions.

This assessment helped distinguish successful authorization enforcement from the absence of stored data.

![PostgreSQL RLS Populated Data Access Validation](./233-postgresql-rls-populated-data-access-validation.png)

---

## 7. Duplicate Coach Registration Prevention

I tested the registration workflow using an identity that had already been registered.

The purpose of this test was to verify that duplicate registrations were prevented and that existing identity relationships remained consistent.

### Risks Addressed

- Duplicate user accounts.
- Conflicting identity relationships.
- Inconsistent coach ownership.
- Duplicate application records.
- Ambiguous authorization decisions.

![PostgreSQL Duplicate Registration Prevention](./234-postgresql-duplicate-registration-prevention.png)

---

## 8. Transaction-Scoped Authorization Validation

I validated the use of transaction-scoped authorization to associate database operations with a specific coach identity.

The authorization context was designed to remain associated with the active database transaction and provide the identity information required by ownership-based access policies.

### Security Objectives

- Establish authorization within a database transaction.
- Associate application operations with the intended coach.
- Restrict authorization context lifetime.
- Reduce the risk of identity information carrying over between transactions.

![PostgreSQL Transaction Scoped Authorization Validation](./235-postgresql-transaction-scoped-authorization-validation.png)

---

## 9. Deferred Authorization Context Cleanup

I validated the automatic cleanup mechanism responsible for removing transaction-related authorization information.

Authorization cleanup is particularly important for future backend environments that reuse database connections across multiple application requests.

### Risks Addressed

- Stale authorization contexts.
- Unintended identity persistence.
- Cross-user authorization contamination.
- Unauthorized access through reused database connections.

![PostgreSQL Deferred Authorization Cleanup Validation](./236-postgresql-deferred-authorization-cleanup-validation.png)

---

## 10. Authorization Context Replacement Prevention

I tested whether an established coach authorization context could be replaced with another coach's identity during the same transaction.

This assessment evaluated the protection of the authorization mechanism itself.

Maintaining authorization context integrity is essential because ownership-based Row-Level Security policies depend on the identity associated with the active transaction.

### Security Objectives

- Prevent unauthorized identity replacement.
- Maintain consistent authorization throughout a transaction.
- Protect ownership-based access decisions.
- Reduce the risk of horizontal privilege escalation.

![PostgreSQL Authorization Context Replacement Prevention](./237-postgresql-authorization-context-replacement-prevention.png)

---

## 11. Coach Profile Isolation

I validated that coach profile visibility was restricted according to the established authorization context.

The restricted application role was used to evaluate whether Row-Level Security automatically limited the records available to the authorized coach.

This test demonstrated the application of database-level tenant isolation within a shared relational database.

![PostgreSQL RLS Coach Profile Isolation Validation](./238-postgresql-rls-coach-profile-isolation-validation.png)

---

## 12. Authorized Coach Profile Modification

I performed an authorized profile update to verify that legitimate application functionality remained available after implementing access restrictions.

Positive authorization testing was necessary to confirm that the security configuration supported permitted operations while maintaining ownership boundaries.

### Validation Objectives

- Verify authorized profile modifications.
- Confirm appropriate update permissions.
- Maintain coach ownership restrictions.
- Preserve legitimate application functionality.

![PostgreSQL Authorized Profile Update Validation](./239-postgresql-authorized-profile-update-validation.png)

---

## 13. Cross-Coach Profile Modification Prevention

I attempted to modify a profile belonging to a different coach while operating under a restricted authorization context.

This test evaluated whether the database prevented unauthorized modifications across ownership boundaries.

### Security Risks Addressed

- Horizontal privilege escalation.
- Unauthorized profile modification.
- Cross-tenant data manipulation.
- Broken Object Level Authorization (BOLA).

![PostgreSQL Cross Coach Update Prevention](./240-postgresql-cross-coach-update-prevention.png)

---

## 14. Protected Column Modification Prevention

I validated column-level privilege restrictions by attempting to modify protected coach profile fields.

This assessment demonstrated the importance of controlling individual field permissions in addition to restricting access to entire database records.

A coach may be authorized to modify certain profile information while remaining restricted from modifying system-managed or security-sensitive fields.

### Security Controls

- Column-level update restrictions.
- Protection of system-managed information.
- Separation of authorized and restricted profile fields.
- Enforcement of least-privilege database access.

![PostgreSQL Protected Column Update Prevention](./241-postgresql-protected-column-update-prevention.png)

---

## Security Validation Summary

| Security Control | Validation Result |
|---|---|
| Application privilege inspection | Completed |
| Database role membership inspection | Completed |
| Row-Level Security configuration audit | Completed |
| Default-deny authorization | Validated |
| Coach identity registration | Validated |
| Populated database access restrictions | Validated |
| Duplicate registration prevention | Validated |
| Transaction-scoped authorization | Validated |
| Deferred authorization cleanup | Validated |
| Authorization context replacement prevention | Validated |
| Coach profile isolation | Validated |
| Authorized profile modification | Validated |
| Cross-coach modification prevention | Validated |
| Protected column enforcement | Validated |

## Security Principles Applied

### Principle of Least Privilege

I reviewed and restricted database permissions to limit application access to the operations required for its intended functionality.

### Defense in Depth

I combined database roles, Row-Level Security, authorization functions, transaction management and column-level permissions to establish multiple layers of protection.

### Default-Deny Authorization

I validated access restrictions under missing authorization contexts to reduce the risk of unintended record disclosure.

### Multi-Tenant Data Isolation

I implemented ownership-based access controls to separate coach information within a shared database environment.

### Horizontal Privilege Escalation Prevention

I tested unauthorized attempts to access or modify records associated with another coach.

### Authorization Context Integrity

I validated transaction-scoped identity management, context replacement restrictions and authorization cleanup mechanisms.

### Data Integrity

I tested duplicate registration prevention and protected field restrictions to maintain consistent application records.

---

## Technical Skills Demonstrated

- PostgreSQL administration
- SQL security auditing
- Database role management
- Role-Based Access Control
- Row-Level Security implementation
- Column-level privilege management
- Transaction-scoped authorization
- Deferred trigger validation
- Identity and Access Management (IAM)
- Multi-tenant database security
- Positive and negative authorization testing
- Horizontal privilege escalation prevention
- Data integrity validation
- Secure database architecture
- Technical documentation

---

## Lessons Learned

Throughout this implementation, I developed a deeper understanding of the relationship between authentication, authorization and database security.

I learned that establishing a valid user identity is only one component of application security. Database operations must also be restricted according to ownership, assigned privileges and the specific actions a user is authorized to perform.

I also gained practical experience evaluating how transaction-scoped authorization can help prevent identity information from persisting between database transactions.

Testing both authorized and unauthorized operations helped me verify that security restrictions preserved legitimate application functionality while preventing unauthorized access.

---

## Security Considerations

All validation activities were performed in a controlled development environment using simulated application identities and test records.

The database authorization mechanisms demonstrated in this section establish a foundation for future backend authentication integration.

Additional validation will be required when implementing external identity providers, backend request authorization, database connection pooling and production deployment.

---

## Outcome

I established and validated a database-level authorization foundation for managing coach identities and protecting coach profile information within Mi Equipo.

The implemented controls support transaction-scoped authorization, ownership-based record isolation, restricted profile modifications and protected database fields.

This implementation provides the foundation for extending ownership-based security controls to teams, players, memberships, financial obligations, payments and electronic receipts.

---

[Return to Evidence Directory](../) | [Return to Project Overview](../../)
