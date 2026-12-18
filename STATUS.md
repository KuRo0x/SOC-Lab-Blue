# Lab Status (single source of truth)

Last updated: 2026-12-18

Update this file in the same commit as every change.

## Done

- [x] Repo created and scaffolded; one host-only VMnet per zone (`docs/network-plan.md`)
- [x] **Stage 0 & Phase 1 Network Segmentation complete & verified (2026-12-15)** — `Gatekeeper` (pfSense CE 2.9.2), 11 aliases, `CLIENTS` / `SERVERS` / `MALWARE` rules verified, redacted XML committed (`configs/pfsense/config-Gatekeeper-phase1-redacted.xml`), snapshot `04-phase1-zones-verified` (`docs/PHASE1-COMPLETION-LOG.md`)
- [x] **Phase 2 Active Directory & Endpoint Baseline complete (2026-12-17)** — `CITADEL-DC` (`10.10.20.10`, domain `soc.lab`, DNS) and `WIN10-CLIENT` (`10.10.30.10`), `Sysmon64` (`sysmon-modular` v4.90) + PowerShell `4104` logging active
- [x] **Phase 3 SIEM Core & Forwarder Ingestion complete (2026-12-17)** — Pivoted `Sentinel-Eye` (`10.10.20.20`, Ubuntu Server 24.04.5 LTS, `3824 MB` RAM / `1.3 GiB` active) to **Splunk Enterprise 10.0.2** (`:8000` Web restricted to `SERVERS`, `:9997` receiver open from `CLIENTS`); **Splunk Universal Forwarder 10.0.2** deployed on `CITADEL-DC` and `WIN10-CLIENT` (`configs/splunk/uf-inputs.conf`), Sysmon `NT SERVICE\SplunkForwarder` channel SDDL resolved, snapshots `02-phase3-uf-ready` saved
- [x] **Phase 4 XML Field Parsing & First Scheduled Alert verified (2026-12-17)** — `Splunk_TA_windows` (`10.0.1`) + `Splunk_TA_microsoft_sysmon` (`5.0.0`) installed (`03-phase4-ta-ready`), `23,193+` events/24h verified across `windows` and `sysmon` indexes, end-to-end `T1059.001` validation passed, Scheduled Alert #1 (`T1059.001 - Encoded PowerShell Execution`, Cron `*/5 * * * *`) active (`docs/PHASE2-4-SPLUNK-TELEMETRY-LOG.md`)
- [x] **Repo published Public with Splunk 10.0.2 architecture README (2026-12-18)** — Verified zero secrets committed; ready for portfolio review while Phase 5 detections & cases are added

## Next (in order)

P5 Detection Engineering, Network Telemetry & Investigation Cases — **ACTIVE NOW**

- [ ] Pre-simulation check: verify `WIN10-CLIENT` domain-user logon telemetry (`soc.lab`) and restore the 6 `ATTACKER` (`opt1` / `VMnet10` `10.10.10.0/24`) pass/block rules on `Gatekeeper` before bringing `Red-Viper` online
- [ ] Ingest `Gatekeeper` pfSense firewall logs (+ Suricata EVE) into Splunk (`index=network`) for cross-zone correlation
- [ ] Deploy Core SPL + Sigma Detection Pack:
  - [x] `T1059.001` Encoded PowerShell Execution (Sysmon `1` + PS `4104`)
  - [ ] `T1136.001` / `T1098` Account Creation & Privileged Group Modification (`4720`, `4728`, `4732`)
  - [ ] `T1110` Authentication Brute-Force & Success Correlation (`4625` → `4624`)
  - [ ] `T1543.003` / `T1053.005` Persistence via Service Installation or Scheduled Task (`7045` / `4697` / `4698` / Sysmon `1`)
  - [ ] `T1003.001` LSASS Memory Access (`Sysmon EventCode=10`)
  - [ ] `T1558.003` / `T1558.004` / `T1003.006` AD Identity Detections (`4768`, `4769` RC4 `0x17`, `4662` Replication)
- [ ] Build **Splunk SOC Overview & Triage Dashboard** (alert feed, logon anomalies, Sysmon process tree, firewall blocks)
- [ ] Execute & document structured v3 SOC investigation cases (`INC-001` to `INC-006`) + L1 Alert Triage Pack (TP / BTP / FP)

P6 Multi-SIEM & Portfolio Polish (Job-Skill Layer)

- [ ] Microsoft Sentinel mini-lab (port 2–3 detections to **KQL** via Azure Arc + AMA — pairs with **SC-200**)
- [ ] Detection-as-Code GitHub Actions (`sigma-cli` compiling `detection/sigma/*.yml` → Splunk SPL, Sentinel KQL, Elastic)
- [ ] 3-minute video walkthrough + final portfolio README makeover

## Known Notes & Safeguards

- **16 GB host RAM win:** Switching `Sentinel-Eye` to Splunk Enterprise 10.0.2 (`3.8 GB` allocated, `1.3 GiB` used) cut Core Profile RAM down to **~10.7 GB** total across `Gatekeeper` + `CITADEL-DC` + `Sentinel-Eye` + `WIN10-CLIENT` + `Red-Viper`.
- **Zone reminder:** `Red-Viper` (`kal`) sits on **`VMnet10` (`10.10.10.0/24`, `ATTACKER` / `opt1`)**. `10.10.40.0/24` (`VMnet14`, `opt3`) is `MALWARE` (`Reaper-Lab`), which is air-gapped deny-all.
- **Splunk Web access:** Restricted to `SERVERS` (`http://10.10.20.20:8000` from `CITADEL-DC`); blocked from `CLIENTS` by design.
