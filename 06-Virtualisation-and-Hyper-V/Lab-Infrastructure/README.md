\# Lab Infrastructure



This section documents the overall infrastructure of my Hyper-V home lab and how the different components work together.



The lab runs on my Windows 11 Pro host machine using Hyper-V. I created a Windows Server 2025 virtual machine to act as the domain controller and a Windows 11 virtual machine to act as a client workstation.



Both virtual machines are connected to the same internal virtual switch.



\## Lab Environment



The main components of the lab are:



| Component | Configuration | Purpose |

|---|---|---|

| Host Machine | Windows 11 Pro | Runs Hyper-V and hosts the virtual machines |

| Virtual Switch | AD-Lab-Internal | Provides connectivity between the host and virtual machines |

| DC01 | Windows Server 2025 | Domain controller and DNS server |

| CLIENT01 | Windows 11 | Client workstation |

| Domain | ad.local | Active Directory domain |

| Network | 192.168.50.0/24 | Internal lab network |



\## Network Layout



The lab uses an internal Hyper-V virtual switch called `AD-Lab-Internal`.



The following IP addresses are used:



| Device | IP Address |

|---|---|

| Host vEthernet Adapter | 192.168.50.1 |

| DC01 | 192.168.50.10 |

| CLIENT01 | 192.168.50.20 |



\## Infrastructure Overview



The basic layout of the environment is:



```text

Windows 11 Pro Host

|

| Hyper-V

|

AD-Lab-Internal

Internal Switch

|

+----+----+

| |

DC01 CLIENT01

| |

Windows Windows

Server 11

2025 Client

|

Active Directory

|

ad.local

