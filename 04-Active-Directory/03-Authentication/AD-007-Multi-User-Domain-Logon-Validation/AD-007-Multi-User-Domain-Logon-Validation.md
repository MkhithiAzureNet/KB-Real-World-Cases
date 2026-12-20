# AD-007 — Multi-User Domain Logon Validation

> **Document type:** Implementation and validation case study  
> **Category:** Active Directory — Authentication  
> **Environment:** UbuntuPay on-premises Active Directory lab  
> **Domain:** `ad.ubuntupay.test`  
> **Domain controller:** `DC01` — `10.77.77.10`  
> **Workstation:** `WS01` — `10.77.77.20`  
> **Implementation date:** 20 December 2026  
> **Status:** All five provisioned employee accounts successfully signed in to WS01; per-user logon-server and Kerberos evidence is recorded only where captured.

---

## 1. Document Information

| Field | Details |
|---|---|
| Document ID | AD-007 |
| Title | Multi-User Domain Logon Validation |
| Project | UbuntuPay Active Directory lab |
| Category | Active Directory — Authentication |
| Domain | `ad.ubuntupay.test` |
| NetBIOS domain | `AD` |
| Domain controller / DNS server | `DC01` — `10.77.77.10` |
| Domain-joined workstation | `WS01` — `10.77.77.20` |
| Lab subnet | `10.77.77.0/24` |
| Hypervisor | Microsoft Hyper-V |
| Virtual switch | `AD` (Internal) |
| Network design | Hyper-V internal network with Windows NAT; see NET-001 |
| Validation tools | Windows sign-in, Windows PowerShell, `whoami`, `$env:LOGONSERVER` |
| Related provisioning record | AD-004 — Automated Active Directory User Provisioning |
| Related first-logon record | AD-005 — First-Logon Authentication and Kerberos Validation |

## 2. Implementation Objective

Validate that all five fictional employee accounts created by the UbuntuPay automated provisioning workflow can authenticate interactively to the domain-joined Windows workstation, `WS01`.

The validation was carried out after the lab network migration to the dedicated `10.77.77.0/24` subnet. The existing domain, user accounts, OUs, and workstation domain membership were retained during that migration.

The detailed first-logon password-change process and Kerberos ticket inspection for the primary test user, `AD\lmkhithi`, are documented in AD-005. This record extends the sign-in coverage to the remaining four employee accounts.

## 3. Environment and User Scope

### 3.1 Lab network

| Component | Configuration |
|---|---|
| Domain | `ad.ubuntupay.test` |
| NetBIOS name | `AD` |
| DC01 | `10.77.77.10/24` |
| WS01 | `10.77.77.20/24` |
| Default gateway | `10.77.77.1` |
| WS01 preferred DNS | `10.77.77.10` |
| Hyper-V lab subnet | `10.77.77.0/24` |

The dedicated Hyper-V Internal switch and NAT configuration are described in [NET-001 — Hyper-V Lab Network Isolation and NAT Configuration](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/tree/main/03-Networking/07-Hyper-V-Lab-Networking/NET-001-Hyper-V-Lab-Network-Isolation-and-NAT-Configuration).

### 3.2 Provisioned employee accounts

The five test identities came from the fictional employee dataset used by AD-004.

| Employee | Department | SamAccountName | Expected domain identity |
|---|---|---|---|
| Larisa Mkhithi | Finance | `lmkhithi` | `ad\lmkhithi` |
| Lerato Nkosi | HR | `lnkosi` | `ad\lnkosi` |
| James Dutoit | IT | `jdutoit` | `ad\jdutoit` |
| Nomsa Khumalo | Sales | `nkhumalo` | `ad\nkhumalo` |
| Kabelo Molefe | IT | `kmolefe` | `ad\kmolefe` |

These are fictional lab identities and should remain fictional in public portfolio material.

## 4. Validation Procedure

Each user was tested from the WS01 Windows sign-in screen using the domain identity format:

```text
AD\<SamAccountName>
```

The account's valid lab credential was supplied at sign-in. Where a temporary password was reset for testing, the administrator used the Active Directory password-reset workflow and required a password change at next logon. Password values are deliberately excluded from this document and its screenshots.

After the user signed in, PowerShell was opened in that user's session and the following command was run:

```powershell
whoami
```

This command reports the security principal associated with the current Windows session.

For Lerato Nkosi, the logon-server variable was also checked:

```powershell
$env:LOGONSERVER
```

It returned `\\DC01`. The equivalent check for Larisa Mkhithi is recorded in AD-005.

## 5. Implementation and Evidence

### 5.1 Larisa Mkhithi — Finance

Larisa's first-logon password-change flow, successful domain sign-in, `\\DC01` logon-server result, password timestamp verification, and Kerberos TGT / LDAP service-ticket inspection are documented in [AD-005 — First-Logon Authentication and Kerberos Validation](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/tree/main/04-Active-Directory/03-Authentication/AD-005-First-Logon-and-Kerberos-Authentication-Validation).

The captured `whoami` result was:

```text
ad\lmkhithi
```

### 5.2 Lerato Nkosi — HR

WS01 successfully opened a session for `AD\lnkosi`. The captured PowerShell output showed:

```text
whoami
ad\lnkosi

$env:LOGONSERVER
\\DC01
```

This provides both domain-identity evidence and an explicit logon-server result for this session.

![Lerato Nkosi domain identity and logon server verification](images/01-lerato-nkosi-domain-logon-verification.webp)

### 5.3 James Dutoit — IT

WS01 successfully opened a session for `AD\jdutoit`. The captured `whoami` result was:

```text
ad\jdutoit
```

![James Dutoit domain identity verification](images/02-james-dutoit-domain-logon-verification.webp)

### 5.4 Nomsa Khumalo — Sales

WS01 successfully opened a session for `AD\nkhumalo`. The captured `whoami` result was:

```text
ad\nkhumalo
```

![Nomsa Khumalo domain identity verification](images/03-nomsa-khumalo-domain-logon-verification.webp)

### 5.5 Kabelo Molefe — IT

WS01 successfully opened a session for `AD\kmolefe`. The captured `whoami` result was:

```text
ad\kmolefe
```

![Kabelo Molefe domain identity verification](images/04-kabelo-molefe-domain-logon-verification.webp)

## 6. Validation Results

| Validation | Result | Evidence / notes |
|---|---|---|
| Larisa Mkhithi (`lmkhithi`) domain sign-in | Passed | `whoami` and `\\DC01` logon-server evidence in AD-005 |
| Lerato Nkosi (`lnkosi`) domain sign-in | Passed | `whoami` returned `ad\lnkosi` |
| Lerato Nkosi logon-server identification | Passed | `$env:LOGONSERVER` returned `\\DC01` |
| James Dutoit (`jdutoit`) domain sign-in | Passed | `whoami` returned `ad\jdutoit` |
| Nomsa Khumalo (`nkhumalo`) domain sign-in | Passed | `whoami` returned `ad\nkhumalo` |
| Kabelo Molefe (`kmolefe`) domain sign-in | Passed | `whoami` returned `ad\kmolefe` |
| Total provisioned accounts successfully signed in | Passed | 5 of 5 accounts |
| Sign-in against the migrated lab network | Passed | WS01 and DC01 operate on `10.77.77.0/24`; see NET-001 |

## 7. Security Considerations and Validation Limitations

- The five employee identities are fictional lab records.
- No password values are included in the document or screenshots.
- Temporary passwords must be delivered through an approved secure process in a production environment. Public documentation, screenshots, shell history, and ordinary text files are not suitable credential-delivery channels.
- `whoami` confirms the identity associated with the current session. It does not, by itself, prove access to file shares, applications, mapped drives, or other resources.
- The `\\DC01` logon-server result was captured for Larisa in AD-005 and for Lerato in this validation. The screenshots for James, Nomsa, and Kabelo show their domain identities but do not separately capture `$env:LOGONSERVER` for those individual sessions.
- The full password-change-at-first-logon and Kerberos TGT / LDAP service-ticket sequence was documented for Larisa in AD-005. This follow-up demonstrates successful sign-in for the other four users; it does not include a separate `PasswordLastSet` or `klist` capture for every account.
- Resource authorization, security-group-based access, file-share permissions, application access, and per-user audit-event correlation were outside the scope of this sign-in test.

## 8. Challenges and Lessons Learned

### 8.1 Validate users from the client perspective

Directory-side account creation and enabled-state checks are necessary, but they do not replace an actual client sign-in test.

**Lesson:** Validate a sample of provisioned users interactively, then expand coverage to all required accounts before treating onboarding as complete.

### 8.2 Separate authentication from resource authorization

A successful domain sign-in confirms that the account can establish a Windows session. It does not mean the user automatically has access to every resource.

**Lesson:** Follow authentication testing with separate authorization tests for group membership, file shares, applications, and other domain resources.

## 9. Final Outcome

All five fictional employee accounts created for the UbuntuPay lab successfully signed in to the domain-joined workstation, WS01.

The primary account, `AD\lmkhithi`, has the more detailed first-logon password-change and Kerberos validation recorded in AD-005. The additional sign-in tests confirmed `AD\lnkosi`, `AD\jdutoit`, `AD\nkhumalo`, and `AD\kmolefe` as the active Windows identities in their respective WS01 sessions. The `\\DC01` logon-server value was explicitly captured for Lerato as well as in Larisa's earlier validation.

**Overall result: 5/5 provisioned employee accounts successfully signed in to WS01.**

## 10. Related Documentation

- [AD-003 — Organizational Structure and User Provisioning Preparation](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/tree/main/04-Active-Directory/01-User-Management/AD-003-Organizational-Structure-and-User-Provisioning-Preparation)
- [AD-004 — Automated Active Directory User Provisioning](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/tree/main/04-Active-Directory/01-User-Management/AD-004-Automated-User-Provisioning)
- [AD-005 — First-Logon Authentication and Kerberos Validation](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/tree/main/04-Active-Directory/03-Authentication/AD-005-First-Logon-and-Kerberos-Authentication-Validation)
- [AD-006 — Group Policy Management and Workstation Security Baseline](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/tree/main/04-Active-Directory/02-Group-Policy/AD-006-Group-Policy-Management-and-Workstation-Security-Baseline)
- [NET-001 — Hyper-V Lab Network Isolation and NAT Configuration](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/tree/main/03-Networking/07-Hyper-V-Lab-Networking/NET-001-Hyper-V-Lab-Network-Isolation-and-NAT-Configuration)
- [Microsoft Learn — whoami](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)
- [Microsoft Learn — Windows Authentication Architecture](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/windows-authentication-architecture)

## 11. Evidence Register

| Evidence | Activity |
|---|---|
| Existing AD-005 evidence 07 | Larisa Mkhithi domain identity and `\\DC01` logon-server verification |
| 01 | Lerato Nkosi domain identity and `\\DC01` logon-server verification |
| 02 | James Dutoit domain identity verification |
| 03 | Nomsa Khumalo domain identity verification |
| 04 | Kabelo Molefe domain identity verification |

The four new WEBP screenshots are stored in the adjacent `images/` directory and embedded inline above.
