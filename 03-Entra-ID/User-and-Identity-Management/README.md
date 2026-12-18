\# Microsoft Entra ID – User and Identity Management



\## Overview



This lab covers user and identity administration using Microsoft Entra ID. I created a test tenant and used it to practise common tasks involved in managing user accounts, security groups and authentication.



The exercises were completed using the Microsoft Entra admin centre and Microsoft My Account portal.



\## Environment



\- Platform: Microsoft Entra ID

\- Licence: Microsoft Entra ID Free

\- Admin centre: https://entra.microsoft.com

\- Tenant: Personal test tenant

\- Security defaults: Enabled



\## 1. User Account Management



Created several test user accounts and explored the available user properties.



Tasks completed:

\- Created user accounts.

\- Updated identity information.

\- Updated job information, including job title, department and employee ID.

\- Updated contact information.

\- Set usage location to United Kingdom.

\- Enabled and disabled user accounts.



!\[User account management](Entra-Disabling-User-Accounts.png)



\## 2. Security Group Management



Created an assigned-membership security group called `IT-Support`.



Tasks completed:

\- Created a security group.

\- Selected Assigned membership.

\- Added test users to the group.

\- Checked group membership.



!\[Group creation](Entra-Group-Creation.png)



!\[Group membership](Entra-Group-Members.png)



\## 3. Password Management



Used the administrator account to reset a test user's password.



This demonstrated how an administrator can restore access when a user has forgotten their password.



!\[Password reset](Entra-Resetting-Passwords.png)



\## 4. Authentication Methods



Explored the authentication methods available for a user account.



Tasks completed:

\- Reviewed registered authentication methods.

\- Created a Temporary Access Pass (TAP).

\- Explored TAP activation duration and one-time-use settings.

\- Registered Microsoft Authenticator through the user's Security info page.

\- Confirmed Microsoft Authenticator appeared as a registered authentication method.



!\[Authentication methods](Entra-Configuring-Authentication-Methods.png)



\## 5. Multifactor Authentication (MFA)



Explored the different approaches to configuring MFA in Microsoft Entra ID.



\### Security defaults



\- Checked the tenant's Security defaults configuration.

\- Confirmed Security defaults were enabled.

\- Reviewed the protections provided by Security defaults.



\### Per-user MFA



\- Opened the Per-user MFA management page.

\- Enabled MFA for the test account.

\- Confirmed the account reached the Enforced status.

\- Tested the sign-in experience and confirmed MFA was working.

\- Subsequently disabled Per-user MFA.



Security defaults remained enabled throughout the final configuration.



The successful MFA sign-in test was performed while Per-user MFA was enabled. An MFA challenge under Security defaults alone was not independently verified.



!\[MFA configuration](Entra-Configuring-MFA.png)



!\[Security defaults](Entra-Configuring-MFA-Using-Security-Defaults.png)



\## Key Learning Points



\- Managing user accounts and directory attributes.

\- Understanding user principal names (UPNs).

\- Creating security groups and managing membership.

\- Enabling and disabling accounts.

\- Resetting passwords as an administrator.

\- Understanding Temporary Access Passes.

\- Registering Microsoft Authenticator.

\- Understanding the differences between Security defaults, Per-user MFA and Conditional Access.

\- Understanding Microsoft Entra licensing requirements.



\## Final Configuration



The tenant was left with:



\- Security defaults enabled.

\- Per-user MFA disabled.

\- Microsoft Authenticator registered for the test account.

\- Test users organised into the IT-Support security group.





