# CNT 4603 – System Administration & Maintenance
**University of Central Florida | Spring 2025 | 3 Credits**

> Hands-on enterprise system administration covering Windows Server 2022, Active Directory, DNS/DHCP, Group Policy, PowerShell scripting, and virtualization. Six major VirtualBox projects.

---

## 📋 Course Overview

CNT 4603 is the most hands-on course in the UCF IT program. Using Oracle VirtualBox, students build and administer a complete Windows Server environment from scratch across six progressive projects. The course mirrors real enterprise IT environments used at Fortune 500 companies.

---

## 🗂 Modules

| Module | Topic |
|--------|-------|
| 1 | Virtualization Fundamentals; VirtualBox setup |
| 2 | Windows Server 2022 Installation & Initial Configuration |
| 3 | Active Directory Domain Services (AD DS) |
| 4 | DNS, DHCP, and Network Services |
| 5 | Group Policy Objects (GPO) |
| 6 | PowerShell — Parts 1–6 |
| 7 | File Server & Storage Management |
| 8 | Monitoring, Backup, and Recovery |

---

## 💻 Projects

### Project 1 – VM Setup & Windows Server Installation | Score: 20/20
**Objective:** Set up Oracle VirtualBox and install Windows Server 2022. Configure network adapters (NAT + Host-Only), set a static IP address, enable Remote Desktop Protocol (RDP), rename the computer, and set the server time zone.

**Steps completed:**
- Downloaded and installed Oracle VirtualBox 7.x
- Created VM with 4GB RAM, 60GB virtual disk (dynamically allocated)
- Installed Windows Server 2022 Standard (Desktop Experience)
- Configured two network adapters: NAT (internet) + Host-Only (lab network)
- Set static IP: 192.168.56.10/24, Gateway 192.168.56.1
- Enabled RDP and connected from host machine
- Changed computer name to `WS2022-LAB`

**Skills:** Virtualization, Windows Server installation, network adapter configuration, RDP

---

### Project 2 – Active Directory Domain Services | Score: 100/100
**Objective:** Promote the server to a Domain Controller. Create an AD forest and domain. Add Organizational Units (OUs), user accounts, and security groups. Join a Windows 10 client VM to the domain.

**AD structure created:**
```
UCF.LOCAL (domain)
├── OU: IT Department
│   ├── Users: jsmith, mdavis, tjohnson
│   └── Group: IT_Admins
├── OU: Sales Department
│   ├── Users: awhite, rbrown, lmiller
│   └── Group: Sales_Staff
└── OU: Management
    ├── Users: cjones, pwilson
    └── Group: Managers
```

**Steps completed:**
- Installed AD DS role via Server Manager
- Ran `dcpromo` / AD DS Configuration Wizard
- Created UCF.LOCAL forest (Windows Server 2016 functional level)
- Created OU hierarchy and populated users/groups using ADUC
- Created Windows 10 client VM and joined to UCF.LOCAL domain
- Verified login with domain credentials from client

---

### Project 3 – DNS, DHCP & Network Services | Score: 105/105
**Objective:** Configure DNS (forward/reverse lookup zones) and DHCP server with scopes, reservations, and options.

**DNS configuration:**
- Created forward lookup zone: `ucf.local`
- Created reverse lookup zone: `192.168.56.x`
- Added A records for server and client VMs
- Added CNAME alias for `fileserver.ucf.local → ws2022-lab.ucf.local`
- Tested with `nslookup` from client

**DHCP configuration:**
- Created DHCP scope: 192.168.56.100 – 192.168.56.200
- Set exclusion range: 192.168.56.100 – 192.168.56.110 (static servers)
- Configured scope options: Default Gateway, DNS Server, Domain Name
- Created DHCP reservation for client VM (MAC binding)
- Authorized DHCP server in AD

---

### Project 4 – Group Policy Objects (GPO) | Score: 90/100
**Objective:** Create and link GPOs to enforce security settings, desktop policies, and software restrictions across the domain.

**GPOs created and configured:**
- **Password Policy GPO:** Minimum length 12, complexity on, max age 90 days, lockout after 5 attempts
- **Desktop Policy GPO:** Set wallpaper, disable Control Panel for Sales OU, redirect My Documents to network share
- **Software Restriction GPO:** Block `.exe` files from `%TEMP%` and `%APPDATA%` (AppLocker rules)
- **Audit Policy GPO:** Enable logon/logoff auditing, object access auditing, privilege use

Verified GPO application with `gpresult /r` from client machine.

---

### Project 5 – PowerShell Automation | Score: 100/100
**Objective:** Write PowerShell scripts to automate common sysadmin tasks.

**Scripts written:**

```powershell
# Bulk user creation from CSV
$users = Import-Csv "C:\users.csv"
foreach ($user in $users) {
    New-ADUser `
        -Name "$($user.FirstName) $($user.LastName)" `
        -SamAccountName $user.Username `
        -UserPrincipalName "$($user.Username)@ucf.local" `
        -Path "OU=$($user.Department),DC=UCF,DC=LOCAL" `
        -AccountPassword (ConvertTo-SecureString $user.Password -AsPlainText -Force) `
        -Enabled $true
    Write-Host "Created user: $($user.Username)"
}
```

```powershell
# System inventory report
$computers = Get-ADComputer -Filter * -Properties *
foreach ($computer in $computers) {
    [PSCustomObject]@{
        Name = $computer.Name
        OS = $computer.OperatingSystem
        LastLogon = $computer.LastLogonDate
        IPv4 = (Resolve-DnsName $computer.Name -ErrorAction SilentlyContinue).IPAddress
    }
} | Export-Csv "C:\inventory.csv" -NoTypeInformation
```

```powershell
# Disabled accounts cleanup
$cutoffDate = (Get-Date).AddDays(-90)
Get-ADUser -Filter {LastLogonDate -lt $cutoffDate -and Enabled -eq $true} |
    Disable-ADAccount
    Write-Host "Disabled: $($_.SamAccountName)"
```

---

### Project 6 – Monitoring, Backup & Recovery | Score: 100/100
**Objective:** Configure Windows Server Backup, set up Event Viewer monitoring, create performance baselines, and test recovery procedures.

**Completed tasks:**
- Configured Windows Server Backup to back up C:\Data to network share
- Created scheduled backup task (daily at 2 AM)
- Set up Event Viewer custom view for security events (4625 failed logons, 4720 user created)
- Configured Performance Monitor with CPU, Memory, Disk I/O counters
- Simulated and recovered from a failed service scenario using `sc` command
- Documented RTO/RPO for the lab environment

---

## 📊 Summary
| Project | Score |
|---------|-------|
| P1: VM Setup | 20/20 |
| P2: Active Directory | 100/100 |
| P3: DNS & DHCP | 105/105 |
| P4: Group Policy | 90/100 |
| P5: PowerShell | 100/100 |
| P6: Monitoring & Backup | 100/100 |
| **Overall** | See transcript |

---

## 🛠 Technologies Used
- Oracle VirtualBox 7.x
- Windows Server 2022 Standard
- Windows 10 Enterprise (client VM)
- Active Directory Domain Services
- DNS / DHCP Server roles
- Group Policy Management Console (GPMC)
- PowerShell 5.1 + PowerShell ISE
- Windows Server Backup
- Event Viewer / Performance Monitor

---

## 🎯 Career Relevance
This course maps directly to: **Microsoft AZ-800** (Administering Windows Server Hybrid Core Infrastructure) and **AZ-104** (Azure Administrator). Active Directory and PowerShell are required skills for virtually every enterprise IT and cybersecurity role. Understanding AD is essential for red team/blue team operations.

---

*UCF Information Technology Program | Spring 2025*
