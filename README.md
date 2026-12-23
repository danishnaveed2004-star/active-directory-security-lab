# active-directory-security-lab
# Project Overview
Hands-on Active Directory lab demonstrating Windows Server administration, identity and access management, Group Policy, and security monitoring.

# Technologies Used
- Oracle VirtualBox
- Windows Server 2022
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Group Policy (GPO)
- PowerShell
- Windows Event Viewer

# Lab Environment
| Machine | Operating System | Purpose |
|---|---|---|
| DC01 | Windows Server 2022 | Domain Controller |
| CLIENT01 | Windows 11 Pro | Employee Workstation |

# Project Objectives
- [x] Provision and configure virtual machines.
- [x] Install Active Directory Domain Services.
- [x] Configure a domain controller and DNS.
- [x] Create organizational units and user accounts.
- [x] Join a workstation to the domain.
- [x] Configure security groups and permissions.
- [x] Implement Group Policy security settings.
- [x] Perform password resets and account management.
- [x] Investigate authentication and security logs.
- [x] Automate administrative tasks using PowerShell.

## Phase 1: Server and Network Setup

### Creating the Virtual Machine

I started by creating a virtual machine in VirtualBox for Windows Server 2022. I named it DC01 and assigned it 4 GB of RAM, 2 CPU cores, and 60 GB of storage.

![Virtual Machine Configuration](AD-Lab-Screenshots/01-domain-controller-vm-configuration.png)

### Configuring Windows Server

After installing Windows Server 2022, I changed the default computer name to DC01. I restarted the server and used the `hostname` command to confirm that the change was successful.

![Hostname Verification](AD-Lab-Screenshots/02-hostname-verification.png)

### Setting Up the Network

I changed the network adapter from NAT to an internal network called AD-Project. This allows my virtual machines to communicate with each other while keeping the lab separate from my home network.

![Internal Network](AD-Lab-Screenshots/03-internal-network-configuration.png)

### Assigning a Static IP Address

I configured a static IP address so the server would have a consistent address when other computers need to connect to it.

| Setting | Value |
|---|---|
| IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | 192.168.10.10 |

![Static IP Configuration](AD-Lab-Screenshots/04-static-ip-configuration.png)

### Troubleshooting the Network Adapter

While checking my network settings, I noticed that the Ethernet adapter was not showing up in the `ipconfig /all` results.

I used `netsh interface show interface` to check the adapter and found that it was disabled. I then enabled it using the following command:

`netsh interface set interface name="Ethernet" admin=enabled`

After running the command, I checked the adapter again and confirmed that it was connected.

![Ethernet Troubleshooting](AD-Lab-Screenshots/05-ethernet-troubleshooting.png)

### Verifying the Network Settings

I ran `ipconfig /all` again to confirm that the static IP address, subnet mask, and DNS settings were correct.

![Static IP Verification](AD-Lab-Screenshots/06-static-ip-verification.png)

### What I Learned

This phase helped me understand how to set up a Windows Server, configure virtual networking, assign static IP addresses, and troubleshoot network connectivity using Windows commands.

## Phase 2: Active Directory Setup

### Installing Active Directory Domain Services

I opened Server Manager and installed the Active Directory Domain Services role along with the required management tools.

![AD DS Role Selection](AD-Lab-Screenshots/07-active-directory-role-selection.png)

![AD DS Installation](AD-Lab-Screenshots/08-active-directory-installation.png)

### Creating the Domain

After installing AD DS, I promoted DC01 to a domain controller and created a new forest called corporate.test.

![Forest Configuration](AD-Lab-Screenshots/09-active-directory-forest-configuration.png)

I enabled the DNS Server and Global Catalog options and configured a Directory Services Restore Mode password.

![Domain Controller Options](AD-Lab-Screenshots/10-domain-controller-options.png)

Before starting the installation, I ran the prerequisites check to make sure the server met the deployment requirements.

![Prerequisites Check](AD-Lab-Screenshots/11-domain-controller-prerequisites.png)

### Verifying the Domain Controller

After the server restarted, I signed in using the domain Administrator account. I used several Windows commands to verify the domain configuration and check that NETLOGON and SYSVOL were available.

![Domain Controller Verification](AD-Lab-Screenshots/12-domain-controller-verification.png)

### Verifying DNS

I used nslookup to verify hostname resolution and check the LDAP service record. Although I initially received a DNS timeout warning, the queries returned the correct records.

I also ran `dcdiag /test:dns /DnsRecordRegistration` to check DNS functionality. Both the connectivity and DNS tests passed.

![DNS Verification](AD-Lab-Screenshots/13-dns-record-verification.png)

### What I Learned

This phase helped me understand how a Windows Server becomes a domain controller, how Active Directory domains and forests are organized, and why DNS is important for domain authentication.

## Phase 3: User and Group Management

### Creating Organizational Units

I used Active Directory Users and Computers to create organizational units for IT, HR, Finance, and Workstations. This allows me to organize employee accounts and computers based on their purpose within the company.

![Organizational Units](AD-Lab-Screenshots/14-organizational-units.png)

### Creating Employee Accounts

I created six fictional employee accounts across three departments. I used a consistent username format and required users to change their temporary passwords at their first login.

![User Account Creation](AD-Lab-Screenshots/15-user-account-creation.png)

#### IT Department

![IT Accounts](AD-Lab-Screenshots/16-it-user-accounts.png)

#### HR Department

![HR Accounts](AD-Lab-Screenshots/17-hr-user-accounts.png)

#### Finance Department

![Finance Accounts](AD-Lab-Screenshots/18-finance-user-accounts.png)

### Creating Security Groups

I created global security groups for each department to make managing employee access easier.

![Security Group Configuration](AD-Lab-Screenshots/19-security-group-creation.png)

### Assigning Group Membership

I added each employee to their department's security group.

| Security Group | Members |
|---|---|
| IT-Users | Alex Morgan, Ryan Miller |
| HR-Users | Sarah Johnson, Emily Davis |
| Finance-Users | James Wilson, Michael Brown |

![IT Group Members](AD-Lab-Screenshots/20-it-group-members.png)

![HR Group Members](AD-Lab-Screenshots/21-hr-group-members.png)

![Finance Group Members](AD-Lab-Screenshots/22-finance-group-members.png)

### What I Learned

This phase helped me understand the difference between organizational units and security groups, how employee accounts are created, and how group membership can be used to manage access based on job responsibilities.

## Phase 4: Workstation Deployment and Domain Join

### Deploying a Windows 11 Workstation

I created a Windows 11 Pro virtual machine named CLIENT01 to simulate an employee workstation in a corporate environment.

![Workstation Setup](AD-Lab-Screenshots/23-client-vm-configuration.png)

I verified the computer name using the `hostname` command.

![Hostname Verification](AD-Lab-Screenshots/24-client01-hostname.png)

### Configuring Network Connectivity

I connected CLIENT01 to the AD-Project internal network so it could communicate with the domain controller.

![Client Network Configuration](AD-Lab-Screenshots/25-client01-network-configuration.png)

I assigned CLIENT01 a static IP address of 192.168.10.20 and configured DC01 (192.168.10.10) as its DNS server.

![Static IP Configuration](AD-Lab-Screenshots/26-client01-static-ip.png)

I used ping and nslookup to verify network connectivity, DNS resolution, and domain controller discovery.

![Domain Connectivity](AD-Lab-Screenshots/27-domain-connectivity-verification.png)

### Joining the Active Directory Domain

After verifying connectivity, I joined CLIENT01 to the corporate.test domain using domain administrator credentials.

![Successful Domain Join](AD-Lab-Screenshots/28-domain-join-success.png)

I moved CLIENT01 into the Workstations organizational unit to prepare it for centralized management and Group Policy configuration.

![Workstations OU](AD-Lab-Screenshots/29-client01-workstations-ou.png)

### Testing Domain User Authentication

I logged into CLIENT01 using Alex Morgan's domain account. The user was required to change their temporary password before signing in.

I ran the `whoami` command to verify the domain user identity.

![Domain User Authentication](AD-Lab-Screenshots/30-domain-user-login.png)

### What I Learned

This phase helped me understand how workstations communicate with a domain controller, how DNS supports Active Directory, and how employees authenticate using centrally managed domain accounts.

## Phase 5: Security Groups and Access Control

### Creating Department Shared Folders

I created three department folders on DC01 to simulate shared company resources for IT, HR, and Finance.

![Department Shared Folders](AD-Lab-Screenshots/31-department-shared-folders.png)

### Configuring NTFS Permissions

I disabled permission inheritance and removed unnecessary default permissions from each department folder. I assigned Modify permissions to the corresponding security group while retaining Full Control for administrators and SYSTEM.

![IT NTFS Permissions](AD-Lab-Screenshots/32-it-folder-ntfs-permissions.png)

![HR NTFS Permissions](AD-Lab-Screenshots/33-hr-folder-ntfs-permissions.png)

![Finance NTFS Permissions](AD-Lab-Screenshots/34-finance-folder-ntfs-permissions.png)

### Configuring Network Sharing

I configured network shares for each department and assigned Change and Read permissions to the appropriate security groups. I removed the Everyone group to restrict unnecessary access.

![IT Sharing Permissions](AD-Lab-Screenshots/35-it-share-permissions.png)

![HR Sharing Permissions](AD-Lab-Screenshots/36-hr-share-permissions.png)

![Finance Sharing Permissions](AD-Lab-Screenshots/37-finance-share-permissions.png)

### Testing Authorized Access

I logged into CLIENT01 as Alex Morgan, an IT department employee. I successfully accessed the IT network share and created a text file to verify write permissions.

![Authorized Access](AD-Lab-Screenshots/38-it-authorized-access.png)

### Testing Unauthorized Access

While logged in as Alex Morgan, I attempted to access the HR and Finance network shares. Both attempts were denied because the account did not belong to the required security groups.

![HR Access Denied](AD-Lab-Screenshots/39-hr-unauthorized-access.png)

![Finance Access Denied](AD-Lab-Screenshots/40-finance-unauthorized-access.png)

### What I Learned

This phase helped me understand the difference between NTFS and sharing permissions, how security groups control access to company resources, and how to implement least privilege through role-based access control.

## Phase 6: Group Policy Management

### Configuring Domain Password Policy

I modified the Default Domain Policy to require a minimum password length of 14 characters while maintaining password complexity requirements and a history of 24 passwords.

![Domain Password Policy](AD-Lab-Screenshots/41-domain-password-policy.png)

### Configuring Account Lockout Policy

I configured the domain to lock user accounts after five failed login attempts. The lockout duration and reset counter were set to 15 minutes to help protect against repeated password-guessing attempts.

![Account Lockout Policy](AD-Lab-Screenshots/42-account-lockout-policy.png)

### Creating a Workstation Security GPO

I created a Group Policy Object named Workstation Security Policy and linked it to the Workstations organizational unit.

![Workstation Security GPO](AD-Lab-Screenshots/43-workstation-security-gpo.png)

I configured the machine inactivity limit to 120 seconds to automatically lock unattended workstations.

![Workstation Inactivity Policy](AD-Lab-Screenshots/44-workstation-inactivity-policy.png)

### Applying and Verifying Group Policy

I used the gpupdate /force command to refresh Group Policy settings on DC01 and CLIENT01.

![Group Policy Update](AD-Lab-Screenshots/45-group-policy-update.png)

I ran gpresult /r /scope computer to confirm that CLIENT01 received both the Default Domain Policy and Workstation Security Policy.

![Group Policy Verification](AD-Lab-Screenshots/46-applied-group-policy-verification.png)

I also used net accounts /domain on DC01 to verify the effective domain password and account lockout settings.

![Domain Account Policy Verification](AD-Lab-Screenshots/47-domain-account-policy-verification.png)

### Testing Workstation Security

I left CLIENT01 inactive and verified that Windows automatically displayed the lock screen.

![Automatic Workstation Lock](AD-Lab-Screenshots/48-automatic-workstation-lock.png)

### What I Learned

This phase helped

## Phase 7: Help Desk and Account Management

### Performing a Password Reset

I simulated a help desk request from an employee who forgot his password. Using Active Directory Users and Computers, I reset Ryan Miller's password and required him to change it at his next login.

![Employee Password Reset](AD-Lab-Screenshots/49-employee-password-reset.png)

![Forced Password Change](AD-Lab-Screenshots/50-forced-password-change.png)

I verified that Ryan successfully changed his password and regained access to CLIENT01.

![Successful Account Recovery](AD-Lab-Screenshots/51-successful-account-recovery.png)

### Resolving an Account Lockout

I simulated multiple incorrect login attempts to test the account lockout policy configured in Phase 6.

![Account Lockout](AD-Lab-Screenshots/52-account-lockout.png)

I unlocked Ryan's account through Active Directory Users and Computers without resetting his password again.

![Account Unlock](AD-Lab-Screenshots/53-account-unlock.png)

I verified that Ryan could successfully sign in after his account was unlocked.

![Login After Account Unlock](AD-Lab-Screenshots/54-login-after-account-unlock.png)

### Employee Account Offboarding

I simulated an employee offboarding scenario by disabling Ryan's Active Directory account.

![Disabled User Account](AD-Lab-Screenshots/55-disabled-user-account.png)

I attempted to sign in using the employee's correct credentials and confirmed that access was denied.

![Disabled Account Login Denied](AD-Lab-Screenshots/56-disabled-account-login-denied.png)

### Restoring Employee Access

I re-enabled Ryan's account to simulate an authorized access restoration request.

![Enabled User Account](AD-Lab-Screenshots/57-enabled-user-account.png)

I verified that the employee could successfully authenticate again using his existing password.

![Restored Account Access](AD-Lab-Screenshots/58-reenabled-account-login.png)

### What I Learned

This phase gave me hands-on experience performing common IT help desk tasks, including password resets, account unlocks, employee offboarding, and restoring user access through Active Directory.

## Phase 8 – Security Monitoring and Event Log Analysis

### Objective
Monitor and investigate Windows Security logs to identify authentication activity, account management changes, and potential security incidents within the Active Directory environment.

### Tasks Completed
- Investigated Windows Security logs using Event Viewer.
- Identified successful and failed authentication events.
- Verified account lockout policy enforcement.
- Audited password reset activity.
- Tracked account disablement, re-enablement, and unlock activity.
- Analyzed event details across DC01 and CLIENT01.

### Security Events Investigated

| Event ID | Description | Result |
|---|---|---|
| 4624 | Successful logon | Verified |
| 4625 | Failed logon | Verified |
| 4740 | Account lockout | Verified |
| 4724 | Password reset | Verified |
| 4725 | Account disabled | Verified |
| 4722 | Account enabled | Verified |
| 4767 | Account unlocked | Verified |

### Screenshots

![Windows Security Logs](AD-Lab-Screenshots/59-windows-security-event-logs.png)

![Successful Logon](AD-Lab-Screenshots/60-successful-logon-event.png)

![Failed Logon](AD-Lab-Screenshots/61-failed-logon-event.png)

![Account Lockout](AD-Lab-Screenshots/62-account-lockout-event.png)

![Password Reset](AD-Lab-Screenshots/63-password-reset-event.png)

![Account Disabled](AD-Lab-Screenshots/64-account-disabled-event.png)

![Account Enabled](AD-Lab-Screenshots/65-account-enabled-event.png)

![Account Unlocked](AD-Lab-Screenshots/66-account-unlocked-event.png)

### Skills Demonstrated
- Windows Event Viewer
- Security log analysis
- Authentication monitoring
- Identity and Access Management (IAM)
- Account auditing
- Security incident investigation
- Active Directory troubleshooting

### Outcome
Successfully investigated security events across a domain controller and domain-joined workstation. Verified that authentication failures, account lockouts, and administrative account changes were recorded in Windows Security logs.

## Phase 9: PowerShell Administration and Employee Onboarding

In this phase, I used Windows PowerShell to manage Active Directory users, security groups, and domain resources. I simulated onboarding a new IT employee and tested departmental access permissions.

### Tasks Completed

- Retrieved Active Directory domain information.
- Enumerated domain user accounts and security groups.
- Audited departmental group memberships.
- Identified disabled and locked user accounts.
- Created a new employee account using PowerShell.
- Troubleshot password policy errors without weakening security settings.
- Configured a mandatory password change at first login.
- Assigned the employee to the IT security group.
- Verified successful domain authentication.
- Tested departmental access restrictions.

### Access Control Results

| Department | Expected Access | Result |
|---|---|---|
| IT | Allowed | Access granted |
| HR | Denied | Access denied |
| Finance | Denied | Access denied |

### Screenshots

**Domain Information**

![Domain Information](AD-Lab-Screenshots/67-powershell-domain-info.png)

**Domain User Accounts**

![User Accounts](AD-Lab-Screenshots/68-powershell-user-list.png)

**Security Groups**

![Security Groups](AD-Lab-Screenshots/69-powershell-security-groups.png)

**Group Membership Audit**

![Group Members](AD-Lab-Screenshots/70-powershell-group-members.png)

**Account Status Audit**

![Account Status](AD-Lab-Screenshots/71-powershell-account-status.png)

**Employee Account Creation**

![User Creation](AD-Lab-Screenshots/72-powershell-user-creation.png)

**Security Group Assignment**

![Group Assignment](AD-Lab-Screenshots/73-powershell-group-assignment.png)

**Successful Domain Login**

![Domain Login](AD-Lab-Screenshots/74-powershell-user-login.png)

**Authorized IT Access**

![IT Access](AD-Lab-Screenshots/75-powershell-user-access.png)

**Unauthorized HR Access**

![HR Access Denied](AD-Lab-Screenshots/76-powershell-hr-access-denied.png)

**Unauthorized Finance Access**

![Finance Access Denied](AD-Lab-Screenshots/77-powershell-finance-access-denied.png)

## Project Conclusion

Throughout this project, I built and secured a simulated corporate Active Directory environment using Windows Server, Windows 11, and Oracle VirtualBox.

I configured a domain controller, managed organizational units, created employee accounts, implemented security groups, configured departmental file shares, and enforced security policies through Group Policy.

I also simulated common IT help desk responsibilities, including password resets, account lockouts, account recovery, and employee account management. Using Windows Event Viewer, I investigated authentication events and monitored account management activities.

In the final phase, I used PowerShell to perform administrative tasks and simulate employee onboarding while verifying departmental access restrictions.

This project strengthened my hands-on experience in enterprise IT administration, cybersecurity, identity management, access control, security monitoring, and technical troubleshooting.

### Skills Demonstrated

- Windows PowerShell
- Active Directory administration
- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Employee onboarding
- Account auditing
- Technical troubleshooting
- Principle of Least Privilege

# Skills Developed
- System Administration
- Identity and Access Management (IAM)
- Network Configuration
- IT Help Desk Support
- Role-Based Access Control (RBAC)
- Security Log Analysis
- Technical Documentation

# Project Status
In Progress

# Author
Danish Naveed

Information Technology | Cybersecurity  
George Mason University
