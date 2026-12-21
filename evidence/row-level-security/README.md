# PostgreSQL Row-Level Security and Access Control

## Overview

This phase focuses on implementing and evaluating PostgreSQL Row-Level Security (RLS) as an additional layer of protection for the Mi Equipo application database.

Row-Level Security allows PostgreSQL to control which individual records a database role can access or modify.

This capability is particularly important for Mi Equipo because multiple coaches will eventually share the same database infrastructure while managing independent teams, players, and financial information.

The initial implementation focuses on establishing a security baseline, evaluating default-deny behavior, preventing unauthorized modifications, and testing selective access to database records.

## Objectives

- Establish a Row-Level Security baseline.
- Evaluate default-deny access control.
- Prevent unauthorized record modifications.
- Test selective access to database records.
- Reduce unnecessary exposure of sensitive information.
- Establish a foundation for coach-specific data isolation.
- Implement defense-in-depth security principles.

## Technologies Used

- Ubuntu Server
- PostgreSQL
- SQL
- PostgreSQL Interactive Terminal (psql)
- Row-Level Security (RLS)
- Role-Based Access Control (RBAC)
- Database Security Policies

---

## 1. Row-Level Security Baseline

Before implementing additional access restrictions, the existing database security configuration was reviewed to establish a baseline.

Establishing a baseline provides a reference point for evaluating changes in database behavior following the implementation of security controls.

The assessment focused on existing record accessibility and Row-Level Security configuration.

### Initial Security Baseline

![Row-Level Security Baseline](./199-postgresql-row-level-security-baseline.png)

---

## 2. Default-Deny Access Control

Row-Level Security was evaluated using a default-deny security model.

When PostgreSQL Row-Level Security is enabled and no applicable policies authorize access, database roles subject to RLS are denied access to protected rows by default.

This behavior supports a restrictive security architecture in which access must be explicitly authorized.

### Security Objectives

- Prevent unrestricted access to application records.
- Reduce unnecessary data exposure.
- Require explicit authorization policies.
- Support the principle of least privilege.
- Establish restrictive default access behavior.

### Default-Deny Access Control Testing

![RLS Default Deny Access Control](./200-postgresql-rls-default-deny-access-control.png)

---

## 3. Unauthorized Modification Prevention

Controlled testing was conducted to evaluate whether unauthorized database operations could modify protected records.

Preventing unauthorized modifications is essential for maintaining the integrity of application information, particularly when multiple users share the same database infrastructure.

The testing process focused on evaluating database-enforced restrictions against unauthorized record changes.

### Unauthorized Modification Testing

![RLS Unauthorized Modification Prevention](./201-postgresql-rls-unauthorized-modification-prevention.png)

---

## 4. Selective Row Access Verification

Selective access testing was conducted to evaluate how Row-Level Security policies could authorize access to specific records while restricting access to other information within the same table.

This capability establishes a foundation for implementing coach-specific authorization policies throughout the application.

### Intended Application Scenario

Within the Mi Equipo application, individual coaches should only have access to information associated with their authorized resources.

| Resource | Coach A | Coach B |
|---|---|---|
| Coach A's teams | Authorized | Denied |
| Coach B's teams | Denied | Authorized |
| Coach A's players | Authorized | Denied |
| Coach B's players | Denied | Authorized |
| Coach A's financial records | Authorized | Denied |
| Coach B's financial records | Denied | Authorized |

This matrix represents the intended authorization architecture for future coach-specific security policies.

### Selective Row Access Testing

![RLS Selective Row Access Verification](./202-postgresql-rls-selective-row-access-verification.png)

---

## Access Control Validation Matrix

| Test Scenario | Expected Security Behavior | Evidence |
|---|---|---|
| Security baseline | Establish existing access behavior | 199 |
| Default-deny enforcement | Restrict access without applicable authorization policies | 200 |
| Unauthorized modification | Prevent unauthorized record changes | 201 |
| Selective row access | Permit access to explicitly authorized records | 202 |

---

## Role-Based Access Control vs. Row-Level Security

The database security architecture incorporates multiple layers of access control.

Role-Based Access Control determines which database objects and operations a role is permitted to use.

Row-Level Security further restricts which individual records are accessible through those permitted operations.

| Security Feature | RBAC | RLS |
|---|---|---|
| Database role permissions | Yes | Depends on role context |
| Table-level access control | Yes | Supplements table privileges |
| Individual record filtering | No | Yes |
| Conditional record access | Limited at the table level | Yes |
| Coach-specific data isolation | Requires additional controls | Supports policy-based isolation |
| Least privilege enforcement | Yes | Yes |

Combining these mechanisms supports a layered authorization architecture capable of restricting both database operations and individual record access.

---

## Cybersecurity Relevance

### Principle of Least Privilege

Database access is restricted according to the operations and records required by an authorized user.

### Defense in Depth

Database-level access policies provide an additional security layer alongside application authentication and authorization controls.

### Data Confidentiality

Restricting record visibility helps protect personal information, team information, and financial records from unauthorized disclosure.

### Data Integrity

Restricting modification privileges helps protect database records against unauthorized changes.

### Multi-Tenant Data Isolation

Row-Level Security provides a mechanism for separating information belonging to different users within shared database tables.

### Broken Access Control Prevention

Database-enforced authorization policies can help mitigate the impact of application-level authorization errors by independently restricting access to protected records.

---

## Security Considerations

The following security principles were addressed during this implementation phase.

- Default-deny access control.
- Principle of least privilege.
- Defense in depth.
- Database-level authorization.
- Unauthorized modification prevention.
- Selective record visibility.
- Data confidentiality.
- Data integrity.
- Multi-tenant data isolation.

Additional considerations for subsequent implementation phases include:

- Secure identification of authenticated coaches.
- Protected authorization context management.
- Dynamic Row-Level Security policies.
- Cross-coach isolation testing.
- Prevention of authorization context manipulation.
- Separation of administrative and application roles.
- Review of database roles capable of bypassing RLS.
- Validation of policies across application tables.

PostgreSQL superusers and roles with BYPASSRLS privileges can bypass Row-Level Security. Table owners also normally bypass RLS unless FORCE ROW LEVEL SECURITY is enabled.

These behaviors must be considered when designing application database roles and evaluating authorization controls.

---

## Technical Skills Demonstrated

- PostgreSQL administration
- SQL development
- Row-Level Security implementation
- Role-based access control
- Database security policy configuration
- Access control testing
- Authorization validation
- Default-deny security architecture
- Unauthorized modification prevention
- Data confidentiality protection
- Data integrity protection
- Multi-tenant database security
- Defense-in-depth architecture
- Least privilege implementation
- Security control verification
- Technical documentation

---

## Outcome

This phase established the initial Row-Level Security foundation for the Mi Equipo PostgreSQL database.

The implementation explored restrictive default access behavior, unauthorized modification prevention, and selective record visibility.

These capabilities provide the foundation for subsequent authentication infrastructure, protected coach authorization contexts, and dynamic security policies designed to isolate information belonging to different coaches.

Complete application-wide coach isolation remains a subsequent implementation and validation objective.
