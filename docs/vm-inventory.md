# VM Inventory & Live Baseline (Updated 2026-12-17)

Audited from VMware Workstation on a **16 GB RAM** host (Intel Core i5-12450H, 8C/12T).

## 1. Lab VMs

| VM Display Name | Folder | Role | Guest OS | Zone / VMnet | Static IP | Allocated RAM | Baseline Snapshot / State |
|---|---|---|---|---|---|---|---|
| **`Gatekeeper`** | `FreeBSD version 10 and earlier 64-bit` | Firewall, zone router | pfSense CE 2.9.2 | WAN + VMnet10/12/13/14 | `.1` per zone | `1024 MB` | ✅ `04-phase1-zones-verified` (+ TCP `9997` rule) |
| **`Citadel-DC`** | `Windows Server 2025` | AD DS, DNS, Sysmon, Splunk UF, Analyst Browser | Windows Server 2025 | Servers (`VMnet12`) | `10.10.20.10/24` | `2048 MB` | ✅ `02-phase3-uf-ready` (`soc.lab`, UF 10.0.2) |
| **`Sentinel-Eye`** | `Ubuntu 64-bit (2)` | **Splunk Enterprise 10.0.2** (`:8000` Web, `:9997` Receiver) | Ubuntu Server 24.04.5 LTS | Servers (`VMnet12`) | `10.10.20.20/24` | `3824 MB` *(`1.3 GiB` used)* | ✅ `03-phase4-ta-ready` (Windows + Sysmon TAs live) |
| **`Win10-Client`** | `Windows 10 x64 (2)` | Endpoint, Sysmon64, Splunk UF | Windows 10 Pro x64 | Clients (`VMnet13`) | `10.10.30.10/24` | `2048 MB` | ✅ `02-phase3-uf-ready` (Sysmon SDDL fixed, UF live) |
| **`Red-Viper`** | `kal` | Validation / Red-Team Host | Kali Linux | Attacker (`VMnet10`) | `10.10.10.10/24` | `2048 MB` | 🟡 Ready on `VMnet10` (add `ATTACKER` rules before cross-zone runs) |
| **`Redhat-Hydra`** | `Red Hat Enterprise Linux 10 64-bit` | Enterprise Linux Client | RHEL 10 | Clients (`VMnet13`) | `10.10.30.20/24` | `2048 MB` | 🟡 Standby Linux endpoint (Profile B) |
| **`Reaper-Lab`** | `Windows 10 x64` | Isolated Malware Sandbox | Windows 10 (FLARE-VM) | Malware (`VMnet14`) | `10.10.40.10/24` | `2048 MB` | ✅ Isolated on `VMnet14` (explicit deny-all + log) |

## 2. RAM Profiles on 16 GB Host (Post-Splunk Optimization)

Because **Splunk Enterprise 10.0.2** uses only `1.3 GiB` inside a `3824 MB` VM, all five Core Profile VMs run comfortably inside **`~10.7 GB`** (leaving ~5 GB headroom for Windows host):

- **Profile A — Core AD & Cross-Zone Detection (`10.7 GB`):** `Gatekeeper` (`1.0G`) + `Citadel-DC` (`2.0G`) + `Sentinel-Eye` (`3.7G`) + `Win10-Client` (`2.0G`) + `Red-Viper` (`2.0G`).
- **Profile B — Linux Endpoint & Network (`8.7 GB`):** `Gatekeeper` (`1.0G`) + `Sentinel-Eye` (`3.7G`) + `Redhat-Hydra` (`2.0G`) + `Red-Viper` (`2.0G`).
- **Profile C — Isolated Malware Analysis (`6.7–8.7 GB`):** `Gatekeeper` (`1.0G`) + `Sentinel-Eye` (`3.7G`) + `Reaper-Lab` (`2.0–3.0G`).
