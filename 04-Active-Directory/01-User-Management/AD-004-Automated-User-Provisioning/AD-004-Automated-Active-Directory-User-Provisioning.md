# AD-004 — Automated Active Directory User Provisioning

> **Document type:** Implementation and operational case study  
> **Category:** Active Directory — User Management and PowerShell Automation  
> **Environment:** UbuntuPay on-premises Active Directory lab  
> **Domain:** `ad.ubuntupay.test`  
> **Domain controller:** `DC01` (`192.168.10.10`)  
> **Workstation:** `WS01` (`192.168.10.20`)  
> **Implementation date:** 19 December 2026  
> **Status:** User provisioning executed; account attributes verified; interactive first-logon test not yet completed

---

## 1. Document Information

| Field | Details |
|---|---|
| Document ID | AD-004 |
| Title | Automated Active Directory User Provisioning |
| Environment | UbuntuPay on-premises Active Directory lab |
| Domain | `ad.ubuntupay.test` |
| Domain controller | `DC01.ad.ubuntupay.test` (`192.168.10.10`) |
| Management host | `DC01` / Windows Server 2022 PowerShell |
| Tools | Windows Server 2022, Active Directory PowerShell module, PowerShell, Notepad |
| Dataset | `C:\Scripts\employeedataset.ps1` |
| Provisioning script | `C:\Scripts\New-UbuntuPayUsers.ps1` |
| Log file | `C:\Scripts\Logs\UserProvisioning.log` |
| Scope | OU preparation, password policy, dataset validation, bulk user provisioning and directory verification |
| Implementation date | 19 December 2026 |

## 2. Implementation Objective

Build and validate a practical Active Directory user onboarding workflow for the fictional UbuntuPay organization. The workflow prepares a department-based OU structure, validates a small employee dataset, checks for existing accounts, generates temporary credentials in memory, creates AD user accounts in their intended OUs, and records non-secret execution events.

This case study captures the implementation and the troubleshooting encountered. It distinguishes confirmed outcomes from items that still require interactive testing. In particular, account creation and the `pwdLastSet` state were verified, but a successful employee interactive first sign-in and password-change session have not yet been demonstrated.

## 3. Original Requirements

The requested directory structure was:

```text
ad.ubuntupay.test
└── UbuntuPay
    ├── Users
    │   ├── Finance
    │   ├── HR
    │   ├── IT
    │   └── Sales
    ├── Computers
    │   ├── Workstations
    │   └── Servers
    ├── Security-Groups
    └── Service-Accounts
```

The onboarding dataset contains fictional employees with first name, last name, username, department and job title. Each user should be placed in the OU matching their department. The provisioning workflow must avoid creating accounts that already exist, assign a generated temporary password, require a password change at next logon, and write operational events without recording passwords.

## 4. Architecture and Configuration

### 4.1 Domain and OU layout

- AD DNS domain: `ad.ubuntupay.test`
- NetBIOS domain: `AD`
- Domain controller: `DC01` — `192.168.10.10`
- Workstation: `WS01` — `192.168.10.20`
- Parent OU: `OU=UbuntuPay,DC=ad,DC=ubuntupay,DC=test`
- User base: `OU=Users,OU=UbuntuPay,DC=ad,DC=ubuntupay,DC=test`

The four departmental OUs were verified before provisioning: Finance, HR, IT and Sales. This OU and dataset preparation is documented in [AD-003 — Organizational Structure and User Provisioning Preparation](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/tree/main/04-Active-Directory/01-User-Management/AD-003-Organizational-Structure-and-User-Provisioning-Preparation).

### 4.2 Employee dataset

The source file is `C:\Scripts\employeedataset.ps1`. It contains five fictional records:

| First name | Last name | Username | Department | Job title |
|---|---|---|---|---|
| Larisa | Mkhithi | `lmkhithi` | Finance | Finance Manager |
| Lerato | Nkosi | `lnkosi` | HR | HR Officer |
| James | Dutoit | `jdutoit` | IT | Systems Administrator |
| Nomsa | Khumalo | `nkhumalo` | Sales | Sales Representative |
| Kabelo | Molefe | `kmolefe` | IT | IT Support Engineer |

These are fictional lab identities. No real employee data should be committed to a public repository.

### 4.3 Password policy recorded in the lab

The domain policy was inspected and updated during the preparation work. The final observed values were:

| Policy | Observed value |
|---|---:|
| Password complexity | Enabled |
| Minimum password length | 14 |
| Password history | 24 |
| Maximum password age | 42 days |
| Minimum password age | 1 day |
| Lockout threshold | 5 attempts |
| Lockout duration | 30 minutes |
| Lockout observation window | 30 minutes |

These values document the lab configuration only. They are not presented as universal production recommendations. In production, password policy, lockout behaviour, risk of denial-of-service lockouts, and current organizational standards must be assessed together.

## 5. Implementation Activities

### 5.1 Prepare the provisioning script and logging location

The provisioning script was created at:

```text
C:\Scripts\New-UbuntuPayUsers.ps1
```

The initial script imported the Active Directory module, defined the domain and base OU, pointed to the employee dataset, created `C:\Scripts\Logs` when required, and defined a `Write-Log` function. The log file was:

```text
C:\Scripts\Logs\UserProvisioning.log
```

The first execution confirmed that the script initialized, identified `ad.ubuntupay.test`, loaded five employee records and created the log file. The initial log contained initialization details and the employee count, not passwords.

**Evidence 01 — Active Directory module and early OU troubleshooting.** The screenshot includes confirmation that `New-ADUser` is available and earlier OU query attempts with the corrected command output.

![AD module and OU troubleshooting](images/01-active-directory-module-and-early-ou-troubleshooting.webp)

**Evidence 02 — Corrected OU validation.** The corrected loop returned Finance, HR, IT and Sales with their distinguished names.

![Corrected OU validation](images/02-corrected-ou-validation.webp)

**Evidence 03 — Provisioning script created.** The empty `New-UbuntuPayUsers.ps1` file was created and opened in Notepad before implementation.

![Provisioning script created](images/03-provisioning-script-created.webp)

**Evidence 04 — Scripts directory inventory.** The dataset and provisioning script were present under `C:\Scripts`.

![Scripts directory inventory](images/04-scripts-directory-inventory.webp)

**Evidence 05 — Initial script execution and log directory.** The script loaded the employee dataset and created the Logs directory and log file.

![Initial script execution](images/05-initial-script-execution-and-log-directory.webp)

**Evidence 06 — Initial provisioning log.** The log recorded process initialization, domain identification and five loaded employee records.

![Initial provisioning log](images/06-provisioning-log-initialization.webp)

### 5.2 Load and normalize the employee dataset

The dataset was dot-sourced by the script:

```powershell
. $DatasetPath
```

The source records were hashtables. They were normalized into objects so that the remaining pipeline and property-based operations could consistently access fields:

```powershell
$EmployeeObjects = @(
    $Employees | ForEach-Object {
        [PSCustomObject]$_
    }
)
```

The five records displayed correctly after normalization. An earlier interactive table initially showed column headings without values because the hashtable entries were being treated as objects without the expected directly accessible properties. Converting them to `[PSCustomObject]` resolved that issue.

**Evidence 07 — Dataset load and first OU mapping run.** Five employee records displayed and the first mapping activity was logged.

![Dataset and first OU mapping run](images/07-dataset-load-and-first-ou-mapping-run.webp)

### 5.3 Map employees to departmental OUs

The script defined an explicit department-to-OU mapping. Each destination OU was checked using `Get-ADOrganizationalUnit -Identity` before being attached to the corresponding employee object as `TargetOU`.

The mapping logic used the following distinguished-name pattern:

```powershell
$DepartmentOUs = @{
    "Finance" = "OU=Finance,OU=Users,$BaseOU"
    "HR"      = "OU=HR,OU=Users,$BaseOU"
    "IT"      = "OU=IT,OU=Users,$BaseOU"
    "Sales"   = "OU=Sales,OU=Users,$BaseOU"
}
```

The first display of `$EmployeeObjects` in the interactive console showed an empty `TargetOU` column. This was because the script had been run in a child scope using `.&nbsp;\New-UbuntuPayUsers.ps1`; the interactive session's object variable was not the in-script object state. Running the script dot-sourced (`. .\New-UbuntuPayUsers.ps1`) exposed the script-created variables in the current scope for verification. The subsequent output displayed the expected full distinguished names for all five employees.

**Evidence 08 — Initial interactive object state.** The table displayed no `TargetOU` values in the separate interactive session.

![Initial object state](images/08-ou-mapping-initial-empty-session-object.webp)

**Evidence 09 — Verified OU mapping.** Dot-sourcing the script and inspecting the current object collection displayed the complete target OU distinguished names for all five records.

![OU mapping verified](images/09-ou-mapping-validated-with-distinguished-names.webp)

### 5.4 Detect duplicate accounts

The duplicate check queried AD for each employee's `SamAccountName` under the UbuntuPay base OU. The result was stored in an `AccountExists` property on each employee object.

```powershell
$ExistingUser = Get-ADUser `
    -Filter "SamAccountName -eq '$($Employee.Username)'" `
    -SearchBase $BaseOU `
    -SearchScope Subtree `
    -ErrorAction Stop
```

The output reported all five usernames as available for creation and `AccountExists = False` for each. This check was scoped to the UbuntuPay OU subtree, not the entire AD domain. A production script should generally check for collisions across the whole domain (including UPN collisions) and validate/escape filter input before using it in an AD filter expression.

**Evidence 10 — Duplicate detection logic.** The relevant duplicate-detection block was visible in Notepad.

![Duplicate detection code](images/10-duplicate-detection-script-section.webp)

**Evidence 11 — Duplicate detection results.** The execution log showed all five accounts as available and the verification table showed `AccountExists = False` for each.

![Duplicate detection results](images/11-duplicate-account-detection-results.webp)

### 5.5 Generate temporary passwords

The script generated a temporary password for each record not already found in AD, converted it to a `SecureString`, and attached it to the in-memory employee object as `TemporaryPassword`. The output and log recorded only that generation took place; plaintext values were not displayed or written to the log.

The implementation used the .NET `System.Web.Security.Membership::GeneratePassword()` method. This method is suitable as a lab demonstration, but it should not be represented as a fully audited password-generation component. For production use, prefer a generator based directly on a cryptographically secure random number generator, with explicit enforcement of the organization's password composition and length requirements. Avoid treating `SecureString` as a complete secrets-management boundary: it does not protect a password once converted to plaintext for delivery or from a compromised process.

**Evidence 12 — Temporary password generation.** Five records were processed and the status check showed `PasswordGenerated = True`; password values were not exposed in the screenshot.

![Temporary password generation](images/12-temporary-password-generation-results.webp)

### 5.6 Create Active Directory user accounts

The script used `New-ADUser` to create the user objects in their mapped OUs. The configured fields included name, given name, surname, display name, `SamAccountName`, UPN, department, title, target OU, account password, enabled state and `ChangePasswordAtLogon = $true`.

The command's key parameters were:

```powershell
New-ADUser `
    -Name "$($Employee.FirstName) $($Employee.LastName)" `
    -GivenName $Employee.FirstName `
    -Surname $Employee.LastName `
    -DisplayName "$($Employee.FirstName) $($Employee.LastName)" `
    -SamAccountName $Employee.Username `
    -UserPrincipalName "$($Employee.Username)@$DomainName" `
    -Department $Employee.Department `
    -Title $Employee.JobTitle `
    -Path $Employee.TargetOU `
    -AccountPassword $Employee.TemporaryPassword `
    -Enabled $true `
    -ChangePasswordAtLogon $true `
    -ErrorAction Stop
```

The script logged successful creation for all five usernames and set `AccountCreated = True` in the run's employee objects.

**Evidence 13 — Five accounts created.** The execution output recorded success for all five accounts and showed `AccountCreated = True` for each.

![Five AD accounts created](images/13-five-ad-accounts-created-successfully.webp)

### 5.7 Verify user attributes and password-change state

An initial `Get-ADUser` query requested `ChangePasswordAtLogon` as though it were a returned AD property. The cmdlet rejected the property name. This is a configuration parameter used by `New-ADUser`/`Set-ADUser`, not a standard property to request from `Get-ADUser` in that way.

The verification query was corrected to retrieve `Department`, `Title`, `Enabled`, `PasswordLastSet` and the underlying `pwdLastSet` attribute. It returned all five users with the expected departments and job titles, `Enabled = True`, and `pwdLastSet = 0`.

In AD, `pwdLastSet = 0` is the underlying state that indicates the account is configured to require a password change at next logon. This provides evidence of the configured state, but does not prove that a user can complete an interactive sign-in or password change.

**Evidence 14 — Initial verification query error.** The first `Get-ADUser` query failed because it requested an unsupported property.

![Initial Get-ADUser verification error](images/14-initial-get-aduser-property-verification-error.webp)

**Evidence 15 — Corrected attribute verification.** The corrected query returned five accounts, the intended department and title attributes, enabled state, and `pwdLastSet = 0` for every account.

![Corrected account attribute verification](images/15-user-account-attributes-and-pwdlastset-verification.webp)

### 5.8 Troubleshoot the final formatted verification command

A follow-up attempt was made to render a calculated Boolean column named `MustChangePasswordAtNextLogon`. The first attempt left PowerShell at the continuation prompt (`>>`), indicating an incomplete expression. Subsequent pasted commands produced parser errors because the calculated-property / script-block expression was malformed during entry.

A simple `Get-Date` command executed normally, confirming that the PowerShell session itself remained responsive. The user elected to retain the previous, working `Get-ADUser` output rather than spend additional time formatting the Boolean column.

The earlier verification of `pwdLastSet = 0` remains the accepted evidence. No further changes to the AD accounts were made as part of this formatting troubleshooting.

**Evidence 16 — Initial password-change verification command.** The first expression was entered and PowerShell displayed the continuation prompt.

![Initial verification command](images/16-password-change-check-command-entry.webp)

**Evidence 17 — Continuation prompt.** PowerShell was waiting for the incomplete command to be completed.

![Continuation prompt](images/17-powershell-continuation-prompt-during-verification.webp)

**Evidence 18 — Malformed calculated-property output.** The command executed but displayed the unevaluated expression in the result column.

![Unevaluated expression output](images/18-first-password-change-check-expression-output.webp)

**Evidence 19 — Final syntax errors.** A later attempt generated parser errors. The already successful `pwdLastSet` verification was retained instead.

![Final verification syntax errors](images/19-final-verification-command-syntax-errors.webp)

## 6. Validation and Results

| Validation | Result | Evidence / notes |
|---|---|---|
| Active Directory PowerShell module available | Passed | `New-ADUser` command resolved |
| Employee dataset loaded | Passed | Five fictional records |
| Hashtable data normalized | Passed | `[PSCustomObject]` conversion |
| Four department OUs validated | Passed | Finance, HR, IT and Sales |
| Employee-to-OU mapping attached to objects | Passed | Full distinguished names displayed after dot-sourcing |
| Duplicate check under UbuntuPay subtree | Passed | Five accounts reported available |
| Temporary password generation | Passed in lab run | Five password objects generated in memory; values not logged |
| AD user creation | Passed | Five success log entries and `AccountCreated = True` |
| Department and title attributes | Passed | Returned by `Get-ADUser` |
| Accounts enabled | Passed | All five showed `Enabled = True` |
| Password-change-at-next-logon state | Passed at AD attribute level | All five showed `pwdLastSet = 0` |
| Interactive first sign-in and password change | Not yet tested | Must be demonstrated separately |
| Secure temporary password delivery | Outstanding | No operational delivery mechanism implemented |
| Full-domain duplicate / UPN collision handling | Outstanding enhancement | Current duplicate search is scoped under UbuntuPay |
| Formal `-WhatIf` / preview run | Not evidenced | Earlier plan identified this as a desired control; current script implementation did not demonstrate it |

## 7. Challenges and Lessons Learned

### 7.1 PowerShell variable reference

An earlier OU lookup failed because a variable reference omitted its `$` prefix. Correcting the reference allowed the loop to iterate over the department array.

**Lesson:** Validate variable names and use short test expressions before embedding loops in a longer script.

### 7.2 Hashtable versus object properties

The source data was hashtable-based. Converting records to `[PSCustomObject]` allowed predictable property access and formatted output.

**Lesson:** Confirm the source data type before using object-property syntax in PowerShell pipelines.

### 7.3 PowerShell execution scope

Executing the script with `.&nbsp;\New-UbuntuPayUsers.ps1` (dot plus invocation) did not persist its variables into the caller's session. Dot-sourcing with `. .\New-UbuntuPayUsers.ps1` made script variables available in the current scope for inspection.

**Lesson:** Understand the distinction between invoking a script in its own scope and dot-sourcing it into the current scope. For repeatable automation, prefer returning structured results from functions rather than depending on interactive session variables.

### 7.4 AD cmdlet property versus parameter

`ChangePasswordAtLogon` was incorrectly requested as a `Get-ADUser` property. The corrected verification used the underlying `pwdLastSet` AD attribute.

**Lesson:** Distinguish cmdlet input parameters from attributes returned by directory queries. Verify state from the directory rather than assuming that a successful cmdlet call proves the intended outcome.

### 7.5 Calculated-property syntax and continuation prompt

The attempt to create a formatted Boolean property was malformed, causing a continuation prompt and then parser errors.

**Lesson:** Use a short, independently tested `ForEach-Object` block or assign values to variables in a script block before building calculated properties into a long pipeline. Do not mistake a formatting failure for an AD provisioning failure.

## 8. Security Considerations and Outstanding Work

- The employee identities are fictional and should remain so in public portfolio material.
- Temporary passwords were not written to the provisioning log or shown in the captured output.
- The current lab script uses a temporary password generator and `SecureString` conversion. For a production-grade version, implement explicit cryptographic random generation, password policy validation, secure secret delivery, and secret lifetime management.
- Do not store generated passwords in the public repository, screenshots, shell history, transcripts or plaintext files.
- The current duplicate lookup is scoped beneath the UbuntuPay base OU. A production-grade process should check the complete domain for `SamAccountName` and UPN collisions and handle filter escaping safely.
- The script must be made idempotent and should distinguish `Created`, `Skipped`, `Failed` and `NeedsReview` outcomes. A second run should not generate passwords for or modify existing accounts.
- Implement and demonstrate a true preview mode before production changes. `SupportsShouldProcess` in a script declaration alone is not proof that every AD change is protected by `ShouldProcess`; each write operation must be guarded.
- Verify OU placement independently by querying each created user and comparing its `DistinguishedName` to the expected target OU.
- Test first sign-in and forced password change on WS01 using a dedicated lab user, then verify the resulting `pwdLastSet` value is no longer zero.
- Establish a secure one-time credential delivery mechanism. Do not use email or public documentation for temporary passwords.
- The configured account lockout policy is a lab choice and should be reviewed against the organization's operational and security requirements before production use.

## 9. Final Outcome

The UbuntuPay bulk provisioning exercise successfully created five enabled Active Directory user accounts from the fictional employee dataset. Department and job title attributes were verified. The accounts were created with the configured temporary-password and change-at-next-logon settings, and all five returned `pwdLastSet = 0` in the corrected AD query.

The implementation demonstrated dataset normalization, OU mapping, duplicate detection, temporary password generation, bulk `New-ADUser` execution, non-secret logging and directory-side validation. Interactive first-logon testing, secure credential handoff, broader collision checking, preview-mode validation and production-hardening improvements remain outstanding.

## 10. Related Documentation

### Repository documentation
- [Active Directory knowledge-base index](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/blob/main/04-Active-Directory/README.md)
- [AD-002 — Windows Server 2022 Domain Controller Deployment](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/blob/main/04-Active-Directory/00-Deployment/AD-002-Windows-Server-2022-Domain-Controller-Deployment/AD-002-Windows-Server-2022-Domain-Controller-Deployment.md)
- [AD-003 — Organizational Structure and User Provisioning Preparation (previous implementation record)](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/tree/main/04-Active-Directory/01-User-Management/AD-003-Organizational-Structure-and-User-Provisioning-Preparation)

### Microsoft Learn
- [New-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-aduser)
- [Get-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduser)
- [Get-ADOrganizationalUnit](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adorganizationalunit)
- [Get-ADDefaultDomainPasswordPolicy](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-addefaultdomainpasswordpolicy)
- [Set-ADDefaultDomainPasswordPolicy](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-addefaultdomainpasswordpolicy)
- [PowerShell about_Scopes](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_scopes)

## 11. Evidence

Screenshots are embedded immediately after the activities they support. Image files are stored in the adjacent `images/` directory and referenced using relative Markdown paths so they render inline on GitHub.
