# AD-003 — Active Directory Organizational Structure and User Provisioning Preparation

> **Document type:** Implementation milestone record  
> **Category:** Active Directory — Organizational Structure and Identity Administration  
> **Status:** Milestones 3.1 and 3.2 completed; user provisioning pending  
> **Environment:** UbuntuPay on-premises Active Directory lab  
> **Domain:** `ad.ubuntupay.test`  
> **Domain controller:** `DC01` (`192.168.10.10`)  
> **Implementation date:** 19 December 2026

---

## 1. Document Information

| Field | Details |
|---|---|
| Document ID | AD-003 |
| Title | Active Directory Organizational Structure and User Provisioning Preparation |
| Environment | UbuntuPay on-premises Active Directory lab |
| Domain | `ad.ubuntupay.test` |
| Domain controller | `DC01.ad.ubuntupay.test` (`192.168.10.10`) |
| Tools | Windows Server 2022, Active Directory PowerShell module, PowerShell, Notepad |
| Scope | Domain inspection, OU structure, password policy, employee dataset preparation and validation |
| Status | Milestones 3.1 and 3.2 completed; account provisioning pending |
| Implementation date | 19 December 2026 |

## 2. Implementation Objective

Prepare the UbuntuPay Active Directory environment for structured employee identity provisioning. The work covers confirmation of the AD domain, creation of a business-oriented OU hierarchy, review and update of the default domain password policy, preparation of a five-person fictional employee dataset, and validation of the dataset and its target OUs.

This article records only work completed and evidenced at this stage. No employee user accounts have yet been created.

## 3. Original Requirements

UbuntuPay is a fictional organization used for the lab. The directory design separates user accounts, computer objects, security groups and service accounts.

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

The OU hierarchy is intended to provide manageable administrative boundaries and a foundation for later policy and delegation work. The actual delegation model and Group Policy design remain future work.

## 4. Architecture and Configuration

### 4.1 Domain baseline

The Active Directory module was imported and the domain inspected:

```powershell
Import-Module ActiveDirectory
Get-ADDomain
```

The output confirmed:
- Domain DNS name and forest: `ad.ubuntupay.test`
- NetBIOS name: `AD`
- Domain functional level: `Windows2016Domain`
- PDC Emulator: `DC01.ad.ubuntupay.test`
- RID Master: `DC01.ad.ubuntupay.test`
- Infrastructure Master: `DC01.ad.ubuntupay.test`

### 4.2 OU distinguished names

The parent OU was created below `DC=ad,DC=ubuntupay,DC=test`. Departmental OUs were placed beneath `OU=Users,OU=UbuntuPay`, while `Workstations` and `Servers` were placed beneath `OU=Computers,OU=UbuntuPay`.

The creation commands used `-ProtectedFromAccidentalDeletion $true`. This protection is a safeguard against accidental deletion, not a substitute for directory backups or access control.

## 5. Implementation Activities

### 5.1 Create the UbuntuPay OU hierarchy

The parent OU was created with:

```powershell
New-ADOrganizationalUnit `
    -Name "UbuntuPay" `
    -Path "DC=ad,DC=ubuntupay,DC=test" `
    -ProtectedFromAccidentalDeletion $true
```

The child OUs were created using loops:

```powershell
$BaseOU = "OU=UbuntuPay,DC=ad,DC=ubuntupay,DC=test"

$OUs = @("Users", "Computers", "Security-Groups", "Service-Accounts")
foreach ($OU in $OUs) {
    New-ADOrganizationalUnit -Name $OU -Path $BaseOU `
        -ProtectedFromAccidentalDeletion $true
}

$Departments = @("Finance", "HR", "IT", "Sales")
foreach ($Department in $Departments) {
    New-ADOrganizationalUnit -Name $Department `
        -Path "OU=Users,$BaseOU" `
        -ProtectedFromAccidentalDeletion $true
}

$ComputerOUs = @("Workstations", "Servers")
foreach ($OU in $ComputerOUs) {
    New-ADOrganizationalUnit -Name $OU `
        -Path "OU=Computers,$BaseOU" `
        -ProtectedFromAccidentalDeletion $true
}
```

During implementation, initial attempts used an incorrect cmdlet spelling. PowerShell reported that `New-ADOrganizationalUnit` was not recognized. The spelling was corrected and the commands completed.

**Evidence:** See screenshots 02–04 below.

### 5.2 Validate the OU structure

The OU hierarchy was checked with:

```powershell
Get-ADOrganizationalUnit -Filter * `
    -SearchBase "OU=UbuntuPay,DC=ad,DC=ubuntupay,DC=test" |
    Select-Object Name, DistinguishedName
```

The departmental OUs were separately checked using a known base and one-level scope:

```powershell
Get-ADOrganizationalUnit `
    -SearchBase "OU=Users,OU=UbuntuPay,DC=ad,DC=ubuntupay,DC=test" `
    -SearchScope OneLevel `
    -Filter * |
    Select-Object Name, DistinguishedName
```

The query returned Finance, HR, IT and Sales at the expected distinguished-name paths.

### 5.3 Assess the default domain password policy

The original policy was inspected with:

```powershell
Get-ADDefaultDomainPasswordPolicy |
    Format-List MinPasswordLength, ComplexityEnabled,
                PasswordHistoryCount, MaxPasswordAge,
                MinPasswordAge, LockoutThreshold, LockoutDuration
```

The initial output showed:
- Minimum password length: 7
- Complexity: enabled
- Password history: 24
- Maximum password age: 42 days
- Minimum password age: unset/zero
- Lockout threshold: 0 (account lockout disabled by this policy)
- Lockout duration: 30 minutes

### 5.4 Update and verify the password policy

The lab policy was updated to use a 14-character minimum, complexity enabled, password history of 24, lockout threshold of five attempts, and 30-minute lockout and observation windows.

The initial attempt included an unsupported parameter and returned a parameter-binding error. The subsequent corrected command omitted that parameter and applied the settings:

```powershell
Set-ADDefaultDomainPasswordPolicy `
    -Identity "ad.ubuntupay.test" `
    -MinPasswordLength 14 `
    -ComplexityEnabled $true `
    -PasswordHistoryCount 24 `
    -LockoutThreshold 5 `
    -LockoutDuration (New-TimeSpan -Minutes 30) `
    -LockoutObservationWindow (New-TimeSpan -Minutes 30)
```

The final policy was verified with:

```powershell
Get-ADDefaultDomainPasswordPolicy | Format-List *
```

| Policy | Final observed value |
|---|---:|
| Password complexity | Enabled |
| Minimum password length | 14 |
| Password history | 24 |
| Maximum password age | 42 days |
| Minimum password age | 1 day |
| Lockout threshold | 5 attempts |
| Lockout duration | 30 minutes |
| Lockout observation window | 30 minutes |

The final output showed a one-day minimum password age, although the first policy snapshot showed no minimum age. The final observed value is recorded without assuming the cause of the difference.

**Security note:** These are lab choices, not universal production defaults. Account lockout thresholds should be risk-assessed because malicious users can intentionally lock out accounts. Production password and authentication policy should follow organizational security standards.

### 5.5 Prepare the employee dataset

A PowerShell source file was prepared and saved as:

```text
C:\Scripts\employeedataset.ps1
```

It contains five fictional employees and these attributes:
- `FirstName`
- `LastName`
- `Username`
- `Department`
- `JobTitle`

| First name | Last name | Username | Department | Job title |
|---|---|---|---|---|
| Larisa | Mkhithi | `lmkhithi` | Finance | Finance Manager |
| Lerato | Nkosi | `lnkosi` | HR | HR Officer |
| James | Dutoit | `jdutoit` | IT | Systems Administrator |
| Nomsa | Khumalo | `nkhumalo` | Sales | Sales Representative |
| Kabelo | Molefe | `kmolefe` | IT | IT Support Engineer |

The employee identities are fictional. No passwords are stored in the dataset.

### 5.6 Establish the scripts directory and load the dataset

The `C:\Scripts` directory was created and the dataset file was confirmed in the directory. The source file was loaded into the session:

```powershell
. .\employeedataset.ps1
```

The first `Format-Table` attempt showed headings without values because the dataset records were hashtables rather than ordinary objects exposing the keys as properties in that pipeline.

The records were inspected and normalized:

```powershell
$EmployeeObjects = @(
    $Employees | ForEach-Object {
        [PSCustomObject]$_
    }
)
```

After conversion, all five records displayed their expected properties.

### 5.7 Validate the dataset and destination OUs

The preparation work included checks for duplicate usernames and missing required attributes. Initial commands exposed incorrect property access against hashtables, a missing variable reference and an incorrectly constructed AD filter. These were reviewed and corrected.

The departmental OU query then returned the four expected destinations: Finance, HR, IT and Sales.

The evidence supports dataset loading, normalization and department OU discovery. The screenshots do not show a completed `New-ADUser` run.

**Evidence:** Screenshots 08–17 below.

## 6. Validation and Results

| Validation item | Result |
|---|---|
| Domain and forest confirmed | Passed — `ad.ubuntupay.test` |
| Domain controller role owners inspected | Passed — DC01 |
| UbuntuPay OU hierarchy created | Passed |
| Departmental OUs | Passed — Finance, HR, IT, Sales |
| Computer OUs | Passed — Workstations, Servers |
| Security-Groups and Service-Accounts OUs | Passed |
| Accidental-deletion protection requested | Included in OU creation commands |
| Domain password policy updated | Passed |
| Lockout observation window | Verified — 30 minutes |
| Employee dataset saved | Passed — `C:\Scripts\employeedataset.ps1` |
| Employee records loaded | Passed — 5 |
| Hashtable normalization | Passed |
| Departmental OU lookup | Passed — four OUs returned |
| AD user account provisioning | Not performed in this milestone |

## 7. Challenges and Lessons Learned

### 7.1 Active Directory cmdlet spelling

Initial OU creation attempts used an incorrect cmdlet spelling. The valid cmdlet is `New-ADOrganizationalUnit`.

**Lesson:** Use `Get-Command` and `Get-Help` to verify AD cmdlet names and syntax.

### 7.2 Unsupported password-policy parameter

The first policy update returned a parameter-binding error. The command was corrected by removing the unsupported parameter and the resulting policy was read back for verification.

**Lesson:** Check the installed module's parameter support and always validate changes after making them.

### 7.3 Hashtable property access

The source dataset used hashtables. The initial property-based grouping did not read hashtable keys as expected. Converting records to `[PSCustomObject]` fixed property-based display and validation.

**Lesson:** Understand the input data type before using pipeline property operations.

### 7.4 OU query construction

A missing `$` variable prefix and malformed filter caused lookup errors. A search scoped to the known Users OU and `-SearchScope OneLevel` returned the expected departments.

**Lesson:** Use a narrow search base when validating a known part of the directory; avoid unnecessary dynamic filters when a simple scoped query is sufficient.

## 8. Security Considerations and Outstanding Work

- Only fictional employee records are used. Do not publish real employee personal data.
- No passwords are included in the source dataset.
- Temporary passwords should be unique per account, generated during provisioning and handled securely. Do not write plaintext passwords to logs or GitHub.
- The password and lockout values are lab settings and should be risk-assessed before use in production.
- The five-attempt lockout can be abused to cause denial of service; assess the balance between password-guessing protection and user availability.
- The final policy output showed a one-day minimum password age and 42-day maximum password age. Review the policy as a whole against the intended security standard.
- OU protection is an accidental-deletion safeguard, not an access-control or backup mechanism.
- User accounts, departmental security groups, group membership, delegated permissions and Group Policy links remain outstanding.
- No standard-user authentication test has been performed as part of this preparation milestone.

### Next milestone — 3.3: Automated Active Directory User Provisioning

The next implementation stage will develop a controlled PowerShell provisioning process with input validation, duplicate checks against AD, OU existence checks, unique temporary passwords, `New-ADUser` creation, change-at-first-logon configuration, non-sensitive logging and a preview/WhatIf stage before directory changes.

## 9. Final Outcome

The UbuntuPay AD environment now has a validated OU structure, an updated default domain password and lockout policy, and a prepared five-person employee dataset. The four departmental OUs were confirmed at the expected location. The data was loaded and normalized into PowerShell custom objects for subsequent validation and account provisioning.

**This milestone ends before user creation.** Bulk user provisioning and account validation remain the next implementation stage.

## 10. Related Documentation

### Repository documentation
- [Active Directory knowledge-base index](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/blob/main/04-Active-Directory/README.md)
- [AD-002 — Windows Server 2022 Domain Controller Deployment](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/blob/main/04-Active-Directory/00-Deployment/AD-002-Windows-Server-2022-Domain-Controller-Deployment/AD-002-Windows-Server-2022-Domain-Controller-Deployment.md)
- [WS-001 — Windows 11 Workstation Deployment and Domain Join](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/blob/main/04-Active-Directory/01-Workstations/WS-001-Windows-11-Workstation-Deployment/WS-001-Windows-11-Workstation-Deployment.md)

### Microsoft Learn
- [New-ADOrganizationalUnit](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adorganizationalunit)
- [Get-ADDefaultDomainPasswordPolicy](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-addefaultdomainpasswordpolicy)
- [Set-ADDefaultDomainPasswordPolicy](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-addefaultdomainpasswordpolicy)
- [New-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-aduser)

## 11. Evidence

All screenshots are stored in the adjacent `images/` directory and embedded inline below. Relative paths are used so GitHub renders the evidence when the folder is committed.

```text
04-Active-Directory/
└── 02-User-Management/
    └── AD-003-Organizational-Structure-and-User-Provisioning-Preparation/
        ├── AD-003-Organizational-Structure-and-User-Provisioning-Preparation.md
        └── images/
```

### Screenshot evidence index

**01. Domain baseline**  
Get-ADDomain confirmed ad.ubuntupay.test and DC01 as the domain role owner.  
![Domain baseline](images/01-domain-and-forest-baseline.webp)

**02. OU command troubleshooting**  
Initial OU creation attempts showed cmdlet-name and spelling errors.  
![OU command troubleshooting](images/02-parent-ou-command-typo-troubleshooting.png)

**03. OU creation commands**  
The corrected parent UbuntuPay OU and child OU creation commands.  
![OU creation commands](images/03-parent-ou-and-child-ou-creation.png)

**04. OU hierarchy validation**  
The OU query returned the UbuntuPay hierarchy and distinguished names.  
![OU hierarchy validation](images/04-ou-hierarchy-validation.webp)

**05. Initial password policy**  
The original default domain password policy before changes.  
![Initial password policy](images/05-initial-domain-password-policy.webp)

**06. Password policy command correction**  
The first policy update had an unsupported parameter; a corrected command followed.  
![Password policy command correction](images/06-password-policy-update-and-parameter-error.webp)

**07. Final password policy**  
The full policy output confirmed the new minimum length, complexity, history and lockout settings.  
![Final password policy](images/07-password-policy-full-validation.png)

**08. Employee dataset preparation**  
Five fictional employee records were prepared with name, username, department and job title fields.  
![Employee dataset preparation](images/08-employee-dataset-preparation.webp)

**09. Scripts directory**  
C:\Scripts was created and employeedataset.ps1 was saved there.  
![Scripts directory](images/09-scripts-directory-and-dataset-file.webp)

**10. Dataset content**  
The employee dataset contents were reviewed in Notepad.  
![Dataset content](images/10-employee-dataset-content-review.webp)

**11. Dataset import**  
The source array loaded with five records; the initial Format-Table did not render hashtable keys as properties.  
![Dataset import](images/11-dataset-import-and-initial-empty-format-table.webp)

**12. Hashtable normalization**  
Hashtable entries were inspected and normalized into PSCustomObject records.  
![Hashtable normalization](images/12-hashtable-inspection-and-object-conversion.webp)

**13. Initial validation errors**  
Initial duplicate-check and OU lookup attempts exposed property-access and syntax errors.  
![Initial validation errors](images/13-initial-validation-command-errors.webp)

**14. Validation correction**  
The normalized objects were used for duplicate and missing-field checks; the OU query syntax was corrected.  
![Validation correction](images/14-duplicate-and-missing-field-validation-correction.webp)

**15. OU validation results**  
The departmental OU search returned the required departments.  
![OU validation results](images/15-employee-object-and-ou-validation-results.webp)

**16. Department OU results**  
Finance, HR, IT and Sales were returned beneath the Users OU.  
![Department OU results](images/16-department-ou-validation-results.webp)

**17. Preparation checkpoint**  
The screenshots capture preparation and validation only; user accounts have not been created.  
![Preparation checkpoint](images/17-dataset-and-ou-validation-checkpoint.webp)

