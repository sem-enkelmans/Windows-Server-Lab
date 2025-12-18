# 🏗️ Windows Server 2022 Active Directory Lab

## 📋 Project Overview
Complete on-premises Active Directory environment built from scratch for portfolio demonstration. Includes domain controller, DNS server, and organizational unit structure.

## 🏛️ Lab Architecture
- **Domain:** enkel.local
- **Domain Controller:** WIN-1CNL2TR0CNS
- **IP Address:** 192.168.10.10/24
- **DNS Server:** 192.168.10.10
- **Virtualization:** Oracle VirtualBox 7.0
- **Network:** Internal Network 'labint'

## 📸 Screenshots Gallery

### Active Directory Installation
![AD Installation](Screenshots/Server/01-AD-Installation.png)

### Active Directory Management Console
![ADUC Console](Screenshots/Server/02-ADUC-Console.png)

### DNS Manager
![DNS Manager](Screenshots/Server/03-DNS-Manager.png)

### DNS Zones Configuration
![DNS Zones](Screenshots/Server/04-DNS-Zones.png)

### Server Manager Dashboard
![Server Manager](Screenshots/Server/05-Server-Manager.png)

### Network Configuration
![Network Config](Screenshots/Server/06-Network-Config.png)

## 🚀 Features Implemented
✅ Active Directory Domain Services  
✅ Integrated DNS Server  
✅ Organizational Unit Structure  
✅ User & Group Management  
✅ PowerShell Automation  
✅ Network Configuration  
✅ Full Documentation

## 📁 Project Structure
\\\
Windows-Server-Lab/
├── Documentation/
│   ├── Active-Directory/    # AD design and OU structure
│   ├── Installation/        # Step-by-step installation
│   ├── Network/            # Network design and IP schema
│   └── Security/           # Security policies
├── Scripts/
│   ├── AD/                 # AD automation scripts
│   ├── FileServer/         # File share configuration
│   └── Network/            # Network configuration
├── Screenshots/
│   ├── Client/             # Client configuration
│   └── Server/             # Server configuration (6 screenshots)
├── Backups/                # Configuration backups
└── Logs/                   # Installation logs
\\\

## 🛠️ Technologies Used
- Windows Server 2022
- Active Directory Domain Services
- DNS Server
- PowerShell 7.0+
- Oracle VirtualBox
- Git & GitHub

## 🎯 Skills Demonstrated
- **Windows Server 2022** installation and configuration
- **Active Directory** deployment and management
- **DNS Server** configuration and troubleshooting
- **PowerShell** automation and scripting
- **Network** configuration (static IP, DNS)
- **Virtualization** with VirtualBox
- **Documentation** and version control with Git

## 🚀 Getting Started
### Prerequisites
- Oracle VirtualBox 7.0+
- Windows Server 2022 ISO
- Minimum 4GB RAM for VM

### Installation Steps
1. Create VM with Internal Network 'labint'
2. Install Windows Server 2022
3. Configure static IP: 192.168.10.10/24
4. Install Active Directory Domain Services
5. Create OU structure and test users
6. Configure DNS and verify operation

## 📚 Documentation
Detailed documentation available in the Documentation folder.

## 👤 Author
**Sem Enkelmans** - ICT Student  
Portfolio project demonstrating enterprise infrastructure skills.

## 📄 License
Educational use - Portfolio project
