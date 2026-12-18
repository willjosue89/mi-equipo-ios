# ⚽ Mi Equipo — iOS Soccer Team Financial Management

![Status](https://img.shields.io/badge/Status-In_Development-blue)
![Platform](https://img.shields.io/badge/Platform-iOS-black)
![Server](https://img.shields.io/badge/Server-Ubuntu-orange)
![Infrastructure](https://img.shields.io/badge/Infrastructure-Docker-2496ED)
![Security](https://img.shields.io/badge/Focus-Cybersecurity-green)

## Project Overview

Mi Equipo is an iOS application project designed to help soccer coaches
manage multiple teams, track player payments, monitor expenses and
maintain accurate financial records.

The application is intended primarily for Spanish-speaking soccer
coaches operating in Mexico, with support for Mexican pesos (MXN)
and regional payment methods.

This project documents the Software Development Life Cycle (SDLC),
including requirements gathering, infrastructure deployment,
system architecture, database design, application development,
security testing and deployment.

I am developing this project to gain practical experience in
software development, Linux system administration, networking,
containerization and cybersecurity while addressing a real-world
financial management problem.

---

## Current Project Status

**Active Development — Infrastructure Foundation Completed**

The Ubuntu Server laboratory environment has been deployed,
hardened and prepared for containerized application services.

Docker installation, service validation, network segmentation,
DNS resolution and controlled connectivity testing have been
completed and documented.

The next milestone is PostgreSQL database deployment and
secure database configuration.

| Milestone | Status |
|---|---|
| Requirements Gathering | ✅ Completed |
| Software Requirements Specification | 📝 Drafted |
| Ubuntu Server Deployment | ✅ Completed |
| Disk Encryption | ✅ Completed |
| SSH Hardening | ✅ Completed |
| Firewall Configuration | ✅ Completed |
| Docker Installation | ✅ Completed |
| Server Patch Management | ✅ Completed |
| Container Networking | ✅ Completed |
| Network Segmentation Testing | ✅ Completed |
| Infrastructure Recovery Snapshots | ✅ Completed |
| PostgreSQL Deployment | ⏳ Next |
| Database Design | ⬜ Planned |
| Backend API Development | ⬜ Planned |
| iOS Application Development | ⬜ Planned |
| Payment Integration | ⬜ Planned |
| Application Security Testing | ⬜ Planned |
| Production Deployment | ⬜ Planned |

---

## Technical Portfolio and Evidence

The following sections document the infrastructure implementation,
technical procedures, troubleshooting activities and validation results.

| Documentation | Technical Areas | Evidence |
|---|---|---|
| [Ubuntu Server Deployment and Hardening](evidence/server-setup/) | Virtualization, Linux, LUKS, SSH, UFW | 04–47 |
| [Docker Installation](evidence/docker-installation/) | Containerization, APT, GPG, Docker Engine | 48–60 |
| [Server Maintenance](evidence/server-maintenance/) | Patch management, service and firewall validation | 61–64 |
| [Docker Networking and Security Testing](evidence/docker-networking/) | DNS, ICMP, TCP, network segmentation and troubleshooting | 65–82 |

Each section contains implementation details and supporting
technical evidence.

[View All Technical Evidence](evidence/)

[View Project Documentation](docs/)

---

## Problem Statement

Managing multiple soccer teams can involve significant
administrative work, including tracking membership fees,
outstanding balances, individual expenses and payment histories.

Manual recordkeeping can introduce human error, duplicate
transactions and financial discrepancies.

Coaches may also experience difficulty maintaining historical
records, reconciling payments and communicating outstanding
balances to players.

## Proposed Solution

Develop a centralized mobile application that simplifies financial
management while incorporating cybersecurity principles,
automation and data protection.

The application will provide coaches with a consolidated view of
team finances, individual player balances, transaction histories
and operational expenses.

---

## Technology Stack

### Implemented Infrastructure

| Technology | Purpose |
|---|---|
| Ubuntu Linux | Development workstation |
| Ubuntu Server | Application infrastructure |
| Oracle VirtualBox | Server virtualization |
| LUKS2 | Disk encryption |
| OpenSSH | Remote server administration |
| Ed25519 | SSH public-key authentication |
| UFW | Host firewall management |
| Docker Engine | Container runtime |
| Docker Compose | Multi-container management tooling |
| Docker Buildx | Container image building |
| Alpine Linux | Lightweight container testing |
| BusyBox | Network diagnostics and HTTP testing |
| GitHub | Version control and documentation |

### Planned Application Technologies

| Component | Technology | Status |
|---|---|---|
| Database | PostgreSQL | Planned |
| Backend API | To be determined | Pending |
| Mobile Application | Native iOS | Planned |
| User Interface | To be determined | Pending |
| Authentication | To be determined | Pending |
| Payment Processing | Provider evaluation | Pending |
| Cloud Storage | Provider evaluation | Pending |
| Production Hosting | To be determined | Pending |

Technology decisions will consider security, compatibility,
maintainability, scalability and operating costs.

---

## Infrastructure Architecture

### Current Laboratory Environment

```mermaid
flowchart TD
    A[Ubuntu Development Workstation]
    B[Oracle VirtualBox]
    C[Ubuntu Server VM]
    D[OpenSSH and UFW]
    E[Docker Engine]
    F[Default Docker Bridge]
    G[Mi Equipo Application Network]
    H[Future Application Services]

    A --> B
    B --> C
    A -->|SSH via local port 2222| D
    D --> C
    C --> E
    E --> F
    E --> G
    G -. Planned .-> H
```

### Server Configuration

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Architecture | AMD64 |
| Virtual CPUs | 2 |
| Allocated Memory | 4 GB |
| Virtual Disk Capacity | 40 GB |
| Virtualization | Oracle VirtualBox |
| Network Mode | NAT |
| Disk Encryption | LUKS2 |
| Remote Administration | SSH |
| Container Platform | Docker |

### Network Configuration

| Network | Subnet | Purpose |
|---|---|---|
| VirtualBox NAT | 10.0.2.0/24 | Server connectivity |
| Docker Default Bridge | 172.17.0.0/16 | Default container networking |
| Mi Equipo Network | 172.18.0.0/16 | Future application services |

A separate 172.19.0.0/16 network was temporarily deployed
for segmentation testing and removed following validation.

---

## Planned Application Architecture

```mermaid
flowchart TD
    A[iOS Application]
    B[HTTPS API]
    C[Authentication and Authorization]
    D[Backend Services]
    E[PostgreSQL Database]
    F[Payment Provider]
    G[Encrypted Backup Storage]
    H[Receipt and Notification Services]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    D --> H
    E --> G
```

This diagram represents the proposed application architecture.
Individual services and integration methods remain subject to
design review and security assessment.

The mobile application will communicate with backend services
through an authenticated API. Direct mobile access to the database
is outside the intended design.

---

## Security Controls Implemented

The following controls have been configured and validated
within the development laboratory.

| Security Control | Implementation | Status |
|---|---|---|
| Disk Encryption | LUKS2 encrypted storage | ✅ Implemented |
| Remote Administration | OpenSSH | ✅ Implemented |
| SSH Authentication | Ed25519 public keys | ✅ Tested |
| SSH Password Authentication | Disabled and negative-tested | ✅ Tested |
| Host Firewall | UFW | ✅ Implemented |
| Inbound Traffic | Default deny policy | ✅ Configured |
| SSH Source Restriction | Restricted UFW rule | ✅ Configured |
| Package Management | Security updates applied | ✅ Completed |
| Container Networking | Dedicated bridge network | ✅ Implemented |
| Network Segmentation | Controlled connectivity tests | ✅ Tested |
| Recovery Points | VirtualBox snapshots | ✅ Created |

These controls apply to the current laboratory infrastructure.
Application-level security controls and production security
requirements will be addressed during future development.

---

## Network Security Testing

I deployed three temporary containers across two user-defined
Docker bridge networks to evaluate connectivity and segmentation.

```mermaid
flowchart TD
    A[Docker Engine]
    B[Application Network]
    C[Isolated Network]
    D[Test Backend]
    E[Test Internal Service]
    F[Isolated Container]

    A --> B
    A --> C
    B --> D
    B --> E
    C --> F
    D <-->|HTTP successful| E
    F -. HTTP timeout .-> E
```

### Validation Results

| Test | Observed Result | Status |
|---|---|---|
| Same-network ICMP | 0% packet loss | ✅ Passed |
| Same-network DNS | Successful resolution | ✅ Passed |
| Same-network HTTP | Successful response | ✅ Passed |
| Isolated gateway connectivity | 0% packet loss | ✅ Passed |
| Cross-network ICMP | 100% packet loss | ✅ Passed |
| Cross-network DNS | Unresolved | ✅ Passed |
| Cross-network TCP 8080 | Connection timeout | ✅ Passed |

The tests demonstrated communication within the application
network and isolation for the specific cross-network traffic
evaluated.

![TCP Network Isolation Validation](evidence/docker-networking/80-docker-tcp-network-isolation-validation.png)

[View Complete Network Security Testing](evidence/docker-networking/)

---

## Troubleshooting Experience

Throughout infrastructure deployment, I encountered technical
issues that required investigation, corrective action and
verification.

### Case Study — HTTP Service Failure

**Problem**

An internal HTTP service failed to start inside a lightweight
Alpine Linux container.

**Investigation**

- Reviewed container execution errors.
- Inspected installed BusyBox utilities.
- Identified the operating system version.
- Examined listening TCP sockets.
- Distinguished connection refusal from connection timeout.

**Root Cause**

The container image lacked the required HTTP server executable.

**Corrective Action**

Installed the missing busybox-extras dependency and started
the HTTP service.

**Verification**

Confirmed that TCP port 8080 entered the LISTEN state,
validated successful internal HTTP communication and
repeated network isolation testing.

[View Troubleshooting Evidence](evidence/docker-networking/)

---

## Infrastructure Recovery

Virtual machine snapshots were created at significant
infrastructure milestones to support laboratory recovery.

| Snapshot | Purpose |
|---|---|
| 01-Hardened-Ubuntu-Server-Baseline | Encrypted and hardened server baseline |
| 02-Docker-Infrastructure-Validated | Validated Docker infrastructure and networking |

![Docker Infrastructure Snapshot](evidence/docker-networking/82-docker-infrastructure-snapshot.png)

Independent backups and recovery testing are planned
for future database and application deployment.

---

## Planned Application Features

### Team Management

- Multiple team management
- Individual player profiles
- Player photographs
- Player positions and dates of birth
- Seasonal records and historical data
- Player activation and deactivation

### Financial Management

- Automated balance calculations
- Partial payment processing
- Customizable membership fees
- Expense tracking
- Financial reports in PDF and Excel
- Transaction history and audit trails
- Refund management
- Duplicate payment detection
- Outstanding balance monitoring

### Payment Integration

- Cash payment registration
- Bank transfers through SPEI
- Online payment links
- Contactless card payments
- Automated payment reconciliation
- WhatsApp receipts and reminders

### Security and Data Protection

- User authentication
- Biometric authentication through Face ID
- PIN-based access
- AES-256 encrypted backups
- Automatic session locking
- Secure API communication
- Data integrity validation
- Backup and recovery procedures
- Secure credential management

### Additional Features

- Offline functionality
- Cloud synchronization
- Customizable notifications
- Light and dark modes
- Spanish-language interface
- Mexican peso (MXN) support

---

## Cybersecurity Objectives

Security considerations will be incorporated throughout
the application development lifecycle.

### Core Security Principles

- Confidentiality, Integrity and Availability (CIA Triad)
- Principle of Least Privilege
- Defense in Depth
- Secure Software Development Life Cycle (SSDLC)
- Encryption at rest and in transit
- Authentication and authorization
- Secure credential management
- Logging and auditing
- Threat modeling
- Disaster recovery planning

### Future Security Implementation

- Database access restrictions
- Separation of administrative and application privileges
- Secure environment configuration
- API authentication and authorization
- Input validation
- SQL injection prevention
- Dependency vulnerability assessments
- Sensitive data protection
- Audit logging
- Encrypted database backups
- Backup restoration testing
- Payment transaction integrity validation

---

## Development Roadmap

| Phase | Description | Status |
|---|---|---|
| 01 | Requirements Gathering | ✅ Completed |
| 02 | Software Requirements Specification | 📝 Drafted |
| 03 | System Architecture | 🔄 In Progress |
| 04 | Virtualized Server Deployment | ✅ Completed |
| 05 | Server Hardening | ✅ Completed |
| 06 | Docker Infrastructure | ✅ Completed |
| 07 | Container Networking and Testing | ✅ Completed |
| 08 | PostgreSQL Deployment | ⏳ Next |
| 09 | Database Design and Access Controls | ⬜ Planned |
| 10 | Backup and Recovery Implementation | ⬜ Planned |
| 11 | Backend API Development | ⬜ Planned |
| 12 | UI/UX Design | ⬜ Planned |
| 13 | iOS Application Development | ⬜ Planned |
| 14 | Payment Integration | ⬜ Planned |
| 15 | Application Security Implementation | ⬜ Planned |
| 16 | Functional and Security Testing | ⬜ Planned |
| 17 | Production Deployment | ⬜ Planned |
| 18 | Maintenance and Improvements | ⬜ Planned |

---

## Technical Skills Demonstrated

### System Administration

- Ubuntu Server installation and configuration
- Linux command-line administration
- Virtual machine management
- Storage encryption
- Package and dependency management
- Patch management
- Systemd service administration
- Remote server administration

### Networking

- IPv4 addressing and subnetting
- NAT and port forwarding
- Routing table analysis
- Virtual network interfaces
- DNS resolution
- Bridge networking
- ICMP and TCP connectivity testing

### Cybersecurity

- Server hardening
- SSH public-key authentication
- Firewall configuration
- Network segmentation
- Security control validation
- Positive and negative testing
- Infrastructure recovery planning

### Containerization

- Docker Engine installation
- Container lifecycle management
- Docker image management
- Custom bridge networks
- Container service discovery
- Container troubleshooting

### Professional Skills

- Requirements gathering
- Technical documentation
- Root cause analysis
- Structured troubleshooting
- Change validation
- Evidence collection
- Version control

---

## Project Documentation

### Infrastructure Documentation

- [Ubuntu Server Deployment and Hardening](evidence/server-setup/)
- [Docker Installation and Verification](evidence/docker-installation/)
- [Server Maintenance and Patch Management](evidence/server-maintenance/)
- [Docker Networking and Security Testing](evidence/docker-networking/)

### Application Documentation

- [Project Documentation Directory](docs/)
- Software Requirements Specification (Drafted)
- System Architecture Diagrams (In Progress)
- Entity Relationship Diagrams (Planned)
- Database Schema (Planned)
- API Documentation (Planned)
- Threat Models (Planned)
- Application Security Assessment (Planned)
- Functional Test Cases (Planned)

---

## Lessons Learned

- Virtualization provides a controlled environment for
  infrastructure deployment and experimentation.

- SSH configuration changes should be validated through
  successful and unsuccessful authentication attempts.

- Security updates should be followed by service and
  configuration validation.

- Container networking introduces virtual interfaces,
  routing and service discovery considerations.

- Successful network connectivity does not guarantee
  application availability.

- Network segmentation requires controlled testing of
  both permitted and restricted communication paths.

- Root cause analysis helps distinguish application
  failures from network-related issues.

- Technical documentation supports reproducibility,
  troubleshooting and future maintenance.

---

## Privacy and Security

This repository is intended for educational and professional
portfolio purposes.

Application demonstrations and financial testing will use
fictional data.

The following information will be excluded from published
project materials:

- Real player and customer records
- Real financial transactions
- Payment card information
- Passwords and authentication tokens
- Private cryptographic keys
- Database credentials
- API secrets
- Production configuration secrets

The current infrastructure is a development laboratory.
Production deployment will require additional security,
privacy and operational assessments.

---

## Author

**William Salvador**

- Cybersecurity Student — University of Maryland Global Campus
- CompTIA A+ Certified
- CompTIA Network+ Certified
- U.S. Army Veteran
- Bilingual — English and Spanish

[GitHub Profile](https://github.com/willjosue89)

### Related Projects

[Custom PC Build & Linux Workstation](https://github.com/willjosue89/Custom-PC-Build-Linux-workstation)

The custom-built Linux workstation serves as the development
and virtualization environment for Mi Equipo.

---

## Next Milestone

### PostgreSQL Database Infrastructure

The next development phase will focus on:

- PostgreSQL container deployment
- Persistent database storage
- Database user and role management
- Network access restrictions
- Secure credential configuration
- Database connectivity validation
- Backup and restoration testing
- Relational database design
