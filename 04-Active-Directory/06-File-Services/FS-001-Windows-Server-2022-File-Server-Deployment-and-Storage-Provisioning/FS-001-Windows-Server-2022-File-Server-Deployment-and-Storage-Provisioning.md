# FS-001 — Deploying a Domain-Joined File Server and Provisioning Dedicated Data Storage

> **Document type:** Implementation project / knowledge-base article  
> **Implementation ID:** FS-001  
> **Workstream:** Active Directory — File Services  
> **Project:** UbuntuPay Active Directory Lab  
> **Status:** Completed — core deployment and storage provisioning validated  
> **Platform:** Windows Server 2022 (Desktop Experience)  
> **Hypervisor:** Microsoft Hyper-V  
> **File server:** `FS01`  
> **Domain:** `ad.ubuntupay.test`  
> **Related infrastructure:** `DC01`, `WS01`

---

## 1. Document Information

| Field | Details |
|---|---|
| Project ID | Not formally assigned — local lab project |
| Implementation ID | FS-001 |
| Project | UbuntuPay Active Directory Lab |
| Workstream | Windows Server File Services |
| Related requirement | Deploy a domain-joined file server and provision dedicated storage for departmental file services |
| Environment or scope | Local Hyper-V lab; internal `AD` virtual switch and NAT-backed lab subnet |
| Region or location | Not applicable — local lab |
| Implementation approach | Hyper-V Manager and Windows PowerShell |
| Status | Completed — domain membership, File Server role, and data-volume health validated |

This is a practical lab implementation record. The objective was derived from the lab build-out; no separate formal business requirements document was supplied.

## 2. Implementation Objective

Deploy `FS01` as a dedicated Windows member server for the UbuntuPay Active Directory environment and prepare separate storage for departmental data.

The implementation covered initial server access, static IPv4 and DNS client configuration, domain joining and OU placement, installation of the Windows File Server role, inspection of existing disks and volumes, and provisioning of a dedicated NTFS data volume.

**Out of scope for this implementation:** creating departmental folders, publishing SMB shares, implementing share and NTFS permissions, applying AGDLP group mappings, and testing employee access. Those activities remain the next file-services milestone.

## 3. Original Requirements

The lab work required a file-server member system that could use the existing domain services and provide a separate data volume without placing file data on the domain controller.

The implementation requirements were:

1. Use the existing UbuntuPay AD domain and domain controller.
2. Connect the file server to the isolated Hyper-V `AD` switch.
3. Assign a stable static IPv4 configuration and use `DC01` for internal DNS.
4. Join the member server to the domain and place its computer account in the Servers OU.
5. Install the File Server role.
6. Inspect the original OS disk and installation media before changing storage.
7. Provision a separate 40 GB virtual data disk and verify the resulting NTFS volume.

No SMB share or department-level access requirement is marked complete because those settings were not configured or tested during this milestone.

## 4. Architecture and Configuration

### 4.1 Lab topology

```text
                 Hyper-V host
                     |
             Internal switch: AD
                     |
            10.77.77.0/24 lab NAT
                     |
        +------------+-------------+
        |            |             |
      DC01          WS01          FS01
      AD DS         Client        File server
      DNS           Workstation   File Server role
      .10           .20           .30
        |            |             |
        +------------+-------------+
              ad.ubuntupay.test
```

### 4.2 Infrastructure configuration

| Component | Role | Lab IPv4 configuration |
|---|---|---|
| `DC01` | Active Directory Domain Services and DNS | `10.77.77.10/24` |
| `WS01` | Windows 11 domain workstation | `10.77.77.20/24` |
| `FS01` | Domain member file server | `10.77.77.30/24` |
| Hyper-V switch | Internal virtual switch | `AD` |
| Lab subnet | Isolated Hyper-V NAT network | `10.77.77.0/24` |
| Lab gateway | Hyper-V NAT gateway | `10.77.77.1` |
| Domain / forest | UbuntuPay lab domain | `ad.ubuntupay.test` |

**Addressing history:** The earlier AD-002 and WS-001 deployment records show the original `192.168.10.0/24` lab addressing. Before this file-server milestone, the Hyper-V internal network was moved to the separate `10.77.77.0/24` lab NAT subnet to avoid overlap with the physical network. The values in this document describe the later lab configuration; the difference from the earlier records is an intentional network change, not a typo. These are private lab addresses, not public IP addresses or the physical LAN's addressing.

### 4.3 FS01 configuration

| Setting | Observed configuration |
|---|---|
| Computer name | `FS01` |
| Operating system | Windows Server 2022, Desktop Experience |
| Hyper-V generation | Generation 2 |
| Memory | 2 GB shown in VM settings during data-disk attachment |
| Network adapter | Microsoft Hyper-V Network Adapter |
| Virtual switch | `AD` (Internal) |
| IPv4 address | `10.77.77.30/24` |
| Default gateway | `10.77.77.1` |
| Preferred DNS | `10.77.77.10` (`DC01`) |
| Domain | `ad.ubuntupay.test` |
| Computer account OU | `OU=Servers,OU=Computers,OU=UbuntuPay` |
| File Server role | Installed |
| Existing OS virtual disk | Approximately 60 GB |
| Dedicated data VHDX | 40 GB, dynamically expanding |
| Data volume | `E:` — `DepartmentData`, NTFS |

## 5. Implementation Activities

### 5.1 Initial server access and adapter inspection

After Windows Server installation, Server Manager opened to the Dashboard. The VM was administered with its local Administrator account and was connected to the Hyper-V internal switch named `AD`.

The Ethernet adapter was detected and reported as `Up`. Before static addressing was configured, it had an APIPA address (`169.254.174.175`) and no IPv4 default gateway. This was consistent with the isolated switch not providing a DHCP lease at that point.

![Initial Server Manager access](images/01-server-manager-initial-access.webp)

![Initial adapter and APIPA configuration](images/02-initial-adapter-apipa.webp)

### 5.2 Configure static IPv4 and DNS

The adapter name was confirmed as `Ethernet`. The final static network settings recorded for FS01 were:

| Setting | Verified value |
|---|---|
| IPv4 address | `10.77.77.30` |
| Subnet mask | `255.255.255.0` (`/24`) |
| Default gateway | `10.77.77.1` |
| Preferred DNS | `10.77.77.10` (`DC01`) |
| DHCP | Disabled |

The captured PowerShell session set the DNS client address and displayed the resulting interface configuration:

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "10.77.77.10"
Get-NetIPConfiguration -InterfaceAlias "Ethernet"
```

The screenshots establish the final IPv4, gateway, and DNS values. They do not preserve the exact command or UI sequence used to assign the static IPv4 address, so this article records the verified result without attributing an unobserved configuration command to the implementation.

![FS01 static IPv4 and DNS configuration](images/03-static-ip-and-dns-configuration.webp)

### 5.3 Validate connectivity to DC01 and domain DNS

The initial ping to DC01 did not succeed. The cause and resolution are documented in the separate troubleshooting case [FS-TS-001 — DC01 powered off during file-server connectivity validation](../../05-Troubleshooting/FS-TS-001-DC01-Powered-Off-During-File-Server-Connectivity-Validation.md).

After DC01 was started, FS01 successfully reached the domain controller. The final checks showed four successful ping replies and successful DNS resolution of the DC host record:

```powershell
ping 10.77.77.10
Resolve-DnsName DC01.ad.ubuntupay.test -Server 10.77.77.10
```

The DNS response returned `DC01.ad.ubuntupay.test` as an A record resolving to `10.77.77.10`.

![Successful DC01 ping and DNS resolution](images/04-dc01-connectivity-and-dns-validation.webp)

### 5.4 Join FS01 to the UbuntuPay domain

Domain credentials were requested interactively using `Get-Credential`. The computer was renamed to `FS01` during the join and placed in the Servers OU:

```powershell
$Credential = Get-Credential

Add-Computer `
    -DomainName "ad.ubuntupay.test" `
    -NewName "FS01" `
    -OUPath "OU=Servers,OU=Computers,OU=UbuntuPay,DC=ad,DC=ubuntupay,DC=test" `
    -Credential $Credential `
    -Restart
```

The credential was supplied at the secure prompt. No password was embedded in the command or recorded in this article.

![Domain join command and credential prompt](images/05-domain-join-command.webp)

### 5.5 Verify domain controller discovery and domain membership

After the restart, the hostname was confirmed as `FS01`. Domain controller discovery was tested with `nltest`:

```powershell
hostname
nltest /dsgetdc:ad.ubuntupay.test
```

The command successfully located `DC01.ad.ubuntupay.test` at `10.77.77.10`.

Machine-level domain membership was checked with:

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain
```

The result showed `Name = FS01`, `Domain = ad.ubuntupay.test`, and `PartOfDomain = True`.

![Domain controller discovery](images/06-domain-controller-discovery.webp)

![Domain membership verification](images/07-domain-membership-verification.webp)

**Administrator context:** The post-restart session shown was `FS01\Administrator`, the server's local Administrator account. A local account can be used for local server administration. Domain-level tasks require an authorized domain identity, but an administrator does not need to use Domain Administrator for every local server task.

### 5.6 Install the File Server role

The File Server role and management tools were installed from an elevated PowerShell session:

```powershell
Install-WindowsFeature -Name FS-FileServer -IncludeManagementTools

Get-WindowsFeature FS-FileServer
```

The installation returned `Success = True`, `Restart Needed = No`, and the feature query showed `FS-FileServer` as `Installed`.

![File Server role installation and verification](images/08-file-server-role-installed.webp)

### 5.7 Inspect existing disks and volumes

Before adding or formatting storage, the existing disks and volumes were inventoried:

```powershell
Get-Disk |
    Format-Table Number, FriendlyName, OperationalStatus, PartitionStyle, Size -AutoSize

Get-Volume |
    Format-Table DriveLetter, FileSystemLabel, FileSystem, Size, SizeRemaining -AutoSize
```

The inspection showed:

| Item | Observed state |
|---|---|
| Disk 0 | Approximately 60 GB, Online, GPT |
| `C:` | NTFS system volume |
| `D:` | UDF volume associated with the Windows Server installation media |
| Small unlettered partitions | Present; left unchanged |

The installation media occupied `D:`, so the new data volume was assigned `E:`. Existing system and installation-media partitions were not reformatted.

![Initial disk and volume inventory](images/09-initial-storage-inventory.webp)

### 5.8 Attach a dedicated 40 GB virtual disk

The FS01 VM was shut down before modifying its virtual hardware. In Hyper-V Manager, a new hard drive was added to the SCSI Controller.

| Setting | Value |
|---|---|
| Virtual disk format | VHDX |
| Allocation type | Dynamically expanding |
| File name | `FS01-Data.vhdx` |
| Host storage location | `C:\ProgramData\Microsoft\Windows\Virtual Hard Disks\` |
| Maximum capacity | 40 GB |
| Controller | SCSI Controller |

A dynamically expanding VHDX grows as data is written, up to its configured maximum. This conserves host storage initially, but the Hyper-V host must still have sufficient free capacity as the guest writes data.

![Hyper-V SCSI controller disk attachment](images/10-hyperv-add-data-disk.webp)

![VHDX allocation type](images/11-vhdx-dynamic-allocation.png)

![VHDX name and location](images/12-vhdx-name-and-location.webp)

![VHDX size configuration](images/13-vhdx-size-configuration.webp)

![VHDX creation summary](images/14-vhdx-creation-summary.webp)

### 5.9 Bring the new disk online

After FS01 was started, Windows detected the additional disk as Disk 1. It was initially `Offline` and had a `RAW` partition style, which is expected for a newly attached blank virtual disk.

The disk inventory was checked before taking Disk 1 online:

```powershell
Get-Disk |
    Format-Table Number, FriendlyName, OperationalStatus, PartitionStyle, Size -AutoSize

Set-Disk -Number 1 -IsOffline $false

Get-Disk |
    Format-Table Number, OperationalStatus, PartitionStyle, IsOffline, Size -AutoSize
```

The verification showed Disk 1 as `Online` and `IsOffline = False`. Disk 0 remained unchanged.

**Safety note:** Disk numbers can change between systems and reboots. Confirm the disk identity, size, and state before running disk-initialization or formatting commands. Do not blindly reuse Disk 1 in another environment.

![New disk detected offline and RAW](images/15-new-disk-offline-raw.webp)

![New disk brought online](images/16-new-disk-online.webp)

### 5.10 Initialize GPT, create the partition, and format NTFS

Disk 1 was initialized as GPT. A partition using the maximum available capacity was created with drive letter `E:`:

```powershell
Initialize-Disk -Number 1 -PartitionStyle GPT

New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter E
```

The new partition was reported at approximately 39.98 GB.

![Disk initialized as GPT and E partition created](images/17-gpt-initialization-and-partition.webp)

The new partition was then formatted as NTFS and labelled `DepartmentData`:

```powershell
Format-Volume `
    -DriveLetter E `
    -FileSystem NTFS `
    -NewFileSystemLabel "DepartmentData" `
    -Confirm:$false

Get-Volume -DriveLetter E |
    Format-List DriveLetter, FileSystem, FileSystemLabel, HealthStatus, Size, SizeRemaining
```

The final output confirmed that the volume was NTFS, labelled `DepartmentData`, and had a `Healthy` status with operational status `OK`.

![DepartmentData NTFS volume formatting and verification](images/18-departmentdata-volume-formatted.webp)

## 6. Validation and Results

| Validation | Command or evidence | Result |
|---|---|---|
| Static IP and prefix | `Get-NetIPConfiguration` | Passed — `10.77.77.30/24` |
| Default gateway | `Get-NetIPConfiguration` | Passed — `10.77.77.1` |
| DNS client setting | `Get-NetIPConfiguration` | Passed — `10.77.77.10` |
| DC01 IPv4 connectivity | `ping 10.77.77.10` | Passed — 4 replies, 0% loss after DC01 started |
| DC01 host record | `Resolve-DnsName` | Passed — resolves to `10.77.77.10` |
| Domain controller discovery | `nltest /dsgetdc` | Passed — DC01 located |
| Domain membership | `Get-CimInstance Win32_ComputerSystem` | Passed — `PartOfDomain = True` |
| File Server role | `Get-WindowsFeature FS-FileServer` | Passed — Installed |
| Initial storage inventory | `Get-Disk` and `Get-Volume` | Passed — OS volume and installation media identified |
| Dedicated data disk | `Get-Disk` | Passed — Disk 1 Online, GPT |
| Data volume | `Get-Volume -DriveLetter E` | Passed — NTFS, `DepartmentData`, Healthy |

**Validation limitations:** The checks prove that the server joined the domain, found DC01, and had a healthy dedicated NTFS data volume. They do not prove that SMB sharing, share permissions, NTFS permissions, department-group access, backup, or end-user access have been configured. Those tests are outstanding by design.

## 7. Challenges and Lessons Learned

### 7.1 DC01 was powered off during the initial connectivity test

- **Observed:** FS01 could not initially reach `10.77.77.10`; the ping output reported `Destination host unreachable`.
- **Investigation:** The FS01 static network configuration was reviewed and the Hyper-V VM list was checked. DC01 was found in the Off state while FS01 was running.
- **Confirmed root cause:** The target domain controller was powered off. The evidence did not indicate an incorrect FS01 IP configuration.
- **Resolution:** DC01 was started. The ping and DNS lookup were repeated and succeeded.
- **Lesson:** Check the power state and availability of dependent lab VMs before changing network settings. A failed connectivity check does not automatically mean the address, gateway, or DNS configuration is wrong.
- **Case record:** [FS-TS-001 — DC01 powered off during file-server connectivity validation](../../05-Troubleshooting/FS-TS-001-DC01-Powered-Off-During-File-Server-Connectivity-Validation.md).

### 7.2 Storage inspection before formatting

- **Observed:** The original OS disk and the Windows Server installation media were both present before the new virtual disk was attached.
- **Resolution:** Existing volumes were inspected first. The new data volume was assigned `E:` rather than changing the system or installation-media volumes.
- **Lesson:** Inventory disks and volumes before initializing or formatting storage. Verify the target disk by size and state before making destructive changes.

## 8. Security Considerations and Outstanding Work

### Security and operational considerations

- Keep the domain controller and file server on the intended isolated Hyper-V lab network. Do not bridge the lab into an overlapping physical LAN without planning non-overlapping addressing and routing.
- Do not record Administrator passwords, DSRM secrets, or other credentials in screenshots, command history, or the public knowledge base.
- Use delegated domain accounts for domain-level administration. Retain local FS01 Administrator access for local administration and recovery.
- Monitor free space on the Hyper-V host because a dynamically expanding VHDX can grow as data is written.
- The 40 GB data disk is a lab-sized allocation, not a production capacity recommendation.
- Take an appropriate VM checkpoint or backup before experimenting with storage or access-control changes.

### Outstanding work

1. Create `E:\DepartmentShares` and the Finance, HR, IT, and Sales folders.
2. Create Domain Local resource groups and map the existing Global departmental groups using AGDLP.
3. Publish SMB shares and configure share permissions.
4. Configure NTFS permissions using the Domain Local groups.
5. Test allowed and denied access from WS01 using the five UbuntuPay employee accounts.
6. Document the access-control implementation and its evidence in a separate milestone.

## 9. Final Outcome

FS01 is now a domain-joined Windows Server 2022 member server with the File Server role installed and a dedicated 40 GB VHDX provisioned as an NTFS volume labelled `DepartmentData` on `E:`.

The domain membership, domain-controller discovery, DNS resolution, File Server role installation, disk initialization, partition creation, and final volume health were validated.

**Implementation status:** FS-001 complete. Departmental shares, AGDLP mapping, permissions, and user access testing are not yet implemented and remain the next milestone.

## 10. Related Documentation

### UbuntuPay Active Directory lab

- [Active Directory knowledge-base index](../../README.md)
- [AD-002 — Windows Server 2022 Domain Controller Deployment](../../00-Deployment/AD-002-Windows-Server-2022-Domain-Controller-Deployment/AD-002-Windows-Server-2022-Domain-Controller-Deployment.md)
- [WS-001 — Windows 11 Workstation Deployment and Active Directory Domain Join](../../00-Deployment/WS-001-Windows-11-Workstation-Deployment.md)
- [AD-003 — Organizational Structure and User Provisioning Preparation](../../01-User-Management/AD-003-Organizational-Structure-and-User-Provisioning-Preparation/AD-003-Organizational-Structure-and-User-Provisioning-Preparation.md)
- [AD-004 — Automated Active Directory User Provisioning](../../01-User-Management/AD-004-Automated-User-Provisioning/AD-004-Automated-Active-Directory-User-Provisioning.md)
- [AD-006 — Group Policy Management and Workstation Security Baseline](../../02-Group-Policy/AD-006-Group-Policy-Management-and-Workstation-Security-Baseline/AD-006-Group-Policy-Management-and-Workstation-Security-Baseline.md)
- [FS-TS-001 — DC01 powered off during file-server connectivity validation](../../05-Troubleshooting/FS-TS-001-DC01-Powered-Off-During-File-Server-Connectivity-Validation.md)
- [AD-TS-001 — Active Directory User Account Lockout](../../05-Troubleshooting/AD-TS-001-Active-Directory-User-Account-Lockout.md)

### Documentation standards

- [Implementation Project Template](../../../00-Documentation-Standards/Implementation-Project-Template.md)
- [Case Documentation Template](../../../00-Documentation-Standards/Case-Documentation-Template.md)

### Microsoft Learn

- [Install-WindowsFeature PowerShell reference](https://learn.microsoft.com/en-us/powershell/module/servermanager/install-windowsfeature)
- [Add-Computer PowerShell reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/add-computer)
- [New-VHD Hyper-V PowerShell reference](https://learn.microsoft.com/en-us/powershell/module/hyper-v/new-vhd)
- [Initialize-Disk PowerShell reference](https://learn.microsoft.com/en-us/powershell/module/storage/initialize-disk)
- [New-Partition PowerShell reference](https://learn.microsoft.com/en-us/powershell/module/storage/new-partition)
- [Format-Volume PowerShell reference](https://learn.microsoft.com/en-us/powershell/module/storage/format-volume)

## 11. Evidence

The screenshots are stored in the adjacent `images/` directory and embedded inline next to the implementation activity they support.

| Evidence files | What they demonstrate |
|---|---|
| `01-server-manager-initial-access.webp`, `02-initial-adapter-apipa.webp` | Initial server access and adapter state before static addressing |
| `03-static-ip-and-dns-configuration.webp`, `04-dc01-connectivity-and-dns-validation.webp` | Static network settings, successful DC connectivity, and DNS resolution |
| `05-domain-join-command.webp`, `06-domain-controller-discovery.webp`, `07-domain-membership-verification.webp` | Domain join, DC discovery, and domain membership |
| `08-file-server-role-installed.webp` | File Server role installation and feature verification |
| `09-initial-storage-inventory.webp` | Initial disk and volume inspection before storage changes |
| `10-hyperv-add-data-disk.webp` through `14-vhdx-creation-summary.webp` | Hyper-V attachment and configuration of the 40 GB dynamically expanding VHDX |
| `15-new-disk-offline-raw.webp`, `16-new-disk-online.webp` | New disk discovery and online state |
| `17-gpt-initialization-and-partition.webp`, `18-departmentdata-volume-formatted.webp` | GPT initialization, partition creation, NTFS formatting, and final volume health |

**Evidence location:** [FS-001 images directory](images/)

Only screenshots supporting the documented implementation and validation are included. Credentials and passwords are not part of the evidence set.

---

**Implementation:** FS-001 — File Server Deployment and Storage Provisioning  
**Project:** UbuntuPay Active Directory Lab  
**Status:** Completed — core deployment and dedicated storage validated
