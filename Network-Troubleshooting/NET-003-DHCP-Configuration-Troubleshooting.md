# NET-003 — DHCP Configuration & Troubleshooting

## Lab Overview

**Ticket ID:** NET-003  
**Category:** Network Troubleshooting  
**Environment:** Windows Server 2025 / Windows 11 Pro / Oracle VirtualBox  
**Workstation:** MUSTAFA-PC01  
**Domain:** mustafalab.local  
**Affected User:** Sarah Johnson — Sales Department  
**Status:** Resolved

## Help Desk Scenario

A simulated employee reported being unable to connect to company network resources after the workstation failed to obtain an IP address automatically.

The issue was reproduced by intentionally stopping the DHCP Server service within an isolated virtual lab environment.

The objective was to configure DHCP services, investigate a failed IP address assignment, identify the cause, restore service functionality, and verify network connectivity.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller / DHCP Server | Windows Server 2025 |
| Server IP | 192.168.10.10 |
| Client Workstation | Windows 11 Pro |
| Computer Name | MUSTAFA-PC01 |
| Domain | mustafalab.local |
| Virtualization | Oracle VirtualBox |
| Virtual Network | MustafaLab (Internal Network) |
| DHCP Scope | 192.168.10.100–192.168.10.150 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | 192.168.10.10 |
| DHCP Lease Duration | 8 days |

## Troubleshooting Process

### 1. Verified Server Network Configuration

Executed:

```cmd
ipconfig /all
```

Confirmed the Windows Server 2025 domain controller had a static IPv4 address of `192.168.10.10`.

### 2. Installed DHCP Server Role

Used Windows Server Manager to install the DHCP Server role.

Verified installation using PowerShell:

```powershell
Get-WindowsFeature DHCP
```

The installation state returned `Installed`.

### 3. Authorized DHCP in Active Directory

Completed the DHCP post-installation configuration wizard.

Confirmed that the DHCP Server was authorized in Active Directory.

Verified authorization:

```powershell
Get-DhcpServerInDC
```

The command returned the authorized server at `192.168.10.10`.

### 4. Configured DHCP Scope

Created an IPv4 scope with the following settings:

- Scope name: MustafaLab-DHCP
- Starting IP: `192.168.10.100`
- Ending IP: `192.168.10.150`
- Subnet mask: `255.255.255.0`
- DNS server: `192.168.10.10`
- DNS domain: `mustafalab.local`
- Lease duration: 8 days

No default gateway was configured because the lab uses an isolated internal network without a router.

### 5. Configured Client for Automatic IP Assignment

Changed the Windows 11 workstation's IPv4 properties to obtain an IP address and DNS server automatically.

Executed:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

The workstation successfully obtained:

`192.168.10.100`

Confirmed that the DHCP Server was `192.168.10.10`.

### 6. Verified DHCP Lease

Opened DHCP Manager on Windows Server 2025.

Navigated to the scope's Address Leases section.

Confirmed that the DHCP server recorded an active lease for MUSTAFA-PC01.

### 7. Simulated DHCP Server Failure

Stopped the DHCP Server service:

```powershell
Stop-Service -Name DHCPServer
```

Verified the service status:

```powershell
Get-Service -Name DHCPServer
```

The service returned `Stopped`.

### 8. Investigated DHCP Client Failure

On Windows 11, released the existing DHCP lease and attempted to obtain another address.

Executed:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

The workstation failed to obtain an address from the DHCP server.

Windows assigned an APIPA address:

`169.254.116.47`

The workstation also displayed the APIPA subnet mask:

`255.255.0.0`

### 9. Verified Connectivity Failure

Executed:

```cmd
ping 192.168.10.10
```

The command returned:

`PING: transmit failed. General failure.`

Results:

- Packets sent: 4
- Packets received: 0
- Packet loss: 100%

This confirmed that the workstation could not communicate with the domain controller using its APIPA configuration.

### 10. Identified Root Cause

The DHCP Server service was unavailable.

After the workstation released its existing lease, it could not obtain another IPv4 address.

Windows automatically assigned an APIPA address from the `169.254.0.0/16` range.

The workstation therefore lacked a suitable IPv4 configuration for communication with the domain controller.

### 11. Restored DHCP Service

On Windows Server 2025, executed:

```powershell
Start-Service -Name DHCPServer
Get-Service -Name DHCPServer
```

Confirmed the DHCP Server service returned `Running`.

### 12. Renewed Workstation IP Configuration

On the Windows 11 workstation, executed:

```cmd
ipconfig /renew
ipconfig /all
```

The workstation successfully obtained a valid DHCP lease.

Confirmed:

- IPv4 address: `192.168.10.100`
- Subnet mask: `255.255.255.0`
- DHCP server: `192.168.10.10`
- DNS server: `192.168.10.10`

### 13. Verified Network and Domain Connectivity

Executed:

```cmd
ping 192.168.10.10
nslookup mustafalab.local
nltest /dsgetdc:mustafalab.local
```

Results:

- Four successful ping replies
- 0% packet loss
- Successful forward DNS resolution
- Successful Active Directory domain controller discovery

An initial DNS lookup timeout remained, but the domain name resolved correctly.

## Root Cause

The DHCP Server service was intentionally stopped, preventing the workstation from obtaining a valid DHCP lease.

## Resolution

Restored the DHCP Server service and renewed the workstation's IP configuration.

Verified successful DHCP assignment and connectivity to the Active Directory domain controller.

## Final Status

**Resolved — DHCP functionality and network connectivity restored.**

## Skills Demonstrated

- Windows Server DHCP administration
- DHCP installation and authorization
- DHCP scope configuration
- DHCP lease management
- Dynamic IPv4 assignment
- DHCP service troubleshooting
- APIPA identification
- TCP/IP connectivity diagnostics
- DNS configuration
- Active Directory domain controller discovery
- Windows PowerShell
- Command Prompt
- Root cause analysis
- Technical documentation

## Screenshot Evidence

### 1. Server Network Baseline
![Server Network Baseline](NET-003-01-Server-Network-Baseline.png)

### 2. DHCP Role Installation
![DHCP Role Installed](NET-003-02-DHCP-Role-Installed.png)

### 3. DHCP Installation Verification
![DHCP Installation Verified](NET-003-03-DHCP-Installation-Verified.png)

### 4. DHCP Authorization Completed
![DHCP Authorization Completed](NET-003-04-DHCP-Authorization-Completed.png)

### 5. DHCP Authorization Verified
![DHCP Authorization Verified](NET-003-05-DHCP-Authorization-Verified.png)

### 6. DHCP Scope Created
![DHCP Scope Created](NET-003-06-DHCP-Scope-Created.png)

### 7. DHCP Scope Options
![DHCP Scope Options](NET-003-07-DHCP-Scope-Options.png)

### 8. DHCP Address Assigned
![DHCP Address Assigned](NET-003-08-DHCP-Address-Assigned.png)

### 9. DHCP Lease Verified
![DHCP Lease Verified](NET-003-09-DHCP-Lease-Verified.png)

### 10. Domain Connectivity Verified
![Domain Connectivity Verified](NET-003-10-Domain-Connectivity-Verified.png)

### 11. DHCP Service Stopped
![DHCP Service Stopped](NET-003-11-DHCP-Service-Stopped.png)

### 12. DHCP Renewal Failure
![DHCP Renewal Failure](NET-003-12-DHCP-Renewal-Failure.png)

### 13. Network Connectivity Failure
![Network Connectivity Failure](NET-003-13-Network-Connectivity-Failure.png)

### 14. DHCP Service Restored
![DHCP Service Restored](NET-003-14-DHCP-Service-Restored.png)

### 15. DHCP Lease Restored
![DHCP Lease Restored](NET-003-15-DHCP-Lease-Restored.png)

### 16. Network Connectivity Restored
![Network Connectivity Restored](NET-003-16-Network-Connectivity-Restored.png)

### 17. Domain Connectivity Restored
![Domain Connectivity Restored](NET-003-17-Domain-Connectivity-Restored.png)
