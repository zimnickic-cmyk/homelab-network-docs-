# LLD — Low-Level Design

## 1. IP Addressing & VLAN Plan (IPAM)

| VLAN ID | Name | Subnet | Mask | Gateway (OPNsense) | DHCP | Notes |
| :---: | :--- | :--- | :--- | :--- | :---: | :--- |
| `10` | `MGMT` | `10.10.0.0/24` | `255.255.255.0` | `10.10.0.1` | No (static) | Physical-only admin (`MGMT-Admin`), OPNsense, Cisco SVI, Proxmox |
| `20` | `Servers` | `10.20.0.0/24` | `255.255.255.0` | `10.20.0.1` | No / Reservations | VMs, LXC, web services, Tailscale node |
| `30` | `Users` | `10.30.0.0/24` | `255.255.255.0` | `10.30.0.1` | Yes | Trusted workstations and laptops |
| `40` | `Monitoring` | `10.40.0.0/24` | `255.255.255.0` | `10.40.0.1` | No / Reservations | Prometheus, Grafana, SNMP, syslog collectors |
| `50` | `Guest` | `10.50.0.0/24` | `255.255.255.0` | `10.50.0.1` | Yes | Isolated guest/untrusted devices (WAN only) |
| `60` | `Backup` | `10.60.0.0/24` | `255.255.255.0` | `10.60.0.1` | No (static) | Backup storage (PBS/NAS) and replication targets |

## 2. Switch Port Mapping — Cisco Catalyst 2960

*(Verify exact port numbers against your running config before final commit.)*

| Port | Mode | Allowed / Access VLANs | Connected Device | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Gi0/1` (or `Fa0/24`) | Trunk (802.1Q) | `10,20,30,40,50,60` | Lenovo M710q (OPNsense) | Router-on-a-Stick uplink |
| `Gi0/2` | Trunk (802.1Q) | `10,20,40,60` | Dell OptiPlex 3050 (Proxmox) | VLAN-aware bridge (`vmbr0`) |
| `Fa0/1` | Access | `10` (`MGMT`) | `MGMT-Admin` workstation | Dedicated physical management port (consider port-security / sticky MAC) |
| `Fa0/2` | Access | `30` (`Users`) | Standard user workstation | Primary user endpoint (no `MGMT` access) |
| `Fa0/3` | Access | `50` (`Guest`) | AP / Guest port | Isolated access (WAN only) |
| `Fa0/4–0/22` | Shutdown | Unused | — | Administrative shutdown until needed |

## 3. Static Addresses & Key Hosts

| Host / Role | VLAN | IP | Management / Service Notes |
| :--- | :---: | :--- | :--- |
| OPNsense (M710q) | `10` | `10.10.0.1` | Inter-VLAN gateway, firewall, DNS; WebGUI (`443`), SSH (`22`) |
| Cisco Catalyst 2960 SVI | `10` | `10.10.0.2` | SSH (`22`) management only |
| Proxmox VE (OptiPlex 3050) | `10` | `10.10.0.10` | WebGUI (`8006`), SSH (`22`) |
| `MGMT-Admin` Workstation | `10` | `10.10.0.x` (static) | Dedicated physical port on Cisco 2960; sole authorized management station |
| Tailscale Node / Subnet Router | `20` | `10.20.0.x` (verify) | Runs in `VLAN 20`; exposes approved service ports only (do **not** advertise `10.10.0.0/24` or `10.50.0.0/24`) |
| Monitoring Server | `40` | `10.40.0.10` | Prometheus/Grafana, SNMP/syslog collector (verify actual IP) |
| Backup Target (PBS/NAS) | `60` | `10.60.0.10` | Isolated backup/replication endpoint (verify actual IP) |

## 4. Related Documentation

* [01-HLD.md](01-HLD.md) — High-Level Design and zone definitions.
* [03-firewall-acl.md](03-firewall-acl.md) — OPNsense inter-zone rules and Tailscale ACLs.
* [04-verification-checklist.md](04-verification-checklist.md) — Positive and negative testing procedures.
