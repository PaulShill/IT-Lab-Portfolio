\# Hyper-V Virtualisation Lab



This section documents the Hyper-V environment I built on my Windows 11 Pro laptop to practise virtualisation and Windows infrastructure administration.



I wanted to build a working lab environment where I could create and manage virtual machines, configure virtual networking and practise administering Windows Server and Windows client operating systems.



The environment also provides the foundation for my Active Directory lab, which is documented separately in this portfolio.



\## What I Used



\- Windows 11 Pro (host machine)

\- Microsoft Hyper-V

\- Windows Server 2025

\- Windows 11 virtual machine

\- Hyper-V Virtual Switch Manager

\- Windows PowerShell



\## What I've Done



\- Enabled and configured Hyper-V on my Windows 11 Pro laptop.

\- Created virtual machines using Hyper-V.

\- Configured virtual machine hardware and resource allocation.

\- Created and configured virtual switches for the lab environment.

\- Configured network settings for the host and virtual machines.

\- Set up a Windows Server environment (DC01).

\- Created a Windows 11 client machine (CLIENT01).

\- Configured networking between the virtual machines.

\- Used the environment to build and practise Active Directory administration.



\## Lab Environment



The virtual environment currently includes:



| Machine | Purpose |

|---|---|

| Host | Windows 11 Pro running Hyper-V |

| DC01 | Windows Server 2025 domain controller |

| CLIENT01 | Windows 11 client machine |



The Active Directory environment uses the `ad.local` domain.



\## Repository Structure



\### Hyper-V Host Configuration



Documents the host machine and the Hyper-V environment.



\### Virtual Machine Deployment



Covers the creation and configuration of virtual machines, including hardware allocation and VM settings.



\### Virtual Networking



Documents virtual switches, network adapter configuration and IP addressing.



\### Lab Infrastructure



Provides an overview of how the virtual machines fit together to create the lab environment.



\### Troubleshooting



Documents problems encountered during configuration and the steps taken to resolve them.



\## Evidence



Screenshots are included throughout the folders to show the actual configuration of the Hyper-V environment.



These include:



\- Host system specifications.

\- Hyper-V Manager.

\- DC01 virtual machine configuration.

\- CLIENT01 virtual machine configuration.

\- Virtual switch configuration.

\- DC01 network settings.

\- CLIENT01 network settings.



\## Related Projects



My Active Directory lab, including Windows Server installation, domain configuration, DNS, organisational units, user accounts and security groups, is documented separately:



\[Windows Active Directory Lab](../02-Windows-Active-Directory/active-directory-hyper-v/readme.md)



\## What I Learned



Building this environment gave me practical experience of working with Hyper-V and understanding how virtual machines and virtual networking fit together.



It also gave me a platform to practise Windows Server administration, Active Directory and network troubleshooting without needing separate physical machines.

