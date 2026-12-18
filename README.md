# `SOC-Lab-Blue` // Segmented Enterprise SOC & Splunk Detection Engineering Lab

[![SIEM](https://img.shields.io/badge/SIEM-Splunk_Enterprise_10.0.2-00c853?style=flat-square)](#)
[![Forwarders](https://img.shields.io/badge/Telemetry-Splunk_UF_10.0.2_%2B_Sysmon_v4.90-0078d4?style=flat-square)](#)
[![Network](https://img.shields.io/badge/Segmentation-5--Zone_pfSense_2.9.2-ff6f00?style=flat-square)](#)
[![Directory](https://img.shields.io/badge/Identity-Windows_Server_2025_AD-5c2d91?style=flat-square)](#)
[![Detections](https://img.shields.io/badge/Detections-SPL_%2B_Sigma_%28MITRE_ATT%26CK%29-d32f2f?style=flat-square)](#)

**Author:** Walid Ait Zaouit (`KuRo`) — SOC Analyst & Detection Engineer (`UTC+1`)  
**Companion Elastic (ELK) & AD Detection Repos:** [`soc-lab-v2`](https://github.com/KuRo0x/soc-lab-v2) · [`SOC-Detection-Lab`](https://github.com/KuRo0x/SOC-Detection-Lab) · [LinkedIn](https://www.linkedin.com/in/walid-ait-zaouit/)

---

> **Why v3 (`SOC-Lab-Blue`) exists:** My earlier labs ([`soc-lab-v2`](https://github.com/KuRo0x/soc-lab-v2) and [`SOC-Detection-Lab`](https://github.com/KuRo0x/SOC-Detection-Lab)) validated 14+ MITRE ATT&CK detections on **Elastic Stack (ELK)** over a flat `/24` network. **`SOC-Lab-Blue` (v3)** re-architects the environment across **five firewall-enforced pfSense zones** and deploys **Splunk Enterprise 10.0.2** with **Universal Forwarders**, **Windows/Sysmon Technical Add-ons**, hardened Windows Event Channel SDDLs, and scheduled **SPL + Sigma** detections.

---

## 1. Segmented Zone Architecture & Data Plane

Every zone runs on an isolated host-only virtual switch with host adapters severed. Inter-zone traffic crosses **`Gatekeeper` (pfSense CE 2.9.2)** under explicit stateful firewall policies separating the SIEM management plane (`:8000`) from the forwarder ingestion plane (`TCP :9997`).

```mermaid
flowchart LR
    subgraph Z_ATK["Zone 1: ATTACKER (10.10.10.0/24 - VMnet10)"]
        KALI["Red-Viper (.10) - Kali Validation Host"]
    end

    subgraph Z_FW["Zone Router & Policy Enforcement"]
        PF["Gatekeeper: pfSense CE 2.9.2"]
    end

    subgraph Z_CLI["Zone 3: CLIENTS (10.10.30.0/24 - VMnet13)"]
        W10["WIN10-CLIENT (.10) - Sysmon64 + Splunk UF 10.0.2"]
        RHEL["Redhat-Hydra (.20) - RHEL 10 + auditd"]
    end

    subgraph Z_SRV["Zone 2: SERVERS (10.10.20.0/24 - VMnet12)"]
        DC["CITADEL-DC (.10) - Win Server 2025 AD + DNS + Splunk UF"]
        SPLK["Sentinel-Eye (.20) - Ubuntu 24.04 + Splunk Enterprise 10.0.2"]
    end

    subgraph Z_MAL["Zone 4: MALWARE (10.10.40.0/24 - VMnet14)"]
        FLARE["Reaper-Lab (.10) - FLARE-VM (Air-Gapped Deny-All + Log)"]
    end

    KALI -->|"Controlled Cross-Zone Validation"| PF
    PF -->|"AD Ports -> DC | TCP :9997 -> Splunk (:8000 Blocked)"| Z_CLI
    PF -->|"Strict Allow-List (Web :8000 Mgmt Plane)"| Z_SRV
    FLARE -.->|"Explicit Block-All + Filterlog"| PF

    W10 ==>|"XmlWinEventLog + Sysmon (TCP :9997)"| SPLK
    DC ==>|"AD Security + Sysmon + PS 4104 (TCP :9997)"| SPLK
```

---

## 2. Verified Engineering Milestones & Proof Artifacts

| Milestone | Status | Key Engineering Details & Repo Proof |
| :--- | :---: | :--- |
| **Stage 0 & Phase 1: 5-Zone pfSense Segmentation** | **Verified** | 11 aliases, 16 stateful rules across `SERVERS`, `CLIENTS`, and `MALWARE`; default allow-all removed; blocked cross-zone probes verified & logged → [`docs/PHASE1-COMPLETION-LOG.md`](./docs/PHASE1-COMPLETION-LOG.md) · [`configs/pfsense/config-Gatekeeper-phase1-redacted.xml`](./configs/pfsense/config-Gatekeeper-phase1-redacted.xml) |
| **Phase 2: Windows Server 2025 AD & Endpoint Telemetry** | **Verified** | `CITADEL-DC` (`soc.lab`, DNS forwarder via `Gatekeeper`), `WIN10-CLIENT`, `Sysmon64` ([`configs/sysmon/sysmonconfig.xml`](./configs/sysmon/sysmonconfig.xml) — `sysmon-modular` v4.90), PowerShell Script Block (`4104`) → [`docs/phase2-ad-spec.md`](./docs/phase2-ad-spec.md) |
| **Phase 3: Splunk Enterprise 10.0.2 & UF Pipeline** | **Verified** | `Sentinel-Eye` (`10.10.20.20`, `1.3 GiB` active RAM footprint), Universal Forwarder `10.0.2` (`TCP :9997`), resolved `NT SERVICE\SplunkForwarder` `errorCode=5` via `wevtutil` Sysmon channel SDDL hardening → [`configs/splunk/uf-inputs.conf`](./configs/splunk/uf-inputs.conf) |
| **Phase 4: XML Field Extraction & Scheduled Alerting** | **Verified** | `Splunk_TA_windows` (`10.0.1`) + `Splunk_TA_microsoft_sysmon` (`5.0.0`), **`23,193+` events/24h** across `windows` & `sysmon` indexes, Scheduled Cron Alert #1 (`T1059.001`) validated end-to-end → [`docs/PHASE2-4-SPLUNK-TELEMETRY-LOG.md`](./docs/PHASE2-4-SPLUNK-TELEMETRY-LOG.md) |
| **Phase 5: Core SPL Detection Pack, Dashboard & Cases** | **In Progress** | Expanding scheduled SPL + Sigma detections (`4720/4732`, `4625`, `7045/4698`, `Sysmon 10`, `4768/4769/4662`), `Gatekeeper` syslog ingestion, and 6-panel SOC Dashboard → [`docs/phase5-detection-and-cases-spec.md`](./docs/phase5-detection-and-cases-spec.md) · [`STATUS.md`](./STATUS.md) |

---

## 3. Sample Live Detection (`T1059.001` — Dual-Channel SPL + Sigma)

Validated on `WIN10-CLIENT` by correlating process lineage in **`index=sysmon` (`EventCode=1`)** with automatic payload deobfuscation in **`index=windows` (`EventCode=4104` `ScriptBlockText`)**:

- **Scheduled Splunk Alert (`*/5 * * * *`):** [`detection/splunk/T1059.001-encoded-powershell.spl`](./detection/splunk/T1059.001-encoded-powershell.spl)
  ```spl
  index=sysmon EventCode=1 (Image="*\\powershell.exe" OR Image="*\\pwsh.exe") (CommandLine="*-enc*" OR CommandLine="*-EncodedCommand*" OR CommandLine="*-e *")
  | table _time, host, User, ParentImage, Image, CommandLine
  ```
- **Canonical Sigma Rule:** [`detection/sigma/T1059.001-encoded-powershell.yml`](./detection/sigma/T1059.001-encoded-powershell.yml)

---

## 4. Notable Troubleshooting Highlights (Full Root-Cause Notes in [`docs/PHASE2-4-SPLUNK-TELEMETRY-LOG.md`](./docs/PHASE2-4-SPLUNK-TELEMETRY-LOG.md))

1. **Least-Privilege Sysmon Channel SDDL (`errorCode=5` Access Denied):** `SplunkForwarder` runs under virtual service SID `NT SERVICE\SplunkForwarder` (`S-1-5-80-...`), which Windows blocks from reading `Microsoft-Windows-Sysmon/Operational` by default even after basic group assignment. Resolved cleanly without elevating the forwarder to `SYSTEM` by updating the channel SDDL via `wevtutil sl` to grant explicit `0x1` read rights to `Event Log Readers` and the service SID.
2. **Data-Plane vs. Management-Plane Segmentation:** Enforced pfSense `CLIENTS` ACLs permitting forwarder traffic on `TCP :9997` to `Sentinel-Eye` while dropping `TCP :8000` (Splunk Web), restricting analyst console access exclusively to the `SERVERS` zone.
3. **Resource Engineering on 16 GB Host RAM:** Tuned all five active Core Profile VMs (`Gatekeeper`, `CITADEL-DC`, `Sentinel-Eye`, `WIN10-CLIENT`, `Red-Viper`) to run concurrently inside **`~10.7 GB` host RAM** with zero swap pressure ([`docs/vm-inventory.md`](./docs/vm-inventory.md)).

---

## 5. Repository Structure

- [`STATUS.md`](./STATUS.md) — Single source of truth updated on every commit
- [`docs/`](./docs/) — Network plan, firewall verification matrices, Phase 1 & Phase 2–4 completion logs, AD & Phase 5 specs
- [`configs/`](./configs/) — Redacted pfSense XML backup, Splunk UF `inputs.conf`, `sysmon-modular` v4.90 XML
- [`detection/`](./detection/) — Validated Splunk `.spl` alerts and canonical `.yml` Sigma rules
- [`scripts/`](./scripts/) — PowerShell Active Directory Kerberos pre-auth & SPN audit helpers
- [`incidents/`](./incidents/) — Structured 4-part IR investigation templates & upcoming v3 case write-ups

*All credentials, keys, and hashes are redacted prior to commit. Isolated host-only lab networks only. MIT License.*
