\# Lab 8 – User Folder Management



\## Overview



This lab covers two Active Directory user-folder management tasks:



1\. Assigning network home folders to domain users.

2\. Configuring folder redirection through Group Policy.



The exercises use Active Directory Users and Computers (ADUC), File Explorer and Group Policy Management on the Windows Server 2025 domain controller.



\## Lab Environment



| Component | Configuration |

|---|---|

| Domain | `ad.local` |

| Domain Controller | DC01 |

| Client | CLIENT01 |

| User account | Kelsier Mistborn |

| Home folder location | `C:\\CompanyData\\Home\\Kelsier` |

| Home folder share | `\\\\DC01\\Home\\Kelsier` |

| Folder redirection location | `C:\\CompanyData\\RedirectedFolders` |

| Folder redirection share | `\\\\DC01\\RedirectedFolders` |



\## Exercise 1 – Assigning a Network Home Folder



\### Objective



Assign a domain user a dedicated network folder, accessible through a mapped drive.



\### Tasks Completed



\- Created a dedicated folder for Kelsier on DC01.

\- Configured folder permissions for the individual user.

\- Opened the user's properties in Active Directory Users and Computers.

\- Used the Profile tab to assign a network home folder.

\- Configured drive `H:` to connect to:



`\\\\DC01\\Home\\Kelsier`



\### Key Concepts



\- A home folder provides a central network location for an individual user.

\- A UNC path identifies a network resource.

\- A mapped drive letter provides convenient access to a network folder.

\- NTFS permissions control access to the underlying files and folders.



\## Exercise 2 – Folder Redirection



\### Objective



Configure Group Policy to redirect users' Documents folders to a central network location.



\### Tasks Completed



\- Created the `RedirectedFolders` directory on DC01.

\- Shared the directory using Advanced Sharing.

\- Configured share permissions.

\- Created a Group Policy Object named `User Folder Direction`.

\- Linked the GPO to the `Users` OU.

\- Opened the Group Policy Management Editor.

\- Navigated to:



`User Configuration → Policies → Windows Settings → Folder Redirection → Documents`



\### Documents Configuration



| Setting | Configuration |

|---|---|

| Setting | Basic – Redirect everyone's folder to the same location |

| Target folder location | Create a folder for each user under the root path |

| Root path | `\\\\DC01\\RedirectedFolders` |



Windows creates a separate folder for each user under the configured root path.



For example:



`\\\\DC01\\RedirectedFolders\\Kelsier\\Documents`



\### Key Concepts



\- Folder redirection moves the storage location of selected user folders from the local profile to a network location.

\- Group Policy allows administrators to configure folder redirection centrally.

\- A separate folder is created for each user.

\- Share permissions and NTFS permissions work together to control network access.



\## Skills Practised



\- Creating and managing network folders.

\- Assigning home folders through Active Directory Users and Computers.

\- Configuring mapped network drives.

\- Creating and configuring network shares.

\- Understanding share and NTFS permissions.

\- Creating and linking Group Policy Objects.

\- Configuring Documents folder redirection.



\## Scope Notes



This lab focuses on configuration through Windows graphical administration tools.



Logon scripts were not configured as part of this exercise. Folder redirection was configured but was not tested through a separate CLIENT01 sign-in.

