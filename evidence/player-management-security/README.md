# Player Management Security

## Overview

This section documents the implementation and validation of database-level security controls for player management within Mi Equipo, an iOS financial management application designed for soccer coaches.

Following the implementation of team management security, I extended the database authorization model to protect player records, enforce ownership relationships and prevent unauthorized access to personal information.

The implementation combines PostgreSQL Row-Level Security (RLS), composite foreign key constraints, column-level privileges and transaction-scoped authorization to maintain data integrity and privacy across independent coach accounts.

## Objectives

- Establish secure ownership relationships between coaches, teams and players.
- Enforce referential integrity using composite foreign key constraints.
- Prevent unauthorized player and team membership associations.
- Support authorized player registration and profile management.
- Prevent cross-coach access to player information.
- Protect player photo references against unauthorized modification.
- Restrict access to sensitive database attributes.
- Support player deactivation and reactivation.
- Validate default-deny behavior without an authenticated coach context.
- Apply the principle of least privilege to player management operations.

## Technologies and Database Concepts

| Technology or Concept | Purpose |
|---|---|
| Ubuntu Server | Database hosting environment |
| Docker | Containerized database deployment |
| PostgreSQL 18 | Relational database management |
| SQL | Database administration and security validation |
| Row-Level Security (RLS) | Record-level access restrictions |
| Role-Based Access Control (RBAC) | Application privilege management |
| Composite Foreign Keys | Ownership relationship enforcement |
| Unique Constraints | Composite record identification |
| Referential Integrity | Prevention of invalid record relationships |
| Column-Level Privileges | Sensitive attribute protection |
| Transaction Management | Controlled security testing |
| Savepoints | Recovery from expected validation failures |
| Principle of Least Privilege | Restriction of unnecessary permissions |

## 1. Composite Ownership Constraint Validation

I audited the database constraints responsible for maintaining ownership relationships between teams, players and team memberships.

Composite ownership constraints ensure that membership records reference teams and players associated with the same coach.

The database audit identified five validated constraints across the three tables.

| Table | Constraint | Type |
|---|---|---|
| teams | teams_id_coach_unique | UNIQUE |
| players | players_coach_fk | FOREIGN KEY |
| players | players_id_coach_unique | UNIQUE |
| team_memberships | memberships_player_owner_fk | FOREIGN KEY |
| team_memberships | memberships_team_owner_fk | FOREIGN KEY |

All five constraints were successfully validated.

These constraints establish a database-level integrity boundary that prevents inconsistent ownership relationships.

![Composite Ownership Constraint Validation](./249-postgresql-composite-ownership-constraint-validation.png)

## 2. Player Registration and Membership Validation

I registered a player and associated the newly created record with an existing team belonging to the same coach.

The operation successfully established a valid relationship between the coach, team, player and team membership records.

| Attribute | Value |
|---|---|
| Membership ID | 6 |
| Coach ID | 17 |
| Team ID | 4 |
| Player ID | 5 |
| Jersey Number | 10 |

The successful insertion confirmed that the composite ownership constraints permitted legitimate player membership relationships.

![Player Registration and Membership Validation](./250-postgresql-player-registration-membership-validation.png)

## 3. Composite Team Ownership Enforcement

I attempted to create a membership using a team associated with a different coach.

The proposed membership contained an invalid combination of team ID 7 and coach ID 17.

PostgreSQL rejected the operation because the ownership combination did not exist in the teams table.

The `memberships_team_owner_fk` constraint successfully prevented the creation of an inconsistent membership relationship.

This validation demonstrated how composite foreign keys can prevent unauthorized associations even when the individual record identifiers exist.

![Composite Team Ownership Enforcement](./251-postgresql-composite-team-ownership-enforcement.png)

## 4. Composite Player Ownership Enforcement

I performed an additional negative security test using a player associated with a different coach.

The proposed membership contained an invalid combination of player ID 5 and coach ID 18.

PostgreSQL rejected the operation through the `memberships_player_owner_fk` constraint.

This confirmed that membership creation requires valid ownership relationships for both the referenced team and the referenced player.

The failed transaction was rolled back to preserve the existing database state.

![Composite Player Ownership Enforcement](./252-postgresql-composite-player-ownership-enforcement.png)

## 5. Authorized Player Registration

I established an authenticated authorization context for coach ID 18 and validated the ability to register multiple players through the restricted application role.

Two player records were successfully created with independent identifiers, preferred positions and active statuses.

| Player ID | Coach ID | Preferred Position | Status |
|---|---|---|---|
| 6 | 18 | Portero | Active |
| 7 | 18 | Defensa | Active |

Both records were associated with the correct authenticated coach.

This validation confirmed that authorized player registration remained functional under the configured database security restrictions.

![Authorized Player Registration Validation](./253-postgresql-authorized-player-registration-validation.png)

## 6. Cross-Coach Player Privacy Validation

I validated player data isolation using the application database role under the authenticated context of coach ID 18.

The database returned only the two player records associated with that coach.

I also performed additional checks for unauthorized player visibility and cross-coach record modification.

| Validation | Result |
|---|---|
| Authorized visible players | 2 |
| Unauthorized visible players | 0 |
| Unauthorized records modified | 0 |

Row-Level Security successfully restricted access to records belonging to another coach during the tested operations.

This control is particularly important because player profiles may contain personally identifiable information, including names, dates of birth and photo references.

![Cross-Coach Player Privacy Validation](./254-postgresql-cross-coach-player-privacy-validation.png)

## 7. Player Photo Reference Protection

I attempted to directly modify the photo storage reference of a player belonging to the authenticated coach.

Although the application role had access to the player record, it lacked permission to modify the protected `photo_key` attribute.

PostgreSQL rejected the operation with a permission-denied error.

This validation demonstrated that ownership of a player record does not automatically grant permission to modify every attribute associated with that record.

Restricting direct modification of photo references establishes a foundation for controlled image management through a future authorized backend workflow.

![Player Photo Reference Protection](./255-postgresql-player-photo-reference-protection.png)

## 8. Authorized Player Profile Management

I validated that an authenticated coach could modify permitted player profile attributes and manage the player's active status.

The validation included the following operations.

- Updating the preferred playing position.
- Deactivating an existing player.
- Reactivating the player.
- Restoring the original preferred position.
- Preserving the player identifier and ownership relationship.

| Player ID | Coach ID | Preferred Position | Status |
|---|---|---|---|
| 6 | 18 | Defensa | Inactive |
| 6 | 18 | Portero | Active |

Both update operations completed successfully.

The transaction was subsequently rolled back to preserve the original testing environment.

![Player Profile Management Validation](./256-postgresql-player-profile-management-validation.png)

## 9. Player Column-Level Privilege Validation

I conducted a column-level privilege audit to verify the application role's insertion and modification permissions across the players table.

The audit evaluated ten individual database attributes.

| Column | INSERT | UPDATE |
|---|---|---|
| player_id | Denied | Denied |
| first_name | Allowed | Allowed |
| last_name | Allowed | Allowed |
| date_of_birth | Allowed | Allowed |
| photo_key | Denied | Denied |
| preferred_position | Allowed | Allowed |
| is_active | Denied | Allowed |
| created_at | Denied | Denied |
| updated_at | Denied | Denied |
| coach_id | Allowed | Denied |

The privilege configuration protects sensitive and system-managed attributes while allowing legitimate player registration and profile management.

### Protected Attributes

- **player_id** — Prevents direct assignment and modification of player identifiers.
- **photo_key** — Restricts direct manipulation of photo storage references.
- **created_at** — Protects the original record creation timestamp.
- **updated_at** — Protects the system-managed modification timestamp.
- **coach_id** — Prevents direct ownership reassignment after registration.

The application role can provide a coach identifier during registration, subject to the applicable Row-Level Security policy.

The active status can be modified after registration while direct assignment during insertion remains restricted.

![Player Column Privilege Validation](./257-postgresql-player-column-privilege-validation.png)

## 10. Unauthenticated Player Access Prevention

I tested the application database role without establishing an authenticated coach authorization context.

Row-Level Security remained active throughout the validation.

The database enforced the following restrictions.

| Operation | Result |
|---|---|
| Player record retrieval | Zero visible records |
| Player record modification | Zero affected rows |
| Player registration | Rejected by RLS policy |

The application role was unable to retrieve, modify or create player records through the tested operations without a valid coach context.

This validation confirmed default-deny behavior for unauthenticated player management operations.

![Unauthenticated Player Access Prevention](./258-postgresql-unauthenticated-player-access-prevention.png)

## Security Validation Summary

| Security Test | Observed Result | Status |
|---|---|---|
| Composite ownership constraint audit | Five validated constraints | ✅ Passed |
| Authorized player membership | Membership created successfully | ✅ Passed |
| Invalid team ownership | Foreign key violation | ✅ Passed |
| Invalid player ownership | Foreign key violation | ✅ Passed |
| Authorized player registration | Two players created successfully | ✅ Passed |
| Cross-coach player visibility | Zero unauthorized records | ✅ Passed |
| Cross-coach player modification | Zero affected rows | ✅ Passed |
| Unauthorized photo reference modification | Permission denied | ✅ Passed |
| Authorized profile modification | Record successfully updated | ✅ Passed |
| Player deactivation | Successfully deactivated | ✅ Passed |
| Player reactivation | Successfully reactivated | ✅ Passed |
| Column-level privilege audit | Expected permissions verified | ✅ Passed |
| Unauthenticated player visibility | Zero visible records | ✅ Passed |
| Unauthenticated player modification | Zero affected rows | ✅ Passed |
| Unauthenticated player registration | RLS policy rejected the operation | ✅ Passed |

## Security Considerations

### Personally Identifiable Information Protection

Player profiles may contain sensitive personal information, including names, dates of birth and references to photographs.

Restricting record visibility according to coach ownership reduces the risk of unauthorized disclosure through the application database role.

### Multi-Tenant Data Isolation

Independent coach accounts share the same database infrastructure.

Row-Level Security establishes logical separation between player records belonging to different coaches.

### Composite Ownership Enforcement

Composite foreign key constraints ensure that team memberships maintain consistent ownership relationships across teams and players.

These constraints provide an additional integrity control alongside database authorization policies.

### Principle of Least Privilege

Column-level permissions limit the application role to the attributes required for legitimate player management operations.

Sensitive identifiers, ownership attributes and system-managed timestamps receive additional protection.

### Defense in Depth

The implementation combines multiple database security mechanisms.

- Role-based database privileges.
- Row-Level Security policies.
- Composite foreign key constraints.
- Column-level access restrictions.
- Transaction-scoped authorization.
- Referential integrity enforcement.

Each mechanism addresses a different aspect of authorization or data integrity.

### Future Security Requirements

Additional security controls will be required during backend and application integration.

- Authorized player photo upload and retrieval.
- Secure storage of player photographs.
- Encryption of sensitive information.
- Backend identity verification.
- Privacy and data retention controls.
- End-to-end authorization testing.

These requirements are particularly important when managing information associated with youth soccer players.

## Technical Skills Demonstrated

- PostgreSQL database administration.
- Relational database design.
- Composite foreign key implementation.
- Referential integrity enforcement.
- Row-Level Security implementation and validation.
- Role-Based Access Control.
- Column-level privilege auditing.
- Multi-tenant data isolation.
- Personally identifiable information protection.
- Unauthorized access prevention.
- Ownership relationship validation.
- Transaction and savepoint management.
- Negative security testing.
- Least privilege enforcement.
- Defense-in-depth implementation.
- Technical documentation and evidence collection.

## Lessons Learned

During this implementation, I gained practical experience securing relational database records containing personal information and enforcing ownership relationships across multiple interconnected tables.

I learned how composite foreign keys can prevent invalid relationships between independently valid records. A team and a player may both exist within the database while their proposed membership remains invalid because they belong to different coaches.

I also developed a stronger understanding of the relationship between Row-Level Security and column-level privileges. Row-Level Security determines which records an application role can access, while column-level privileges determine which attributes the role can directly modify.

Testing these controls independently helped me distinguish between foreign key violations, permission-denied errors, Row-Level Security violations and operations that affect zero rows.

The validation process reinforced the importance of testing legitimate application functionality alongside unauthorized access attempts.

## Outcome

Successfully implemented and validated database-level player management security controls within the Mi Equipo development environment.

The completed validation demonstrated that authorized coaches could register and manage their own players while the tested security controls prevented invalid ownership relationships, unauthorized cross-coach access, protected attribute modification and operations without an authenticated coach context.

The implementation establishes a foundation for secure team membership management, player participation tracking and financial record association.

End-to-end authorization, photo storage security and application-level privacy controls will be evaluated during subsequent development phases.

---

[Return to Evidence Directory](../) | [Return to Project Overview](../../)
