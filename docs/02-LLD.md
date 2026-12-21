# LLD — Low-Level Design

## 1. IP Addressing & VLAN Plan (IPAM)
| VLAN ID | Name | Subnet | Gateway (OPNsense) | DHCP | Notes |
| :---: | :--- | :--- | :--- | :---: | :--- |
| `10` | `MGMT` | `10.10.10.0/24` | `10.10.10.1` | No (static) | Proxmox, Cisco SVI, OPNsense GUI |
| `20` | `LAN` | `10.10.20.0/24` | `10.10.20.1` | Yes | User workstations |
| `30` | `SERVERS` | `10.10.30.0/24` | `10.10.30.1` | No / Reservations | Proxmox services |
| `40` | `LAB` | `10.10.40.0/24` | `10.10.40.1` | Yes | Test machines |
| `50` | `IOT` | `10.10.50.0/24` | `10.10.50.1` | Yes | Isolated devices |

*(Replace the addressing scheme with your actual subnets, e.g., `192.168.x.0/24`.)*

## 2. Switch Port Mapping — Cisco Catalyst 2960
| Port | Mode | VLAN / Native | Connected Device | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Gi0/1` (or `Fa0/24`) | Trunk (802.1Q) | Allowed: 10,20,30,40,50 | Lenovo M710q (OPNsense) | Uplink / Router-on-a-Stick |
| `Gi0/2` | Trunk (802.1Q) | Allowed: 10,30,40 | Dell OptiPlex 3050 (Proxmox) | `vmbr0` (VLAN-aware bridge) |
| `Fa0/1` | Access | VLAN 20 (`LAN`) | Admin PC | — |
| `Fa0/2–0/4` | Access | VLAN 50 (`IOT`) | IoT devices / AP | — |
| `Fa0/5–0/22` | Shutdown | Unused | — | Unused ports disabled |

## 3. Static Addresses for Key Management Hosts
| Host | VLAN | IP | Management Services |
| :--- | :---: | :--- | :--- |
| OPNsense (M710q) | 10 | `10.10.10.1` | HTTPS (`443`), SSH (`22`) |
| Cisco 2960 | 10 | `10.10.10.2` | SSH (`22`) |
| Proxmox (OptiPlex 3050) | 10 | `10.10.10.10` | HTTPS (`8006`), SSH (`22`) |
