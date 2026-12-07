# DMZ plan (PLANNED, not built)

Status: planned. Build after CLIENTS rules, SERVERS tightening and the ELK stack exist.

## Purpose

A web-hosting zone with intentionally vulnerable services (Ubuntu Server) so Kali can attack them and the SIEM can detect it. Keeps server-type hosts out of CLIENTS and makes DMZ-to-internal pivoting a testable scenario.

## Zone

| Item | Value |
|---|---|
| VMnet | VMnet15 (host-only, DHCP off, host adapter disconnected) |
| Subnet | 10.10.50.0/24 |
| Gateway (pfSense) | 10.10.50.1 |
| pfSense NIC | new 6th NIC (expected em5), interface name DMZ |
| Host | Ubuntu Server web host, 10.10.50.10 (static) |

## pfSense aliases

- NET_DMZ: 10.10.50.0/24
- HOST_ELK: ELK IP in 10.10.20.0/24 (TBD)
- PORTS_ELK: 5044, 8220, 9200 (Logstash, Fleet, Elasticsearch; adjust after the stack version is pinned)

## DMZ interface rules (top to bottom)

| # | Action | Proto | Source | Destination | Port |
|---|---|---|---|---|---|
| 1 | Pass | TCP | NET_DMZ | HOST_ELK | PORTS_ELK |
| 2 | Pass | TCP/UDP | NET_DMZ | DMZ address | 53 |
| 3 | Block | any | NET_DMZ | This Firewall | any |
| 4 | Block | any | NET_DMZ | RFC1918 | any |
| 5 | Pass | any | NET_DMZ | any | any (disable or limit to 80/443 after setup) |

## Rules on other zones

- ATTACKER: pass NET_ATTACKER to NET_DMZ, above the RFC1918 block.
- SERVERS and CLIENTS: no new rules, DMZ stays unreachable from them.
- Reverse shells: nothing may start connections back to ATTACKER. If needed later, add one narrow DMZ to Kali pass on a single port above rule 4 and document it.

## Ubuntu netplan (/etc/netplan/00-dmz.yaml)

```yaml
network:
  version: 2
  ethernets:
    ens33:
      addresses: [10.10.50.10/24]
      routes:
        - to: default
          via: 10.10.50.1
      nameservers:
        addresses: [10.10.50.1]
```

## Services to host

| Service | Practice |
|---|---|
| Apache or Nginx with DVWA or Juice Shop | SQLi, XSS, file upload, web shell |
| SSH | Brute force |
| FTP or SMB | Weak credentials, anonymous access |
| MySQL | Exfiltration |
| Cron or weak sudo | Linux privilege escalation, persistence (auditd) |

## Telemetry

- Apache/Nginx access and error logs
- auth.log, syslog, auditd
- Elastic Agent with Apache/Nginx and System integrations
- Suricata on the pfSense DMZ interface

## Planned incidents

| ID | Name | Status |
|---|---|---|
| INC-008 | Web exploitation (SQLi to web shell) | Planned |
| INC-009 | SSH brute force | Planned |
| INC-010 | Linux privilege escalation | Planned |
| INC-011 | DMZ-to-internal pivot | Planned |

## Validation (record results in firewall-rules.md)

| Test | From | Expected |
|---|---|---|
| Ping 10.10.50.10 | Kali | Allowed |
| Ping 10.10.30.x / 10.10.20.x | Ubuntu DMZ | Blocked |
| pfSense GUI | Ubuntu DMZ | Blocked |
| HOST_ELK on PORTS_ELK | Ubuntu DMZ | Allowed (once ELK exists) |
| Internet | Ubuntu DMZ | Allowed during setup only |

## Safety

Vulnerable apps stay on host-only VMnets. Never bridge the DMZ or give it a route that exposes it outside the lab.
