# Step-by-Step Build Checklist (v3)

Execute one step at a time. Run the verification check after each step and update [`STATUS.md`](../STATUS.md) in the same commit.

## Stage 0 — Pre-Flight VMware Adjustments
- [ ] Tune VM RAM while powered off: `Gatekeeper` → `1024 MB`, `Red-Viper` → `2048 MB`, `Sentinel-Eye` → `5120 MB`.
- [ ] Switch `Windows 10 x64 (2)` (`Win10-Client`) NIC from `NAT` to `VMnet13` (`CLIENTS`).
- [ ] Confirm pfSense interface assignments (`SERVERS`=`10.10.20.1`, `CLIENTS`=`10.10.30.1`, `MALWARE`=`10.10.40.1`, `ATTACKER`=`10.10.10.1`).

## Phase 1 — Zone Firewall Rules ([`firewall-rules.md`](./firewall-rules.md))
- [ ] Snapshot `Gatekeeper` (`pre-phase1-rules`).
- [ ] Boot `Citadel-DC` (`10.10.20.10/24`, GW `10.10.20.1`) to access pfSense WebGUI at `https://10.10.20.1`.
- [ ] Add aliases: `HOST_DC`, `HOST_ELK`, `PORTS_AD_TCP`, `PORTS_AD_UDP`, `PORTS_ELK`, `PORTS_MGMT`.
- [ ] Add `CLIENTS` rules 1–7 (log enabled on block rules 5 & 6).
- [ ] Add `SERVERS` rules 1–9 (keep pfSense console open; remove/disable default allow-all after rule 1 is verified).
- [ ] Add `MALWARE` rule 1 (explicit block all + log).
- [ ] Run Phase 1 verification table in `firewall-rules.md`, export redacted pfSense config to `configs/pfsense-backup.xml`, snapshot `Gatekeeper`, update `STATUS.md`.

## Phase 2 — SIEM Core (Elastic 9.x + Fleet + Suricata TCP)
- [ ] Install Ubuntu Server 24.04 LTS on `Sentinel-Eye` (`10.10.20.20/24`, GW `10.10.20.1`).
- [ ] Install & pin one Elastic 9.x version (`apt-mark hold`), set ES JVM heap `-Xms2g -Xmx2g`, enable TLS.
- [ ] Configure Kibana (`5601`) and Fleet Server (`8220`).
- [ ] Bump `Gatekeeper` RAM to `1536 MB`, enable Suricata on `SERVERS` and `CLIENTS` with EVE JSON file output forwarded over TCP to `10.10.20.20`.
- [ ] Verify Suricata alerts & pfSense firewall logs in Kibana Discover; update `STATUS.md`.

## Phase 3 — Active Directory & Endpoint Telemetry
- [ ] Promote `Citadel-DC` (Windows Server 2025, `10.10.20.10`) as `soc.lab` DC + DNS (forwarder `10.10.20.1`); enable Kerberos, Directory Service Access, Process Creation, and PowerShell Script Block auditing.
- [ ] Join `Win10-Client` (`10.10.30.10`, DNS `10.10.20.10`) to `soc.lab`.
- [ ] Install Sysmon on `Citadel-DC` and `Win10-Client` using [`configs/sysmon/sysmonconfig.xml`](../configs/sysmon/sysmonconfig.xml).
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
