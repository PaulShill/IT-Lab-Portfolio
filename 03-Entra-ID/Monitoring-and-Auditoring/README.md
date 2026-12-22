\# Monitoring and Auditing



\## Overview



This section documents the monitoring, auditing and enterprise application work completed in my Microsoft Entra ID test tenant.



The exercises covered enterprise application configuration, SAML single sign-on, application access assignments, audit logs and sign-in investigations.



The environment uses Microsoft Entra ID Free, so some features requiring premium licensing were unavailable.



\## 1. Enterprise Applications



\### Creating the Cosmere Resource Portal



Created an enterprise application named \*\*Cosmere Resource Portal\*\* using the Microsoft Entra application gallery.



Reviewed the application properties:



\- Enabled for users to sign in: Yes

\- Assignment required: Yes

\- Visible to users: Yes



Requiring assignment means users must be explicitly assigned to the application before they can access it.



This is useful when managing access to third-party applications such as Salesforce or Sage, provided those applications are integrated with Microsoft Entra ID.



\### User Assignments



Assigned the following test users to the application:



\- Kaladin Stormblessed

\- Shallan Davar

\- Vin Venture

\- Jastes Lekal



The tenant's licensing level did not support group assignment to the enterprise application. Entra displayed a warning explaining that groups were unavailable under the current plan.



Individual user assignments were therefore used instead.



\## 2. SAML Single Sign-On



Configured SAML-based single sign-on between Microsoft Entra ID and the SAML test service provider.



The configuration involved reviewing the service provider's metadata and entering its Entity ID and Assertion Consumer Service (ACS) URL into the Basic SAML Configuration in Entra.



The SAML signing certificate was also reviewed, including:



\- Certificate status

\- Expiration date

\- Signing option

\- SHA-256 signing algorithm

\- Certificate and federation metadata options



The SAML test initially displayed an error in Entra. After reviewing the configuration, the subsequent sign-in test completed successfully.



The service provider displayed:



\*\*SAML Login Success\*\*



This confirmed that the service provider had accepted the SAML response issued by Microsoft Entra ID.



\### SAML Claims



Reviewed the claims returned in the SAML response.



These included:



\- Tenant ID

\- Object identifier

\- Display name

\- Identity provider

\- Authentication method references

\- Given name

\- Surname

\- Email address

\- Name / user principal name



This demonstrated how user identity information is passed from the identity provider to the service provider during SAML authentication.



The test demonstrated a working SAML authentication flow with the test service provider. The Cosmere Resource Portal itself was not connected to a live application.



\## 3. Application Provisioning



Reviewed the Provisioning section of the Cosmere Resource Portal enterprise application.



The provisioning interface provided options to configure a connection to the target application, supply credentials and configure attribute mappings.



We also reviewed the purpose of:



\- Attribute mapping

\- Scoping filters

\- Provisioning configuration



Automated provisioning was not configured because the test application did not provide the required connection details and credentials.



\## 4. Conditional Access and Licensing



Reviewed the Conditional Access section within the enterprise application.



Microsoft Entra displayed a warning that the organisation did not have sufficient licensing to access Conditional Access.



Conditional Access policies were therefore not created.



Core Conditional Access functionality requires an eligible Microsoft Entra ID Premium licence, commonly P1.



The tenant continues to use Security Defaults as its baseline identity protection.



\## 5. Audit Logs



Reviewed the Microsoft Entra Audit Logs interface.



The audit log records administrative and application-related changes within the directory.



Examined the available event information across three sections:



\### Activity



Provides information about the operation, including:



\- Date and time

\- Activity type

\- Category

\- Status

\- Initiating user or application



\### Target(s)



Identifies the objects affected by an event, such as:



\- Users

\- Enterprise applications

\- Service principals

\- Directory objects



\### Modified Properties



Shows the properties changed during an operation, including old and new values where available.



\### Events Investigated



Reviewed several events generated during the enterprise application exercises.



These included:



\- Successful app role assignment grants.

\- Successful application updates.

\- Successful service principal updates.

\- Failed attempts to add service principals.



One successful event recorded an app role assignment for Jastes Lekal to the Cosmere Resource Portal. The assigned application role was displayed as \*\*User\*\*.



Some failed service principal operations displayed the status reason:



`Microsoft.Online.Workflows.SpnValidationException`



These were failed background application-management operations and were separate from the successful SAML sign-in.



\## 6. Sign-in Logs



Reviewed the Sign-in Events interface and its four categories.



| Category | Purpose |

|---|---|

| User sign-ins (interactive) | Records users actively signing in to applications. |

| User sign-ins (non-interactive) | Records background authentication activity performed on behalf of users. |

| Service principal sign-ins | Records applications authenticating using their own identities. |

| Managed identity sign-ins | Records Azure resources authenticating using managed identities. |



\### Interactive User Sign-ins



Reviewed successful sign-ins to:



\- Cosmere Resource Portal

\- My Apps

\- Azure Portal

\- My Profile

\- My Sign-ins



The successful Cosmere Resource Portal sign-in corresponded with the SAML SSO exercise.



\### Investigating Failed Sign-ins



Reviewed a failed sign-in involving the test account Vin Venture.



The event showed:



\- Error code: \*\*50126\*\*

\- Authentication method: Password

\- Result: Failure

\- Failure reason: Invalid username or password



Error 50126 indicates that Entra could not validate the supplied credentials.



In a real support scenario, the next steps would include checking the username, password, account status and tenant being accessed.



\### Device Information



Reviewed the device information associated with the failed sign-in.



The log reported:



\- Browser: Microsoft Edge

\- Operating system: Windows 10

\- Compliant: No

\- Managed: No



The device used for the exercise was running Windows 11.



The discrepancy was noted rather than treated as proof that the device was running Windows 10. Device information in sign-in logs can depend on the client information supplied during authentication.



\### Non-Interactive Sign-ins



Reviewed the non-interactive sign-in category to understand how background authentication activity is recorded separately from normal interactive sign-ins.



\### Service Principal Sign-ins



No results were returned for the selected last-24-hours period.



Service principal sign-ins relate to applications authenticating using their own identity rather than acting on behalf of a signed-in user.



\### Managed Identity Sign-ins



No results were returned for the selected last-24-hours period.



Managed identities are typically used by Azure resources to authenticate to other services without requiring credentials to be stored in application code.



No managed identity activity was expected in this test environment.



\## 7. Key Learning Outcomes



Through these exercises, I gained practical experience of:



\- Creating and configuring enterprise applications.

\- Controlling application access through user assignments.

\- Understanding the difference between application enablement and assignment requirements.

\- Configuring SAML single sign-on.

\- Understanding the relationship between an identity provider and a service provider.

\- Reviewing SAML assertions and identity claims.

\- Understanding application provisioning and its configuration requirements.

\- Recognising Microsoft Entra licensing limitations.

\- Investigating administrative changes through audit logs.

\- Identifying the target and modified properties of directory events.

\- Reviewing successful and failed user sign-ins.

\- Understanding the differences between interactive, non-interactive, service principal and managed identity sign-ins.

\- Investigating authentication failures using error codes and event details.



\## 8. Environment and Limitations



All exercises were completed in a Microsoft Entra ID test tenant.



The following limitations applied:



\- Group assignment to the enterprise application was unavailable under the current licence.

\- Conditional Access was unavailable under the current licence.

\- Automated application provisioning was not configured.

\- No managed identity or service principal sign-in activity was present during the selected monitoring period.



No production applications or user accounts were involved.



Sensitive credentials, tenant identifiers, object identifiers, correlation identifiers and IP addresses have been excluded from this documentation.

