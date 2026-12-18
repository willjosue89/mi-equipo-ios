# Docker Networking and Security Testing

![Status](https://img.shields.io/badge/Status-Completed-success)
![Technology](https://img.shields.io/badge/Technology-Docker-blue)
![Networking](https://img.shields.io/badge/Networking-Bridge_Networks-orange)
![Security](https://img.shields.io/badge/Security-Network_Segmentation-purple)
![Evidence](https://img.shields.io/badge/Evidence-18_Images-informational)

## Overview

I configured and tested Docker networking on an Ubuntu Server
virtual machine to establish the foundation for the Mi Equipo
application infrastructure.

This phase focused on container communication, IP addressing,
DNS resolution, network segmentation, service troubleshooting
and connectivity restrictions.

I deployed temporary Alpine Linux containers to simulate
application components and evaluate communication between
separate network segments.

## Objectives

- Configure a dedicated application network.
- Analyze virtual network interfaces and routing tables.
- Validate container-to-container communication.
- Investigate Docker's embedded DNS resolver.
- Test network segmentation using ICMP and TCP.
- Diagnose and resolve a missing service dependency.
- Document positive and negative connectivity tests.
- Establish a recovery point before database deployment.

## Network Architecture

```mermaid
flowchart TD
    A[Ubuntu Server] --> B[Docker Engine]
    B --> C[mi-equipo-network]
    B --> D[isolated-network]
    C --> E[test-backend]
    C --> F[test-database]
    D --> G[test-isolated]
    E <-->|HTTP 8080| F
    G -. TCP timeout .-> F
```

### Network Addressing

| Network | Subnet | Gateway |
|---|---|---|
| VirtualBox NAT | 10.0.2.0/24 | 10.0.2.2 |
| Docker Default Bridge | 172.17.0.0/16 | 172.17.0.1 |
| Mi Equipo Network | 172.18.0.0/16 | 172.18.0.1 |
| Isolated Network | 172.19.0.0/16 | 172.19.0.1 |

### Test Environment

| Container | Observed IP Address | Purpose |
|---|---|---|
| test-backend | 172.18.0.2 | Simulated application backend |
| test-database | 172.18.0.3 | Simulated internal service |
| test-isolated | 172.19.0.2 | Separate network testing |

The containers were temporary testing resources. The database
container simulated an internal service using HTTP.
PostgreSQL deployment was reserved for a subsequent phase.

---

## 1. Custom Docker Network Creation

I created a dedicated user-defined bridge network for future
application services.

```bash
sudo docker network create --driver bridge mi-equipo-network

sudo docker network ls
```

A user-defined bridge network supports automatic container
name resolution and provides a separate network segment for
application components.

![Custom Network Creation](65-docker-custom-network-creation.png)

---

## 2. Network Configuration Inspection

I inspected the network configuration to examine IP address
allocation and Docker's IP address management settings.

```bash
sudo docker network inspect mi-equipo-network
```

### Findings

| Property | Value |
|---|---|
| Network Driver | Bridge |
| Subnet | 172.18.0.0/16 |
| Subnet Mask | 255.255.0.0 |
| Total IPv4 Addresses | 65,536 |
| Available Dynamic Addresses | 65,533 |
| Connected Containers | 0 |
| Internal Network | False |

Docker automatically allocated a subnet that did not overlap
with the existing VirtualBox NAT or default Docker networks.

![Custom Network Inspection](66-docker-custom-network-inspection.png)

---

## 3. Linux Bridge and Routing Verification

I inspected the Ubuntu Server network interfaces and routing
table after creating the custom network.

```bash
ip -br addr
ip route
```

Docker created a Linux bridge interface associated with the
custom network.

| Interface | Address | Initial State |
|---|---|---|
| enp0s3 | 10.0.2.15/24 | UP |
| docker0 | 172.17.0.1/16 | DOWN |
| br-71e5054e8ecd | 172.18.0.1/16 | DOWN |

The custom bridge initially displayed a DOWN state because
no active containers were connected.

The server's default gateway remained unchanged.

![Bridge Routing Verification](67-docker-custom-bridge-routing-verification.png)

---

## 4. First Container Deployment

I deployed an Alpine Linux container to simulate the
application backend.

```bash
sudo docker run -d \
  --name test-backend \
  --network mi-equipo-network \
  alpine:latest sleep 3600
```

I verified the running container and inspected the host's
network interfaces.

```bash
sudo docker ps
ip -br addr
```

### Observations

- Docker downloaded the Alpine Linux image.
- The container successfully entered a running state.
- The custom bridge transitioned from DOWN to UP.
- A virtual Ethernet interface appeared on the host.

The virtual Ethernet pair connected the container's network
namespace to the Linux bridge.

![First Test Container](68-docker-first-test-container-deployment.png)

---

## 5. Second Container Deployment

I deployed a second Alpine Linux container to simulate an
internal database service.

```bash
sudo docker run -d \
  --name test-database \
  --network mi-equipo-network \
  alpine:latest sleep 3600
```

I verified both running containers.

```bash
sudo docker ps
ip -br addr
```

Docker reused the existing Alpine image and created an
additional virtual Ethernet interface.

Both containers were connected to the same application network.

![Second Test Container](69-docker-second-test-container-deployment.png)

---

## 6. Container IP Address and Routing Analysis

I examined network configurations from inside each container
using Docker's execution functionality.

### Backend Container

```bash
sudo docker exec test-backend ip addr show eth0
sudo docker exec test-backend ip route
```

### Database Container

```bash
sudo docker exec test-database ip addr show eth0
sudo docker exec test-database ip route
```

### Results

| Property | Backend | Database |
|---|---|---|
| IP Address | 172.18.0.2 | 172.18.0.3 |
| Subnet Prefix | /16 | /16 |
| Default Gateway | 172.18.0.1 | 172.18.0.1 |
| Interface | eth0 | eth0 |
| MTU | 1500 | 1500 |

Both containers received unique IP addresses within the
same subnet, allowing direct communication through the
virtual bridge.

![Container IP Routing](70-docker-container-ip-routing-verification.png)

---

## 7. Bidirectional ICMP Connectivity Testing

I tested Layer 3 connectivity between both containers using
ICMP echo requests.

### Backend to Database

```bash
sudo docker exec test-backend ping -c 4 172.18.0.3
```

### Database to Backend

```bash
sudo docker exec test-database ping -c 4 172.18.0.2
```

### Test Results

| Metric | Backend to Database | Database to Backend |
|---|---|---|
| Packets Sent | 4 | 4 |
| Packets Received | 4 | 4 |
| Packet Loss | 0% | 0% |
| Average Latency | 0.099 ms | 0.120 ms |

Both connectivity tests completed successfully.

![Bidirectional ICMP](71-docker-bidirectional-icmp-connectivity.png)

---

## 8. Container Name Resolution

I repeated the connectivity tests using container names
instead of IP addresses.

```bash
sudo docker exec test-backend ping -c 4 test-database

sudo docker exec test-database ping -c 4 test-backend
```

### Results

| Hostname | Resolved Address | Packet Loss |
|---|---|---|
| test-database | 172.18.0.3 | 0% |
| test-backend | 172.18.0.2 | 0% |

Successful name resolution demonstrated Docker's automatic
service discovery functionality on user-defined bridge networks.

This allows application services to locate one another
without relying on hardcoded container IP addresses.

![Container DNS Resolution](72-docker-container-dns-resolution-test.png)

---

## 9. Embedded DNS Investigation

I investigated the DNS configuration inside the containers
and performed a direct DNS lookup.

```bash
sudo docker exec test-backend cat /etc/resolv.conf

sudo docker exec test-database cat /etc/resolv.conf

sudo docker exec test-backend nslookup test-database
```

### Findings

| Property | Value |
|---|---|
| Embedded DNS Resolver | 127.0.0.11 |
| DNS Port | 53 |
| Host Resolver | 127.0.0.53 |
| Requested Hostname | test-database |
| Resolved Address | 172.18.0.3 |

Docker's embedded DNS resolver successfully resolved the
internal container hostname.

![Embedded DNS Verification](73-docker-embedded-dns-verification.png)

---

## 10. Network Segmentation Implementation

I created a separate bridge network to evaluate communication
restrictions between different Docker network segments.

```bash
sudo docker network create --driver bridge isolated-network
```

I deployed a third container exclusively on the new network.

```bash
sudo docker run -d \
  --name test-isolated \
  --network isolated-network \
  alpine:latest sleep 3600
```

### Verification

```bash
sudo docker network ls
sudo docker ps
sudo docker exec test-isolated ip route
```

The isolated container received an address within the
172.19.0.0/16 subnet and a separate default gateway.

![Network Segmentation Setup](74-docker-network-segmentation-setup.png)

---

## 11. Network Isolation Validation

I performed positive and negative connectivity tests to
evaluate communication between separate network segments.

### Test A — Local Gateway Connectivity

```bash
sudo docker exec test-isolated ping -c 4 172.19.0.1
```

The isolated container successfully communicated with
its own gateway.

### Test B — Cross-Network ICMP

```bash
sudo docker exec test-isolated ping -c 4 -W 2 172.18.0.3
```

The destination returned no ICMP replies.

### Test C — Cross-Network DNS

```bash
sudo docker exec test-isolated nslookup test-database
```

The DNS query returned SERVFAIL.

### Results

| Test | Observed Result |
|---|---|
| Local gateway | 0% packet loss |
| Cross-network ICMP | 100% packet loss |
| Cross-network DNS | SERVFAIL |

These results were consistent with network isolation for
the tested traffic.

Additional TCP testing was necessary to evaluate access
to a running application service.

![Network Isolation Validation](75-docker-network-isolation-validation.png)

---

## 12. Troubleshooting — Missing HTTP Executable

### Problem

I attempted to deploy a temporary HTTP service inside the
database test container to validate TCP connectivity.

```bash
sudo docker exec test-database sh -c \
'echo "Mi Equipo - Internal Service" > /tmp/index.html'

sudo docker exec -d test-database httpd -f -p 8080 -h /tmp
```

The service failed to start.

### Error Message

```text
exec: "httpd": executable file not found in $PATH
```

A subsequent connection attempt returned the following error.

```text
Connection refused
```

The failed service startup prevented application-level
connectivity testing.

![Missing HTTP Executable](76-docker-http-service-missing-executable.png)

---

## 13. Root Cause Investigation

I investigated the installed utilities, operating system
version and listening TCP sockets.

```bash
sudo docker exec test-database busybox --list | grep httpd

sudo docker exec test-database cat /etc/alpine-release

sudo docker exec test-database netstat -lnt
```

### Diagnostic Findings

| Check | Result |
|---|---|
| Alpine Linux Version | 3.25.1 |
| HTTP Executable | Missing |
| BusyBox HTTP Applet | Unavailable |
| TCP Port 8080 | No listening service |

### Root Cause

The installed Alpine Linux image did not include the required
HTTP server executable in its available BusyBox utilities.

The connection refusal was consistent with the absence of a
listening service on TCP port 8080.

![HTTP Troubleshooting](77-docker-http-service-troubleshooting.png)

---

## 14. Corrective Action

I installed the missing dependency inside the temporary
test container using Alpine's package manager.

```bash
sudo docker exec test-database apk add --no-cache busybox-extras
```

I verified that the HTTP executable was available.

```bash
sudo docker exec test-database which httpd

sudo docker exec test-database busybox-extras --list | grep httpd
```

The installation made the HTTP executable available at:

```text
/usr/sbin/httpd
```

The package installation was confined to the temporary
container environment.

![HTTP Dependency Installation](78-docker-http-service-dependency-installation.png)

---

## 15. Remediation Verification

I restarted the HTTP service initialization process and
verified the listening socket.

```bash
sudo docker exec -d test-database httpd -f -p 8080 -h /tmp

sudo docker exec test-database netstat -lnt
```

TCP port 8080 successfully entered the LISTEN state.

I then tested HTTP communication from the backend container.

```bash
sudo docker exec test-backend wget -qO- http://test-database:8080
```

### Successful Response

```text
Mi Equipo - Internal Service
```

The successful HTTP response confirmed that the dependency
installation resolved the original service startup problem.

![HTTP Remediation](79-docker-http-service-remediation-verification.png)

---

## 16. TCP Service Isolation Validation

With the HTTP service operational, I evaluated application
connectivity from two different network segments.

Both tests used the same destination IP address and TCP port
to eliminate DNS resolution as a variable.

### Negative Test — Separate Network

```bash
sudo docker exec test-isolated wget -T 5 -O- http://172.18.0.3:8080
```

### Observed Response

```text
wget: download timed out
```

### Positive Test — Application Network

```bash
sudo docker exec test-backend wget -qO- http://172.18.0.3:8080
```

### Observed Response

```text
Mi Equipo - Internal Service
```

### Validation Results

| Source | Destination | Result |
|---|---|---|
| test-isolated | 172.18.0.3:8080 | Timed out |
| test-backend | 172.18.0.3:8080 | Successful |

The successful same-network request confirmed that the
HTTP service remained operational during testing.

The cross-network timeout provided evidence of segmentation
for the tested TCP connection.

![TCP Isolation Validation](80-docker-tcp-network-isolation-validation.png)

---

## 17. Testing Environment Cleanup

After completing the connectivity and security tests,
I removed the temporary containers and isolated network.

### Stop Containers

```bash
sudo docker stop test-backend test-database test-isolated
```

### Remove Containers

```bash
sudo docker rm test-backend test-database test-isolated
```

### Remove Temporary Network

```bash
sudo docker network rm isolated-network
```

### Verify Cleanup

```bash
sudo docker ps -a
sudo docker network ls
```

The cleanup verification confirmed that no containers
remained and the dedicated application network was preserved.

![Network Lab Cleanup](81-docker-network-lab-cleanup.png)

---

## 18. Infrastructure Recovery Snapshot

After completing the Docker infrastructure configuration
and testing, I safely shut down the virtual machine and
created a VirtualBox snapshot.

### Snapshot Name

```text
02-Docker-Infrastructure-Validated
```

The snapshot preserves the following configuration:

- Hardened Ubuntu Server environment
- Docker Engine installation
- Docker Compose and Buildx
- Applied system updates
- SSH and firewall configuration
- Dedicated application bridge network
- Completed testing environment cleanup

This recovery point allows the virtual machine to be restored
to a known configuration before database deployment.

![Docker Infrastructure Snapshot](82-docker-infrastructure-snapshot.png)

---

## Security Validation Summary

| Security Test | Expected Result | Observed Result | Status |
|---|---|---|---|
| Same-network ICMP | Successful | 0% packet loss | Pass |
| Same-network DNS | Successful | Resolved | Pass |
| Same-network HTTP | Successful | Response received | Pass |
| Separate gateway | Successful | 0% packet loss | Pass |
| Cross-network ICMP | No replies | 100% packet loss | Pass |
| Cross-network DNS | Unresolved | SERVFAIL | Pass |
| Cross-network HTTP | Unreachable | Timed out | Pass |

### Testing Limitations

Testing was conducted in a controlled virtual laboratory
using temporary containers and Docker bridge networks.

The results apply to the tested network paths, protocols
and service configuration. Additional security testing will
be necessary when application services, published ports and
database access controls are introduced.

## Troubleshooting Summary

| Stage | Action |
|---|---|
| Problem Identification | HTTP service failed to start |
| Investigation | Inspected available utilities and listening ports |
| Root Cause | Missing HTTP server executable |
| Corrective Action | Installed busybox-extras |
| Verification | Confirmed TCP listener and HTTP response |
| Security Testing | Compared same-network and cross-network access |
| Documentation | Recorded commands, errors and test results |

## Technical Skills Demonstrated

### Networking

- IPv4 addressing and subnetting
- Linux routing table analysis
- Virtual Ethernet interfaces
- Bridge networking
- DNS resolution and service discovery
- ICMP connectivity testing
- TCP socket inspection

### Cybersecurity

- Network segmentation
- Service exposure assessment
- Positive and negative security testing
- Network isolation validation
- Security control documentation

### System Administration

- Docker container lifecycle management
- Linux command-line administration
- Package dependency management
- Service troubleshooting
- Root cause analysis
- Configuration validation
- Virtual machine snapshot management

## Lessons Learned

- Container IP addresses may change during lifecycle operations.
- Service discovery reduces dependency on static IP addresses.
- DNS resolution and network connectivity require separate tests.
- Successful ICMP communication does not guarantee application availability.
- Connection refusals and timeouts provide different diagnostic information.
- Security testing requires both successful and unsuccessful test cases.
- Minimal container images may exclude commonly used utilities.
- Recovery points are valuable before significant infrastructure changes.

## Outcome

I configured and validated a dedicated Docker application
network, demonstrated container service discovery and tested
network segmentation using multiple protocols.

I also diagnosed and resolved a missing HTTP service dependency,
verified the corrective action and documented the complete
troubleshooting process.

The environment was cleaned up and preserved through a
VirtualBox snapshot in preparation for PostgreSQL deployment.

---

## Project Navigation

[Previous — Server Maintenance](../server-maintenance/README.md)

[Docker Installation](../docker-installation/README.md)

[Return to Project Overview](../../README.md)
