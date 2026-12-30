\# OneDrive for Business Administration



\## Overview



In this lab I worked with OneDrive for Business using my Microsoft 365 Business Basic trial tenant.



The aim was to get some practical experience of administering OneDrive accounts, managing storage, configuring external sharing and controlling file version history.



I used Vin Venture as my test user and made changes through the Microsoft 365 and SharePoint admin centres.



\## 1. OneDrive user administration



I opened Vin Venture's user account in the Microsoft 365 admin centre and accessed the OneDrive settings.



\### Storage limit



The default storage allocation was 1,024 GB per user.



I changed Vin Venture's individual storage limit to 512 GB. This demonstrated how an administrator can override the organisation's default storage allocation for an individual user.



\### Deleted user retention



I also reviewed the organisation's OneDrive retention settings.



The current retention period was 30 days. This determines how long a user's OneDrive data is retained after their account is deleted.



I left this setting unchanged.



\## 2. External sharing configuration



I accessed Vin Venture's OneDrive external-sharing settings.



The original configuration allowed sharing through anonymous guest links as well as authenticated users.



I changed this to:



\- External sharing remains enabled.

\- Only existing guest users in the organisation's directory can access shared content.

\- Anonymous guest links are no longer permitted through this setting.



This provides more control over who can access files shared from the user's OneDrive.



\## 3. Default sharing-link settings



I opened the organisation-level sharing settings in the SharePoint admin centre.



Navigation:



`SharePoint admin centre → Policies → Sharing → File and folder links`



I changed the default sharing options.



| Setting | Original configuration | New configuration |

|---|---|---|

| Default link type | Anyone with the link | Specific people |

| Default permission | Edit | View |



This means that when users create a sharing link, the default is now to specify the people who should receive access, with view-only permissions.



\## 4. Version history



I accessed the version history settings in the SharePoint admin centre.



Navigation:



`SharePoint admin centre → Settings → Version history limits`



The original configuration was set to manual management:



\- Maximum of 500 major versions.

\- No time-based expiry.



I changed the configuration to \*\*Automatically\*\*, using Microsoft's recommended automatic version-history management.



This allows Microsoft 365 to manage version retention based on factors such as file age and storage usage.



\*\*Important:\*\* This setting applies to new OneDrive accounts and new SharePoint document libraries. It does not automatically change the settings of existing accounts or libraries.



\## 5. Practical file management



I also created a basic Sales folder structure in Vin Venture's OneDrive.



```text

Sales/

├── Customer Documents/

│ └── Sales Template.docx

├── Quotes/

└── Reports/

```



I created a Word document called `Sales Template.docx` in the Customer Documents folder.



The document contained a simple instruction for the Sales team to use the template when creating new sales orders.



I shared the document with Vin Venture to demonstrate file sharing and collaboration.



\## 6. What I covered



Through this exercise I gained practical experience of:



\- Accessing individual OneDrive settings from the Microsoft 365 admin centre.

\- Changing an individual user's storage allocation.

\- Understanding OneDrive retention following user deletion.

\- Restricting external sharing.

\- Preventing anonymous sharing links.

\- Configuring organisation-wide default sharing-link permissions.

\- Managing version history settings.

\- Creating folders and documents in OneDrive.

\- Sharing documents with another user.



