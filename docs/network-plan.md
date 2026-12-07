# Network plan

Design: one host-only VMware VMnet per zone, all routed and filtered by pfSense. No VLAN tags.

## Why VMnets and not VLANs

- VMware Workstation has no reliable, supported way to pass 802.1Q tagged frames between VMs, so a trunk design would need fragile workarounds.
- Separate virtual switches give the same isolation: zones only meet at pfSense.
- pfSense sees one interface per zone, so firewall rules and Suricata visibility are the same as with VLANs.

## Zones

| Zone | VMnet | Subnet | Gateway (pfSense) | pfSense NIC | Hosts |
|---|---|---|---|---|---|
| Attacker | VMnet10 | 10.10.10.0/24 | 10.10.10.1 | em4 | Kali (10.10.10.10) |
| Servers | VMnet12 | 10.10.20.0/24 | 10.10.20.1 | em1 | DC, ELK |
| Clients | VMnet13 | 10.10.30.0/24 | 10.10.30.1 | em2 | Win10, Ubuntu |
| Malware | VMnet14 | 10.10.40.0/24 | 10.10.40.1 | em3 | FLARE-VM (isolated) |
| DMZ (planned) | VMnet15 | 10.10.50.0/24 | 10.10.50.1 | em5 (new NIC) | Ubuntu web host (10.10.50.10) |
| WAN | VMnet8 (NAT) | DHCP | n/a | em0 | pfSense only |

The DMZ zone is planned, not built. See [dmz-plan.md](./dmz-plan.md).

VMware DHCP is disabled on the zone VMnets and the host adapters are disconnected, so the host has no path into the zones. Addresses are static.

## Firewall intent

- Attacker may start connections to Servers, Clients, DMZ (planned) and the internet. Nothing may start connections back to Attacker.
- Attacker cannot reach the pfSense GUI or the Malware zone.
- Clients reach the DC and ELK only on required ports (Fleet, Logstash, AD).
- DMZ (planned) reaches ELK only on logging ports and cannot reach other internal zones.
- Malware zone has no rules, so it is blocked in both directions.
- Rules that block private ranges sit above any pass rule to the internet.

Current rules and test results: [firewall-rules.md](./firewall-rules.md).

## Validation

Test from every zone and record allowed and blocked results in firewall-rules.md.
