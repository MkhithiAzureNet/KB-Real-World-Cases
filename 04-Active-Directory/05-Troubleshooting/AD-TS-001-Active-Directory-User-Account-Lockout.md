# AD-TS-001: Active Directory User Account Lockout on WS01

## 1. Case Information

| Field | Details |
|---|---|
| Case ID | AD-TS-001 |
| Category | Active Directory |
| Subcategory | Authentication / Account Lockout |
| Environment | Ubuntu Pay on-premises AD lab |
| Domain | `ad.ubuntupay.test` |
| Domain Controller | DC01 |
| Affected workstation | WS01 |
| Affected user | Kabelo Molefe (`kmolefe`) |
| Tools | Event Viewer, Active Directory PowerShell module |
| Priority | High — one employee unable to sign in |
| Status | Resolved — access restored and root cause confirmed |

## 2. Incident Summary

Kabelo Molefe could not sign in to WS01. During this exercise, he manually entered an incorrect password five times. The Ubuntu Pay lab's account lockout threshold had been configured to five unsuccessful attempts, so Active Directory locked the account after the fifth failed attempt. Windows first displayed an incorrect-password message and subsequently displayed an account-locked message.

The investigation confirmed the account lockout on DC01 (Event ID `4740`), identified `WS01` in the event's Caller Computer Name field, and found multiple Event ID `4625` failed-logon records on WS01 around the same time. The account was unlocked through PowerShell on DC01. Kabelo then signed in successfully, and `whoami` returned `ad\kmolefe`.

**Outcome:** service restored and verified. **Root cause confirmed for this lab exercise:** five consecutive incorrect password entries by the user reached the configured account lockout threshold of five attempts. The Event ID `4740` caller-computer field and WS01 failed-logon records support the workstation correlation. The event screenshots do not independently establish every technical detail of the interactive sign-in sequence; the five manual attempts are part of the exercise scenario confirmed by the operator.

## 3. Environment and Scope

- **DC01:** Active Directory Domain Services and DNS.
- **WS01:** domain-joined employee workstation.
- **User:** Kabelo Molefe (`kmolefe`).
- **Domain identity:** `AD\kmolefe`.
- **Configured lockout threshold:** five unsuccessful attempts.
- **FS01:** not yet deployed; not part of this incident.

## 4. Symptoms and Impact

The employee was unable to authenticate to the domain workstation. The sign-in screen showed:

> The password is incorrect. Try again.

It then showed:

> The referenced account is currently locked out and may not be logged on to.

The observed impact was limited to one user in the lab: the employee could not use WS01 until the account was unlocked.

![WS01 incorrect-password message](images/AD-TS-001/01-WS01-Incorrect-Password.webp)

![WS01 account-locked message](images/AD-TS-001/02-WS01-Account-Locked.webp)

## 5. Investigation and Evidence

### 5.1 Confirm the lockout on DC01

On DC01, Event Viewer was opened at **Windows Logs → Security**, and the log was filtered for Event ID `4740`.

The captured event showed:

| Field | Observed value |
|---|---|
| Event ID | `4740` |
| Account Name | `kmolefe` |
| Security ID | `AD\kmolefe` |
| Logged | `2026-12-22 05:38:57` |
| Computer | `DC01.ad.ubuntupay.test` |
| Caller Computer Name | `WS01` |

Event ID `4740` confirms that the account was locked. The Caller Computer Name value identifies WS01 as the computer associated with the lockout. It is an investigative lead; it does not, by itself, identify the process or prove the exact user action that caused every failed request.

![DC01 Event ID 4740 details](images/AD-TS-001/03-DC01-Event-4740.webp)

![Event 4740 Caller Computer Name field showing WS01](images/AD-TS-001/04-DC01-Event-4740-Caller-Computer-WS01.png)

### 5.2 Confirm account state with PowerShell

On DC01, the administrator ran:

```powershell
Search-ADAccount -LockedOut -UsersOnly
```

The output identified Kabelo Molefe with these properties:

| Attribute | Observed value |
|---|---|
| Name | Kabelo Molefe |
| SamAccountName | `kmolefe` |
| UserPrincipalName | `kmolefe@ad.ubuntupay.test` |
| Enabled | `True` |
| LockedOut | `True` |
| PasswordExpired | `False` |

This confirmed that the account was enabled but locked, and that the password was not marked expired in the returned account properties.

![PowerShell Search-ADAccount output](images/AD-TS-001/05-DC01-Search-ADAccount-Locked.webp)

### 5.3 Correlate failed logons on WS01

The WS01 Security log was inspected after opening Event Viewer with sufficient permissions. Filtering for Event ID `4625` showed several failed-logon events in the period immediately before the DC01 lockout event.

The visible event list included entries at:

| Date | Time | Event ID |
|---|---:|---:|
| 2026-12-22 | 05:37:54 | 4625 |
| 2026-12-22 | 05:38:25 | 4625 |
| 2026-12-22 | 05:38:47 | 4625 |
| 2026-12-22 | 05:38:50 | 4625 |
| 2026-12-22 | 05:38:54 | 4625 |
| 2026-12-22 | 05:38:57 | 4625 |

The selected WS01 event detail showed the account name `kmolefe`. The event-list screenshot alone does not expose the full event fields for every row. The exercise operator confirmed that Kabelo manually entered an incorrect password five times at the WS01 sign-in screen. The five-attempt lockout threshold configured in the lab was therefore reached.

Event ID `4625` is generated on the computer where the failed logon was attempted. The captured records on WS01, together with DC01's Event ID `4740` caller-computer value and the operator-confirmed exercise steps, support the conclusion that the five incorrect interactive password entries on WS01 caused the lockout.

The screenshots do not show every detailed 4625 field (such as Logon Type, Status/Sub Status, and Process Name). Those details would be useful in an unplanned production incident, but they are not needed to establish the root cause of this deliberately reproduced lab scenario because the user action was directly observed and confirmed.

The first attempt to open the WS01 Security log returned **Access is denied (5)**. Event Viewer was then opened with elevated privileges, after which the Security log could be inspected. This was an administrative permissions issue affecting the investigation, not the cause of the user's account lockout.

![WS01 Security log access denied before elevation](images/AD-TS-001/06-WS01-Security-Log-Access-Denied-Before-Elevation.webp)

![WS01 Security log showing Event ID 4625 entries](images/AD-TS-001/07-WS01-Event-4625-Failures.webp)

### 5.4 Review additional authentication events

The investigation also reviewed Event IDs `4771` and `4776` on DC01:

- No Event ID `4771` result was found in the search performed. This does not prove that Kerberos was not involved; the relevant event may not have been generated, retained, or captured by the search/audit configuration.
- Six Event ID `4776` records were visible, but the latest displayed record was dated `2026-12-20`, not the incident window on `2026-12-22`.
- The selected Event ID `4776` record showed **Audit Success**. It was historical and was not used as evidence of a failed credential validation during this incident.

A later Event ID `4625` was also visible on DC01 at `19:12:34`. It was outside the original 05:38 incident window and was not used to explain the lockout.

![Historical DC01 Event ID 4776 showing Audit Success](images/AD-TS-001/10-DC01-Event-4776-Historical-Audit-Success.webp)

## 6. Resolution

After collecting the initial evidence, the administrator unlocked the account on DC01 using the Active Directory PowerShell module:

```powershell
Unlock-ADAccount -Identity "kmolefe"
```

The command was run in an elevated PowerShell session on DC01. The user was not reset or recreated; the action performed for this incident was an account unlock.

![PowerShell account-unlock command](images/AD-TS-001/08-DC01-Unlock-ADAccount.webp)

## 7. Post-Resolution Verification

Kabelo returned to WS01 and successfully authenticated. In the user's PowerShell session, the following command was run:

```powershell
whoami
```

Observed output:

```text
ad\kmolefe
```

This verified that the active Windows session was using the domain identity. The account unlock and user access recovery were therefore confirmed.

![Successful whoami domain identity verification](images/AD-TS-001/09-WS01-Whoami-Verification.webp)

## 8. Root-Cause Assessment

### Confirmed root cause

Kabelo manually entered an incorrect password five times at the WS01 sign-in screen. The Ubuntu Pay lab's account lockout threshold was configured for five unsuccessful attempts. When the fifth incorrect password was submitted, Active Directory locked the account.

The technical evidence is consistent with the exercise steps:

1. WS01 displayed the incorrect-password message before displaying the account-locked message.
2. WS01 recorded Event ID `4625` failed-logon entries around the incident time.
3. DC01 recorded Event ID `4740` for `kmolefe` at `05:38:57` on `2026-12-22`.
4. The Event 4740 Caller Computer Name field contained `WS01`.
5. The account was unlocked with `Unlock-ADAccount`.
6. Kabelo successfully authenticated afterward; `whoami` returned `ad\kmolefe`.

**Final root-cause statement:** the user entered an incorrect password five times on WS01, reaching the configured account lockout threshold of five failed attempts. Active Directory consequently locked the account. The event records corroborate the failure sequence and identify WS01 as the caller computer; the operator-confirmed exercise steps establish that the incorrect entries were manual.

## 9. Follow-up Procedure if the Lockout Recurs

If the account locks again, do not repeatedly unlock it without collecting fresh evidence.

1. On WS01, open the relevant Event ID `4625` and capture its complete **General** tab or **Details → XML View**.
2. Record the target account, Logon Type, Status, Sub Status, Process Name, Workstation Name, and Source Network Address where populated.
3. On DC01, correlate the timestamp and account with Event ID `4740` and relevant credential-validation events.
4. Based on the event fields, investigate the likely source. Possible areas include Credential Manager, mapped drives, scheduled tasks, services, applications, and remote sessions. These are hypotheses to test, not findings from this incident.
5. Document any audit-policy changes separately and only make them when needed and approved.

## 10. Lessons Learned

- Event ID `4740` confirms an account lockout and can identify a caller computer.
- Event ID `4625` records a failed logon on the computer where the access attempt was made.
- Correlate events by account, host, and timestamp; nearby events are not automatically part of one incident.
- Interpret Event ID `4776` using its timestamp and success/failure outcome. A historical Audit Success event does not explain a later lockout.
- Unlocking an account restores access but does not, by itself, identify the cause of the failed authentication attempts.
- Verify recovery using an actual domain sign-in and an identity check such as `whoami`.

## 11. Evidence Register

| Image | Evidence |
|---|---|
| `01-WS01-Incorrect-Password.webp` | User-facing incorrect-password prompt. |
| `02-WS01-Account-Locked.webp` | User-facing account-locked prompt. |
| `03-DC01-Event-4740.webp` | DC01 Event ID 4740 and affected account details. |
| `05-DC01-Search-ADAccount-Locked.webp` | PowerShell account state showing `LockedOut : True`. |
| `06-WS01-Security-Log-Access-Denied-Before-Elevation.webp` | Initial access-denied result before reopening Event Viewer with elevated permissions. |
| `07-WS01-Event-4625-Failures.webp` | WS01 failed-logon event list around 05:38. |
| `08-DC01-Unlock-ADAccount.webp` | PowerShell unlock command. |
| `09-WS01-Whoami-Verification.webp` | Successful domain identity verification. |
| `10-DC01-Event-4776-Historical-Audit-Success.webp` | Historical Event ID 4776 record, Audit Success. |

## 12. Case Closure

| Field | Details |
|---|---|
| Case ID | AD-TS-001 |
| Incident | Active Directory user account lockout |
| Affected user | Kabelo Molefe (`kmolefe`) |
| Workstation | WS01 |
| Domain Controller | DC01 |
| Priority | High — single-user authentication outage |
| Resolution | Account unlocked using PowerShell |
| Verification | Successful domain sign-in; `whoami` returned `ad\kmolefe` |
| Service status | Restored |
| Root cause | User entered an incorrect password five times on WS01, reaching the configured lockout threshold |
| Case status | Resolved — root cause confirmed and access restored |

**End of Knowledge Base Article**
