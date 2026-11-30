# WIN-005 — Windows User Profile Permissions Troubleshooting

## Lab Overview

**Ticket:** WIN-005  
**Environment:** Windows 11 Pro / Oracle VirtualBox  
**Workstation:** MUSTAFA-PC01  
**Test Account:** TestEmployee  
**Tools:** PowerShell, File Explorer, NTFS Security Settings, icacls  
**Status:** Folder Access Restored

## Issue

A simulated employee reported being unable to access a folder within their Windows user profile.

The issue was intentionally created by removing the user's NTFS permissions from a test folder.

## Objective

Investigate the folder access problem, identify the missing permissions, restore the appropriate access rights, and verify the employee can access their files.

## Troubleshooting Steps

1. Logged into Windows 11 using the local administrator account.
2. Created a local user named `TestEmployee` using PowerShell.
3. Verified the account was enabled.
4. Signed in as `TestEmployee` to initialize the Windows user profile.
5. Created a test folder named `Employee-Documents` inside the user's Documents directory.
6. Created a text file named `Work-Notes.txt`.
7. Signed back in as the local administrator.
8. Disabled permission inheritance on the test folder.
9. Removed the `TestEmployee` permission entry.
10. Signed in as `TestEmployee` and reproduced the folder access-denied message.
11. Returned to the administrator account and inspected Advanced Security Settings.
12. Confirmed the test user's permission entry was missing.
13. Attempted to restore permissions through the graphical interface.
14. Encountered a domain credential prompt while resolving the local account.
15. Attempted to restore permissions using `icacls` with the local account name.
16. Encountered an account-name-to-SID mapping error.
17. Verified the computer name and local account using PowerShell.
18. Used the local account's Security Identifier (SID) to restore NTFS permissions.
19. Signed back in as `TestEmployee`.
20. Successfully opened `Work-Notes.txt`.

## PowerShell Commands Used

### Create Test Account

```powershell
New-LocalUser -Name "TestEmployee" -Password (Read-Host -AsSecureString "Enter Password") -FullName "Test Employee"
```

### Verify Test Account

```powershell
Get-LocalUser -Name "TestEmployee"
```

### Verify Computer Name

```powershell
hostname
```

### Retrieve User SID

```powershell
(Get-LocalUser -Name "TestEmployee").SID.Value
```

### Restore NTFS Permissions

```powershell
$sid = (Get-LocalUser -Name "TestEmployee").SID.Value
icacls "C:\Users\TestEmployee\Documents\Employee-Documents" /grant "*${sid}:(OI)(CI)M"
```

## Root Cause

The `TestEmployee` account's NTFS permissions were intentionally removed from the `Employee-Documents` folder, preventing access.

This was a simulated folder-permissions issue, not a corrupted Windows user profile.

## Resolution

Restored Modify permissions for the local test account using its Security Identifier and the Windows `icacls` utility.

## Verification

- The test account remained enabled.
- The user successfully signed in.
- The previously restricted folder became accessible.
- The user successfully opened the existing test document.

**Note:** Successful file modification and saving were not independently verified.

## Skills Demonstrated

- Windows 11 user account administration
- Local user profile management
- NTFS permissions troubleshooting
- Windows access control
- PowerShell administration
- Account SID investigation
- `icacls` command-line utility
- Root cause analysis
- Service Desk incident documentation

## Screenshot Evidence

### 1. Test Account Created
![Test Account Created](WIN-005-01-Test-Account-Created.png)

### 2. User Profile Created
![User Profile Created](WIN-005-02-User-Profile-Created.png)

### 3. Folder Access Denied
![Access Denied](WIN-005-03-Profile-Folder-Access-Denied.png)

### 4. NTFS Permissions Investigation
![Permissions Investigation](WIN-005-04-Permissions-Investigation.png)

### 5. Folder Access Restored
![Access Restored](WIN-005-05-Access-Restored.png)
