# VM Inventory & Pre-Flight State

Audited from VMware Workstation (`2026-12-14`) on a **16 GB RAM** host (Intel Core i5-12450H, 8C/12T).

## 1. Seven Lab VMs

| VM Display Name | Role | Guest OS | Zone / VMnet | Static IP | Tuned RAM | Current State |
|---|---|---|---|---|---|---|
| **`Gatekeeper`** | Firewall, zone router, Suricata IDS | pfSense CE 2.9.2 (FreeBSD) | WAN (NAT) + VMnet10/12/13/14 | `.1` per zone | 1.0–1.5 GB *(currently 612 MB)* | Installed, 5 NICs up, ATTACKER rules verified |
| **`Red-Viper`** | Adversary simulation | Kali Linux | Attacker (`VMnet10`) | `10.10.10.10/24` | 2.0 GB *(currently 4 GB)* | Installed, DNS & internet verified |
| **`Citadel-DC`** | Domain Controller & internal DNS | Windows Server 2025 | Servers (`VMnet12`) | `10.10.20.10/24` | 2.0 GB | OS installed; needs static IP & AD DS promotion |
| **`Sentinel-Eye`** | Elasticsearch, Kibana, Fleet Server | Ubuntu Server 24.04 LTS | Servers (`VMnet12`) | `10.10.20.20/24` | 5.0 GB *(ES heap 2 GB)* | Empty VM shell created; OS install pending (Phase 2) |
| **`Win10-Client`** *(currently `Windows 10 x64 (2)`)* | Domain-joined workstation | Windows 10 Pro x64 | Clients (`VMnet13`) | `10.10.30.10/24` | 2.0–2.5 GB | OS installed; switch NIC from `NAT` to `VMnet13` |
| **`Redhat-Hydra`** | Enterprise Linux client | Red Hat Enterprise Linux 10 | Clients (`VMnet13`) | `10.10.30.20/24` | 1.5–2.0 GB | OS installed on `VMnet13`; static IP via `nmcli` pending |
| **`Reaper-Lab`** | Isolated malware analysis box | Windows 10 (FLARE-VM) | Malware (`VMnet14`) | `10.10.40.10/24` | 2.0–3.0 GB | Full FLARE-VM build ready on `VMnet14` (isolated) |

## 2. Pre-Flight Checklist (Before Phase 1–2)

- [ ] **`Gatekeeper` RAM:** Bump from `612 MB` to `1024 MB` now (and `1536 MB` before turning on Suricata in Phase 2).
- [ ] **`Red-Viper` RAM:** Reduce from `4096 MB` to `2048 MB` for multi-VM runs.
- [ ] **`Sentinel-Eye`:** Reduce RAM from `6144 MB` to `5120 MB`; mount Ubuntu Server 24.04 LTS ISO in Phase 2.
- [ ] **`Win10-Client` (`Windows 10 x64 (2)`):** Switch `ethernet0` from `NAT` to **Custom (`VMnet13`)** once Phase 1 `CLIENTS` rules are in place.
- [ ] **pfSense NIC verification:** Always match rules by interface label (`SERVERS`, `CLIENTS`, `MALWARE`, `ATTACKER`) in pfSense `Interfaces > Assignments` rather than raw `.vmx` slot index.
