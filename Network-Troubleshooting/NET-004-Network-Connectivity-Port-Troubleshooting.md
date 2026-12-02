# NET-004 — Network Connectivity & Port Troubleshooting

## Lab Overview

**Ticket ID:** NET-004  
**Category:** Network Troubleshooting  
**Environment:** Windows Server 2025 / Windows 11 Pro / Oracle VirtualBox  
**Workstation:** MUSTAFA-PC01  
**Domain:** mustafalab.local  
**Affected User:** Sarah Johnson — Sales Department  
**Status:** Resolved

## Help Desk Scenario

A simulated employee reported that their workstation could connect to the company network but was unable to communicate with an application that relied on Active Directory LDAP services.

The issue was reproduced by creating a temporary Windows Firewall rule that blocked outbound TCP port 389.

The objective was to identify the service-specific connectivity issue, confirm that other network services remained accessible, and restore LDAP connectivity.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | Windows Server 2025 |
| Server IP | 192.168.10.10 |
| Client Workstation | Windows 11 Pro |
| Workstation IP | 192.168.10.100 |
| Workstation Name | MUSTAFA-PC01 |
| Domain | mustafalab.local |
| Virtualization | Oracle VirtualBox |
| Virtual Network | MustafaLab (Internal Network) |
| DNS Server | 192.168.10.10 |

## Troubleshooting Process

### 1. Verified Workstation Network Configuration

Executed:

```cmd
ipconfig /all
```

Confirmed that the workstation had a valid DHCP-assigned IPv4 address, subnet mask, and DNS configuration.

### 2. Tested Basic Network Connectivity

Executed:

```cmd
ping 192.168.10.10
```

Received four successful replies with 0% packet loss.

This confirmed basic ICMP connectivity to the domain controller.

### 3. Traced the Network Path

Executed:

```cmd
tracert -d 192.168.10.10
```

Confirmed a direct, one-hop path to the domain controller.

### 4. Tested Active Directory Service Ports

Used PowerShell to test TCP connectivity:

```powershell
Test-NetConnection -ComputerName 192.168.10.10 -Port 389
Test-NetConnection -ComputerName 192.168.10.10 -Port 88
Test-NetConnection -ComputerName 192.168.10.10 -Port 445
```

Results:

| Service | Port | Result |
|---|---|---|
| LDAP | TCP 389 | Successful |
| Kerberos | TCP 88 | Successful |
| SMB | TCP 445 | Successful |

All three tests returned `TcpTestSucceeded : True`.

### 5. Simulated an LDAP Connectivity Failure

Created a temporary outbound firewall rule on Windows 11:

```powershell
New-NetFirewallRule -DisplayName "NET-004-Block-LDAP" -Direction Outbound -Action Block -Protocol TCP -RemoteAddress 192.168.10.10 -RemotePort 389 -Profile Any
```

Verified the rule:

```powershell
Get-NetFirewallRule -DisplayName "NET-004-Block-LDAP"
```

Confirmed the rule was enabled and configured to block outbound traffic.

### 6. Verified LDAP Connectivity Failure

Executed:

```powershell
Test-NetConnection -ComputerName 192.168.10.10 -Port 389
```

The result returned:

`TcpTestSucceeded : False`

ICMP connectivity continued to succeed, demonstrating that the issue affected LDAP TCP connectivity rather than all communication with the server.

### 7. Verified Other Services Remained Accessible

Tested:

```powershell
Test-NetConnection -ComputerName 192.168.10.10 -Port 88
Test-NetConnection -ComputerName 192.168.10.10 -Port 445
```

Both tests returned `TcpTestSucceeded : True`.

This helped isolate the failure to TCP port 389.

### 8. Removed the Firewall Restriction

Executed:

```powershell
Remove-NetFirewallRule -DisplayName "NET-004-Block-LDAP"
```

Verified removal:

```powershell
Get-NetFirewallRule -DisplayName "NET-004-Block-LDAP" -ErrorAction SilentlyContinue
```

The verification command returned no matching rule.

### 9. Verified LDAP Connectivity Was Restored

Executed:

```powershell
Test-NetConnection -ComputerName 192.168.10.10 -Port 389
```

The result returned:

`TcpTestSucceeded : True`

LDAP TCP connectivity was successfully restored.

### 10. Investigated Network Connections Using Netstat

Executed:

```cmd
netstat -ano | findstr "192.168.10.10"
```

Reviewed local network endpoints displayed by the command.

The output included TCP 139 and UDP ports 137 and 138 associated with the workstation's local IPv4 address.

These entries represented local endpoints rather than confirmed active connections to the domain controller.

### 11. Investigated TCP Connections Using PowerShell

Executed:

```powershell
Get-NetTCPConnection | Select-Object -First 15
```

Reviewed local listening TCP sockets, ports, and connection states.

### 12. Examined Domain Controller Listening Ports

On Windows Server 2025, executed:

```powershell
Get-NetTCPConnection -State Listen |
Where-Object { $_.LocalPort -in 53,88,135,389,445,636,3268 } |
Sort-Object LocalPort |
Format-Table LocalAddress,LocalPort,State -AutoSize
```

Confirmed that the domain controller had listening TCP sockets on the selected Active Directory-related ports.

## Root Cause

A temporary outbound Windows Firewall rule blocked TCP port 389 between the Windows 11 workstation and the domain controller.

## Resolution

Removed the firewall restriction and confirmed that LDAP TCP connectivity was restored.

## Final Verification

| Test | Result |
|---|---|
| Network connectivity | Successful |
| LDAP TCP 389 | Restored |
| Kerberos TCP 88 | Accessible |
| SMB TCP 445 | Accessible |
| Firewall restriction | Removed |

**Final Status: Resolved**

## Skills Demonstrated

- TCP/IP network troubleshooting
- ICMP connectivity testing
- Network path analysis
- Windows Defender Firewall administration
- TCP port connectivity testing
- LDAP connectivity troubleshooting
- Kerberos and SMB port verification
- PowerShell network diagnostics
- Netstat analysis
- TCP connection state investigation
- Active Directory network infrastructure
- Root cause analysis
- Technical documentation

## Screenshot Evidence

### 1. Network Baseline
![Network Baseline](NET-004-01-Network-Baseline.png)

### 2. Ping Connectivity
![Ping Connectivity](NET-004-02-Ping-Connectivity.png)

### 3. Network Trace
![Network Trace](NET-004-03-Network-Trace.png)

### 4. LDAP Port Connectivity
![LDAP Port Connectivity](NET-004-04-LDAP-Port-Connectivity.png)

### 5. Kerberos Port Connectivity
![Kerberos Port Connectivity](NET-004-05-Kerberos-Port-Connectivity.png)

### 6. SMB Port Connectivity
![SMB Port Connectivity](NET-004-06-SMB-Port-Connectivity.png)

### 7. LDAP Firewall Rule Created
![LDAP Firewall Rule Created](NET-004-07-LDAP-Firewall-Rule-Created.png)

### 8. LDAP Port Blocked
![LDAP Port Blocked](NET-004-08-LDAP-Port-Blocked.png)

### 9. Other Services Accessible
![Other Services Accessible](NET-004-09-Other-Services-Accessible.png)

### 10. LDAP Firewall Rule Removed
![LDAP Firewall Rule Removed](NET-004-10-LDAP-Firewall-Rule-Removed.png)

### 11. LDAP Connectivity Restored
![LDAP Connectivity Restored](NET-004-11-LDAP-Connectivity-Restored.png)

### 12. Netstat TCP Connections
![Netstat TCP Connections](NET-004-12-Netstat-TCP-Connections.png)

### 13. PowerShell TCP Connections
![PowerShell TCP Connections](NET-004-13-PowerShell-TCP-Connections.png)

### 14. Server Listening Ports
![Server Listening Ports](NET-004-14-Server-Listening-Ports.png)
