# Roadmap (v3)

Goal of v3: show hiring managers the SOC job (triage, detection, investigation, communication), not just more attacks. Every item below should answer one interview question.

## RAM profiles (16 GB host)

Host keeps about 3 GB. Never run more than one profile at a time.

| VM | RAM | Core (AD attacks) | Linux / DMZ | Malware |
|---|---|---|---|---|
| `Gatekeeper` (pfSense) | 1 GB (1.5 GB with Suricata on 2+ NICs) | yes | yes | yes |
| `Sentinel-Eye` (ELK, ES heap 2 GB) | 5 GB | yes | yes | yes |
| `Citadel-DC` (Win Server 2025) | 2 GB | yes | no | no |
| `Win10-Client` | 2–2.5 GB | yes | no | yes |
| `Red-Viper` (Kali) | 2 GB | yes | yes | no |
| `Redhat-Hydra` (RHEL 10) / DMZ web | 1.5–2 GB | no | yes | no |
| `Reaper-Lab` (FLARE-VM) | 2.5–3 GB | no | no | yes |
| **Total** | | **12.5 GB** | **9.5 GB** | **11 GB** |

ELK tuning: set `-Xms2g -Xmx2g` in `/etc/elasticsearch/jvm.options.d/heap.options`, single-node discovery, and disable ML (`xpack.ml.enabled: false`).

## Phases

| Phase | Target | Deliverable | Done when |
|---|---|---|---|
| P1 Network | Week 1 | CLIENTS, SERVERS, MALWARE rules ([firewall-rules.md](./firewall-rules.md)) | Verification table fully passes; pfSense backup committed (redacted) |
| P2 SIEM core | Weeks 1-2 | One pinned Elastic 9.x version: Elasticsearch, Kibana, Fleet Server with TLS. Suricata EVE output over TCP | Kibana reachable from Win10; Fleet healthy; Suricata alerts searchable |
| P3 Endpoints | Week 2 | DC, Win10, Ubuntu on Elastic Agent + Sysmon (reuse the v2 sysmon-modular config) | All agents Healthy; Security, Sysmon, PowerShell, auth.log/auditd flowing |
| P4 Re-validate | Weeks 3-4 | Re-run v2 INC-001 to INC-005 on v3, plus the PtH flat-vs-segmented comparison | Each incident has a validated Sigma rule, a Kibana rule export and evidence |
| P5 Job-skill layer | Weeks 4-6 | See below | Each item linked from README |
| P6 Extras | Week 7+ | DMZ, INC-006 C2, INC-007 phishing macro, INC-008 to INC-011 | Only if still job hunting |

**Stop rule:** if P1-P4 are not done by the end of week 4, freeze building. Publish what works and move the time to applications.

## P5: job-skill layer (highest hiring value first)

| # | Item | Proves |
|---|---|---|
| 1 | Microsoft Sentinel mini-lab (Azure trial, Sentinel 31-day free tier, Azure Monitor Agent on Win10 via Arc). Re-do 2-3 incidents in KQL | Sentinel/KQL, the most requested SIEM skill; SC-200 prep |
| 2 | Splunk Free + Boss of the SOC v3 dataset, 3 SPL investigations | Splunk/SPL without another always-on VM |
| 3 | Detection-as-code: Sigma converted to Elastic, KQL and SPL with `sigma-cli`; GitHub Actions validates every rule | Detection engineering workflow |
| 4 | Atomic Red Team tests per rule | Repeatable validation |
| 5 | L1 triage pack: 10 alert tickets (TP / FP / benign) in Kibana Cases | The actual L1 job |
| 6 | Phishing analysis case: headers, SPF/DKIM/DMARC, URL and attachment analysis | Most common MSSP L1 task |
| 7 | 3-minute video walkthrough of one incident | Communication for remote hiring |
| 8 | README makeover: diagram, skills-proven table, incident links | 60-second recruiter scan |
