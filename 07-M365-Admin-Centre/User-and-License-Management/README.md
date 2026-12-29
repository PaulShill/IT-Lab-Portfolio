\# Lab 02 – Microsoft 365 User and Licence Management



\## Overview



In this lab I worked through common Microsoft 365 user and licence administration tasks using my Microsoft 365 tenant.



The aim was to get practical experience of the types of user administration and account support tasks I'd expect to encounter in an IT support role.



I used fictional employees and departments from my Northstar Solutions test environment to practise the different scenarios.



\## Environment



\- Microsoft 365 Business Basic

\- Microsoft 365 Admin Centre

\- Microsoft Entra ID

\- Windows 11

\- Test domain: `paulshillgmail.onmicrosoft.com`



\## 1. User Account Management



Created and configured multiple test users through the Microsoft 365 Admin Centre.



Tasks completed:



\- Created new user accounts.

\- Configured usernames and initial passwords.

\- Updated user contact information.

\- Configured job titles and departments.

\- Assigned Microsoft 365 licences.

\- Added users to security groups.

\- Reset user passwords.

\- Blocked and unblocked user sign-in.



I also investigated the relationship between user accounts and Microsoft 365 licences, including what happens when a licence is removed without deleting the account.



\## 2. Licence Management



Practised managing Microsoft 365 Business Basic licences across the test environment.



Tasks completed:



\- Assigned licences to users.

\- Removed licences from existing users.

\- Reassigned licences to other users.

\- Checked individual service plans within a licence.

\- Investigated a user account with no assigned licence.

\- Verified that services were enabled after assigning a licence.



One of the exercises involved removing a licence from Jastes Lekal and reallocating it to another user.



This demonstrated that removing a Microsoft 365 licence does not automatically delete or disable the associated user account.



\## 3. Joiner, Mover and Leaver (JML) Process



One of the main exercises in this lab was implementing a basic employee lifecycle process.



I used Sazed as the test employee and worked through the three stages of the process.



\### Joiner – New Employee



Created a new employee account for Sazed.



Tasks completed:



\- Created the user account.

\- Configured the initial account details.

\- Set the job title and department.

\- Assigned a Microsoft 365 Business Basic licence.

\- Prepared the account for access to company resources.



\### Mover – Department Transfer



Simulated Sazed moving from Customer Support to Sales.



Tasks completed:



\- Changed the job title from Customer Support Representative to Sales Executive.

\- Changed the department from Customer Support to Sales.

\- Added the user to the Sales security group.

\- Removed the user from the Customer Support group.

\- Reviewed whether the existing Microsoft 365 licence was still appropriate.



The existing licence was retained because the employee's Microsoft 365 requirements had not changed.



\### Leaver – Employee Offboarding



Simulated Sazed leaving the company.



Tasks completed:



1\. Blocked the user's sign-in.

2\. Revoked active sessions through Microsoft Entra.

3\. Removed the user from the Sales group.

4\. Removed the Microsoft 365 Business Basic licence.

5\. Deleted the user account.



This exercise provided practical experience of the account administration steps involved in employee offboarding.



In a production environment, additional considerations would include mailbox access and retention, OneDrive data, ownership transfers and the preservation of company information.



\## 4. Bulk User Creation



Practised creating multiple user accounts using a CSV import through Microsoft Entra ID.



Rather than creating each account individually, I used Microsoft's supplied CSV template to prepare multiple user records.



Tasks completed:



\- Downloaded the Microsoft bulk user creation template.

\- Edited the CSV using Excel for the web.

\- Entered multiple user records.

\- Configured usernames and initial passwords.

\- Set account sign-in status.

\- Added job titles and departments.

\- Configured usage location.

\- Exported the completed spreadsheet as CSV UTF-8.

\- Uploaded the CSV through Microsoft Entra bulk creation.

\- Reviewed the bulk operation results.

\- Verified the new accounts in the Entra user list.



The exercise highlighted the importance of using the correct CSV structure and checking the results of bulk operations rather than assuming that a successful upload means every account was created successfully.



\## 5. Group Management



Created and configured different group types to understand how they are used within Microsoft 365.



\### Security Groups



Used the existing Sales security group to practise:



\- Adding users.

\- Removing users.

\- Managing group membership.

\- Using groups to represent departmental access.



\### Microsoft 365 Groups



Created a new Marketing Microsoft 365 group.



Configuration:



\- Group name: Marketing

\- Description: Marketing department collaboration group

\- Group type: Microsoft 365

\- Membership: Assigned

\- Privacy: Private

\- Owner: IT Admin 01

\- Member: Hoid



I also reviewed the difference between Microsoft 365 groups and security groups.



Security groups are primarily used to manage access and permissions, whereas Microsoft 365 groups provide collaboration features such as shared conversations, calendars and connected services.



\## 6. Password and Account Troubleshooting



Worked through several simulated first-line support requests.



\### Scenario 1 – Missing Licence



A user reported that they could not access Microsoft 365 services.



Investigation:



\- Checked the user account.

\- Confirmed the account was enabled.

\- Confirmed sign-in was not blocked.

\- Identified that no Microsoft 365 licence was assigned.



Resolution:



\- Assigned Microsoft 365 Business Basic.

\- Checked the individual service plans.

\- Confirmed the services were enabled.



\### Scenario 2 – Forgotten Password



A user contacted the helpdesk because they could not remember their password.



Resolution:



\- Located the user account.

\- Used the password reset function.

\- Generated a temporary password.

\- Required a password change at the next sign-in.



\### Scenario 3 – Blocked Account



A user reported that they could not sign in.



Investigation:



\- Checked the account status.

\- Identified that Block sign-in was enabled.



Resolution:



\- Disabled the sign-in restriction.

\- Restored the user's ability to sign in.



\## 7. Deleted User Recovery



Practised recovering a user account that had been deleted accidentally.



Tasks completed:



\- Located the account under Deleted users in Microsoft Entra.

\- Restored the deleted account.

\- Verified that the account was enabled.

\- Checked group membership.

\- Checked the licence assignment.

\- Reassigned Microsoft 365 Business Basic.



The exercise demonstrated that restoring a deleted account does not necessarily restore every aspect of its previous Microsoft 365 configuration.



\## Key Learning Points



During this lab I gained practical experience of:



\- Managing Microsoft 365 user accounts.

\- Understanding the relationship between users and licences.

\- Managing licence allocation across a tenant.

\- Creating users individually and through CSV imports.

\- Managing security groups and Microsoft 365 groups.

\- Understanding the Joiner, Mover and Leaver process.

\- Resetting passwords and managing sign-in restrictions.

\- Revoking user sessions.

\- Investigating common account and licensing problems.

\- Recovering deleted user accounts.



\## Lab Status



\*\*Completed\*\*



This lab provided practical experience of everyday Microsoft 365 user administration tasks using the Microsoft 365 Admin Centre and Microsoft Entra ID.



