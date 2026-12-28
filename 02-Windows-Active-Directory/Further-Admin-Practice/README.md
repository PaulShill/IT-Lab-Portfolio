\# Active Directory Administration – Taldain



\## Overview



For this lab I expanded my existing Active Directory environment by creating a fictional organisation based on Taldain from Brandon Sanderson's \*White Sand\*.



The aim was to get more hands-on experience with everyday Active Directory administration, particularly creating Organisational Units (OUs), managing user accounts, setting up security groups and managing group membership.



The organisation includes employees from both Dayside and Darkside, with separate departments and responsibilities.



I completed the exercises using Active Directory Users and Computers (ADUC). I'll cover the equivalent tasks using PowerShell in a separate lab.



\## Lab Environment



\- Domain: `ad.local`

\- Domain Controller: DC01

\- Client: CLIENT01

\- Virtualisation: Hyper-V

\- Administration tool: Active Directory Users and Computers (ADUC)



\---



\## 1. Creating Organisational Units



I started by creating a new OU structure to organise the Taldain Administration Authority.



The organisation is divided into Dayside and Darkside, with separate departmental OUs underneath each division.



The structure was:



```text

ad.local

└── Taldain

├── Dayside

│ ├── Diem

│ ├── Trackts

│ └── Administration

│

├── Darkside

│ ├── Research

│ └── Security

│

└── SharedServices

```



The aim was to keep the directory organised and make it easier to manage users according to their department and organisational responsibilities.



All eight OUs were created using ADUC.



\## 2. Creating Security Groups



Once the OU structure was in place, I created six Global Security groups within the SharedServices OU.



| Security Group | Purpose |

|---|---|

| GG\_Dayside\_Diem | Diem personnel |

| GG\_Dayside\_Trackts | Trackt personnel |

| GG\_Dayside\_Admin | Dayside administration |

| GG\_Darkside\_Research | Darkside research personnel |

| GG\_Darkside\_Security | Darkside security personnel |

| GG\_Taldain\_AllStaff | All employees |



All groups were configured with:



\- Group scope: Global

\- Group type: Security



I used a consistent naming convention, with `GG` identifying a Global Group, followed by the division and department.



\## 3. Creating User Accounts



I created ten user accounts and placed them in their respective departmental OUs.



The accounts were based on characters from Brandon Sanderson's \*White Sand\*, alongside two fictional employees created specifically for the exercise.



\### Employee directory



| Name | Username | Division | Department |

|---|---|---|---|

| Kenton | kenton | Dayside | Diem |

| Aarik | aarik | Dayside | Administration |

| Drile | drile | Dayside | Diem |

| Ais | ais | Dayside | Trackts |

| Khrissalla | khrissalla | Darkside | Research |

| Baon | baon | Darkside | Security |

| Allstren Cynder | acynder | Darkside | Research |

| Jon Acron | jacron | Darkside | Research |

| Lossandin Los'een | lloseen | Dayside | Administration |

| Kerztian Ker'reen | kkerreen | Dayside | Trackts |



\### User account configuration



For each account I populated the relevant information, including:



\- First name and surname, where applicable

\- Display name

\- User logon name

\- Job title

\- Department

\- Office

\- City

\- Country

\- Description



I also configured the initial account settings:



\- Accounts enabled.

\- Unique temporary passwords assigned.

\- User must change password at next logon.

\- Password never expires left unchecked.

\- Accounts configured without an expiry date.



Where possible, I used established information about the characters and locations from \*White Sand\*. Job titles and departmental assignments were created for the fictional organisation.



\## 4. Assigning Users to Security Groups



After creating the accounts, I assigned each employee to their appropriate departmental security group.



The group membership was configured as follows:



| Security Group | Members |

|---|---|

| GG\_Dayside\_Diem | Kenton, Drile |

| GG\_Dayside\_Trackts | Ais, Kerztian Ker'reen |

| GG\_Dayside\_Admin | Aarik, Lossandin Los'een |

| GG\_Darkside\_Research | Khrissalla, Allstren Cynder, Jon Acron |

| GG\_Darkside\_Security | Baon |

| GG\_Taldain\_AllStaff | All ten employees |



I used the Members tab within each group's Properties to add the relevant accounts.



All ten employees were also added to the GG\_Taldain\_AllStaff group.



This gave me practical experience of managing group membership through ADUC and reinforced the importance of using security groups to organise access rather than managing individual users separately.



\## 5. Password Administration



I completed three password reset requests based on typical IT support scenarios.



The accounts involved were:



\- Kenton

\- Khrissalla

\- Aarik



For each account I:



1\. Located the user in ADUC.

2\. Opened the Reset Password option.

3\. Assigned a new temporary password.

4\. Selected the option requiring the user to change their password at next logon.

5\. Verified that the account remained enabled.



I also reviewed the Account tab within each user's Properties to check the account configuration.



This exercise provided experience of handling basic password-related support requests and managing user authentication settings.



\## 6. Verification and Testing



Once the accounts and groups had been configured, I carried out a final review of the Active Directory environment.



The checks included:



\### Organisational Units



\- Checked the OU hierarchy.

\- Confirmed that departmental OUs were underneath the correct parent OUs.

\- Checked that users had been placed in the correct locations.



\### User Accounts



\- Checked all ten user accounts.

\- Reviewed account names and logon names.

\- Reviewed the user attributes.

\- Checked account status.

\- Confirmed departmental OU placement.



\### Security Groups



\- Checked that all six security groups existed.

\- Confirmed Global scope and Security group type.

\- Reviewed departmental group membership.

\- Checked membership of the all-staff group.



\### Password Administration



\- Reviewed the three accounts that had undergone password resets.

\- Checked that the accounts remained enabled.

\- Reviewed the password change requirements.

\- Checked that Password never expires was not selected.



\## 7. Skills Practised



This lab gave me practical experience with several everyday Active Directory administration tasks.



The main areas covered were:



\- Active Directory Users and Computers (ADUC).

\- Creating and managing Organisational Units.

\- Structuring an Active Directory environment.

\- Creating user accounts.

\- Configuring user account properties.

\- Managing employee information.

\- Creating Global Security groups.

\- Understanding group scope and group type.

\- Assigning users to security groups.

\- Managing group membership.

\- Resetting user passwords.

\- Configuring password change requirements.

\- Checking account status and configuration.

\- Verifying Active Directory objects.



\## 8. Evidence



I've included three screenshots showing the main stages of building the Taldain Active Directory environment.



| Screenshot | Description |

|---|---|

| ADUC-Admin-Lab-Creating-The-OUs...png | Creating the Taldain organisational unit structure in ADUC |

| ADUC-Admin-Creating-Users.png | Creating the employee user accounts |

| ADUC-Admin-Creating-Security-Groups...png | Creating the departmental Global Security groups |



The screenshots document the OU creation, user account creation and security group configuration.



\## 9. Outcome



Successfully completed the creation and configuration of a fictional organisation within my existing Active Directory domain.



The lab provided additional hands-on experience with user administration, organisational structure, security groups and password management.



It also reinforced the importance of keeping an Active Directory environment organised and using groups to simplify user administration.

