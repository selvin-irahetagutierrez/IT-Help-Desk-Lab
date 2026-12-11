# Windows Server 2025 — Server Configuration

## Project Overview

This project demonstrates the deployment, configuration,
and diagnostic verification of a Windows Server 2025
domain controller within a virtual enterprise homelab.

The environment was created to develop practical skills
in IT support, system administration, virtualization,
and network infrastructure management.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Operating System | Windows Server 2025 Standard Evaluation |
| Hostname | IRTA-DC01 |
| Domain | irta.test |
| Memory | 2 GB |
| Virtual Storage | 50 GB |
| Network Mode | Internal Network |
| IPv4 Address | 10.10.10.10 |
| Subnet Mask | 255.255.255.0 (/24) |
| Preferred DNS | 127.0.0.1 |

## 1. Virtual Machine Configuration

Created a virtual machine using Oracle VirtualBox
to host Windows Server 2025.

Allocated memory and storage resources and configured
an internal network to provide an isolated environment
for enterprise infrastructure simulations.

![Virtual Machine Configuration](1-Virtual-Machine.png)

## 2. Server Manager Dashboard

Used Server Manager to manage and inspect installed
server roles.

The following server roles were verified:

- Active Directory Domain Services (AD DS)
- DNS Server
- File and Storage Services

AD DS and DNS displayed green manageability indicators.

![Server Manager Dashboard](2-Server-Dashboard.png)

## 3. Local Server Configuration

Configured and reviewed the server's system properties.

- Hostname: IRTA-DC01
- Domain: irta.test
- Domain Firewall: Enabled
- Remote Management: Enabled
- Remote Desktop: Disabled
- IPv6: Enabled

![Local Server Configuration](3-Local-Server.png)

## 4. Static IPv4 Configuration

Configured a static IPv4 address to maintain consistent
access to domain services.

| Setting | Value |
|---|---|
| IP Address | 10.10.10.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | Not configured |
| Preferred DNS | 127.0.0.1 |

The server uses its local DNS service through the
loopback address.

A default gateway is not configured because the
environment operates on an isolated internal network.

![Static IPv4 Configuration](4-Static-IP.png)

## 5. PowerShell Role Verification

Used PowerShell to inspect installed server roles
and administrative features.

Command executed:

    Get-WindowsFeature | Where-Object Installed

Verified the following roles and features:

- Active Directory Domain Services
- DNS Server
- File Server
- Group Policy Management
- Microsoft Defender Antivirus
- Remote Server Administration Tools (RSAT)
- Active Directory PowerShell Module
- DNS Server Administration Tools

![Installed Server Roles](5-Installed-Roles.png)

## 6. Domain Controller Diagnostics

Performed a domain controller diagnostic check
using the following command:

    dcdiag

Observed successful results for:

- Connectivity
- Advertising
- FrsEvent
- DFSREvent
- SysVolCheck

The DFSREvent test passed but reported recent
SYSVOL-related warning or error events.

Further investigation of these events is pending.
The screenshot documents a portion of the diagnostic
results rather than the complete health assessment.

![Domain Controller Health Check](6-Health-Check.png)

## Skills Demonstrated

- Windows Server deployment
- Virtual machine configuration
- Resource allocation
- Static IPv4 addressing
- DNS configuration
- Active Directory infrastructure
- Server role management
- PowerShell administration
- Domain controller diagnostics
- Technical documentation

## Technologies Used

- Windows Server 2025
- Oracle VirtualBox
- Active Directory Domain Services
- DNS Server
- Windows PowerShell
- Server Manager
- Microsoft Defender Firewall

## Project Disclaimer

This is an independent educational homelab designed
to simulate enterprise IT infrastructure.

All domain names, configurations, and administrative
activities are part of a personal lab environment.

