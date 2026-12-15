# Step-by-Step Build Checklist (v3)

Execute one step at a time. Run the verification check after each step and update [`STATUS.md`](../STATUS.md) in the same commit.

## Stage 0 — Pre-Flight VMware Adjustments (COMPLETE 2026-12-15)
- [x] Tune VM RAM while powered off: `Gatekeeper` → `1024 MB`, `Red-Viper` → `2048 MB`, `Sentinel-Eye` → `5120 MB`.
- [x] Rename `Windows 10 x64 (2)` to `Win10-Client` and switch NIC from `NAT` to `VMnet13` (`CLIENTS`).
- [x] Confirm pfSense interface assignments (`em1`=`LAN`/`SERVERS` `10.10.20.1`, `em2`=`ATTACKER` `10.10.10.1`, `em3`=`CLIENTS` `10.10.30.1`, `em4`=`MALWARE` `10.10.40.1`).

## Phase 1 — Zone Firewall Rules (COMPLETE & VERIFIED 2026-12-15 — [`PHASE1-COMPLETION-LOG.md`](./PHASE1-COMPLETION-LOG.md))
- [x] Snapshot `Gatekeeper` (`pre-phase1-rules`).
- [x] Boot `Citadel-DC` (`10.10.20.10/24`, GW `10.10.20.1`) to access pfSense WebGUI at `https://10.10.20.1`.
- [x] Add aliases: `HOST_DC`, `HOST_ELK`, `PORTS_AD_TCP`, `PORTS_AD_UDP`, `PORTS_ELK`, `PORTS_MGMT` (11 total).
- [x] Add `CLIENTS` rules 1–7 (log enabled on block rules 5 & 6).
- [x] Add `SERVERS` (`LAN`) rules (Anti-Lockout + 8 rules; default allow-all deleted).
- [x] Add `MALWARE` rule 1 (explicit block all + log).
- [x] Verified from `Win10-Client`, exported redacted XML to `configs/pfsense/config-Gatekeeper-phase1-redacted.xml`, took snapshot `04-phase1-zones-verified`.

## Phase 2 — Active Directory, Domain Join & Endpoint Auditing ([`phase2-ad-spec.md`](./phase2-ad-spec.md))
- [ ] Promote `Citadel-DC` (`10.10.20.10`) as `soc.lab` (`SOC`) DC + DNS (forwarder `10.10.20.1`) + reverse zones.
- [ ] Provision `OU=Corp` structure, groups, users, and detection service fixtures (`svc_asrep`, `svc_http`).
- [ ] Apply `SOC-Baseline-Telemetry` GPO (4688 command line, PowerShell 4103/4104), `auditpol` baseline, and `DC=soc,DC=lab` replication SACL.
- [ ] Remove temporary `1.1.1.1` DNS on `Win10-Client`, join `WIN10-CLIENT` (`10.10.30.10`) to `soc.lab`, move to `OU=Workstations`.
- [ ] Install Sysmon (`configs/sysmon/sysmonconfig.xml`) on `Citadel-DC` and `Win10-Client`, run verification checks, take `02-*` snapshots.

## Phase 3 — SIEM Core (Elastic 9.x + Fleet + Suricata TCP) & Agent Enrollment
- [ ] Install Ubuntu Server 24.04 LTS on `Sentinel-Eye` (`10.10.20.20/24`, GW `10.10.20.1`, DNS `10.10.20.10`).
- [ ] Install & pin one Elastic 9.x version (`apt-mark hold`), set ES JVM heap `-Xms2g -Xmx2g`, enable TLS.
- [ ] Configure Kibana (`5601`) and Fleet Server (`8220`).
- [ ] Bump `Gatekeeper` RAM to `1536 MB`, enable Suricata on `SERVERS` and `CLIENTS` with EVE JSON file output forwarded over TCP to `10.10.20.20`.
- [ ] Configure `Redhat-Hydra` (RHEL 10, `10.10.30.20`, DNS `10.10.20.10`) via `nmcli` + enable `auditd`.
- [ ] Enroll `Citadel-DC`, `Win10-Client`, and `Redhat-Hydra` into Elastic Fleet and confirm **Healthy** status + live telemetry in Kibana.

## Phase 4 — Re-Validate Core Incidents (Week-4 Stop Rule)
- [ ] `INC-001` LLMNR/NTLM Relay (`T1557.001`) — temporary 2nd NIC on `Red-Viper` in `VMnet13` (insider scenario).
- [ ] `INC-002` AS-REP Roasting (`T1558.004`) — Event `4768`.
- [ ] `INC-003` Kerberoasting (`T1558.003`) — Event `4769` RC4 (`0x17`).
- [ ] `INC-004` Pass-the-Hash (`T1550.002`) — flat v2 vs segmented v3 comparison.
- [ ] `INC-005` DCSync (`T1003.006`) — Event `4662` replication GUIDs.
- [ ] Export Kibana detection rules & dashboards to `detection/kibana/`.

## Phase 5 — Job-Skill Layer ([`roadmap.md`](./roadmap.md))
- [ ] Microsoft Sentinel mini-lab (2–3 KQL detections via Azure Arc + AMA).
- [ ] Splunk Free + BOTS v3 (3 SPL investigations).
- [ ] Detection-as-Code GitHub Actions (`sigma-cli` → Elastic / KQL / SPL).
- [ ] L1 Alert Triage Pack (10 Kibana Cases) + Phishing Header/Attachment Case.
- [ ] 3-minute video walkthrough + README recruiter polish.
