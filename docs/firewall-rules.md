# pfSense firewall rules

pfSense CE 2.9.2, VM `SOC-FW01-pfSense`. One VMnet per zone, VMware DHCP disabled.

## Interfaces

| Zone | pfSense | VMnet | Address |
|---|---|---|---|
| WAN | em0 | VMnet8 (NAT) | DHCP |
| SERVERS (`LAN`) | em1 (`lan`) | VMnet12 | 10.10.20.1/24 |
| ATTACKER | em2 (`opt1`) | VMnet10 | 10.10.10.1/24 |
| CLIENTS | em3 (`opt2`) | VMnet13 | 10.10.30.1/24 |
| MALWARE | em4 (`opt3`) | VMnet14 | 10.10.40.1/24 |

WAN "Block private networks" is disabled because VMware NAT uses a private range.

## Aliases (Firewall > Aliases)

| Name | Value |
|---|---|
| NET_ATTACKER | 10.10.10.0/24 |
| NET_SERVERS | 10.10.20.0/24 |
| NET_CLIENTS | 10.10.30.0/24 |
| NET_MALWARE | 10.10.40.0/24 |
| RFC1918 | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 |

### Aliases to add for CLIENTS / SERVERS (Phase 1)

| Name | Type | Value | Notes |
|---|---|---|---|
| HOST_DC | Host | 10.10.20.10 | Domain Controller (DNS for the domain) |
| HOST_ELK | Host | 10.10.20.20 | Elasticsearch, Kibana, Fleet Server |
| PORTS_AD_TCP | Port | 53, 88, 135, 389, 445, 464, 636, 3268, 3269, 9389, 49152:65535 | DNS, Kerberos, RPC, LDAP(S), SMB, kpasswd, GC, ADWS, RPC dynamic |
| PORTS_AD_UDP | Port | 53, 88, 123, 389, 464 | DNS, Kerberos, NTP, CLDAP, kpasswd |
| PORTS_ELK | Port | 5601, 8220, 9200, 5044 | Kibana, Fleet Server, Elasticsearch, Logstash (drop 5044 if unused) |
| PORTS_MGMT | Port | 135, 445, 3389, 5985 | DC-to-client admin (RPC, SMB, RDP, WinRM) |

## ATTACKER rules (top to bottom, first match wins)

| # | Action | Proto | Source | Destination | Port | Description |
|---|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | NET_ATTACKER | This Firewall | 53 | DNS to pfSense |
| 2 | Block | Any | NET_ATTACKER | This Firewall | any | Block pfSense GUI |
| 3 | Block | Any | NET_ATTACKER | NET_MALWARE | any | Isolate malware |
| 4 | Pass | Any | NET_ATTACKER | NET_SERVERS | any | Attack servers |
| 5 | Pass | Any | NET_ATTACKER | NET_CLIENTS | any | Attack clients |
| 6 | Pass | Any | NET_ATTACKER | ! RFC1918 (inverted) | any | Internet only |

Rule 1 must stay above rule 2, otherwise DNS is blocked.

## CLIENTS rules (Phase 1, to build)

Clients use the DC for DNS (not pfSense), so they never need to reach This Firewall.

| # | Action | Proto | Source | Destination | Port | Description |
|---|---|---|---|---|---|---|
| 1 | Pass | TCP | NET_CLIENTS | HOST_DC | PORTS_AD_TCP | AD, DNS, Kerberos, SMB, RPC |
| 2 | Pass | UDP | NET_CLIENTS | HOST_DC | PORTS_AD_UDP | DNS, Kerberos, NTP, CLDAP |
| 3 | Pass | TCP | NET_CLIENTS | HOST_ELK | PORTS_ELK | Elastic Agent enrolment/output + Kibana from Win10 (analyst browser) |
| 4 | Pass | ICMP | NET_CLIENTS | NET_SERVERS | any | Troubleshooting ping |
| 5 | Block | Any | NET_CLIENTS | This Firewall | any | Block pfSense GUI and services (log) |
| 6 | Block | Any | NET_CLIENTS | RFC1918 | any | Block Attacker, Malware, rest of Servers (log) |
| 7 | Pass | Any | NET_CLIENTS | any | any | Internet only (RFC1918 already blocked above) |

Notes:

- Rule 6 also blocks client-to-Kali callbacks (reverse shells, C2). This matches the intent "nothing starts connections back to Attacker". For INC-006 / INC-007, add one narrow, documented pass (single Win10 host to Kali on one port) above rule 6, and disable it after the exercise.
- Kali attacking clients still works: ATTACKER rule 5 opens the session and pfSense is stateful, so replies are allowed.
- Enable logging on rules 5 and 6 so blocked traffic reaches the SIEM via pfSense syslog.

## SERVERS rules (Phase 1, replaces default allow-all)

DC and ELK share VMnet12, so DC-to-ELK traffic never crosses pfSense and needs no rule.

> Before applying: take a pfSense snapshot and keep the VM console open. If SERVERS is the interface pfSense calls LAN, the anti-lockout rule already protects the GUI; otherwise rule 1 must stay at the top.

| # | Action | Proto | Source | Destination | Port | Description |
|---|---|---|---|---|---|---|
| 1 | Pass | TCP | HOST_DC | This Firewall | 443 | pfSense GUI from the DC browser (management) |
| 2 | Pass | TCP/UDP | NET_SERVERS | This Firewall | 53 | DNS forwarder for DC and ELK |
| 3 | Pass | UDP | NET_SERVERS | This Firewall | 123 | NTP (time sync matters for Kerberos and log timestamps) |
| 4 | Pass | UDP | NET_SERVERS | This Firewall | 514 | Optional: only if a server ships syslog to pfSense |
| 5 | Pass | TCP | HOST_DC | NET_CLIENTS | PORTS_MGMT | DC administration of clients |
| 6 | Pass | ICMP | NET_SERVERS | NET_CLIENTS | any | Troubleshooting ping |
| 7 | Block | Any | NET_SERVERS | This Firewall | any | Everything else to pfSense (log) |
| 8 | Block | Any | NET_SERVERS | RFC1918 | any | Attacker, Malware, anything internal not allowed above (log) |
| 9 | Pass | Any | NET_SERVERS | any | any | Internet: Windows Update, apt, Elastic downloads |

Delete rule 4 if unused. Once everything is installed, rule 9 can be narrowed to 80/443.

## MALWARE rules (Phase 1)

| # | Action | Proto | Source | Destination | Port | Description |
|---|---|---|---|---|---|---|
| 1 | Block | Any | NET_MALWARE | any | any | Explicit deny with logging, so detonation callbacks show up in the SIEM |

No pass rules. Load tools onto FLARE-VM by snapshot or ISO, never by giving it internet.

## WAN

Defaults. No inbound rules.

## Verification (Kali, 10.10.10.10)

| Test | Result |
|---|---|
| ping 8.8.8.8 | Pass |
| ping google.com | Pass |
| ping 10.10.40.1 (MALWARE) | Blocked, as intended |
| curl https://10.10.10.1 (pfSense GUI) | Blocked, as intended |

Not yet tested: rules 4 and 5 (no VMs on SERVERS or CLIENTS yet).

## Verification plan for Phase 1 (Verified 2026-12-15 — see [PHASE1-COMPLETION-LOG.md](./PHASE1-COMPLETION-LOG.md))

| Test | From | Expected | Result |
|---|---|---|---|
| `Test-Connection 10.10.20.10` (`Citadel-DC`) | Win10 (10.10.30.10) | Allowed | **PASS** (1–2 ms) |
| `Test-Connection 1.1.1.1` (Internet) | Win10 (10.10.30.10) | Allowed | **PASS** (23 ms) |
| pfSense GUI `https://10.10.20.1:443` | Win10 (10.10.30.10) | Blocked & Logged | **PASS** (`TcpTestSucceeded: False`, logged) |
| `Test-Connection 10.10.10.1` (`ATTACKER` GW) | Win10 (10.10.30.10) | Blocked & Logged | **PASS** (Timed out, logged) |
| Background NetBIOS `10.10.30.255:137/138` | Win10 (10.10.30.10) | Blocked & Logged | **PASS** (Logged under `RFC1918` block) |
| pfSense GUI `https://10.10.20.1` | `Citadel-DC` (10.10.20.10) | Allowed | **PASS** (Rules configured from DC) |
| `nslookup soc.lab` / domain join | Win10 (10.10.30.10) | Allowed (DC) | Pending Phase 2 AD DS |
| Elastic Agent enrolment (8220) & Kibana (5601) | Win10, RHEL 10 | Allowed | Pending Phase 3 ELK |

## Lessons learned

- The first version of rule 6 lacked Invert match, so internet traffic was dropped. The rule list shows `! RFC1918` when the invert is set.
- Rule order matters: the DNS pass must precede the block to This Firewall.

## Snapshots

- pfSense: `01-base-install-working`, `02-attacker-rules`, `03-attacker-rules-fixed` (take after this commit if not yet done)
