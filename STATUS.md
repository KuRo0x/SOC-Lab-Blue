# Lab Status (single source of truth)

Last updated: 2026-12-14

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

## Next (in order, see docs/roadmap.md)

P1 Network (week 1)

- [ ] Snapshot pfSense, then add aliases HOST_DC, HOST_ELK, PORTS_AD_TCP, PORTS_AD_UDP, PORTS_ELK, PORTS_MGMT
- [ ] Build CLIENTS rules 1-7
- [ ] Replace SERVERS allow-all with rules 1-9
- [ ] Add MALWARE explicit block-and-log rule
- [ ] Run the Phase 1 verification table and record results

P2 SIEM core (weeks 1-2)

- [ ] Pick and pin one Elastic 9.x version
- [ ] Elasticsearch, Kibana, Fleet Server with TLS on 10.10.20.20 (heap 2 GB)
- [ ] Suricata with EVE file output, forwarded over TCP

P3 Endpoints (week 2)

- [ ] DC promoted at 10.10.20.10; Win10 (10.10.30.10) and Ubuntu (10.10.30.20) joined/configured
- [ ] Elastic Agent + Sysmon enrolled and healthy on DC, Win10, Ubuntu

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
- SERVERS still allows all traffic; MALWARE and CLIENTS have no rules (all blocked).
- ATTACKER cannot reach the pfSense GUI by design; manage pfSense from SERVERS or the VM console.
