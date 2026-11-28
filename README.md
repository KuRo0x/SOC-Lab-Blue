# SOC-Lab-Blue

Blue-team SOC detection lab (v3). A segmented Active Directory environment with pfSense VLANs, Suricata IDS, an Elastic SIEM, and Sigma detections mapped to MITRE ATT&CK.

> Status: **rebuild in progress**. See [STATUS.md](./STATUS.md). This is the successor to my v2 lab (soc-lab-v2), which was decommissioned after a PC reset.

## What is new in v3

| Area | v2 | v3 |
|---|---|---|
| Network | Flat 172.16.0.0/24 | VLAN-segmented zones with firewall rules between them |
| Agents | Winlogbeat / Filebeat | Fleet-managed Elastic Agent |
| Suricata to SIEM | pfSense syslog (UDP, truncation) | EVE JSON file output, forwarded over TCP |
| Alerting | Not done | Kibana alert connector plus exported rules and dashboards |
| Repo hygiene | Status drifted | STATUS.md updated in the same commit as each change |

## Network zones

See [docs/vlan-plan.md](./docs/vlan-plan.md).

| VLAN | Zone | Subnet | Hosts |
|---|---|---|---|
| 10 | Attacker | 10.10.10.0/24 | Kali |
| 20 | Servers | 10.10.20.0/24 | Domain Controller, ELK |
| 30 | Clients | 10.10.30.0/24 | Win10, Ubuntu |
| 40 | Malware | 10.10.40.0/24 | FLARE-VM (isolated) |

## Tech stack

| Tool | Purpose | Version |
|---|---|---|
| pfSense CE | Firewall, VLANs | TBD |
| Suricata | Network IDS | TBD |
| Elasticsearch / Kibana / Fleet | SIEM | TBD (pin one version) |
| Elastic Agent + Sysmon | Endpoint telemetry | TBD |
| Sigma | Detection rules | n/a |
| Active Directory | Target domain | TBD |

## Incident index

| ID | Name | Technique | Status |
|---|---|---|---|
| INC-001 | LLMNR Poisoning + NTLM Relay | T1557.001 | Planned |
| INC-002 | AS-REP Roasting | T1558.004 | Planned |
| INC-003 | Kerberoasting | T1558.003 | Planned |
| INC-004 | Pass-the-Hash (flat vs VLAN comparison) | T1550.002 | Planned |
| INC-005 | DCSync | T1003.006 | Planned |
| INC-006 | Malware Detonation + C2 Beacon | T1071.001 | Planned |
| INC-007 | Phishing, Macro, PowerShell | T1566.001 | Planned |

## Repo layout

`docs/` architecture and build guide, `infrastructure/` per-VM notes, `configs/` sanitized configs, `detection/` Sigma and Kibana exports, `incidents/` write-ups and evidence, `playbooks/` IR playbooks, `scripts/` helpers.

## Rules for this repo

- No secrets, hashes, or keys committed. Redact before every commit.
- Lab-only attack activity, on isolated virtual networks.
- Every detection is validated against a real execution before it is marked complete.

Built by KuRo. MIT License.
