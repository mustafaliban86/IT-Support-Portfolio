# NET-005 — Network Performance & Troubleshooting

## Lab Overview

**Ticket ID:** NET-005  
**Category:** Network Troubleshooting  
**Environment:** Windows Server 2025 / Windows 11 Pro / Oracle VirtualBox  
**Workstation:** MUSTAFA-PC01  
**Domain:** mustafalab.local  
**Affected User:** Sarah Johnson — Sales Department  
**Status:** Resolved

## Help Desk Scenario

A simulated employee reported intermittent network connectivity and difficulty accessing company resources.

The objective was to establish a network performance baseline, investigate latency and packet loss, simulate a network connectivity failure, identify the cause, and restore normal operation.

The failure was reproduced by temporarily disabling the Windows 11 Ethernet adapter within an isolated VirtualBox environment.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | Windows Server 2025 |
| Server IP | 192.168.10.10 |
| Client Workstation | Windows 11 Pro |
| Workstation IP | 192.168.10.100 |
| Domain | mustafalab.local |
| Virtualization | Oracle VirtualBox |
| Network | MustafaLab — Internal Network |
| DHCP Server | 192.168.10.10 |
| DNS Server | 192.168.10.10 |
| Network Adapter | Intel PRO/1000 MT Desktop Adapter |

## Troubleshooting Process

### 1. Verified Network Configuration

Executed:

```cmd
ipconfig /all
```

Confirmed the workstation received a valid DHCP-assigned IPv4 address and DNS configuration.

### 2. Established Network Latency Baseline

Executed:

```cmd
ping 192.168.10.10 -n 20
```

Results:

- Packets sent: 20
- Packets received: 20
- Packet loss: 0%
- Maximum latency: 1 ms
- Average latency: 0 ms (rounded)

The workstation demonstrated low-latency connectivity to the domain controller.

### 3. Monitored Continuous Connectivity

Executed:

```cmd
ping 192.168.10.10 -t
```

Recorded 23 successful replies with no packet loss.

The maximum recorded latency was 4 ms.

### 4. Analyzed Network Path and Packet Loss

Executed:

```cmd
pathping -n 192.168.10.10
```

Confirmed a direct network path between the workstation and domain controller.

PathPing reported 0% packet loss.

### 5. Investigated Network Adapter Statistics

Initially executed:

```powershell
Get-NetAdapterStatistics
```

The command returned no statistics.

A subsequent query using the Ethernet adapter name reported that no matching `MSFT_NetAdapterStatisticsSettingData` object was available.

Used an alternative CIM query:

```powershell
Get-CimInstance Win32_PerfFormattedData_Tcpip_NetworkInterface |
Select-Object Name, BytesReceivedPersec, BytesSentPersec, PacketsReceivedErrors, PacketsOutboundErrors |
Format-Table -AutoSize
```

Successfully retrieved network adapter performance information.

The sampled traffic and packet-error counters returned zero.

### 6. Verified Network Adapter Status

Executed:

```powershell
Get-NetAdapter |
Format-Table Name, InterfaceDescription, Status, LinkSpeed -AutoSize
```

Confirmed:

- Adapter: Ethernet
- Model: Intel PRO/1000 MT Desktop Adapter
- Status: Up
- Reported link speed: 1 Gbps

### 7. Investigated Established TCP Connections

Executed:

```powershell
Get-NetTCPConnection -State Established
```

No established TCP connections were detected during the inspection.

### 8. Established Connectivity Before Failure

Started continuous monitoring:

```cmd
ping 192.168.10.10 -t
```

Confirmed successful communication with the domain controller before simulating a failure.

### 9. Simulated Network Connectivity Failure

Temporarily disabled the Windows 11 Ethernet adapter:

```powershell
Disable-NetAdapter -Name "Ethernet" -Confirm:$false
```

The continuous ping test began reporting:

`PING: transmit failed. General failure.`

This confirmed the workstation could no longer communicate with the domain controller.

### 10. Identified the Root Cause

Executed:

```powershell
Get-NetAdapter |
Format-Table Name, Status, LinkSpeed -AutoSize
```

The Ethernet adapter displayed:

`Status: Disabled`

This identified the endpoint network adapter as the source of the simulated connectivity failure.

### 11. Restored Network Connectivity

Executed:

```powershell
Enable-NetAdapter -Name "Ethernet" -Confirm:$false
```

Verified the adapter returned to:

`Status: Up`

### 12. Verified Connectivity Recovery

Observed successful ping replies resume after the adapter was restored.

The complete monitoring session recorded:

| Metric | Result |
|---|---|
| Packets Sent | 300 |
| Packets Received | 172 |
| Packets Lost | 128 |
| Packet Loss | 42% |
| Maximum Successful Ping Latency | 3 ms |

The 42% packet loss reflects the entire monitoring session, including the intentionally induced outage.

Connectivity was restored after re-enabling the network adapter.

### 13. Verified Restored IP Configuration

Executed:

```cmd
ipconfig /all
ipconfig /renew
```

Confirmed:

- IPv4 address: 192.168.10.100
- Subnet mask: 255.255.255.0
- DHCP server: 192.168.10.10
- DNS server: 192.168.10.10

## Root Cause

The Windows 11 Ethernet adapter was intentionally disabled during a controlled network failure simulation.

Disabling the adapter interrupted communication between the workstation and domain controller.

## Resolution

Re-enabled the Ethernet adapter and verified that network connectivity and automatic IP configuration were restored.

## Final Status

**Resolved — Network connectivity successfully restored.**

## Skills Demonstrated

- Network performance monitoring
- Network latency analysis
- ICMP connectivity testing
- Packet loss investigation
- Windows network adapter administration
- PowerShell troubleshooting
- PathPing analysis
- Windows performance counter investigation
- CIM/WMI diagnostics
- TCP connection inspection
- DHCP configuration verification
- Root cause analysis
- Technical documentation

## Screenshot Evidence

### 1. Network Baseline
![Network Baseline](NET-005-01-Network-Baseline.png)

### 2. Latency Baseline
![Latency Baseline](NET-005-02-Latency-Baseline.png)

### 3. Continuous Ping
![Continuous Ping](NET-005-03-Continuous-Ping.png)

### 4. PathPing Analysis
![PathPing Analysis](NET-005-04-PathPing-Analysis.png)

### 5. Network Adapter Statistics
![Network Adapter Statistics](NET-005-05-Network-Adapter-Statistics.png)

### 6. Adapter Status and Speed
![Adapter Status and Speed](NET-005-06-Adapter-Status-Speed.png)

### 7. Established TCP Connections
![Established TCP Connections](NET-005-07-Established-TCP-Connections.png)

### 8. Connectivity Before Failure
![Connectivity Before Failure](NET-005-08-Connectivity-Before-Failure.png)

### 9. Network Interruption
![Network Interruption](NET-005-09-Network-Interruption.png)

### 10. Adapter Disabled
![Adapter Disabled](NET-005-10-Adapter-Disabled.png)

### 11. Network Adapter Restored
![Network Adapter Restored](NET-005-11-Network-Adapter-Restored.png)

### 12. Connectivity Recovered
![Connectivity Recovered](NET-005-12-Connectivity-Recovered.png)

### 13. Network Configuration Restored
![Network Configuration Restored](NET-005-13-Network-Configuration-Restored.png)
