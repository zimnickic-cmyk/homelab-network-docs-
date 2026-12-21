# HLD — Homelab Network Architecture

## 1. Project Objective
Design and implement a segmented home laboratory network providing:
- strict separation of management, server, lab, trusted user, and IoT traffic,
- controlled remote access via an overlay network (Tailscale) following the *least privilege* principle,
- reproducible documentation built for easy maintenance and auditing.

## 2. Core Components
| Layer | Device / Platform | Role |
| :--- | :--- | :--- |
| Router / Firewall | Lenovo M710q (OPNsense) | Default gateway for VLANs, NAT, inter-zone firewall, DNS |
| L2 Access Switch | Cisco Catalyst 2960 | 802.1Q segmentation (trunks + access ports), Layer 2 isolation |
| Hypervisor | Dell OptiPlex 3050 (Proxmox VE) | Host for virtual machines and LXC containers |
| Remote Access (Overlay) | Tailscale | Remote access with zero WAN port forwarding |

## 3. Security Zones (VLANs)
- **MGMT** — management plane (Proxmox WebGUI/SSH, OPNsense GUI/SSH, Cisco 2960 SSH)
- **LAN / TRUSTED** — primary user endpoints (PC, laptop)
- **SERVERS** — production/home services (VMs/LXC)
- **LAB** — testing and sandbox environment (safe to break and rebuild)
- **IOT / GUEST** — untrusted devices, internet access only

## 4. Core Traffic Flows (Design Assumptions)
- Default inter-zone policy: **DENY ALL**.
- `LAN / TRUSTED` → scoped access to services in `SERVERS`.
- `Admin (Tailscale / designated host)` → access to `MGMT`.
- `IOT / GUEST` → no access to any internal VLAN (WAN only).
- `Tailscale` does not bypass the `MGMT` zone — overlay traffic is restricted via role-based ACLs (tags and explicit ports).
