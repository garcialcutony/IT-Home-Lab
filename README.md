# IT Home Lab

Hands-on technical projects focused on IT support, networking, Linux, cybersecurity, and troubleshooting.

## Networking Lab - Cisco Packet Tracer

Designed and configured a simulated campus network consisting of 7 routers, 12 VLANs, and 6 inter-router links.

### Technologies and Skills

- Cisco IOS CLI
- IPv4 addressing and subnetting
- VLAN segmentation
- Inter-VLAN routing
- Static routing
- RIPv2
- OSPF
- Network troubleshooting
- Connectivity testing using ping

### Network Design

- R1: VLANs 10, 20, 30
- R2: VLANs 40, 50, 60
- R3: VLANs 70, 80, 90
- R4: VLANs 100, 110, 120
- R5, R6, R7: Network interconnection

### Project Results

Practiced static and dynamic routing in separate lab stages and successfully verified end-to-end network connectivity.

## Active Directory Home Lab - Windows 11 Domain Client (December 30, 2026)

**Environment:** Windows Server 2025 domain controller (DC1), Windows Server 2012 R2 lab member server (PC1), Windows 11 Pro domain client (PC2), Oracle VirtualBox isolated internal network, Active Directory Domain Services (AD DS), and DNS (`adlab.test`).

### Technologies and Skills

- Configured static IPv4 and domain-controller DNS; verified network connectivity and DNS resolution with `ping` and `nslookup`.
- Joined the Windows 11 Pro client to the `adlab.test` domain.
- Signed in as the standard domain user `ADLAB\labuser`; verified identity with `whoami` and the authenticating server (`AD-LAB-DC1`) with `echo %LOGONSERVER%`.
- Simulated a Tier 1 help-desk password-reset ticket using Active Directory Users and Computers (ADUC) on DC1. Reset the lab user password, enabled **User must change password at next logon**, and confirmed the Windows 11 client prompted for a new password at sign-in.
- Practiced read-only checks for domain users, groups, and computer membership using Windows Command Prompt.
- Disabled and re-enabled a lab domain user in ADUC, testing Windows 11 sign-in access while the account was disabled and after access was restored.
- Configured an account lockout policy with a threshold of three failed sign-in attempts and practiced troubleshooting locked domain accounts.
- Created a dedicated lab recovery administrator account, verified its Domain Admins group membership, and confirmed sign-in.
- Practiced manually unlocking the lab user account through ADUC.

### December 31, 2026 - Group Membership and Kerberos

- Organized lab accounts using departmental Active Directory organizational units (OUs) and security groups.
- Diagnosed missing domain group membership using the Windows Command Prompt (`net user` and `net group` with `/domain`), added the required membership using CMD, and verified the change on the domain controller.
- Inspected Kerberos authentication tickets using `klist` on the Windows 11 domain client.
- Signed out and signed back in to refresh the user session, then used `whoami /groups` to confirm the intended security group was enabled in the user access token.

### Project Results

Verified centralized Windows domain authentication and the password reset workflow in an isolated home lab. Practiced skills relevant to IT support, systems administration, and identity and access management (IAM).



## Additional Technical Projects

- [Linux Administration](Linux-Administration/) - Kali Linux, CentOS, Ubuntu fundamentals, Vi editing, permissions, SSH, Apache, and system troubleshooting.

- [Virtualization and Storage](Virtualization-and-Storage/) - Oracle VirtualBox, virtual machines, snapshots, cloning, disk expansion, and swap configuration.

- [Cybersecurity Labs](Cybersecurity-Labs/) - Nmap, Nikto, TShark, Docker, Metasploitable2, and authentication log analysis.

- [Windows IT Support](Windows-IT-Support/) - Command Prompt, PowerShell, Winget, Windows troubleshooting, and Microsoft 365 fundamentals.

- [Local AI Deployment](Local-AI-Deployment/) - Ollama, Qwen models, and offline AI deployment on Windows.

## Professional Development

- Kernelios Cyber Security Academy graduate.
- Independent networking, Linux, and cybersecurity training.
- Continuing development in IT support and systems administration.

## Career Objectives

Seeking entry-level IT Support, Help Desk, Service Desk, or Technical Support opportunities while continuing to develop networking and cybersecurity skills.
