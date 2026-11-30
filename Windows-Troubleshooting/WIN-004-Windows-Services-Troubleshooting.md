# WIN-004 — Windows Services Troubleshooting

## Lab Overview

**Ticket:** WIN-004  
**Environment:** Windows 11 Pro / Oracle VirtualBox  
**Workstation:** MUSTAFA-PC01  
**Domain:** mustafalab.local  
**Tools:** Windows Services, PowerShell, File Explorer  
**Status:** Resolved

## Issue

A simulated employee reported problems with Windows Search functionality on their Windows 11 workstation.

The Windows Search service was intentionally stopped to simulate a service-related issue.

## Objective

Investigate the Windows Search service, identify its status, restore functionality, and verify successful operation.

## Troubleshooting Steps

1. Logged into Windows 11 using the local administrator account.
2. Opened Windows Services using `services.msc`.
3. Located the Windows Search service (`WSearch`).
4. Confirmed the service was initially running.
5. Stopped the service to simulate a failure.
6. Opened PowerShell as Administrator.
7. Executed `Get-Service -Name WSearch`.
8. Confirmed the service status displayed `Stopped`.
9. Restored the service using PowerShell.
10. Executed `Get-Service -Name WSearch` again.
11. Confirmed the service status displayed `Running`.
12. Opened File Explorer and searched for an existing test file.
13. Verified Windows Search successfully returned the matching file.

## PowerShell Commands Used

### Check Service Status

```powershell
Get-Service -Name WSearch
```

### Restore Windows Search

```powershell
Start-Service -Name WSearch
```

### Verify Service Restoration

```powershell
Get-Service -Name WSearch
```

## Root Cause

The Windows Search service was intentionally stopped to simulate a service interruption.

## Resolution

Restarted the Windows Search service using PowerShell.

## Verification

Confirmed:

- Windows Search service returned to `Running`.
- PowerShell successfully reported the service status.
- File Explorer search returned the expected test file.

**Result:** The simulated service interruption was resolved.

## Skills Demonstrated

- Windows 11 troubleshooting
- Windows Services administration
- PowerShell
- Service status investigation
- Service restoration
- File Explorer search diagnostics
- Root cause analysis
- Incident documentation

## Screenshot Evidence

### 1. Service Baseline
![Service Baseline](WIN-004-01-Service-Baseline.png)

### 2. Service Stopped
![Service Stopped](WIN-004-02-Service-Stopped.png)

### 3. PowerShell Diagnostics
![PowerShell Diagnostics](WIN-004-03-PowerShell-Diagnostics.png)

### 4. Service Restored
![Service Restored](WIN-004-04-Service-Restored.png)

### 5. Search Functionality Verified
![Search Verified](WIN-004-05-Search-Functionality-Verified.png)
