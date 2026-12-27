# Team Management Security

## Overview

This section documents the implementation and validation of database-level security controls for team management within Mi Equipo, an iOS financial management application designed for soccer coaches.

Following the implementation of authentication and authorization controls, I configured and tested PostgreSQL Row-Level Security (RLS) policies and database privileges to support multiple teams per coach while maintaining strict ownership boundaries.

The validation process covered authorized team creation, team information updates, activation and deactivation, ownership protection, cross-coach data isolation and unauthenticated access prevention.

## Objectives

- Support multiple soccer teams under a single coach account.
- Enforce team ownership at the database level.
- Prevent unauthorized team creation.
- Allow authorized coaches to manage their own teams.
- Protect ownership identifiers against unauthorized modification.
- Prevent cross-coach data exposure and modification.
- Validate default-deny behavior without an authenticated coach context.
- Maintain data integrity throughout security testing.

## Technologies and Database Concepts

| Technology or Concept | Purpose |
|---|---|
| Ubuntu Server | Database hosting environment |
| Docker | Containerized database deployment |
| PostgreSQL 18 | Relational database management |
| SQL | Database administration and security validation |
| Row-Level Security (RLS) | Record-level access restrictions |
| Role-Based Access Control (RBAC) | Application privilege management |
| Column-Level Privileges | Protection of sensitive database attributes |
| Transaction Management | Controlled security testing |
| Savepoints | Recovery from expected authorization failures |
| Principle of Least Privilege | Restriction of unnecessary permissions |

## 1. Authorized Multiple Team Creation

I validated that an authenticated coach could create multiple soccer teams under the same account.

Two teams were successfully registered under coach ID 17, each with an independent team identifier, category and active status.

This functionality supports coaches responsible for managing multiple teams across different age categories.

| Team ID | Coach ID | Team Name | Category | Status |
|---|---|---|---|---|
| 4 | 17 | Leones FC | U-12 | Active |
| 5 | 17 | Tigres FC | U-15 | Active |

![Authorized Multiple Team Creation](./242-postgresql-authorized-multiple-team-creation.png)

## 2. Unauthorized Team Creation Prevention

I attempted to create a team belonging to coach ID 18 while operating under the authenticated context of coach ID 17.

PostgreSQL rejected the operation because the proposed record violated the Row-Level Security policy configured for the teams table.

This test confirmed that the application role could not create teams on behalf of another coach through the tested operation.

![Unauthorized Team Creation Prevention](./243-postgresql-unauthorized-team-creation-prevention.png)

## 3. Team Update, Deactivation and Reactivation

I validated that an authorized coach could modify permitted team information and manage the operational status of an existing team.

The validation included the following operations.

- Updating the team name.
- Modifying the team category.
- Deactivating an existing team.
- Reactivating the same team.
- Preserving the original team identifier and ownership.

The team was successfully updated to Leones Academy FC under the U-13 category.

Both deactivation and reactivation completed successfully while maintaining the original ownership relationship.

The changes were rolled back after validation to preserve the original testing data.

![Team Update Deactivation and Reactivation Validation](./244-postgresql-team-update-deactivation-reactivation-validation.png)

## 4. Team Ownership Transfer Prevention

I attempted to modify the ownership identifier of an existing team and transfer it from coach ID 17 to coach ID 18.

Although the authenticated coach owned the team, the application role lacked permission to modify its ownership identifier.

PostgreSQL rejected the operation with a permission-denied error.

This validation demonstrated how restricted update privileges protect sensitive ownership attributes while allowing coaches to manage permitted team information.

![Team Ownership Transfer Prevention](./245-postgresql-team-ownership-transfer-prevention.png)

## 5. Cross-Coach Team Isolation

I established a separate authorization context for coach ID 18 to validate data isolation between independent coach accounts.

The database returned only the teams associated with the authenticated coach.

| Team ID | Coach ID | Team Name | Category |
|---|---|---|---|
| 7 | 18 | Águilas FC | U-12 |
| 8 | 18 | Halcones FC | U-17 |

An additional validation confirmed that zero unauthorized teams were visible to coach ID 18.

This demonstrated the effectiveness of Row-Level Security in restricting team visibility according to the active coach context.

![Cross-Coach Team Isolation Validation](./246-postgresql-cross-coach-team-isolation-validation.png)

## 6. Cross-Coach Team Update Prevention

I attempted to modify a team belonging to another coach while operating under the authorization context of coach ID 18.

The Row-Level Security policy prevented the unauthorized record from being available to the update operation.

PostgreSQL reported zero affected rows.

This behavior demonstrated that knowledge of an existing team identifier was insufficient to modify a record belonging to another coach.

![Cross-Coach Team Update Prevention](./247-postgresql-cross-coach-team-update-prevention.png)

## 7. Unauthenticated Team Access Prevention

I tested the application database role without establishing an authenticated coach context.

Row-Level Security remained active throughout the validation.

The database produced the following results.

- Zero visible teams.
- Zero modified records.
- Rejection of unauthorized team creation.
- Preservation of existing team records.

This validation confirmed default-deny behavior for the tested team management operations when the authorization context was absent.

![Unauthenticated Team Access Prevention](./248-postgresql-unauthenticated-team-access-prevention.png)

## Security Validation Summary

| Security Test | Observed Result | Status |
|---|---|---|
| Authorized multiple team creation | Two teams created successfully | ✅ Passed |
| Unauthorized team creation | RLS policy rejected the operation | ✅ Passed |
| Authorized team information update | Permitted attributes updated | ✅ Passed |
| Team deactivation | Team successfully deactivated | ✅ Passed |
| Team reactivation | Team successfully reactivated | ✅ Passed |
| Unauthorized ownership transfer | Permission denied | ✅ Passed |
| Cross-coach team visibility | Zero unauthorized teams visible | ✅ Passed |
| Cross-coach team modification | Zero affected rows | ✅ Passed |
| Unauthenticated team visibility | Zero visible teams | ✅ Passed |
| Unauthenticated team modification | Zero affected rows | ✅ Passed |
| Unauthenticated team creation | RLS policy rejected the operation | ✅ Passed |

## Security Considerations

The team management security model incorporates multiple layers of database access control.

### Record-Level Isolation

Row-Level Security restricts team visibility and modification according to the authenticated coach context.

### Ownership Protection

Restricted database privileges prevent the application role from directly modifying protected ownership identifiers.

### Least Privilege

The application role receives the permissions required to perform authorized team management operations while maintaining restrictions on sensitive attributes.

### Default-Deny Access

The absence of a valid coach authorization context prevents access to team records through the tested application role.

### Defense in Depth

Database-level authorization provides an additional security boundary for future backend and application integration.

## Technical Skills Demonstrated

- PostgreSQL database administration.
- Row-Level Security implementation and validation.
- Role-Based Access Control.
- Column-level privilege management.
- Multi-tenant data isolation.
- Database authorization testing.
- Unauthorized access prevention.
- Ownership integrity protection.
- Transaction and savepoint management.
- Negative security testing.
- Least privilege enforcement.
- Security documentation and evidence collection.

## Lessons Learned

During this implementation, I gained practical experience combining Row-Level Security policies with database privileges to protect records belonging to independent application users.

I learned how PostgreSQL handles different authorization failures depending on the operation being performed. Unauthorized insertions can produce explicit policy violations, restricted column modifications can produce permission-denied errors, and unauthorized updates can return zero affected rows.

I also learned the importance of testing legitimate operations alongside unauthorized access attempts. Security controls must preserve the intended functionality of the application while preventing unauthorized access and modification.

Transaction management and savepoints allowed me to evaluate these controls in a controlled environment while preserving existing testing data.

## Outcome

Successfully implemented and validated database-level team management security controls supporting multiple teams per coach.

The completed validation demonstrated that authorized coaches could create and manage their own teams while the tested security controls prevented unauthorized ownership changes, cross-coach access and operations without an authenticated coach context.

These controls establish a foundation for player management, team memberships and financial record isolation.

The validation was performed within the PostgreSQL development environment. End-to-end authorization testing will continue during backend and iOS application integration.

---

[Return to Evidence Directory](../) | [Return to Project Overview](../../)
