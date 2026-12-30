\# Exchange Online Administration



\## Overview



This lab covers some of the day-to-day Exchange Online administration tasks that might be required in an IT support role.



I used the Exchange Admin Centre in my Microsoft 365 test tenant to create and manage mailboxes, configure permissions, set up distribution groups and create mail flow rules.



\## Environment



\- Microsoft 365 Business Basic Trial

\- Exchange Online

\- Exchange Admin Centre

\- Test organisation: Northstar Solutions Ltd.



\## 1. Shared Mailbox



Created a shared mailbox for the Sales department.



\*\*Configuration:\*\*



\- Display name: Sales

\- Email address: sales@paulshillgmail.onmicrosoft.com

\- Mailbox type: Shared mailbox



Configured mailbox delegation for Vin Venture:



\- Full Access

\- Send As



This provides the user with access to the shared mailbox and allows them to send emails using its address.



\## 2. Distribution Group



Created a distribution group for the Sales department.



\*\*Configuration:\*\*



\- Name: Sales Team

\- Description: Sales Team Distribution Group

\- Group type: Distribution

\- Owner: Lift Edgedancer

\- Members: Hoid and Vin Venture



Distribution groups allow an email to be sent to multiple users using a single group email address.



\## 3. Mail Flow Rules



Created and enabled two mail flow rules in Exchange Admin Centre.



\### Flag External Emails



Configured a rule to identify emails originating outside the organisation.



\*\*Condition:\*\*

\- The sender is located outside the organisation.



\*\*Action:\*\*

\- Prepend the following disclaimer to the message:



"Please apply caution, this e-mail originated externally."



Also configured the fallback action to wrap the message if the disclaimer cannot be inserted.



\### Block External Auto-Forwarding



Created and enabled a second rule named `Block External Auto-Forwarding`.



The purpose of this rule is to prevent automatic forwarding of organisational email to external recipients.



\## 4. User Mailbox Administration



Worked with the Vin Venture mailbox and configured a number of mailbox settings.



\### Automatic Replies



Enabled automatic replies.



Internal message:



"I am currently away from the office. I will respond to your email when I return."



External message:



"Thank you for your email. I am currently unavailable and will respond as soon as possible."



\### Mailbox Delegation



Configured mailbox permissions for Hoid:



\- Full Access

\- Send As



Send on behalf permissions were left unchanged.



\### Mail Tip



Configured the following mail tip:



"This mailbox belongs to Vin Venture, Sales Department. For urgent sales enquiries, contact the Sales Team."



\### Email Forwarding



Reviewed the existing forwarding configuration and disabled email forwarding.



\### Message Size Restrictions



Changed the maximum message sizes:



\- Maximum sent message size: 25,600 KB

\- Maximum received message size: 25,600 KB



\### Message Delivery Restrictions



Updated the message delivery restrictions to require authenticated senders.



\## 5. Screenshots and Evidence



Screenshots have been captured throughout the lab to document the configuration.



Evidence includes:



\- Shared mailbox creation

\- Shared mailbox delegation

\- Sales Team distribution group

\- External email disclaimer rule

\- External auto-forwarding rule

\- Automatic replies

\- Mailbox delegation

\- Mail tip configuration

\- Message size restrictions

\- Email forwarding settings

\- Message delivery restrictions



\## 6. Skills Practised



\- Navigating the Exchange Admin Centre

\- Creating and managing shared mailboxes

\- Configuring mailbox permissions

\- Creating and managing distribution groups

\- Creating and enabling mail flow rules

\- Configuring external email disclaimers

\- Managing automatic replies

\- Configuring email forwarding

\- Managing message size restrictions

\- Configuring message delivery restrictions



\## Summary



This lab gives me practical experience with Exchange Online and the types of administration tasks that come up in a Microsoft 365 environment.



I used fictional users and a test tenant to work through the different configurations and document the process.

