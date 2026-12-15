# Phase 2 Specification — Active Directory, Domain Join & Endpoint Auditing

**Target Hosts:** `Citadel-DC` (`10.10.20.10`, Windows Server 2025) and `Win10-Client` (`10.10.30.10`, Windows 10 Pro)  
**Prerequisite:** Stage 0 and Phase 1 complete (`docs/PHASE1-COMPLETION-LOG.md`).

---

## 1. Forest, Domain & Host Naming

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| **Forest & Domain FQDN** | `soc.lab` | Continuity with v2 Sigma rules and queries |
| **Domain NetBIOS Name** | `SOC` | `SOC\<account>` |
| **Forest / Domain Functional Level** | `WinThreshold` (Windows Server 2016) or Server 2025 | Server 2016+ recommended for compatibility |
| **DC Hostname / FQDN** | `CITADEL-DC` (`citadel-dc.soc.lab`) | Static IP `10.10.20.10/24`, GW `10.10.20.1` |
| **Workstation Hostname / FQDN** | `WIN10-CLIENT` (`win10-client.soc.lab`) | Static IP `10.10.30.10/24`, GW `10.10.30.1` |

---

## 2. DNS Architecture & Forwarder

- **`Citadel-DC` NIC DNS:** Set Preferred DNS to `127.0.0.1` (AD-integrated DNS).
- **AD DNS Forwarder:** Configure `Citadel-DC` DNS Server to forward external queries to **`10.10.20.1`** (`Gatekeeper` pfSense Unbound Resolver), **not** directly to `1.1.1.1` / `8.8.8.8`.
  - *Rationale:* Matches `SERVERS` firewall rule 2 (`NET_SERVERS → This Firewall : 53`) and keeps external DNS resolution centralized through `Gatekeeper`.
- **Reverse Lookup Zones (AD-integrated):**
  - `20.10.10.in-addr.arpa` (`SERVERS` subnet)
  - `30.10.10.in-addr.arpa` (`CLIENTS` subnet)
- **`Win10-Client` NIC DNS (Before Domain Join):**
  - **Preferred DNS:** `10.10.20.10` (`Citadel-DC`)
  - **Alternate DNS:** *(Leave blank — remove temporary `1.1.1.1` so AD SRV lookups never bypass internal DNS!)*

---

## 3. Organizational Units (OUs), Groups & Lab Directory Accounts

> **Credential hygiene:** Generate unique lab passwords locally and store them outside Git. Never commit plaintext passwords or hashes.

### 3.1 OU Structure
Create a top-level `OU=Corp,DC=soc,DC=lab` with five child OUs:
- `OU=Tier0-Admins,OU=Corp,DC=soc,DC=lab`
- `OU=Users,OU=Corp,DC=soc,DC=lab`
- `OU=ServiceAccounts,OU=Corp,DC=soc,DC=lab`
- `OU=Workstations,OU=Corp,DC=soc,DC=lab` *(move `WIN10-CLIENT` here after domain join)*
- `OU=Groups,OU=Corp,DC=soc,DC=lab`

### 3.2 Security Groups (`OU=Groups,OU=Corp,DC=soc,DC=lab`)
- `SOC-Analysts` (Global Security)
- `IT-Helpdesk` (Global Security — granted local Administrator membership on `OU=Workstations` via GPO)

### 3.3 Lab User & Service Accounts

| SamAccountName | OU | Group Membership | Configuration / Detection Validation Purpose |
| :--- | :--- | :--- | :--- |
| `adm_kuro` | `OU=Tier0-Admins` | `Domain Admins` | Named domain admin account for administrative correlation |
| `j.doe` | `OU=Users` | `Domain Users` | Standard workstation user on `WIN10-CLIENT` |
| `m.benali` | `OU=Users` | `Domain Users`, `IT-Helpdesk` | Workstation support admin account |
| `svc_asrep` | `OU=ServiceAccounts` | `Domain Users` | Detection fixture for Event ID `4768` (`DoesNotRequirePreAuth = $true`) |
| `svc_http` | `OU=ServiceAccounts` | `Domain Users` | Detection fixture for Event ID `4769` (`ServicePrincipalNames = HTTP/citadel-dc.soc.lab`) |

> **Windows Server 2025 Kerberos Encryption Note (for `svc_http` Event `4769` validation):**
> Windows Server 2025 restricts legacy RC4 (`0x17`) ticket encryption by default. If validating RC4 TGS detection rules (`TicketEncryptionType: 0x17`), explicitly configure `msDS-SupportedEncryptionTypes = 4` on `svc_http` during the lab test and document switching to AES-only + gMSA during remediation.

### 3.4 PowerShell Provisioning Snippet (Run on `Citadel-DC` after AD DS Promotion)

```powershell
Import-Module ActiveDirectory
$base = "DC=soc,DC=lab"

New-ADOrganizationalUnit -Name "Corp" -Path $base
foreach ($ou in "Tier0-Admins","Users","ServiceAccounts","Workstations","Groups") {
    New-ADOrganizationalUnit -Name $ou -Path "OU=Corp,$base"
}

New-ADGroup -Name "SOC-Analysts" -GroupScope Global -GroupCategory Security -Path "OU=Groups,OU=Corp,$base"
New-ADGroup -Name "IT-Helpdesk"  -GroupScope Global -GroupCategory Security -Path "OU=Groups,OU=Corp,$base"

$stdPass = Read-Host "Enter lab password for standard/admin test users" -AsSecureString
$svcPass = Read-Host "Enter lab password for service test fixtures" -AsSecureString

New-ADUser -Name "KuRo Admin"   -SamAccountName "adm_kuro" -UserPrincipalName "adm_kuro@soc.lab" -Path "OU=Tier0-Admins,OU=Corp,$base"    -AccountPassword $stdPass -Enabled $true -PasswordNeverExpires $true
Add-ADGroupMember -Identity "Domain Admins" -Members "adm_kuro"

New-ADUser -Name "John Doe"     -SamAccountName "j.doe"    -UserPrincipalName "j.doe@soc.lab"    -Path "OU=Users,OU=Corp,$base"           -AccountPassword $stdPass -Enabled $true -PasswordNeverExpires $true
New-ADUser -Name "Mehdi Benali" -SamAccountName "m.benali" -UserPrincipalName "m.benali@soc.lab" -Path "OU=Users,OU=Corp,$base"           -AccountPassword $stdPass -Enabled $true -PasswordNeverExpires $true
Add-ADGroupMember -Identity "IT-Helpdesk" -Members "m.benali"

# Detection validation service fixtures
New-ADUser -Name "SVC ASREP"    -SamAccountName "svc_asrep" -UserPrincipalName "svc_asrep@soc.lab" -Path "OU=ServiceAccounts,OU=Corp,$base" -AccountPassword $svcPass -Enabled $true -PasswordNeverExpires $true
Set-ADAccountControl -Identity "svc_asrep" -DoesNotRequirePreAuth $true

New-ADUser -Name "SVC HTTP"     -SamAccountName "svc_http"  -UserPrincipalName "svc_http@soc.lab"  -Path "OU=ServiceAccounts,OU=Corp,$base" -AccountPassword $svcPass -Enabled $true -PasswordNeverExpires $true
Set-ADUser -Identity "svc_http" -ServicePrincipalNames @{Add="HTTP/citadel-dc.soc.lab"}
```

---

## 4. GPOs, Windows Audit Policy, PowerShell Logging & Sysmon

### 4.1 Baseline Telemetry GPO (`SOC-Baseline-Telemetry`)
Link a GPO named **`SOC-Baseline-Telemetry`** at `DC=soc,DC=lab` (and verify settings also apply to `Domain Controllers` via Default Domain Controllers Policy or link):

1. **Command-Line Process Auditing (`Event ID 4688`):**
   - `Computer Configuration > Administrative Templates > System > Audit Process Creation` → **Include command line in process creation events = Enabled**
2. **PowerShell Logging (`Event IDs 4103, 4104`):**
   - `Computer Configuration > Administrative Templates > Windows Components > Windows PowerShell`:
     - **Turn on Module Logging** = **Enabled** (Module Names: `*`)
     - **Turn on PowerShell Script Block Logging** = **Enabled**
3. **Workstation Helpdesk Admin Group (`OU=Workstations` GPO `SOC-Workstation-Admins`):**
   - Add `SOC\IT-Helpdesk` to built-in `Administrators` on domain workstations via Group Policy Preferences (Local Users and Groups).

### 4.2 Advanced Audit Policy Baseline (Run / Verify via GPO + `auditpol`)
Ensure all required subcategories are enabled (including the replication and explicit-credential subcategories identified as gaps in v2):

```powershell
# Account Logon (4768, 4769, 4776)
auditpol /set /subcategory:"Kerberos Authentication Service" /success:enable /failure:enable
auditpol /set /subcategory:"Kerberos Service Ticket Operations" /success:enable /failure:enable
auditpol /set /subcategory:"Credential Validation" /success:enable /failure:enable

# Logon / Logoff (4624, 4625, 4634, 4648, 4672)
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Logoff" /success:enable
auditpol /set /subcategory:"Special Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Other Logon/Logoff Events" /success:enable /failure:enable
auditpol /set /subcategory:"Account Lockout" /success:enable /failure:enable

# Detailed Tracking & Account Management (4688, 4698, 4720, 4728, 4732)
auditpol /set /subcategory:"Process Creation" /success:enable /failure:enable
auditpol /set /subcategory:"Other Object Access Events" /success:enable /failure:enable
auditpol /set /subcategory:"User Account Management" /success:enable /failure:enable
auditpol /set /subcategory:"Security Group Management" /success:enable /failure:enable

# Directory Service Access & Replication (DC only — 4662, 4928, 4929, 5136)
auditpol /set /subcategory:"Directory Service Access" /success:enable /failure:enable
auditpol /set /subcategory:"Directory Service Changes" /success:enable /failure:enable
auditpol /set /subcategory:"Directory Service Replication" /success:enable /failure:enable
auditpol /set /subcategory:"Detailed Directory Service Replication" /success:enable /failure:enable
```

- **AD Domain Root SACL (Required on `DC=soc,DC=lab` for Event `4662` replication visibility):**
  In **ADSI Edit** or **ADUC (Advanced Features enabled)** → Right-click `soc.lab` → *Properties > Security > Advanced > Auditing* → Add Principal `Everyone`, Type `Success`, Applies to `This object only`, check **`Replicating Directory Changes`** and **`Replicating Directory Changes All`**.
- **Event Log Channel Sizes:** Increase `Security`, `Microsoft-Windows-Sysmon/Operational`, and `Microsoft-Windows-PowerShell/Operational` max log sizes to at least **128 MB** (`wevtutil sl Security /ms:134217728`).

### 4.3 Sysmon Deployment (`Citadel-DC` & `Win10-Client`)
Deploy Sysmon (`Sysmon64.exe`) using the repo configuration [`configs/sysmon/sysmonconfig.xml`](../configs/sysmon/sysmonconfig.xml) (`sysmon-modular` v4.90):

```powershell
.\Sysmon64.exe -accepteula -i .\sysmonconfig.xml
Get-Service Sysmon64
```

---

## 5. `Win10-Client` Domain Join Requirements

1. Confirm static IPv4: `10.10.30.10/24`, Gateway `10.10.30.1`, **DNS `10.10.20.10` only** (remove `1.1.1.1`).
2. Rename computer to `WIN10-CLIENT` and join domain `soc.lab`:
   ```powershell
   Add-Computer -DomainName "soc.lab" -NewName "WIN10-CLIENT" -Credential (Get-Credential "SOC\adm_kuro") -Restart
   ```
3. On `Citadel-DC`, move `WIN10-CLIENT` from `CN=Computers` into `OU=Workstations,OU=Corp,DC=soc,DC=lab`, then run `gpupdate /force` on `WIN10-CLIENT`.

---

## 6. Snapshots & Phase 2 Verification Checks

### Required VMware Snapshots
- **Before AD promotion / join:**
  - `Citadel-DC`: `01-pre-ad-static-ip`
  - `Win10-Client`: `01-pre-domain-join`
- **After Phase 2 verification passes:**
  - `Citadel-DC`: `02-ad-promoted-audited-sysmon`
  - `Win10-Client`: `02-domain-joined-audited-sysmon`

### Verification Checklist (Must All Pass)
1. **AD & DNS Resolution (from `WIN10-CLIENT`):**
   - `nslookup citadel-dc.soc.lab` resolves `10.10.20.10` via `10.10.20.10`
   - `nslookup example.com` resolves externally via `Citadel-DC` → `Gatekeeper` (`10.10.20.1`) forwarder
   - `(Get-CimInstance Win32_ComputerSystem).Domain` returns `soc.lab`
2. **Directory Objects & Audit Fixtures (on `Citadel-DC`):**
   - Run `.\scripts\detection\check-preauth.ps1` → lists `svc_asrep`
   - Run `.\scripts\detection\check-spns.ps1` → lists `svc_http` (`HTTP/citadel-dc.soc.lab`)
3. **Telemetry Verification (on both `Citadel-DC` and `WIN10-CLIENT`):**
   - `Get-Service Sysmon64` is `Running` and `Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 3` returns events
   - `Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" -FilterXPath "*[System[EventID=4104]]" -MaxEvents 1` returns Script Block events
   - `auditpol /get /category:*` shows `Success and Failure` on Kerberos, Logon, Other Logon/Logoff, Process Creation, and DS Access/Replication
