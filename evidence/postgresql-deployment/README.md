# PostgreSQL Deployment

## Overview

This section documents the deployment of PostgreSQL 18 using Docker Compose on an Ubuntu Server virtual machine as part of the Mi Equipo financial management application.

The objective was to establish a persistent, containerized database environment with controlled filesystem permissions, protected credentials and validated service configuration.

## Technologies Used

| Technology | Purpose |
|---|---|
| Ubuntu Server | Database hosting environment |
| Docker | Containerized database deployment |
| Docker Compose | Service configuration and management |
| PostgreSQL 18 | Relational database management |
| OpenSSL | Cryptographically secure credential generation |
| Linux filesystem permissions | Access restriction |
| Git | Sensitive file exclusion rules |

## 1. Environment Preparation

The server environment was reviewed before PostgreSQL deployment to establish the necessary infrastructure and storage requirements.

A dedicated deployment directory was created to maintain database configuration files and separate sensitive credentials.

```bash
mkdir -p ~/mi-equipo/database
cd ~/mi-equipo/database
```

## 2. Persistent Storage

A dedicated Docker volume was created to support PostgreSQL data persistence across container replacement.

| Resource | Configuration |
|---|---|
| Container | mi-equipo-postgres |
| Database | mi_equipo |
| Docker image | postgres:18 |
| Named volume | mi-equipo-postgres-data |
| Database port | 5432/TCP |

Persistent storage was provisioned separately from the container lifecycle.

## 3. Credential Management and Secret Protection

A dedicated directory was created with owner-only access permissions.

```bash
mkdir -m 700 secrets
```

Sensitive files were added to Git exclusion rules.

```gitignore
secrets/
.env
```

A random database credential was generated using OpenSSL with restrictive filesystem permissions.

```bash
(
  umask 077
  set -C
  openssl rand -hex 32 > secrets/postgres_password
)
```

The credential was verified without displaying its contents.

```bash
ls -l secrets/
wc -c secrets/postgres_password
cat .gitignore
```

### Security Controls

| Control | Implementation |
|---|---|
| Random credential generation | 32 random bytes encoded as hexadecimal |
| Directory permissions | 700 |
| Credential file permissions | 600 |
| Restrictive file creation mask | 077 |
| Accidental overwrite protection | Shell noclobber option |
| Version control exclusions | secrets/ and .env |
| Credential verification | File size and permission inspection |

## 4. Docker Compose Configuration

Docker Compose was used to define and manage the PostgreSQL service.

The configuration was validated before deployment.

```bash
sudo docker compose config --quiet
```

The configured service was identified using:

```bash
sudo docker compose config --services
```

The configuration validation completed successfully and identified the database service.

## 5. Container Deployment and Validation

The PostgreSQL container was deployed and its operational status was inspected.

```bash
sudo docker ps
sudo docker volume ls
```

The running container reported a healthy status, and the dedicated PostgreSQL volume was present.

## 6. Deployment Evidence

| Screenshot | Description |
|---|---|
| 83 | Predeployment environment verification |
| 84 | Persistent volume creation |
| 85 | Volume storage encryption inspection |
| 86 | Deployment directory permissions |
| 87 | Secure credential generation |
| 88 | Docker Compose configuration validation |
| 89 | Initial PostgreSQL container deployment |
| 90 | Database initialization and readiness verification |
| 91 | Storage and network verification |
| 92 | Initial database and role verification |

## 7. Security Considerations

The deployment incorporated the following practices:

- Separation of database credentials from application configuration files.
- Restrictive Linux filesystem permissions.
- Cryptographically secure random credential generation.
- Sensitive file exclusion from version control.
- Configuration validation before service deployment.
- Persistent database storage provisioning.
- Container health monitoring.

## 8. Lessons Learned

This deployment provided practical experience in containerized database administration, Linux access controls, credential management and infrastructure validation.

One important lesson was the distinction between container availability and data persistence. A healthy database container confirms service availability at the time of inspection, while persistent storage and independently verified backups address different recovery requirements.

The deployment also demonstrated the importance of validating configuration files and protecting credentials throughout the development lifecycle.

## Deployment Status

**PostgreSQL 18 deployed and operational in the laboratory environment.**

Subsequent development phases address database access controls, relational schema design, financial transaction processing, auditing and application-level authorization.
