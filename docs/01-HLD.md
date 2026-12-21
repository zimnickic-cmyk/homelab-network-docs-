# HLD — Homelab Network Architecture

## 1. Project Objective

Design and implement a segmented home laboratory network providing:

* strict separation of management, server, user, monitoring, guest, and backup traffic (`VLAN 10–60`),
* physical-only isolation of the management plane (`MGMT`) to eliminate remote or lateral-movement exposure,
* controlled, services-only remote access via an overlay network (`Tailscale` in `VLAN 20`) following the *least privilege* principle,
* reproducible documentation built for easy maintenance and auditing.

## 2. Core Components

| Layer | Device / Platform | Role |
| :--- | :--- | :--- |
| Router / Firewall | Lenovo M710q (OPNsense) | Default gateway for VLANs 10–60, NAT, inter-zone firewall, DNS |
| L2 Access Switch | Cisco Catalyst 2960 | 802.1Q segmentation (trunks + access ports), Layer 2 isolation, physical `MGMT-Admin` port |
| Hypervisor | Dell OptiPlex 3050 (Proxmox VE) | Host for virtual machines and LXC containers (`vmbr0` VLAN-aware bridge) |
| Remote Access (Overlay) | Tailscale (`VLAN 20`) | Service-scoped overlay access hosted in `Servers` (no direct `MGMT` or `Backup` exposure) |

## 3. Security Zones (VLANs)

* **VLAN 10 — MGMT (`10.10.0.0/24`)** — strictly isolated management plane (OPNsense GUI/SSH, Cisco 2960 SSH, Proxmox WebGUI/SSH). **Accessible only via a dedicated physical switch port and the `MGMT-Admin` workstation** (no VPN/Tailscale or inter-VLAN routing access).
* **VLAN 20 — Servers (`10.20.0.0/24`)** — hosted workloads, VMs, LXC containers, internal web services, and the Tailscale node.
* **VLAN 30 — Users (`10.30.0.0/24`)** — trusted user endpoints (PC, laptops, workstations).
* **VLAN 40 — Monitoring (`10.40.0.0/24`)** — telemetry collection (Prometheus, Grafana, SNMP polling, syslog/alerting).
* **VLAN 50 — Guest (`10.50.0.0/24`)** — untrusted/isolated devices; internet access only (all RFC1918 traffic blocked).
* **VLAN 60 — Backup (`10.60.0.0/24`)** — backup targets (PBS/NAS) and replication traffic, isolated from user and guest networks.

## 4. Core Traffic Flows (Design Assumptions)

* Default inter-zone policy: **DENY ALL** (east-west traffic blocked unless explicitly allowed).
* `MGMT-Admin` (physical port on `VLAN 10`) → exclusive administrative access to `MGMT` (`10.10.0.0/24`).
* `Users (VLAN 30)` → scoped access to approved services in `Servers (VLAN 20)`; **no** access to `MGMT` or `Backup`.
* `Monitoring (VLAN 40)` → telemetry collection (SNMP/exporters/syslog) to permitted targets in `Servers` and `Backup` (no interactive management access to `MGMT`).
* `Servers (VLAN 20)` → backup traffic to `Backup (VLAN 60)` on designated backup ports only.
* `Guest (VLAN 50)` → no access to any RFC1918 internal VLAN (`10.10.0.0/24`–`10.60.0.0/24`); WAN only.
* `Tailscale (VLAN 20)` → **services-only access** (exposed application ports in `10.20.0.0/24`). `MGMT` (`10.10.0.0/24`) and `Backup` (`10.60.0.0/24`) are completely out of scope.

## 5. Related Documentation

* [02-LLD.md](02-LLD.md) — IPAM plan, switch port mapping, and static hosts.
* [03-firewall-acl.md](03-firewall-acl.md) — OPNsense inter-zone rules and Tailscale ACLs.
* [04-verification-checklist.md](04-verification-checklist.md) — Positive and negative testing procedures.
