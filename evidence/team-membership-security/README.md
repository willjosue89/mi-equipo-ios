
# Team Membership Security

## Overview

This section documents the implementation and validation of database-level security controls for team membership management within Mi Equipo, an iOS financial management application designed for soccer coaches.

Following the implementation of player management security, I extended the database authorization model to manage relationships between coaches, teams and players throughout the membership lifecycle.

The implementation combines PostgreSQL Row-Level Security (RLS), uniqueness constraints, restricted database privileges and historical record protection to maintain accurate team rosters and prevent unauthorized membership modifications.

## Objectives

- Support authorized player registration within existing teams.
- Prevent duplicate active team memberships.
- Enforce unique jersey numbers among active team members.
- Support jersey number reuse following player departure.
- Preserve historical membership information.
- Prevent unauthorized modification of historical records.
- Enforce cross-coach membership isolation.
- Prevent inactive player registration.
- Restrict unauthorized membership transfers.
- Validate default-deny behavior without an authenticated coach context.

## Technologies and Database Concepts

| Technology or Concept | Purpose |
|---|---|
| Ubuntu Server | Database hosting environment |
| Docker | Containerized database deployment |
| PostgreSQL 18 | Relational database management |
| SQL | Database administration and security testing |
| Row-Level Security (RLS) | Membership access restrictions |
| Role-Based Access Control (RBAC) | Application privilege management |
| Unique Constraints | Duplicate record prevention |
| Composite Foreign Keys | Ownership relationship enforcement |
| Column-Level Privileges | Protected attribute restrictions |
| Transaction Management | Controlled security validation |
| Savepoints | Recovery from expected validation failures |
| Historical Data Preservation | Maintenance of previous membership records |
| Principle of Least Privilege | Restriction of unnecessary database permissions |

## 1. Authorized Team Membership Registration

I established an authenticated authorization context for coach ID 18 and registered two existing players under team ID 7.

Each membership was assigned an independent membership identifier, jersey number and playing position.

| Membership ID | Coach ID | Team ID | Player ID | Jersey Number | Position |
|---|---|---|---|---|---|
| 9 | 18 | 7 | 6 | 1 | Portero |
| 10 | 18 | 7 | 7 | 4 | Defensa |

Both membership records were successfully created.

This validation confirmed that legitimate team roster management remained functional under the configured database authorization controls.

![Authorized Team Membership Registration](./259-postgresql-authorized-team-membership-registration.png)

## 2. Duplicate Active Membership Prevention

I attempted to register an existing active player within the same team using a different jersey number.

PostgreSQL rejected the operation through the `memberships_active_unique` constraint.

The validation demonstrated that changing the jersey number was insufficient to create a duplicate active membership for the same player and team.

This control helps maintain accurate roster information and prevents duplicate membership records from affecting subsequent financial operations.

![Duplicate Active Membership Prevention](./260-postgresql-duplicate-active-membership-prevention.png)

## 3. Duplicate Jersey Number Prevention

I attempted to assign jersey number 1 to a second active player within the same team.

The jersey number was already assigned to another active membership.

PostgreSQL rejected the operation through the `memberships_jersey_unique` constraint.

This validation confirmed that active team members could not simultaneously use the same jersey number within the tested team.

![Duplicate Jersey Number Prevention](./261-postgresql-duplicate-jersey-number-prevention.png)

## 4. Membership Departure and Jersey Number Reuse

I validated the membership departure process by recording a player's departure from an existing team.

After the original membership became inactive, I reassigned its jersey number to another active team member.

| Membership ID | Player ID | Jersey Number | Membership Status |
|---|---|---|---|
| 9 | 6 | 1 | Inactive |
| 10 | 7 | 1 | Active |

The database successfully preserved both membership records while allowing the jersey number to be reused.

This functionality supports normal team roster changes while maintaining historical membership information for future reporting and financial reconciliation.

![Membership Departure and Jersey Reuse Validation](./262-postgresql-membership-departure-jersey-reuse-validation.png)

## 5. Historical Membership Modification Prevention

I tested the application role's ability to modify an existing historical membership record after the player's departure.

The validation included attempts to modify membership information and change the recorded departure status.

Both operations returned zero affected rows.

| Validation | Result |
|---|---|
| Historical membership attribute modification | Zero affected rows |
| Historical membership departure modification | Zero affected rows |

This behavior demonstrated that the tested historical membership records were protected against direct modification through the application role.

Preserving historical memberships supports reliable recordkeeping and maintains the relationships required for historical financial reporting.

![Historical Membership Modification Prevention](./263-postgresql-historical-membership-modification-prevention.png)

## 6. Cross-Coach Membership Isolation

I established an authorization context for coach ID 18 and evaluated access to membership records belonging to another coach.

The database returned zero unauthorized memberships.

An additional attempt to modify another coach's membership record also returned zero affected rows.

| Security Validation | Result |
|---|---|
| Unauthorized membership visibility | 0 |
| Unauthorized membership modification | 0 |

Row-Level Security successfully restricted cross-coach access during the tested operations.

This validation demonstrated that knowledge of membership identifiers was insufficient to retrieve or modify another coach's membership records.

![Cross-Coach Membership Isolation Validation](./264-postgresql-cross-coach-membership-isolation-validation.png)

## 7. Inactive Player Registration Prevention

I temporarily deactivated an existing player and attempted to create a new team membership for that player.

The database successfully updated the player's active status before evaluating the membership registration attempt.

PostgreSQL subsequently rejected the proposed membership through the Row-Level Security policy configured for the team memberships table.

This validation demonstrated that membership registration was subject to player eligibility requirements in addition to ownership verification.

The test was rolled back to preserve the original player information.

![Inactive Player Registration Prevention](./265-postgresql-inactive-player-registration-prevention.png)

## 8. Unauthorized Membership Transfer Prevention

I attempted to directly transfer an existing membership by modifying its protected relationship attributes.

Although the authenticated coach had access to the membership record, the application role lacked the required modification privileges.

PostgreSQL rejected the operation with a permission-denied error.

This restriction protects the original relationships between players, teams and membership records.

Maintaining these relationships helps preserve historical accuracy and reduces the risk of associating existing financial records with an incorrect team or player.

![Membership Transfer Prevention](./266-postgresql-membership-transfer-prevention.png)

## 9. Unauthenticated Membership Access Prevention

I tested the application database role without establishing an authenticated coach authorization context.

Row-Level Security remained active throughout the validation.

The database produced the following results.

| Operation | Result |
|---|---|
| Membership record retrieval | Zero visible records |
| Membership modification | Zero affected rows |
| Membership registration | Rejected by RLS policy |

The application role was unable to retrieve, modify or create team membership records through the tested operations without a valid coach context.

This validation confirmed default-deny behavior for unauthenticated membership management operations.

![Unauthenticated Membership Access Prevention](./267-postgresql-unauthenticated-membership-access-prevention.png)

## Security Validation Summary

| Security Test | Observed Result | Status |
|---|---|---|
| Authorized membership registration | Two memberships created | ✅ Passed |
| Duplicate active membership | Unique constraint violation | ✅ Passed |
| Duplicate active jersey number | Unique constraint violation | ✅ Passed |
| Player departure | Membership successfully deactivated | ✅ Passed |
| Jersey number reuse | Successfully reassigned | ✅ Passed |
| Historical membership preservation | Previous record retained | ✅ Passed |
| Historical attribute modification | Zero affected rows | ✅ Passed |
| Historical departure modification | Zero affected rows | ✅ Passed |
| Cross-coach membership visibility | Zero unauthorized records | ✅ Passed |
| Cross-coach membership modification | Zero affected rows | ✅ Passed |
| Inactive player registration | RLS policy rejected the operation | ✅ Passed |
| Direct membership transfer | Permission denied | ✅ Passed |
| Unauthenticated membership visibility | Zero visible records | ✅ Passed |
| Unauthenticated membership modification | Zero affected rows | ✅ Passed |
| Unauthenticated membership registration | RLS policy rejected the operation | ✅ Passed |

## Security Considerations

### Membership Lifecycle Management

The database supports the creation and termination of team memberships while preserving historical relationships.

This approach allows coaches to maintain current team rosters without removing previous participation records.

### Duplicate Record Prevention

Database uniqueness enforcement prevents duplicate active memberships and conflicting jersey number assignments.

These controls help maintain accurate roster information and reduce inconsistencies in subsequent financial processing.

### Historical Data Integrity

Historical memberships retain information about previous player participation.

Restricting direct modification of these records supports accurate reporting, financial traceability and membership history.

### Cross-Coach Data Isolation

Row-Level Security restricts membership visibility and modification according to the authenticated coach context.

This control supports independent coach accounts operating within a shared database infrastructure.

### Player Eligibility Enforcement

Membership registration is subject to player eligibility requirements.

The inactive player validation demonstrated that the database rejected the registration attempt when the referenced player was inactive.

### Ownership and Relationship Protection

Restricted database privileges protect membership relationships against direct reassignment.

These restrictions help preserve the integrity of relationships between coaches, teams, players and financial records.

### Defense in Depth

The membership security model combines several complementary database controls.

- Row-Level Security policies.
- Role-based database privileges.
- Composite ownership constraints.
- Active membership uniqueness enforcement.
- Jersey number uniqueness enforcement.
- Protected relationship attributes.
- Historical record preservation.
- Transaction-scoped authorization.

## Technical Skills Demonstrated

- PostgreSQL database administration.
- Relational database design.
- Membership lifecycle management.
- Row-Level Security implementation and validation.
- Role-Based Access Control.
- Composite foreign key enforcement.
- Database uniqueness enforcement.
- Historical data preservation.
- Business rule enforcement.
- Multi-tenant data isolation.
- Unauthorized modification prevention.
- Transaction and savepoint management.
- Negative security testing.
- Least privilege enforcement.
- Defense-in-depth implementation.
- Technical documentation and evidence collection.

## Lessons Learned

During this implementation, I gained practical experience designing database controls that accommodate changing team rosters while preserving historical information.

I learned how uniqueness enforcement can support business requirements that depend on the current status of a record. A jersey number must remain unique among active team members while still being available for reassignment after a player leaves the team.

I also developed a stronger understanding of the importance of preserving historical relationships within relational databases. Directly modifying or removing previous memberships could affect financial reporting, payment history and the accuracy of previously recorded transactions.

Testing duplicate records, inactive players, unauthorized transfers and cross-coach access demonstrated how database constraints and authorization policies work together to maintain data integrity.

The validation process reinforced the importance of implementing business rules and security restrictions directly within the database alongside future application-level controls.

## Outcome

Successfully implemented and validated database-level team membership security controls within the Mi Equipo development environment.

The completed validation demonstrated that authorized coaches could register eligible players, manage team memberships and reuse available jersey numbers while preserving historical membership records.

The tested controls prevented duplicate active memberships, conflicting jersey assignments, unauthorized membership transfers, cross-coach access and membership operations without an authenticated coach context.

This implementation establishes a foundation for membership-based financial obligations, payment processing, electronic receipts and financial reconciliation.

End-to-end authorization testing will continue during backend and iOS application integration.

---

[Return to Evidence Directory](../) | [Return to Project Overview](../../)
