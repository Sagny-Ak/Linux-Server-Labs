# SSH Hardening

Three layers of control: authentication (who can connect),
cryptography (how the connection is protected), and behavior (what a
connection is allowed to do once established).

## Summary

| Block | Driven by | Purpose |
|---|---|---|
| Authentication | Manual design | Key-only, no root, allow-list |
| Cryptography | `ssh-audit` findings | Remove weak/suspect algorithms |
| Behavior | `Lynis` suggestions | Reduce forwarding/session surface, improve logging |

All three blocks live in one drop-in file, read before the package
default and never overwritten by updates:

```
/etc/ssh/sshd_config.d/10-hardening.conf
```

![Full hardening config file](images/hardening_conf_full.png)

---

## VT-SSH 01 — Key-only authentication

**Scope**: `10-hardening.conf`, applies to every SSH connection.

**Why**: password guessing is eliminated as an attack path entirely —
only possession of the private key authenticates. Root is removed from
SSH altogether, and only the named admin account may connect, whatever
other accounts exist on the box.

**Configuration**

| Setting | Value |
|---|---|
| PubkeyAuthentication | yes |
| PasswordAuthentication | no |
| KbdInteractiveAuthentication | no |
| PermitRootLogin | no |
| MaxAuthTries | 3 |
| AllowUsers | vital |
| X11Forwarding | no |

### Verification

**Public key installed with correct permissions** —
`ls -ld ~/.ssh ~/.ssh/authorized_keys`:
```
drwx------ 2 vital vital 4096 Nov 26 16:05 .ssh
-rw------- 1 vital vital   91 Nov 26 16:05 .ssh/authorized_keys
```

**Key login works** — `ssh -i ~/.ssh/id_ed25519_ssh-srv vital@<IP>`
connects via key (ssh-agent held the key; `ssh-add -l` confirmed the
fingerprint), no password requested.

**Password login refused** — `ssh -o PubkeyAuthentication=no vital@<IP>`:
```
vital@192.168.122.155: Permission denied (publickey).
```
No password prompt at all, confirming password auth is fully disabled
rather than just deprioritized.

![Password login refused](images/test_password_refused.png)

**To confirm before reuse**: root login refusal and a non-allow-listed
account refusal — see the handoff checklist in the root README.

---

## VT-SSH 02 — Cryptographic hardening (ssh-audit)

**Scope**: `10-hardening.conf`, `KexAlgorithms` / `HostKeyAlgorithms` /
`Ciphers` / `MACs`.

**Why**: OpenSSH's defaults keep a wide set of algorithms for backward
compatibility with old clients, including some considered broken
(SHA-1-based MACs) or suspect (NSA-linked NIST elliptic curves). The
list below keeps only what `ssh-audit` did not flag, preferring
post-quantum-resistant key exchange where OpenSSH 10 offers it.

**Configuration**

| Directive | Value |
|---|---|
| KexAlgorithms | `mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com` |
| HostKeyAlgorithms | `rsa-sha2-512,rsa-sha2-256,ssh-ed25519` |
| Ciphers | `chacha20-poly1305@openssh.com,aes128-gcm@openssh.com,aes256-gcm@openssh.com,aes128-ctr,aes192-ctr,aes256-ctr` |
| MACs | `hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com,umac-128-etm@openssh.com` |

### Verification

**Before** — `ssh-audit <IP>`, run before this block existed: 3 `fail`
entries (NSA-suspect elliptic curves), several `warn` entries (no
post-quantum protection, SHA-1, non-ETM MAC modes), and a 12-algorithm
`(rec)` removal list.

![ssh-audit before](images/ssh_audit_before.png)

**After** — same scan, after this block applied: every remaining
entry marked `[info]` only — 0 `fail`, 0 `warn`, no `(rec)` section.

![ssh-audit after](images/ssh_audit_after.png)

**Values in effect** — `sudo sshd -T | grep -Ei '^kexalgorithms|^hostkeyalgorithms|^ciphers|^macs'`
matched the table above exactly.

---

## VT-SSH 03 — Behavioral hardening (Lynis suggestions)

**Scope**: `10-hardening.conf`, final block.

**Why**: reduces what an authenticated SSH session is allowed to do,
beyond who can authenticate. Disables tunneling/agent-forwarding
(each is a potential pivot point if an account is ever compromised),
caps concurrent sessions per connection, and raises log detail.

**Configuration**

| Setting | Value |
|---|---|
| AllowTcpForwarding | no |
| AllowAgentForwarding | no |
| TCPKeepAlive | no |
| MaxSessions | 2 |
| ClientAliveCountMax | 2 |
| LogLevel | VERBOSE |

![Config block — Lynis additions](images/hardening_conf_lynis_block.png)

### Verification

**Values applied** — `sudo sshd -T | grep -Ei 'allowtcpforwarding|allowagentforwarding|tcpkeepalive|maxsessions|clientalivecountmax|loglevel'`:
```
maxsessions 2
clientalivecountmax 2
tcpkeepalive no
allowtcpforwarding no
allowagentforwarding no
loglevel VERBOSE
```

**Reload clean, key login still works** — `sudo sshd -t` returned no
output (valid syntax), `sudo systemctl reload ssh` succeeded, and a
second-terminal key login still worked before the original session was
closed.

**Lynis `SSH-7408` suggestions cleared** — re-running Lynis showed the
6 applied items no longer listed, except `Port (set 22 to )`, which is
kept at 22 — see the root README's scope decisions.

See [04_Security_Audit](../04_Security_Audit/Security_Audit.md) for
the full before/after Lynis scores.
