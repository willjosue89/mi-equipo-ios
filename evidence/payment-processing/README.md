# PostgreSQL Payment Processing and Financial Transaction Validation

## Overview

This phase focuses on implementing and testing the financial transaction processing logic for Mi Equipo.

A controlled PostgreSQL payment allocation function was developed to manage the distribution of received payments across outstanding financial obligations while maintaining data integrity and enforcing business rules.

Testing included valid transactions, insufficient balances, unauthorized allocation relationships, overpayments, negative values, partial payments, and transaction recovery.

## Objectives

- Implement controlled payment allocation.
- Protect financial data integrity.
- Validate available payment balances.
- Prevent invalid financial transactions.
- Support partial payment processing.
- Implement transaction recovery mechanisms.
- Verify financial reporting and reconciliation.
- Test database functions within controlled transactions.

## Technologies Used

- Ubuntu Server
- PostgreSQL
- SQL
- PL/pgSQL
- PostgreSQL Interactive Terminal (psql)
- Role-Based Access Control (RBAC)
- Database Transactions
- Transaction Savepoints

---

## 1. Payment Allocation Function Development

A dedicated database function was developed to manage payment allocations through a centralized process.

Centralizing financial business logic within the database allows validation rules to be applied consistently whenever the function processes a transaction.

### Controlled Payment Allocation Function

![Controlled Payment Allocation Function](./134-postgresql-controlled-payment-allocation-function.png)

### Function Security Verification

Reviewed the security configuration associated with the payment allocation function.

![Allocation Function Security](./135-postgresql-allocation-function-security-verification.png)

### Execution Permissions

Reviewed function execution privileges to evaluate which database roles were authorized to perform payment allocations.

![Allocation Function Execution Permissions](./136-postgresql-allocation-function-execution-permissions.png)

### Function Definition Review

Examined the implemented function definition and underlying financial processing logic.

![Allocation Function Definition](./137-postgresql-allocation-function-definition-review.png)

---

## 2. Transaction Integrity and Financial Safeguards

The payment allocation function incorporates validation mechanisms designed to protect financial records from inconsistent or invalid transactions.

### Transaction Isolation Validation

Reviewed transaction isolation behavior associated with payment allocation operations.

![Transaction Isolation Validation](./138-postgresql-allocation-transaction-isolation-validation.png)

### Balance Validation

Examined the financial validation logic responsible for evaluating available payment balances.

![Balance Validation](./139-postgresql-allocation-balance-validation.png)

### Function Return Verification

Reviewed the information returned by the payment allocation function following execution.

![Function Return Verification](./140-postgresql-allocation-function-return-verification.png)

### Financial Safeguards Verification

Reviewed the safeguards implemented to prevent invalid financial allocations.

![Financial Safeguards](./141-postgresql-allocation-safeguards-verification.png)

---

## 3. Controlled Testing Environment

A controlled testing environment was established using temporary transactional test data.

The testing process recreated the relationships between coaches, teams, players, memberships, fees, and payments to evaluate realistic financial scenarios.

### Test Coach Creation

Created a coach record to establish ownership of the testing environment.

![Test Coach Creation](./142-postgresql-allocation-testing-coach-creation.png)

### Test Team Creation

Created a team associated with the test coach.

![Test Team Creation](./143-postgresql-allocation-testing-team-creation.png)

### Test Player Creation

Created player records for financial transaction testing.

![Test Player Creation](./144-postgresql-allocation-testing-player-creation.png)

### Test Team Memberships

Established membership relationships between players and teams.

![Test Team Memberships](./145-postgresql-allocation-testing-team-memberships.png)

### Test Fee Creation

Created financial obligations to simulate outstanding player fees.

![Test Fee Creation](./146-postgresql-allocation-testing-fees-creation.png)

### Test Payment Creation

Created payment records to evaluate payment distribution and financial validation.

![Test Payment Creation](./147-postgresql-allocation-testing-payments-creation.png)

---

## 4. Payment Allocation Testing

The payment allocation function was evaluated using valid financial transactions and deliberately invalid inputs.

The objective was to assess how the database handles both normal application activity and transactions that violate financial business rules.

### Initial Payment Allocation

Executed the first payment allocation to evaluate normal transaction processing.

![First Payment Allocation](./148-postgresql-first-payment-allocation-test.png)

### Insufficient Payment Balance Rejection

Tested an allocation exceeding the available payment balance.

This safeguard is designed to prevent the application from distributing more money than it has received.

![Insufficient Payment Balance Rejection](./149-postgresql-insufficient-payment-balance-rejection.png)

### Savepoint Recovery

Used transaction savepoints to recover from an expected database error while preserving earlier operations within the testing transaction.

![Savepoint Recovery](./150-postgresql-savepoint-recovery-verification.png)

### Cross-Membership Allocation Rejection

Tested an attempt to allocate a payment to a fee associated with a different team membership.

This validation helps prevent payments from being incorrectly applied to unrelated financial obligations.

![Cross-Membership Allocation Rejection](./151-postgresql-cross-membership-allocation-rejection.png)

### Fee Overpayment Rejection

Tested an allocation exceeding the outstanding balance of a fee.

This safeguard helps prevent financial discrepancies and incorrect outstanding balances.

![Fee Overpayment Rejection](./152-postgresql-fee-overpayment-rejection.png)

### Negative Allocation Rejection

Tested the handling of negative allocation amounts.

Rejecting invalid monetary values helps maintain consistent financial records.

![Negative Allocation Rejection](./153-postgresql-negative-allocation-rejection.png)

---

## 5. Partial Payments and Balance Management

The financial architecture supports partial payments, allowing outstanding obligations to be satisfied through multiple transactions.

### Partial Payment Allocation

Tested the allocation of a payment that covered only a portion of an outstanding fee.

![Partial Payment Allocation](./154-postgresql-partial-payment-allocation-test.png)

### Outstanding Balance Calculation

Calculated remaining financial obligations following partial payment allocation.

![Outstanding Balance Calculation](./155-postgresql-outstanding-balance-calculation.png)

### Remaining Payment Allocations

Processed additional allocations to evaluate how remaining payment funds and outstanding financial obligations were handled.

![Remaining Payment Allocations](./156-postgresql-remaining-payment-allocations.png)

---

## 6. Financial Reporting and Reconciliation

Financial reporting was evaluated to determine how payment, fee, and allocation records could be combined to provide coaches with meaningful financial information.

### Coach Financial Report

Generated a financial report representing payment activity and outstanding obligations associated with the coach's team.

![Coach Financial Report](./157-postgresql-coach-financial-report.png)

### Payment Reconciliation

Reviewed payment and allocation records to evaluate consistency between received funds and distributed amounts.

Financial reconciliation helps identify discrepancies between recorded payments, allocated funds, and remaining balances.

![Payment Reconciliation](./158-postgresql-payment-reconciliation-verification.png)

---

## 7. Transaction Rollback and Environment Restoration

Testing was conducted within a controlled database transaction to allow temporary financial records to be removed following validation.

### Test Data Rollback

Reviewed the database following transaction rollback to verify the removal of temporary testing records.

![Test Data Rollback](./159-postgresql-test-data-rollback-verification.png)

### Function Preservation Verification

Reviewed the database to verify that the payment allocation function remained available after the testing transaction was rolled back.

![Function Preservation](./160-postgresql-function-preservation-verification.png)

---

## Financial Validation Test Matrix

| Test Scenario | Expected Behavior | Evidence |
|---|---|---|
| Valid payment allocation | Accept transaction | 148 |
| Insufficient payment balance | Reject transaction | 149 |
| Transaction savepoint recovery | Restore transaction to savepoint | 150 |
| Cross-membership allocation | Reject transaction | 151 |
| Fee overpayment | Reject transaction | 152 |
| Negative allocation | Reject transaction | 153 |
| Partial payment | Accept valid partial allocation | 154 |
| Outstanding balance calculation | Calculate remaining obligation | 155 |
| Remaining payment distribution | Process valid allocations | 156 |
| Financial reporting | Summarize financial activity | 157 |
| Payment reconciliation | Evaluate financial consistency | 158 |
| Test data rollback | Remove temporary records | 159 |
| Function preservation | Retain deployed function | 160 |

---

## Security and Financial Integrity Considerations

The implementation addressed several important financial security and database integrity concepts.

- Centralized financial business logic.
- Restricted function execution permissions.
- Payment balance validation.
- Prevention of invalid monetary values.
- Prevention of fee overpayments.
- Membership relationship validation.
- Transaction isolation.
- Controlled error recovery.
- Financial reconciliation.
- Transaction rollback and environment restoration.

These controls establish a foundation for maintaining consistent financial records within the application.

---

## Technical Skills Demonstrated

- PostgreSQL administration
- SQL development
- PL/pgSQL function development
- Database transaction management
- Financial business logic implementation
- Input validation
- Database access control
- Transaction isolation
- Error handling
- Savepoints and rollback operations
- Positive and negative test cases
- Financial reconciliation
- Relational database querying
- Data integrity validation
- Technical documentation

---

## Outcome

This phase established a database-level payment allocation mechanism and documented its behavior across multiple financial testing scenarios.

The implementation provides a foundation for partial payment management, outstanding balance calculations, financial reporting, electronic receipt generation, and automated financial auditing.

External payment gateway integration and live financial transaction processing are outside the scope of this testing phase.
