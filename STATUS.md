# Lab Status (single source of truth)

Last updated: 2026-12-15

Update this file in the same commit as every change.

## Done

- [x] Repo created and scaffolded
- [x] Design decision: one host-only VMnet per zone (no VLAN tags), documented in docs/network-plan.md
- [x] pfSense CE 2.9.2 installed, wizard done, five interfaces up (VM: SOC-FW01-pfSense)
- [x] Kali (SOC-ATK01-Kali) on ATTACKER, 10.10.10.10/24, internet and DNS verified
- [x] Firewall aliases created (NET_SERVERS, NET_CLIENTS, NET_MALWARE, NET_ATTACKER, RFC1918)
- [x] ATTACKER rules built and tested (see docs/firewall-rules.md)
- [x] DMZ design documented (docs/dmz-plan.md), not built
- [x] Phase 1 rules designed for CLIENTS, SERVERS, MALWARE (docs/firewall-rules.md), not yet applied
- [x] Static host IP plan and INC-001 layer-2 constraint documented (docs/network-plan.md)
- [x] Roadmap, RAM profiles and stop rule documented (docs/roadmap.md)
- [x] Live 7-VM inventory and pre-flight fixes documented (docs/vm-inventory.md)
- [x] Step-by-step build checklist and AI rules added (docs/step-by-step-build.md, AGENTS.md)
- [x] Reusable Sysmon config (sysmon-modular v4.90) and incident template imported (configs/sysmon/, incidents/_TEMPLATE/)
- [x] **Stage 0 Pre-Flight complete** — RAM caps tuned (`Gatekeeper` 1024 MB, `Red-Viper` 2048 MB, `Sentinel-Eye` 5120 MB); `Windows 10 x64 (2)` renamed to `Win10-Client` on `VMnet13` (`10.10.30.10/24`)
- [x] **Phase 1 Network & Firewall complete & verified (2026-12-15)** — 11 aliases, `CLIENTS` (7 rules), `SERVERS` (Anti-Lockout + 8 rules, allow-all deleted), `MALWARE` (explicit block+log), verification passed, redacted XML committed (`configs/pfsense/config-Gatekeeper-phase1-redacted.xml`), snapshot `04-phase1-zones-verified` taken (`docs/PHASE1-COMPLETION-LOG.md`)
- [x] **Phase 2 AD & Telemetry spec finalized** (`docs/phase2-ad-spec.md`) and v2 AD check scripts imported (`scripts/detection/`)

## Next (in order, see docs/step-by-step-build.md & docs/phase2-ad-spec.md)

P2 Active Directory & Endpoint Auditing (`Citadel-DC` + `Win10-Client`) — **IN PROGRESS**

- [ ] Promote `Citadel-DC` (`10.10.20.10`) as `soc.lab` (`SOC`) DC + DNS (forwarder `10.10.20.1`) + reverse zones
- [ ] Create `OU=Corp` structure, groups (`SOC-Analysts`, `IT-Helpdesk`), users (`adm_kuro`, `j.doe`, `m.benali`), and service fixtures (`svc_asrep`, `svc_http`)
- [ ] Configure `SOC-Baseline-Telemetry` GPO (4688 cmdline, PowerShell 4103/4104), `auditpol` subcategories, and `DC=soc,DC=lab` replication SACL
- [ ] Remove temporary `1.1.1.1` DNS from `Win10-Client`, join `WIN10-CLIENT` (`10.10.30.10`) to `soc.lab`, move to `OU=Workstations`
- [ ] Deploy Sysmon (`configs/sysmon/sysmonconfig.xml`) on `Citadel-DC` and `Win10-Client`, verify events, take `02-*` snapshots

P3 SIEM Core & Fleet Enrollment (`Sentinel-Eye` + `Gatekeeper` Suricata + Endpoints)

- [ ] Install Ubuntu Server 24.04 LTS on `Sentinel-Eye` (`10.10.20.20`), pin one Elastic 9.x version (ES heap 2 GB)
- [ ] Stand up Elasticsearch, Kibana, and Fleet Server with TLS
- [ ] Bump `Gatekeeper` RAM to 1536 MB; configure Suricata with EVE JSON forwarded over TCP
- [ ] Enroll `Citadel-DC`, `Win10-Client`, and `Redhat-Hydra` (`10.10.30.20`) into Elastic Fleet and verify Healthy telemetry

P4 Re-validate (weeks 3-4, stop rule at end of week 4)

- [ ] Re-run INC-001 to INC-005 (INC-001 as insider scenario), plus PtH flat vs segmented
- [ ] Kibana alert connector, dashboards, export all rules

P5 Job-skill layer (weeks 4-6)

- [ ] Sentinel mini-lab, Splunk BOTS, detection-as-code CI, triage pack, phishing case, video, README

## Planned (later)

- [ ] DMZ zone: VMnet15, 10.10.50.0/24, new pfSense NIC, Ubuntu web host (docs/dmz-plan.md)
- [ ] DMZ firewall rules and ATTACKER-to-DMZ pass rule
- [ ] Web host services and telemetry (Apache/Nginx, SSH, auditd, Elastic Agent)
- [ ] INC-008 to INC-011 (web exploitation, SSH brute force, Linux privesc, DMZ pivot)

## Known risks

- 16 GB host RAM: run one RAM profile at a time (docs/roadmap.md).
- `ATTACKER` (`opt1` / `em2`) currently has no pass rules in `config-Gatekeeper-phase1-redacted.xml` (implicit default-deny) — safe during AD & SIEM setup; restore the 6 `ATTACKER` rules from `docs/firewall-rules.md` before Phase 4 validation scenarios.
- Manage pfSense from `Citadel-DC` (`10.10.20.10` → `https://10.10.20.1`) or VM console.
