# Docker Installation and Infrastructure Preparation

![Status](https://img.shields.io/badge/Status-Completed-success)
![Platform](https://img.shields.io/badge/Platform-Ubuntu_Server-orange)
![Technology](https://img.shields.io/badge/Technology-Docker-blue)
![Evidence](https://img.shields.io/badge/Evidence-13_Images-informational)

## Overview

I installed and validated Docker Engine on a hardened Ubuntu Server
virtual machine to establish the container infrastructure for Mi Equipo,
a soccer team management application.

This phase covered system resource assessment, package dependency
verification, repository configuration, container lifecycle management
and Docker networking fundamentals.

## Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Architecture | AMD64 |
| Virtualization | Oracle VirtualBox |
| Virtual CPUs | 2 |
| Allocated Memory | 4 GB |
| Container Runtime | Docker Engine |
| Container Management | Docker Compose |
| Image Building | Docker Buildx |
| Remote Administration | SSH |

---

## 1. System Resource Assessment

Before installing Docker, I reviewed the operating system,
processor architecture, available storage and memory.

```bash
cat /etc/os-release
dpkg --print-architecture
df -h /
free -h
```

The assessment established a baseline for monitoring resource
consumption during future container deployments.

![Server Resource Assessment](48-backend-server-resource-assessment.png)

---

## 2. Package Conflict Verification

I checked for existing container runtimes and potentially
conflicting packages before proceeding with installation.

```bash
dpkg -l | grep -E 'docker|containerd|runc|podman'
```

No matching packages were returned during the inspection.

![Package Conflict Verification](49-docker-package-conflict-check.png)

---

## 3. Installation Prerequisites

I refreshed the APT package index and verified the availability
of the required installation utilities.

```bash
sudo apt update
sudo apt install ca-certificates curl
```

Both prerequisites were already installed.

- **ca-certificates** supports certificate validation for HTTPS connections.
- **curl** supports retrieving resources from remote servers.

![Installation Prerequisites](50-docker-prerequisites-verification.png)

---

## 4. Docker Repository Signing Key

I configured a dedicated APT keyring directory and downloaded
Docker's repository signing key.

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

I inspected the downloaded key and its fingerprint.

```bash
gpg --show-keys --with-fingerprint /etc/apt/keyrings/docker.asc
```

The signing key allows APT to authenticate repository metadata.

![Docker GPG Key](51-docker-gpg-key-verification.png)

---

## 5. Official Docker Repository Configuration

I configured Docker's official Ubuntu repository using the
DEB822 source format and associated it with the dedicated
repository signing key.

The repository configuration included:

- HTTPS repository access
- Ubuntu distribution codename
- Stable release channel
- AMD64 architecture
- Repository-specific signing key

I refreshed the package index to verify repository accessibility.

```bash
sudo apt update
```

APT successfully retrieved the Docker repository metadata
and package index.

![Docker Repository Verification](52-docker-official-repository-verification.png)

---

## 6. Docker Engine Installation

I installed Docker Engine and its supporting components.

```bash
sudo apt install docker-ce docker-ce-cli containerd.io \
docker-buildx-plugin docker-compose-plugin
```

| Package | Function |
|---|---|
| docker-ce | Docker Engine |
| docker-ce-cli | Docker command-line client |
| containerd.io | Container runtime management |
| docker-buildx-plugin | Container image building |
| docker-compose-plugin | Multi-container application management |

The installation configured Docker's systemd service and socket.

![Docker Engine Installation](53-docker-engine-installation.png)

---

## 7. Component Version Verification

I verified the installed Docker components and confirmed
communication between the Docker client and daemon.

```bash
sudo docker version
docker compose version
docker buildx version
```

The verification included Docker Engine, containerd, runc,
Docker Compose and Buildx.

![Component Version Verification](54-docker-component-version-verification.png)

---

## 8. Container Execution Validation

I deployed the official hello-world image to validate
Docker's basic functionality.

```bash
sudo docker run hello-world
```

The test demonstrated that Docker could:

- Communicate with the Docker daemon.
- Retrieve an image from Docker Hub.
- Create and execute a container.
- Return container output to the terminal.

The container completed successfully.

![Hello World Container Test](55-docker-hello-world-container-test.png)

---

## 9. Container and Image Inspection

I examined running containers, stopped containers and
locally stored images.

```bash
sudo docker ps
sudo docker ps -a
sudo docker images
```

The hello-world container displayed an exit code of 0,
indicating successful execution.

This demonstrated the distinction between a container's
execution state and the underlying image stored on disk.

![Container and Image Inspection](56-docker-container-and-image-inspection.png)

---

## 10. Container Lifecycle Management

I removed the completed test container while retaining
the locally stored image.

```bash
sudo docker rm <container-id>
sudo docker ps -a
sudo docker images
```

The container was successfully removed, and the image
remained available for future deployments.

![Container Lifecycle Management](57-docker-container-lifecycle-management.png)

---

## 11. Default Docker Network Inspection

I reviewed Docker's default network configurations.

```bash
sudo docker network ls
```

| Network | Purpose |
|---|---|
| bridge | Default virtual bridge network |
| host | Shares the host network namespace |
| none | Provides an isolated network namespace with loopback only |

This established a networking baseline before creating
dedicated application networks.

![Default Docker Networks](58-docker-default-network-inspection.png)

---

## 12. Docker Bridge Network Analysis

I inspected the default bridge network to identify its
IP address allocation and network configuration.

```bash
sudo docker network inspect bridge
```

| Property | Observed Configuration |
|---|---|
| Network Driver | Bridge |
| Subnet | 172.17.0.0/16 |
| Gateway | 172.17.0.1 |
| Linux Interface | docker0 |
| MTU | 1500 |

The inspection provided visibility into Docker's IP address
management and virtual networking configuration.

![Docker Bridge Inspection](59-docker-bridge-network-inspection.png)

---

## 13. Linux Network Interfaces and Routing

I examined the Linux network interfaces and routing table
to understand how Docker integrates with the host operating
system.

```bash
ip -br addr
ip route
```

| Interface | Address | Purpose |
|---|---|---|
| lo | 127.0.0.1/8 | Local loopback |
| enp0s3 | 10.0.2.15/24 | VirtualBox NAT adapter |
| docker0 | 172.17.0.1/16 | Docker default bridge |

The routing table confirmed separate network ranges for
the virtual machine and Docker bridge.

The Docker bridge displayed a DOWN state because no
running containers were attached at the time of inspection.

![Linux Interfaces and Routing](60-docker-network-interfaces-and-routing.png)

---

## Security Considerations

- Configured an APT repository-specific signing key.
- Inspected the Docker signing key fingerprint.
- Installed Docker through its official repository.
- Used sudo for privileged Docker administration.
- Reviewed network addressing before application deployment.
- Removed completed test containers.

## Technical Skills Demonstrated

- Linux system administration
- Package and dependency management
- Repository configuration
- GPG key inspection
- Docker Engine installation
- Container lifecycle management
- Virtual networking
- IPv4 addressing and subnetting
- Linux routing table analysis
- Technical documentation

## Outcome

Docker Engine was successfully installed and validated
on the Ubuntu Server virtual machine.

Container execution, image management and default network
configuration were verified, establishing the foundation
for dedicated application networking and future PostgreSQL
deployment.

---

## Project Navigation

[Return to Project Overview](../../README.md)
