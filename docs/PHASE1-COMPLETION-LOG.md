# KuRo-SOC-HQ — Stage 0 & Phase 1 Completion Log

**Status:** COMPLETE & VERIFIED  
**Date:** 2026-12-15  
**Playbook Reference:** `04-STEP-BY-STEP-LAB-PLAYBOOK.md` (Stage 0, Phase 1 Steps 1.1–1.7)

---

## 1. Stage 0 — Host Resource & Topology Baseline

* **Safe VM RAM Ceiling:** ~12.5 GB concurrent cap verified in `.vmx` files:
  * `Gatekeeper` (pfSense 2.9.2-RELEASE): `1024 MB`
  * `Red-Viper`: `2048 MB`
  * `Sentinel-Eye`: `5120 MB`
* **Client VM Prep:** Renamed `Windows 10 x64 (2)` to `Win10-Client` and attached to `VMnet13` (`CLIENTS`).

### Network Segmentation (`Gatekeeper`)

| Interface | pfSense ID | VMnet | Subnet / Gateway | Role / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `WAN` | `em0` | NAT | DHCP | Outbound internet |
| `LAN` (`SERVERS`) | `em1` | `VMnet12` | `10.10.20.1/24` | Core infrastructure (`Citadel-DC`, `Sentinel-Eye`); DHCP disabled |
| `ATTACKER` | `em2` | `VMnet10` | `10.10.10.1/24` | Red team (`Red-Viper`); default-deny active |
| `CLIENTS` | `em3` | `VMnet13` | `10.10.30.1/24` | Victim workstations (`Win10-Client`) |
| `MALWARE` | `em4` | `VMnet14` | `10.10.40.1/24` | Isolated sandbox (`Reaper-Lab`); explicit block-and-log |

### Endpoint IP Configuration Completed

| Host | Interface | IPv4 Address | Gateway | DNS Servers | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Citadel-DC` | `VMnet12` (`LAN`) | `10.10.20.10/24` | `10.10.20.1` | `10.10.20.1` / local | Added Windows Firewall rule `Allow Lab ICMPv4-In` (`-Profile Any`) |
| `Win10-Client` | `Ethernet0` (`VMnet13`) | `10.10.30.10/24` | `10.10.30.1` | `10.10.20.10`, `1.1.1.1` | `1.1.1.1` is temporary until AD DNS is installed in Phase 2 |
| `Sentinel-Eye` *(planned)* | `VMnet12` (`LAN`) | `10.10.20.20/24` | `10.10.20.1` | — | Pre-defined in `HOST_ELK` alias |

---

## 2. Phase 1 — pfSense Aliases (11 Total)

### IP & Network Aliases
* `HOST_DC` (Host): `10.10.20.10`
* `HOST_ELK` (Host): `10.10.20.20`
* `NET_ATTACKER` (Network): `10.10.10.0/24`
* `NET_SERVERS` (Network): `10.10.20.0/24`
* `NET_CLIENTS` (Network): `10.10.30.0/24`
* `NET_MALWARE` (Network): `10.10.40.0/24`
* `RFC1918` (Network): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`

### Port Aliases
* `PORTS_AD_TCP`: `53, 88, 135, 389, 445, 464, 636, 3268, 3269, 9389, 49152:65535`
* `PORTS_AD_UDP`: `53, 88, 123, 389, 464`
* `PORTS_ELK`: `5601, 8220, 9200, 5044`
* `PORTS_MGMT`: `135, 445, 3389, 5985`

---

## 3. Phase 1 — Firewall Rules Applied (Top-Down Order)

### `CLIENTS` (`opt2` — 7 Rules)
1. **Pass** `TCP` | `NET_CLIENTS` → `HOST_DC` : `PORTS_AD_TCP`
2. **Pass** `UDP` | `NET_CLIENTS` → `HOST_DC` : `PORTS_AD_UDP`
3. **Pass** `TCP` | `NET_CLIENTS` → `HOST_ELK` : `PORTS_ELK`
4. **Pass** `ICMP (any)` | `NET_CLIENTS` → `NET_SERVERS`
5. **Block + Log** `Any` | `NET_CLIENTS` → `This Firewall (self)`
6. **Block + Log** `Any` | `NET_CLIENTS` → `RFC1918`
7. **Pass** `Any` | `NET_CLIENTS` → `Any` (Outbound internet)

### `LAN` / `SERVERS` (`lan` — Anti-Lockout + 8 Rules)
* Built-in **Anti-Lockout Rule** retained at top.
* Default IPv4 and IPv6 `allow LAN to any` rules **deleted**.
1. **Pass** `TCP` | `HOST_DC` → `This Firewall (self)` : `443`
2. **Pass** `TCP/UDP` | `NET_SERVERS` → `This Firewall (self)` : `53`
3. **Pass** `UDP` | `NET_SERVERS` → `This Firewall (self)` : `123`
4. **Pass** `TCP` | `HOST_DC` → `NET_CLIENTS` : `PORTS_MGMT`
5. **Pass** `ICMP (any)` | `NET_SERVERS` → `NET_CLIENTS`
6. **Block + Log** `Any` | `NET_SERVERS` → `This Firewall (self)`
7. **Block + Log** `Any` | `NET_SERVERS` → `RFC1918`
8. **Pass** `Any` | `NET_SERVERS` → `Any` (Outbound internet)

### `MALWARE` (`opt3` — 1 Rule)
1. **Block + Log** `Any` | `NET_MALWARE` → `Any`

### `ATTACKER` (`opt1`)
* No pass rules configured (implicit default-deny active).

---

## 4. Phase 1 Verification Results (`Win10-Client` — `10.10.30.10`)

| Test | Target | Expected | Result | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| `Test-Connection` | `10.10.20.10` (`Citadel-DC`) | Pass | **PASS** | 1–2 ms replies (after adding inbound ICMPv4 rule on `Citadel-DC`) |
| `Test-Connection` | `1.1.1.1` (Internet) | Pass | **PASS** | 23 ms replies |
| `Test-NetConnection -Port 443` | `10.10.20.1` (`Gatekeeper`) | Block & Log | **PASS** | `TcpTestSucceeded : False`; logged under `Block & log CLIENTS to Firewall` |
| `Test-Connection` | `10.10.10.1` (`ATTACKER` GW) | Block & Log | **PASS** | Timed out; logged under `Block & log CLIENTS to Firewall` |
| Background NetBIOS | `10.10.30.255:137/138` | Block & Log | **PASS** | Logged under `Block & log CLIENTS to RFC1918` |

---

## 5. Backups & Snapshots Taken

* **pfSense Backup:** `configs/pfsense/config-Gatekeeper-phase1-redacted.xml` (admin `bcrypt-hash` and GUI `<prv>` key redacted).
* **VMware Snapshots:**
  * `Gatekeeper`: pre-phase1 snapshot + `04-phase1-zones-verified`
* **Next Step:** Phase 2 — Active Directory Domain Services & DNS deployment on `Citadel-DC`.
