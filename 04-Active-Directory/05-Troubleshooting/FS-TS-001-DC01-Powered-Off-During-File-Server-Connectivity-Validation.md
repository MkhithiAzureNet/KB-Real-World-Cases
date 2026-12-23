# FS-TS-001: File Server Cannot Reach Domain Controller Because DC01 Is Powered Off

## Summary

During the FS01 deployment milestone, the server was assigned a static address on the isolated Hyper-V lab network and configured to use DC01 for DNS. The first connectivity test to the domain controller failed and returned `Destination host unreachable`.

Rather than changing the FS01 addressing immediately, the Hyper-V virtual machine list was inspected. It showed that `DC01` was powered off while `FS01` was running. DC01 was started, after which the connectivity and DNS tests succeeded.

**Outcome:** FS01 reached the domain controller and resolved its host name. No changes to the static IP configuration were required to resolve this specific failure.

## Environment

| Field | Details |
|---|---|
| Case ID | FS-TS-001 |
| Category | Active Directory / Windows Server |
| Subcategory | File Services / Network Connectivity |
| Environment | UbuntuPay on-premises Active Directory lab |
| Domain | `ad.ubuntupay.test` |
| Domain Controller | `DC01` |
| Affected server | `FS01` |
| Hyper-V switch | `AD` (Internal) |
| Lab subnet | `10.77.77.0/24` |
| FS01 IPv4 | `10.77.77.30/24` |
| DC01 IPv4 | `10.77.77.10/24` |
| Lab gateway | `10.77.77.1` |
| FS01 preferred DNS | `10.77.77.10` |
| Diagnostic tools | Hyper-V Manager, Windows PowerShell, `ping`, `Resolve-DnsName` |
| Priority | Medium — file-server domain connectivity validation blocked |
| Status | Resolved — connectivity and DNS validated after DC01 was started |

These values describe the isolated lab subnet. They are not the physical LAN's addressing.

## Symptoms

The initial test from FS01 to DC01 returned:

```text
Pinging 10.77.77.10 with 32 bytes of data:
Reply from 10.77.77.30: Destination host unreachable.
Reply from 10.77.77.30: Destination host unreachable.
Reply from 10.77.77.30: Destination host unreachable.
Reply from 10.77.77.30: Destination host unreachable.
```

The error indicated that FS01 could not reach the target at that time. By itself, the message did not prove whether the cause was addressing, routing, adapter state, filtering, or the destination machine being unavailable.

![Hyper-V Manager showed DC01 Off while FS01 was Running](images/FS-TS-001/01-hyperv-dc01-off-fs01-running.webp)

![Initial ping to DC01 returned Destination host unreachable](images/FS-TS-001/02-fs01-ping-destination-host-unreachable.webp)

## Investigation

### 1. Review FS01's network configuration

The FS01 Ethernet adapter was inspected. The observed values were:

| Setting | Value |
|---|---|
| IPv4 address | `10.77.77.30` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `10.77.77.1` |
| DNS server | `10.77.77.10` |
| DHCP | Disabled |

The configuration was consistent with the intended lab subnet. There was no evidence that a change to the FS01 static address was needed to resolve the immediate issue.

### 2. Check the dependent virtual machine state

Hyper-V Manager was inspected to confirm the power state of the systems participating in the test. The VM list showed `DC01` as Off and `FS01` as Running.

This was the decisive observation. FS01 was trying to reach the IP address assigned to a domain controller that was not running.

### 3. Avoid unnecessary network changes

The static IP, gateway, and DNS values were not changed as a reaction to the failed ping. The domain controller was started first, then the original connectivity test was repeated.

This prevented an unnecessary reconfiguration of a valid lab network.

## Root Cause

**Confirmed root cause:** the target domain controller, `DC01`, was powered off in Hyper-V during the initial connectivity test.

The failure was caused by the unavailable destination VM, not by a confirmed incorrect IP address on FS01.

The conclusion is supported by the Hyper-V VM state observed during troubleshooting and by the successful ping and DNS results after DC01 was started.

## Resolution

1. Open Hyper-V Manager on the host.
2. Locate the `DC01` virtual machine.
3. Start `DC01`.
4. Allow Windows Server, Active Directory Domain Services, and DNS to finish starting.
5. Repeat the ping from FS01.
6. Query the DC01 host record against the DC01 DNS service.

No static network changes were required for this resolution.

## Validation

After DC01 was started, the ping test from FS01 returned four replies from `10.77.77.10` with zero packet loss.

The DNS lookup was then run:

```powershell
ping 10.77.77.10
Resolve-DnsName DC01.ad.ubuntupay.test -Server 10.77.77.10
```

The lookup returned:

| Field | Result |
|---|---|
| DNS name | `DC01.ad.ubuntupay.test` |
| Record type | A |
| Resolved address | `10.77.77.10` |
| Ping result | 4 replies, 0% packet loss |

![Ping and DNS resolution succeeded after DC01 was started](images/FS-TS-001/03-ping-and-dns-success-after-dc01-started.webp)

The subsequent FS01 domain-controller discovery and domain membership validation also succeeded. These implementation results are recorded in [FS-001 — File Server Deployment and Storage Provisioning](../06-File-Services/FS-001-Windows-Server-2022-File-Server-Deployment-and-Storage-Provisioning/FS-001-Windows-Server-2022-File-Server-Deployment-and-Storage-Provisioning.md).

**Validation limitation:** These tests confirmed reachability and DNS resolution at the time of retest. They do not constitute a continuous availability or service-monitoring test.

## Prevention and Lessons Learned

- Confirm that dependent VMs are powered on before running connectivity or domain-join tests.
- For a lab with one domain controller, remember that AD DS and DNS are unavailable when that VM is shut down.
- When a ping fails, inspect the source's IP configuration and the target VM's power state before changing network settings.
- Use a short validation sequence: check the VM state, ping the target IP, resolve the host name against the intended DNS server, and then test domain-controller discovery.
- Consider adding a second domain controller in a later lab milestone to explore redundancy and availability. A second DC is a design improvement, not a fix required for this incident.
- Record whether a VM is intentionally powered off or expected to be available before drawing conclusions from a failed test.

## References

### Related UbuntuPay lab documentation

- [FS-001 — File Server Deployment and Storage Provisioning](../06-File-Services/FS-001-Windows-Server-2022-File-Server-Deployment-and-Storage-Provisioning/FS-001-Windows-Server-2022-File-Server-Deployment-and-Storage-Provisioning.md)
- [AD-002 — Windows Server 2022 Domain Controller Deployment](../00-Deployment/AD-002-Windows-Server-2022-Domain-Controller-Deployment/AD-002-Windows-Server-2022-Domain-Controller-Deployment.md)
- [WS-001 — Windows 11 Workstation Deployment and Active Directory Domain Join](../00-Deployment/WS-001-Windows-11-Workstation-Deployment.md)
- [AD-TS-001 — Active Directory User Account Lockout](AD-TS-001-Active-Directory-User-Account-Lockout.md)
- [Case Documentation Template](../../00-Documentation-Standards/Case-Documentation-Template.md)

### Microsoft Learn

- [Test-NetConnection PowerShell reference](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)
- [Resolve-DnsName PowerShell reference](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname)
- [Hyper-V overview](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/overview)
