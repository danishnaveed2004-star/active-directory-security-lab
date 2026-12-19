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
- [ ] Provision and configure virtual machines.
- [ ] Install Active Directory Domain Services.
- [ ] Configure a domain controller and DNS.
- [ ] Create organizational units and user accounts.
- [ ] Join a workstation to the domain.
- [ ] Configure security groups and permissions.
- [ ] Implement Group Policy security settings.
- [ ] Perform password resets and account management.
- [ ] Investigate authentication and security logs.
- [ ] Automate administrative tasks using PowerShell.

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
