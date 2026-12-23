# Windows Server & Hybrid Identity Lab

## Project Overview

This project is part of my Network and System Administration studies at Noroff.

Using VMware Workstation, I created a virtual Windows Server environment to practice Active Directory administration, DNS, DHCP, Group Policy, and file sharing.

I also configured Microsoft Entra Cloud Sync to explore synchronization between on-premises Active Directory and Microsoft Entra ID.

The project helped me develop my practical knowledge of Windows Server administration and hybrid identity technologies.
The environment was developed using VMware Workstation and the AKAD.local Active Directory domain.

The objective was to simulate an enterprise IT environment and gain practical experience with centralized identity management, network services, access control, Group Policy, system administration, and hybrid identity integration.

The project includes multiple Windows Server systems, domain controllers, a Windows 11 client, and Microsoft Entra Cloud Sync integration.

---

## Technologies Used

### Windows Server & Infrastructure
- Windows Server
- Windows Server Core
- Windows 11
- VMware Workstation
- Active Directory Domain Services (AD DS)
- Active Directory Sites and Services
- DNS
- DHCP
- Group Policy (GPO)
- File Services
- NTFS and Share Permissions
- Active Directory Certificate Services (AD CS)
- Internet Information Services (IIS)

### Cloud & Identity
- Microsoft Entra ID
- Microsoft Entra Cloud Sync
- Microsoft Entra Provisioning Agent
- Group Managed Service Account (gMSA)
- Password Hash Synchronization
- Hybrid Identity Management

### Administration & Troubleshooting
- PowerShell
- Windows Server Manager
- Active Directory Users and Computers
- Group Policy Management Console
- DNS Manager
- DHCP Manager
- Microsoft Entra Admin Center

---

## Infrastructure Overview

The environment consists of five virtual machines with different responsibilities.

| System | Primary Role |
|---|---|
| YAHYA-DC1 | Primary Domain Controller, DNS and DHCP |
| YAHYA-DC2 | Additional Domain Controller and DNS |
| YAHYA-SVRCORE | IIS Web Server |
| YAHYA-FS1 | Microsoft Entra Cloud Sync Provisioning Agent |
| YAHYA-CL01 | Windows 11 Domain Client |

### Network Configuration

| Configuration | Value |
|---|---|
| Active Directory Domain | AKAD.local |
| Network Address | 192.168.1.0/24 |
| Default Gateway | 192.168.1.1 |
| Primary DNS Server | 192.168.1.5 |
| Secondary DNS Server | 192.168.1.6 |
| DHCP Server | YAHYA-DC1 |
| Virtualization Platform | VMware Workstation |

### Server Addressing

| System | IP Address |
|---|---|
| YAHYA-DC1 | 192.168.1.5 |
| YAHYA-DC2 | 192.168.1.6 |
| YAHYA-SVRCORE | 192.168.1.10 |
| YAHYA-CL01 | DHCP |

---

## Infrastructure Architecture

The environment uses an on-premises Active Directory domain with two domain controllers.

YAHYA-DC1 provides Active Directory, DNS, and DHCP services.

YAHYA-DC2 acts as an additional domain controller, providing directory redundancy and DNS services.

YAHYA-SVRCORE hosts the internal IIS web service.

YAHYA-CL01 is used to validate domain services, network configuration, Group Policy, and access permissions.

YAHYA-FS1 hosts the Microsoft Entra Cloud Sync provisioning agent, connecting the on-premises Active Directory environment with Microsoft Entra ID.

An architecture diagram will be added to illustrate the infrastructure and hybrid identity integration.

---

# Implementation

## 1. Active Directory Domain Services

Deployed an Active Directory forest using the AKAD.local domain.

### Configuration

- Installed Active Directory Domain Services.
- Promoted YAHYA-DC1 as the first domain controller.
- Added YAHYA-DC2 as an additional domain controller.
- Configured Active Directory-integrated DNS.
- Created Organizational Units (OUs).
- Created departmental user accounts and security groups.
- Configured Active Directory Sites and Services.
- Validated replication between domain controllers.

### Validation

Active Directory replication was verified using:

`repadmin /replsummary`

Replication validation showed zero reported failures.

---

## 2. Active Directory Sites and Services

Configured Active Directory Sites and Services to simulate a multi-site enterprise environment.

### Sites

- Stockholm
- Oslo
- Bergen

### Configuration

- Created Active Directory sites.
- Configured site-to-subnet associations.
- Configured replication-related settings.
- Verified replication between domain controllers.

This implementation provided practical experience with Active Directory site topology and replication management.

---

## 3. DNS Configuration

Configured DNS services to support domain authentication and hostname resolution.

### Configuration

- Created an Active Directory-integrated forward lookup zone.
- Configured a reverse lookup zone.
- Managed DNS host records.
- Configured DNS server addresses for domain clients.

### Validation

DNS configuration and name resolution were tested using:

`nslookup`

DNS Manager was also used to inspect forward and reverse lookup records.

---

## 4. DHCP Configuration

Deployed DHCP on YAHYA-DC1 to provide automatic IPv4 configuration to client systems.

### Configuration

- Created a DHCP scope.
- Configured the IPv4 address pool.
- Configured DHCP scope options.
- Assigned DNS server addresses.
- Configured the default gateway and domain name.

### Validation

Verified successful DHCP lease assignment to YAHYA-CL01.

Client configuration was inspected using:

`ipconfig /all`

---

## 5. File Services and Access Control

Created shared folders on YAHYA-DC2 to simulate departmental file storage.

### Shared Resources

- Finance
- Public

### Configuration

- Created shared folders.
- Configured NTFS permissions.
- Configured share permissions.
- Used Active Directory security groups to manage resource access.

### Validation

Performed client-side access testing to verify:

- Authorized access to the Finance share.
- Access denial for unauthorized users.
- Successful access to the Public share.

This demonstrated practical implementation and testing of access permissions.

---

## 6. Group Policy Management

Configured Group Policy Objects to manage workstation settings and user environments.

### Implemented Policies

- Public network drive mapping.
- Finance network drive mapping.
- Control Panel restrictions.
- Logon banner configuration.
- Workstation security settings.

### Validation

Group Policy application was verified using:

`gpresult /r`

Additional validation was performed directly on YAHYA-CL01.

Tests included:

- Verifying Firefox installation.
- Checking mapped network drives.
- Confirming workstation restrictions.
- Verifying the logon banner.

---

## 7. Active Directory Certificate Services

Deployed Active Directory Certificate Services to explore enterprise certificate management.

### Configuration

- Installed Active Directory Certificate Services.
- Configured an enterprise certification authority.
- Created and published a certificate template.
- Issued certificates.
- Installed and verified a client certificate.

### Validation

Certificate issuance and installation were verified using Windows administrative tools.

---

## 8. IIS Web Server

Configured Internet Information Services (IIS) on YAHYA-SVRCORE.

### Configuration

- Installed the IIS Web Server role.
- Configured an internal website.
- Deployed a custom HTML page.
- Verified IIS service operation.

### Validation

Tested the website from YAHYA-CL01 to verify access to the internal web service.

---

# Hybrid Identity Integration

## 9. Microsoft Entra Cloud Sync

Extended the on-premises Active Directory environment by configuring integration with Microsoft Entra ID.

YAHYA-FS1 was used to host the Microsoft Entra Cloud Sync provisioning agent.

### Configuration

- Prepared YAHYA-FS1 for the provisioning agent.
- Installed the Microsoft Entra provisioning agent.
- Registered the agent with Microsoft Entra ID.
- Configured a group Managed Service Account (gMSA).
- Established a Microsoft Entra Cloud Sync configuration.
- Configured password hash synchronization.
- Reviewed synchronization prerequisites and settings.

### Validation

Verified the following:

- Provisioning agent registration.
- Agent connectivity.
- Agent status in Microsoft Entra.
- Cloud Sync configuration.
- Synchronization prerequisites.

This implementation provided practical experience with hybrid identity infrastructure and the integration of on-premises Active Directory with Microsoft Entra ID.

---

# Validation and Troubleshooting

The environment was tested using Windows administrative tools and command-line utilities.

| Tool / Command | Purpose |
|---|---|
| repadmin /replsummary | Check Active Directory replication health |
| repadmin /showrepl | Inspect replication status |
| nslookup | Test DNS name resolution |
| ipconfig /all | Verify client network configuration |
| gpresult /r | Verify applied Group Policy Objects |
| Windows Server Manager | Manage server roles and features |
| Active Directory Users and Computers | Manage domain objects |
| DNS Manager | Inspect DNS zones and records |
| DHCP Manager | Verify DHCP scopes and leases |
| Microsoft Entra Admin Center | Verify Cloud Sync configuration and agent status |

## Troubleshooting Experience

During the implementation, several configuration and validation challenges were encountered.

Troubleshooting activities included:

- Investigating DNS name resolution issues.
- Verifying DHCP configuration and client leases.
- Checking Group Policy application.
- Troubleshooting file share permissions.
- Validating domain controller replication.
- Reviewing Microsoft Entra provisioning agent prerequisites.

These activities strengthened my understanding of systematic troubleshooting and infrastructure validation.

---

# Project Evidence

The repository will contain selected screenshots demonstrating the configuration and validation of the environment.

## Active Directory

### Figure 1 - Active Directory Domain Configuration

![Active Directory Domain Configuration](screenshots/01-ad-domain.jpg)

YAHYA-DC1 configured as the primary domain controller for the AKAD.local domain.

### Figure 2 - Domain Controller Configuration

![Domain Controller Configuration](screenshots/02-domain-controllers.jpg)

Two domain controllers deployed to provide Active Directory services and redundancy.

### Figure 3 - Active Directory Sites and Subnets

![Active Directory Sites and Subnets](screenshots/03-ad-sites.jpg)

Configuration of Active Directory sites and subnet associations.

### Figure 4 - Active Directory Replication Validation

![Active Directory Replication Validation](screenshots/04-ad-replication.jpg)

Active Directory replication verified using `repadmin /replsummary`.

## Network Services

### Figure 5 - DNS Forward Lookup Zone

![DNS Forward Lookup Zone](screenshots/05-dns-zone.jpg)

Active Directory-integrated DNS configured for the AKAD.local domain, showing host records for systems deployed during the initial on-premises infrastructure implementation.

YAHYA-FS1 was introduced later during the Microsoft Entra Cloud Sync integration.

### Figure 6 - DNS Name Resolution Testing

![DNS Name Resolution Testing](screenshots/06-dns-validation.jpg)

DNS name resolution examined using `nslookup` to test hostname resolution and investigate DNS response timeouts.

### Figure 7 - DHCP Scope Configuration

![DHCP Scope Configuration](screenshots/07-dhcp-scope.jpg)

DHCP scope configured on YAHYA-DC1 to provide dynamic IPv4 addressing to client workstations within the 192.168.1.0/24 network.

### Figure 8 - DHCP Lease Validation

![DHCP Lease Validation](screenshots/08-dhcp-lease.jpg)

DHCP lease assignment verified for YAHYA-CL01, demonstrating automatic IP address allocation from the configured DHCP scope.

## File Services and Access Control

### Figure 9 - Finance Folder NTFS Permissions

![Finance NTFS Permissions](screenshots/09-finance-permissions.jpg)

NTFS permissions configured for the Finance shared folder on YAHYA-DC2.

The DL_Finance security group was used to control access to departmental resources, while administrative accounts retained Full Control.

### Figure 10 - Public Folder NTFS Permissions

![Public NTFS Permissions](screenshots/10-public-permissions.jpg)

NTFS permissions configured for the Public shared folder on YAHYA-DC2.

Authenticated Users were granted Modify permissions, allowing access to shared resources according to the configured access requirements.

Administrative accounts and SYSTEM retained Full Control.

### Figure 11: Finance Share Access Denied

Tested NTFS permissions by attempting to access the Finance shared folder using a domain account without the required permissions.

The access was denied, confirming that the configured permissions were working.

![Finance Share Access Denied](screenshots/11-finance-access-denied.jpg)

### Figure 12: Control Panel Restriction

Configured a Group Policy Object (GPO) to restrict Control Panel access for domain users.

This lab helped me understand how Group Policy can be used to manage user settings in an Active Directory environment.

![Control Panel Restriction](screenshots/12-control-panel-restriction-gpo.jpg)

### Figure 13: Network Drive Mapping

Configured Group Policy to automatically map a shared network folder for domain users.

This exercise demonstrated how network resources can be made available to users through Group Policy.

![Network Drive Mapping](screenshots/13-network-drive-mapping.jpg)


### Figure 14: Microsoft Entra Provisioning Agent

Installed and configured the Microsoft Entra provisioning agent on a Windows Server virtual machine.

This was part of my practice with connecting on-premises Active Directory to Microsoft Entra ID.

![Microsoft Entra Provisioning Agent](screenshots/14-entra-provisioning-agent.jpg)

### Figure 15: Microsoft Entra Cloud Sync Configuration

Configured Microsoft Entra Cloud Sync in the lab environment to practice synchronizing on-premises Active Directory users with Microsoft Entra ID.

![Microsoft Entra Cloud Sync](screenshots/15-entra-cloud-sync.jpg)

### Figure 16: Hybrid Identity Synchronization Validation

Verified that test user accounts from the on-premises Active Directory environment appeared in Microsoft Entra ID.

This helped me understand the basics of hybrid identity synchronization.

![Hybrid Identity Synchronization](screenshots/16-identity-sync-validation.jpg)

## Certificate Services

Configured Active Directory Certificate Services (AD CS) in my Windows Server lab.

Issued a test certificate using the Stockholm certificate template and verified the certificate details.

This helped me understand the basics of certificate issuance and management.

### Figure 17: Certificate Validation

![Certificate validation showing the issued test certificate](screenshots/17-ca-certificate-validation.jpg)

---

## IIS Web Server

Installed and configured Internet Information Services (IIS) on Windows Server Core.

Created a basic internal website and successfully accessed it from a Windows 11 client using the server hostname.

This helped me practice basic web server configuration and connectivity testing.

The website was tested over HTTP, not HTTPS.

### Figure 18: IIS Website Access

![IIS website accessed from a Windows 11 client](screenshots/18-iis-website-access.jpg)


Screenshots will be organized in the `screenshots/` directory.

---

# Skills Demonstrated

### Infrastructure Administration
- Windows Server administration
- Active Directory administration
- Domain controller deployment
- Network services configuration
- Group Policy management

### Networking & Troubleshooting
- IPv4 configuration
- DNS and DHCP troubleshooting
- Client connectivity testing
- Network service validation
- Systematic fault isolation

### Identity & Access Management
- Active Directory user and group management
- NTFS and share permissions
- Microsoft Entra ID
- Microsoft Entra Cloud Sync
- Hybrid identity configuration

### Technical Documentation
- Infrastructure documentation
- Configuration validation
- Screenshot evidence
- Troubleshooting documentation

---
# Lessons Learned

This project helped me develop my practical knowledge of Windows Server and Active Directory administration.

I gained hands-on experience configuring domain controllers, managing users and groups, and understanding how Active Directory replication works.

Working with DNS and DHCP helped me understand how these services support communication between domain-connected devices.

I also practiced using Group Policy, managing shared folders, and configuring user access permissions.

Setting up Microsoft Entra Cloud Sync introduced me to hybrid identity and how on-premises Active Directory users can be synchronized with Microsoft Entra ID.

Overall, this project helped me improve my configuration, troubleshooting, testing, and documentation skills.

---

---

# Author

**Yahya Nassir**

CCNA-Certified Network Technician  
Network and System Administration Student at Noroff

Interested in network engineering, IT infrastructure, and Windows Server technologies.
