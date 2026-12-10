# DNS Server — dnsvit (172.16.10.2)

## Service configuration

**What & why:**
BIND9 is configured as authoritative for the `vitaltech.corp` zone 
(direct and reverse lookup), and as a recursive resolver for the LAN. 
Recursion, query, and cache access are restricted to the 172.16.10.0/24 
subnet to prevent misuse as an open resolver. Zone transfers are 
explicitly denied, and the server does not disclose its version.

**Configuration:**
![named.conf.options](images/config-named-options.png)
![named.conf.local](images/config-named-local.png)

**Proof it works:**
Direct and reverse lookups confirmed from the client, we can use `nslookup` or `dig`(but dig can't works on Windows):

![dig direct and reverse](images/proof-dig-dns.png)

Zone transfer attempt refused:

![AXFR denied](images/proof-axfr-denied.png)

External scan confirms no information leakage:

![nmap scan](images/proof-nmap-scan.png)

---

## Security audit

After deploying DNS with its default system security (no firewall, 
default SSH settings), I audited the server to check what was actually 
exposed.

**Findings:**

| Check | Result |
|---|---|
| `nft list ruleset` | No rules are configured; only the default rules are present.  |
| `sshd -T` | Password authentication enabled, listening on `0.0.0.0:22` and `[::]:22` |

![audit firewall before](images/audit-firewall.png)
![audit ssh before](images/audit-ssh-before.png)

**Risk:**
With no firewall and password-based SSH reachable from the entire 
subnet, any compromised or malicious host on the LAN could reach every 
service on this server, including an attempt to brute-force the admin 
account.

---

## Hardening: firewall and SSH

To address the findings above, I deployed an nftables firewall and 
hardened SSH.

**nftables:**
Default-deny policy on `input` and `forward`. Only DNS traffic from the 
intranet subnet and SSH from the administrator's workstation are 
explicitly allowed.

![nftables config](images/config-nftables.png)

**SSH:**
Restricted to the intranet interface, key-based authentication only, 
root login disabled, access limited to a single admin account.

![ssh hardening config](images/config-ssh-hardening.png)

**Verification:**

Firewall active, DNS still resolving through it:

![nft ruleset active](images/proof-ruleset-active.png)
![dig after firewall](images/proof-dig-after-firewall.png)

SSH password authentication refused, key accepted:

![ssh key-only denied](images/proof-ssh-keyonly-denied.png)

---

## Additional hardening

**Zone file storage:**
Zone files were initially stored in `/var/cache/bind`, a location 
meant for temporary/regenerable data. Moved to `/var/lib/bind`, the 
conventional location for persistent BIND data.

![named.conf.local updated](images/config-named-local-updated.png)

**Automated security updates:**
Configured `unattended-upgrades`, limited to the security repository, 
with automatic reboot disabled.

![unattended-upgrades config](images/config-unattended-upgrades.png)
![dry-run output](images/proof-dryrun.png)

---

## Out of scope

Active interception testing (DNS/ARP spoofing, cache poisoning) is not 
covered here and is planned as a separate, dedicated pentest project.