# PostgreSQL Deployment

## Overview

This section documents the deployment of PostgreSQL 18 using Docker Compose on an Ubuntu Server virtual machine as part of the Mi Equipo financial management application.

The objective was to establish a persistent, containerized relational database environment with secure credential management, restricted filesystem permissions and validated service configuration.

## Objectives

- Prepare the server environment for database deployment.
- Configure persistent database storage.
- Verify storage encryption.
- Implement secure credential management.
- Configure and validate Docker Compose.
- Deploy PostgreSQL 18.
- Verify database initialization and service availability.
- Inspect database storage, networking and administrative roles.

## Technologies Used

| Technology | Purpose |
|---|---|
| Ubuntu Server | Database hosting environment |
| Docker | Containerized database deployment |
| Docker Compose | Service configuration and management |
| PostgreSQL 18 | Relational database management |
| OpenSSL | Cryptographically secure credential generation |
| Linux | Filesystem permissions and access controls |
| Git | Sensitive file exclusion |

---

## 1. Predeployment Environment Verification

Before deploying PostgreSQL, I inspected the existing server environment to verify its readiness for database deployment.

This assessment helped establish the infrastructure baseline and confirm the availability of the required containerization components.

![PostgreSQL Predeployment Environment Verification](./83-postgresql-predeployment-environment-verification.png)

---

## 2. Persistent Volume Creation

I provisioned a dedicated Docker volume to maintain PostgreSQL data independently of the database container lifecycle.

Persistent storage allows database files to remain available when a container is removed and recreated, provided the volume is retained.

| Property | Configuration |
|---|---|
| Volume Name | mi-equipo-postgres-data |
| Storage Driver | Local |
| Purpose | Persistent PostgreSQL storage |

![PostgreSQL Persistent Volume Creation](./84-postgresql-persistent-volume-creation.png)

---

## 3. Storage Encryption Verification

I inspected the underlying storage environment to determine whether the PostgreSQL volume was located on encrypted storage.

This verification was performed because the application is intended to handle personal information and financial records.

The security objectives included protecting sensitive information against unauthorized offline access and establishing a foundation for data-at-rest protection.

![PostgreSQL Volume Storage Encryption Verification](./85-postgresql-volume-storage-encryption-verification.png)

---

## 4. Deployment Directory and Filesystem Permissions

I created a dedicated directory structure to organize the PostgreSQL deployment configuration and sensitive credentials.

Restrictive filesystem permissions were applied to the secrets directory to prevent unauthorized access by other standard users.

### Directory Permissions

| User Category | Read | Write | Execute |
|---|---|---|---|
| Owner | Yes | Yes | Yes |
| Group | No | No | No |
| Others | No | No | No |

The secrets directory was configured with 700 permissions, restricting access to its owner.

![PostgreSQL Deployment Directory Permissions](./86-postgresql-deployment-directory-permissions.png)

---

## 5. Secure Credential Generation

I generated a cryptographically secure random PostgreSQL credential using OpenSSL and implemented restrictive filesystem permissions to protect the credential file.

Sensitive credentials were stored separately from the Docker Compose configuration and excluded from version control through Git exclusion rules.

The credential was verified through its file size and permissions without displaying its contents.

### Security Controls

| Control | Implementation |
|---|---|
| Credential Generation | OpenSSL |
| Random Data | 32 bytes |
| Credential Length | 64 hexadecimal characters |
| Directory Permissions | 700 |
| Credential File Permissions | 600 |
| File Creation Mask | 077 |
| Accidental Overwrite Protection | Shell noclobber option |
| Sensitive File Exclusions | secrets/ and .env |

![PostgreSQL Secure Credential Generation](./87-postgresql-secure-credential-generation.png)

---

## 6. Docker Compose Configuration and Validation

I configured Docker Compose to manage the PostgreSQL database service.

Before deployment, I validated the configuration to identify potential syntax and configuration errors.

This process helped reduce the likelihood of preventable container startup failures and confirmed that Docker Compose recognized the intended database service.

### Validation Results

| Validation | Result |
|---|---|
| Docker Compose Configuration | Passed |
| Service Identification | Passed |
| Configured Service | database |

![PostgreSQL Docker Compose Configuration Validation](./88-postgresql-docker-compose-configuration-validation.png)

---

## 7. Initial PostgreSQL Container Deployment

After validating the Docker Compose configuration, I deployed the PostgreSQL database container within the Ubuntu Server environment.

Containerization provided a consistent deployment environment while supporting independent management of database storage and service configuration.

### Deployment Configuration

| Component | Configuration |
|---|---|
| Database Engine | PostgreSQL 18 |
| Docker Image | postgres:18 |
| Container Name | mi-equipo-postgres |
| Database Name | mi_equipo |
| Service Name | database |
| Database Port | 5432/TCP |
| Persistent Volume | mi-equipo-postgres-data |

![PostgreSQL Initial Container Deployment](./89-postgresql-container-initial-deployment.png)

---

## 8. Database Initialization and Readiness Verification

Following deployment, I inspected the database initialization process and verified the operational status of the PostgreSQL container.

The objective was to confirm that the database service had initialized successfully and was ready to accept connections.

### Validation Objectives

- Confirm successful container startup.
- Verify PostgreSQL initialization.
- Inspect database service readiness.
- Identify potential startup errors.
- Confirm container health status.

![PostgreSQL Initialization and Readiness Verification](./90-postgresql-initialization-and-readiness-verification.png)

---

## 9. Storage and Network Verification

I inspected the PostgreSQL container's storage and networking configuration to evaluate its integration with the existing Docker infrastructure.

This inspection helped establish how the database service communicates within the containerized environment and where its persistent data is stored.

### Validation Objectives

- Identify the PostgreSQL container.
- Verify persistent storage configuration.
- Inspect container network configuration.
- Review database port configuration.
- Identify unintended service exposure.

![PostgreSQL Storage and Network Verification](./91-postgresql-storage-and-network-verification.png)

---

## 10. Initial Database and Role Verification

I inspected the PostgreSQL database environment and administrative roles to establish a baseline before implementing application-specific access controls.

This baseline supported the subsequent configuration of database ownership, role-based access control and least-privilege permissions.

### Validation Objectives

- Verify database availability.
- Identify existing PostgreSQL roles.
- Review initial administrative privileges.
- Establish a database security baseline.
- Prepare for application-specific role configuration.

![PostgreSQL Initial Database and Role Verification](./92-postgresql-initial-database-and-role-verification.png)

---

## Security Considerations

The following security practices were incorporated into the deployment process:

- Cryptographically secure credential generation.
- Restricted Linux filesystem permissions.
- Separation of sensitive credentials from deployment configuration.
- Sensitive file exclusion from version control.
- Storage encryption inspection.
- Docker Compose configuration validation.
- Container health and service readiness verification.
- Database role and privilege inspection.

---

## Skills Demonstrated

| Category | Skills |
|---|---|
| Linux Administration | Directory management and filesystem permissions |
| Containerization | Docker deployment, Docker Compose and persistent volumes |
| Database Administration | PostgreSQL deployment, initialization and role inspection |
| Cybersecurity | Credential protection, access control and storage encryption inspection |
| Networking | Container networking and database port inspection |
| Troubleshooting | Configuration validation and service readiness verification |
| Technical Documentation | Implementation evidence and structured validation |

---

## Lessons Learned

This implementation provided practical experience in deploying and managing a containerized relational database environment.

I learned how Docker volumes separate persistent database storage from the lifecycle of individual containers and why independent database backups remain necessary.

I also gained experience generating credentials securely, restricting filesystem access and verifying sensitive files without exposing their contents.

Validating the Docker Compose configuration before deployment reinforced the importance of identifying configuration issues early in the implementation process.

Finally, inspecting the database environment before introducing application-specific roles established a foundation for implementing least-privilege access controls.

---

## Deployment Status

**Completed — PostgreSQL 18 deployed and operational in the laboratory environment.**

## Next Phase

PostgreSQL security configuration, authentication testing, role-based access control, schema ownership and least-privilege implementation.

---

[Return to Main Project README](../../README.md)
