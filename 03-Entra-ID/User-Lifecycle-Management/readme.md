\# User Lifecycle Management – Joiners, Movers and Leavers



\## Overview



This lab covers the manual management of user accounts throughout the employee lifecycle using Microsoft Entra ID Free.



The exercise focused on three common IT administration scenarios: creating a new user, changing an existing user's access when their role changes, and removing access when an employee leaves.



All accounts and scenarios used fictional Cosmere characters in a test tenant.



\## 1. Joiner – New Employee



Created a new user account for \*\*Lift Edgedancer\*\*.



The exercise covered:



\- Creating a cloud-only user account.

\- Setting the user's basic account details.

\- Assigning the appropriate security group.

\- Understanding how group membership can be used to manage access.



\## 2. Mover – Change of Role



Worked through the process of changing an existing user's details and access following a change of role.



This included:



\- Updating the user's department and job information.

\- Reviewing existing group memberships.

\- Removing access that was no longer required.

\- Adding the appropriate group membership for the new role.



The aim was to ensure that a user's access reflects their current responsibilities.



\## 3. Leaver – Employee Departure



Used \*\*Zane Venture\*\* to demonstrate the process of removing access when an employee leaves.



The steps included:



\- Disabling the user's account by changing the Account enabled setting.

\- Revoking sign-in sessions to invalidate existing sessions and refresh tokens.

\- Reviewing the importance of removing group memberships and application access as part of the wider offboarding process.



The account was disabled rather than deleted, preserving the user object in the tenant.



\## Key Learning Points



\- User accounts need to be managed throughout their entire lifecycle, not just when they are first created.

\- Security groups provide a straightforward way to manage access.

\- Changes in job roles should trigger a review of existing permissions.

\- Disabling an account prevents new sign-ins but does not, by itself, invalidate existing sessions.

\- Revoking sessions is an important additional step when an employee leaves.

\- Disabling an account and deleting an account are different actions.



\## Environment



\- Microsoft Entra ID Free

\- Cloud-only test tenant

\- Windows 11

\- Microsoft Entra admin centre



All activities were completed using features available with the free Entra ID licence. No paid Identity Governance or automated lifecycle management features were used.

