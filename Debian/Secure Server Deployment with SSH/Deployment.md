# Deployment

A minimal Debian 13 server, installed with only what's needed (SSH
server + base utilities), then brought up to date before any service
work begins.

## Summary

| Step | Purpose |
|---|---|
| VM creation | Isolated, snapshot-able environment |
| Minimal install | Reduce attack surface from the start |
| System update | Close any vulnerability already fixed upstream |
| Hostname & time | Required for correct logs and TLS validity |
| `unattended-upgrades` | Security patches apply automatically |

---

## VT-DEPLOY 01 — VM creation and minimal install

**Scope**: QEMU/KVM VM.

**Why**: a minimal install (no desktop environment, SSH server only)
reduces the number of packages that could carry a vulnerability.

**Configuration**

| Setting | Value |
|---|---|
| ISO | Debian 13 netinst, amd64 |
| Disk | 20G, qcow2, virtio bus |
| Memory / vCPUs | 2048 MB / 2 |
| Root account | Password left empty → disabled login, sudo granted to admin user instead |
| Software selection | SSH server + standard utilities only (no desktop) |

![VM creation summary](images/vm_creation.png)

### Confirmed

- Minimal install confirmed: `cat /etc/os-release` and `hostnamectl`
  show Debian GNU/Linux 13, kernel `6.12.118+deb13`, no graphical
  target installed.
![Checking of server minimal setups](images/minimal_installation_check.png)
---

## VT-DEPLOY 02 — System update and identity

**Scope**: whole system.

**Why**: a fresh ISO is not necessarily fully patched. Correct hostname
and time matter for logs and any later TLS or directory-style
integration.

**Configuration**

| Step | Command |
|---|---|
| Update | `apt update && apt full-upgrade` |
| Hostname | `hostnamectl set-hostname <name>`, matching entry in `/etc/hosts` |
| Timezone | `timedatectl set-timezone UTC` (or local zone) |

**To confirm before reuse**: `hostname -f` (FQDN resolves) and
`timedatectl` (`System clock synchronized: yes`) — see the handoff
checklist in the root README.

---

## VT-DEPLOY 03 — Automatic security updates

**Scope**: `unattended-upgrades`.

**Why**: security patches should not depend on someone remembering to
run `apt upgrade`. This closes the gap between a CVE being patched
upstream and the patch landing on this machine.

**Configuration**

| Package | Setting |
|---|---|
| `unattended-upgrades` | Installed, configured to auto-install stable security updates |
| `apt-listchanges` | Installed alongside |

![Debconf prompt accepted](images/unattended_upgrades_prompt.png)

### Confirmed

**Dry-run succeeds** — `sudo unattended-upgrade --dry-run --debug`:

```
fetch.run() result: 0
Packages blacklist due to conffile prompts: []
No packages found that can be upgraded unattended and no pending auto-removals
upgrade result: True
```

The empty conffile blacklist and `result: 0` confirm the mechanism is
correctly configured and able to fetch and evaluate updates.
