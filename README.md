# Enterprise Linux Infrastructure, Network Services & Cloud Administration

## Project Overview

This project demonstrates the design, implementation, configuration, and administration of an enterprise-style Linux server infrastructure using **Rocky Linux 10.3**.

The project focuses on Linux system administration, network services, security hardening, storage management, backup automation, and infrastructure monitoring.

A two-virtual-machine lab environment is used to implement and test the infrastructure.

## Lab Environment

| Component | Configuration |
|---|---|
| Server OS | Rocky Linux 10.3 |
| Client OS | CentOS 7 |
| Virtualization | Oracle VirtualBox |
| Server hostname | linux-server.enterprise.local |
| Server IP | 10.50.10.10/24 |
| Client IP | 10.50.10.100/24 (DHCP) |
| Network | 10.50.10.0/24 |
| Domain | enterprise.test |

## Technologies & Services

- **Linux Administration:** Users, groups, permissions, SSH and system administration
- **DNS:** BIND DNS server
- **DHCP:** Kea DHCP server
- **Web Server:** Nginx
- **Centralized Logging:** Rsyslog
- **Time Synchronization:** Chrony NTP
- **Storage Management:** LVM and XFS
- **Security:** SELinux and Firewalld
- **Backup Management:** Bash backup scripts and compressed archives
- **Task Scheduling:** Cron and systemd timers

## Project Implementation Progress

### Stage 1 – Rocky Linux Installation and Server Foundation
- Installed and configured Rocky Linux.
- Established the server environment and hostname.
- Prepared the virtual network interfaces.

### Stage 2 – Linux Users, Groups and Permissions
- Practised Linux user and group administration.
- Configured file and directory permissions.

### Stage 3 – SSH Security and Firewall Configuration
- Configured SSH remote administration.
- Applied firewall rules using Firewalld.
- Maintained SELinux in enforcing mode.

### Stage 4 – Linux Network Administration
- Configured static network addressing.
- Worked with NetworkManager and network interfaces.
- Tested connectivity between virtual machines.

### Stage 5 – Enterprise Network Services
- Configured BIND DNS with forward and reverse lookup zones.
- Installed and configured Kea DHCP.
- Deployed an Nginx web server.
- Configured centralized logging using Rsyslog.
- Implemented time synchronization using Chrony.
- Tested services from the CentOS client.

### Stage 6 – Advanced Linux Administration

**6.1 – Storage Management**
- Added a virtual disk.
- Created an LVM physical volume, volume group and logical volume.
- Formatted the logical volume with XFS.
- Configured persistent mounting through `/etc/fstab`.
- Extended the logical volume and filesystem.

**6.2 – SELinux Administration**
- Verified SELinux enforcing mode.
- Configured file security contexts for Nginx.
- Investigated and resolved SELinux access issues.

**6.3 – Backup Management**
- Created structured backup directories.
- Developed a Bash backup script.
- Backed up important system and service configurations.
- Validated compressed backup archives.
- Tested file restoration.

**6.4 – Task Scheduling**
- Configured and tested Cron jobs.
- Created a systemd oneshot backup service.
- Created and enabled a daily systemd backup timer.
- Verified scheduled backup execution.

## Current Project Status

| Stage | Status |
|---|---|
| Stage 1 – Server Foundation | Completed |
| Stage 2 – Users and Permissions | Completed |
| Stage 3 – SSH and Firewall | Completed |
| Stage 4 – Network Administration | Completed |
| Stage 5 – Enterprise Network Services | Completed |
| Stage 6 – Advanced Linux Administration | Completed |
| Stage 7 – Monitoring, Security and Alerts | Planned / In Progress |
| Stage 8 – Cisco GNS3 Integration and Automation | Planned |
| Stage 9 – AWS Cloud Infrastructure | Planned |
| Stage 10 – Hybrid Cloud and Portfolio | Planned |

## Repository Structure

```text
enterprise-linux-infrastructure/
├── README.md
├── docs/
├── screenshots/
├── configurations/
├── scripts/
└── LICENSE
```

## Learning Outcomes

Through this project, I am developing practical experience in:

- Linux server installation and administration.
- Enterprise network service deployment.
- DNS and DHCP configuration and troubleshooting.
- Linux storage and filesystem management.
- Server security using SELinux and Firewalld.
- Bash scripting and backup automation.
- Cron and systemd service scheduling.
- Troubleshooting and validating infrastructure services.

## Future Improvements

- Implement system resource and service monitoring.
- Develop automated monitoring and alerting scripts.
- Integrate Linux infrastructure with Cisco GNS3.
- Explore AWS cloud networking and server deployment.
- Build a hybrid infrastructure environment.

## Author

**Aspiring Network and Security Engineer**

GitHub: [WalakuluArachchiLakshitha](https://github.com/WalakuluArachchiLakshitha)

---

*This repository documents the actual implementation progress of my hands-on enterprise Linux infrastructure project. Future stages will be updated as they are completed and tested.*
