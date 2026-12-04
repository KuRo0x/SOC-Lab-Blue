# pfSense firewall rules

pfSense CE 2.9.2, VM `SOC-FW01-pfSense`. One VMnet per zone, VMware DHCP disabled.

## Interfaces

| Zone | pfSense | VMnet | Address |
|---|---|---|---|
| WAN | em0 | VMnet8 (NAT) | DHCP, 192.168.181.129/24 |
| SERVERS | em1 | VMnet12 | 10.10.20.1/24 |
| CLIENTS | em2 | VMnet13 | 10.10.30.1/24 |
| MALWARE | em3 | VMnet14 | 10.10.40.1/24 |
| ATTACKER | em4 | VMnet10 | 10.10.10.1/24 |

WAN "Block private networks" is disabled because VMware NAT uses a private range.

## Aliases (Firewall > Aliases)

| Name | Value |
|---|---|
| NET_ATTACKER | 10.10.10.0/24 |
| NET_SERVERS | 10.10.20.0/24 |
| NET_CLIENTS | 10.10.30.0/24 |
| NET_MALWARE | 10.10.40.0/24 |
| RFC1918 | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 |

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

## Other zones

- SERVERS: default allow-all (to be tightened).
- CLIENTS: no rules, all traffic blocked.
- MALWARE: no rules, all traffic blocked.
- WAN: defaults.

## Verification (Kali, 10.10.10.10)

| Test | Result |
|---|---|
| ping 8.8.8.8 | Pass |
| ping google.com | Pass |
| ping 10.10.40.1 (MALWARE) | Blocked, as intended |
| curl https://10.10.10.1 (pfSense GUI) | Blocked, as intended |

Not yet tested: rules 4 and 5 (no VMs on SERVERS or CLIENTS yet).

## Lessons learned

- The first version of rule 6 lacked Invert match, so internet traffic was dropped. The rule list shows `! RFC1918` when the invert is set.
- Rule order matters: the DNS pass must precede the block to This Firewall.

## Snapshots

- pfSense: `01-base-install-working`, `02-attacker-rules`, `03-attacker-rules-fixed` (take after this commit if not yet done)
