# WS-001 — Windows 11 Workstation Deployment and Active Directory Domain Join

> **Document type:** Implementation project / knowledge-base article  
> **Category:** Active Directory — Workstations  
> **Status:** Completed and validated in a lab environment  
> **Implementation date:** 19 December 2026  
> **Hypervisor:** Microsoft Hyper-V  
> **Workstation:** `WS01`  
> **Domain:** `ad.ubuntupay.test`  
> **Domain controller:** `DC01` (`192.168.10.10`)

---

## 1. Document Information

| Field | Details |
|---|---|
| Document ID | WS-001 |
| Title | Windows 11 Workstation Deployment and Active Directory Domain Join |
| Environment | UbuntuPay Active Directory lab |
| Workstation name | WS01 |
| Domain | ad.ubuntupay.test |
| Domain controller | DC01 |
| Workstation IPv4 | 192.168.10.20/24 |
| DNS server | 192.168.10.10 |
| Platform | Windows 11 client on Hyper-V |
| Implementation date | 19 December 2026 |
| Status | Completed — domain membership and domain-controller discovery validated |

## 2. Implementation Objective

Deploy a Windows 11 virtual workstation and integrate it into the UbuntuPay on-premises Active Directory domain.

The implementation objectives were to:

- Create and prepare a Windows 11 virtual machine in Hyper-V.
- Configure a static IPv4 address and use the domain controller for DNS.
- Verify network connectivity between the workstation and DC01.
- Confirm that Active Directory DNS records can be located.
- Set the workstation hostname to `WS01`.
- Join the workstation to `ad.ubuntupay.test`.
- Validate domain membership, domain authentication, and domain-controller discovery.

## 3. Original Requirements

The lab required a Windows client that could communicate with the previously deployed domain controller and become a member of the Active Directory domain.

The workstation was configured with the following network values:

| Parameter | Configuration |
|---|---|
| Computer name | WS01 |
| Initial computer name | DESKTOP-T8C9C05 |
| IPv4 address | 192.168.10.20 |
| Subnet mask | 255.255.255.0 |
| DHCP | Disabled |
| Preferred DNS | 192.168.10.10 |
| Default gateway | Left blank for the isolated lab network |
| AD domain | ad.ubuntupay.test |
| Domain controller | DC01.ad.ubuntupay.test |
| Domain controller IPv4 | 192.168.10.10 |

The workstation and domain controller were connected to the same Hyper-V lab network. No alternate DNS server was configured.

## 4. Architecture and Configuration

### 4.1 Lab topology

```text
                 Hyper-V AD-LAB network
                          |
              +-----------+-----------+
              |                       |
       +-------------+          +-------------+
       |    DC01     |          |    WS01     |
       | Windows     |          | Windows 11  |
       | Server 2022 |          | Workstation |
       +-------------+          +-------------+
       | AD DS       |          | Domain      |
       | DNS         |          | member      |
       +-------------+          +-------------+
       | 192.168.10.10|         |192.168.10.20|
       +-------------+          +-------------+
              |                       |
              +-----------+-----------+
                          |
                ad.ubuntupay.test
```

### 4.2 Network design

WS01 uses DC01 as its DNS resolver. This is required for the workstation to locate Active Directory services through the domain's DNS records, including domain-controller locator SRV records.

The lab uses a private IPv4 subnet:

- Network: `192.168.10.0/24`
- DC01: `192.168.10.10`
- WS01: `192.168.10.20`
- DNS: `192.168.10.10`

The default gateway was left blank in the captured configuration because this lab is isolated. A gateway would be required if the workstation needed to communicate beyond its local subnet.

## 5. Implementation Activities

### 5.1 Configure WS01 network settings

The Ethernet adapter's IPv4 properties were configured manually:

- IP address: `192.168.10.20`
- Subnet mask: `255.255.255.0`
- Preferred DNS server: `192.168.10.10`
- Default gateway: blank

The subsequent `ipconfig /all` output confirmed:

- Hostname at that point: `DESKTOP-T8C9C05`
- DHCP Enabled: `No`
- IPv4 address: `192.168.10.20`
- Subnet mask: `255.255.255.0`
- DNS server: `192.168.10.10`

**Evidence — static addressing and DNS configuration**

![WS01 IPv4 and DNS settings](images/01-static-ipv4-and-dns-configuration.webp)

![WS01 ipconfig validation](images/02-ipconfig-all-static-network-validation.webp)

### 5.2 Verify connectivity to DC01

The workstation was tested against the domain controller using:

```powershell
ping 192.168.10.10
```

The test returned four replies from `192.168.10.10`, with zero packet loss.

This confirmed basic IPv4 connectivity between WS01 and DC01. Ping alone does not verify that Active Directory ports or DNS are functioning, so further checks were performed.

**Evidence — successful connectivity test**

![Ping test from WS01 to DC01](images/03-ping-dc01-connectivity-test.webp)

### 5.3 Verify forward DNS resolution

The following commands were used:

```powershell
nslookup ad.ubuntupay.test
nslookup dc01.ad.ubuntupay.test
```

Both names eventually resolved to `192.168.10.10`.

The initial output also displayed DNS request timeout messages of two seconds and identified the DNS server as `Unknown`. The successful records were returned after those messages. This behaviour was recorded rather than treating the lookup as completely clean.

An interactive `nslookup` session was then used to specify the resolver:

```text
nslookup
server 192.168.10.10
set debug
dc01.ad.ubuntupay.test
```

The debug output showed a successful response for the DC host record and returned `192.168.10.10`.

**Evidence — initial and interactive DNS tests**

![Initial nslookup tests](images/04-nslookup-domain-and-dc01.webp)

![Interactive nslookup session](images/05-interactive-nslookup-diagnostics.webp)

![DNS debug response](images/06-nslookup-debug-authority-response.webp)

### 5.4 Verify the Active Directory LDAP SRV record

Active Directory clients locate domain controllers using DNS service-location records. The following query was run:

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.ubuntupay.test
```

The response returned an LDAP SRV record with these values:

| Field | Returned value |
|---|---|
| Priority | 0 |
| Weight | 100 |
| Port | 389 |
| Target host | dc01.ad.ubuntupay.test |
| Target IPv4 | 192.168.10.10 |

The query also displayed a two-second DNS timeout before returning the SRV response. Despite the timeout message, the record was returned and the target host resolved to the expected DC01 address.

**Evidence — LDAP SRV record discovery**

![LDAP SRV record lookup](images/07-ldap-srv-record-discovery.webp)

### 5.5 Rename the workstation to WS01

The initial hostname was `DESKTOP-T8C9C05`. The first attempt to rename the computer was made in a non-elevated PowerShell session and returned `Access is denied`.

The session was then elevated by launching PowerShell with the `RunAs` verb:

```powershell
Start-Process powershell -Verb RunAs
```

The rename command was executed in the elevated session:

```powershell
Rename-Computer -NewName "WS01" -Restart
```

After restart, Windows Settings displayed the device name as `WS01`.

**Lesson:** Renaming a Windows computer is an administrative operation. Run the command from an elevated PowerShell session.

**Evidence — rename troubleshooting and final computer name**

![Rename access-denied troubleshooting and elevation](images/08-workstation-rename-elevation-troubleshooting.webp)

![Hyper-V reconnecting to WS01 after restart](images/09-hyperv-workstation-restart.webp)

![WS01 computer name shown in Settings](images/10-ws01-computer-name-confirmation.webp)

### 5.6 Join WS01 to the Active Directory domain

The domain join was initiated from an elevated PowerShell session using:

```powershell
Add-Computer -DomainName "ad.ubuntupay.test" -Credential (Get-Credential) -Restart
```

At the credential prompt, the domain account was supplied:

```text
AD\Administrator
```

The password was entered interactively and was not stored in the command or included in this document.

After credentials were submitted, the workstation restarted. The sign-in screen then provided the domain sign-in option, displaying `Sign in to: AD`.

**Evidence — domain join credential prompt and post-restart sign-in**

![Add-Computer domain credential prompt](images/11-domain-join-credential-prompt.webp)

![Post-join Windows sign-in screen](images/12-post-join-windows-sign-in-screen.webp)

![Windows sign-in screen showing AD sign-in](images/13-domain-sign-in-provider-visible.webp)

### 5.7 Validate workstation domain membership

After logging in, the workstation's domain membership was verified:

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain
```

The command returned:

| Property | Result |
|---|---|
| Name | WS01 |
| Domain | ad.ubuntupay.test |
| PartOfDomain | True |

This confirms that WS01 is a member of the expected Active Directory domain.

**Evidence — domain membership validation**

![WS01 domain membership validation](images/14-domain-membership-validation.webp)

### 5.8 Validate the signed-in identity and domain-controller discovery

The current security context was checked:

```powershell
whoami
```

The output returned:

```text
ad\administrator
```

The domain controller locator was then tested:

```powershell
nltest /dsgetdc:ad.ubuntupay.test
```

The command identified:

- Domain controller: `\\DC01.ad.ubuntupay.test`
- Domain controller address: `\\192.168.10.10`
- Domain name: `ad.ubuntupay.test`
- Forest name: `ad.ubuntupay.test`
- Site: `Default-First-Site-Name`

The command completed successfully.

**Evidence — domain identity and DC discovery**

![whoami and nltest domain-controller discovery](images/15-domain-authentication-and-dc-discovery.webp)

## 6. Validation and Results

| Validation | Command / evidence | Result |
|---|---|---|
| Static IP configured | IPv4 adapter properties | Passed |
| DHCP disabled | `ipconfig /all` | Passed |
| DNS points to DC01 | `ipconfig /all` | Passed |
| IPv4 connectivity to DC01 | `ping 192.168.10.10` | Passed — 4/4 replies |
| Domain A record | `nslookup ad.ubuntupay.test` | Resolved to 192.168.10.10; initial timeout observed |
| DC hostname A record | `nslookup dc01.ad.ubuntupay.test` | Resolved to 192.168.10.10; initial timeout observed |
| LDAP SRV record | `nslookup -type=SRV ...` | Returned DC01 on port 389; initial timeout observed |
| Workstation rename | Windows Settings / hostname | Passed — WS01 |
| Domain join | Add-Computer and post-restart sign-in | Successful |
| Domain membership | `Get-CimInstance Win32_ComputerSystem` | Passed — `PartOfDomain=True` |
| Domain identity | `whoami` | Passed — `ad\administrator` |
| Domain controller discovery | `nltest /dsgetdc:ad.ubuntupay.test` | Passed — DC01 discovered |

**Overall result:** WS01 was successfully configured with a static IPv4 address, renamed, and joined to `ad.ubuntupay.test`. The workstation resolves the domain controller's DNS records, authenticates using a domain identity, and locates DC01 through the domain-controller locator.

## 7. Challenges and Lessons Learned

### 7.1 DNS timeouts despite successful record responses

**Observation:** Initial `nslookup` operations displayed a two-second DNS timeout and showed the DNS server as `Unknown`. The requested A and SRV records were subsequently returned with the expected values.

**Resolution / outcome:** The DNS resolver was explicitly selected in an interactive `nslookup` session. Forward name resolution and the LDAP SRV record were confirmed. The workstation later joined the domain and successfully discovered DC01.

**Lesson:** Do not interpret a timeout line in isolation. Read the complete resolver output and verify the actual A, PTR, and SRV record responses. The reverse lookup/name-identification behaviour and intermittent delay remain worth investigating on DC01; the available evidence does not establish their root cause.

### 7.2 Computer rename returned Access is denied

**Observation:** The first `Rename-Computer` attempt returned `Access is denied`.

**Cause:** The command was initially run from a PowerShell session that was not elevated.

**Resolution:** A new PowerShell session was launched using `Start-Process powershell -Verb RunAs`. The rename was then completed and the workstation restarted.

**Lesson:** Confirm that the PowerShell session is elevated before making computer-level configuration changes.

### 7.3 Domain join validation

**Observation:** The domain join required domain credentials and a restart.

**Validation:** After restart, the workstation showed the AD sign-in option. `Get-CimInstance` confirmed domain membership, `whoami` returned a domain identity, and `nltest` successfully located DC01.

**Lesson:** Validate a domain join with more than the sign-in screen. Confirm the computer's domain membership and test domain-controller discovery from the client.

## 8. Security Considerations and Outstanding Work

- Domain join credentials were entered interactively. No passwords, DSRM secrets, or credential material are recorded in this document.
- The domain Administrator account was used for this lab join. In a production environment, use a delegated account with only the permissions required to join workstations to the domain rather than routinely using Domain Administrator.
- Keep the workstation's DNS configuration pointed to the organisation's approved internal DNS resolvers. Do not configure public DNS directly on a domain member when it must locate AD DS services.
- The captured configuration has no default gateway. This is appropriate only while the lab remains isolated; add the correct gateway if broader network access is required.
- Investigate the initial DNS timeouts and the `Server: Unknown` result. Check whether a reverse lookup zone and PTR record exist for `192.168.10.10`, and repeat the A and SRV lookups to confirm consistent responses.
- Confirm Windows updates, Microsoft Defender status, firewall profile, and endpoint security configuration before using the workstation for further testing.
- A standard user account has not yet been created and tested. That is the next learning milestone.
- Organizational Unit placement, security groups, Group Policy application, mapped resources, and standard-user access testing are outside the scope of this workstation-join milestone.

## 9. Final Outcome

The Windows 11 VM `WS01` is now a member of the UbuntuPay Active Directory domain `ad.ubuntupay.test`.

The workstation's static network configuration was verified, connectivity to DC01 was confirmed, the domain and domain-controller DNS records were returned, and the domain join was validated with PowerShell.

The final validation confirmed:

```text
Name        : WS01
Domain      : ad.ubuntupay.test
PartOfDomain: True
```

The signed-in identity was `ad\administrator`, and `nltest /dsgetdc:ad.ubuntupay.test` successfully located `DC01.ad.ubuntupay.test` at `192.168.10.10`.

This completes the workstation deployment and domain-join milestone. The next phase will focus on Active Directory Organizational Units, user accounts, security groups, and standard-user authentication.

## 10. Related Documentation

### Repository documentation

- [Active Directory knowledge-base index](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/blob/main/04-Active-Directory/README.md)
- [AD-002 — Windows Server 2022 Domain Controller Deployment](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/blob/main/04-Active-Directory/00-Deployment/AD-002-Windows-Server-2022-Domain-Controller-Deployment/AD-002-Windows-Server-2022-Domain-Controller-Deployment.md)
- [AD-001 — Troubleshooting and Unlocking a User Account in Microsoft Entra Domain Services](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/blob/main/04-Active-Directory/05-Troubleshooting/AD-001-Troubleshooting-and-Unlocking-a-User-Account-in-Microsoft-Entra-Domain-Services.md)

### Microsoft Learn

- [Join a computer to a domain](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain?pivots=windows-client-11&tabs=powershell)
- [Add-Computer PowerShell cmdlet reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/add-computer?view=powershell-5.1)
- [Active Directory domain join troubleshooting guidance](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/active-directory-domain-join-troubleshooting-guidance)

## 11. Evidence

The `images/` directory contains the screenshots used throughout this implementation record. All screenshots are embedded inline above using relative paths so they render when the folder is committed to GitHub.

### Directory structure

```text
04-Active-Directory/
└── 01-Workstations/
    └── WS-001-Windows-11-Workstation-Deployment/
        ├── WS-001-Windows-11-Workstation-Deployment.md
        └── images/
            ├── 01-static-ipv4-and-dns-configuration.webp
            ├── 02-ipconfig-all-static-network-validation.webp
            ├── 03-ping-dc01-connectivity-test.webp
            ├── 04-nslookup-domain-and-dc01.webp
            ├── 05-interactive-nslookup-diagnostics.webp
            ├── 06-nslookup-debug-authority-response.webp
            ├── 07-ldap-srv-record-discovery.webp
            ├── 08-workstation-rename-elevation-troubleshooting.webp
            ├── 09-hyperv-workstation-restart.webp
            ├── 10-ws01-computer-name-confirmation.webp
            ├── 11-domain-join-credential-prompt.webp
            ├── 12-post-join-windows-sign-in-screen.webp
            ├── 13-domain-sign-in-provider-visible.webp
            ├── 14-domain-membership-validation.webp
            └── 15-domain-authentication-and-dc-discovery.webp
```

---

**Document status:** Completed. This article records the observed workstation deployment, domain join, and post-join validation. Remaining DNS investigation and standard-user testing are tracked as follow-on work.
