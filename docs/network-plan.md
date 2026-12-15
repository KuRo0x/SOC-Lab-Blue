# Network plan

Design: one host-only VMware VMnet per zone, all routed and filtered by pfSense. No VLAN tags.

## Why VMnets and not VLANs

- VMware Workstation has no reliable, supported way to pass 802.1Q tagged frames between VMs, so a trunk design would need fragile workarounds.
- Separate virtual switches give the same isolation: zones only meet at pfSense.
- pfSense sees one interface per zone, so firewall rules and Suricata visibility are the same as with VLANs.

## Zones

| Zone | VMnet | Subnet | Gateway (pfSense) | pfSense NIC | Hosts |
|---|---|---|---|---|---|
| Attacker | VMnet10 | 10.10.10.0/24 | 10.10.10.1 | em2 (`opt1`) | Kali — `Red-Viper` (10.10.10.10) |
| Servers | VMnet12 | 10.10.20.0/24 | 10.10.20.1 | em1 (`lan`) | `Citadel-DC` (.10), `Sentinel-Eye` ELK (.20) |
| Clients | VMnet13 | 10.10.30.0/24 | 10.10.30.1 | em3 (`opt2`) | `Win10-Client` (.10), `Redhat-Hydra` RHEL 10 (.20) |
| Malware | VMnet14 | 10.10.40.0/24 | 10.10.40.1 | em4 (`opt3`) | `Reaper-Lab` FLARE-VM (.10, isolated) |
| DMZ (planned) | VMnet15 | 10.10.50.0/24 | 10.10.50.1 | em5 (new NIC) | Ubuntu web host (10.10.50.10) |
| WAN | VMnet8 (NAT) | DHCP | n/a | em0 | pfSense only |

The DMZ zone is planned, not built. See [dmz-plan.md](./dmz-plan.md).

## Host addressing (static)

| Host | VM display name | Zone | IP | Gateway | DNS |
|---|---|---|---|---|---|
| pfSense | `Gatekeeper` | all | .1 in each zone | n/a | upstream |
| Kali | `Red-Viper` | Attacker | 10.10.10.10 | 10.10.10.1 | 10.10.10.1 |
| Domain Controller (Server 2025) | `Citadel-DC` | Servers | 10.10.20.10 | 10.10.20.1 | 127.0.0.1 (forwarder: 10.10.20.1) |
| ELK + Fleet Server (Ubuntu 24.04) | `Sentinel-Eye` | Servers | 10.10.20.20 | 10.10.20.1 | 10.10.20.10 |
| Windows 10 client | `Win10-Client` | Clients | 10.10.30.10 | 10.10.30.1 | 10.10.20.10 |
| RHEL 10 Linux client | `Redhat-Hydra` | Clients | 10.10.30.20 | 10.10.30.1 | 10.10.20.10 |
| FLARE-VM | `Reaper-Lab` | Malware | 10.10.40.10 | 10.10.40.1 | none |

Client DNS always points at the DC (10.10.20.10). Kali keeps pfSense DNS.

## Layer-2 attacks and segmentation

LLMNR, NBT-NS and mDNS poisoning (INC-001) are link-local broadcast/multicast. pfSense does not route them, so Kali in ATTACKER cannot poison Win10 in CLIENTS.

INC-001 therefore runs as an **insider / compromised-host** scenario:

1. Add a temporary second NIC to Kali on VMnet13 (CLIENTS), static 10.10.30.66, no gateway.
2. Run the exercise, then remove the NIC and record it in the incident write-up.

This is realistic (most poisoning starts from a foothold already on the user LAN) and shows the reader that you understand what segmentation does and does not stop.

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
