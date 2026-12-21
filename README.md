# Homelab Network Architecture — VLAN Segmentation & Tailscale Overlay

Network architecture documentation, L2/L3 segmentation, access control policies, and remote management design for a homelab environment. Built using a **HLD / LLD / firewall matrix** approach with a focus on *least privilege* and reproducible configuration.

> **Anonymization Notice:** All IP addresses, hostnames, keys, and configuration excerpts in this repository have been anonymized for public release.

## Executive Summary (For Recruiters & Tech Leads)
- **Scope:** Designed, implemented, and documented a segmented LAN/VLAN network with inter-zone firewall policies and secure remote access — with zero management ports exposed to the WAN.
- **Key Architectural Decisions:**
  - Separated management plane (`MGMT`), production/home services (`SERVERS`), test lab (`LAB`), trusted endpoints (`LAN`), and isolated `IOT` devices.
  - Applied a *default-deny* policy for east-west (inter-VLAN) traffic.
  - Restricted Tailscale overlay access using role-based tags and explicit port-level ACLs instead of unrestricted L3 routing.
- **Verification:** Negative isolation testing across VLANs, management-port access checks, and anonymized configuration backups stored in `configs/`.

## Topology (HLD)

 ![Homelab network topology diagram](diagrams/homelab-topology.png)

*Editable source:* [`diagrams/homelab-topology.drawio`](diagrams/homelab-topology.drawio)

## Tech Stack
| Layer | Solution | Role |
| :--- | :--- | :--- |
| Firewall / Router | OPNsense (Lenovo M710q) | Inter-VLAN routing, NAT, DNS, zone-based firewall rules |
| Access Switch | Cisco Catalyst 2960 | 802.1Q trunks, access ports, L2 segmentation |
| Hypervisor | Proxmox VE (Dell OptiPlex 3050) | VMs and LXC containers, VLAN-aware bridge |
| Overlay VPN | Tailscale | Remote administrative access and scoped ACLs |
| Docs / VCS | Markdown, draw.io, Git | Version-controlled HLD/LLD and rule matrices |

## Documentation Index
- [01-HLD.md — High-Level Design](docs/01-HLD.md) — goals, security zones, traffic flow assumptions.
- [02-LLD.md — Low-Level Design](docs/02-LLD.md) — IPAM plan, switch port mapping, management hosts.
- [03-firewall-acl.md — Firewall & ACL Matrix](docs/03-firewall-acl.md) — OPNsense inter-zone rules and Tailscale ACLs (`hujson`).
- [configs/](configs/) — anonymized configuration exports and implementation notes.

## Security & Operational Hygiene
- No direct WAN exposure for management interfaces (OPNsense, Proxmox, Cisco SSH).
- Role-based Tailscale access control (tags, scoped subnets, explicit destination ports).
- Pre-commit review to prevent leaking secrets, keys, or public IP addresses.

## Roadmap
- [ ] Automated configuration backups (e.g., Ansible/scripts with secret masking).
- [ ] Monitoring and telemetry (SNMP / syslog / host metrics).
- [ ] Regression testing checklist to run after ACL or firewall changes.
