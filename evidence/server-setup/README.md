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
