# VLAN plan

| VLAN | Zone | Subnet | Gateway | Hosts |
|---|---|---|---|---|
| 10 | Attacker | 10.10.10.0/24 | 10.10.10.1 | Kali |
| 20 | Servers | 10.10.20.0/24 | 10.10.20.1 | DC, ELK |
| 30 | Clients | 10.10.30.0/24 | 10.10.30.1 | Win10, Ubuntu |
| 40 | Malware | 10.10.40.0/24 | 10.10.40.1 | FLARE-VM |

## Firewall intent

- Attacker can start connections to Clients and Servers. Nothing can start connections back to Attacker.
- Clients can reach the DC and ELK only on required ports (Fleet, Logstash, AD).
- Malware zone is blocked in both directions.
- Block rules for private ranges go above any pass rule to the internet.

## Hypervisor option

Option A: one trunk NIC to pfSense with 802.1Q tags (verify VMware support first).
Option B: one host-only VMnet per zone (simpler, still isolated).

## Validation

Test from every zone. Record allowed and blocked results in this file.
