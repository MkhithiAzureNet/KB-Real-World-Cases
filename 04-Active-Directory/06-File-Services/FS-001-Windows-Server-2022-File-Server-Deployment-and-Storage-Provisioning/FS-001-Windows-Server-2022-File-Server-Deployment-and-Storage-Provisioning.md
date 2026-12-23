# FS-001 — Deploying a Domain-Joined File Server and Provisioning Dedicated Data Storage

> **Document type:** Implementation / knowledge-base article  
> **Category:** Windows Server — File Services  
> **Status:** Completed and validated in a lab environment  
> **Platform:** Windows Server 2022 (Desktop Experience)  
> **Hypervisor:** Microsoft Hyper-V  
> **File server:** `FS01`  
> **Domain:** `ad.ubuntupay.test`  
> **Related infrastructure:** `DC01`, `WS01`

---

## 1. Overview

This article documents the deployment of `FS01` as a dedicated, domain-joined Windows file server for the UbuntuPay Active Directory lab. The work covered initial server access, static IPv4 configuration on the isolated Hyper-V `AD` switch, domain membership, installation of the File Server role, inspection of the initial storage layout, and provisioning of a separate data volume.

The operating system remains on the original virtual disk. A second, dynamically expanding VHDX was added for departmental data and prepared as an NTFS volume labelled `DepartmentData` on drive `E:`.

This implementation establishes the file-server foundation. Departmental folders, SMB shares, share permissions, NTFS permissions, AGDLP group mapping, and user access tests are subsequent activities and are **not** claimed as completed in this article.

## 2. Objectives

- Deploy a dedicated member server rather than placing file shares on the domain controller.
- Configure stable addressing on the isolated Hyper-V lab network.
- Join the server to `ad.ubuntupay.test` and place its computer account in the Servers OU.
- Install and verify the Windows File Server role.
- Inspect the operating system disk and mounted installation media before changing storage.
- Add a separate 40 GB virtual data disk, initialize it as GPT, create an NTFS volume, and verify its health.

## 3. Lab environment and design

### 3.1 Infrastructure context

| Component | Role | Lab configuration |
|---|---|---|
| `DC01` | Active Directory Domain Services and DNS | `10.77.77.10/24` |
| `WS01` | Windows 11 domain workstation | `10.77.77.20/24` |
| `FS01` | Domain member file server | `10.77.77.30/24` |
| Hyper-V switch | Internal lab switch | `AD` |
| Domain / forest | UbuntuPay lab domain | `ad.ubuntupay.test` |
| Lab subnet | Isolated Hyper-V network | `10.77.77.0/24` |

The IP addresses in this article are the private addresses assigned to the isolated lab network, not public addresses or the administrator's physical LAN addressing.

### 3.2 FS01 configuration

| Setting | Observed configuration |
|---|---|
| Computer name | `FS01` |
| Operating system | Windows Server 2022, Desktop Experience |
| Hypervisor | Microsoft Hyper-V, Generation 2 VM |
| Memory | 2 GB shown in the Hyper-V VM settings during data-disk attachment |
| Network adapter | Microsoft Hyper-V Network Adapter |
| Virtual switch | `AD` (Internal) |
| IPv4 address | `10.77.77.30/24` |
| Default gateway | `10.77.77.1` |
| Preferred DNS | `10.77.77.10` (`DC01`) |
| Domain | `ad.ubuntupay.test` |
| Computer account OU | `OU=Servers,OU=Computers,OU=UbuntuPay` |
| File Server role | Installed |
| OS virtual disk | Approximately 60 GB |
| Dedicated data VHDX | 40 GB, dynamically expanding |
| Data volume | `E:` — `DepartmentData`, NTFS |

## 4. Initial deployment and network configuration

### 4.1 Initial server access

After Windows Server installation, the Server Manager Dashboard was available and the server could be administered with the local Administrator account. The VM was connected to the Hyper-V internal switch named `AD`.

![Initial Server Manager access](images/01-server-manager-initial-access.webp)

### 4.2 Inspect the network adapter

The Ethernet adapter was detected and reported as `Up`. Before static addressing was configured, the interface had an APIPA address (`169.254.174.175`) and no IPv4 default gateway. This is expected when an interface does not obtain a DHCP lease on an isolated internal switch without a DHCP service.

The adapter name was confirmed as `Ethernet` before applying the network configuration.

![Initial adapter and APIPA configuration](images/02-initial-adapter-apipa.webp)

### 4.3 Configure the static IPv4 address

The temporary APIPA address was removed after DHCP was disabled. The following configuration was applied:

```powershell
Set-NetIPInterface -InterfaceAlias "Ethernet" -AddressFamily IPv4 -Dhcp Disabled

Get-NetIPAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4 |
    Where-Object { $_.IPAddress -like "169.254.*" } |
    Remove-NetIPAddress -Confirm:$false

New-NetIPAddress -InterfaceAlias "Ethernet" `
    -IPAddress "10.77.77.30" `
    -PrefixLength 24 `
    -DefaultGateway "10.77.77.1"

Set-DnsClientServerAddress -InterfaceAlias "Ethernet" `
    -ServerAddresses "10.77.77.10"

Get-NetIPConfiguration -InterfaceAlias "Ethernet"
```

The verified configuration was `10.77.77.30/24`, gateway `10.77.77.1`, and DNS server `10.77.77.10`.

![FS01 static IPv4 and DNS configuration](images/03-static-ip-and-dns-configuration.webp)

### 4.4 Validate connectivity and DNS

The first ping attempt returned `Destination host unreachable`. Investigation showed that `DC01` was powered off in Hyper-V. No address changes were required: `DC01` was started, then connectivity was retested successfully.

The final tests confirmed:

- Four ICMP replies from `10.77.77.10` with no packet loss.
- `DC01.ad.ubuntupay.test` resolved to `10.77.77.10` when queried against the DC01 DNS service.

```powershell
ping 10.77.77.10
Resolve-DnsName DC01.ad.ubuntupay.test -Server 10.77.77.10
```

![Successful DC01 ping and DNS resolution](images/04-dc01-connectivity-and-dns-validation.webp)

> **Troubleshooting note:** A destination-host-unreachable response was caused by the target domain controller being powered off, not by an incorrect FS01 static address. Checking the target VM's power state prevented unnecessary network reconfiguration.

## 5. Domain join and membership validation

### 5.1 Join the UbuntuPay domain

Domain credentials were requested securely with `Get-Credential`. The domain join operation also applied the final computer name and specified the Servers OU:

```powershell
$Credential = Get-Credential

Add-Computer `
    -DomainName "ad.ubuntupay.test" `
    -NewName "FS01" `
    -OUPath "OU=Servers,OU=Computers,OU=UbuntuPay,DC=ad,DC=ubuntupay,DC=test" `
    -Credential $Credential `
    -Restart
```

The password was entered interactively and is not stored in this documentation. The credential supplied must be an authorized domain account with permission to join computers to the domain and create or use the target computer object.

![Domain join command and credential prompt](images/05-domain-join-command.webp)

### 5.2 Verify domain controller discovery and membership

After the restart, the system reported the hostname as `FS01`. `nltest` successfully located `DC01` as the domain controller for `ad.ubuntupay.test`:

```powershell
hostname
nltest /dsgetdc:ad.ubuntupay.test
```

The machine-level membership check returned:

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain
```

Observed result: `Name = FS01`, `Domain = ad.ubuntupay.test`, and `PartOfDomain = True`.

![Domain controller discovery and local administrator session](images/06-domain-controller-discovery.webp)

![Domain membership verification](images/07-domain-membership-verification.webp)

> **Administrator account note:** After the join, the session shown was `FS01\Administrator`, the server's local Administrator account. A local account can still be used to administer the member server. Domain Administrator credentials are required for domain-level operations, but an administrator does not need to sign in with the Domain Administrator account for every local server task.

## 6. Install the File Server role

The File Server role and management tools were installed from elevated PowerShell:

```powershell
Install-WindowsFeature -Name FS-FileServer -IncludeManagementTools

Get-WindowsFeature FS-FileServer
```

The installation returned `Success = True`, `Restart Needed = No`, and the feature query showed the File Server role as `Installed`.

![File Server role installation and verification](images/08-file-server-role-installed.webp)

## 7. Inspect existing storage before adding a data disk

Before changing the storage layout, the existing disks and volumes were inventoried:

```powershell
Get-Disk |
    Format-Table Number, FriendlyName, OperationalStatus, PartitionStyle, Size -AutoSize

Get-Volume |
    Format-Table DriveLetter, FileSystemLabel, FileSystem, Size, SizeRemaining -AutoSize
```

The initial inspection showed one approximately 60 GB virtual disk (Disk 0, GPT, Online). The `C:` volume was NTFS and held the operating system. `D:` was a UDF volume labelled with the Windows Server installation media. Small unlettered system partitions were also present and were left unchanged.

Because the installation media occupied `D:`, the new data volume was assigned `E:`. No existing system or installation-media partition was reformatted.

![Initial disk and volume inventory](images/09-initial-storage-inventory.webp)

## 8. Add a dedicated 40 GB virtual data disk

### 8.1 Attach a new virtual hard disk

The FS01 VM was shut down before its virtual hardware was modified. In Hyper-V Manager, a new hard drive was added through the SCSI Controller.

The new disk was configured with these properties:

| Setting | Value |
|---|---|
| Virtual disk format | VHDX |
| Allocation type | Dynamically expanding |
| File name | `FS01-Data.vhdx` |
| Host storage location | Hyper-V default Virtual Hard Disks directory |
| Maximum capacity | 40 GB |
| Controller | SCSI Controller |

A dynamically expanding VHDX consumes host storage as data is written, up to its configured maximum. Capacity planning must therefore consider both the guest's virtual capacity and the free space available on the Hyper-V host.

![Hyper-V SCSI controller disk attachment](images/10-hyperv-add-data-disk.webp)
![VHDX allocation type](images/11-vhdx-dynamic-allocation.png)
![VHDX name and location](images/12-vhdx-name-and-location.webp)
![VHDX size configuration](images/13-vhdx-size-configuration.webp)
![VHDX creation summary](images/14-vhdx-creation-summary.webp)

### 8.2 Bring the new disk online

After FS01 was started, Windows detected the additional disk as Disk 1. It was initially `Offline` and had a `RAW` partition style, which is normal for a newly attached blank virtual disk.

```powershell
Get-Disk |
    Format-Table Number, FriendlyName, OperationalStatus, PartitionStyle, Size -AutoSize

Set-Disk -Number 1 -IsOffline $false

Get-Disk |
    Format-Table Number, OperationalStatus, PartitionStyle, IsOffline, Size -AutoSize
```

The verification showed Disk 1 as `Online` and `IsOffline = False`. Disk 0 remained unchanged.

![New disk detected offline and RAW](images/15-new-disk-offline-raw.webp)
![New disk brought online](images/16-new-disk-online.webp)

### 8.3 Initialize GPT and create the data partition

Disk 1 was initialized as GPT, then a partition using the maximum available capacity was created with drive letter `E:`:

```powershell
Initialize-Disk -Number 1 -PartitionStyle GPT

New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter E
```

The new partition was reported at approximately 39.98 GB.

![Disk initialized as GPT and E partition created](images/17-gpt-initialization-and-partition.webp)

### 8.4 Format the volume as NTFS and verify

The new partition was formatted as NTFS and given the volume label `DepartmentData`:

```powershell
Format-Volume `
    -DriveLetter E `
    -FileSystem NTFS `
    -NewFileSystemLabel "DepartmentData" `
    -Confirm:$false

Get-Volume -DriveLetter E |
    Format-List DriveLetter, FileSystem, FileSystemLabel, HealthStatus, Size, SizeRemaining
```

The final output confirmed:

| Property | Result |
|---|---|
| Drive letter | `E:` |
| Volume label | `DepartmentData` |
| File system | NTFS |
| Health status | Healthy |
| Operational status | OK |
| Reported capacity | Approximately 39.9 GB |

![DepartmentData NTFS volume formatting and verification](images/18-departmentdata-volume-formatted.webp)

## 9. Final validation summary

| Validation item | Expected / observed result | Status |
|---|---|---|
| Static IP configuration | `10.77.77.30/24`, gateway `10.77.77.1`, DNS `10.77.77.10` | Passed |
| DC01 connectivity | 4 replies, 0% packet loss | Passed |
| DC01 DNS lookup | `DC01.ad.ubuntupay.test` resolves to `10.77.77.10` | Passed |
| Domain membership | `FS01`, `ad.ubuntupay.test`, `PartOfDomain = True` | Passed |
| Domain controller discovery | `nltest` locates `DC01` | Passed |
| File Server role | `FS-FileServer` installed | Passed |
| Initial storage inspection | OS disk and installation media identified | Passed |
| Dedicated data disk | 40 GB VHDX, Disk 1 Online, GPT | Passed |
| Data volume | `E:\`, NTFS, label `DepartmentData`, Healthy | Passed |

## 10. Current state and next implementation activities

At the end of this work, FS01 is a domain-joined Windows member server with the File Server role installed and a dedicated NTFS data volume ready for file services.

The following steps are intentionally left for the next implementation activity:

1. Create `E:\DepartmentShares` and the Finance, HR, IT, and Sales subfolders.
2. Create Domain Local resource groups and map the existing Global departmental groups using AGDLP.
3. Publish SMB shares and configure share permissions.
4. Configure NTFS permissions using the Domain Local groups.
5. Test both permitted and denied access from WS01 using the five UbuntuPay employee accounts.

No departmental share or folder-level access control is claimed as implemented until those tests have been completed.

## 11. Security and operational considerations

- Keep the domain controller and member file server on the intended isolated lab switch during this exercise. Do not bridge the lab into an overlapping physical LAN without first planning non-overlapping addressing and routing.
- Do not record Administrator passwords or other secrets in screenshots, command history, or the public knowledge base.
- Retain the local FS01 Administrator account for recovery and local administration, while using appropriately delegated domain accounts for domain-level operations.
- Monitor free space on the Hyper-V host: a dynamically expanding VHDX can grow as guest data is written.
- A 40 GB virtual data disk is a lab-sized allocation, not a production capacity recommendation.

---

**End of FS-001 — File Server deployment and dedicated data-volume provisioning.**
