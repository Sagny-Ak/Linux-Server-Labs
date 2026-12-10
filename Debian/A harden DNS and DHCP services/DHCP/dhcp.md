# DHCP Server — dhcpServer (172.16.10.3)

## Service configuration

**What & why:**
Kea DHCP4 is configured to assign dynamic IP addresses to workstations 
on the intranet (pool `172.16.10.100–200`), with the DNS server and 
domain name distributed to clients via DHCP options.

**Configuration:**
![kea-dhcp4.conf](images/config-kea.png)

**Proof it works:**
Client successfully obtains a lease:

![lease assigned](images/proof-lease-assigned.png)

---

## Security audit

Same approach as the DNS server: audited the server as deployed, 
before adding any extra security layer.

**Findings:**

| Check | Result |
|---|---|
| `ps`, `ls -l /etc/kea /var/lib/kea` | Running under dedicated `_kea` user, files not world-readable — correct by default |
| `nft list ruleset` | Empty — no firewall rules at all |
| `sshd -T` | Password authentication enabled, listening on all interfaces |

![Initial audit](images/initial-audit.png)

**Risk:**
Service permissions were already correct, but the lack of firewall and 
password-based SSH exposed the server to the same risk identified on 
the DNS server.

---

## Hardening: firewall and SSH

**nftables:**
Default-deny policy. DHCP traffic is allowed by interface rather than 
source IP — a DHCP client sends its initial DISCOVER from `0.0.0.0`, 
before it has an address, so source-based filtering doesn't apply the 
way it does for DNS or SSH.

![nftables config](images/config-nftables.png)

**SSH:**
Same hardening as the DNS server: key-only authentication, root login 
disabled, access limited to the administrator's workstation.

![ssh hardening config](images/config-ssh-hardening.png)

**Verification:**

Firewall active, client still obtains a lease through it:

![nft ruleset active](images/proof-ruleset-active.png)
![lease after firewall](images/proof-lease-after-firewall.png)

SSH password authentication refused:

![ssh key-only denied](images/proof-ssh-keyonly-denied.png)

---

## Additional hardening

**Automated security updates:**
Configured `unattended-upgrades`, security repository only, no 
automatic reboot.

![unattended-upgrades config](images/config-unattended-upgrades.png)
![20auto-upgrades output](images/proof-unattended-upgrades.png)

---

## Out of scope

Active interception testing (DHCP starvation, rogue DHCP server) is 
not covered here and is planned as a separate, dedicated pentest 
project.