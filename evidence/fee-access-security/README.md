# Fee Access Security

## Overview

This section documents the implementation and validation of ownership-based access controls for financial obligations within Mi Equipo, an iOS financial management application designed for soccer coaches.

Following the financial privilege auditing and remediation process, I implemented PostgreSQL Row-Level Security (RLS) policies to restrict financial obligation access according to the authenticated coach's ownership relationships.

The implementation combines record-level authorization, restricted column-level privileges and transaction-scoped coach identification to support legitimate fee management while preventing unauthorized financial operations.

The validation process included authorized fee retrieval and creation, unauthenticated access prevention, cross-coach isolation and protection of system-managed financial attributes.

## Objectives

- Implement ownership-based Row-Level Security policies for financial obligations.
- Restrict fee visibility according to authenticated coach identity.
- Support authorized fee creation.
- Prevent unauthorized cross-coach fee creation.
- Enforce default-deny behavior without an authenticated coach context.
- Protect financial record creation timestamps.
- Prevent unauthorized currency overrides.
- Protect financial record identifiers.
- Validate bidirectional financial data isolation.
- Preserve existing financial records throughout security testing.

## Technologies and Database Concepts

| Technology or Concept | Purpose |
|---|---|
| Ubuntu Server | Database hosting environment |
| Docker | Containerized database deployment |
| PostgreSQL 18 | Relational database management |
| SQL | Security policy implementation and validation |
| Row-Level Security (RLS) | Record-level financial access restrictions |
| Role-Based Access Control (RBAC) | Application permission management |
| Column-Level Privileges | Protected financial attribute enforcement |
| Transaction-Scoped Authorization | Coach identity verification |
| Ownership-Based Authorization | Financial record access control |
| Referential Integrity | Membership and fee relationship consistency |
| Transaction Management | Controlled security testing |
| Savepoints | Recovery from expected authorization failures |
| Principle of Least Privilege | Restriction of unnecessary permissions |
| Defense in Depth | Multiple complementary security controls |

## 1. Fee Ownership Row-Level Security Policies

I implemented two Row-Level Security policies on the financial obligations table to control fee retrieval and creation through the restricted application role.

The authorization model evaluates the relationship between financial obligations, team memberships and the current coach context.

The policies were assigned to the `mi_equipo_app` database role.

| Policy Name | Operation | Policy Type | Authorization Mechanism |
|---|---|---|---|
| fees_select_own | SELECT | Permissive | USING |
| fees_insert_own | INSERT | Permissive | WITH CHECK |

### Fee Retrieval Policy

The `fees_select_own` policy restricts financial obligation visibility according to the ownership relationship between the authenticated coach and the associated team membership.

### Fee Creation Policy

The `fees_insert_own` policy evaluates proposed financial obligations before insertion to verify that the referenced membership satisfies the coach ownership requirements.

Both policies were successfully created and subsequently verified through the PostgreSQL security policy catalog.

The configuration establishes separate authorization requirements for retrieving existing financial obligations and creating new ones.

![Fee Ownership RLS Policies](./302-postgresql-fee-ownership-rls-policies.png)

## 2. Unauthenticated Fee Access Prevention

I tested the restricted application database role without establishing an authenticated coach authorization context.

Row-Level Security remained active during the validation.

The application attempted to retrieve existing financial obligations and create a new fee without an established coach identity.

| Security Validation | Result |
|---|---|
| Active Database Role | mi_equipo_app |
| Coach Authorization Context | Absent |
| Row-Level Security | Active |
| Visible Financial Obligations | 0 |
| Unauthorized Fee Creation | Rejected |
| Original Fee Records Preserved | 4 |

PostgreSQL returned zero visible financial obligations and rejected the proposed insertion through the Row-Level Security policy.

Following the expected authorization failure, I rolled back the test and verified that all four original financial obligations remained available to the administrative database role.

This validation demonstrated default-deny behavior for the tested fee retrieval and creation operations.

![Unauthenticated Fee Access Denied](./303-postgresql-unauthenticated-fee-access-denied.png)

## 3. Authorized Fee Access and Coach Isolation

I established an authenticated authorization context for coach ID 17 and evaluated financial obligation visibility through the restricted application role.

The database returned two financial obligations associated with membership ID 6.

| Fee ID | Membership ID | Fee Type | Amount | Currency | Due Date |
|---|---|---|---:|---|---|
| 6 | 6 | Registration | $300.00 | MXN | 2027-01-01 |
| 7 | 6 | Monthly | $800.00 | MXN | 2027-01-05 |
| **Total** | | | **$1,100.00** | | |

An additional ownership validation produced the following results.

| Validation Metric | Result |
|---|---:|
| Authorized Visible Fees | 2 |
| Total Visible Amount | $1,100.00 |
| Unauthorized Visible Fees | 0 |

The Row-Level Security policy restricted the financial results to the records associated with the active coach context.

The test also confirmed that aggregate financial calculations respected the applicable record-level visibility restrictions.

![Authorized Fee Access and Coach Isolation](./304-postgresql-authorized-fee-access-coach-isolation.png)

## 4. Authorized Fee Creation Validation

I validated the ability of an authenticated coach to create a financial obligation associated with an authorized team membership.

The application role supplied the permitted business attributes while PostgreSQL managed the protected financial attributes.

The temporary financial obligation was successfully created with the following information.

| Attribute | Value |
|---|---|
| Fee ID | 11 |
| Membership ID | 6 |
| Fee Type | Monthly |
| Amount | $800.00 |
| Currency | MXN |
| Due Date | 2027-02-05 |
| Creation Timestamp | Generated successfully |

Following the insertion, I evaluated the updated financial obligations visible to the authenticated coach.

| Financial Metric | Before Insertion | After Insertion |
|---|---:|---:|
| Visible Fees | 2 | 3 |
| Total Financial Obligations | $1,100.00 | $1,900.00 |

The successful operation demonstrated that ownership-based Row-Level Security and restricted column-level insertion privileges could operate together while preserving legitimate application functionality.

The temporary transaction was subsequently rolled back.

An administrative verification confirmed that the original four financial obligations were preserved.

![Authorized Fee Creation Validation](./305-postgresql-authorized-fee-creation-validation.png)

## 5. Cross-Coach Fee Creation Prevention

I attempted to create a financial obligation associated with a membership belonging to another coach while operating under the authenticated context of coach ID 17.

Although the application role possessed restricted fee insertion privileges, the proposed record failed the ownership requirements established by the insertion policy.

PostgreSQL rejected the operation with a Row-Level Security policy violation.

| Security Validation | Result |
|---|---|
| Active Database Role | mi_equipo_app |
| Authenticated Coach | 17 |
| Row-Level Security | Active |
| Cross-Coach Fee Creation | Rejected |
| Unauthorized Fees Created | 0 |
| Original Fee Records | 4 |

The transaction was rolled back following the expected authorization failure.

This validation demonstrated that possession of a valid membership identifier was insufficient to create financial obligations against another coach's membership.

![Cross-Coach Fee Creation Denied](./306-postgresql-cross-coach-fee-creation-denied.png)

## 6. Financial Timestamp Manipulation Prevention

I evaluated whether an authenticated coach could directly assign the creation timestamp of a financial obligation.

The test was performed through the restricted application database role under the authorization context of coach ID 17.

PostgreSQL rejected the operation with a permission-denied error.

| Validation | Result |
|---|---|
| Protected Attribute | created_at |
| Direct Timestamp Assignment | Denied |
| Row-Level Security | Active |
| Original Fee Records Preserved | 4 |

The restricted column-level privileges prevented the application from directly supplying the protected creation timestamp.

Maintaining database-controlled creation timestamps supports chronological recordkeeping, financial traceability and future auditing requirements.

![Fee Timestamp Manipulation Prevention](./307-postgresql-fee-timestamp-manipulation-prevention.png)

## 7. Unauthorized Currency Override Prevention

I tested the ability of an authenticated coach to explicitly override the currency attribute during financial obligation creation.

The application's restricted fee insertion permissions excluded the currency column.

PostgreSQL rejected the attempted operation with a permission-denied error.

| Validation | Result |
|---|---|
| Protected Attribute | currency |
| Direct Currency Assignment | Denied |
| Row-Level Security | Active |
| Original Fee Records Preserved | 4 |

The validation demonstrated that the application role could create authorized financial obligations using permitted attributes while direct currency assignment remained restricted.

This control supports consistent currency management within the application's current Mexican peso financial model.

![Fee Currency Override Prevention](./308-postgresql-fee-currency-override-prevention.png)

## 8. Financial Primary Key Protection

I attempted to directly assign the primary key identifier of a new financial obligation using the restricted application role.

The application role lacked insertion privileges for the protected `fee_id` column.

PostgreSQL rejected the operation with a permission-denied error.

| Validation | Result |
|---|---|
| Protected Attribute | fee_id |
| Direct Primary Key Assignment | Denied |
| Row-Level Security | Active |
| Original Fee Records Preserved | 4 |

Restricting direct primary key assignment preserves database-controlled financial record identification.

This control complements the existing primary key and referential integrity constraints by limiting application control over system-generated identifiers.

![Fee Primary Key Protection](./309-postgresql-fee-primary-key-protection.png)

## 9. Bidirectional Fee Ownership Isolation

I established a separate authorization context for coach ID 18 to validate financial isolation from the perspective of a second independent coach account.

The database returned the two financial obligations associated with memberships belonging to coach ID 18.

| Fee ID | Membership ID | Fee Type | Amount | Currency |
|---|---|---|---:|---|
| 8 | 9 | Monthly | $800.00 | MXN |
| 9 | 10 | Monthly | $700.00 | MXN |
| **Total** | | | **$1,500.00** | |

An additional ownership verification confirmed that zero unauthorized financial obligations were visible.

Following the transaction rollback, I verified the complete financial dataset through the administrative database role.

| Validation Metric | Result |
|---|---:|
| Authorized Visible Fees | 2 |
| Authorized Visible Amount | $1,500.00 |
| Unauthorized Visible Fees | 0 |
| Global Financial Obligations | 4 |
| Global Fee Amount | $2,600.00 |

Combined with the previous coach ID 17 validation, this test demonstrated bidirectional isolation between the two coach accounts.

![Bidirectional Fee Ownership Isolation](./310-postgresql-bidirectional-fee-ownership-isolation.png)

## Financial Access Isolation Summary

The following results compare financial obligation visibility across the tested authorization contexts.

| Authorization Context | Visible Fees | Visible Amount | Unauthorized Fees |
|---|---:|---:|---:|
| Unauthenticated Application | 0 | $0.00 | 0 |
| Coach 17 | 2 | $1,100.00 | 0 |
| Coach 18 | 2 | $1,500.00 | 0 |
| Administrative Verification | 4 | $2,600.00 | N/A |

All monetary values are expressed in Mexican pesos (MXN).

The combined financial obligations visible to the two authorized coaches matched the complete administrative financial dataset.

Neither tested coach context returned financial obligations belonging to the other coach.

## Protected Financial Attributes

The fee creation security model combines restricted insertion privileges with ownership-based record validation.

| Attribute | Direct INSERT | Security Purpose |
|---|---|---|
| fee_id | Denied | Protect database-generated record identifiers |
| membership_id | Allowed | Associate fees with authorized memberships |
| fee_type | Allowed | Define the financial obligation category |
| description | Allowed | Provide financial obligation details |
| amount | Allowed | Specify the financial obligation amount |
| currency | Denied | Maintain controlled currency assignment |
| due_date | Allowed | Establish the payment deadline |
| created_at | Denied | Protect database-managed timestamps |

The five permitted insertion attributes remain subject to Row-Level Security policies and applicable database constraints.

## Security Validation Summary

| Security Test | Observed Result | Status |
|---|---|---|
| Fee retrieval policy | Successfully created | ✅ Passed |
| Fee insertion policy | Successfully created | ✅ Passed |
| Unauthenticated fee retrieval | Zero visible records | ✅ Passed |
| Unauthenticated fee creation | RLS policy violation | ✅ Passed |
| Authorized coach fee retrieval | Two authorized records | ✅ Passed |
| Authorized fee creation | Temporary fee successfully created | ✅ Passed |
| Automatic timestamp generation | Timestamp generated successfully | ✅ Passed |
| Cross-coach fee creation | RLS policy violation | ✅ Passed |
| Unauthorized timestamp assignment | Permission denied | ✅ Passed |
| Unauthorized currency assignment | Permission denied | ✅ Passed |
| Unauthorized primary key assignment | Permission denied | ✅ Passed |
| Coach 17 financial isolation | Zero unauthorized fees | ✅ Passed |
| Coach 18 financial isolation | Zero unauthorized fees | ✅ Passed |
| Aggregate financial isolation | Expected coach-specific totals | ✅ Passed |
| Original financial dataset preservation | Four fees totaling $2,600.00 | ✅ Passed |

## Security Considerations

### Ownership-Based Authorization

Financial obligations are associated with team memberships.

The ownership-based authorization model evaluates membership relationships to determine whether a coach is permitted to retrieve or create a financial obligation.

This approach supports multiple teams and players under independent coach accounts.

### Horizontal Access Control

Cross-coach testing evaluated whether an authenticated coach could access or create financial obligations associated with another coach.

The tested policies restricted unauthorized financial operations even when a valid membership identifier was supplied.

### Default-Deny Behavior

The absence of an established coach context resulted in zero visible fee records and rejection of the tested fee creation attempt.

This behavior establishes a database-level authorization boundary for the application role when coach identity is unavailable.

### Column-Level Financial Protection

Restricted insertion privileges protect system-managed financial attributes independently of record ownership.

An authenticated coach can possess legitimate access to a membership while remaining restricted from directly assigning protected financial identifiers, currencies and timestamps.

### Aggregate Data Isolation

Financial reporting requires aggregate calculations such as total outstanding obligations and individual account balances.

The validation demonstrated that aggregate fee calculations performed through the tested application role respected the active Row-Level Security policies.

This establishes a foundation for coach-specific financial dashboards.

### Defense in Depth

The fee management security model incorporates multiple complementary database controls.

- Role-Based Access Control.
- Row-Level Security.
- Column-level insertion privileges.
- Transaction-scoped coach authorization.
- Membership ownership verification.
- Database-managed identifiers.
- Protected financial timestamps.
- Referential integrity constraints.

These controls provide multiple layers of financial data protection within the PostgreSQL environment.

### Transaction-Based Security Testing

Savepoints and transaction rollbacks allowed positive and negative authorization testing without permanently introducing temporary financial obligations.

Administrative verification following the tests confirmed that the original development dataset remained intact.

## Technical Skills Demonstrated

- PostgreSQL database administration.
- Row-Level Security policy implementation.
- Ownership-based authorization.
- Role-Based Access Control.
- Column-level privilege enforcement.
- Multi-tenant financial data isolation.
- Horizontal access control validation.
- Unauthorized financial transaction prevention.
- Protected attribute validation.
- Database-managed timestamp protection.
- Primary key protection.
- Aggregate financial reporting.
- Transaction and savepoint management.
- Positive and negative security testing.
- Least privilege enforcement.
- Defense-in-depth implementation.
- Security documentation and evidence collection.

## Lessons Learned

During this implementation, I gained practical experience combining PostgreSQL Row-Level Security policies with column-level privileges to protect financial records.

I learned how separate policies can control the visibility of existing records and the authorization of proposed financial obligations.

The implementation demonstrated that an authenticated user may possess legitimate permission to create a financial record while remaining restricted from assigning sensitive system-managed attributes.

I also developed a stronger understanding of horizontal access control. Testing independent coach accounts demonstrated the importance of validating ownership relationships when financial operations reference existing membership identifiers.

Aggregate financial validation provided additional insight into the relationship between database authorization and financial reporting. Restricting individual record visibility also affected the financial totals calculated through the tested application role.

Finally, transaction management allowed me to evaluate legitimate operations and expected authorization failures while preserving the original financial dataset.

## Outcome

Successfully implemented and validated ownership-based Row-Level Security policies for financial obligations within the Mi Equipo PostgreSQL development environment.

The completed validation demonstrated that authenticated coaches could retrieve their own financial obligations and that authorized fee creation remained functional under restricted column-level permissions.

The tested security controls prevented unauthenticated fee access, unauthorized cross-coach fee creation, direct timestamp assignment, currency overrides and primary key assignment.

Bidirectional ownership testing confirmed that coach ID 17 could access financial obligations totaling $1,100.00 MXN and coach ID 18 could access financial obligations totaling $1,500.00 MXN.

Neither coach's tested authorization context exposed financial obligations belonging to the other account.

The original four financial obligations totaling $2,600.00 MXN were preserved throughout testing.

This implementation establishes a foundation for payment ownership security, payment allocation isolation, electronic receipt protection and coach-specific financial reporting.

---

[Return to Evidence Directory](../) | [Return to Project Overview](../../)
