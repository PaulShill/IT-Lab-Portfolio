\# Virtual Machine Deployment



This section documents the virtual machines I created using Hyper-V for my home lab.



I created two main virtual machines, a Windows Server 2025 domain controller and a Windows 11 client machine. These provide the foundation for practising Windows Server administration, Active Directory and network configuration.



\## Virtual Machines



\### DC01



DC01 is my Windows Server 2025 virtual machine. It acts as the domain controller for my lab environment.



Configuration:

\- Operating System: Windows Server 2025 Standard Evaluation

\- Installation Type: Desktop Experience

\- Virtual Machine Generation: Generation 2

\- Domain: ad.local

\- Role: Domain Controller

\- Additional Role: DNS Server



!\[DC01 Virtual Machine Configuration](hyper-v-dc01-specs.png)



\### CLIENT01



CLIENT01 is my Windows 11 virtual machine. I use it as a client endpoint to practise connecting to and working within the Active Directory domain.



Configuration:

\- Operating System: Windows 11

\- Virtual Machine Generation: Generation 2

\- Domain: ad.local

\- Role: Client workstation



!\[CLIENT01 Virtual Machine Configuration](hyper-v-client01-settings.png)



\## What I Practised



\- Creating Generation 2 virtual machines.

\- Installing Windows Server 2025.

\- Installing Windows 11 in a virtual machine.

\- Configuring virtual machine hardware.

\- Allocating memory and processor resources.

\- Configuring virtual hard disks.

\- Setting up the virtual machines for use in an Active Directory environment.



\## What I Learned



Creating these virtual machines gave me practical experience of deploying different operating systems within Hyper-V.



I also gained a better understanding of how virtual machine generations, hardware allocation and virtual storage affect the configuration of a virtual environment.



Using separate server and client machines allowed me to build a more realistic environment for practising Windows infrastructure administration.

