# Active Directory — File Services

File Services documentation for the UbuntuPay Active Directory lab.

## Implementations

- [FS-001 — Domain-Joined File Server Deployment and Dedicated Storage Provisioning](FS-001-Windows-Server-2022-File-Server-Deployment-and-Storage-Provisioning/)

## Troubleshooting

- [FS-TS-001 — DC01 Powered Off During File Server Connectivity Validation](../05-Troubleshooting/FS-TS-001-DC01-Powered-Off-During-File-Server-Connectivity-Validation.md)

## Current implementation state

FS01 is domain joined, the File Server role is installed, and the dedicated `E:\DepartmentData` NTFS volume is healthy. Departmental folders, SMB shares, AGDLP permissions, and end-user access tests are the next implementation activities.
