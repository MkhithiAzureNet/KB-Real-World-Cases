# DC-002: Dell PowerEdge R640 – Cooling Fan Fault and Replacement

## Summary

A Dell PowerEdge R640 reported a cooling fan fault through iDRAC. The server event log recorded fan configuration mismatch alerts for Fan 1A and Fan 1B. The server was attended to physically at the data center. It was powered down and disconnected from power, removed from the cabinet, and opened to access the cooling fan assembly. The affected fan was replaced with a matching high-performance fan. The issue was resolved following the replacement.

## Environment

- Server: Dell PowerEdge R640
- Management interface: Dell iDRAC9 Enterprise
- iDRAC firmware shown in the supplied screenshot: 7.00.00.185
- Affected subsystem: Server cooling fan assembly
- Activity date: 3 December 2026 (based on the iDRAC event timestamp)
- Site, rack and asset identifiers: intentionally omitted

## Symptoms

The iDRAC dashboard reported a critical system health condition. The recent event log included:

- `Fan 1A configuration mismatch.`
- `Fan 1B configuration mismatch.`

The dashboard screenshot showed Storage Health as healthy while overall System Health was critical.

## Investigation

1. Reviewed the iDRAC health dashboard and recent event log.
2. Identified fan configuration mismatch events relating to Fan 1A and Fan 1B.
3. Attended the data center cabinet to inspect the physical server.
4. Powered down the server and disconnected its power connections before removing it from the cabinet.
5. Removed the server from the cabinet and opened the chassis to access the internal fan assembly.
6. Inspected the fan modules and selected a matching high-performance replacement fan.

The available evidence confirms the logged fan mismatch alerts and the physical replacement activity. It does not conclusively establish whether the mismatch was caused by a failed fan, an incompatible fan, or another fan-related condition.

## Root Cause

The confirmed fault condition was an iDRAC-reported fan configuration mismatch involving Fan 1A and Fan 1B.

The precise underlying cause of the mismatch was not independently established from the available diagnostics. The case is therefore documented as a fan fault/configuration mismatch rather than attributing it to a specific failed component without further evidence.

## Resolution

- Shut down and disconnected the server from power.
- Removed the server from the cabinet and opened the chassis to access the cooling fan assembly.
- Replaced the affected fan with a matching high-performance fan.
- The reported fan issue was resolved.

The exact fan part number and the specific slot in which the replacement was installed were not recorded in the supplied information and are not inferred here.

## Validation

The operator confirmed that the issue was resolved after installation of the matching high-performance fan.

A post-replacement iDRAC screenshot or event-log capture was not supplied with this case. The final outcome is therefore recorded as operator-confirmed resolution; a specific post-replacement health status or fan RPM is not claimed.

## Prevention and Lessons Learned

- Review iDRAC hardware health and event logs to identify the affected fan and any configuration mismatch alerts.
- Use a replacement fan that is compatible with the server model and required performance specification.
- Follow the vendor's service procedure and site change/safety controls before removing power or opening a server chassis.
- Confirm fan seating and verify that the server recognises the replacement fan after power is restored.
- Recheck iDRAC system health and the event log after replacement; confirm that active fan faults have cleared.
- Redact service tags, management IP addresses, MAC addresses, rack labels, cable labels, asset identifiers and other sensitive details before publishing evidence.

## References

- [Dell – PowerEdge R640 Support](https://www.dell.com/support/product-details/en-us/product/poweredge-r640/overview)
- [Dell – PowerEdge R640 Installation and Service Manual](https://www.dell.com/support/home/en-us/product-support/product/poweredge-r640/docs)

## Evidence

The following evidence has been sanitised for public portfolio use. Server management identifiers, rack labels, cable labels and asset/vendor identifiers have been obscured where present.

### iDRAC fault evidence

![iDRAC fan configuration mismatch alerts](images/01-idrac-fan-fault.png)

### Physical server access

![Server removed from cabinet](images/02-server-removed-from-rack.png)

### Internal fan assembly

![Server internal fan layout](images/03-server-internal-fan-layout.png)

### High-performance fan modules

![High-performance fan modules](images/04-high-performance-fan-modules.png)

### Server internal view

![Server internal view](images/05-server-internal-view.png)

---

**Document status:** Final draft – operator-confirmed resolution. Post-replacement iDRAC health evidence was not provided.
