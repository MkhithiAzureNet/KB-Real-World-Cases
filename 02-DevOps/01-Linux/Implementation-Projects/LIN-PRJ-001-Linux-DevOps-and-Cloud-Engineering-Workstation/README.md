# LIN-PRJ-001 - Linux DevOps and Cloud Engineering Workstation

## Executive Summary

Established the initial Linux-based engineering environment on a Windows workstation using Windows Subsystem for Linux (WSL 2) and Ubuntu 26.04.1 LTS. The work covered Ubuntu initialisation, package maintenance, installation of foundational command-line and development utilities, verification of WSL 2 and systemd, assessment of available CPU and memory resources, and creation of a dedicated engineering workspace.

The resulting environment provides a Linux foundation for subsequent cloud engineering, Infrastructure as Code, containerisation, Kubernetes, automation, and CI/CD work.

### Delivery Highlights

- Installed and initialised Ubuntu 26.04.1 LTS under WSL 2.
- Updated Ubuntu package metadata and upgraded installed packages.
- Installed Git, Python 3, pip, virtual-environment support, curl, wget, jq, tree, OpenSSH client, build tools, and supporting utilities.
- Verified WSL 2 operation and confirmed systemd was already running as PID 1.
- Reviewed systemd status and registered service unit files.
- Assessed WSL CPU, memory, and swap visibility without applying custom resource limits.
- Created a structured Linux engineering workspace under the Linux user's home directory.
- Verified the directory tree and ownership.

**Technologies:** Windows 11, Windows Terminal, WSL 2, Ubuntu 26.04.1 LTS, APT, systemd, Bash, Git, Python 3.

**Scope boundary:** This milestone establishes the workstation foundation only. Terraform, Azure CLI, AWS CLI, Docker, Kubernetes, Ansible, Helm, VS Code integration, GitHub SSH authentication, and CI/CD tooling have not yet been installed or configured as part of this implementation.

---

## 1. Document Information

| Field | Details |
|---|---|
| Project ID | LIN-PRJ-001 |
| Implementation ID | LIN-IMP-001 |
| Project | Linux DevOps and Cloud Engineering Workstation |
| Workstream | DevOps / Linux Engineering |
| Related requirement | User-directed objective; no separate requirement document supplied |
| Environment or scope | Local Windows workstation running Ubuntu through WSL 2 |
| Region or location | Not applicable - local workstation |
| Implementation approach | WSL command line, Ubuntu APT package manager, Bash and PowerShell verification |
| Status | Foundation milestone completed and verified; wider workstation build remains in progress |
| Implementation date | 15 December 2026 |

## 2. Implementation Objective

Build a reliable Linux environment on the existing Windows workstation to support practical DevOps and cloud engineering activities.

The implementation establishes a clean Ubuntu environment, installs foundational Linux development utilities, verifies the WSL 2 and systemd operating state, reviews available virtualised resources, and creates a consistent directory structure for future engineering projects.

The intended future use includes:

- Linux administration and command-line operations.
- Cloud engineering with Azure and AWS.
- Infrastructure as Code using Terraform and Bicep.
- Container development using Docker.
- Container orchestration using Kubernetes and Helm.
- Configuration management and automation using Ansible, Bash, and Python.
- Source control and CI/CD workflows using Git and GitHub.

**Out of scope for this milestone:** Installation and configuration of the cloud, container, orchestration, and CI/CD toolchains listed above. These will be recorded as separate implementation activities when completed and validated.

## 3. Original Requirements

The implementation was initiated to establish a dedicated Linux environment for hands-on DevOps and cloud engineering work.

The requirements for this milestone were:

1. Install Ubuntu using Windows Subsystem for Linux.
2. Create a default Linux user account.
3. Update Ubuntu and upgrade installed packages.
4. Install essential command-line, development, networking, and scripting utilities.
5. Verify that Ubuntu runs on WSL 2.
6. Verify systemd operation and inspect registered Linux services.
7. Assess the CPU, memory, and swap resources visible to WSL.
8. Create an organised Linux workspace for projects, labs, scripts, repositories, and documentation.
9. Capture implementation evidence and validate the resulting configuration.

No formal business request or external design document was provided. The scope above records the implementation objective agreed for this engineering workstation.

## 4. Architecture and Configuration

### 4.1 Workstation Platform

| Component | Observed configuration |
|---|---|
| Host operating system | Windows 11 |
| Windows version reported | 10.0.26300.10251 |
| WSL version | 3.0.5.0 |
| Linux kernel | 6.18.58.1-1 |
| WSLg version | 1.0.79 |
| Linux distribution | Ubuntu 26.04.1 LTS |
| Ubuntu release codename | resolute |
| WSL distribution version | 2 |
| Default WSL distribution | Ubuntu |
| Linux init process | systemd |

### 4.2 Host and WSL Resource Assessment

The Windows host reported 16,595,546,112 bytes of physical memory and 14 logical processors. This is approximately 16 GB of installed RAM.

The Linux environment reported the following at the time of validation:

| Resource | Observed value |
|---|---:|
| Logical processors visible to Ubuntu | 14 |
| Memory visible to Ubuntu | 7.5 GiB |
| Memory used at time of check | 527 MiB |
| Memory available at time of check | 7.0 GiB |
| Swap visible to Ubuntu | 2.0 GiB |

No custom WSL resource limits were applied during this milestone. No `.wslconfig` file was created or modified as part of this work. The resource figures above are observations from the validation session and may change with host and WSL workload conditions.

### 4.3 Installed Foundational Utilities

The following packages were requested through APT:

| Package or utility | Intended use |
|---|---|
| build-essential | Compiler and build toolchain |
| git | Source control |
| curl and wget | HTTP requests and file retrieval |
| unzip and zip | Archive management |
| jq | JSON processing |
| tree | Directory structure inspection |
| nano and vim | Terminal text editing |
| ca-certificates | Trusted certificate authorities |
| gnupg | GPG key management |
| lsb-release | Distribution information |
| software-properties-common | APT repository management utilities |
| openssh-client | SSH client functionality |
| python3 | Python runtime |
| python3-pip | Python package installer |
| python3-venv | Isolated Python environments |

Observed versions from the validation session:

| Utility | Reported version |
|---|---|
| Git | 2.53.0 |
| Python | 3.14.4 |
| curl | 8.18.0 |
| jq | 1.8.1 |

### 4.4 Linux Engineering Workspace

The following directory structure was created under the Linux user's home directory. The username is represented generically here for public documentation.

```text
/home/<linux-user>/
├── documentation/
├── github/
├── labs/
├── projects/
│   ├── ansible/
│   ├── aws/
│   ├── azure/
│   ├── docker/
│   ├── kubernetes/
│   └── terraform/
└── scripts/
    ├── bash/
    └── python/
```

The workspace separates project-specific work, automation scripts, GitHub repositories, labs, and technical documentation.

## 5. Implementation Activities

### 5.1 Ubuntu Installation and Initialisation

Ubuntu was installed through WSL. The distribution was launched and provisioned, and a default Unix user account was created.

The user account was created successfully. The password is intentionally excluded from this document and must never be included in screenshots or repository content.

![Ubuntu WSL installation and initialisation](images/LIN-IMP-001/01-wsl-ubuntu-initialisation.webp)

### 5.2 Update Package Metadata

The APT package index was refreshed:

```bash
sudo apt update
```

APT successfully contacted the configured Ubuntu repositories and retrieved package metadata. The terminal output reported that 204 packages could be upgraded before the upgrade operation was run.

![APT package metadata update](images/LIN-IMP-001/02-apt-package-index-update.webp)

### 5.3 Upgrade Installed Packages

Installed packages were upgraded:

```bash
sudo apt upgrade -y
```

The package upgrade operation completed and package triggers were processed.

![APT package upgrade](images/LIN-IMP-001/03-apt-package-upgrade.webp)

### 5.4 Install Essential Engineering Utilities

The foundational package set was installed:

```bash
sudo apt install -y \
  build-essential \
  git \
  curl \
  wget \
  unzip \
  zip \
  jq \
  tree \
  nano \
  vim \
  ca-certificates \
  gnupg \
  lsb-release \
  software-properties-common \
  openssh-client \
  python3 \
  python3-pip \
  python3-venv
```

The installation completed. The following commands were then used to verify key utilities:

```bash
git --version
python3 --version
curl --version
jq --version
lsb_release -a
```

The observed versions are recorded in Section 4.3. The distribution check reported Ubuntu 26.04.1 LTS, release 26.04, codename resolute.

![Installation of essential engineering utilities](images/LIN-IMP-001/04-install-essential-utilities.webp)

![Verification of installed utilities and Ubuntu release](images/LIN-IMP-001/05-verify-installed-utilities.webp)

### 5.5 Verify WSL 2

The following commands were executed in Windows PowerShell:

```powershell
wsl --version
wsl --list --verbose
wsl --status
```

The output confirmed WSL version 3.0.5.0, Ubuntu as the default distribution, and Ubuntu running with distribution version 2.

The status output also indicated that WSL 1 was not supported by the current machine configuration. This did not prevent the required WSL 2 environment from operating and no WSL 1 conversion was required.

![WSL version details](images/LIN-IMP-001/06-wsl-version-details.webp)

![Ubuntu distribution running on WSL 2](images/LIN-IMP-001/07-ubuntu-wsl2-status.webp)

### 5.6 Verify systemd and Linux Services

Inside Ubuntu, the PID 1 process was checked:

```bash
ps -p 1 -o comm=
```

The command returned:

```text
systemd
```

Systemd was already running; no change to `/etc/wsl.conf` was required for this environment.

The following commands were also executed:

```bash
systemctl status
systemctl list-unit-files --type=service
```

The systemd status output reported the system as running, with 364 units loaded, zero queued jobs, and zero failed units at the time of inspection. The service unit-file listing returned registered service entries, including enabled and static units.

A WSL shutdown was also issued from PowerShell during the verification process:

```powershell
wsl --shutdown
```

![PID 1 check confirming systemd](images/LIN-IMP-001/08-verify-systemd-process.webp)

![WSL shutdown command](images/LIN-IMP-001/09-wsl-shutdown.webp)

![systemd operational status](images/LIN-IMP-001/10-systemd-status.webp)

![Registered Linux service unit files](images/LIN-IMP-001/11-systemd-service-unit-files.webp)

### 5.7 Assess WSL Resource Visibility

The following commands were executed inside Ubuntu:

```bash
nproc
free -h
```

Ubuntu reported 14 logical processors, 7.5 GiB total memory, and 2.0 GiB swap. These figures were recorded without changing WSL resource configuration.

![CPU, memory, and swap assessment](images/LIN-IMP-001/12-wsl-resource-assessment.png)

### 5.8 Establish the Linux Home Working Directory

The shell initially opened in the mounted Windows System32 directory:

```text
/mnt/c/Windows/System32
```

The working directory was changed to the Linux user's home directory:

```bash
cd ~
pwd
```

The resulting path was:

```text
/home/<linux-user>
```

This home directory is the intended location for Linux-native engineering projects and repositories.

![Change to the Linux home working directory](images/LIN-IMP-001/13-linux-home-directory.webp)

### 5.9 Create the Engineering Workspace

The directory structure was created with:

```bash
mkdir -p projects/{azure,aws,terraform,docker,kubernetes,ansible} \
scripts/{bash,python} \
github \
labs \
documentation
```

The resulting directory tree was inspected:

```bash
tree -d -L 3 ~
```

The command reported 14 directories, including the home directory, project categories, script categories, and top-level workspace folders.

Directory ownership and permissions were inspected with:

```bash
ls -la ~
```

The created workspace directories were shown as owned by the Linux user account.

![Creation of engineering workspace directories](images/LIN-IMP-001/14-create-engineering-workspace.webp)

![Workspace directory tree verification](images/LIN-IMP-001/15-verify-workspace-tree.webp)

![Directory ownership and permissions verification](images/LIN-IMP-001/16-verify-directory-permissions.webp)

## 6. Validation and Results

| Validation | Result |
|---|---|
| Ubuntu installation and initial user provisioning | Completed; Ubuntu launched successfully |
| APT package index update | Completed successfully |
| APT package upgrade | Completed; package processing finished |
| Essential utilities installation | Completed |
| Git version check | Verified - 2.53.0 |
| Python version check | Verified - 3.14.4 |
| curl version check | Verified - 8.18.0 |
| jq version check | Verified - 1.8.1 |
| Ubuntu release check | Verified - Ubuntu 26.04.1 LTS |
| WSL version check | Verified - WSL 3.0.5.0 |
| Ubuntu distribution version | Verified - WSL 2 |
| PID 1 process | Verified - systemd |
| systemd status | Verified - running; 364 units loaded; zero failed units at time of check |
| systemd service unit-file listing | Command executed; registered service entries returned |
| CPU visibility | Verified - 14 logical processors |
| Memory and swap visibility | Verified - 7.5 GiB memory and 2.0 GiB swap |
| Home directory | Verified - Linux home directory reached using `cd ~` and `pwd` |
| Workspace creation | Verified - 14 directories reported by `tree -d -L 3 ~` |
| Directory ownership | Verified - created directories owned by the Linux user |

### Validation Commands or Procedures

**Windows PowerShell:**

```powershell
wsl --version
wsl --list --verbose
wsl --status
Get-CimInstance Win32_ComputerSystem |
  Select-Object TotalPhysicalMemory, NumberOfLogicalProcessors
wsl --shutdown
```

**Ubuntu:**

```bash
sudo apt update
sudo apt upgrade -y

git --version
python3 --version
curl --version
jq --version
lsb_release -a

ps -p 1 -o comm=
systemctl status
systemctl list-unit-files --type=service

nproc
free -h

cd ~
pwd
tree -d -L 3 ~
ls -la ~
```

**Validation limitations:**

- The service unit-file output was inspected as a listing; this milestone did not test or configure every individual service.
- Resource values represent a point-in-time observation and are not a performance benchmark.
- No custom WSL memory, CPU, or swap limits were applied.
- No cloud deployment, container workload, Kubernetes cluster, CI/CD pipeline, or end-to-end application workload was tested.
- The successful installation of foundational packages does not establish that future cloud and DevOps toolchains are installed.

## 7. Challenges and Lessons Learned

### 7.1 Ubuntu Initially Opened in the Windows System32 Mount

- **Observed:** The Ubuntu shell initially opened at `/mnt/c/Windows/System32`.
- **Resolution:** Changed to the Linux home directory using `cd ~` and confirmed the location with `pwd`.
- **Lesson:** Keep Linux-native development projects in the WSL Linux filesystem, rather than working inside Windows system directories.

### 7.2 WSL 1 Support Message

- **Observed:** `wsl --status` reported that WSL 1 was not supported by the current machine configuration.
- **Resolution:** No corrective action was required because Ubuntu was already running as WSL 2.
- **Lesson:** Validate the distribution's version with `wsl --list --verbose`; a WSL 1 support message does not indicate that a WSL 2 distribution has failed.

### 7.3 systemd Was Already Running

- **Observed:** The PID 1 check returned `systemd`.
- **Resolution:** No `/etc/wsl.conf` modification was necessary. systemd status was checked with `systemctl status`.
- **Lesson:** Verify the current state before changing configuration. Avoid unnecessary changes when the required service manager is already active.

## 8. Security Considerations and Outstanding Work

### Security Considerations

- The Linux account password was configured during initialisation but is not recorded in this document.
- Do not commit passwords, private SSH keys, access tokens, cloud credentials, or other secrets to the repository.
- Screenshots included in this evidence package have been reviewed for and redacted to remove the identifiable local username and workstation hostname where detected. Review them again before publishing.
- Use the Linux home directory for project files and apply appropriate ownership and permissions.
- Future cloud CLI authentication should use supported secure authentication methods and must not place credentials in scripts or source control.
- Keep the Ubuntu distribution and installed packages maintained with appropriate security updates.

### Outstanding Work

The following items are outside the completed scope of this milestone:

- Configure and validate VS Code Remote - WSL integration.
- Configure Git identity and GitHub authentication using SSH.
- Install and validate Azure CLI and AWS CLI.
- Install and validate Terraform and Bicep tooling.
- Install and validate Docker.
- Install kubectl, Helm, and a local Kubernetes environment if required.
- Install Ansible and extend Bash/Python automation tooling.
- Review whether custom WSL resource limits are required after observing actual workloads.
- Update this project record as subsequent implementation milestones are completed.

## 9. Final Outcome

The initial Linux engineering workstation foundation was successfully established.

Ubuntu 26.04.1 LTS is running under WSL 2. The operating system was updated, foundational engineering utilities were installed, and key package versions were verified. systemd was confirmed as the active PID 1 process, and its operational status and registered service units were inspected.

The WSL resource visibility was assessed without applying custom resource limits. A structured engineering workspace was created under the Linux home directory, and the resulting directory tree and ownership were verified.

**Milestone outcome:** Completed and verified for the scope defined in this document.

**Overall project status:** In progress. Additional cloud, DevOps, container, automation, and development tools will be implemented and documented as subsequent milestones. This workstation foundation has not been represented as a complete DevOps toolchain or a production-ready platform.

## 10. Related Documentation

- [KB Repository Documentation Standards](../../../../00-Documentation-Standards/README.md)
- [Implementation Project Template](../../../../00-Documentation-Standards/Implementation-Project-Template.md)
- [Microsoft Learn - WSL development environment](https://learn.microsoft.com/en-us/windows/wsl/setup/environment)
- [Microsoft Learn - WSL systemd support](https://learn.microsoft.com/en-us/windows/wsl/systemd)
- [Microsoft Learn - WSL configuration](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)
- [Ubuntu Documentation](https://documentation.ubuntu.com/)

## 11. Evidence

Sanitised implementation screenshots are stored in [`images/LIN-IMP-001/`](images/LIN-IMP-001/). Only evidence that supports the documented implementation should be committed.

| Evidence ID | Evidence description | Filename |
|---|---|---|
| LIN-EV-001 | Ubuntu WSL installation and initial user provisioning | `01-wsl-ubuntu-initialisation.webp` |
| LIN-EV-002 | APT package metadata update | `02-apt-package-index-update.webp` |
| LIN-EV-003 | APT package upgrade | `03-apt-package-upgrade.webp` |
| LIN-EV-004 | Installation of essential engineering utilities | `04-install-essential-utilities.webp` |
| LIN-EV-005 | Verification of Git, Python, curl, jq, and Ubuntu release | `05-verify-installed-utilities.webp` |
| LIN-EV-006 | WSL version details | `06-wsl-version-details.webp` |
| LIN-EV-007 | Ubuntu distribution running on WSL 2 | `07-ubuntu-wsl2-status.webp` |
| LIN-EV-008 | PID 1 check confirming systemd | `08-verify-systemd-process.webp` |
| LIN-EV-009 | WSL shutdown command | `09-wsl-shutdown.webp` |
| LIN-EV-010 | systemd operational status | `10-systemd-status.webp` |
| LIN-EV-011 | Registered Linux service unit files | `11-systemd-service-unit-files.webp` |
| LIN-EV-012 | CPU, memory, and swap assessment | `12-wsl-resource-assessment.png` |
| LIN-EV-013 | Change to the Linux home working directory | `13-linux-home-directory.webp` |
| LIN-EV-014 | Creation of engineering workspace directories | `14-create-engineering-workspace.webp` |
| LIN-EV-015 | Workspace directory tree verification | `15-verify-workspace-tree.webp` |
| LIN-EV-016 | Directory ownership and permissions verification | `16-verify-directory-permissions.webp` |

---

**Implementation:** LIN-IMP-001 - Linux DevOps and Cloud Engineering Workstation Foundation
**Project:** LIN-PRJ-001 - Linux DevOps and Cloud Engineering Workstation
**Status:** Foundation milestone completed and verified; overall project in progress
