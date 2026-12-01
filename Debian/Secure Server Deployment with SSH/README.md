# Secure Server Deployment with SSH

Deployment of a minimal Debian 13 server hardened from the start: SSH
access by key only, cryptographic and behavioral SSH hardening, a
custom systemd service/timer, and a measured, improved security
posture (ssh-audit, Lynis).

## Goal

Deploy a Debian 13 server that is secure by default rather than
hardened as an afterthought, and prove each measure works with
evidence a reviewer can check — not just a claim.

## Environment

| Item | Value |
|---|---|
| OS | Debian 13 (Trixie), minimal install |
| Virtualization | QEMU/KVM |
| Admin account | `vital`, sudo, no direct root login |

## Structure

| Folder | Covers |
|---|---|
| [01_Deployment](01_Deployment/Deployment.md) | VM creation, minimal install, base config, updates |
| [02_SSH_Hardening](02_SSH_Hardening/SSH_Hardening.md) | Key-only auth, crypto hardening, behavioral hardening |
| [03_Systemd](03_Systemd/Systemd.md) | Custom service + timer, boot survival |
| [04_Security_Audit](04_Security_Audit/Security_Audit.md) | ssh-audit, Lynis, attack tests, scores |

## Results at a glance

| Metric | Before | After |
|---|---|---|
| ssh-audit (kex/key/enc/mac) | 3 `fail`, several `warn` | 0 `fail`, 0 `warn` |
| Lynis Hardening Index | 66/100 | 71/100 |
| SSH authentication | password + key | key only, root disabled |
| Custom systemd unit | — | `health-report.service` + `.timer`, survives reboot |

## Scope decisions (not gaps — deliberate choices)

| Item | Decision | Reason |
|---|---|---|
| SSH port | Left at 22 | Changing it is security-by-obscurity, not a real control |
| Firewall, AppArmor, fail2ban | Not included here | Covered in the Server Hardening project |
| auditd, remote logging, login banner | Not included here | Covered in the Logging & Troubleshooting project |
| Password/account policy (hashing rounds, aging, umask) | Not included here | Covered in the User & Access Management project |
| Separate `/home` partition | Not included here | Covered in the Storage Management project |

Each of these was flagged by Lynis and reviewed; none was skipped by
oversight — each belongs to a later project in the same series, so it
is built once, in the right place, rather than duplicated here.

## Before reusing this server as a base for another project

A short verification pass to run once more, since this server will be
cloned or rebuilt from for later work:

- [ ] `hostname -f` and `timedatectl` — confirm hostname and clock sync
- [ ] `nmap -sV -p-` from an external host — confirm only port 22 is exposed
- [ ] `ssh root@<IP>` — confirm refusal
- [ ] A non-allow-listed account — confirm SSH refusal
- [ ] `systemd-analyze security health-report.service` — record the baseline exposure score
- [ ] Copy `10-hardening.conf`, the two systemd unit files, and the
      ssh-audit/Lynis reports into `02_SSH_Hardening/`,
      `03_Systemd/` and `04_Security_Audit/` for the record
- [ ] Take a final VM snapshot before deleting or cloning

This is a standard handoff checklist, not a list of failures — the
measures above are already verified; this is the final confirmation
pass before calling the server done.
