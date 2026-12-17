# Phase 5 Specification — Splunk Detection Pack, Network Telemetry, Dashboard & SOC Cases

**Prerequisite:** Stages 0–3 and Phase 4 complete (`docs/PHASE2-4-SPLUNK-TELEMETRY-LOG.md`, snapshots `02-phase3-uf-ready` and `03-phase4-ta-ready` saved).

---

## 1. Pre-Flight Checks Before Cross-Zone Validation

1. **Zone Subnet Check (`Red-Viper`):**
   - `Red-Viper` (`kal`) is attached to **`VMnet10` (`ATTACKER`, `10.10.10.0/24`, IP `10.10.10.10/24`, Gateway `10.10.10.1` on `Gatekeeper` `em2` / `opt1`)**.
   - Do **not** use `10.10.40.0/24` (`VMnet14` / `opt3` is `MALWARE` for `Reaper-Lab`, which is explicit deny-all).
2. **`Gatekeeper` `ATTACKER` (`opt1`) Firewall Rules:**
   - Currently `opt1` has implicit default-deny (no rules). Before running cross-zone validation from `Red-Viper`, add the 6 `ATTACKER` rules from [`docs/firewall-rules.md`](./firewall-rules.md) (allow DNS `53` to `This Firewall`, block `This Firewall`, block `NET_MALWARE`, allow `NET_SERVERS`, allow `NET_CLIENTS`, allow `!RFC1918` internet).
3. **Domain Context Check on `WIN10-CLIENT`:**
   - Ensure `WIN10-CLIENT` (`10.10.30.10`, DNS `10.10.20.10`) is domain-joined to `soc.lab` and test at least one interactive domain user logon (`SOC\j.doe`) so `CITADEL-DC` generates domain Kerberos (`4768`, `4769`) and NTLM/Kerberos logon (`4624`) events.
4. **Network Firewall Telemetry (`Gatekeeper` → `Sentinel-Eye` `index=network`):**
   - Create index `network` in Splunk Web (`Settings > Indexes > New Index > network`, max size `5 GB`).
   - Add UDP/TCP receiver port `5140` in Splunk (`Settings > Data inputs > UDP / TCP > 5140`, sourcetype `pfsense:syslog`, index `network`) and add a `SERVERS` / `LAN` rule or let `Gatekeeper` (`10.10.20.1`) send remote syslog (`Status > System Logs > Settings > Enable Remote Logging` → `10.10.20.20:5140`, check *Firewall events*).

---

## 2. Core SPL Detection Pack (6 Production-Style Scheduled Alerts)

Save each validated SPL query in `detection/splunk/` and its matching canonical Sigma rule in `detection/sigma/`. Schedule via Cron `*/5 * * * *` (Lookback: `-15m@m` to `now`, Action: `Add to Triggered Alerts`).

### Alert #1 — `T1059.001` Encoded PowerShell Execution *(LIVE & VERIFIED)*
```spl
index=sysmon EventCode=1 (Image="*\\powershell.exe" OR Image="*\\pwsh.exe") (CommandLine="*-enc*" OR CommandLine="*-EncodedCommand*" OR CommandLine="*-e *")
| table _time, host, User, ParentImage, Image, CommandLine
```
*Triage Enrichment Query (pair during investigation):*
```spl
index=windows EventCode=4104 host="<affected_host>"
| table _time, host, UserID, ScriptBlockId, ScriptBlockText
```

### Alert #2 — `T1136.001` / `T1098` Account Creation & Privileged Group Modification
```spl
index=windows EventCode IN (4720, 4728, 4732, 4756)
| eval Action=case(EventCode==4720, "User Created", EventCode==4728, "Added to Global Security Group", EventCode==4732, "Added to Local Security Group", EventCode==4756, "Added to Universal Group")
| table _time, host, EventCode, Action, SubjectUserName, TargetUserName, MemberName
```

### Alert #3 — `T1110` Authentication Brute-Force Burst (>= 5 Failures in 5 Minutes)
```spl
index=windows EventCode=4625
| bin _time span=5m
| stats count as FailedAttempts, values(TargetUserName) as TargetedAccounts, values(Logon_Type) as LogonTypes by _time, host, IpAddress
| where FailedAttempts >= 5
```

### Alert #4 — `T1543.003` / `T1053.005` Persistence via New Service or Scheduled Task
```spl
(index=windows EventCode IN (7045, 4697, 4698)) OR (index=sysmon EventCode=1 (Image="*\\schtasks.exe" OR Image="*\\sc.exe") (CommandLine="*/create*" OR CommandLine="*create*"))
| table _time, index, host, EventCode, User, SubjectUserName, ServiceName, TaskName, Image, CommandLine
```

### Alert #5 — `T1003.001` Suspicious Process Reading `lsass.exe` Memory (With FP Tuning)
```spl
index=sysmon EventCode=10 TargetImage="*\\Windows\\System32\\lsass.exe" GrantedAccess IN ("0x1010", "0x1410", "0x1438", "0x143a", "0x1fffff", "0x1f0fff", "0x1f1fff")
NOT SourceImage IN ("C:\\Windows\\System32\\svchost.exe", "C:\\Windows\\System32\\wbem\\wmiprvse.exe", "C:\\Windows\\System32\\lsass.exe", "C:\\ProgramData\\Microsoft\\Windows Defender\\Platform\\*\\MsMpEng.exe", "C:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe")
| table _time, host, SourceImage, TargetImage, GrantedAccess, CallTrace
```

### Alert #6 — `T1558.003` / `T1558.004` / `T1003.006` AD Kerberos RC4 & Directory Replication Anomalies
```spl
index=windows host="CITADEL-DC*" (
    (EventCode=4769 Ticket_Encryption_Type="0x17" NOT Service_Name="*$" NOT Service_Name="krbtgt")
    OR (EventCode=4768 Ticket_Encryption_Type="0x17" Pre_Auth_Type="0")
    OR (EventCode=4662 (Properties="*1131f6aa-9c07-11d1-f79f-00c04fc2dcd2*" OR Properties="*1131f6ad-9c07-11d1-f79f-00c04fc2dcd2*") NOT SubjectUserName="*$")
)
| table _time, host, EventCode, Account_Name, SubjectUserName, Service_Name, Client_Address, Ticket_Encryption_Type
```

---

## 3. Splunk SOC Overview Dashboard (`detection/splunk/dashboards/`)

Build one flagship dashboard in Splunk Web (**`SOC-Lab-Blue — Security Operations Overview`**) and export its Classic SimpleXML (`.xml`) / Dashboard Studio (`.json`) to the repo:

1. **Telemetry Health (24h):** Events per hour split by `host` and `index` (`windows`, `sysmon`, `network`).
2. **Triggered High-Severity Alerts:** Recent fired alerts from `_audit` / `scheduler` or notable alert summary.
3. **Authentication Matrix:** `4624` vs `4625` counts by `Logon_Type`, `TargetUserName`, and `IpAddress`.
4. **Endpoint Process Lineage (`Sysmon EID 1`):** Rare `ParentImage → Image` combinations excluding noisy OS background services.
5. **PowerShell ScriptBlock Monitor (`EID 4104`):** Non-empty `ScriptBlockText` executions requiring analyst review.
6. **Zone Boundary Denies (`Gatekeeper`):** Blocked cross-zone packets (`CLIENTS -> This Firewall`, `CLIENTS -> RFC1918`, `MALWARE -> any`).

---

## 4. Investigation Case Catalogue & L1 Triage Bench (Scope Cap)

To protect job-hunt velocity, cap v3 write-ups at **6 end-to-end incident investigations** (`incidents/INC-001` – `INC-006` using `incidents/_TEMPLATE/`) plus **5–10 concise Alert Triage tickets** (`incidents/triage-bench/` showing True Positive, Benign True Positive, and False Positive tuning decisions).
