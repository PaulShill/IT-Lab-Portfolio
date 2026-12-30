\# SharePoint Online Administration



\## Overview



In this lab I created and configured a SharePoint Online Team Site for the fictional Northstar Solutions Ltd environment.



The aim was to get practical experience with SharePoint site creation, document libraries, lists, permissions, version history, page creation and the SharePoint Admin Centre.



I used the Microsoft 365 Admin Centre and SharePoint Admin Centre to configure the environment.



\## 1. Creating a SharePoint Team Site



I created a new SharePoint Team Site called \*\*Sales Team\*\*.



Configuration:



\- \*\*Site name:\*\* Sales Team

\- \*\*Description:\*\* Team workspace for the Northstar Solutions sales department.

\- \*\*Template:\*\* Standard Team Site

\- \*\*Privacy:\*\* Private

\- \*\*Owner:\*\* Vin Venture

\- \*\*Language:\*\* English

\- \*\*Time zone:\*\* UK



The site was created as a private workspace for the Sales Department.



!\[Creating a SharePoint site](7-sharepoint-admin-creating-a-sharepoint-site.png)



\## 2. Creating the Document Library Structure



I used the default Documents library and created folders to organise sales department documents.



The folder structure included:



```text

Documents/

├── Customer Documents/

├── Sales Proposals/

├── Sales Orders/

├── Sales Templates/

└── Sales Reports/

```



This provides a basic structure for organising departmental documents within SharePoint.



I also created a separate document library called \*\*Sales Contracts\*\* to demonstrate how additional document libraries can be created and managed independently of the default Documents library.



\## 3. Creating a SharePoint List



I created a SharePoint List called \*\*Customer Register\*\* to hold basic customer information.



I configured the following columns:



| Column | Type |

|---|---|

| Customer Name | Single line of text |

| Contact Name | Single line of text |

| Email Address | Single line of text |

| Phone Number | Single line of text |

| Customer Type | Choice |

| Account Manager | Person |

| Last Contacted | Date |



The Customer Type column included the following choices:



\- New Customer

\- Existing Customer

\- Prospect



The Account Manager column uses the Person field type to associate customer records with users in the Microsoft 365 environment.



!\[Creating a SharePoint list](7-sharepoint-admin-creating-a-list.png)



\## 4. Populating the Customer Register



I added two example customer records to the list.



| Customer | Contact | Customer Type | Account Manager |

|---|---|---|---|

| Redcliff Engineering Ltd | Sarah Mitchell | Existing Customer | Vin Venture |

| Northshore Technologies Ltd | James Carter | Prospect | Jastes Lekal |



I used fictional contact details for both records.



!\[Populating the customer list](7-sharepoint-admin-populating-the-list.png)



\## 5. Configuring Columns and Views



I worked with the different SharePoint column types and configured the Customer Register to store the information required by the sales team.



I also created a custom view called \*\*Prospects\*\*.



The view uses a filter:



```text

Customer Type is equal to Prospect

```



This means the view only displays customers currently categorised as prospects, while the original All Items view continues to show all records.



!\[SharePoint column configuration](7-sharepoint-admin-column-options.png)



!\[Custom SharePoint views](7-sharepoint-admin-custom-views.png)



\## 6. Managing Site Permissions



I configured the membership of the Sales Team site to demonstrate the three main SharePoint permission levels.



| Role | User | Purpose |

|---|---|---|

| Owner | Vin Venture | Full control |

| Owner | IT Admin 01 | Full control |

| Member | Hoid | Contribute and edit content |

| Visitor | Elend | Read-only access |



This demonstrated the difference between site owners, members and visitors.



The site was created as a private site, so access is controlled through its membership rather than being available to everyone in the organisation.



\## 7. Sales Contracts Document Library



I created a separate document library called \*\*Sales Contracts\*\*.



This provides a dedicated location for storing sales contracts and agreements rather than mixing them with general departmental documents.



I also reviewed and configured the library's version history settings.



Version history allows users to:



\- View previous versions of documents.

\- See who made changes and when.

\- Open earlier versions.

\- Restore an earlier version when required.



I created a document called `Contract Recovery Test.docx` and located its Version History option to understand how document recovery works.



\## 8. Creating a SharePoint Page



I created a new SharePoint page called \*\*Sales Department Hub\*\*.



The page includes an introduction explaining the purpose of the site and a Quick Links web part.



The Quick Links section provides access to:



\- Customer Register

\- Sales Contracts

\- Documents



This gives the sales team a central landing page for accessing the resources they use regularly.



!\[Creating and configuring SharePoint pages](7-sharepoint-admin-pages.png)



\## 9. Recycle Bin and Document Recovery



I reviewed the SharePoint Recycle Bin and the document recovery options available within the site.



SharePoint provides two stages of recycle bin recovery:



\- First-stage Recycle Bin: deleted content can be restored by users with the appropriate permissions.

\- Second-stage Recycle Bin: provides an additional recovery stage accessible to site collection administrators.



Deleted SharePoint content is generally retained for a combined period of 93 days across both stages.



I also reviewed document Version History as another way of recovering previous document content without restoring an entire deleted file.



\## 10. SharePoint Admin Centre



I accessed the SharePoint Admin Centre through the Microsoft 365 Admin Centre and opened:



```text

Sites > Active sites

```



I located the Sales Team site and reviewed the information displayed in the Active Sites list.



This included:



\- Site name and URL.

\- Storage usage.

\- Primary administrator information.

\- Tenant-wide SharePoint storage usage.



The Active Sites area provides administrators with a central location to manage SharePoint sites across the organisation.



!\[SharePoint site structure](7-sharepoint-admin-creating-a-site-structure.png)



\## Skills Practised



This lab gave me practical experience with:



\- Creating and configuring SharePoint Team Sites.

\- Understanding private site membership.

\- Managing site Owners, Members and Visitors.

\- Creating and organising document libraries.

\- Creating folders and organising departmental documents.

\- Creating SharePoint Lists.

\- Configuring different SharePoint column types.

\- Creating filtered list views.

\- Configuring document version history.

\- Creating and publishing modern SharePoint pages.

\- Using Quick Links web parts.

\- Understanding SharePoint Recycle Bin recovery.

\- Navigating the SharePoint Admin Centre.

\- Reviewing site storage and administration information.



\## Environment



\- Microsoft 365 Business Basic trial environment.

\- Microsoft SharePoint Online.

\- Microsoft 365 Admin Centre.

\- SharePoint Admin Centre.

\- Fictional Northstar Solutions Ltd organisation.

\- Windows 11 Pro administration workstation.

