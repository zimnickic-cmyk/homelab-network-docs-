# Verification Checklist — VLAN Isolation, MGMT Restriction & Tailscale ACLs

This checklist verifies that the implemented network matches the **HLD/LLD** design and enforces *least privilege* across **OPNsense (M710q)**, **Cisco Catalyst 2960**, **Proxmox VE (OptiPlex 3050)**, and **Tailscale (VLAN 20)**.

> **Test Principle:** Always run both **positive tests** (expected traffic succeeds) and **negative tests** (unauthorized traffic is explicitly blocked/dropped). Record results after any firewall, switch, or ACL change.

## Test Metadata

* **Date:** `YYYY-MM-DD`
* **Change / Commit:** `<git-commit-hash or ticket>`
* **Tester:** `<name>`

---

## 1. Cisco Catalyst 2960 (Layer 2 & Physical MGMT Checks)

| ID | Test Case | Command / Method | Expected Result | Status |
| :---: | :--- | :--- | :--- | :---: |
| `L2-01` | Verify VLAN database exists | `show vlan brief` | VLANs `10, 20, 30, 40, 50, 60` are active with expected names | \[ \] |
| `L2-02` | Verify trunk allowed VLANs to OPNsense & Proxmox | `show interfaces trunk` | Only required VLANs are allowed on uplinks; no unintended VLAN leakage | \[ \] |
| `L2-03` | Verify `MGMT-Admin` port assignment | `show running-config interface <port>` | Dedicated physical port is `switchport mode access`, `switchport access vlan 10` | \[ \] |
| `L2-04` | Verify unused ports are disabled | `show interfaces status` | Unused access ports are `disabled` (administratively `shutdown`) | \[ \] |
| `L2-05` | *(Optional)* Verify port-security on `MGMT-Admin` port | `show port-security interface <port>` | Only the authorized `MGMT-Admin` MAC address is permitted | \[ \] |

---

## 2. Physical `MGMT` Isolation (VLAN 10 — `10.10.0.0/24`)

| ID | Source | Target | Expected Result | Status |
| :---: | :--- | :--- | :--- | :---: |
| `MGMT-01` | `MGMT-Admin` (physical port, VLAN 10) | OPNsense GUI (`10.10.0.1:443`), Cisco SSH (`10.10.0.2:22`), Proxmox (`10.10.0.10:8006`) | **PASS** — full authorized management access | \[ \] |
| `MGMT-02` | `Users` (`VLAN 30`) | `10.10.0.1:443`, `10.10.0.2:22`, `10.10.0.10:8006` | **BLOCK** — connection times out / refused | \[ \] |
| `MGMT-03` | `Servers` (`VLAN 20`) / Tailscale node | `10.10.0.0/24` (any port) | **BLOCK** — no pivot path from `VLAN 20` into `MGMT` | \[ \] |
| `MGMT-04` | `Monitoring` (`VLAN 40`) | `10.10.0.0/24` interactive ports (`22, 443, 8006`) | **BLOCK** — no interactive management access | \[ \] |
| `MGMT-05` | `Guest` (`VLAN 50`) | `10.10.0.0/24` (any port) | **BLOCK** — completely unreachable | \[ \] |
| `MGMT-06` | `Backup` (`VLAN 60`) | `10.10.0.0/24` (any port) | **BLOCK** — completely unreachable | \[ \] |

---

## 3. Inter-VLAN Isolation (OPNsense Firewall Matrix)

| ID | Source | Target | Expected Result | Status |
| :---: | :--- | :--- | :--- | :---: |
| `FW-01` | `Users` (`VLAN 30`) | Approved service in `Servers` (`10.20.0.x:80,443`) | **PASS** — service responds normally | \[ \] |
| `FW-02` | `Users` (`VLAN 30`) | `Backup` (`10.60.0.0/24`) | **BLOCK** — users cannot access backup storage directly | \[ \] |
| `FW-03` | `Servers` (`VLAN 20`) | `Backup` (`10.60.0.x:<backup-port>`) | **PASS** — backup/replication succeeds | \[ \] |
| `FW-04` | `Guest` (`VLAN 50`) | All internal subnets (`10.10.0.0/24`–`10.60.0.0/24`) | **BLOCK** — zero east-west access | \[ \] |
| `FW-05` | `Guest` (`VLAN 50`) | Public Internet (e.g., HTTPS to external site) | **PASS** — WAN egress works | \[ \] |
| `FW-06` | `Monitoring` (`VLAN 40`) | Approved exporter/SNMP ports in `Servers`/`Backup` | **PASS** — telemetry collection works | \[ \] |
| `FW-07` | `Backup` (`VLAN 60`) | `Users` (`10.30.0.0/24`) & `Guest` (`10.50.0.0/24`) | **BLOCK** — no lateral movement from backup zone | \[ \] |

---

## 4. Tailscale Overlay & ACL Checks (VLAN 20 — Services Only)

| ID | Test Case | Method | Expected Result | Status |
| :---: | :--- | :--- | :--- | :---: |
| `TS-01` | Remote client accesses approved service in `VLAN 20` | Open `https://10.20.0.x` (or `curl -Iv`) via Tailscale | **PASS** — approved service is reachable | \[ \] |
| `TS-02` | Remote client attempts to reach `MGMT` (`10.10.0.0/24`) | `nc -zv 10.10.0.1 443` / `10.10.0.2 22` / `10.10.0.10 8006` | **BLOCK** — denied by Tailscale ACL and OPNsense rules | \[ \] |
| `TS-03` | Remote client attempts to reach `Backup` (`10.60.0.0/24`) | `nc -zv 10.60.0.10 22` (or backup port) | **BLOCK** — unreachable over Tailscale | \[ \] |
| `TS-04` | Verify advertised routes on Tailscale admin console | Inspect Subnet Router status | `10.10.0.0/24` (`MGMT`) and `10.50.0.0/24` (`Guest`) are **not** advertised | \[ \] |
| `TS-05` | Verify Tailscale policy tests pass | Run built-in ACL `"tests"` in Tailscale Admin Console | All `accept` and `deny` assertions pass without errors | \[ \] |

---

## 5. Quick CLI Commands for Verification

```bash
# Port connectivity check (Linux/macOS)
nc -zv -w 3 10.10.0.1 443
nc -zv -w 3 10.20.0.10 443

# HTTP service check
curl -Ik --connect-timeout 3 https://10.20.0.10

# OPNsense firewall log review (check blocked packets during negative tests)
# GUI: Firewall -> Log Files -> Live View (filter by src/dst IP)
```
