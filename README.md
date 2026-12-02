# IT Support | Technical Support Portfolio

Welcome to my hands-on IT Support portfolio.

I'm an IT support professional with previous experience in technical troubleshooting, customer support, incident resolution, and service desk operations.

This repository documents practical IT support scenarios completed in a virtualized Windows environment. Each project demonstrates technical troubleshooting, system administration, problem-solving, and the ability to investigate and resolve common IT support issues.

My goal is to demonstrate practical technical skills through documented troubleshooting procedures, verification results, and screenshot evidence.

**Career Focus:** Help Desk Technician | Service Desk Analyst | IT Support Specialist | Technical Support Specialist | Technical Analyst

**Long-Term Career Goal:** Identity and Access Management (IAM)

---

## Portfolio Overview

This portfolio currently includes **18 completed hands-on IT support labs** covering Windows administration, Active Directory, and networking.

| Technical Area | Completed Labs | Focus |
|---|---:|---|
| Active Directory Administration | 8 | User accounts, security groups, access management, and Group Policy |
| Windows Troubleshooting | 5 | System diagnostics, Event Viewer, Windows services, and permissions |
| Network Troubleshooting | 5 | TCP/IP, DNS, DHCP, network connectivity, and performance diagnostics |
| **Total** | **18** | **Hands-on IT Support Projects** |

All projects are performed within a virtualized environment using Windows Server 2025, Windows 11 Pro, and Oracle VirtualBox.

Each lab includes documented technical procedures and troubleshooting evidence.

---

## Technical Skills

### Operating Systems & Administration

- Windows 11 administration and troubleshooting
- Windows Server 2025 administration
- Windows services management
- Windows Update troubleshooting
- Windows user profile troubleshooting
- System performance diagnostics
- Windows event log investigation

### Active Directory & Access Management

- Active Directory Domain Services (AD DS)
- User account administration
- Password resets and account unlocks
- Security group management
- Employee onboarding and offboarding
- User provisioning and account deactivation
- Group Policy configuration and troubleshooting
- NTFS and shared folder permissions
- Windows domain joining
- Domain controller discovery
- Authentication infrastructure troubleshooting

### Networking

- TCP/IP configuration and troubleshooting
- IPv4 addressing and subnet troubleshooting
- Static and dynamic IP configuration
- DNS configuration, resolution, and troubleshooting
- DHCP Server installation and administration
- DHCP scope configuration and lease management
- APIPA identification and troubleshooting
- Network connectivity and latency diagnostics
- TCP port connectivity testing
- LDAP, Kerberos, and SMB port troubleshooting
- Windows Defender Firewall configuration
- Network adapter administration and troubleshooting
- Packet loss investigation
- Network path analysis

### Troubleshooting Tools & Technologies

- Windows PowerShell
- Command Prompt
- Event Viewer
- Task Manager
- Resource Monitor
- Windows Services
- Active Directory Users and Computers (ADUC)
- Group Policy Management
- Windows Server Manager
- DHCP Manager
- Windows Defender Firewall
- Oracle VirtualBox

**Command-Line & PowerShell Tools**

- `ipconfig`
- `ping`
- `tracert`
- `pathping`
- `nslookup`
- `nltest`
- `netstat`
- `Test-NetConnection`
- `Get-NetAdapter`
- `Get-NetTCPConnection`
- `Get-NetAdapterStatistics`
- `Get-CimInstance`
- `Get-Service`
- `gpresult`
- `icacls`

### Service Desk & Technical Support

- Incident investigation and troubleshooting
- Root cause analysis
- Account access troubleshooting
- Technical documentation
- User provisioning and access management
- Issue resolution and escalation
- Customer communication
- Service Desk operations
- Troubleshooting verification and recovery

---

## Home Lab Environment

My home lab is designed to simulate common enterprise IT environments and provide practical experience with Windows administration, Active Directory, and network troubleshooting.

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain Controller | Windows Server 2025 |
| Client Workstation | Windows 11 Pro |
| Active Directory Domain | mustafalab.local |
| Virtual Network | VirtualBox Internal Network (MustafaLab) |
| Domain Controller IP | 192.168.10.10 |
| Workstation IP | DHCP-assigned (192.168.10.100 currently) |
| DHCP Server | Windows Server 2025 |
| DHCP Address Pool | 192.168.10.100–192.168.10.150 |
| DNS Server | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |

The lab environment supports hands-on exercises involving:

- Active Directory administration
- User authentication and access management
- Group Policy configuration
- Windows endpoint troubleshooting
- DNS and DHCP administration
- TCP/IP connectivity troubleshooting
- Network service diagnostics
- System and network recovery

---

## Active Directory Labs

These projects demonstrate hands-on experience with Active Directory administration, user account management, access permissions, and Windows domain environments.

| Lab | Project | Skills Demonstrated |
|---|---|---|
| HD-001 | [Password Reset](Active-Directory/HD-001-Password-Reset.md) | Password administration |
| HD-002 | [Account Lockout & Unlock](Active-Directory/HD-002-Account-Lockout-Unlock.md) | Account troubleshooting |
| HD-003 | [Security Group Management](Active-Directory/HD-003-Security-Group-Management.md) | Group membership |
| HD-004 | [Shared Folder Permissions](Active-Directory/HD-004-Shared-Folder-Permissions.md) | NTFS and share permissions |
| HD-005 | [Employee Onboarding](Active-Directory/HD-005-Employee-Onboarding.md) | User provisioning |
| HD-006 | [Employee Offboarding](Active-Directory/HD-006-Employee-Offboarding.md) | Account deactivation |
| HD-007 | [Group Policy Management](Active-Directory/HD-007-Group-Policy-Management.md) | GPO configuration |
| HD-008 | [Windows 11 Domain Join](Active-Directory/HD-008-Windows-11-Domain-Join.md) | Domain authentication and connectivity |

---

## Windows Troubleshooting Labs

These projects focus on diagnosing and resolving common Windows operating system issues encountered in Help Desk and technical support environments.

| Lab | Project | Skills Demonstrated |
|---|---|---|
| WIN-001 | [High CPU Troubleshooting](Windows-Troubleshooting/WIN-001-High-CPU-Troubleshooting.md) | Performance diagnostics |
| WIN-002 | [Event Viewer Investigation](Windows-Troubleshooting/WIN-002-Event-Viewer-Investigation.md) | Windows event analysis |
| WIN-003 | [Windows Update Troubleshooting](Windows-Troubleshooting/WIN-003-Windows-Update-Troubleshooting.md) | Update and connectivity diagnostics |
| WIN-004 | [Windows Services Troubleshooting](Windows-Troubleshooting/WIN-004-Windows-Services-Troubleshooting.md) | Service troubleshooting |
| WIN-005 | [User Profile Permissions](Windows-Troubleshooting/WIN-005-User-Profile-Permissions-Troubleshooting.md) | NTFS permissions and PowerShell |

---

## Network Troubleshooting Labs

These projects demonstrate hands-on network troubleshooting, including IP configuration, DNS and DHCP administration, TCP port connectivity, and network performance diagnostics.

| Lab | Project | Skills Demonstrated |
|---|---|---|
| NET-001 | [IP Address Troubleshooting](Network-Troubleshooting/NET-001-IP-Address-Troubleshooting.md) | IPv4 configuration, subnet troubleshooting, and connectivity |
| NET-002 | [DNS Troubleshooting](Network-Troubleshooting/NET-002-DNS-Troubleshooting.md) | DNS resolution, troubleshooting, and domain controller discovery |
| NET-003 | [DHCP Configuration & Troubleshooting](Network-Troubleshooting/NET-003-DHCP-Configuration-Troubleshooting.md) | DHCP administration, APIPA troubleshooting, and connectivity recovery |
| NET-004 | [Network Connectivity & Port Troubleshooting](Network-Troubleshooting/NET-004-Network-Connectivity-Port-Troubleshooting.md) | TCP/IP diagnostics, LDAP port troubleshooting, Windows Firewall, and service connectivity |
| NET-005 | [Network Performance & Troubleshooting](Network-Troubleshooting/NET-005-Network-Performance-Troubleshooting.md) | Latency analysis, packet loss investigation, network adapter troubleshooting, and connectivity recovery |

---

## Upcoming Projects

I'm continuing to expand this portfolio with additional hands-on projects focused on modern IT support environments.

### Microsoft 365 & Cloud Administration

- Microsoft 365 user administration
- Microsoft 365 license management
- Microsoft Entra ID fundamentals
- Cloud-based account troubleshooting
- Multi-Factor Authentication (MFA) configuration and troubleshooting

### Hardware & Endpoint Support

- Hardware troubleshooting
- Printer and peripheral troubleshooting
- Device connectivity issues
- Windows endpoint diagnostics

### Service Desk & ITSM

- Incident ticket creation and documentation
- Service Desk ticket management
- Incident prioritization and escalation
- ITSM processes and workflows

### Identity & Access Management — Future Specialization

My long-term career goal is to transition into Identity and Access Management (IAM).

Future projects will expand on my Active Directory experience and introduce additional identity technologies and security concepts, including:

- Microsoft Entra ID administration
- Role-Based Access Control (RBAC)
- Identity lifecycle management
- Multi-Factor Authentication (MFA)
- Conditional Access
- Identity provisioning and deprovisioning
- Authentication protocols and identity security fundamentals

---

## Professional Background

My professional background combines previous hands-on IT support experience with customer service, incident investigation, and technical issue resolution.

In previous technical support roles, I supported users with Windows troubleshooting, account access issues, software problems, and technical support requests.

My experience includes working with Active Directory, ServiceNow, remote support technologies, and troubleshooting user access and workstation issues.

My more recent customer support experience strengthened my ability to investigate complex issues, manage escalations, document resolutions, and communicate effectively with customers.

I'm continuing to strengthen and expand my technical skills through practical labs, self-directed learning, and professional IT training.

---

## Portfolio Purpose

This repository demonstrates my commitment to maintaining and expanding my technical support skills through hands-on practice.

Rather than relying solely on coursework or theoretical knowledge, I use practical troubleshooting scenarios to demonstrate how I investigate problems, identify root causes, implement solutions, and verify successful resolution.

Each completed project includes technical documentation and screenshot evidence of the tasks performed.

My immediate career focus is on Help Desk, Service Desk, IT Support, and Technical Support opportunities, while continuing to develop the technical foundation needed for future specialization in Identity and Access Management.

**Current Portfolio: 18 completed hands-on IT Support labs across Active Directory Administration, Windows Troubleshooting, and Network Troubleshooting.**

**Next Focus: Microsoft 365 Administration, Cloud Identity, and Service Desk Operations.**
