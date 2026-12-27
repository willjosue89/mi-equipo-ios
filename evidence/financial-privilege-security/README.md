# Financial Privilege Security

## Overview

This section documents the auditing, remediation and validation of PostgreSQL financial database privileges within Mi Equipo, an iOS financial management application designed for soccer coaches.

Following the implementation of financial transaction processing and integrity validation, I conducted a database security assessment to identify excessive application permissions before implementing financial Row-Level Security policies.

The assessment identified broad insertion privileges affecting financial obligations and payment records. I investigated the source of these permissions, revoked unnecessary privileges and implemented restricted column-level insertion permissions.

The resulting configuration applies the principle of least privilege while establishing a foundation for ownership-based financial access controls.

## Objectives

- Establish a financial database security baseline.
- Audit Row-Level Security configuration across financial tables.
- Identify excessive application database privileges.
- Evaluate table-level and column-level permissions.
- Determine the source of existing insertion privileges.
- Revoke unnecessary financial write permissions.
- Implement restricted fee creation privileges.
- Protect system-managed financial attributes.
- Validate application and backend role restrictions.
- Prevent unnecessary administrative privilege escalation.
- Establish a foundation for financial ownership policies.

## Technologies and Database Concepts

| Technology or Concept | Purpose |
|---|---|
| Ubuntu Server | Database hosting environment |
| Docker | Containerized database deployment |
| PostgreSQL 18 | Relational database management |
| SQL | Security auditing and privilege administration |
| Role-Based Access Control (RBAC) | Database permission management |
| Row-Level Security (RLS) | Record-level security configuration |
| Access Control Lists (ACLs) | Database privilege source identification |
| PostgreSQL System Catalogs | Security configuration inspection |
| Information Schema | Column metadata analysis |
| Table-Level Privileges | Database operation restrictions |
| Column-Level Privileges | Granular attribute protection |
| Principle of Least Privilege | Reduction of unnecessary access |
| Transaction Management | Controlled security configuration changes |

## 1. Financial Row-Level Security Baseline Audit

I established a security baseline by auditing the ownership and Row-Level Security configuration of the four financial tables.

The assessment evaluated table ownership, RLS activation, forced RLS configuration and the number of existing security policies.

| Financial Table | Owner | RLS Enabled | RLS Forced | Existing Policies |
|---|---|---|---|---:|
| fees | mi_equipo_owner | Yes | No | 0 |
| payment_allocations | mi_equipo_owner | Yes | No | 0 |
| payments | mi_equipo_owner | Yes | No | 0 |
| receipts | mi_equipo_owner | Yes | No | 0 |

All four financial tables had Row-Level Security enabled under a dedicated database ownership role.

No financial RLS policies had been created at this stage.

For roles subject to RLS, this configuration established default-deny behavior until appropriate access policies could be implemented.

Forced RLS remained disabled, making the separation between database ownership and application roles an important security consideration.

![Financial RLS Baseline Audit](./294-postgresql-financial-rls-baseline-audit.png)

## 2. Financial Table-Level Privilege Audit

I evaluated the effective table-level privileges assigned to the application and backend database roles.

The assessment included the following database operations.

- SELECT
- INSERT
- UPDATE
- DELETE
- TRUNCATE

The initial audit identified the following application permissions.

| Financial Table | SELECT | INSERT | UPDATE | DELETE |
|---|---|---|---|---|
| fees | Allowed | Allowed | Denied | Denied |
| payment_allocations | Allowed | Denied | Denied | Denied |
| payments | Allowed | Allowed | Denied | Denied |
| receipts | Allowed | Denied | Denied | Denied |

The `mi_equipo_backend` role did not have the audited direct financial table privileges.

The application role possessed broad insertion privileges on both the fees and payments tables.

These privileges exceeded the intended application access model and required additional investigation.

![Financial Table Privilege Audit](./295-postgresql-financial-table-privilege-audit.png)

## 3. Financial Column-Level Privilege Audit

Following the table-level assessment, I performed a detailed column-level privilege audit of the fees and payments tables.

The audit evaluated 17 individual financial database attributes.

### Initial Fee Column Permissions

| Column | SELECT | INSERT | UPDATE |
|---|---|---|---|
| fee_id | Allowed | Allowed | Denied |
| membership_id | Allowed | Allowed | Denied |
| fee_type | Allowed | Allowed | Denied |
| description | Allowed | Allowed | Denied |
| amount | Allowed | Allowed | Denied |
| currency | Allowed | Allowed | Denied |
| due_date | Allowed | Allowed | Denied |
| created_at | Allowed | Allowed | Denied |

### Initial Payment Column Permissions

| Column | SELECT | INSERT | UPDATE |
|---|---|---|---|
| payment_id | Allowed | Allowed | Denied |
| membership_id | Allowed | Allowed | Denied |
| amount | Allowed | Allowed | Denied |
| currency | Allowed | Allowed | Denied |
| payment_method | Allowed | Allowed | Denied |
| payment_reference | Allowed | Allowed | Denied |
| payment_provider | Allowed | Allowed | Denied |
| paid_at | Allowed | Allowed | Denied |
| created_at | Allowed | Allowed | Denied |

The results confirmed that the existing table-level insertion privileges extended to all 17 audited financial attributes.

### Identified Security Concerns

The application role possessed insertion privileges covering sensitive and system-managed attributes, including the following.

- Financial record identifiers.
- Record creation timestamps.
- Payment timestamps.
- Currency values.
- Payment provider information.
- Payment references.

Although RLS and other database controls could independently restrict successful operations, these broad privileges created an unnecessary permission scope.

![Financial Column Privilege Audit](./296-postgresql-financial-column-privilege-audit.png)

## 4. Financial INSERT Privilege Source Investigation

Before modifying the security configuration, I investigated the source of the existing insertion permissions.

I inspected PostgreSQL system catalogs and expanded the table access control lists to identify the privileged roles, privilege types and granting roles.

| Table | Granted To | Privilege | Granted By |
|---|---|---|---|
| fees | mi_equipo_app | INSERT | mi_equipo_owner |
| fees | mi_equipo_owner | INSERT | mi_equipo_owner |
| payments | mi_equipo_app | INSERT | mi_equipo_owner |
| payments | mi_equipo_owner | INSERT | mi_equipo_owner |

The audit identified direct insertion grants assigned to the application role by the database ownership role.

Determining the privilege source allowed me to target the unnecessary application permissions while preserving the database ownership configuration.

![Financial INSERT Privilege Source Audit](./297-postgresql-financial-insert-privilege-source-audit.png)

## 5. Excessive Financial INSERT Privilege Revocation

After identifying the source of the excessive privileges, I initiated a database transaction and revoked the application's table-level insertion permissions on the fees and payments tables.

I subsequently performed a privilege verification within the active transaction.

| Table | SELECT | Table INSERT | Column INSERT | UPDATE | DELETE |
|---|---|---|---|---|---|
| fees | Allowed | Denied | Denied | Denied | Denied |
| payments | Allowed | Denied | Denied | Denied | Denied |

The verification confirmed that the broad insertion privileges had been removed from both financial tables.

Read privileges remained available at the database privilege level, subject to the applicable Row-Level Security policies.

At this stage, the application role had no direct insertion permissions on either table.

This established a restricted baseline before introducing the specific permissions required for authorized fee creation.

![Financial INSERT Privilege Revocation](./298-postgresql-financial-insert-privilege-revocation.png)

## 6. Restricted Fee Creation Privileges

I implemented granular column-level insertion permissions to support legitimate financial obligation creation.

The application role received permission to provide only the business attributes required to create a fee.

### Authorized Fee Attributes

| Column | Purpose |
|---|---|
| membership_id | Associate a financial obligation with a membership |
| fee_type | Define the financial obligation category |
| description | Provide additional fee information |
| amount | Specify the financial obligation amount |
| due_date | Establish the payment deadline |

### Protected Fee Attributes

| Column | Security Purpose |
|---|---|
| fee_id | Prevent direct assignment of financial record identifiers |
| currency | Prevent unauthorized currency overrides |
| created_at | Prevent direct manipulation of creation timestamps |

The subsequent column-level privilege audit produced the following configuration.

| Column | SELECT | INSERT | UPDATE |
|---|---|---|---|
| fee_id | Allowed | Denied | Denied |
| membership_id | Allowed | Allowed | Denied |
| fee_type | Allowed | Allowed | Denied |
| description | Allowed | Allowed | Denied |
| amount | Allowed | Allowed | Denied |
| currency | Allowed | Denied | Denied |
| due_date | Allowed | Allowed | Denied |
| created_at | Allowed | Denied | Denied |

Five of the eight fee attributes received insertion privileges.

The three protected attributes remained unavailable for direct application assignment.

No direct update permissions were granted.

Successful fee creation would additionally require an applicable Row-Level Security policy and compliance with database constraints.

![Restricted Fee INSERT Privileges](./299-postgresql-restricted-fee-insert-privileges.png)

## 7. Financial Least Privilege Validation

Following privilege remediation, I performed a consolidated security audit across all four financial tables.

The assessment evaluated both application and backend roles for effective table-level and column-level permissions.

### Application Role — mi_equipo_app

| Table | SELECT | Table INSERT | Column INSERT | UPDATE | DELETE | TRUNCATE |
|---|---|---|---|---|---|---|
| fees | Yes | No | Restricted | No | No | No |
| payment_allocations | Yes | No | No | No | No | No |
| payments | Yes | No | No | No | No | No |
| receipts | Yes | No | No | No | No | No |

### Backend Role — mi_equipo_backend

| Table | SELECT | Table INSERT | Column INSERT | UPDATE | DELETE | TRUNCATE |
|---|---|---|---|---|---|---|
| fees | No | No | No | No | No | No |
| payment_allocations | No | No | No | No | No | No |
| payments | No | No | No | No | No | No |
| receipts | No | No | No | No | No | No |

The consolidated audit confirmed that the application role retained financial read privileges and restricted fee creation permissions.

Direct insertion into payments, payment allocations and receipts remained unavailable.

The backend role retained no direct privileges among the financial operations evaluated.

This configuration establishes a controlled foundation for future backend integration and authorized financial workflows.

![Financial Least Privilege Validation](./300-postgresql-financial-least-privilege-validation.png)

## 8. Financial Role Security Attribute Validation

I audited the security attributes of the application and backend database roles to identify unnecessary administrative capabilities.

The assessment evaluated superuser privileges, Row-Level Security bypass capabilities, administrative role creation, database creation and the ability to assume the database ownership role.

| Security Attribute | mi_equipo_app | mi_equipo_backend |
|---|---|---|
| Superuser | Disabled | Disabled |
| Bypass Row-Level Security | Disabled | Disabled |
| Create Roles | Disabled | Disabled |
| Create Databases | Disabled | Disabled |
| Assume mi_equipo_owner Role | Denied | Denied |

Neither role possessed the evaluated administrative capabilities.

The ownership role assumption check was particularly important because the financial tables were owned by `mi_equipo_owner` and forced Row-Level Security was disabled.

Separating application privileges from database ownership reduces the risk of bypassing ownership-based access restrictions through the tested role mechanisms.

![Financial Role Security Attributes](./301-postgresql-financial-role-security-attributes.png)

## Before and After Privilege Comparison

The financial privilege remediation reduced the application's direct write permissions while preserving the permissions required for future authorized fee management.

| Security Control | Before Remediation | After Remediation |
|---|---|---|
| Fee table-level INSERT | Allowed | Revoked |
| Payment table-level INSERT | Allowed | Revoked |
| Fee columns available for insertion | 8 | 5 |
| Payment columns available for insertion | 9 | 0 |
| Fee identifier assignment | Permitted by privileges | Restricted |
| Fee currency assignment | Permitted by privileges | Restricted |
| Fee creation timestamp assignment | Permitted by privileges | Restricted |
| Direct payment allocation creation | Denied | Denied |
| Direct receipt creation | Denied | Denied |
| Financial table-level updates | Denied | Denied |
| Financial table-level deletions | Denied | Denied |

Across the 17 audited fee and payment attributes, the number of columns available for direct application insertion decreased from 17 to 5.

This represents a reduction of approximately 70.59% in the number of insertable columns across the two audited tables.

This percentage measures the reduction in column insertion permissions and does not represent a quantitative reduction in overall security risk.

## Security Validation Summary

| Security Validation | Observed Result | Status |
|---|---|---|
| Financial RLS baseline audit | Four tables with RLS enabled | ✅ Verified |
| Financial table ownership | Dedicated ownership role | ✅ Verified |
| Table-level privilege assessment | Excessive insertion privileges identified | ✅ Identified |
| Column-level privilege assessment | Seventeen attributes audited | ✅ Verified |
| Privilege source investigation | Direct application grants identified | ✅ Verified |
| Excessive fee insertion privileges | Revoked | ✅ Passed |
| Excessive payment insertion privileges | Revoked | ✅ Passed |
| Restricted fee creation | Five authorized insertion columns | ✅ Passed |
| Fee identifier protection | Direct insertion restricted | ✅ Passed |
| Fee currency protection | Direct insertion restricted | ✅ Passed |
| Fee timestamp protection | Direct insertion restricted | ✅ Passed |
| Direct payment creation | Restricted | ✅ Passed |
| Direct allocation creation | Restricted | ✅ Passed |
| Direct receipt creation | Restricted | ✅ Passed |
| Financial table-level modification | Restricted | ✅ Passed |
| Financial table-level deletion | Restricted | ✅ Passed |
| Financial table truncation | Restricted | ✅ Passed |
| Superuser privilege audit | Disabled for both roles | ✅ Passed |
| RLS bypass privilege audit | Disabled for both roles | ✅ Passed |
| Ownership role assumption | Denied for both roles | ✅ Passed |

## Security Considerations

### Principle of Least Privilege

The application role receives a limited set of permissions aligned with its intended financial responsibilities.

Removing unnecessary insertion privileges reduces the number of financial attributes that the application can directly control.

### Separation of Duties

The database architecture separates ownership, application access and backend responsibilities through dedicated PostgreSQL roles.

This separation helps prevent routine application operations from acquiring unnecessary administrative capabilities.

### Protection of System-Managed Attributes

Financial identifiers, currencies and creation timestamps require controlled management.

Restricting direct application assignment helps preserve the integrity of these attributes and reduces opportunities for unintended financial record manipulation.

### Defense in Depth

The financial database security architecture incorporates multiple complementary controls.

- Dedicated database ownership.
- Role-based access control.
- Table-level privilege restrictions.
- Column-level privilege restrictions.
- Row-Level Security.
- Financial transaction validation.
- Database integrity constraints.
- Restricted administrative role attributes.

These controls address different aspects of financial authorization and data integrity.

### Row-Level Security and Database Privileges

Database privileges determine which operations a role is permitted to attempt.

Row-Level Security policies determine which records are available to that role and which proposed records satisfy the applicable ownership requirements.

Both mechanisms must be configured correctly to support secure financial access.

### Database Ownership Considerations

The financial tables have Row-Level Security enabled without forced enforcement for their owner.

The security model therefore depends on maintaining strict separation between the database ownership role and application-facing roles.

The role attribute audit confirmed that the application and backend roles could not directly assume the ownership role through the tested role authorization mechanism.

### Controlled Financial Write Operations

Direct application insertion into payments, payment allocations and receipts was restricted during this phase.

Future integration requires explicitly authorized financial workflows with appropriate ownership verification, execution permissions and transaction integrity controls.

## Technical Skills Demonstrated

- PostgreSQL database administration.
- Database security assessment.
- Role-Based Access Control implementation.
- Row-Level Security configuration auditing.
- Access Control List analysis.
- PostgreSQL system catalog inspection.
- Effective privilege analysis.
- Excessive permission identification.
- Database privilege remediation.
- Table-level access management.
- Column-level privilege implementation.
- Administrative role attribute auditing.
- Ownership role separation.
- Least privilege enforcement.
- Defense-in-depth architecture.
- Transaction-based security configuration.
- Security validation and evidence collection.
- Technical documentation.

## Lessons Learned

During this implementation, I gained practical experience auditing and remediating excessive database permissions within a financial application environment.

I learned that granting a table-level insertion privilege can provide effective insertion permissions across every column in the table, including sensitive and system-managed attributes.

This demonstrated the importance of evaluating effective column permissions in addition to reviewing table-level access.

I also learned how PostgreSQL access control lists can be used to investigate the source of existing privileges. Identifying the granting role and receiving role allowed me to perform targeted remediation while preserving the intended database ownership structure.

The implementation reinforced the relationship between database privileges and Row-Level Security. Table and column permissions establish the available operations, while ownership policies provide additional restrictions over individual records.

Finally, auditing administrative role attributes demonstrated the importance of validating capabilities beyond ordinary data manipulation permissions. Application roles require restrictions on administrative operations, ownership assumption and Row-Level Security bypass capabilities.

## Outcome

Successfully audited and remediated excessive financial insertion privileges within the Mi Equipo PostgreSQL development environment.

The assessment identified broad application insertion privileges affecting the fees and payments tables.

I revoked both table-level insertion privileges and implemented restricted fee creation permissions covering five authorized business attributes.

The resulting configuration restricted direct financial record creation, protected system-managed fee attributes and preserved the separation between application, backend and database ownership responsibilities.

The consolidated privilege audit confirmed that neither application-facing role possessed the evaluated administrative capabilities or Row-Level Security bypass privileges.

The security changes were validated within an active database transaction. Subsequent financial security testing evaluates ownership policies, operational access restrictions and final transaction persistence.

This configuration establishes a least privilege foundation for financial Row-Level Security implementation and coach-specific financial data isolation.

---

[Return to Evidence Directory](../) | [Return to Project Overview](../../)
