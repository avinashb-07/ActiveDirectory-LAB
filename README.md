# ActiveDirectory-LAB


**Active Directory Lab: Multi-Client Domain Environment**

## Overview

Designed and deployed a Windows Server 2022 domain controller in a VirtualBox environment, then configured Active Directory, DNS and Group Policy and joined multiple Windows 10 Pro client machines to the domain. I created users and Organizational Units (OUs), and linked GPOs at the domain level to enforce security policies and manage access. The documentation below covers my IP addressing plan, the GPOs used for testing, and the issues I ran into, their causes and how I fixed them.

# Hardware Requirements

- Minimum : 2GB on Domain Controller & 2GB on Client VMs
- Recommended : 6GB on Domain Controller & 4GB on Client VMs

# Architecture

- DC: Windows Server 2022 (Active Directory and DNS) (ISO)
- Clients: Windows 10 Pro (ISO)
- Network: Virtual Internal Network and NAT for internet

# Skills Utilized

- Active Directory installation & management
- DNS and static IP configuration
- Group Policy administration
- Windows client/server networking
- Virtualization
- IT troubleshooting & documentation

# Objective For Project

- Understand the fundamental concepts of Active Directory and its role in network administration
- Develop skills in utilizing virtualization software to create and manage virtual machines
- Learn to set up and manage a Domain Controller within a network infrastructure
- Develop problem-solving skills through troubleshooting any issues encountered during the setup and configuration process
- Use PowerShell commands for administrative tasks, such as restarting the DNS service
- Understand domain connectivity principles and authentication mechanisms, exemplified through logging into user accounts within a domain environment





```mermaid
flowchart TB
    NET((Internet)) ---|NAT adapter| DC["DC1: Windows Server 2022<br>AD DS and DNS, lab.trial<br>192.168.10.1"]
    DC --- LAN{{"Internal network 192.168.10.0/24"}}
    LAN --- C1["Client 1<br>192.168.10.10"]
    LAN --- C2["Client 2<br>192.168.10.11"]
    LAN --- C3["Client 3<br>192.168.10.12"]
    LAN --- C4["Client 4<br>192.168.10.13"]
    LAN --- C5["Client 5<br>192.168.10.14"]
```



## Steps Taken

- Installed Windows Server 2022 and promoted to Domain controller
- Installed Windows 10 Pro into multiple client VMs
- Configured DNS for domain lab.trial
- Created Organizational Units
- Added users and groups inside OUs
- Applied Group Policies (ex: enforcing password rules and restricting access to various settings)
- Joined multiple client VMs to the domain
- Verified policies and login authentication

(The issues I came across are covered in the troubleshooting notes below.)

## Documentation

- [IP Addressing Plan](Documentation/IP-Plan.md)
- [Group Policy Examples](Documentation/GPO-Examples.md)
- [Troubleshooting Notes](Documentation/Troubleshooting.md)

## Screenshots

Active Directory Users
![Active Directory Users](Screenshots/AD-Users.png)
Client Domain Login
![Client Domain Login](Screenshots/Client-Login.png)
GPO Examples
![GPO Example](Screenshots/GPOs.png)

