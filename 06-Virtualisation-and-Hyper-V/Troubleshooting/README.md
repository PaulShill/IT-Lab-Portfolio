\# Hyper-V Troubleshooting



This section documents some of the issues I encountered while setting up and working with my Hyper-V home lab, along with the solutions I used.



\## 1. Windows Installation Boot Prompt



\### Issue



When starting a Generation 2 virtual machine from a Windows installation ISO, the virtual machine displayed the following prompt:



`Press any key to boot from CD or DVD`



Initially, pressing the Space bar did not start the installation.



\### Resolution



I found that pressing Enter successfully triggered the boot process and allowed the Windows installation to continue.



\### What I Learned



This was a useful reminder that small differences in keyboard input can affect virtual machine installation, even when the ISO and boot configuration are correct.



\## 2. Enhanced Session Mode Connection



\### Issue



I encountered a problem connecting to a virtual machine using Hyper-V Enhanced Session Mode. The Remote Desktop permission issue prevented the enhanced connection from working as expected.



\### Resolution



I used Basic Session Mode instead, which allowed me to access and work with the virtual machine.



\### What I Learned



Hyper-V provides different ways to connect to virtual machines. Enhanced Session Mode offers additional functionality, but Basic Session Mode provides an alternative when enhanced connectivity is unavailable or not working correctly.



\## Troubleshooting Approach



When troubleshooting Hyper-V issues, I found it useful to:



\- Check the virtual machine configuration.

\- Confirm the correct installation media is attached.

\- Check the virtual machine generation and boot settings.

\- Try an alternative connection method where appropriate.

\- Make one change at a time so that I can identify what resolves the issue.



\## What I Learned



Working through these issues gave me practical experience of troubleshooting virtual machine installation and connectivity problems.



It also reinforced the importance of understanding the different configuration and connection options available in Hyper-V, rather than assuming that every issue is caused by the guest operating system.

