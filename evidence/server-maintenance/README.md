# Server Maintenance and Patch Management

![Status](https://img.shields.io/badge/Status-Completed-success)
![Platform](https://img.shields.io/badge/Platform-Ubuntu_Server-orange)
![Security](https://img.shields.io/badge/Security-Patch_Management-blue)
![Evidence](https://img.shields.io/badge/Evidence-4_Images-informational)

## Overview

I performed system maintenance on the Ubuntu Server hosting
the Mi Equipo application infrastructure.

The objective was to apply available security updates while
preserving remote administration capabilities, Docker service
availability and existing firewall policies.

## Maintenance Scope

| Component | Validation Method |
|---|---|
| Operating System | APT package management |
| Docker Engine | systemctl |
| SSH Service | systemctl |
| Firewall | UFW |
| Reboot Requirements | System reboot indicator |
| Container Networks | Docker CLI |

---

## 1. Post-Reboot Service Verification

Before applying updates, I verified that Docker was operational
following a server reboot and configured to start automatically.

```bash
sudo systemctl is-active docker
sudo systemctl is-enabled docker
sudo docker network ls
```

### Findings

| Verification | Result |
|---|---|
| Docker service | Active |
| Automatic startup | Enabled |
| Default bridge network | Present |
| Host network | Present |
| None network | Present |

The server login notification also reported pending security
updates, prompting a maintenance review before continuing
application infrastructure deployment.

![Docker Post-Reboot Verification](61-docker-post-reboot-verification.png)

---

## 2. Security Update Assessment

I refreshed the local package index and reviewed available
package upgrades.

```bash
sudo apt update
apt list --upgradable
```

The assessment identified available updates affecting several
system components, including administrative utilities,
authentication-related packages and software dependencies.

### Selected Packages Reviewed

| Package | Function |
|---|---|
| sudo | Privileged command execution |
| passwd | User and password management |
| dpkg | Debian package management |
| binutils | Binary processing utilities |
| perl | Scripting and system utilities |
| python3-setuptools | Python packaging utilities |
| rust-coreutils | Core operating system utilities |

Reviewing available packages provided visibility into the
components affected by the maintenance operation.

![Pending Security Updates](62-server-pending-security-updates.png)

---

## 3. System Package Upgrade

I applied available package upgrades using Ubuntu's APT
package management system.

```bash
sudo apt upgrade
```

Following installation, the system evaluated running processes,
kernel versions and services requiring restarts.

### Upgrade Results

- Package upgrades completed successfully.
- The running kernel was reported as current.
- The PackageKit service was restarted.
- No containers required restarting.
- No user sessions were reported as running outdated binaries.

![Server Security Upgrade](63-server-security-upgrade-complete.png)

---

## 4. Post-Upgrade Validation

After applying the updates, I performed additional checks
to verify system functionality and security configuration.

### Pending Package Verification

```bash
apt list --upgradable
```

No pending package upgrades were listed.

### Critical Service Verification

```bash
systemctl is-active ssh docker
```

Both SSH and Docker returned an active service status.

### Firewall Verification

```bash
sudo ufw status verbose
```

The firewall remained active with the following configuration.

| Security Control | Observed Configuration |
|---|---|
| Firewall status | Active |
| Logging | Enabled (Low) |
| Incoming traffic | Deny by default |
| Outgoing traffic | Allow by default |
| Routed traffic | Deny by default |
| SSH access | TCP 22 from 10.0.2.2 |

### Reboot Requirement Verification

```bash
if [ -f /var/run/reboot-required ]; then
    echo "Reboot required"
else
    echo "No reboot required"
fi
```

The system reported that no reboot was required.

![Post-Upgrade Validation](64-server-post-upgrade-validation.png)

---

## Maintenance Summary

| Validation Check | Result |
|---|---|
| Package upgrades | Completed |
| Remaining upgrades | None listed |
| SSH service | Active |
| Docker service | Active |
| UFW firewall | Active |
| SSH source restriction | Preserved |
| Reboot required | No |

## Technical Skills Demonstrated

- Linux system administration
- Operating system patch management
- Security update assessment
- Package dependency management
- Systemd service administration
- Firewall configuration verification
- Remote server administration
- Post-maintenance validation
- Technical documentation

## Outcome

I successfully applied available system updates and verified
that SSH and Docker remained operational.

The existing UFW access restrictions were preserved, and
the server required no additional reboot following maintenance.

The environment was ready for custom Docker networking
and application infrastructure deployment.

---

## Project Navigation

[Previous — Docker Installation](../docker-installation/README.md)

[Return to Project Overview](../../README.md)
