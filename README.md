# SOC-Lab-Blue

Blue-team SOC detection lab (v3). A segmented Active Directory environment with pfSense zone routing, Suricata IDS, an Elastic SIEM, and Sigma detections mapped to MITRE ATT&CK.

> Status: **rebuild in progress**. See [STATUS.md](./STATUS.md). This is the successor to my v2 lab (soc-lab-v2), which was decommissioned after a PC reset.

## What is new in v3

| Area | v2 | v3 |
|---|---|---|
| Network | Flat 172.16.0.0/24 | Segmented zones (one VMnet each) with pfSense firewall rules between them |
| Agents | Winlogbeat / Filebeat | Fleet-managed Elastic Agent |
| Suricata to SIEM | pfSense syslog (UDP, truncation) | EVE JSON file output, forwarded over TCP |
| Alerting | Not done | Kibana alert connector plus exported rules and dashboards |
| Repo hygiene | Status drifted | STATUS.md updated in the same commit as each change |

## Network zones

One host-only VMware VMnet per zone, no VLAN tags. See [docs/network-plan.md](./docs/network-plan.md) and [docs/firewall-rules.md](./docs/firewall-rules.md).

| Zone | VMnet | Subnet | Hosts |
|---|---|---|---|
| Attacker | VMnet10 | 10.10.10.0/24 | `Red-Viper` — Kali (.10) |
| Servers | VMnet12 | 10.10.20.0/24 | `Citadel-DC` — Win Server 2025 (.10), `Sentinel-Eye` — Ubuntu ELK (.20) |
| Clients | VMnet13 | 10.10.30.0/24 | `Win10-Client` — Win10 (.10), `Redhat-Hydra` — RHEL 10 (.20) |
| Malware | VMnet14 | 10.10.40.0/24 | `Reaper-Lab` — FLARE-VM (.10, isolated) |

## Tech stack

| Tool | Purpose | Version |
|---|---|---|
| VMware Workstation | Hypervisor, host-only VMnets | TBD |
| pfSense CE | Firewall, zone routing | 2.9.2 |
| Suricata | Network IDS | TBD |
| Elasticsearch / Kibana / Fleet | SIEM | TBD (pin one version) |
| Elastic Agent + Sysmon | Endpoint telemetry | TBD |
| Sigma | Detection rules | n/a |
| Active Directory | Target domain | TBD |

## Incident index

| ID | Name | Technique | Status |
|---|---|---|---|
| INC-001 | LLMNR Poisoning + NTLM Relay (insider scenario, see network-plan) | T1557.001 | Planned |
| INC-002 | AS-REP Roasting | T1558.004 | Planned |
| INC-003 | Kerberoasting | T1558.003 | Planned |
| INC-004 | Pass-the-Hash (flat vs segmented comparison) | T1550.002 | Planned |
| INC-005 | DCSync | T1003.006 | Planned |
| INC-006 | Malware Detonation + C2 Beacon | T1071.001 | Planned |
| INC-007 | Phishing, Macro, PowerShell | T1566.001 | Planned |

## Repo layout

Build order, VM inventory, RAM profiles, step-by-step build checklist, and the job-skill layer (Sentinel, Splunk, detection-as-code, triage pack): [docs/roadmap.md](./docs/roadmap.md), [docs/vm-inventory.md](./docs/vm-inventory.md), [docs/step-by-step-build.md](./docs/step-by-step-build.md).

`docs/` architecture and build guide, `infrastructure/` per-VM notes, `configs/` sanitized configs, `detection/` Sigma and Kibana exports, `incidents/` write-ups and evidence, `playbooks/` IR playbooks, `scripts/` helpers.

## Rules for this repo

- No secrets, hashes, or keys committed. Redact before every commit.
- Lab-only attack activity, on isolated virtual networks.
- Every detection is validated against a real execution before it is marked complete.

Built by KuRo. MIT License.
