# Active Directory Administration

## Project Overview

This project demonstrates hands-on Active Directory
administration using Windows Server 2025 within a
simulated enterprise environment called IrtaSolutions.

The environment was designed to develop practical
skills in identity management, user provisioning,
security group administration, and IT support.

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Windows Server 2025 |
| Domain Controller | IRTA-DC01 |
| Domain | irta.test |
| Management Tool | Active Directory Users and Computers |
| Virtualization | Oracle VirtualBox |
| Employee Accounts | 10 |
| Child Organizational Units | 6 |
| Security Groups | 4 |

## 1. Active Directory Environment

Configured Active Directory Domain Services within
the irta.test domain to simulate an enterprise
environment.

Created a centralized organizational structure
for managing employees, departments, security
groups, and workstations.

![Active Directory Overview](1-AD-Dashboard.png)

## 2. Organizational Unit Configuration

Created six organizational units under the
IrtaSolutions parent OU.

| Organizational Unit | Intended Purpose |
|---|---|
| Accounting | Accounting employee accounts |
| Human Resources | HR employee accounts |
| IT | IT department accounts |
| Warehouse | Warehouse employee accounts |
| Security Groups | Security group organization |
| Workstations | Computer account organization |

This structure provides a foundation for centralized
administration, administrative delegation, and
department-specific Group Policy deployment.

![Organizational Units](2-Organizational-Units.png)

## 3. User Account Provisioning

Created 10 simulated employee accounts across four
business departments.

- Human Resources: 2 employees
- IT: 2 employees
- Accounting: 2 employees
- Warehouse: 4 employees

Assigned usernames and job descriptions and
organized accounts according to their departments.

![User Accounts](3-User-Accounts.png)

## 4. Security Group Administration

Created four departmental security groups:

- SG-Accounting
- SG-HR
- SG-IT
- SG-Warehouse

Implemented a consistent SG- naming convention
to simplify identification and administration.

These groups provide a foundation for group-based
access control and resource permissions.

![Security Groups](4-Security-Groups.png)

## 5. Security Group Membership

Assigned simulated HR employees to the SG-HR
security group.

Verified membership for:

- Michael Brown - HR Manager
- Sarah Johnson - HR Coordinator

This configuration demonstrates departmental
group membership administration and provides
a foundation for access provisioning.

![Group Membership](5-Group-Membership.png)

## 6. User Account Administration

Reviewed employee account properties using
Active Directory Users and Computers.

Verified the following settings for a simulated
HR employee:

- Username: sjohnson
- User Principal Name: sjohnson@irta.test
- Password change required at next logon
- Reversible password encryption disabled
- Account expiration: Never

These settings demonstrate familiarity with
employee onboarding and password administration.

![User Account Properties](6-User-Properties.png)

## 7. PowerShell User Verification

Used the Active Directory PowerShell module
to retrieve and verify employee accounts.

### Commands Executed

    Import-Module ActiveDirectory

    Get-ADUser -Filter * -SearchBase "OU=IrtaSolutions,DC=irta,DC=test" -Properties Description | Select-Object Name, SamAccountName, Enabled, Description | Format-Table -AutoSize

### Results

- Successfully retrieved 10 employee accounts.
- Verified usernames and job descriptions.
- Confirmed that all 10 accounts were enabled.
- Restricted the search to the IrtaSolutions OU.

![PowerShell User Verification](7-PowerShell-Users.png)

### Troubleshooting

During PowerShell verification, encountered
CommandNotFoundException and NamedParameterNotFound
errors caused by command syntax and parameter
spelling mistakes.

Identified and corrected the syntax errors,
then successfully executed the query and
verified the results.

## Skills Demonstrated

- Active Directory Domain Services
- Active Directory Users and Computers
- Organizational unit management
- User account provisioning
- Security group administration
- Group membership verification
- Password management
- Identity and access management fundamentals
- PowerShell administration
- Command-line troubleshooting
- Technical documentation

## Future Enhancements

- Group Policy configuration
- Shared folder permissions
- NTFS access control
- Automated employee onboarding
- PowerShell administration scripts
- Help desk incident simulations

## Project Disclaimer

This is an independent educational homelab.
All employee accounts and business operations
are simulated for technical training purposes.
