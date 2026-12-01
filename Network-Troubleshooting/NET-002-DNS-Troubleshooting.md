# NET-002 — DNS Troubleshooting

## Lab Overview

**Ticket ID:** NET-002  
**Category:** Network Troubleshooting  
**Environment:** Windows Server 2025 / Windows 11 Pro / Oracle VirtualBox  
**Workstation:** MUSTAFA-PC01  
**Domain:** mustafalab.local  
**Affected User:** Sarah Johnson — Sales Department  
**Status:** Resolved

## Help Desk Scenario

A simulated employee reported being unable to access company network resources using their hostnames.

The issue was reproduced by intentionally configuring an incorrect DNS server address on a domain-joined Windows 11 workstation.

The objective was to investigate the DNS configuration, identify the cause of the name resolution failure, restore the correct configuration, and verify connectivity to Active Directory services.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | Windows Server 2025 |
| Domain Controller IP | 192.168.10.10 |
| Workstation | Windows 11 Pro |
| Workstation IP | 192.168.10.20 |
| Subnet Mask | 255.255.255.0 |
| Correct DNS Server | 192.168.10.10 |
| Simulated Incorrect DNS | 192.168.10.99 |
| Active Directory Domain | mustafalab.local |
| Virtual Network | VirtualBox Internal Network |
| IP Configuration | Static |

## Troubleshooting Process

### 1. Established DNS and Network Baseline

Executed:

```cmd
ipconfig /all
```

Confirmed that the workstation was configured with:

- IPv4 address: `192.168.10.20`
- Subnet mask: `255.255.255.0`
- DNS server: `192.168.10.10`
- DHCP disabled

Verified network connectivity:

```cmd
ping 192.168.10.10
```

Received four successful replies with 0% packet loss.

Verified DNS resolution:

```cmd
nslookup mustafalab.local 192.168.10.10
```

The domain successfully resolved to `192.168.10.10`, although an initial timeout was observed.

### 2. Simulated DNS Configuration Failure

Opened the Windows 11 Ethernet adapter's IPv4 properties.

Changed the preferred DNS server from:

`192.168.10.10`

To:

`192.168.10.99`

Kept the workstation's IPv4 address and subnet mask unchanged.

### 3. Investigated DNS Failure

Executed:

```cmd
ipconfig /all
```

Confirmed that the workstation was using the incorrect DNS server.

Attempted to flush the DNS resolver cache:

```cmd
ipconfig /flushdns
```

Windows returned:

`The requested operation requires elevation.`

This confirmed that administrator privileges were required to perform the operation.

Tested DNS resolution:

```cmd
nslookup mustafalab.local
```

The DNS request timed out because the configured DNS server was unavailable.

### 4. Verified IP Connectivity

Executed:

```cmd
ping 192.168.10.10
```

Received four successful replies with 0% packet loss.

This confirmed that the workstation could communicate with the domain controller by IP address despite the DNS resolution failure.

### 5. Identified Root Cause

The workstation was configured to use an incorrect DNS server address.

Although the workstation remained connected to the correct subnet, DNS queries were directed to an unavailable server at `192.168.10.99`.

This prevented successful domain name resolution.

### 6. Restored DNS Configuration

Opened the Ethernet adapter's IPv4 properties and restored the preferred DNS server to:

`192.168.10.10`

The workstation retained its original static IPv4 configuration.

### 7. Flushed DNS Resolver Cache

Opened Command Prompt with administrator privileges.

Executed:

```cmd
ipconfig /flushdns
```

Windows returned:

`Successfully flushed the DNS Resolver Cache.`

### 8. Verified DNS Resolution

Executed:

```cmd
nslookup mustafalab.local
```

Confirmed that the domain resolved successfully to:

`192.168.10.10`

An initial DNS timeout remained, but the forward lookup completed successfully.

### 9. Verified Active Directory Domain Controller Discovery

Executed:

```cmd
nltest /dsgetdc:mustafalab.local
```

The command successfully discovered the Active Directory domain controller.

The output confirmed the domain controller's address and identified directory and authentication services, including LDAP and Kerberos KDC.

This demonstrated the relationship between DNS resolution and Active Directory domain controller discovery.

## Root Cause

Incorrect DNS configuration directed workstation DNS queries to an unavailable DNS server.

## Resolution

Restored the correct DNS server address, flushed the local DNS resolver cache, and verified successful DNS resolution and domain controller discovery.

## Final Status

**Resolved — DNS functionality restored.**

## Skills Demonstrated

- DNS troubleshooting
- TCP/IP configuration
- Network connectivity testing
- DNS resolver cache management
- Windows Command Prompt
- `ipconfig`
- `ping`
- `nslookup`
- `nltest`
- Active Directory domain controller discovery
- Root cause analysis
- Technical documentation

## Screenshot Evidence

### 1. DNS Configuration Baseline
![DNS Configuration Baseline](NET-002-01-DNS-Configuration-Baseline.png)

### 2. Network Connectivity Baseline
![Network Connectivity Baseline](NET-002-02-Network-Connectivity-Baseline.png)

### 3. DNS Resolution Baseline
![DNS Resolution Baseline](NET-002-03-DNS-Resolution-Baseline.png)

### 4. Incorrect DNS Configuration
![Incorrect DNS Configuration](NET-002-04-Incorrect-DNS-Configuration.png)

### 5. DNS Resolution Failure
![DNS Resolution Failure](NET-002-05-DNS-Resolution-Failure.png)

### 6. IP Connectivity Working
![IP Connectivity Working](NET-002-06-IP-Connectivity-Working.png)

### 7. DNS Configuration Restored
![DNS Configuration Restored](NET-002-07-DNS-Configuration-Restored.png)

### 8. DNS Cache Flushed
![DNS Cache Flushed](NET-002-08-DNS-Cache-Flushed.png)

### 9. DNS Resolution Restored
![DNS Resolution Restored](NET-002-09-DNS-Resolution-Restored.png)

### 10. Domain Controller Discovery
![Domain Controller Discovery](NET-002-10-Domain-Controller-Discovery.png)
