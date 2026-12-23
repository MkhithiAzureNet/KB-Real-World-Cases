# FS-001 — File Server Deployment and Storage Provisioning

Implementation record for deploying FS01 as a domain-joined Windows Server 2022 member server and preparing its dedicated data volume.

## Documents

- [FS-001 — Deploying a Domain-Joined File Server and Provisioning Dedicated Data Storage](FS-001-Windows-Server-2022-File-Server-Deployment-and-Storage-Provisioning.md)
- [FS-TS-001 — DC01 Powered Off During File Server Connectivity Validation](../../05-Troubleshooting/FS-TS-001-DC01-Powered-Off-During-File-Server-Connectivity-Validation.md)

## Implementation state

- FS01 is joined to `ad.ubuntupay.test` and located in the Servers OU.
- The Windows File Server role is installed.
- A 40 GB dynamically expanding VHDX is attached, initialized as GPT, and formatted as NTFS.
- The data volume is `E:`, labelled `DepartmentData`, and was verified Healthy.
- Departmental folders, SMB shares, AGDLP mapping, share permissions, NTFS permissions, and employee access tests are outstanding follow-on work.

## Related lab documentation

- [AD-002 — Domain Controller Deployment](../../00-Deployment/AD-002-Windows-Server-2022-Domain-Controller-Deployment/AD-002-Windows-Server-2022-Domain-Controller-Deployment.md)
- [WS-001 — Workstation Deployment and Domain Join](../../00-Deployment/WS-001-Windows-11-Workstation-Deployment.md)
- [AD-003 — Organizational Structure and User Provisioning Preparation](../../01-User-Management/AD-003-Organizational-Structure-and-User-Provisioning-Preparation/AD-003-Organizational-Structure-and-User-Provisioning-Preparation.md)
- [AD-004 — Automated Active Directory User Provisioning](../../01-User-Management/AD-004-Automated-User-Provisioning/AD-004-Automated-Active-Directory-User-Provisioning.md)
- [AD-006 — Group Policy Management and Workstation Security Baseline](../../02-Group-Policy/AD-006-Group-Policy-Management-and-Workstation-Security-Baseline/AD-006-Group-Policy-Management-and-Workstation-Security-Baseline.md)
- [Active Directory index](../../README.md)

## Evidence

Supporting implementation screenshots are stored in [images/](images/).
