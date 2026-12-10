# DNS & DHCP Infrastructure — Configuration and Security Hardening (Debian)

This repository contains the configuration I used to make my DNS and DHCP servers functional and secure.

## Overview

This lab was built to understand how DNS and DHCP services can be configured and hardened on a Debian server. DNS and DHCP are configured on two separate Debian systems. On every server, I deployed the service and configured an nftables firewall to ensure security and limit the attack surface.

| Service | Configuration | Security |
| --- | --- | --- |
| DNS | Authoritative zone for vitaltech.corp (direct + reverse lookup), recursive resolver for the LAN | nftables firewall denying everything except DNS and SSH traffic |
| DHCP | Assigns dynamic IPs to workstations on the intranet | nftables firewall denying everything except DHCP and SSH traffic |

SSH is configured on both servers to allow remote administration: key-based authentication only (no password), no root login, and access restricted to the administrator's workstation IP.

## Architecture

| Server | IP | Role |
| --- | --- | --- |
| dnsvit (DNS) | 172.16.10.2 | Resolves names to IPs (direct and reverse), SSH access for admin |
| dhcpServer (DHCP) | 172.16.10.3 | Assigns dynamic IPs to workstations, SSH access for admin |

```
Intranet 172.16.10.0/24
 ├── DNS server        (172.16.10.2)
 ├── DHCP server       (172.16.10.3)
 ├── Debian client     (dynamic IP via DHCP)
 └── Windows 10 client (dynamic IP via DHCP)
```

Both Debian and Windows 10 clients were used to confirm that the services actually work for different operating systems.

## Full audit

Each server was audited after initial deployment (default security), then hardened based on the findings. Full details, with screenshots of each configuration and proof it works, are available here:

- [DNS server audit & hardening](DNS/dns.md)
- [DHCP server audit & hardening](DHCP/dhcp.md)

## Out of scope

Both servers were audited and hardened at the configuration level. Active man-in-the-middle testing (DNS spoofing, ARP spoofing, DHCP starvation) was not performed here — it's planned as a separate, dedicated pentest project.

## Stack / Tools

- Three Debian systems:
  - Two installed with minimal tools and SSH, running the DNS and DHCP services
  - One Debian client with a KDE desktop, used as a test workstation
- BIND9 to install, configure, and harden the DNS service
- Kea to install, configure, and harden the DHCP service
- nftables to filter network traffic and reduce the attack surface
- OpenSSH for secure remote administration
- unattended-upgrades for automated security patching
