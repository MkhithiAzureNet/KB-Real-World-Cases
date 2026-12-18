# AD-002 --- Deploying and Promoting a Windows Server 2022 Domain Controller

> **Document type:** Implementation / knowledge-base article\
> **Category:** Active Directory --- Deployment\
> **Status:** Completed and validated in a lab environment\
> **Platform:** Windows Server 2022 Standard Evaluation\
> **Hypervisor:** Microsoft Hyper-V\
> **Primary server:** `DC01`\
> **Lab domain / forest:** `ad.ubuntupay.test`

------------------------------------------------------------------------

## 1. Overview

This article documents the deployment of a Windows Server 2022 virtual
machine as the first domain controller in a new Active Directory forest.
The implementation covers initial server configuration, static IPv4
addressing, time-zone configuration, installation of the Active
Directory Domain Services (AD DS) role, domain-controller promotion, and
post-deployment validation.

The domain controller also hosts the DNS Server role. DNS is essential
to Active Directory because domain clients and services use DNS records,
particularly service-location (SRV) records, to locate domain
controllers and directory services.

This is a lab implementation. The domain suffix uses the reserved
`.test` namespace and is not intended for public DNS.

## 2. Implementation Objective

Build a functional Active Directory foundation by:

-   Preparing a Windows Server 2022 virtual machine.
-   Assigning a static IPv4 address to the server.
-   Setting the server name to `DC01`.
-   Configuring the correct local time zone.
-   Installing AD DS and its management tools.
-   Creating a new forest and promoting `DC01` as its first domain
    controller.
-   Installing DNS as part of the domain-controller deployment.
-   Verifying the domain, forest, domain-controller role, core services,
    and DNS resolution.

## 3. Lab Environment and Configuration

### 3.1 Server configuration

  Setting                        Observed configuration
  ------------------------------ --------------------------------------------------
  Server name                    `DC01`
  Operating system               Windows Server 2022 Standard Evaluation
  Virtualization                 Microsoft Hyper-V
  Network adapter                Microsoft Hyper-V Network Adapter
  IPv4 address                   `192.168.10.10`
  Subnet mask / prefix           `255.255.255.0` / `/24`
  Default gateway                Not configured in the captured lab configuration
  DNS server                     `192.168.10.10` (configured after promotion)
  Domain / forest                `ad.ubuntupay.test`
  NetBIOS domain name            `AD`
  Forest functional level        Windows Server 2016
  Domain functional level        Windows Server 2016
  Domain controller              `DC01`
  Global Catalog                 Enabled
  DNS role                       Installed
  AD DS database and log paths   `C:\Windows\NTDS`
  SYSVOL path                    `C:\Windows\SYSVOL`

The Local Server view showed 4 GB of installed memory and approximately
59.37 GB of total disk space after the virtual machine configuration was
adjusted.

### 3.2 Design notes

-   `DC01` is the first domain controller in a new forest.
-   The server is configured with a static address so that its network
    identity remains stable.
-   DNS is hosted on the domain controller, and the server's IPv4 DNS
    client setting is pointed to its own static address.
-   The forest and domain functional levels were selected as Windows
    Server 2016, as shown in the deployment wizard.
-   The default AD DS database, log, and SYSVOL locations were retained.

## 4. Prerequisites

Before installing AD DS, confirm the following:

1.  Windows Server is installed and can be accessed using an
    administrative account.
2.  The built-in Administrator account has a strong password.
3.  The server has a stable, static IP configuration.
4.  The intended server name has been applied.
5.  The server has the required network connectivity for the lab.
6.  Windows updates and security updates have been considered before
    production deployment.

The Server Manager wizard explicitly lists a strong Administrator
password, static network settings, and current security updates as
preparation items.

## 5. Implementation Procedure

### 5.1 Initial server setup

After the first sign-in, Server Manager opened to the Dashboard. The
Local Server page was used to review the machine's properties and begin
the initial configuration.

The initial computer name was changed to `DC01` through **System
Properties → Computer Name → Change**. The server was kept in a
workgroup at this stage because it was being configured as the first
domain controller in a new forest.

![01 server manager first login](images/01-server-manager-first-login.webp)
![02 local server properties](images/02-local-server-properties.webp)
![03 rename server dc01](images/03-rename-server-dc01.webp)


### 5.2 Configure the static IPv4 address

The Ethernet adapter properties were opened from Network Connections.
Under Internet Protocol Version 4 (TCP/IPv4), the server was assigned:

-   IP address: `192.168.10.10`
-   Subnet mask: `255.255.255.0`
-   Default gateway: left blank in the captured lab configuration
-   DNS server: configured to `192.168.10.10` after AD DS/DNS deployment

PowerShell was used to validate the resulting configuration:

``` powershell
hostname
ipconfig /all
Get-NetIPConfiguration
Get-NetIPAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4 |
    Format-Table IPAddress, PrefixLength, PrefixOrigin, SuffixOrigin
```

The output confirmed the host name `DC01`, IPv4 address `192.168.10.10`,
and a `/24` prefix.

![04 static ipv4 configuration](images/04-static-ipv4-configuration.webp)
![05 static ipv4 verification](images/05-static-ipv4-verification.webp)


> **Network note:** A blank default gateway can be suitable for an
> isolated lab network. A gateway is required if this server must
> communicate with networks outside its local subnet. Use the gateway
> assigned by the actual network design rather than copying a lab value.

### 5.3 Set the server time zone

The server initially displayed a Pacific time zone. The time zone was
changed to South Africa Standard Time and verified with PowerShell:

``` powershell
Set-TimeZone -Id "South Africa Standard Time"
Get-TimeZone
```

The verification output showed:

-   ID: `South Africa Standard Time`
-   Display name: `(UTC+02:00) Harare, Pretoria`
-   Base UTC offset: `02:00:00`

Correct time configuration is important in Active Directory environments
because Kerberos authentication is time-sensitive.

![06 time zone south africa](images/06-time-zone-south-africa.webp)


### 5.4 Install the Active Directory Domain Services role

From Server Manager:

1.  Select **Manage → Add Roles and Features**.
2.  Review the **Before You Begin** page.
3.  Select **Role-based or feature-based installation**.
4.  Select `DC01` from the server pool.
5.  Select **Active Directory Domain Services** under Server Roles.
6.  Accept the required management features when prompted.
7.  Continue through the wizard and review the selected features.
8.  Select **Install**.

The selected components included AD DS, Group Policy Management, and the
relevant Remote Server Administration Tools, including the Active
Directory PowerShell module and AD DS tools.

The role installation completed successfully. Server Manager then
displayed the post-deployment action to promote the server to a domain
controller.

![07 add roles before you begin](images/07-add-roles-before-you-begin.webp)
![08 installation type](images/08-installation-type.webp)
![09 select destination server](images/09-select-destination-server.webp)
![10 add ad ds features](images/10-add-ad-ds-features.webp)
![11 ad ds role information](images/11-ad-ds-role-information.webp)
![12 confirm ad ds installation](images/12-confirm-ad-ds-installation.webp)
![13 ad ds role installation success](images/13-ad-ds-role-installation-success.webp)


### 5.5 Promote the server to a domain controller

After the AD DS role installation completed, the **Promote this server
to a domain controller** action was selected from Server Manager.

The deployment configuration was set to create a new forest, using:

``` text
ad.ubuntupay.test
```

On the Domain Controller Options page:

-   Forest functional level: Windows Server 2016
-   Domain functional level: Windows Server 2016
-   DNS Server: selected
-   Global Catalog (GC): selected by default
-   Read-only domain controller (RODC): not selected
-   Directory Services Restore Mode (DSRM): password supplied and
    confirmed

The DSRM password is deliberately not recorded in this document.

![14 domain controller options](images/14-domain-controller-options.webp)


### 5.6 DNS options and additional options

The wizard displayed a DNS delegation warning stating that a delegation
could not be created because the authoritative parent zone could not be
found. This is expected when creating a new forest without an existing
parent DNS zone to delegate from. The warning was reviewed and the
deployment continued without creating a delegation.

The NetBIOS domain name was confirmed as:

``` text
AD
```

![15 dns delegation notice](images/15-dns-delegation-notice.webp)
![16 netbios domain name](images/16-netbios-domain-name.webp)


### 5.7 Confirm AD DS storage paths

The default storage locations were retained:

  Component          Path
  ------------------ ---------------------
  Database folder    `C:\Windows\NTDS`
  Log files folder   `C:\Windows\NTDS`
  SYSVOL folder      `C:\Windows\SYSVOL`

These defaults are acceptable for this lab. In production, storage
placement should be planned according to capacity, performance, backup,
and recovery requirements.

![17 ad ds storage paths](images/17-ad-ds-storage-paths.webp)


### 5.8 Review and run prerequisite checks

The review page confirmed that the server would be configured as the
first domain controller in a new forest named `ad.ubuntupay.test`.

The prerequisite check completed successfully and reported that all
prerequisite checks passed. The results also displayed warnings,
including:

-   A Windows Server 2022 cryptography compatibility security setting
    related to older Windows NT 4.0-compatible algorithms.
-   The DNS delegation warning because the authoritative parent zone
    could not be found.

The warnings were reviewed. The delegation warning did not prevent the
creation of the new forest. The deployment proceeded.

![18 review new forest](images/18-review-new-forest.webp)
![19 prerequisite check](images/19-prerequisite-check.webp)


### 5.9 Complete domain-controller promotion

The AD DS configuration wizard reported:

``` text
This server was successfully configured as a domain controller.
```

The server then restarted to complete the domain-controller promotion.

![20 promotion success restart](images/20-promotion-success-restart.webp)


## 6. Post-Deployment Validation

Validation was performed after the server restarted and the
Administrator session was available again.

### 6.1 Verify the domain

``` powershell
Get-ADDomain
```

The returned domain information confirmed:

-   Domain name: `ad`
-   DNS root: `ad.ubuntupay.test`
-   NetBIOS name: `AD`
-   Domain mode: `Windows2016Domain`
-   PDC Emulator: `DC01.ad.ubuntupay.test`
-   Infrastructure Master: `DC01.ad.ubuntupay.test`

![21 ad domain verification](images/21-ad-domain-verification.webp)


### 6.2 Verify the forest

``` powershell
Get-ADForest
```

The returned forest information confirmed:

-   Forest name: `ad.ubuntupay.test`
-   Root domain: `ad.ubuntupay.test`
-   Forest mode: `Windows2016Forest`
-   Global Catalog: `DC01.ad.ubuntupay.test`
-   Domain naming master: `DC01.ad.ubuntupay.test`
-   Schema master: `DC01.ad.ubuntupay.test`

The forest contained the newly created domain.

![22 ad forest verification](images/22-ad-forest-verification.webp)


### 6.3 Verify the domain controller

``` powershell
Get-ADDomainController
```

The output confirmed:

-   Host name: `DC01.ad.ubuntupay.test`
-   Domain: `ad.ubuntupay.test`
-   Forest: `ad.ubuntupay.test`
-   IPv4 address: `192.168.10.10`
-   Enabled: `True`
-   IsGlobalCatalog: `True`
-   IsReadOnly: `False`
-   LDAP port: `389`
-   Operating system: Windows Server 2022 Standard Evaluation

![23 domain controller verification](images/23-domain-controller-verification.webp)


### 6.4 Verify core Active Directory services

The following command was used to check the status of the key services:

``` powershell
Get-Service NTDS, DNS, Netlogon, KDC, ADWS
```

The captured output showed all five services in the `Running` state:

  Service    Display name                       Observed status
  ---------- ---------------------------------- -----------------
  NTDS       Active Directory Domain Services   Running
  DNS        DNS Server                         Running
  Netlogon   Netlogon                           Running
  KDC        Kerberos Key Distribution Center   Running
  ADWS       Active Directory Web Services      Running

![24 ad ds services running](images/24-ad-ds-services-running.webp)


### 6.5 Run the DNS diagnostic test

The DNS diagnostic was run using:

``` cmd
dcdiag /test:dns /v
```

The captured summary reported that the DNS tests passed for the domain
controller. It identified `192.168.10.10` as the DNS server for `DC01`
and confirmed that the domain's DNS test passed.

![25 dcdiag dns test](images/25-dcdiag-dns-test.webp)


### 6.6 Review DNS client configuration and correct the IPv4 resolver

During validation, the DNS client configuration was reviewed:

``` powershell
Get-DnsClientServerAddress -InterfaceAlias Ethernet
```

The initial output showed loopback resolver entries (`127.0.0.1` for
IPv4 and `::1` for IPv6). The IPv4 DNS client setting was then
explicitly configured to use the domain controller's static IPv4
address:

``` powershell
Set-DnsClientServerAddress `
    -InterfaceAlias "Ethernet" `
    -ServerAddresses 192.168.10.10
```

The configuration was checked again:

``` powershell
Get-DnsClientServerAddress -InterfaceAlias Ethernet
```

The resulting output showed `192.168.10.10` as the IPv4 DNS server. The
IPv6 loopback entry remained visible.

![26 dns client initial config](images/26-dns-client-initial-config.webp)
![27 dns client corrected](images/27-dns-client-corrected.webp)


### 6.7 Verify domain name resolution

The domain's A record was checked with:

``` powershell
Resolve-DnsName ad.ubuntupay.test
```

The result returned:

  Name                  Type   Result
  --------------------- ------ -----------------
  `ad.ubuntupay.test`   A      `192.168.10.10`

The DNS Server service was also checked and shown as running.

![28 domain name resolution](images/28-domain-name-resolution.webp)


An LDAP domain-controller locator SRV lookup was also performed:

``` cmd
nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.ubuntupay.test
```

The output returned an SRV record identifying `dc01.ad.ubuntupay.test`
on LDAP port `389`, together with the host's address. The output
included initial DNS timeout messages before the SRV result was
displayed, so the lookup should be repeated during any subsequent health
check to confirm consistent resolver behaviour.

![29 ldap srv record lookup](images/29-ldap-srv-record-lookup.webp)


## 7. Validation Results

  ----------------------------------------------------------------------------------------------
  Validation item         Result                  Evidence
  ----------------------- ----------------------- ----------------------------------------------
  Windows Server          Passed                  Server Manager
  installed and                                   
  accessible                                      

  Server renamed to       Passed                  Local Server / hostname
  `DC01`                                          

  Static IPv4 address     Passed                  `ipconfig` / `Get-NetIPAddress`
  configured                                      

  South Africa time zone  Passed                  `Get-TimeZone`
  configured                                      

  AD DS role installation Passed                  Server Manager installation results

  New forest created      Passed                  `Get-ADForest`

  Domain created          Passed                  `Get-ADDomain`

  Domain controller       Passed                  Promotion result and `Get-ADDomainController`
  promoted                                        

  DNS Server role/service Passed                  `Get-Service`, `dcdiag`

  Core AD DS services     Passed                  `Get-Service NTDS, DNS, Netlogon, KDC, ADWS`

  DNS A-record resolution Passed                  `Resolve-DnsName`

  LDAP SRV record lookup  Returned record;        `nslookup` output
                          initial timeout         
                          messages observed       
  ----------------------------------------------------------------------------------------------

**Overall outcome:** The Windows Server 2022 machine was successfully
promoted to the first domain controller in the `ad.ubuntupay.test`
forest. The AD DS and DNS services were running, domain and forest
queries returned the expected configuration, the DNS diagnostic passed,
and the domain A record resolved to `192.168.10.10`.

## 8. Challenges and Lessons Learned

### 8.1 DNS delegation warning during new-forest deployment

**Observation:** The AD DS promotion wizard warned that a DNS delegation
could not be created because the authoritative parent zone could not be
found.

**Assessment:** The deployment was creating a new forest rather than
adding a child domain beneath an existing parent zone. There was no
parent zone available in the lab from which to create a delegation.

**Outcome:** The warning was reviewed and the new forest deployment
continued successfully. The prerequisite check passed.

### 8.2 DNS client resolver configuration

**Observation:** The DNS client initially displayed loopback resolver
addresses. An LDAP SRV lookup displayed timeout messages before
returning the SRV record.

**Action:** The IPv4 DNS client setting was explicitly configured to use
`192.168.10.10`, the domain controller's static address.

**Validation:** `Get-DnsClientServerAddress` showed the updated IPv4
resolver, `Resolve-DnsName` returned the domain A record, and
`dcdiag /test:dns /v` reported that the DNS tests passed.

**Lesson:** A domain controller should use an appropriately configured
DNS resolver that can resolve its AD-integrated DNS zones. Validate both
A records and AD service-location SRV records; a successful A-record
lookup alone does not prove that all AD DNS records are healthy.

## 9. Security Considerations and Outstanding Work

-   Keep the built-in Administrator and DSRM credentials strong, unique,
    and securely stored. Do not commit credentials or password hints to
    the repository.
-   Do not expose production domain names, public IP addresses, service
    tags, credentials, or internal network details in public
    screenshots.
-   The captured configuration did not include a default gateway.
    Confirm whether this is intentional for the isolated lab network
    before extending connectivity.
-   Review the remaining IPv6 DNS client configuration. The captured
    post-change output still showed `::1`; confirm that the IPv6
    resolver behaviour is intentional and that it does not cause
    intermittent lookup delays.
-   Review the Windows Server 2022 cryptography compatibility warning
    against the security requirements of the environment before
    production use. Do not weaken security settings simply to suppress a
    warning.
-   Configure a backup and recovery approach for AD DS, including System
    State backups, before treating the server as production
    infrastructure.
-   A single domain controller is a single point of failure. A
    production design should consider an additional domain controller
    and appropriate DNS redundancy.
-   Apply current Windows updates and establish monitoring and alerting.

### Scope boundary

This implementation proves the creation and basic health of the first
domain controller. The supplied evidence does **not** yet demonstrate:

-   A Windows client successfully joining the domain.
-   Creation of production-style Organizational Units (OUs), users, or
    security groups.
-   Group Policy creation and application.
-   Authentication testing from a separate domain-joined client.
-   A second domain controller or AD replication.
-   A tested backup and restore operation.

These should be documented as separate implementation activities when
completed.

## 10. Related Documentation

### Repository documentation

- [Active Directory knowledge-base index](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/tree/main/04-Active-Directory)
- [AD-001 — Troubleshooting and Unlocking a User Account in Microsoft Entra Domain Services](https://github.com/MkhithiAzureNet/KB-Real-World-Cases/blob/main/04-Active-Directory/05-Troubleshooting/AD-001-Troubleshooting-and-Unlocking-a-User-Account-in-Microsoft-Entra-Domain-Services.md) — related identity troubleshooting, specifically for Microsoft Entra Domain Services. This is distinct from the on-premises AD DS deployment documented here.

### Microsoft Learn

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- [Install Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [DNS and AD DS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/dns-and-ad-ds)
- [Dcdiag command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag)

## 11. Evidence

Store the supporting screenshots in an `images/` directory beside this
Markdown file. The image names referenced in this article are proposed
descriptive filenames; rename the selected screenshots accordingly when
adding them to the repository.

Suggested directory layout:

``` text
04-Active-Directory/
└── 00-Deployment/
    └── AD-002-Windows-Server-2022-Domain-Controller-Deployment/
        ├── AD-002-Windows-Server-2022-Domain-Controller-Deployment.md
        └── images/
            ├── 01-server-manager-first-login.webp
            ├── 02-local-server-properties.webp
            ├── 03-rename-server-dc01.webp
            ├── 04-static-ipv4-configuration.webp
            ├── 05-static-ipv4-verification.webp
            ├── 06-time-zone-south-africa.webp
            ├── 07-add-roles-before-you-begin.webp
            ├── 08-installation-type.webp
            ├── 09-select-destination-server.webp
            ├── 10-add-ad-ds-features.webp
            ├── 11-ad-ds-role-information.webp
            ├── 12-confirm-ad-ds-installation.webp
            ├── 13-ad-ds-role-installation-success.webp
            ├── 14-domain-controller-options.webp
            ├── 15-dns-delegation-notice.webp
            ├── 16-netbios-domain-name.webp
            ├── 17-ad-ds-storage-paths.webp
            ├── 18-review-new-forest.webp
            ├── 19-prerequisite-check.webp
            ├── 20-promotion-success-restart.webp
            ├── 21-ad-domain-verification.webp
            ├── 22-ad-forest-verification.webp
            ├── 23-domain-controller-verification.webp
            ├── 24-ad-ds-services-running.webp
            ├── 25-dcdiag-dns-test.webp
            ├── 26-dns-client-initial-config.webp
            ├── 27-dns-client-corrected.webp
            ├── 28-domain-name-resolution.webp
            └── 29-ldap-srv-record-lookup.webp
```

------------------------------------------------------------------------

**Document outcome:** Completed. The first domain controller was
successfully deployed and the core AD DS and DNS functions were
validated in the lab.
