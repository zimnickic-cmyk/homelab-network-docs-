# Homelab Network Architecture — VLAN Segmentation & Tailscale Overlay

Network architecture documentation, L2/L3 segmentation, access control policies, and verification procedures for a homelab environment. Built using a **HLD / LLD / Firewall & ACL Matrix** approach with a focus on *least privilege*, *defense in depth*, and reproducible configuration.

> **Anonymization Notice:** All IP addresses, hostnames, keys, and configuration excerpts in this repository have been anonymized for public release.

## Executive Summary (For Recruiters & Tech Leads)

* **Scope:** Designed, implemented, and documented a 6-zone segmented LAN/VLAN network (`VLAN 10–60`) with inter-zone firewall policies and service-scoped remote access — with zero management ports exposed to the WAN.
* **Key Architectural Decisions:**
  * Strict physical isolation of the management plane (**`VLAN 10 — MGMT`**): OPNsense, Cisco Catalyst 2960, and Proxmox VE are accessible **only via a dedicated physical switch port and the `MGMT-Admin` workstation**.
  * Default-deny policy for all east-west (inter-VLAN) traffic enforced by **OPNsense**.
  * **Tailscale overlay hosted inside `VLAN 20 (Servers)`** and restricted via ACLs strictly to approved application services — zero routing paths into `MGMT`, `Users`, `Guest`, or `Backup`.
* **Verification:** Documented positive and negative isolation tests across L2, L3, and overlay layers.

## Topology (HLD)

![Homelab network topology diagram](diagrams/homelab-topology.png)

*Editable source:* [`diagrams/homelab-topology.drawio`](diagrams/homelab-topology.drawio)

## Tech Stack

| Layer | Solution | Role |
| :--- | :--- | :--- |
| Firewall / Router | OPNsense (Lenovo M710q) | Inter-VLAN routing (VLANs 10–60), NAT, DNS, zone-based firewall rules |
| Access Switch | Cisco Catalyst 2960 | 802.1Q trunks, access ports, Layer 2 segmentation & physical MGMT port |
| Hypervisor | Proxmox VE (Dell OptiPlex 3050) | Virtual machines, LXC containers, VLAN-aware bridge (`vmbr0`) |
| Overlay VPN | Tailscale (`VLAN 20`) | Remote access strictly limited to approved services in `Servers` |
| Docs / VCS | Markdown, draw.io, Git | Version-controlled HLD/LLD, rule matrices, and test checklists |

## Documentation Index

* [01-HLD.md — High-Level Design](docs/01-HLD.md) — project goals, security zones, and core traffic flow assumptions.
* [02-LLD.md — Low-Level Design](docs/02-LLD.md) — IPAM plan, Cisco 2960 port mapping, static hosts, and Tailscale routing notes.
* [03-firewall-acl.md — Firewall & ACL Matrix](docs/03-firewall-acl.md) — OPNsense inter-zone rules and Tailscale ACL policy (`hujson`).
* [04-verification-checklist.md — Verification Checklist](docs/04-verification-checklist.md) — positive and negative testing checklist for L2, L3, MGMT, and Tailscale.
* [configs/](configs/) — anonymized configuration exports and implementation notes.

## Security & Operational Hygiene

* Zero direct WAN exposure for management interfaces (OPNsense, Proxmox, Cisco SSH).
* Physical-only administrative access to `MGMT` (`VLAN 10`).
* Role-based Tailscale policy (`tag:services-node`, `tag:remote-user`) with automated policy tests.
* Pre-commit review to prevent leaking secrets, keys, or public IP addresses.

## Roadmap

* \[ \] Automated configuration backups (e.g., Ansible/scripts with secret masking).
* \[ \] Full Prometheus/Grafana & SNMP/syslog telemetry integration inside `VLAN 40 (Monitoring)`.
* \[ \] Regular execution of regression tests after ACL or firewall changes.
