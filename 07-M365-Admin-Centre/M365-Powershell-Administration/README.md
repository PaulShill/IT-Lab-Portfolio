\# Lab 10 – Microsoft 365 PowerShell Administration



\## Overview



In this lab I used PowerShell to carry out administrative tasks across Microsoft 365, Microsoft Entra ID and Exchange Online.



I worked with both Microsoft Graph PowerShell and Exchange Online PowerShell, using commands to retrieve information, manage user accounts, inspect groups and manage mailbox permissions.



I also gained practical experience using both Windows PowerShell 5.1 and PowerShell 7.7.1.



\## PowerShell Environments



I used two PowerShell environments during this lab:



\- \*\*Windows PowerShell 5.1:\*\* Used for Exchange Online administration.

\- \*\*PowerShell 7.7.1:\*\* Used for Microsoft Graph and Entra ID administration.



This gave me experience working with both versions and understanding how different Microsoft 365 modules can be used across the environments.



\## 1. Microsoft Graph PowerShell



Installed and used the Microsoft Graph PowerShell SDK to connect to my Microsoft 365 test tenant.



Authenticated using delegated permissions and device code authentication.



\### Tasks completed



\- Connected to Microsoft Graph.

\- Retrieved the current Graph connection context using `Get-MgContext`.

\- Listed users in the tenant using `Get-MgUser`.

\- Retrieved individual user information.

\- Listed Entra ID groups using `Get-MgGroup`.

\- Retrieved group information and membership for the Sales Team group.



\### User administration



Created and managed a test user called Teft using Microsoft Graph.



The following tasks were completed:



\- Created the Teft user account.

\- Configured the account with an initial password.

\- Set the account to disabled initially.

\- Updated the user's job title to IT Support Technician.

\- Updated the department to IT.

\- Set the usage location to GB.

\- Enabled the account.

\- Disabled the account again.



Verified the user properties and account status using Microsoft Graph commands.



\## 2. Exchange Online PowerShell



Connected to Exchange Online using Windows PowerShell 5.1 and the Exchange Online Management module.



\### Tasks completed



\- Connected to Exchange Online.

\- Retrieved connection information.

\- Listed mailboxes using `Get-EXOMailbox`.

\- Retrieved individual mailbox information.

\- Inspected mailbox configuration and recipient types.



\### Shared mailbox administration



Created a shared mailbox called Projects.



\- Display name: Projects Team

\- Email address: projects@paulshillgmail.onmicrosoft.com



Configured mailbox permissions for Hoid:



\- Granted Full Access permission.

\- Granted Send As permission.



Used the following commands to inspect the mailbox permissions:



\- `Get-MailboxPermission`

\- `Get-RecipientPermission`



\### Distribution groups and mail flow



\- Retrieved membership information for the Sales Team distribution group.

\- Reviewed existing Exchange Online mail flow rules using `Get-TransportRule`.

\- Checked rule names, status, mode and priority.



\## 3. Evidence



Screenshots are included to demonstrate the practical work completed during the lab.



| Screenshot | Description |

|---|---|

| `7-powershell-connecting-to-ms-graph.png` | Connecting to Microsoft Graph using PowerShell 7 |

| `7-powershell-connecting-to-the-tenant.png` | Connecting to the Microsoft 365 tenant |

| `7-powershell-creating-a-mailbox.png` | Creating the Projects shared mailbox |

| `7-powershell-getting-mailbox-info.png` | Retrieving Exchange Online mailbox information |

| `7-powershell-querying-entra.png` | Querying Microsoft Entra ID using Microsoft Graph |

| `7-powershell-updating-user-details.png` | Updating user information using Microsoft Graph |



\## 4. What I Learned



This lab gave me practical experience using PowerShell for Microsoft 365 administration rather than relying entirely on the graphical admin centres.



I gained experience with:



\- Connecting to Microsoft Graph and Exchange Online.

\- Retrieving and filtering information from Microsoft 365.

\- Managing Entra ID user accounts.

\- Working with group membership.

\- Creating and updating user accounts.

\- Enabling and disabling accounts.

\- Managing shared mailboxes and mailbox permissions.

\- Inspecting distribution groups and mail flow rules.

\- Using both Windows PowerShell 5.1 and PowerShell 7.7.1.



It also helped me become more comfortable working with Microsoft Graph commands and understanding how PowerShell can be used to manage Microsoft 365 services.



\## Conclusion



This lab completed my practical Microsoft 365 PowerShell administration exercises.



I now have experience using both Microsoft Graph and Exchange Online PowerShell to carry out common administrative tasks, including user management, group queries, shared mailbox configuration and permission management.

