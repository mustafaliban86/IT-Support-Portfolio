# NET-001 — IP Address & Network Connectivity Troubleshooting

## Lab Overview

**Ticket ID:** NET-001  
**Category:** Network Troubleshooting  
**Environment:** Windows 11 Pro / Windows Server 2025 / Oracle VirtualBox  
**Workstation:** MUSTAFA-PC01  
**Domain:** mustafalab.local  
**Affected User:** Sarah Johnson — Sales Department  
**Status:** Resolved

## Help Desk Scenario

A simulated employee reported being unable to connect to company network resources, including a shared departmental folder.

The issue was reproduced by intentionally assigning an incorrect static IPv4 address to the Windows 11 workstation.

## Objective

Investigate a workstation connectivity failure, identify an incorrect IPv4 configuration, restore the correct network settings, and verify communication with the domain controller.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | Windows Server 2025 |
| Server IP | 192.168.10.10 |
| Workstation | Windows 11 Pro |
| Workstation IP | 192.168.10.20 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | 192.168.10.10 |
| Virtual Network | VirtualBox Internal Network |
| IP Assignment | Static |

## Troubleshooting Process

### 1. Established Network Baseline

Executed `ipconfig /all` to review the workstation's network configuration.

Confirmed:

- IPv4 address: `192.168.10.20`
- Subnet mask: `255.255.255.0`
- DNS server: `192.168.10.10`
- DHCP disabled

Executed:

```cmd
ping 192.168.10.10
```

Received four successful replies with 0% packet loss.

Executed:

```cmd
nslookup mustafalab.local
```

Confirmed that the domain resolved to `192.168.10.10`, although an initial DNS timeout occurred.

### 2. Simulated Network Failure

Changed the workstation's static IPv4 address from:

`192.168.10.20`

To:

`192.168.20.20`

Retained the original subnet mask and DNS server configuration.

### 3. Diagnosed Connectivity Failure

Executed:

```cmd
ipconfig
```

Confirmed the workstation was configured with the incorrect IPv4 address.

Executed:

```cmd
ping 192.168.10.10
```

The ping failed with the following message:

`PING: transmit failed. General failure.`

**Results:**

- Packets sent: 4
- Packets received: 0
- Packet loss: 100%

### 4. Identified Root Cause

The workstation was configured on the `192.168.20.0/24` subnet, while the domain controller remained on `192.168.10.0/24`.

The isolated virtual network did not have a configured gateway or router to provide communication between these subnets.

This incorrect IPv4 configuration prevented the workstation from communicating with the domain controller.

### 5. Restored Network Configuration

Opened the Ethernet adapter's IPv4 properties and restored the original settings:

- IPv4 address: `192.168.10.20`
- Subnet mask: `255.255.255.0`
- Default gateway: Blank
- Preferred DNS server: `192.168.10.10`

### 6. Verified Resolution

Executed:

```cmd
ipconfig /all
ping 192.168.10.10
nslookup mustafalab.local
```

Confirmed:

- Correct IPv4 configuration restored.
- Successful communication with the domain controller.
- Four successful ping replies.
- 0% packet loss.
- Successful domain DNS resolution.

An initial DNS timeout remained during the lookup, but the domain resolved successfully.

## Root Cause

Incorrect static IPv4 configuration placed the workstation on a different subnet from the domain controller.

## Resolution

Restored the correct static IPv4 address and verified network communication.

## Final Status

**Resolved — Network connectivity restored.**

## Skills Demonstrated

- IPv4 addressing
- Subnet troubleshooting
- Static IP configuration
- TCP/IP diagnostics
- Command Prompt
- `ipconfig`
- `ping`
- `nslookup`
- Network connectivity investigation
- Root cause analysis
- Technical documentation

## Screenshot Evidence

### 1. Network Baseline
![Network Baseline](NET-001-01-Network-Baseline.png)

### 2. Initial Connectivity
![Connectivity Baseline](NET-001-02-Connectivity-Baseline.png)

### 3. Initial DNS Verification
![DNS Baseline](NET-001-03-DNS-Baseline.png)

### 4. Incorrect IP Configuration
![Incorrect IP Configuration](NET-001-04-Incorrect-IP-Configuration.png)

### 5. Connectivity Failure
![Connectivity Failure](NET-001-05-Connectivity-Failure.png)

### 6. Corrected IP Configuration
![Correct IP Configuration](NET-001-06-Correct-IP-Configuration.png)

### 7. Connectivity Restored
![Connectivity Restored](NET-001-07-Connectivity-Restored.png)

### 8. DNS Verification
![DNS Verification](NET-001-08-DNS-Verification.png)
