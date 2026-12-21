# PostgreSQL Database Auditing and Automated Activity Logging

## Overview

This phase focuses on implementing database auditing and automated activity logging within Mi Equipo.

The auditing infrastructure was designed to maintain a historical record of database modifications, improve accountability, support security investigations, and provide visibility into changes affecting application and financial records.

PostgreSQL functions and triggers were implemented to automate the auditing process at the database level.

## Objectives

- Establish a database structure for electronic receipts.
- Implement centralized database auditing.
- Automate the logging of database modifications.
- Monitor INSERT, UPDATE, and DELETE operations.
- Review audit log access permissions.
- Validate automated audit triggers.
- Evaluate auditing behavior during controlled transactions.
- Maintain database integrity throughout testing.

## Technologies Used

- Ubuntu Server
- PostgreSQL
- SQL
- PL/pgSQL
- PostgreSQL Interactive Terminal (psql)
- Database Triggers
- Database Functions
- Role-Based Access Control (RBAC)
- Transaction Management

---

## 1. Electronic Receipts Table

A dedicated receipts table was created to support the storage and management of electronic payment receipts.

Separating receipt information from payment records provides a foundation for financial documentation, transaction traceability, and future receipt generation functionality.

### Receipts Table Creation

![Receipts Table Creation](./161-postgresql-receipts-table-creation.png)

### Table Structure Verification

Reviewed the receipts table structure, column definitions, data types, and database relationships.

![Receipts Table Structure](./162-postgresql-receipts-table-structure-verification.png)

### Receipts Table Permissions

Reviewed database privileges associated with receipt records to evaluate access to financial documentation.

![Receipts Table Permissions](./163-postgresql-receipts-permissions-verification.png)

---

## 2. Database Audit Log Infrastructure

A centralized audit log table was created to support the collection and storage of database activity records.

The audit infrastructure provides a foundation for investigating database modifications, identifying unexpected changes, and maintaining historical accountability.

### Audit Logs Table Creation

![Audit Logs Table Creation](./164-postgresql-audit-logs-table-creation.png)

### Audit Logs Structure Verification

Reviewed the structure and configuration of the audit log table.

![Audit Logs Structure](./165-postgresql-audit-logs-structure-verification.png)

### Audit Logs Constraints Verification

Examined the database constraints implemented to maintain consistency and integrity within audit records.

![Audit Logs Constraints](./166-postgresql-audit-logs-constraints-verification.png)

### Audit Logs Permissions Verification

Reviewed access privileges associated with the audit log table.

Restricting access to audit records is an important security consideration because unauthorized modification or deletion could compromise the reliability of historical activity records.

![Audit Logs Permissions](./167-postgresql-audit-logs-permissions-verification.png)

---

## 3. Automated Audit Function Development

A PostgreSQL trigger function was developed to automate the collection of database modification events.

Implementing auditing at the database level allows configured tables to generate audit records automatically whenever monitored operations occur.

This approach reduces dependence on individual application components to manually generate activity logs.

### Audit Trigger Function Creation

![Audit Trigger Function Creation](./168-postgresql-audit-trigger-function-creation.png)

### Audit Function Security Verification

Reviewed the function's security configuration and execution context.

The objective was to evaluate how the auditing function interacts with protected database resources and associated database privileges.

![Audit Function Security](./169-postgresql-audit-function-security-verification.png)

---

## 4. Automated Database Triggers

Database triggers were created to automatically invoke the audit function when monitored records are inserted, updated, or deleted.

The automated auditing mechanism supports the following database operations.

| Operation | Auditing Purpose |
|---|---|
| INSERT | Record the creation of new database records |
| UPDATE | Track modifications to existing records |
| DELETE | Record the removal of database records |

### Automatic Audit Trigger Creation

![Automatic Audit Trigger Creation](./170-postgresql-automatic-audit-triggers-creation.png)

### Audit Trigger Verification

Reviewed the configured triggers and their association with monitored database tables.

![Audit Trigger Verification](./171-postgresql-audit-triggers-verification.png)

---

## 5. Automated Audit Testing

A controlled testing process was conducted to evaluate the behavior of the audit infrastructure during database modification operations.

Testing focused on the three primary data modification operations and their corresponding audit events.

### INSERT Operation Testing

A new database record was created to evaluate automatic audit logging during record creation.

The objective was to verify that the auditing mechanism captured the insertion event without requiring manual audit log creation.

![Automatic INSERT Audit Test](./172-postgresql-automatic-insert-audit-test.png)

### UPDATE Operation Testing

An existing database record was modified to evaluate the auditing mechanism's ability to capture record changes.

Monitoring updates provides visibility into modifications affecting application data and supports future security investigations.

![Automatic UPDATE Audit Test](./173-postgresql-automatic-update-audit-test.png)

### DELETE Operation Testing

A database record was deleted to evaluate automatic logging of record removal.

Deletion auditing provides historical visibility into records that are no longer available within the original application table.

![Automatic DELETE Audit Test](./174-postgresql-automatic-delete-audit-test.png)

---

## 6. Transaction Rollback Verification

Following audit testing, the testing transaction was rolled back to restore the database to its previous state.

This process allowed the auditing infrastructure to be evaluated without permanently retaining temporary testing records.

Transactional audit records generated within the same transaction are also subject to rollback. Monitoring unsuccessful or rolled-back activity would require additional logging mechanisms.

![Audit Testing Rollback](./175-postgresql-audit-testing-rollback-verification.png)

---

## Audit Validation Matrix

| Test Scenario | Expected Behavior | Evidence |
|---|---|---|
| Audit table creation | Establish centralized audit storage | 164 |
| Structure verification | Review audit record configuration | 165 |
| Constraint verification | Evaluate audit data integrity | 166 |
| Permission verification | Review audit log access restrictions | 167 |
| Audit function creation | Establish automated logging logic | 168 |
| Function security verification | Review function security configuration | 169 |
| Trigger creation | Associate auditing with monitored tables | 170 |
| Trigger verification | Review configured audit triggers | 171 |
| INSERT operation | Generate a creation audit event | 172 |
| UPDATE operation | Generate a modification audit event | 173 |
| DELETE operation | Generate a deletion audit event | 174 |
| Transaction rollback | Remove temporary transactional changes | 175 |

---

## Cybersecurity Relevance

Database auditing is an important component of application security and operational accountability.

The implemented infrastructure supports several cybersecurity objectives.

### Accountability

Maintaining historical activity records provides a foundation for determining how database information has changed.

### Data Integrity

Monitoring database modifications helps identify unexpected changes that may affect application or financial records.

### Incident Response

Audit records can assist investigators in reconstructing database activity during a security incident.

### Access Control

Reviewing permissions associated with audit infrastructure helps reduce the risk of unauthorized access to historical activity records.

### Security Monitoring

Automated database logging provides a foundation for future integration with centralized monitoring and Security Information and Event Management (SIEM) platforms.

---

## Security Considerations

The following security principles were incorporated into the design and evaluation of the auditing infrastructure.

- Principle of least privilege.
- Centralized activity logging.
- Automated event collection.
- Database-level monitoring.
- Financial transaction traceability.
- Audit log access restrictions.
- Historical accountability.
- Transactional consistency.

Additional controls such as external log forwarding, immutable log storage, retention policies, and real-time security alerting would further strengthen the auditing architecture.

---

## Technical Skills Demonstrated

- PostgreSQL administration
- SQL development
- PL/pgSQL programming
- Database trigger development
- Automated activity logging
- Database auditing
- Role-based access control
- Database security
- Data integrity validation
- Transaction management
- Security monitoring fundamentals
- Incident response fundamentals
- Audit trail analysis
- Technical documentation

---

## Outcome

This phase established a centralized database auditing infrastructure using PostgreSQL functions and automated triggers.

The implementation documented the creation, modification, and deletion of database records through controlled testing and provided a foundation for financial accountability, security monitoring, and future incident investigation capabilities.
