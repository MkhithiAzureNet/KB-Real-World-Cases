# NET-001 — Hyper-V Lab Network Isolation and NAT Configuration

> **Document type:** Infrastructure implementation / network migration case study  
> **Category:** Networking — Hyper-V and Windows NAT  
> **Environment:** UbuntuPay Active Directory lab  
> **Domain:** `ad.ubuntupay.test`  
> **Hypervisor:** Microsoft Hyper-V on Windows 11 host  
> **Implementation date:** 20 December 2026  
> **Status:** Implemented and validated for domain connectivity, DNS forwarding, and WS01 outbound internet access

---

## 1. Document Information

| Field | Details |
|---|---|
| Document ID | NET-001 |
| Title | Hyper-V Lab Network Isolation and NAT Configuration |
| Project | UbuntuPay Active Directory lab |
| Workstream | Hyper-V virtual networking, subnet migration, NAT, and DNS forwarding |
| Environment | Windows 11 Hyper-V host, Windows Server domain controller, Windows 11 domain workstation |
| Domain | `ad.ubuntupay.test` |
| Domain controller | `DC01` |
| Domain workstation | `WS01` |
| Implementation approach | Hyper-V Manager and Windows PowerShell / NetTCPIP / NetNat / DNS Server cmdlets |
| Status | Implemented; domain connectivity, DNS, Group Policy refresh, and WS01 outbound connectivity verified |

## 2. Implementation Objective

Remove an overlapping private-addressing design between the physical network and the Hyper-V Active Directory lab. Move the lab to a dedicated internal subnet and provide outbound connectivity through Windows NAT, while keeping the domain controller and domain-joined workstation on an isolated Hyper-V Internal switch.

The migration was performed in place. The existing Active Directory domain, DNS zone, domain-controller role, workstation domain membership, user accounts, OUs, and Group Policy objects were retained; Windows Server and Windows 11 were not rebuilt.

## 3. Original Requirement and Problem

The physical network and the original internal lab network were configured in overlapping private address space. This created avoidable routing ambiguity and a risk of address conflicts when the lab was connected to or used alongside the real network.

To protect the administrator's real network details, the previous physical-LAN subnet and the former host/VM addresses are represented by placeholders in this public case study:

| Previous setting | Public documentation value |
|---|---|
| Physical LAN subnet | `[REDACTED — original physical-LAN subnet]` |
| Previous host AD virtual-adapter address | `[REDACTED — previous host-side address]` |
| Previous DC01 address | `[REDACTED — previous DC01 address]` |
| Previous WS01 address | `[REDACTED — previous WS01 address]` |

The replacement lab subnet and public DNS resolver addresses are retained below because they describe the implemented lab design and the connectivity tests. Public resolver addresses such as `1.1.1.1`, `1.0.0.1`, and `8.8.8.8` are not the administrator's private network addresses and are intentionally shown in full.

## 4. Architecture and Configuration

### 4.1 Hyper-V switch design

The existing Hyper-V switches were retained:

| Switch | Type | Intended use |
|---|---|---|
| `V_SW01` | External | Existing connection to the host's physical Ethernet network; left unchanged |
| `AD` | Internal | Dedicated host-and-VM lab network for DC01 and WS01 |
| `Default Switch` | Internal | Existing Hyper-V managed switch; left unchanged |
| `WSL (Hyper-V firewall)` | Internal | Existing WSL-managed networking; left unchanged |

Both domain VMs were connected to the `AD` Internal switch. They were not attached directly to the `V_SW01` External switch for this design.

![DC01 virtual network adapter connected to the AD internal switch](images/02-dc01-hyperv-ad-switch-assignment.webp)

### 4.2 New lab IPv4 plan

A dedicated `/24` address range was assigned to the lab:

| Component | Address | Function |
|---|---:|---|
| Lab network | `10.77.77.0/24` | Dedicated Hyper-V lab subnet |
| Host `vEthernet (AD)` | `10.77.77.1/24` | Internal-switch host address and NAT gateway |
| `DC01` | `10.77.77.10/24` | Active Directory Domain Services and DNS |
| `WS01` | `10.77.77.20/24` | Domain-joined Windows workstation |
| Default gateway for both VMs | `10.77.77.1` | Windows NAT host interface |
| DNS on `DC01` | `10.77.77.10` | AD-integrated DNS hosted on DC01 |
| DNS on `WS01` | `10.77.77.10` | Internal domain DNS; no public DNS configured directly on the client |

### 4.3 Network topology

```text
                         INTERNET
                            |
                     Physical Network
                            |
                    Windows 11 Host
                            |
                 Hyper-V External Switch
                         V_SW01
                    (left unchanged)
                            |
                   Windows NAT / WinNAT
                     UbuntuPay-NAT
                            |
                  Hyper-V Internal Switch
                           AD
                            |
                    10.77.77.0/24
                            |
                 +----------+----------+
                 |                     |
                DC01                  WS01
             10.77.77.10          10.77.77.20
             AD DS / DNS           Domain Member
                 |                     |
                 +----------+----------+
                            |
                     DNS forwarders
                   1.1.1.1 / 1.0.0.1
```

The host's `vEthernet (AD)` interface provides the `10.77.77.1/24` gateway address. The `UbuntuPay-NAT` WinNAT object translates traffic from `10.77.77.0/24` for outbound connectivity. The lab VMs initiate outbound connections; this NAT design does not, by itself, expose the VMs for unsolicited inbound connections from other physical-LAN devices.

![Host internal AD adapter and UbuntuPay NAT configuration](images/01-host-ad-internal-switch-and-nat-verification.webp)

## 5. Implementation Activities

### 5.1 Readdress the host-side internal adapter and create NAT

The existing `AD` Internal switch was retained. Its host virtual adapter was readdressed to `10.77.77.1/24`, with DHCP disabled on that adapter. No default gateway was assigned to the host's internal adapter; the host's normal physical-network default route remains separate.

The NAT network was created with:

```powershell
New-NetNat -Name "UbuntuPay-NAT" -InternalIPInterfaceAddressPrefix "10.77.77.0/24"
```

The resulting host-side configuration was verified with:

```powershell
Get-NetIPAddress -InterfaceAlias "vEthernet (AD)" -AddressFamily IPv4 |
    Format-Table InterfaceAlias,IPAddress,PrefixLength

Get-NetNat |
    Format-Table Name,InternalIPInterfaceAddressPrefix
```

Expected values were `10.77.77.1/24` for `vEthernet (AD)` and `10.77.77.0/24` for `UbuntuPay-NAT`.

### 5.2 Connect DC01 to the AD Internal switch and readdress it

The DC01 Hyper-V network adapter was confirmed to use the `AD` Internal switch.

DC01's static IPv4 settings were changed to:

- IPv4 address: `10.77.77.10`
- Subnet mask: `255.255.255.0`
- Default gateway: `10.77.77.1`
- Preferred IPv4 DNS: `10.77.77.10`

The IPv4 configuration was applied using the guest's `Ethernet` adapter:

```powershell
netsh interface ipv4 set address name="Ethernet" static 10.77.77.10 255.255.255.0 10.77.77.1
netsh interface ipv4 set dns name="Ethernet" static 10.77.77.10
ipconfig /all
```

DC01 retained its domain identity and DNS suffix `ad.ubuntupay.test`. The `::1` IPv6 loopback entry was also visible in the DNS server list; the IPv4 DNS address remained `10.77.77.10`.

![DC01 static IPv4 and DNS configuration after migration](images/03-dc01-static-ip-and-dns-configuration.webp)

### 5.3 Refresh and validate Active Directory DNS registration

After the address change, the local resolver cache was flushed, DC01's host records were registered, and Netlogon was restarted so that domain-controller locator records could be refreshed:

```powershell
ipconfig /flushdns
ipconfig /registerdns
Restart-Service Netlogon
```

The LDAP domain-controller SRV record and DC01 A record were checked against the new DNS server address:

```powershell
Resolve-DnsName _ldap._tcp.dc._msdcs.ad.ubuntupay.test -Server 10.77.77.10 -Type SRV
```

DNS diagnostics were run:

```powershell
dcdiag /test:dns
```

The SRV lookup returned `dc01.ad.ubuntupay.test`, with the additional A record resolving to `10.77.77.10`. The displayed connectivity and DNS tests passed, including the domain DNS test.

![DC locator SRV record and DCDiag DNS test](images/04-dc01-dns-srv-and-dcdiag-validation.webp)

### 5.4 Readdress WS01 without rejoining the domain

WS01 remained connected to the `AD` Internal switch and retained its existing domain membership. Its static IPv4 settings were changed to:

- IPv4 address: `10.77.77.20`
- Subnet mask: `255.255.255.0`
- Default gateway: `10.77.77.1`
- Preferred DNS: `10.77.77.10`
- DNS suffix: `ad.ubuntupay.test`

The settings were applied using:

```powershell
netsh interface ipv4 set address name="Ethernet" static 10.77.77.20 255.255.255.0 10.77.77.1
netsh interface ipv4 set dns name="Ethernet" static 10.77.77.10
ipconfig /all
```

![WS01 IP configuration commands](images/05-ws01-static-ip-configuration.webp)

![WS01 resulting IPv4, gateway, and DNS configuration](images/06-ws01-ip-configuration-verification.webp)

### 5.5 Validate domain connectivity and Group Policy after the move

The following checks were run on WS01:

```powershell
ping 10.77.77.10
Resolve-DnsName DC01.ad.ubuntupay.test
nltest /dsgetdc:ad.ubuntupay.test
gpupdate /force
```

Observed results:

- DC01 responded to all four ICMP echo requests (0% packet loss).
- `DC01.ad.ubuntupay.test` resolved to `10.77.77.10`.
- `nltest /dsgetdc:ad.ubuntupay.test` located `\\DC01.ad.ubuntupay.test` at `10.77.77.10` and completed successfully.
- Both computer and user Group Policy updates completed successfully.

![WS01 ping, DNS, and domain-controller discovery](images/07-ws01-domain-connectivity-and-dc-discovery.webp)

![WS01 computer and user Group Policy update](images/08-ws01-group-policy-refresh.webp)

### 5.6 Correct DC01 DNS forwarders for external name resolution

The first external-name lookup from WS01 through DC01 returned `RCODE_SERVER_FAILURE`. DC01's DNS service was running and recursion was enabled. A direct query from DC01 to Cloudflare at `1.1.1.1` succeeded, which demonstrated that DC01 could reach an external resolver.

The existing forwarder list was replaced with Cloudflare's public DNS resolvers, while retaining root hints:

```powershell
Set-DnsServerForwarder -IPAddress @("1.1.1.1","1.0.0.1") -UseRootHint $true -PassThru

Get-DnsServerForwarder |
    Format-List IPAddress,UseRootHint,Timeout

Clear-DnsServerCache -Force
```

The resulting forwarder configuration showed `{1.1.1.1, 1.0.0.1}` and `UseRootHint : True`.

![DC01 DNS forwarders configured to Cloudflare public DNS](images/09-dc01-dns-forwarders-cloudflare.webp)

A direct external DNS query against Cloudflare and a recursive query through DC01's local DNS service were then successful:

```powershell
Resolve-DnsName www.microsoft.com -Server 1.1.1.1
Resolve-DnsName www.microsoft.com -Server 127.0.0.1 -DnsOnly
```

![Direct upstream DNS test against 1.1.1.1](images/10-dc01-direct-upstream-dns-query.webp)

![Successful recursive DNS lookup through DC01](images/11-dc01-recursive-dns-resolution.webp)

### 5.7 Validate WS01 external DNS and outbound connectivity

WS01 continued to use DC01 (`10.77.77.10`) as its DNS server. It was not configured to use public DNS resolvers directly.

The following validation succeeded:

```powershell
ipconfig /flushdns
Resolve-DnsName www.microsoft.com -Server 10.77.77.10
Test-NetConnection www.microsoft.com -Port 443
ping 8.8.8.8
```

WS01 resolved `www.microsoft.com` through DC01, established a TCP connection to the resolved Microsoft endpoint on port 443, and received ping replies from Google's public DNS address `8.8.8.8` (the captured test showed 0% packet loss for the three displayed replies).

![WS01 external DNS query resolved through DC01](images/12-ws01-dns-resolution-through-dc01.webp)

![WS01 outbound HTTPS and public DNS reachability tests](images/13-ws01-internet-connectivity-validation.webp)

## 6. Validation and Results

| Validation | Result |
|---|---|
| Host `vEthernet (AD)` address | `10.77.77.1/24` verified |
| WinNAT object | `UbuntuPay-NAT` for `10.77.77.0/24` verified |
| DC01 static address | `10.77.77.10/24` configured |
| DC01 default gateway and DNS | `10.77.77.1` gateway; `10.77.77.10` DNS |
| DC01 LDAP SRV and A records | Resolved to DC01 at `10.77.77.10` |
| `dcdiag /test:dns` | Captured DNS tests passed |
| WS01 static address | `10.77.77.20/24` configured |
| WS01 to DC01 connectivity | 4/4 ping replies; 0% loss |
| Domain-controller discovery | `nltest` located DC01 successfully |
| Group Policy refresh | Computer and user policy updates completed |
| DC01 external DNS lookup | Direct upstream and local recursive lookup succeeded |
| WS01 external DNS lookup | Successful through DC01 after forwarder correction |
| WS01 outbound HTTPS | `Test-NetConnection www.microsoft.com -Port 443` returned `TcpTestSucceeded : True` |
| WS01 public DNS IP reachability | Ping to `8.8.8.8` returned replies; 0% loss in the captured sample |

### Validation limitations

- The evidence confirms outbound connectivity initiated from WS01. It does not demonstrate that other physical-LAN devices can initiate inbound sessions to DC01 or WS01; no inbound NAT mapping or routed LAN-to-lab access was configured as part of this work.
- A separate final HTTPS test from DC01 was not captured. DC01's direct upstream DNS query and local recursive DNS resolution were captured successfully.
- The physical USB/LAN environment was not used to test inbound reachability to the lab. The documented result is an internal lab subnet with outbound NAT.

## 7. Challenges and Lessons Learned

### 7.1 Overlapping address space

- **Observed:** The physical network and the original Hyper-V lab used overlapping private address space, creating a potential routing and address-conflict problem.
- **Resolution:** The lab was moved to `10.77.77.0/24` on a dedicated Hyper-V Internal switch with Windows NAT.
- **Lesson:** Keep lab address space distinct from the physical LAN, VPN routes, WSL, and other virtual networks. Record the new subnet and gateway centrally.

### 7.2 External DNS resolution through the domain controller

- **Observed:** WS01 could reach public IP addresses, but an external DNS query sent to DC01 initially returned `RCODE_SERVER_FAILURE`.
- **Resolution:** DC01's forwarders were updated to `1.1.1.1` and `1.0.0.1`, root hints were retained, and caches were cleared. Recursive resolution through DC01 then succeeded.
- **Lesson:** Domain clients should continue to use the AD DNS server. External DNS should be handled by DNS server forwarders, not by configuring public resolvers directly on domain-member network adapters.

## 8. Security Considerations and Outstanding Work

- `V_SW01` remains the external switch connected to the physical network; the domain VMs use the `AD` Internal switch for this design.
- The lab has outbound NAT connectivity. NAT does not automatically provide inbound access from the physical LAN to the lab VMs.
- Public DNS resolvers (`1.1.1.1`, `1.0.0.1`) are configured as DNS forwarders on DC01 only. WS01 uses DC01 for DNS.
- The former physical-LAN subnet and old host/VM addresses remain redacted in this public document. The new lab subnet and public resolver addresses remain visible because they are the actual implementation details required to understand and reproduce the design.
- Future work may include a controlled routed or VLAN-based access design if physical devices need to join or access the lab. That is outside this migration's scope.

## 9. Final Outcome

The UbuntuPay Active Directory lab was migrated from an address range that overlapped with the physical network to a dedicated Hyper-V Internal subnet, `10.77.77.0/24`. The host adapter and NAT configuration were verified, DC01 and WS01 were readdressed without rebuilding the domain, Active Directory DNS records and DC diagnostics passed, WS01 rediscovered DC01, and computer/user Group Policy refreshes succeeded.

After correcting DC01's DNS forwarders, external DNS resolution through the domain controller and WS01 outbound internet connectivity were verified. The existing AD domain and workstation membership were preserved.

## 10. Related Documentation and References

### Repository documentation

- [Active Directory implementation index](../../../04-Active-Directory/README.md)
- [AD-002 — Windows Server 2022 Domain Controller Deployment](../../../04-Active-Directory/00-Deployment/AD-002-Windows-Server-2022-Domain-Controller-Deployment/AD-002-Windows-Server-2022-Domain-Controller-Deployment.md)
- [WS-001 — Windows 11 Workstation Deployment](../../../04-Active-Directory/00-Deployment/WS-001-Windows-11-Workstation-Deployment.md)
- [AD-005 — First-Logon and Kerberos Authentication Validation](../../../04-Active-Directory/03-Authentication/AD-005-First-Logon-and-Kerberos-Authentication-Validation/AD-005-First-Logon-and-Kerberos-Authentication-Validation.md)
- [AD-006 — Group Policy Management and Workstation Security Baseline](../../../04-Active-Directory/02-Group-Policy/AD-006-Group-Policy-Management-and-Workstation-Security-Baseline/AD-006-Group-Policy-Management-and-Workstation-Security-Baseline.md)
- [Implementation Project Template](../../../00-Documentation-Standards/Implementation-Project-Template.md)

### Microsoft documentation

- [Hyper-V virtual switches](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/virtual-switch)
- [Set up a NAT network](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/setup-nat-network)
- [Set-DnsServerForwarder](https://learn.microsoft.com/en-us/powershell/module/dnsserver/set-dnsserverforwarder)
- [Verify DNS functionality to support directory replication](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/verify-dns-functionality-to-support-directory-replication)

## 11. Evidence

The selected screenshots are stored in this implementation's `images/` directory and embedded beside the relevant configuration and validation steps. Screenshots showing the original physical-LAN overlap were excluded. The IP-address placeholders are limited to the former physical-LAN and pre-migration values; public resolver IPs and the new lab addresses are intentionally retained.

```text
03-Networking/
└── 07-Hyper-V-Lab-Networking/
    ├── README.md
    └── NET-001-Hyper-V-Lab-Network-Isolation-and-NAT-Configuration/
        ├── NET-001-Hyper-V-Lab-Network-Isolation-and-NAT-Configuration.md
        └── images/
            ├── 01-host-ad-internal-switch-and-nat-verification.webp
            ├── 02-dc01-hyperv-ad-switch-assignment.webp
            ├── 03-dc01-static-ip-and-dns-configuration.webp
            ├── 04-dc01-dns-srv-and-dcdiag-validation.webp
            ├── 05-ws01-static-ip-configuration.webp
            ├── 06-ws01-ip-configuration-verification.webp
            ├── 07-ws01-domain-connectivity-and-dc-discovery.webp
            ├── 08-ws01-group-policy-refresh.webp
            ├── 09-dc01-dns-forwarders-cloudflare.webp
            ├── 10-dc01-direct-upstream-dns-query.webp
            ├── 11-dc01-recursive-dns-resolution.webp
            ├── 12-ws01-dns-resolution-through-dc01.webp
            └── 13-ws01-internet-connectivity-validation.webp
```

Only evidence supporting the documented claims was selected. The old physical-LAN subnet and previous local addresses are not included.

---

**Implementation:** NET-001 — Hyper-V Lab Network Isolation and NAT Configuration  
**Project:** UbuntuPay Active Directory lab  
**Status:** Completed — with the validation limitations documented above.
