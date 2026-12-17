# SOC-Lab-Blue — Stages 0–3 & Phase 4 Splunk Telemetry Handoff Log

**Date:** 2026-12-17  
**Environment:** VMware Workstation (Segmented Blue-Team / SOC Lab)  
**Milestone:** Stages 0–3 Complete; Phase 4 Splunk Enterprise 10.0.2 Field Parsing & Alerting Pipeline Verified; Baseline Snapshots Saved  
**Status:** Operational and ready for expanded SPL detection pack, network log ingestion, and structured SOC investigation cases.

---

## 1. Lab Architecture & Live Asset Inventory

| Hostname | VMware Display / Folder | OS / Role | IP Address / Zone | Key Services & Snapshots |
| :--- | :--- | :--- | :--- | :--- |
| **`Gatekeeper`** | `Gatekeeper` | pfSense CE 2.9.2 Firewall / Router | `10.10.20.1` (`SERVERS`)<br>`10.10.30.1` (`CLIENTS`)<br>`10.10.10.1` (`ATTACKER`)<br>`10.10.40.1` (`MALWARE`) | Inter-zone routing & stateful segmentation<br>**Snapshot:** `04-phase1-zones-verified` |
| **`CITADEL-DC`** | `Citadel-DC` (`Windows Server 2025`) | Windows Server 2025 (AD DS / DNS)<br>Domain: `soc.lab` | `10.10.20.10/24` (`SERVERS`, `VMnet12`) | Active Directory, DNS, Sysmon, Splunk UF `10.0.2`, Splunk Web management browser<br>**Snapshot:** `02-phase3-uf-ready` |
| **`Sentinel-Eye`** | `Sentinel-Eye` (`Ubuntu 64-bit (2)`) | Ubuntu Server 24.04.5 LTS<br>SIEM Server (`socadmin@10.10.20.20`) | `10.10.20.20/24` (`SERVERS`, `VMnet12`) | **Splunk Enterprise `10.0.2`** (`Splunkd` systemd), Web `:8000`, Receiver `:9997`<br>**Snapshot:** `03-phase4-ta-ready` |
| **`WIN10-CLIENT`** | `Win10-Client` (`Windows 10 x64 (2)`) | Windows 10 Endpoint | `10.10.30.10/24` (`CLIENTS`, `VMnet13`) | `Sysmon64`, Splunk UF `10.0.2` (`NT SERVICE\SplunkForwarder`)<br>**Snapshot:** `02-phase3-uf-ready` |
| **`Redhat-Hydra`** | `Redhat-Hydra` | RHEL 10 Linux Endpoint | `10.10.30.20/24` (`CLIENTS`, `VMnet13`) | Standby Linux client (Profile B) |
| **`Red-Viper`** | `Red-Viper` (`kal`) | Kali Linux Validation Host | `10.10.10.10/24` (`ATTACKER`, `VMnet10`) | Reserved for upcoming cross-zone detection validation *(note: `10.10.10.0/24` is `ATTACKER`; `10.10.40.0/24` is `MALWARE` / `Reaper-Lab`)* |
| **`Reaper-Lab`** | `Reaper-Lab` (`Windows 10 x64`) | Windows 10 (FLARE-VM) | `10.10.40.10/24` (`MALWARE`, `VMnet14`) | Isolated analysis sandbox (explicit block-all + log) |

---

## 2. Network & Firewall Updates (`Gatekeeper`)

- **Segmentation Preserved:** `SERVERS` (`10.10.20.0/24`) and `CLIENTS` (`10.10.30.0/24`) remain isolated behind `Gatekeeper`.
- **Splunk Forwarder Ingestion Rule (`CLIENTS` interface):** Added explicit `Pass` rule permitting TCP **`9997`** from `10.10.30.10` (`WIN10-CLIENT` / `NET_CLIENTS`) to `10.10.20.20` (`HOST_ELK` / `Sentinel-Eye`) for Splunk Universal Forwarder ingestion.
- **Management Plane Restriction:** TCP **`8000`** (Splunk Web UI) is intentionally blocked from `CLIENTS`; Splunk Web is accessed exclusively from `CITADEL-DC` (`10.10.20.10`) inside `SERVERS`.

---

## 3. SIEM & Endpoint Telemetry Configuration

### Splunk Enterprise (`Sentinel-Eye` — `10.10.20.20`)
- **Version & Service:** Splunk Enterprise `10.0.2`, enabled via `systemd` (`Splunkd` = `active`).
- **Resource Footprint (Verified):**
  - **VM RAM Allocated:** `3824 MB` (~3.5 GiB usable: **`1.3 GiB` used**, `2.2 GiB` free, `12 KiB` swap — freeing ~1.5 GB host RAM vs. Java-heavy SIEM stacks).
  - **Storage:** `28 GB` root LV (`12 GB` used / `15 GB` free, `46%`).
- **Active Indexes:** `windows`, `sysmon` *(planned next: `network` for pfSense filterlog / Suricata EVE)*.
- **Installed Technical Add-ons (`/opt/splunk/etc/apps/`):**
  - `Splunk_TA_windows` (`v10.0.1`)
  - `Splunk_TA_microsoft_sysmon` (`v5.0.0`)
- **Field Extraction Verified:** XML fields (`EventCode`, `EventID`, `TargetUserName`, `Logon_Type`, `IpAddress`, `Image`, `ParentImage`, `CommandLine`, `ScriptBlockText`) automatically extracted across `XmlWinEventLog` sourcetypes.

### Universal Forwarders (`CITADEL-DC` & `WIN10-CLIENT`)
- **Version:** Splunk Universal Forwarder `10.0.2` → `10.10.20.20:9997`.
- **Configuration:** [`configs/splunk/uf-inputs.conf`](../configs/splunk/uf-inputs.conf) (`Security`, `System`, `Application`, `Microsoft-Windows-PowerShell/Operational` → `index=windows`; `Microsoft-Windows-Sysmon/Operational` → `index=sysmon`, all with `renderXml = true`).
- **Live Telemetry Baseline (`23,193` events / 24h, sub-second latency):**
  - `CITADEL-DC` | `sysmon`: `7,106` events
  - `CITADEL-DC` | `windows`: `6,745` events
  - `WIN10-CLIENT` | `sysmon`: `6,127` events
  - `WIN10-CLIENT` | `windows`: `3,215` events

---

## 4. End-to-End Detection Validation #1 (`T1059.001`)

- **Benign Validation Trigger (`WIN10-CLIENT`):** Executed a benign Base64-encoded PowerShell test string (`whoami; Write-Output "SOC-Lab-Blue-T1059-Test"`) using `-NoProfile -EncodedCommand`.
- **Dual-Channel Telemetry Confirmed:**
  1. `index=sysmon EventCode=1` captured process lineage (`ParentImage`, `Image`, `User`, encoded `CommandLine`).
  2. `index=windows EventCode=4104` captured the decoded script payload inside `ScriptBlockText`.
- **Scheduled Alert Deployed in Splunk:**
  - **Name:** `T1059.001 - Encoded PowerShell Execution` ([`detection/splunk/T1059.001-encoded-powershell.spl`](../detection/splunk/T1059.001-encoded-powershell.spl))
  - **Cron Schedule:** `*/5 * * * *` | Lookback: `-15m@m` to `now` | Severity: **High** | Action: `Add to Triggered Alerts`.

---

## 5. Engineering Troubleshooting & Root-Cause Log

1. **Splunk Web (`:8000`) Unreachable from `WIN10-CLIENT` (`ERR_CONNECTION_TIMED_OUT`):**
   - *Cause:* `Gatekeeper` `CLIENTS` rules allow TCP `9997` (UF data plane) and block `:8000` (management plane).
   - *Resolution:* Preserved zero-trust separation; standardized analyst Splunk Web access from `CITADEL-DC` (`10.10.20.10` in `SERVERS`).
2. **`WIN10-CLIENT` Sysmon Channel `errorCode=5` (Access Denied) in `splunkd.log`:**
   - *Cause:* `SplunkForwarder` runs as virtual service account `NT SERVICE\SplunkForwarder` (`S-1-5-80-972488765-139171986-783781252-3188962990-3730692313`), which lacked read rights on `Microsoft-Windows-Sysmon/Operational`'s restrictive default SDDL.
   - *Resolution:* Added `NT SERVICE\SplunkForwarder` to `Event Log Readers` and updated the Sysmon channel SDDL via `wevtutil sl`:
     ```powershell
     net localgroup "Event Log Readers" "NT SERVICE\SplunkForwarder" /add
     wevtutil sl "Microsoft-Windows-Sysmon/Operational" /ca:"O:BAG:SYD:(A;;0xf0005;;;SY)(A;;0x5;;;BA)(A;;0x1;;;S-1-5-32-573)(A;;0x1;;;S-1-5-80-972488765-139171986-783781252-3188962990-3730692313)"
     Restart-Service SplunkForwarder
     ```
3. **Unparsed `XmlWinEventLog` Events (`EventID=1` Returning 0 Results):**
   - *Cause:* `renderXml = true` emits raw Windows Event XML requiring Technical Add-on transforms/extractions on the search head/indexer.
   - *Resolution:* Installed `Splunk_TA_windows` (`10.0.1`) and `Splunk_TA_microsoft_sysmon` (`5.0.0`) under `/opt/splunk/etc/apps/`, set `splunk:splunk` ownership, and restarted `Splunkd`.
4. **5-Minute Alert Cadence in Splunk Web:**
   - *Resolution:* Used custom Cron schedule `*/5 * * * *` with a 15-minute lookback window.

---

## 6. Standard Operating Order

- **Boot Sequence:** `Gatekeeper` → `CITADEL-DC` → `Sentinel-Eye` → `WIN10-CLIENT` *(+ `Red-Viper` when running cross-zone tests)*
- **Clean Shutdown Sequence:** `WIN10-CLIENT` → `Sentinel-Eye` (`sudo systemctl stop Splunkd && sudo shutdown -h now`) → `CITADEL-DC` → `Gatekeeper`
