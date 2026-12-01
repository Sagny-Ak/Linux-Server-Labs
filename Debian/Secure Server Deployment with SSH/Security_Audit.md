# Security Audit

Security testing method for this project: classic authentication tests
plus one scanner (Lynis). Network-level scanning (nmap), heavier
scanners (OpenVAS, Nessus), and CVE-specific tooling (debsecan) are
introduced progressively in later projects in this series rather than
all at once, so each tool is understood before its output is trusted.

## Summary

| Test type | Tool | Result |
|---|---|---|
| SSH crypto quality | `ssh-audit` | 0 fail/warn after hardening (from 3 fail, several warn) |
| Password login refusal | `ssh` manual | Confirmed refused, no prompt |
| Overall hardening | `Lynis` | 66 → 71 / 100 |

See the root README's handoff checklist for tests planned but not yet
re-confirmed on this specific server (port scan, root-login refusal,
unauthorized-account refusal).

---

## VT-AUDIT 01 — SSH cryptographic audit (ssh-audit)

See [02_SSH_Hardening](../02_SSH_Hardening/SSH_Hardening.md) for full
detail. Summary:

| | Before | After |
|---|---|---|
| `fail` | 3 (NSA-suspect curves) | 0 |
| `warn` | several (no PQ protection, SHA-1, non-ETM MACs) | 0 |
| `(rec)` removal list | 12 algorithms | none |

---

## VT-AUDIT 02 — Manual authentication tests

See [02_SSH_Hardening](../02_SSH_Hardening/SSH_Hardening.md), VT-SSH 01,
for the password-refusal test and its output.

---

## VT-AUDIT 03 — Lynis overall audit

**Scope**: whole server, `lynis audit system`.

**Why**: Lynis checks far beyond SSH (users, file permissions, kernel
sysctl values, logging, boot, installed packages), giving a broad,
numeric measure of hardening rather than a single-service view.

### Results

**Baseline** — after SSH key/crypto hardening, before the
Lynis-suggested SSH tweaks: **Hardening index 66/100** (252 tests), 1
`Warning` (a lab-only limitation: only one responsive DNS resolver
configured), 43 `Suggestions`.

![Lynis 66](images/lynis_66.png)

**After applying the SSH-specific suggestions**: **Hardening index
71/100** (+5). All `SSH-7408` suggestions cleared except the
deliberately-kept port 22.

![Lynis 71](images/lynis_71.png)

### Suggestions routed to later projects in this series

| Lynis control | Suggestion | Where it's covered |
|---|---|---|
| DEB-0880, BOOT-5264, BOOT-5122 | fail2ban, systemd service hardening, GRUB password | Server Hardening project |
| AUTH-9230/9262/9286/9328 | Password hashing rounds, strength tool, aging, umask | User & Access Management project |
| FILE-6310 | Separate `/home` partition | Storage Management project |
| ACCT-9622/9626/9628, LOGG-2154 | Process accounting, sysstat, auditd, remote logging | Logging & Troubleshooting project |
| BANN-7126/7130 | Legal login banner | Low priority, optional |
| FINT-4350, HRDN-7230 | File integrity tool, malware scanner | Optional — debatable value on a minimal lab server |
| NETW-2705 | Second DNS resolver | Lab-only limitation, not worth fixing on a disposable VM |

This routing is a scope decision, documented once in the root README,
not a list of unresolved problems.
