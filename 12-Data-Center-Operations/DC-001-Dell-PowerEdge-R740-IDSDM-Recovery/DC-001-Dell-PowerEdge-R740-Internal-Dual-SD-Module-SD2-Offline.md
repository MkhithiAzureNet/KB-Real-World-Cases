# DC-001: Dell PowerEdge R740 – Internal Dual SD Module (IDSDM) SD2 Offline

## Summary

A Dell PowerEdge R740 reported that the second SD card in its Internal Dual SD Module (IDSDM), SD2, was offline. The IDSDM hardware assembly was replaced, but the SD2 alert persisted. A subsequent rebuild of the IDSDM mirror resolved the issue. The operator confirmed that the server returned to a healthy state and full IDSDM redundancy was restored.

## Environment

- Server: Dell PowerEdge R740
- Management interface: Dell iDRAC9 Enterprise
- Hypervisor: VMware ESXi 8.0 Update 3
- Affected component: Internal Dual SD Module (IDSDM), SD2
- Activity date: 8 December 2026
- Site and asset identifiers: omitted from this public case study

## Symptoms

The iDRAC health dashboard reported a system warning/critical condition associated with removable flash media. The event log included:

- `Internal Dual SD Module SD2 is offline.`
- `Internal Dual SD Module redundancy is lost.`

The supplied screenshots show Storage Health as healthy while overall System Health reported a warning or critical condition.

## Investigation

1. Reviewed the iDRAC dashboard and recent system event log.
2. Identified the Internal Dual SD Module (IDSDM) and confirmed that SD2 was reported offline.
3. Attended the data center to investigate the physical server hardware.
4. Replaced the IDSDM hardware assembly that hosts the SD modules.
5. Rechecked iDRAC health. The SD2 fault remained after the assembly replacement.
6. Performed a rebuild of the IDSDM mirror/redundancy.

The exact menu path or firmware workflow used to initiate the rebuild was not captured in the supplied evidence and is therefore not inferred here.

## Root Cause

The confirmed fault condition was that iDRAC reported IDSDM SD2 offline and loss of IDSDM redundancy. Replacing the IDSDM hardware assembly alone did not clear the alert. The issue was resolved after the subsequent IDSDM mirror/redundancy rebuild.

The precise underlying component-level cause of the original SD2 fault was not conclusively isolated from the available diagnostics.

## Resolution

- Replaced the IDSDM hardware assembly.
- Because the SD2 alert persisted, performed an IDSDM mirror/redundancy rebuild.
- Confirmed that the server returned to a healthy state and full IDSDM redundancy was restored.

**Terminology note:** The operator described the corrective operation as a RAID rebuild. This document refers to it as an IDSDM mirror/redundancy rebuild to distinguish the mirrored SD-card subsystem from a conventional disk-array RAID virtual disk.

## Validation

The operator confirmed that recovery was complete and full redundancy was restored.

The supplied post-recovery iDRAC screenshot shows:

- `SYSTEM IS HEALTHY`
- Storage Health: `Healthy`
- Event log entry: `Internal Dual SD Module SD2 is online.`

The event history also contains earlier fault entries. The operator confirmed that the final live state was fully recovered.

## Prevention and Lessons Learned

- Review both individual IDSDM card status and mirror/redundancy status rather than relying only on the overall server health summary.
- After replacing an IDSDM component, verify the mirror state and follow the platform-supported procedure to restore redundancy.
- Allow the rebuild to complete before declaring the incident resolved.
- Validate the final live state in iDRAC and retain relevant event-log evidence.
- Redact hostnames, service tags, management addresses, MAC addresses, rack labels and personal information before publishing evidence.

## References

- [Dell – About IDSDM (iDRAC9 User's Guide)](https://www.dell.com/support/manuals/en-re/oth-r740xd2/idrac9_7.xx_ug_14g/about-idsdm?guid=guid-99225e5f-b1ac-425c-b4a6-8222922e8601&lang=en-us)
- [Dell – PowerEdge R740: Internal SD card replacement](https://www.dell.com/support/resources/en-us/3dviewer/ic14000r740002301a/how-to-replace-the-internal-sd-card-on-a-poweredge-r740-25x16)
- [Dell – Internal Dual SD Module technical white paper](https://i.dell.com/sites/csdocuments/Business_solutions_whitepapers_Documents/en/poweredge-idsdm-whitepaper-en.pdf)

## Evidence

All evidence below has been sanitised for public portfolio use. Identifying management information, personal identification and rack/server labels have been obscured.

### Before remediation – SD2 offline

![iDRAC reports SD2 offline](images/01-idsdm-sd2-offline.png)

### Fault state – IDSDM redundancy lost

![iDRAC reports IDSDM redundancy lost](images/02-idsdm-redundancy-alert.png)

### After remediation – system healthy

![iDRAC reports system healthy and SD2 online](images/03-idsdm-healthy-after-recovery.png)

### Physical server and IDSDM hardware

![Server rear panel](images/04-server-rear-panel.png)

![Server chassis](images/05-server-chassis.png)

![Server rack view](images/06-server-rack-view.png)

![IDSDM hardware assembly](images/07-idsdm-hardware-assembly.png)

![Server internal view](images/08-server-internal-view.png)

---

**Document status:** Final – full recovery and IDSDM redundancy confirmed by the operator.
