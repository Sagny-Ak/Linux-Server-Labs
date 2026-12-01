# Systemd — Custom Service and Timer

A small, sandboxed `oneshot` service reporting basic system health
(uptime, disk, memory), triggered every 15 minutes by a timer.
Demonstrates systemd unit authoring, least-privilege execution, and
recovery after a reboot.

## Summary

| Unit | Role |
|---|---|
| `health-report.service` | Runs the health-check script, sandboxed |
| `health-report.timer` | Triggers the service every 15 minutes |

Both in `/etc/systemd/system/`.

---

## VT-SYSD 01 — The script

**Scope**: `/usr/local/bin/health-report.sh`.

**Why**: kept in `/usr/local/bin` (the standard location for locally
authored scripts), owned by root with no write access for other
accounts — a script run automatically and writable by a non-root
account would be a privilege-escalation path.

**Configuration**

```bash
#!/bin/bash
set -euo pipefail
echo "uptime: $(uptime -p)"
echo "disk: $(df -h / | awk 'NR==2 {print $5" used on "$6}')"
echo "memory: $(free -h | awk '/Mem:/ {print $3"/"$2}')"
```

| Attribute | Value |
|---|---|
| Owner | `root:root` |
| Mode | `755` |

### Verification

**Runs cleanly by hand** — `sudo /usr/local/bin/health-report.sh`
prints three lines and exits 0.

> **Build note**: an early version had a misplaced closing parenthesis
> (`$(df -h) / | awk ...` instead of `$(df -h / | awk ...)`), which let
> bash expand `$5` itself instead of passing it to `awk`. `set -u`
> caught it immediately as `$5: unbound variable` rather than silently
> printing a wrong value — a real example of why `set -euo pipefail`
> earns its place on every script, not just this one.

---

## VT-SYSD 02 — The service

**Scope**: `/etc/systemd/system/health-report.service`.

**Why**: run with the least privilege the task needs. `DynamicUser`
gives it a throwaway unprivileged UID, `ProtectSystem=strict` makes the
filesystem read-only to it, `ProtectHome` blocks `/home` access, and
`PrivateTmp` isolates its `/tmp`. None of this is needed for the script
to work day to day — it limits the blast radius if it were ever
compromised.

**Configuration**

```ini
[Unit]
Description=Basic system health report

[Service]
Type=oneshot
ExecStart=/usr/local/bin/health-report.sh
DynamicUser=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
```

### Verification

**Manual run succeeds under systemd** —
`sudo systemctl start health-report.service`, then
`journalctl -u health-report.service -n 5`:
```
uptime: up 1 hour, 19 minutes
disk: 20% used on /
memory: 273Mi/1.9Gi
health-report.service: Deactivated successfully.
Finished health-report.service - Basic system health report.
```
`Deactivated successfully` is the expected end state for a `oneshot`
unit: it ran, exited 0, and returned to inactive.

**To record before reuse**: `systemd-analyze security
health-report.service`, as a baseline exposure score for this unit —
see the handoff checklist in the root README.

---

## VT-SYSD 03 — The timer

**Scope**: `/etc/systemd/system/health-report.timer`.

**Why**: `Persistent=true` ensures a missed run (server off at the
scheduled time) still happens once the server is back, instead of
silently skipping that interval.

**Configuration**

```ini
[Unit]
Description=Run the health report every 15 minutes

[Timer]
OnCalendar=*:0/15
Persistent=true

[Install]
WantedBy=timers.target
```

### Verification

**Enabled and running** — `sudo systemctl enable --now health-report.timer`,
confirmed via `systemctl list-timers --all | grep health`.

**Fires on its own schedule** — a run was logged exactly on a
quarter-hour mark (`23:30:00`) with no manual `systemctl start` issued
at that time, following an earlier `Persistent=true` catch-up run right
after a reboot (`23:27:44`).

**Survives a reboot** — after `sudo reboot`, the journal shows a new
boot ID followed by the automatic catch-up run, then the next
regularly scheduled run; `systemctl is-enabled health-report.timer`
still reports `enabled`.

![Journal across a reboot, with timer firing on schedule](images/journal_reboot_timer.png)
