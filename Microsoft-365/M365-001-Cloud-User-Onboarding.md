# M365-001 — Cloud User Onboarding & Access Management

## Lab Overview

**Ticket ID:** M365-001  
**Category:** Microsoft 365 / Cloud Identity Administration  
**Platform:** ExamIT Lab  
**Environment:** Simulated Microsoft 365 Administration  
**Employee:** Olivia Parker  
**Department:** Finance  
**Status:** Resolved  
**Assessment Result:** 4/4 Completed

## Help Desk Scenario

A new employee, Olivia Parker, has joined the Finance department as a reporting analyst.

The IT Support team received a request to provision her cloud identity and configure the appropriate access permissions.

The employee requires an enabled user account, Finance department assignment, Finance Operations security group membership, and Reports Reader access.

Global Administrator privileges are not required.

The objective was to provision the user account, configure access permissions according to the principle of least privilege, and verify the final configuration.

## Lab Environment

| Component | Configuration |
|---|---|
| Platform | ExamIT Lab |
| Environment | Simulated Microsoft 365 Administration |
| Organization | Fictional ExamIT Lab Organization |
| Employee | Olivia Parker |
| User Principal Name | olivia@examitlab.com |
| Department | Finance |
| Security Group | Finance Operations |
| Administrative Role | Reports Reader |

**Note:** This exercise was completed in an independent training simulator. No live Microsoft 365 tenant or production user accounts were modified.

## Administration Process

### 1. Reviewed the Existing User Directory

Opened the simulated administration environment and navigated to:

**Users → All users**

The directory initially contained seven users.

Reviewed the existing directory and confirmed that Olivia Parker's account had not yet been created.

### 2. Created a New User Account

Selected:

**All users → New user**

Configured the following information:

| Property | Value |
|---|---|
| User Principal Name | olivia@examitlab.com |
| Display Name | Olivia Parker |
| Account Enabled | Yes |
| User Type | Member |

The simulator provided a generated training credential. No real password or personal identity information was required.

Submitted the account creation request.

### 3. Verified Account Creation

Returned to the user directory.

Confirmed that Olivia Parker appeared in the user list.

The number of users increased from seven to eight.

Verified that the account was enabled.

### 4. Configured User Properties

Opened:

**Olivia Parker → Properties**

Configured:

- Department: Finance
- Account Enabled: Yes

Saved the updated properties.

This ensured that the employee's cloud identity reflected the required organizational information.

### 5. Assigned Security Group Membership

Navigated to:

**Olivia Parker → Groups**

Selected the following group:

**Finance Operations**

Saved the group membership assignment.

This demonstrated the process of organizing access through security group membership.

### 6. Configured Role-Based Access Control

Navigated to:

**Olivia Parker → Assigned roles**

Assigned:

**Reports Reader**

Verified that the following roles were not selected:

- User Administrator
- Global Administrator

Saved the role assignment.

This demonstrated the principle of least privilege by assigning only the administrative permissions required for the reporting analyst's responsibilities.

### 7. Verified the Final Configuration

Used the simulator's configuration assessment feature to validate the completed tasks.

The assessment returned:

**Completed: 4/4**

All requirements passed:

| Requirement | Result |
|---|---|
| Correct user identity | Passed |
| Finance department and enabled account | Passed |
| Finance Operations group membership | Passed |
| Reports Reader as the only assigned role | Passed |

## Root Cause / Service Request

This exercise represented a new employee onboarding request rather than a system failure.

The required action was to provision an employee identity and configure appropriate access.

## Resolution

Successfully created Olivia Parker's simulated cloud identity, configured the Finance department, enabled the account, assigned Finance Operations group membership, and granted Reports Reader access.

Verified that unnecessary Global Administrator privileges were not assigned.

## Skills Demonstrated

- Microsoft 365 administration workflow simulation
- Cloud identity provisioning
- User account creation
- User property administration
- Security group membership management
- Role-Based Access Control (RBAC)
- Least-privilege administration
- Identity lifecycle management fundamentals
- User onboarding
- Access verification
- Technical documentation

## Final Status

**Resolved — User successfully provisioned with appropriate access permissions.**

**Simulation Assessment: 4/4 Completed**

## Screenshot Evidence

### 1. Initial User Directory
![Initial User Directory](M365-001-01-User-Directory-Baseline.png)

### 2. New User Configuration
![New User Configuration](M365-001-02-New-User-Configuration.png)

### 3. User Account Created
![User Account Created](M365-001-03-User-Account-Created.png)

### 4. User Properties Configured
![User Properties Configured](M365-001-04-User-Properties-Configured.png)

### 5. Security Group Assigned
![Security Group Assigned](M365-001-05-Security-Group-Assigned.png)

### 6. Reports Reader Role Assigned
![Reports Reader Role Assigned](M365-001-06-Reports-Reader-Role-Assigned.png)

### 7. Configuration Verified
![Configuration Verified](M365-001-07-Configuration-Verified.png)
