\# Device Registration and Management



\## Overview



This lab covers creating a Windows 11 virtual machine in Hyper-V, joining it to Microsoft Entra ID and reviewing the resulting device record and audit logs.



The aim was to understand how a Windows device becomes registered in an Entra tenant and how to find the information generated during the process.



\## Environment



\- Microsoft Entra ID Free

\- Windows 11 Enterprise virtual machine

\- Hyper-V running on Windows 11 Pro

\- Cloud-only Entra tenant

\- Test account: IT Admin 01



\## 1. Creating the virtual machine



Created a new virtual machine in Hyper-V for the Entra device registration exercise.



The VM was configured with:

\- Generation 2

\- 4 GB RAM

\- 4 virtual processors

\- Secure Boot enabled

\- Windows 11 Enterprise installed



Windows 11 has hardware security requirements, including TPM 2.0 and Secure Boot. These need to be considered when creating a new Hyper-V virtual machine.



During setup, an issue with Enhanced Session Mode and Remote Desktop permissions was encountered. Basic Session Mode was used to access the virtual machine.



\## 2. Joining the device to Microsoft Entra ID



Signed into Windows using the test account and opened:



\*\*Settings → Accounts → Access work or school\*\*



Selected the option to connect a work or school account and connected the device to the Default Directory Entra tenant.



The device was successfully joined to Microsoft Entra ID.



\## 3. Checking the device in Entra



Opened the Microsoft Entra admin centre and navigated to:



\*\*Devices → All devices\*\*



Located the newly joined device and reviewed its properties.



The device record showed:



\- Join type: Microsoft Entra joined

\- Enabled: Yes

\- Operating system: Windows

\- Owner: IT Admin 01

\- MDM: None



The MDM value of None indicates that the device is not enrolled in Microsoft Intune. Entra joining a device does not automatically mean that it is Intune-managed.



\## 4. Reviewing device settings



Opened the device settings in the Entra admin centre and reviewed the available options.



These included:



\- Requiring MFA when registering or joining devices

\- Maximum number of devices per user

\- Whether Global Administrators are added as local administrators

\- Whether the registering user is added as a local administrator



Also reviewed the additional local administrator management options.



No changes were made to these settings as part of this exercise.



\## 5. Reviewing audit logs



Navigated to:



\*\*Devices → Audit logs\*\*



Reviewed the events generated during the device registration process.



The following successful activities were identified:



\- Register device

\- Add registered owner to device

\- Add registered user to device

\- Add device



Opened individual audit events and reviewed the Activity and Target details.



The logs showed that the Device Registration Service performed the device registration and creation operations.



This demonstrated how Entra records device-related activity and how the audit logs can be used to identify the operations performed during registration.



\## What I learned



\- How to create a Windows 11 virtual machine using Hyper-V.

\- How to connect a Windows device to a Microsoft Entra tenant.

\- The difference between Microsoft Entra registered and Microsoft Entra joined devices.

\- How to locate a device and review its properties in Entra.

\- The purpose of device ownership and device registration settings.

\- The difference between Entra joining a device and managing it through Intune.

\- How to use audit logs to review device registration activity.

\- How to identify the Device Registration Service as the application responsible for registration operations.



\## Limitations



This lab used the free Microsoft Entra ID plan.



Intune device management and paid Conditional Access functionality were not configured. The exercise focused on device joining, registration, configuration and audit log inspection.

