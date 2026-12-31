# Backend Deployment

## Overview

This section documents the initial backend infrastructure deployment for Mi Equipo, an iOS financial management application designed for soccer coaches.

Following the implementation and security validation of the PostgreSQL database environment, I began developing the backend infrastructure responsible for supporting communication between the future iOS application and the database.

I deployed a containerized FastAPI backend using Docker within an Ubuntu Server environment.

The deployment process included building a versioned Docker image, configuring container networking, restricting API exposure, validating application availability, verifying non-root execution and testing internal PostgreSQL network connectivity.

The objective was to establish a controlled backend development environment before implementing database authentication, application authorization and protected API endpoints.

## Objectives

- Build a containerized FastAPI backend.
- Create a versioned Docker image.
- Deploy the backend within the existing Docker network.
- Restrict API port exposure to the local server.
- Configure automatic container restart behavior.
- Validate backend API availability.
- Verify non-root container execution.
- Confirm internal Docker DNS resolution.
- Establish TCP connectivity between the backend and PostgreSQL.
- Prepare the infrastructure for secure database integration.

## Technologies and Infrastructure

| Technology | Purpose |
|---|---|
| Ubuntu Server | Backend and database hosting environment |
| VMware | Server virtualization |
| SSH | Remote server administration |
| Docker | Application containerization |
| Python | Backend application development |
| FastAPI | REST API framework |
| Uvicorn | ASGI application server |
| PostgreSQL 18 | Relational database management |
| Docker Networking | Inter-container communication |
| Docker DNS | Container hostname resolution |
| HTTP | API communication and health verification |
| TCP/IP | Database network connectivity |
| Linux User Permissions | Non-root execution and privilege restriction |

## Infrastructure Architecture

The backend and database operate within separate Docker containers connected to the same internal Docker network.

The backend provides the application service layer, while PostgreSQL maintains responsibility for relational data storage, financial integrity and database authorization.

| Infrastructure Component | Configuration |
|---|---|
| Project | Mi Equipo |
| Host Operating System | Ubuntu Server |
| Backend Framework | FastAPI |
| Application Server | Uvicorn |
| Backend Image | mi-equipo-backend:0.1.0 |
| Backend Container | mi-equipo-backend |
| Database Container | mi-equipo-postgres |
| Database Engine | PostgreSQL 18 |
| Docker Network | mi-equipo-network |
| Backend Host Address | 127.0.0.1 |
| Backend Port | 8000 |
| PostgreSQL Internal Port | 5432 |
| Container Runtime User | appuser |
| Container Runtime UID | 999 |
| Container Runtime Group | appgroup |
| Container Runtime GID | 999 |
| Restart Policy | unless-stopped |

## 1. Backend Docker Image Build

I built a dedicated Docker image for the Mi Equipo backend application.

The image packages the Python application and its required runtime dependencies into a consistent deployment environment.

I assigned a versioned image tag to distinguish the initial backend implementation from future development releases.

| Image Attribute | Configuration |
|---|---|
| Image Name | mi-equipo-backend |
| Image Version | 0.1.0 |
| Backend Language | Python |
| Application Framework | FastAPI |
| Application Server | Uvicorn |

Using a versioned Docker image provides a consistent reference for deployment, troubleshooting and future application updates.

The image serves as the foundation for the backend container and allows the application environment to be recreated independently of the host operating system's installed Python packages.

![Backend Docker Image Build](./363-backend-docker-image-build.png)

## 2. Backend Container Deployment

Following the Docker image build, I deployed the backend as a dedicated container within the existing Mi Equipo infrastructure.

The container was connected to the same Docker network as the PostgreSQL database to support internal service communication.

I configured the backend to publish its API port through the Ubuntu Server loopback interface.

| Deployment Attribute | Configuration |
|---|---|
| Container Name | mi-equipo-backend |
| Docker Image | mi-equipo-backend:0.1.0 |
| Network | mi-equipo-network |
| Host Binding | 127.0.0.1 |
| Host Port | 8000 |
| Container Port | 8000 |
| Protocol | TCP |
| Restart Policy | unless-stopped |
| Deployment Mode | Detached |

### Restricted API Exposure

The API port was bound to the local loopback address to limit direct network exposure during development.

This configuration allows the backend to be tested locally from the Ubuntu Server environment while avoiding unnecessary publication of the API port across external host interfaces.

### Container Availability

The configured restart policy allows Docker to restart the backend following unexpected container termination or Docker service restarts, subject to the behavior of the `unless-stopped` policy.

The deployment established two independently managed application services.

- The FastAPI backend container.
- The PostgreSQL database container.

![Backend Container Deployment](./364-backend-container-deployment.png)

## 3. Backend API Health Verification

After deploying the backend container, I performed an HTTP health check to verify that the application was running and responding to local requests.

The health endpoint was accessed through the loopback interface on port 8000.

| Health Check Attribute | Result |
|---|---|
| Endpoint | /health |
| Host Address | 127.0.0.1 |
| Port | 8000 |
| HTTP Response | 200 OK |
| Application Server | Uvicorn |
| Content Type | application/json |
| Application Status | Healthy |

The backend successfully returned an HTTP 200 response with a JSON health status.

This confirmed that the application process was operational and that the configured Docker port mapping supported local HTTP communication.

The health endpoint established an initial mechanism for application availability monitoring and future troubleshooting.

Database authentication and database-dependent application readiness were evaluated separately.

![Backend API Health Verification](./365-backend-api-health-verification.png)

## 4. Non-Root Container Execution Verification

I evaluated the operating system identity used within the backend container to verify that the configured runtime account did not possess root privileges.

The container returned the following user and group information.

| Security Attribute | Verified Value |
|---|---|
| Runtime Username | appuser |
| User Identifier | 999 |
| Primary Group | appgroup |
| Group Identifier | 999 |
| Root User Identifier | 0 |
| Execution Identity | Non-root |

The verification confirmed that commands executed under the container's configured default user operated with a non-root identity.

### Security Importance

Running application workloads under a restricted operating system account supports the principle of least privilege.

A non-root execution model reduces unnecessary administrative capabilities within the container and limits access to resources requiring elevated permissions.

This configuration contributes to container hardening alongside network restrictions, database access controls and future application authorization mechanisms.

Additional runtime controls and container security assessments remain important for production deployment.

![Backend Non-Root Execution Verification](./366-backend-non-root-execution-verification.png)

## 5. Backend-to-Database Network Connectivity

I performed network connectivity testing from within the backend container to verify communication with the PostgreSQL database container.

The validation included internal hostname resolution and TCP connection establishment.

### Internal DNS Resolution

The backend successfully resolved the PostgreSQL container hostname through the Docker network.

| Network Attribute | Result |
|---|---|
| Source Container | mi-equipo-backend |
| Destination Hostname | mi-equipo-postgres |
| Docker Network | mi-equipo-network |
| DNS Resolution | Successful |

Using the database container hostname allows the application to reference the database service without depending on a permanently assigned container IP address.

### PostgreSQL TCP Connectivity

Following successful hostname resolution, I tested whether the backend container could establish a TCP connection with the PostgreSQL service.

| Connectivity Attribute | Result |
|---|---|
| Destination Service | PostgreSQL |
| Destination Port | 5432 |
| Transport Protocol | TCP |
| Connection Timeout | 5 seconds |
| TCP Connection | Successful |

The backend successfully established a network connection with PostgreSQL through the internal Docker network.

This validation confirmed that the network path between the application and database services was operational.

Database authentication, authorization and access to protected records required additional validation during subsequent implementation phases.

![Backend Database Network Connectivity](./367-backend-database-network-connectivity.png)

## Deployment Validation Summary

| Validation | Observed Result | Status |
|---|---|---|
| Backend Docker image | Version 0.1.0 deployed | ✅ Passed |
| Backend container deployment | Container running | ✅ Passed |
| PostgreSQL container availability | Healthy status reported | ✅ Passed |
| Internal Docker network | Backend connected | ✅ Passed |
| API port configuration | Bound to 127.0.0.1 | ✅ Passed |
| HTTP health endpoint | HTTP 200 OK | ✅ Passed |
| JSON health response | Healthy status returned | ✅ Passed |
| Non-root container identity | UID 999 | ✅ Passed |
| Restricted runtime group | GID 999 | ✅ Passed |
| PostgreSQL hostname resolution | Successful | ✅ Passed |
| PostgreSQL TCP connectivity | Successful | ✅ Passed |
| Automatic restart configuration | unless-stopped configured | ✅ Verified |

## Security Considerations

### Principle of Least Privilege

The backend container uses a dedicated non-root runtime account.

This configuration limits unnecessary operating system privileges and establishes a restricted execution environment for the application.

### Network Exposure Reduction

The backend API is published through the server's loopback interface on port 8000.

Restricting the published port to the local host reduces unnecessary external exposure during backend development.

External application access will require a separately designed and secured communication path.

### Containerized Service Separation

The backend and PostgreSQL database operate within separate containers.

This architecture allows independent management of their application dependencies, runtime configurations, service updates and troubleshooting procedures.

### Internal Database Communication

The backend communicates with PostgreSQL through a shared Docker network using the database container hostname.

The database service is available internally through TCP port 5432.

Access to this network path remains subject to additional PostgreSQL authentication and authorization controls.

### Application Health Monitoring

The health endpoint provides a lightweight mechanism for verifying application responsiveness.

This functionality establishes a foundation for future service monitoring, availability checks and automated recovery procedures.

### Defense in Depth

The initial backend deployment incorporates multiple infrastructure security controls.

- Virtualized server infrastructure.
- SSH-based remote administration.
- Containerized application deployment.
- Non-root container execution.
- Restricted API port publication.
- Internal Docker service communication.
- Separate application and database containers.
- Versioned application images.

These controls complement the database security architecture established during previous development phases.

## Future Implementation Requirements

The following development phases extend the backend's security and application capabilities.

- Dedicated PostgreSQL backend authentication.
- Restricted database login role configuration.
- Database role membership validation.
- Transaction-scoped authorization.
- Cross-coach data isolation.
- Secure credential management.
- Database connection pooling.
- Google identity token verification.
- Protected API endpoints.
- HTTPS implementation.
- Application logging and monitoring.
- Automated backend security testing.
- iOS application integration.

## Technical Skills Demonstrated

- Ubuntu Server administration.
- Virtualized server management.
- SSH remote administration.
- Docker image creation.
- Container deployment and configuration.
- Python backend infrastructure.
- FastAPI application deployment.
- Uvicorn application server management.
- REST API health verification.
- HTTP response analysis.
- Linux user and group permissions.
- Non-root container execution.
- Container security hardening.
- Docker network configuration.
- Internal DNS resolution.
- TCP/IP connectivity troubleshooting.
- PostgreSQL network connectivity.
- Principle of least privilege.
- Infrastructure validation and technical documentation.

## Lessons Learned

During this implementation, I gained practical experience deploying a containerized Python backend and establishing communication between independent application and database services.

I learned how Docker images provide a consistent application runtime and how versioned image tags support deployment management and future troubleshooting.

Configuring the application port on the loopback interface reinforced the importance of controlling service exposure during development.

The non-root execution verification demonstrated how operating system permissions contribute to application security within a containerized environment.

Network connectivity testing also reinforced the importance of evaluating different communication layers independently. Successful hostname resolution confirms that a service name can be resolved, while successful TCP connectivity confirms that the destination service can be reached.

Database authentication and authorization introduce additional validation requirements after network connectivity has been established.

Separating these verification stages provides a structured troubleshooting methodology for identifying application, networking, authentication and authorization issues.

## Outcome

Successfully built and deployed the initial FastAPI backend for Mi Equipo within a Docker-based Ubuntu Server development environment.

The backend container operated using a restricted non-root account, responded successfully to local HTTP health requests and established TCP connectivity with the PostgreSQL database container.

The deployment established a functional application infrastructure with restricted API port exposure, internal container networking and independently managed backend and database services.

This milestone established the infrastructure required for subsequent PostgreSQL backend authentication, transaction-scoped authorization, secure identity management and protected API development.

---

[Return to Evidence Directory](../) | [Return to Project Overview](../../)
