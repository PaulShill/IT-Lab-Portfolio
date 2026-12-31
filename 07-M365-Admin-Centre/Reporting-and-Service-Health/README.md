\# Lab 08 – Microsoft 365 Reporting and Service Health



\## Overview



In this lab I explored the reporting and service health features available within the Microsoft 365 and Teams admin centres.



The aim was to understand how administrators monitor Microsoft 365 services, review usage across the organisation, investigate service issues and keep up to date with changes to Microsoft 365.



\## 1. Microsoft Teams Usage Reports



I accessed the Microsoft Teams Admin Centre and navigated to:



\*\*Analytics \& reports → Usage reports\*\*



I selected and generated the following reports:



\- Device usage report

\- Teams user activity report



These reports help administrators understand how users access and interact with Microsoft Teams.



The device usage report provides information about the devices being used to access Teams, while the user activity report helps monitor meetings, calls, messaging and collaboration activity.



\## 2. Microsoft 365 Service Health



I accessed the Microsoft 365 Admin Centre and navigated to:



\*\*Health → Service health\*\*



The Service Health dashboard provides an overview of the operational status of Microsoft 365 services, including:



\- Exchange Online

\- Microsoft Teams

\- SharePoint Online

\- OneDrive for Business

\- Microsoft 365 Apps



Administrators can use this dashboard to identify service incidents, advisories and service degradations that could affect users.



\## 3. Investigating a Service Health Advisory



I investigated Microsoft advisory \*\*MO1594722\*\*:



\*\*Some admins may be unable to change devices from one update channel to another for Microsoft 365 Apps.\*\*



The advisory concerned Windows devices using Click-to-Run installations of Microsoft 365 Apps.



\### Root cause



Microsoft explained that a recent fix for an unrelated sign-in issue resulted in the same build number being used across multiple Office update channels.



This prevented Click-to-Run from completing certain update channel changes because a newer build was required.



\### Investigation and outcome



I reviewed the advisory details, including the reported user impact, root cause and Microsoft's planned resolution.



Microsoft expected a new Current Channel build during the week of 21 December 2026, with new builds for Monthly Enterprise Channel and Semi-Annual Enterprise Channel expected on 12 January 2027.



This was a Microsoft-side issue rather than a configuration problem within my test tenant.



There was no suitable administrative change I could make to resolve the underlying issue, so I left the tenant configuration unchanged.



This exercise demonstrated how to investigate a service health advisory, understand its impact and distinguish between Microsoft service-side problems and issues that can be resolved through tenant administration.



\## 4. Microsoft 365 Usage Reports



I accessed the Microsoft 365 Admin Centre and navigated to:



\*\*Reports → Usage\*\*



I explored and generated the available usage reports to understand how administrators can monitor Microsoft 365 adoption and activity across an organisation.



The reports covered:



\- \*\*Active Users:\*\* Monitor user activity across Microsoft 365 services and identify inactive accounts.

\- \*\*Microsoft 365 Apps:\*\* Review usage of applications such as Word, Excel, PowerPoint and Outlook.

\- \*\*Exchange:\*\* Monitor mailbox activity, storage consumption and email usage.

\- \*\*OneDrive:\*\* Review storage usage, file activity and sharing.

\- \*\*SharePoint:\*\* Monitor site activity, file usage and storage consumption.

\- \*\*Microsoft Teams:\*\* Review user activity, meetings, messaging and calling.

\- \*\*Teams Apps:\*\* Understand which applications and integrations are being used within Teams.

\- \*\*Microsoft Forms:\*\* Review form usage and response activity.

\- \*\*Planner:\*\* Monitor task activity and adoption.



These reports can help administrators understand how Microsoft 365 services are being used, identify inactive accounts, monitor storage and make informed decisions about licensing and service adoption.



\## 5. Microsoft 365 Message Centre



I accessed the Message Centre through:



\*\*Health → Message Centre\*\*



The Message Centre is where Microsoft publishes announcements about changes to Microsoft 365 services.



I reviewed how administrators can use the Message Centre to keep track of:



\- Upcoming Microsoft 365 changes.

\- New features and functionality.

\- Product retirements and end-of-support announcements.

\- Changes requiring administrator action.

\- Service updates that could affect users.



The Message Centre is useful for planning ahead, preparing users for changes and making sure important administrative actions are not missed.



\## Skills Covered



This lab gave me practical experience with Microsoft 365 reporting and service monitoring.



The main areas covered were:



\- Accessing Microsoft Teams usage reports.

\- Generating device usage and user activity reports.

\- Navigating Microsoft 365 Service Health.

\- Investigating service advisories.

\- Understanding service incidents and degradations.

\- Identifying Microsoft-side issues versus tenant configuration problems.

\- Generating Microsoft 365 usage reports.

\- Understanding service adoption and user activity reporting.

\- Using the Microsoft 365 Message Centre.

\- Monitoring upcoming changes and administrator announcements.

