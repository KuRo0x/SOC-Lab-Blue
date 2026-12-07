# Lab Status (single source of truth)

Last updated: 2026-12-07

Update this file in the same commit as every change.

## Done

- [x] Repo created and scaffolded
- [x] Design decision: one host-only VMnet per zone (no VLAN tags), documented in docs/network-plan.md
- [x] pfSense CE 2.9.2 installed, wizard done, five interfaces up (VM: SOC-FW01-pfSense)
- [x] Kali (SOC-ATK01-Kali) on ATTACKER, 10.10.10.10/24, internet and DNS verified
- [x] Firewall aliases created (NET_SERVERS, NET_CLIENTS, NET_MALWARE, NET_ATTACKER, RFC1918)
- [x] ATTACKER rules built and tested (see docs/firewall-rules.md)
- [x] DMZ design documented (docs/dmz-plan.md), not built

## Next (in order)

- [ ] CLIENTS rules (DNS, block firewall, block MALWARE, allow SERVERS, internet)
- [ ] Tighten SERVERS (currently default allow-all)
- [ ] Pick and pin one Elastic Stack version
- [ ] Suricata with EVE file output, forwarded over TCP
- [ ] Elasticsearch, Kibana, Fleet Server with TLS
- [ ] Domain Controller, Win10, Ubuntu enrolled and healthy
- [ ] Re-run INC-001 to INC-006, then build INC-007
- [ ] Kibana alert connector, dashboards, export all rules

## Planned (later)

- [ ] DMZ zone: VMnet15, 10.10.50.0/24, new pfSense NIC, Ubuntu web host (docs/dmz-plan.md)
- [ ] DMZ firewall rules and ATTACKER-to-DMZ pass rule
- [ ] Web host services and telemetry (Apache/Nginx, SSH, auditd, Elastic Agent)
- [ ] INC-008 to INC-011 (web exploitation, SSH brute force, Linux privesc, DMZ pivot)

## Known risks

- 16 GB host RAM: run only the VMs needed for the current exercise.
- SERVERS still allows all traffic; MALWARE and CLIENTS have no rules (all blocked).
- ATTACKER cannot reach the pfSense GUI by design; manage pfSense from SERVERS or the VM console.
