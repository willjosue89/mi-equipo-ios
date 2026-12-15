# Server Infrastructure Setup

This directory documents the deployment and configuration of the
backend infrastructure for Mi Equipo.

## 01 — Ubuntu Server ISO Integrity Verification

### Objective

Verify the integrity of the Ubuntu Server installation image
before deploying the virtual machine.

### Environment

| Component | Specification |
|-----------|---------------|
| Host OS | Ubuntu Desktop |
| Virtualization | Oracle VirtualBox |
| Guest OS | Ubuntu Server 26.04.1 LTS |
| Architecture | AMD64 |
| Hashing Algorithm | SHA-256 |

### Commands Executed

```bash
cd ~/Downloads
ls -lh *.iso
sha256sum ubuntu-26.04.1-live-server-amd64.iso
```

### Verification Results

The locally generated SHA-256 checksum was compared against
the official Ubuntu release checksum.

```text
cc8a95cde20f6ced61a322420de00f10cc3c90ced545daa46cb9c1a117f1d927
```

**Result:** Successful — Both checksums matched.

### Evidence

![SHA-256 Integrity Verification](04-ubuntu-server-sha256-verification.webp.png)

### Security Relevance

- Cryptographic hashing
- File integrity verification
- Software supply chain security
- Secure deployment practices

### Lessons Learned

SHA-256 provides a method for detecting changes to downloaded
installation media. Comparing the generated hash against a trusted
reference helps identify corrupted or modified files before installation.

### Official Reference

[Ubuntu Official SHA-256 Checksums](https://releases.ubuntu.com/26.04.1/SHA256SUMS)
---

## 02 — Virtual Machine Provisioning

### Objective

Provision a dedicated virtual machine to host the backend
infrastructure for Mi Equipo in a controlled development environment.

### Virtual Machine Specifications

| Component | Configuration |
|-----------|---------------|
| Hypervisor | Oracle VirtualBox |
| Host Operating System | Ubuntu Desktop |
| Virtual Machine Name | mi-equipo-server |
| Guest Operating System | Ubuntu Server 26.04.1 LTS (planned) |
| Architecture | AMD64 (64-bit) |
| Virtual CPUs | 2 |
| RAM | 4096 MB |
| Storage | 40 GB |
| Disk Format | VDI |
| Storage Allocation | Dynamically allocated |
| Firmware | UEFI |
| Network Adapter | NAT |
| Shared Folders | Disabled |

### Configuration Rationale

- Allocated sufficient CPU and memory resources for initial
  backend development while preserving host performance.
- Selected dynamically allocated storage to optimize disk usage.
- Enabled UEFI for modern operating system deployment.
- Selected NAT for initial outbound network connectivity.
- Left shared folders disabled to reduce unnecessary exposure
  between the host and guest operating systems.

### Evidence

![Virtual Machine Configuration](05-virtual-machine-configuration.webp)

### Security Considerations

- Workload isolation through virtualization.
- Reduction of unnecessary host-to-guest integrations.
- Controlled network connectivity.
- Dedicated development environment.

### Skills Demonstrated

- Virtual machine provisioning
- Resource allocation
- Storage virtualization
- UEFI configuration
- Virtual networking
- Infrastructure planning

### Deployment Status

Virtual machine successfully provisioned.
Operating system installation pending.
---

## 03 — Network Configuration

### Objective

Establish network connectivity for the Ubuntu Server virtual
machine while maintaining a controlled development environment.

### Network Specifications

| Parameter | Configuration |
|-----------|---------------|
| Network Mode | NAT |
| Network Interface | enp0s3 |
| IPv4 Address | 10.0.2.15 |
| Subnet Mask | 255.255.255.0 |
| CIDR | /24 |
| Address Assignment | DHCP |
| Network Address | 10.0.2.0 |
| Broadcast Address | 10.0.2.255 |

### Implementation

Configured the virtual machine using VirtualBox NAT networking.
The server automatically obtained an IPv4 address through DHCP.

Outbound connectivity was subsequently verified through successful
communication with Ubuntu package repositories.

### Evidence

![Network Configuration](06-ubuntu-server-network-configuration.png)

### Skills Demonstrated

- Virtual networking
- DHCP configuration
- IPv4 addressing and subnetting
- Network Address Translation (NAT)

---

## 04 — Encrypted Storage Configuration

### Objective

Protect server data at rest through disk encryption while
maintaining flexible storage management capabilities.

### Storage Architecture

| Component | Configuration |
|-----------|---------------|
| Virtual Disk | 40 GB |
| EFI Partition | 1.049 GB |
| Boot Partition | 2 GB |
| Encrypted Partition | Approximately 36.9 GB |
| Root Logical Volume | Approximately 18.5 GB |
| Storage Management | LVM |
| Encryption | LUKS2 |
| Root Filesystem | ext4 |

### Implementation

Configured Logical Volume Manager (LVM) with LUKS encryption
during the Ubuntu Server installation.

Reserved approximately half of the volume group's capacity
for future storage expansion.

### Evidence

![Encrypted LVM Configuration](07-ubuntu-server-encrypted-lvm.png)

### Security Relevance

Disk encryption helps protect stored information against
unauthorized offline access to the virtual disk.

The EFI and boot partitions remain outside the encrypted volume.

---

## 05 — OpenSSH Server Installation

### Objective

Establish the foundation for secure remote server administration.

### Implementation

Selected OpenSSH Server during the Ubuntu installation process.

Password authentication was initially retained to facilitate
the transition to SSH public-key authentication.

### Evidence

![OpenSSH Installation](08-ubuntu-server-openssh-installation.png)

### Planned Security Improvements

- Configure Ed25519 key-based authentication.
- Validate public-key authentication.
- Disable SSH password authentication.
- Restrict administrative network access.
- Configure firewall rules.
- Verify root login restrictions.

---

## 06 — Ubuntu Server Deployment

### Objective

Complete the operating system installation and establish
a functional backend development environment.

### Installation Activities

- Installed Ubuntu Server 26.04.1 LTS.
- Configured encrypted storage.
- Configured network connectivity.
- Created an administrative user account.
- Installed OpenSSH Server.
- Applied available installation security updates.
- Skipped unnecessary optional server applications.

### Installation Evidence

![Installation Complete](09-ubuntu-server-installation-complete.png)

### First Successful Login

![First Login](11-ubuntu-server-first-login.png)

### Initial System Specifications

| Parameter | Result |
|-----------|--------|
| Hostname | mi-equipo-server |
| Operating System | Ubuntu Server 26.04.1 LTS |
| Kernel | 7.0.0-48-generic |
| Architecture | x86_64 |
| Initial Memory Usage | 8% |
| Initial Swap Usage | 0% |
| Available Package Updates | 65 |

---

## 07 — Disk Encryption Verification

### Objective

Validate the encrypted storage configuration after installation
and identify the active cryptographic parameters.

### Command Executed

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

### Results

Verified that the root filesystem resides on a logical volume
within an active encrypted device mapping.

![Disk Encryption Verification](10-luks-disk-encryption-verification.png)

### Cryptographic Configuration Verification

```bash
sudo cryptsetup status dm_crypt-0
```

| Parameter | Result |
|-----------|--------|
| Encryption Status | Active |
| Encryption Container | LUKS2 |
| Cipher | aes-xts-plain64 |
| Combined Key Size | 512 bits |
| Underlying Device | /dev/sda3 |
| Sector Size | 512 bytes |
| Access Mode | Read/Write |

![AES-XTS Verification](12-luks2-aes-xts-verification.png)

### Security Analysis

The AES-XTS configuration uses two 256-bit AES keys,
providing encryption designed for storage confidentiality.

The encryption configuration protects data at rest when the
encrypted volume is locked.

AES-XTS does not independently provide data authentication
or integrity verification.

### Boot Authentication

![LUKS Boot Authentication](16-luks-boot-authentication.png)

### Skills Demonstrated

- Cryptographic configuration analysis
- Encryption at rest
- Linux block device management
- Logical Volume Management
- Security control verification

---

## 08 — Patch Management

### Objective

Reduce exposure to known vulnerabilities and maintain
operating system stability through package updates.

### Step 1 — Refresh Package Repositories

```bash
sudo apt update
```

Successfully refreshed the configured Ubuntu repositories
and identified 65 available package upgrades.

### Step 2 — Review and Apply Updates

```bash
sudo apt upgrade
```

| Parameter | Result |
|-----------|--------|
| Packages Selected for Upgrade | 65 |
| New Packages | 0 |
| Removed Packages | 0 |
| Packages Held Back | 0 |
| Download Size | 67.1 MB |

![Patch Management](13-ubuntu-server-patch-management.png)

The upgrade process completed without visible errors.
Some service restarts were deferred until reboot.

![Upgrade Complete](14-ubuntu-server-upgrade-complete.png)

### Step 3 — Verify Remaining Updates

```bash
apt list --upgradable
```

No additional package upgrades were listed.

### Security Relevance

Regular patch management reduces exposure to known software
vulnerabilities and supports system reliability.

---

## 09 — Package Cleanup and Change Management

### Objective

Identify unnecessary software packages and review proposed
changes before removing them.

### Dry Run

```bash
sudo apt autoremove --dry-run
```

The simulation identified 12 packages eligible for removal,
including components associated with the older Linux kernel.

![Package Cleanup Simulation](15-package-cleanup-dry-run.png)

### Risk Mitigation

Package removal was postponed until the server successfully
rebooted using the current kernel.

This preserved an additional recovery option during
post-upgrade validation.

### Package Removal

```bash
sudo apt autoremove
```

| Parameter | Result |
|-----------|--------|
| Packages Selected for Removal | 12 |
| Estimated Disk Space Recovery | 321 MB |
| Previous Kernel | 7.0.0-30 |
| Active Kernel | 7.0.0-48 |

![Package Cleanup](18-ubuntu-server-package-cleanup.png)

---

## 10 — Post-Reboot System Health Verification

### Objective

Verify operating system availability and service health
following system updates.

### Commands Executed

```bash
uname -r
systemctl --failed
uptime
```

### Verification Results

| Health Indicator | Result |
|------------------|--------|
| Running Kernel | 7.0.0-48-generic |
| Failed Systemd Units | 0 |
| Available Immediate Updates | 0 |
| Memory Usage | 8% |
| Swap Usage | 0% |
| Root Filesystem Usage | 38.8% |
| IPv4 Address | 10.0.2.15 |

### Load Average

| Time Interval | Load |
|---------------|------|
| 1 minute | 0.43 |
| 5 minutes | 0.18 |
| 15 minutes | 0.06 |

![Post-Reboot System Health](17-post-reboot-system-health.png)

### Results

The server successfully rebooted and passed the initial
system health checks. No failed systemd units were reported.

---

## 11 — Lessons Learned

- Verifying installation media helps detect corrupted or
  modified downloads before deployment.
- Virtualization provides an isolated development environment
  for testing infrastructure changes.
- LVM provides flexibility for future storage expansion.
- Encryption at rest protects sensitive information when
  encrypted volumes are locked.
- Reviewing package changes before execution helps reduce
  unintended system modifications.
- Post-reboot validation is an important component of
  operational change management.
- Security controls should be verified after implementation.

## 12 — Next Steps

- [ ] Configure VirtualBox NAT port forwarding.
- [ ] Establish SSH remote administration.
- [ ] Implement SSH key-based authentication.
- [ ] Configure host-based firewall rules.
- [ ] Perform operating system hardening.
- [ ] Configure security logging and monitoring.
- [ ] Deploy Docker.
- [ ] Deploy PostgreSQL.
- [ ] Configure backup and recovery procedures.
- [ ] Deploy the application backend.

---

**Current Infrastructure Status:** Ubuntu Server deployed and
initial system validation completed. Security hardening and
application deployment remain pending.
---

## Secure Remote Administration (SSH)

### Objective

Establish an encrypted remote administration connection between the
Ubuntu desktop host and the Ubuntu Server virtual machine while
limiting network exposure.

### 19. OpenSSH Service Verification

Verified the status of the OpenSSH service and socket.

```bash
systemctl status ssh.service ssh.socket --no-pager
```

The SSH socket was active and listening on TCP port 22, allowing
systemd to start the SSH service on demand.

![OpenSSH Service Verification](19-openssh-service-verification.png)

### 20. NAT Port Forwarding

Configured VirtualBox NAT port forwarding to allow SSH access
from the host computer.

| Parameter | Configuration |
|---|---|
| Protocol | TCP |
| Host IP | 127.0.0.1 |
| Host Port | 2222 |
| Guest IP | Automatic |
| Guest Port | 22 |

Binding the forwarding rule to localhost restricts access through
this rule to the host computer.

![SSH NAT Port Forwarding](20-ssh-nat-port-forwarding.png)

### 21. Listening Port Verification

Verified that VirtualBox was listening on the configured host port.

```bash
sudo ss -tlnp | grep 2222
```

Confirmed that VirtualBox was listening on 127.0.0.1:2222.

![SSH Port Verification](21-ssh-port-listening-verification.png)

### 22. SSH Host Key Fingerprint

Retrieved the server's ED25519 public key fingerprint directly
from the virtual machine.

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

![SSH Host Key Fingerprint](22-ssh-host-key-fingerprint.png)

### 23. SSH Host Identity Verification

Initiated an SSH connection from the host computer.

```bash
ssh -p 2222 william@127.0.0.1
```

Compared the SHA-256 fingerprint presented by the SSH client
against the fingerprint retrieved directly from the server.

Both fingerprints matched, confirming the server's identity
before establishing trust.

![SSH Host Identity Verification](23-ssh-host-identity-verification.png)

### 24. Successful Remote Login

Successfully authenticated to the Ubuntu Server through an
encrypted SSH connection using password authentication.

![Successful SSH Login](24-ssh-successful-remote-login.png)

### 25. Remote Session Verification

Verified the authenticated user, server hostname, and SSH
connection details.

```bash
whoami
hostname
echo $SSH_CONNECTION
```

| Parameter | Observed Value |
|---|---|
| Authenticated User | william |
| Hostname | mi-equipo-server |
| Source IP | 10.0.2.2 |
| Source Port | 40992 (ephemeral) |
| Destination IP | 10.0.2.15 |
| Destination Port | 22 |

The connection details demonstrated how VirtualBox NAT
translated the forwarded SSH connection.

![SSH Remote Session Verification](25-ssh-remote-session-verification.png)

### Security Relevance

- Encrypted remote administration.
- Restricted network exposure through localhost binding.
- Cryptographic server identity verification.
- Protection against server impersonation.
- Validation of NAT and TCP port forwarding.
- Verification of authenticated remote sessions.

### Next Steps

- Implement ED25519 key-based user authentication.
- Disable SSH password authentication after validating key access.
- Disable direct SSH root login.
- Configure host-based firewall rules.
- Establish a recovery snapshot.
---

## SSH Key-Based Authentication and Server Hardening

### Objective

Strengthen remote server administration by implementing
cryptographic authentication, restricting privileged access,
reducing network exposure, and validating security controls.

### 26. Server Authorization Baseline

Inspected the server's SSH directory before deploying
authentication keys.

```bash
ls -la ~/.ssh
```

Confirmed that the authorized_keys file was empty.

![Server Authorization Baseline](26-ssh-authorized-keys-before-configuration.png)

### 27. Client SSH Directory Inspection

Inspected the client's SSH directory to identify existing
authentication keys and prevent accidental overwriting.

![Client SSH Directory](27-ssh-client-directory-before-key-generation.png)

### 28. ED25519 Key Generation

Generated a dedicated ED25519 authentication key pair for
Mi Equipo server administration.

```bash
ssh-keygen -t ed25519 -a 100 -f ~/.ssh/mi_equipo_ed25519 -C "mi-equipo-admin"
```

The private key remains on the client workstation.

![ED25519 Key Generation](28-ssh-ed25519-key-generation.png)

### 29. SSH Key Permission Verification

Verified filesystem permissions for both cryptographic keys.

```bash
ls -l ~/.ssh/mi_equipo*
```

| File | Permissions |
|---|---|
| Private key | 600 |
| Public key | 644 |

Applied the principle of least privilege to private key storage.

![SSH Key Permissions](29-ssh-key-permissions-verification.png)

### 30. Public Key Deployment

Installed the client's public key on the Ubuntu Server.

```bash
ssh-copy-id -i ~/.ssh/mi_equipo_ed25519.pub -p 2222 william@127.0.0.1
```

Successfully added one authorized public key.

![Public Key Deployment](30-ssh-public-key-deployment.png)

### 31. Key-Based Authentication

Established an SSH session using the dedicated ED25519 key.

```bash
ssh -i ~/.ssh/mi_equipo_ed25519 -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -p 2222 william@127.0.0.1
```

Public-key authentication succeeded.

![Key-Based Authentication](31-ssh-key-based-authentication.png)

### 32. Authentication Log Analysis

Reviewed SSH authentication events using the systemd journal.

```bash
sudo journalctl -u ssh --no-pager -n 20
```

Identified authentication events including:

- Failed password authentication.
- Successful password authentication.
- Successful ED25519 public-key authentication.
- Session establishment.
- Source IP addresses and ephemeral ports.

![Authentication Log Analysis](32-ssh-authentication-log-verification.png)

---

## SSH Security Hardening

### 33. Security Configuration Baseline

Inspected the effective SSH configuration before implementing
additional security controls.

| Parameter | Initial configuration |
|---|---|
| PermitRootLogin | prohibit-password |
| PasswordAuthentication | yes |
| PubkeyAuthentication | yes |
| KbdInteractiveAuthentication | no |
| AuthenticationMethods | any |

![SSH Security Baseline](33-ssh-security-baseline.png)

### 34. Configuration Directory Inspection

Identified existing SSH configuration files.

```bash
ls -la /etc/ssh/sshd_config.d/
```

Discovered an existing cloud-init configuration file.

![SSH Configuration Directory](34-ssh-configuration-directory-inspection.png)

### 35. Cloud-Init Configuration Review

```bash
sudo cat /etc/ssh/sshd_config.d/50-cloud-init.conf
```

Confirmed that password authentication was explicitly enabled.

![Cloud-Init Configuration](35-ssh-cloud-init-password-configuration.png)

### 36. SSH Hardening Implementation

Created a dedicated configuration file to preserve the original
cloud-init configuration and manage project-specific security settings.

File location:

`/etc/ssh/sshd_config.d/00-mi-equipo-hardening.conf`

```text
# Mi Equipo - SSH Security Hardening

PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
KbdInteractiveAuthentication no
AuthenticationMethods publickey
```

![SSH Hardening Configuration](36-ssh-hardening-configuration.png)

### 37. Configuration Syntax Validation

Validated the configuration before applying changes.

```bash
sudo sshd -t && echo "SSH configuration syntax is valid"
```

**Result:** Validation passed.

![Syntax Validation](37-ssh-configuration-syntax-validation.png)

### 38. Effective Configuration Verification

Verified that the custom configuration took precedence over
the existing cloud-init settings.

| Security control | Before | After |
|---|---|---|
| Direct root login | prohibit-password | no |
| Password authentication | yes | no |
| Public-key authentication | yes | yes |
| Keyboard-interactive authentication | no | no |
| Authentication methods | any | publickey |

![Effective Configuration](38-ssh-hardening-effective-configuration.png)

### 39. SSH Service Reload

Applied the validated configuration and reviewed service status.

```bash
sudo systemctl reload ssh
sudo systemctl status ssh --no-pager
```

Confirmed successful configuration reload and continued SSH
availability.

![SSH Service Reload](39-ssh-hardening-service-reload.png)

### 40. Positive Authentication Test

Established a new SSH session using the authorized ED25519 key
after applying the hardened configuration.

**Expected:** Access granted.

**Actual:** Access granted.

**Test result:** PASS

![Positive Authentication Test](40-ssh-public-key-positive-test.png)

### 41. Negative Authentication Test

Attempted authentication with public-key authentication disabled
on the client and password authentication requested exclusively.

```bash
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password -p 2222 william@127.0.0.1
```

**Expected:** Access denied.

**Actual:** Permission denied (publickey).

**Test result:** PASS

![Negative Authentication Test](41-ssh-password-negative-test.png)

---

## Host-Based Firewall Implementation

### Objective

Implement a default-deny incoming firewall policy and restrict
SSH access to the required network source.

### 42. Firewall Baseline

Inspected the initial UFW configuration.

```bash
sudo ufw status verbose
```

The firewall was initially inactive.

![Firewall Baseline](42-ufw-firewall-baseline.png)

### 43. Default Security Policies

Configured default firewall policies.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

| Traffic direction | Default policy |
|---|---|
| Incoming | Deny |
| Outgoing | Allow |

![Default Firewall Policies](43-ufw-default-security-policies.png)

### 44. Restricted SSH Access Rule

Configured an SSH exception using the source address observed
during previous NAT connection analysis.

```bash
sudo ufw allow proto tcp from 10.0.2.2 to any port 22
sudo ufw show added
```

| Parameter | Value |
|---|---|
| Source | 10.0.2.2 |
| Protocol | TCP |
| Destination port | 22 |
| Action | Allow |

The rule restricts SSH traffic to the source address presented
by VirtualBox NAT.

![Restricted SSH Rule](44-ufw-restricted-ssh-rule.png)

### 45. Firewall Activation and Verification

Activated UFW and verified the resulting configuration.

```bash
sudo ufw enable
sudo ufw status verbose
```

| Security control | Status |
|---|---|
| Firewall | Active |
| Startup persistence | Enabled |
| Logging | Enabled (Low) |
| Incoming policy | Deny |
| Outgoing policy | Allow |
| SSH exception | 10.0.2.2 TCP/22 |

![Firewall Activation](45-ufw-firewall-enabled-verification.png)

### 46. Post-Firewall Connectivity Test

Established a new authenticated SSH session after firewall
activation.

Confirmed that the configured NAT forwarding rule, firewall
exception, and SSH authentication worked together.

**Test result:** PASS

![Post-Firewall SSH Connectivity](46-ssh-connectivity-after-firewall.png)

---

## Recovery and Configuration Management

### 47. Hardened Server Baseline Snapshot

Created a VirtualBox snapshot after completing the initial
server hardening process.

**Snapshot name:** `01-Hardened-Ubuntu-Server-Baseline`

The snapshot preserves the following configuration:

- Ubuntu Server installation.
- LUKS2 encrypted root filesystem.
- Operating system updates.
- ED25519 SSH authentication.
- Restricted SSH access.
- Disabled SSH password authentication.
- Disabled direct SSH root login.
- Active UFW firewall.
- Validated remote administration connectivity.

This snapshot provides a rollback point before backend deployment.
Independent backups and recovery testing remain future tasks.

![Hardened Server Snapshot](47-hardened-server-baseline-snapshot.png)

---

## Security Controls Summary

| Security control | Implementation status |
|---|---|
| Data-at-rest encryption | Verified |
| Operating system patching | Completed |
| SSH host identity verification | Verified |
| Public-key authentication | Verified |
| Private key permissions | Verified |
| SSH password authentication | Disabled and tested |
| Direct SSH root login | Disabled |
| Authentication log analysis | Completed |
| Default-deny incoming firewall | Active |
| Restricted SSH firewall rule | Configured |
| Post-firewall connectivity | Verified |
| Recovery snapshot | Created |

## Cybersecurity Principles Applied

- Defense in depth
- Principle of least privilege
- Attack surface reduction
- Cryptographic authentication
- Secure configuration management
- Network access control
- Security auditing
- Positive and negative security testing
- Recovery planning

## Technical Skills Demonstrated

- Linux system administration
- OpenSSH configuration
- Asymmetric cryptography
- SSH key management
- TCP/IP networking
- NAT and port forwarding
- UFW firewall administration
- Systemd service management
- Log analysis and troubleshooting
- Virtualization and snapshot management

## Next Steps

- Design the backend infrastructure.
- Deploy the application runtime.
- Configure PostgreSQL.
- Implement application authentication and authorization.
- Develop secure REST API endpoints.
- Implement encrypted communications and backup procedures.
