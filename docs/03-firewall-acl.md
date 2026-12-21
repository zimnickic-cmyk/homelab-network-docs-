# Firewall & ACL Matrix — OPNsense & Tailscale

This document defines the inter-zone firewall policies enforced by **OPNsense (Lenovo M710q)** and the overlay access control policies enforced by **Tailscale (VLAN 20)**.

The design follows a **Defense in Depth** and **least privilege** approach:

* Default policy for all inter-VLAN (east-west) traffic is **DENY ALL**.
* The **MGMT plane (`VLAN 10`)** is strictly isolated and accessible **only via a dedicated physical port** on the Cisco Catalyst 2960 switch using the `MGMT-Admin` workstation.
* **Tailscale (`VLAN 20`)** provides services-only remote access; it has zero visibility or routing paths into `MGMT`, `Users`, `Guest`, or `Backup`.

---

## 1. OPNsense Inter-Zone Firewall Matrix

Rules in OPNsense are evaluated **inbound (`in`)** on the respective source VLAN interface using *first-match* logic.

| No. | Source Zone | Source | Destination | Port / Protocol | Action | Justification |
| :---: | :--- | :--- | :--- | :--- | :---: | :--- |
| **1** | `MGMT` (`VLAN 10`) | `MGMT-Admin` (`10.10.0.x`) | `MGMT` (`10.10.0.0/24`) | TCP `22, 443, 8006` | **ALLOW** | Exclusive local administration (OPNsense, Cisco SSH, Proxmox) |
| **2** | `ALL` (excl. `MGMT-Admin`) | Any (`VLAN 20–60`, Tailscale) | `MGMT` (`10.10.0.0/24`) | Any | **BLOCK** | Enforce physical-only MGMT access; prevent inter-VLAN or VPN pivots |
| **3** | `Users` (`VLAN 30`) | `10.30.0.0/24` | `Servers` (`10.20.0.0/24`) | TCP `80, 443` | **ALLOW** | User access to internal web applications and services |
| **4** | `Servers` (`VLAN 20`) | `Tailscale_Node_IP` | `MGMT` (`10.10.0.0/24`) | Any | **BLOCK** | Explicit safeguard blocking Tailscale node from reaching MGMT |
| **5** | `Servers` (`VLAN 20`) | `10.20.0.0/24` | `Backup` (`10.60.0.0/24`) | Scoped backup ports | **ALLOW** | Scheduled backups and replication jobs |
| **6** | `Monitoring` (`VLAN 40`) | `10.40.0.0/24` | `Servers`, `Backup` | UDP `161`, TCP `9100` | **ALLOW** | Telemetry, SNMP polling, and metrics scraping *(adjust ports to stack)* |
| **7** | `Users/Servers/Mon/Guest` | `VLAN net` | `This Firewall` (OPNsense) | UDP/TCP `53` | **ALLOW** | Local DNS resolution (must be placed **above** RFC1918 block rules) |
| **8** | `Guest` (`VLAN 50`) | `10.50.0.0/24` | `RFC1918` (`10.10.0.0/8`) | Any | **BLOCK** | Complete east-west isolation from all internal networks |
| **9** | `Backup` (`VLAN 60`) | `10.60.0.0/24` | `RFC1918` (`10.10.0.0/8`) | Any | **BLOCK** | Prevent lateral movement originating from the backup zone |
| **10** | `ALL` | Any | `WAN` | Any *(per zone policy)* | **ALLOW** | Controlled outbound Internet access |
| **11** | `ALL` | Any | `Any` | Any | **BLOCK** | Explicit default *deny all* (log enabled for auditing) |

> **Operational Note (`BLOCK` vs `REJECT`):** Use `BLOCK` (silent drop) for `Guest` and unauthorized `MGMT` access attempts to avoid leaking topology details. `REJECT` may optionally be used inside trusted internal segments (`Users` → `Servers`) for faster troubleshooting.

---

## 2. Tailscale Overlay Policy (`tailscale-acl.hujson`)

Tailscale operates inside **`VLAN 20` (`Servers`)**. Rather than granting broad L3 access (`*:*`), access is strictly scoped using tags, destination IPs, and explicit ports.

* **Advertised routes:** Only approved service prefixes/hosts inside `10.20.0.0/24` (if acting as a subnet router).
* **Explicitly excluded routes:** `10.10.0.0/24` (`MGMT`), `10.50.0.0/24` (`Guest`), and `10.60.0.0/24` (`Backup`) must **never** be advertised.

```jsonc
{
  "tagOwners": {
    "tag:services-node": ["autogroup:admin"],
    "tag:remote-user": ["autogroup:admin"]
  },

  "acls": [
    // Remote users/admins can reach ONLY approved services in VLAN 20 (Servers)
    {
      "action": "accept",
      "src": ["autogroup:member", "tag:remote-user"],
      "dst": [
        "10.20.0.0/24:80,443" // Replace with exact service IPs/ports as needed
      ]
    }
  ],

  // Automated policy assertions (run in Tailscale Admin Console)
  "tests": [
    {
      "src": "autogroup:member",
      "accept": [
        "10.20.0.10:443"
      ],
      "deny": [
        "10.10.0.1:443",  // OPNsense WebGUI (MGMT)
        "10.10.0.2:22",   // Cisco 2960 SSH (MGMT)
        "10.10.0.10:8006", // Proxmox WebGUI (MGMT)
        "10.60.0.10:22"   // Backup target
      ]
    }
  ]
}
```

---

## 3. Related Documentation

* [01-HLD.md](01-HLD.md) — High-Level Design and zone definitions.
* [02-LLD.md](02-LLD.md) — IPAM plan, switch port mapping, and static hosts.
* [04-verification-checklist.md](04-verification-checklist.md) — Positive and negative testing procedures.
