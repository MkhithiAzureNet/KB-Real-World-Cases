# AD-006 — Group Policy Management and Workstation Security Baseline

> **Document type:** Implementation project / security baseline case study  
> **Category:** Active Directory — Group Policy  
> **Environment:** UbuntuPay on-premises Active Directory lab  
> **Domain:** `ad.ubuntupay.test`  
> **Domain controller:** `DC01` (`192.168.10.10`)  
> **Workstation:** `WS01` (`192.168.10.20`)  
> **Implementation period:** 19–20 December 2026  
> **Status:** Implemented and validated in the lab; removable-disk functional test remains outstanding

---

## 1. Document Information

| Field | Details |
|---|---|
| Document ID | AD-006 |
| Title | Group Policy Management and Workstation Security Baseline |
| Project | UbuntuPay Active Directory lab |
| Workstream | Group Policy management and workstation hardening |
| Related implementation | AD-003 — Organizational Structure; AD-004 — Automated User Provisioning; AD-005 — First-Logon Authentication |
| Environment | Windows Server 2022 domain controller and Windows 11 domain member |
| Domain | `ad.ubuntupay.test` |
| NetBIOS domain | `AD` |
| Domain controller | `DC01.ad.ubuntupay.test` — `192.168.10.10` |
| Workstation | `WS01` — `192.168.10.20` |
| Hypervisor | Microsoft Hyper-V |
| Tools | Group Policy Management, Group Policy Management Editor, Windows PowerShell, `gpresult`, `auditpol`, Windows Security event log |
| Implementation approach | Group Policy Management Console and PowerShell validation |
| Status | Implemented; effective policy and selected end-user behaviours verified. USB physical-device testing remains pending. |

## 2. Implementation Objective

Establish a centrally managed Group Policy foundation for the UbuntuPay Active Directory environment and apply a workstation security baseline to the Windows 11 domain member, `WS01`.

The implementation focused on separating policy by target scope, applying user and computer settings through the appropriate Organizational Units (OUs), and verifying effective policy on the client.

The controls in scope were:

- Automatic workstation locking after 10 minutes of inactivity.
- A blank, password-protected screen saver with a defined 10-minute timeout.
- Windows Defender Firewall enabled across Domain, Private, and Public profiles, with inbound traffic blocked by default and traffic logging enabled.
- Removable-disk read, write, and execute restrictions.
- Advanced auditing for successful and failed logons, plus successful workstation lock/unlock events.

The work also created a server baseline GPO as a separate policy object. Server-specific security settings were not configured or validated in this milestone.

## 3. Original Requirements

The UbuntuPay lab required policy management to follow the OU structure established during the earlier Active Directory implementation.

The policy scope was designed as follows:

```text
ad.ubuntupay.test
└── UbuntuPay
    ├── Computers
    │   ├── Workstations
    │   │   └── UBP-WS-Baseline-Workstations
    │   └── Servers
    │       └── UBP-SRV-Baseline-Servers
    └── Users
        └── UBP-User-Security-Baseline
```

The intended separation was:

- Computer configuration for workstation-wide security controls, linked to the `Workstations` OU.
- User configuration for screen-saver and interactive-session settings, linked to the `Users` OU.
- A separate server GPO object for future server-specific controls, without applying workstation settings to servers.

The default domain policy remained inherited. The baseline work was placed in dedicated GPOs rather than using the Default Domain Policy as a catch-all for workstation configuration.

## 4. Architecture and Configuration

### 4.1 Domain and OU scope

The policy targets were based on the existing UbuntuPay OU hierarchy:

| Target | Distinguished name |
|---|---|
| Workstations OU | `OU=Workstations,OU=Computers,OU=UbuntuPay,DC=ad,DC=ubuntupay,DC=test` |
| Servers OU | `OU=Servers,OU=Computers,OU=UbuntuPay,DC=ad,DC=ubuntupay,DC=test` |
| Users OU | `OU=Users,OU=UbuntuPay,DC=ad,DC=ubuntupay,DC=test` |

The `WS01` computer object was moved from the default Computers container into the `Workstations` OU. The move was first simulated with `-WhatIf`, then executed and verified by querying the computer's distinguished name.

The `Workstations` OU inheritance output showed the `UBP-WS-Baseline-Workstations` link and the inherited Default Domain Policy. The `Servers` and `Users` OUs were also checked to confirm their respective GPO links.

![Workstation OU and linked GPO inheritance validation](images/01-workstation-gpo-link-and-ou-inheritance.webp)

### 4.2 Group Policy objects

| GPO | Linked target | Purpose in this milestone |
|---|---|---|
| `UBP-WS-Baseline-Workstations` | `OU=Workstations,OU=Computers,OU=UbuntuPay` | Computer-side inactivity lock, firewall, removable-disk restrictions, and advanced audit policy |
| `UBP-User-Security-Baseline` | `OU=Users,OU=UbuntuPay` | User-side screen-saver enablement, password protection, timeout, and forced screen-saver executable |
| `UBP-SRV-Baseline-Servers` | `OU=Servers,OU=Computers,OU=UbuntuPay` | Created as the separate server policy object; server-specific settings were outside this implementation scope |

The effective workstation policy was validated on `WS01` using `gpresult`. The user baseline was also checked in the signed-in `AD\LAB-USER` context.

### 4.3 Workstation and user security settings

| Control | GPO setting | Target value |
|---|---|---|
| Machine inactivity limit | Interactive logon: Machine inactivity limit | 600 seconds |
| Screen saver | Enable screen saver | Enabled |
| Screen saver protection | Password protect the screen saver | Enabled |
| Screen saver delay | Screen saver timeout | 600 seconds |
| Screen saver executable | Force specific screen saver | `scrnsave.scr` |
| Firewall state | Domain, Private, Public profiles | On |
| Firewall inbound default | Domain, Private, Public profiles | Block |
| Firewall outbound default | Domain, Private, Public profiles | Allow |
| Firewall logging | Dropped packets and successful connections | Enabled |
| Firewall log size | Domain, Private, Public profiles | 20,480 KB |
| Removable disks | Deny read, write, and execute access | Enabled |
| Audit Logon | Success and Failure | Enabled |
| Audit Other Logon/Logoff Events | Success | Enabled |

## 5. Implementation Activities

### 5.1 Create and link the policy objects

Group Policy Management was opened on `DC01`. The workstation GPO was created and linked to the `Workstations` OU. Separate objects were created for the `Servers` and `Users` OUs.

The computer object was retrieved and moved with PowerShell:

```powershell
$Computer = Get-ADComputer -Identity "WS01"
$TargetOU = "OU=Workstations,OU=Computers,OU=UbuntuPay,DC=ad,DC=ubuntupay,DC=test"

Move-ADObject -Identity $Computer.DistinguishedName -TargetPath $TargetOU -WhatIf
```

After reviewing the WhatIf output, the move was executed without `-WhatIf`:

```powershell
Move-ADObject -Identity $Computer.DistinguishedName -TargetPath $TargetOU
```

The final location was checked:

```powershell
Get-ADComputer WS01 -Properties DistinguishedName |
    Select-Object Name, DistinguishedName |
    Format-List
```

The returned distinguished name placed `WS01` under `OU=Workstations,OU=Computers,OU=UbuntuPay`.

### 5.2 Configure automatic workstation locking

In `UBP-WS-Baseline-Workstations`, the following computer policy was configured:

```text
Computer Configuration
└── Policies
    └── Windows Settings
        └── Security Settings
            └── Local Policies
                └── Security Options
                    └── Interactive logon: Machine inactivity limit
```

The policy was enabled and set to **600 seconds**.

![Machine inactivity limit configured for 600 seconds](images/02-machine-inactivity-limit-600-seconds.webp)

### 5.3 Configure the user screen-saver baseline

The screen-saver policies were configured in `UBP-User-Security-Baseline`:

```text
User Configuration
└── Policies
    └── Administrative Templates
        └── Control Panel
            └── Personalization
```

The following policies were enabled:

| Policy | Setting |
|---|---|
| Enable screen saver | Enabled |
| Password protect the screen saver | Enabled |
| Screen saver timeout | Enabled — 600 seconds |
| Force specific screen saver | Enabled — `scrnsave.scr` |

The first screen-saver policy view confirmed enablement and password protection. The timeout policy was set to 600 seconds.

![Screen saver enablement and password protection](images/03-screen-saver-enabled-and-password-protection.webp)

![Screen saver timeout set to 600 seconds](images/04-screen-saver-600-second-timeout.webp)

The `Force specific screen saver` setting was configured to use `scrnsave.scr`, which was present in the workstation's `%SystemRoot%\System32` directory.

![Force specific screen saver configured as scrnsave.scr](images/05-force-specific-screen-saver-policy.webp)

An initial client-side registry query did not return the `SCRNSAVE.EXE` value. The GPO setting was reviewed, the user policy was refreshed, and the final registry query returned the expected executable:

```powershell
gpupdate /target:user /force

reg query "HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop" /v SCRNSAVE.EXE
```

Expected and observed value:

```text
SCRNSAVE.EXE    REG_SZ    scrnsave.scr
```

![Client registry confirms the forced screen-saver executable](images/06-force-screen-saver-registry-validation.webp)

The other user policy values were also checked in the same policy registry location:

- `ScreenSaveActive` = `1`
- `ScreenSaverIsSecure` = `1`
- `ScreenSaveTimeOut` = `600`

A controlled inactivity test was performed while signed in as `AD\LAB-USER` on `WS01`. The screen became blank after approximately 10 minutes. When the workstation was interacted with again, Windows required authentication to return to the session.

![WS01 blank-screen result during the inactivity test](images/07-blank-screen-inactivity-test.webp)

**Power-setting distinction:** The Windows display-off timeout is separate from the GPO screen-saver and machine-inactivity settings. The initial `powercfg` output showed 300 seconds on AC power and 180 seconds on DC power. The display timeout was subsequently adjusted during testing, but a post-change `powercfg` result was not captured. The 10-minute lock behaviour was observed; the exact final display power timeout was not independently re-queried.

Both the screen-saver timeout and machine inactivity limit were set to 600 seconds. The end-to-end test verified the expected lock behaviour but did not isolate which of the two same-length timers initiated the blank/locked state.

### 5.4 Configure Windows Defender Firewall

The firewall was configured in `UBP-WS-Baseline-Workstations` through:

```text
Computer Configuration
└── Policies
    └── Windows Settings
        └── Security Settings
            └── Windows Defender Firewall with Advanced Security
```

The Domain, Private, and Public profiles were configured consistently:

| Setting | Domain | Private | Public |
|---|---|---|---|
| Firewall state | On | On | On |
| Inbound connections | Block (default) | Block (default) | Block (default) |
| Outbound connections | Allow (default) | Allow (default) | Allow (default) |
| Log dropped packets | Yes | Yes | Yes |
| Log successful connections | Yes | Yes | Yes |
| Maximum log size | 20,480 KB | 20,480 KB | 20,480 KB |
| Log file path | Default | Default | Default |

The default log path was retained:

```text
%windir%\system32\logfiles\firewall\pfirewall.log
```

The policy was refreshed on `WS01`:

```powershell
gpupdate /target:computer /force
```

The effective policy was queried from the resultant policy store:

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction,
                 LogBlocked,LogAllowed,LogMaxSizeKilobytes -AutoSize
```

The output confirmed that all three profiles were enabled, inbound default was Block, dropped-packet and successful-connection logging were enabled, and the log size was 20,480 KB. Outbound actions were separately checked and returned `Allow` for all three profiles.

![Effective Windows Defender Firewall settings from ActiveStore](images/08-firewall-effective-active-store-validation.webp)

Outbound defaults were queried separately because the table output did not display that column clearly. The returned values were `Allow` for Domain, Private, and Public profiles.

![Outbound default actions confirmed as Allow for all profiles](images/09-firewall-outbound-actions-active-store.webp)

The firewall log was inspected for dropped traffic:

```powershell
Select-String -Path "$env:windir\System32\LogFiles\Firewall\pfirewall.log" `
    -Pattern '\sDROP\s' |
    Select-Object -Last 10
```

The log contained actual `DROP` records, including UDP multicast and broadcast traffic. This confirmed that dropped-packet logging was active. The entries were recorded as observed traffic; they were not, by themselves, treated as evidence of malicious activity.

![Firewall log showing dropped packet records](images/10-firewall-dropped-packet-log-evidence.webp)

**Troubleshooting note:** An initial `Get-NetFirewallProfile` query without `-PolicyStore ActiveStore` showed `NotConfigured` actions and disabled logging. That query did not show the resultant configuration applied through Group Policy. Querying `ActiveStore` exposed the effective settings and confirmed the GPO configuration.

### 5.5 Configure removable-disk restrictions

The workstation GPO was used to configure:

```text
Computer Configuration
└── Policies
    └── Administrative Templates
        └── System
            └── Removable Storage Access
```

The following policies were enabled:

| Policy | State |
|---|---|
| Removable Disks: Deny read access | Enabled |
| Removable Disks: Deny write access | Enabled |
| Removable Disks: Deny execute access | Enabled |

The separate `Drives: Deny write access` setting remained Not Configured. The implementation targeted the Removable Disks storage class rather than all local drives.

`gpresult /scope computer /r` confirmed that `UBP-WS-Baseline-Workstations` was applied to `WS01`.

The GPO editor showed all three Removable Disks policies as Enabled:

![Removable Disks deny read, write, and execute policies enabled](images/11-removable-disk-restrictions-enabled.webp)

The corresponding policy values were checked in the registry:

```powershell
reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\RemovableStorageDevices\{53f5630d-b6bf-11d0-94f2-00a0c91efb8b}"
```

The result confirmed:

```text
Deny_Read       REG_DWORD    0x1
Deny_Write      REG_DWORD    0x1
Deny_Execute    REG_DWORD    0x1
```

![Registry confirms removable-disk read, write, and execute restrictions](images/12-removable-disk-registry-validation.webp)

A physical USB storage device was not available during this milestone. Therefore, policy application and registry configuration were verified, but physical-device read/write/execute behaviour was not functionally tested.

### 5.6 Configure Advanced Audit Policy

Advanced auditing was configured in `UBP-WS-Baseline-Workstations`:

```text
Computer Configuration
└── Policies
    └── Windows Settings
        └── Security Settings
            └── Advanced Audit Policy Configuration
                └── System Audit Policies
                    └── Logon/Logoff
```

The following subcategories were configured:

| Subcategory | Success | Failure |
|---|---|---|
| Audit Logon | Enabled | Enabled |
| Audit Other Logon/Logoff Events | Enabled | Not enabled |

![Audit Logon configured for Success and Failure](images/13-audit-logon-success-and-failure-policy.webp)

![Audit Other Logon/Logoff Events configured for Success](images/14-audit-other-logon-logoff-success-policy.webp)

After refreshing computer policy, the effective audit configuration was checked:

```powershell
gpupdate /target:computer /force
auditpol /get /category:*
```

The output showed:

- `Logon` — Success and Failure.
- `Other Logon/Logoff Events` — Success.

![Auditpol output confirms effective logon and other logon/logoff auditing](images/15-advanced-audit-policy-effective-settings.webp)

### 5.7 Validate workstation lock and unlock events

A controlled workstation lock/unlock test was performed in the signed-in domain session. The Security event log was queried:

```powershell
Get-WinEvent -LogName Security -MaxEvents 500 |
    Where-Object { $_.Id -in 4800,4801,4802,4803 } |
    Select-Object TimeCreated,Id,Message |
    Format-List
```

The returned events included:

| Event ID | Event description | Result |
|---|---|---|
| 4800 | The workstation was locked | Recorded |
| 4801 | The workstation was unlocked | Recorded |

Both events identified the test domain account `AD\LAB-USER`. The two events shared the same Logon ID, allowing them to be associated with the same logon session.

![Security event log confirms workstation lock and unlock for the domain user](images/16-workstation-lock-unlock-security-events.webp)

Event ID 4624 was also observed in the Security log, but the captured examples identified the computer account `WS01$` with service or network logon types. They were not treated as proof of the user's interactive desktop logon. No deliberate failed-password test was performed, so no Event ID 4625 functional test is claimed.

## 6. Validation and Results

| Validation | Evidence or command | Result |
|---|---|---|
| Workstation GPO linked to Workstations OU | `Get-GPInheritance` | Passed |
| `WS01` computer object placed in Workstations OU | `Get-ADComputer WS01` | Passed |
| Workstation GPO applied to WS01 | `gpresult /scope computer /r` | Passed |
| User GPO applied in the test user session | `gpresult /scope user /r` | Passed |
| Machine inactivity limit | GPO setting set to 600 seconds | Configured |
| Screen saver enabled and password-protected | User GPO and registry | Passed |
| Screen saver timeout | 600 seconds | Passed |
| Forced screen saver executable | `SCRNSAVE.EXE = scrnsave.scr` | Passed |
| Automatic blank/lock behaviour | Approximately 10-minute idle test; authentication required on return | Passed |
| Windows Defender Firewall state | `Get-NetFirewallProfile -PolicyStore ActiveStore` | Passed — all profiles enabled |
| Firewall default inbound action | ActiveStore query | Passed — Block on all profiles |
| Firewall default outbound action | Separate ActiveStore query | Passed — Allow on all profiles |
| Firewall logging and size | ActiveStore query | Passed — dropped and allowed logging enabled; 20,480 KB |
| Firewall dropped-packet logging | `Select-String` against `pfirewall.log` | Passed — DROP records observed |
| Removable-disk policy application | `gpresult /scope computer /r` | Passed |
| Removable-disk registry values | `reg query` on RemovableStorageDevices policy key | Passed — all three values `0x1` |
| Advanced Audit Policy | `auditpol /get /category:*` | Passed |
| Workstation locked event | Security Event ID 4800 | Passed |
| Workstation unlocked event | Security Event ID 4801 | Passed |
| Interactive user Event ID 4624 | Captured 4624 examples were machine/service/network logons | Not independently verified |
| Physical USB functional test | No test device available | Not performed |

### Validation commands used

**Check effective Group Policy application:**

```powershell
gpresult /scope computer /r
gpresult /scope user /r
```

**Check the screen-saver policy values:**

```powershell
reg query "HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop"
```

**Check effective firewall configuration:**

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction,
                 LogBlocked,LogAllowed,LogMaxSizeKilobytes -AutoSize
```

**Check removable-disk restrictions:**

```powershell
reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\RemovableStorageDevices\{53f5630d-b6bf-11d0-94f2-00a0c91efb8b}"
```

**Check Advanced Audit Policy:**

```powershell
auditpol /get /category:*
```

**Check workstation lock/unlock events:**

```powershell
Get-WinEvent -LogName Security -MaxEvents 500 |
    Where-Object { $_.Id -in 4800,4801,4802,4803 } |
    Select-Object TimeCreated,Id,Message |
    Format-List
```

**Validation limitations:**

- Physical USB read/write/execute behaviour remains untested because no test USB device was available.
- The observed 4624 examples were service or network logons for `WS01$`; a separate interactive 4624 event for `AD\LAB-USER` was not independently identified.
- No failed-logon attempt was generated to validate Event ID 4625.
- The final display power timeout was not re-queried after the user adjusted it during testing.
- The 10-minute screen-saver timeout and 10-minute machine inactivity limit were configured together; the test verified the resulting lock behaviour but did not isolate the individual timer responsible for initiating the lock.

## 7. Challenges and Lessons Learned

### 7.1 Incorrect OU distinguished name during an AD query

- **Observed:** An early `Get-ADOrganizationalUnit` query returned an error stating that the supplied distinguished name did not belong to a naming context.
- **Resolution:** The search base was corrected to use `DC=ad,DC=ubuntupay,DC=test` for the domain naming context, with `OU=UbuntuPay` included as the OU component.
- **Lesson:** Verify each OU and domain component in a distinguished name before using it in AD PowerShell queries.

### 7.2 Initial workstation move command was malformed

- **Observed:** An initial command attempt caused `Get-ADComputer` to receive the `-Identity` parameter more than once.
- **Resolution:** The computer object and target OU were assigned in separate commands. The move was first previewed with `-WhatIf`, then executed and verified by checking the resulting distinguished name.
- **Lesson:** Separate variable assignments from cmdlet invocations and use `-WhatIf` for directory-object changes where supported.

### 7.3 Forced screen-saver registry value was initially absent

- **Observed:** The first client-side query for `SCRNSAVE.EXE` returned no value, even though the screen-saver settings were being applied.
- **Resolution:** The `Force specific screen saver` setting was reviewed in the user GPO, configured as `scrnsave.scr`, and the user policy was refreshed. The later registry query returned the required value.
- **Lesson:** Validate individual policy values on the client; a successful `gpupdate` message alone does not prove that every intended setting has been applied.

### 7.4 Local firewall view did not show the effective GPO values

- **Observed:** The initial `Get-NetFirewallProfile` output showed `NotConfigured` for default actions and disabled logging.
- **Resolution:** The query was repeated with `-PolicyStore ActiveStore`, which returned the resultant settings applied through Group Policy. Outbound actions were checked separately.
- **Lesson:** Use the resultant policy store when validating effective Windows Defender Firewall configuration. A local/persistent-store view is not sufficient to establish the complete effective GPO configuration.

### 7.5 PowerShell event-query syntax

- **Observed:** Initial event-query attempts returned no useful output or remained at the PowerShell continuation prompt because of command formatting.
- **Resolution:** A simpler pipeline using `Get-WinEvent -LogName Security` and `Where-Object` filtering was used successfully.
- **Lesson:** When a complex `FilterHashtable` command is difficult to validate, simplify the query and inspect the event IDs through the pipeline.

## 8. Security Considerations and Outstanding Work

- The workstation firewall remains enabled on all three network profiles. Inbound traffic is blocked by default, while outbound traffic is allowed by default.
- Firewall logs can contain expected multicast, broadcast, and service-discovery traffic. A `DROP` record should be assessed in context; it is not by itself evidence of a malicious event.
- The removable-disk policies target the Removable Disks storage class. They do not represent a blanket block of all USB peripherals such as keyboards and mice.
- Physical USB testing remains outstanding. When a test device becomes available, validate read, write, and execute denial from the managed workstation.
- The 20 MB firewall log is a local troubleshooting log with finite capacity. In a larger environment, consider central collection, retention, monitoring, and alerting.
- The server GPO was created as a separate object, but server-specific controls were not part of this milestone.
- No failed-logon attempt was generated. If a controlled Event ID 4625 test is performed later, use a dedicated test account and consider the configured domain lockout threshold.
- The current lab uses a single domain controller. Production environments should also consider policy replication, GPO backup, change control, recovery, and staged rollout.
- The 10-minute automatic lock is a lab baseline. Production timeout values should align with the organization's security requirements and operational needs.

## 9. Final Outcome

The UbuntuPay Active Directory lab now has a dedicated workstation security GPO and a separate user security GPO linked to the intended OUs.

On `WS01`, the following controls were configured and verified:

- Automatic lock behaviour at approximately 10 minutes of inactivity.
- A 10-minute, password-protected blank screen saver.
- Windows Defender Firewall enabled across Domain, Private, and Public profiles with inbound Block, outbound Allow, and logging enabled.
- Removable-disk read, write, and execute restrictions applied and confirmed in the registry.
- Advanced auditing for successful/failed logons and successful other logon/logoff events.
- Actual Security events recording workstation lock (4800) and unlock (4801) activity for the domain test user.

The milestone is complete from a policy deployment and validation perspective. Physical USB functional testing and a dedicated interactive Event ID 4624 verification are recorded as limitations rather than reported as completed tests.

## 10. Related Documentation

### Repository documentation

- [Active Directory knowledge-base index](../../README.md)
- [AD-003 — Active Directory Organizational Structure and User Provisioning Preparation](../../01-User-Management/AD-003-Organizational-Structure-and-User-Provisioning-Preparation/AD-003-Organizational-Structure-and-User-Provisioning-Preparation.md)
- [AD-004 — Automated Active Directory User Provisioning](../../01-User-Management/AD-004-Automated-User-Provisioning/AD-004-Automated-Active-Directory-User-Provisioning.md)
- [AD-005 — First-Logon Authentication and Kerberos Validation](../../03-Authentication/AD-005-First-Logon-and-Kerberos-Authentication-Validation/AD-005-First-Logon-and-Kerberos-Authentication-Validation.md)
- [WS-001 — Windows 11 Workstation Deployment and Active Directory Domain Join](../../00-Deployment/WS-001-Windows-11-Workstation-Deployment.md)
- [Implementation Project Template](../../../00-Documentation-Standards/Implementation-Project-Template.md)

### Microsoft Learn

- [Interactive logon: Machine inactivity limit](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/interactive-logon-machine-inactivity-limit)
- [ADMX Control Panel Display policy reference](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-controlpaneldisplay)
- [Configure Windows Firewall logging](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/configure-logging)
- [Removable Storage Access policy reference](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-removablestorage)
- [Advanced Audit Policy Configuration](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/advanced-audit-policy-configuration)
- [Audit Other Logon/Logoff Events](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-other-logonlogoff-events)
- [Event 4800 — The workstation was locked](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4800)
- [Event 4624 — An account was successfully logged on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)

## 11. Evidence

The screenshots below are stored in the project's `images/` directory and embedded beside the implementation or validation step they support.

```text
04-Active-Directory/
└── 02-Group-Policy/
    ├── README.md
    └── AD-006-Group-Policy-Management-and-Workstation-Security-Baseline/
        ├── AD-006-Group-Policy-Management-and-Workstation-Security-Baseline.md
        └── images/
            ├── 01-workstation-gpo-link-and-ou-inheritance.webp
            ├── 02-machine-inactivity-limit-600-seconds.webp
            ├── 03-screen-saver-enabled-and-password-protection.webp
            ├── 04-screen-saver-600-second-timeout.webp
            ├── 05-force-specific-screen-saver-policy.webp
            ├── 06-force-screen-saver-registry-validation.webp
            ├── 07-blank-screen-inactivity-test.webp
            ├── 08-firewall-effective-active-store-validation.webp
            ├── 09-firewall-outbound-actions-active-store.webp
            ├── 10-firewall-dropped-packet-log-evidence.webp
            ├── 11-removable-disk-restrictions-enabled.webp
            ├── 12-removable-disk-registry-validation.webp
            ├── 13-audit-logon-success-and-failure-policy.webp
            ├── 14-audit-other-logon-logoff-success-policy.webp
            ├── 15-advanced-audit-policy-effective-settings.webp
            └── 16-workstation-lock-unlock-security-events.webp
```

Only screenshots supporting the documented implementation and validation were selected. No passwords or credential material are included.

---

**Implementation:** AD-006 — Group Policy Management and Workstation Security Baseline  
**Project:** UbuntuPay Active Directory lab  
**Status:** Completed — with the validation limitations documented above.
