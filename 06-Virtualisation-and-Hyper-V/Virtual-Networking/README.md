\# Virtual Networking



This section documents the virtual networking I configured for my Hyper-V home lab.



I created an internal virtual switch to allow my virtual machines to communicate with each other and with the host machine. I then configured static IP addresses for the host virtual network adapter, the domain controller and the Windows 11 client.



\## Virtual Switch



I created an internal virtual switch called `AD-Lab-Internal` using Hyper-V Virtual Switch Manager.



An internal switch allows communication between:

\- Virtual machines connected to the switch.

\- The Windows host machine.



!\[Hyper-V Virtual Switch Configuration](hyper-v-virtual-switches.png)



\## IP Address Configuration



I used the `192.168.50.0/24` subnet for the lab network.



The following static IP addresses were configured:



| Device | IP Address | Purpose |

|---|---|---|

| Host vEthernet Adapter | 192.168.50.1 | Host connectivity to the lab |

| DC01 | 192.168.50.10 | Domain controller and DNS server |

| CLIENT01 | 192.168.50.20 | Windows 11 client |



\### Host Virtual Network Adapter



I configured the host's virtual network adapter with a static IP address so that the host could communicate with the virtual machines on the internal network.



!\[Host Virtual Network Adapter](hyper-v-dc01-ip-settings.png)



\### DC01



I assigned DC01 the static IP address `192.168.50.10`.



As the domain controller also provides DNS services for the lab, the network configuration is important for domain name resolution and communication between the machines.



!\[DC01 IP Configuration](hyper-v-dc01-ip-settings.png)



\### CLIENT01



I assigned CLIENT01 the static IP address `192.168.50.20` so that it could communicate with the domain controller.



!\[CLIENT01 IP Configuration](hyper-v-client01-ip-settings.png)



\## What I Practised



\- Creating an internal virtual switch in Hyper-V.

\- Understanding the difference between internal and external virtual switches.

\- Configuring static IP addresses.

\- Understanding how the host virtual network adapter connects to an internal virtual network.

\- Configuring network settings for Windows Server and Windows client virtual machines.

\- Building a network that supports an Active Directory domain environment.



\## What I Learned



This exercise helped me understand how Hyper-V networking works and how virtual machines communicate with the host and each other.



Configuring static IP addresses also reinforced the importance of having a consistent network configuration in an Active Directory environment, particularly when a server is providing DNS services.



Having a dedicated internal network gives me a controlled environment in which to practise Windows networking and infrastructure administration.

