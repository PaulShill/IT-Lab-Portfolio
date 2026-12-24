\# App Registrations and Permissions



\## Overview



This lab covers application registrations in Microsoft Entra ID, API permissions, application roles, credentials and enterprise applications.



The aim was to understand how applications are registered in Entra, how permissions are exposed and granted, and how the application registration relates to its service principal within a tenant.



All work was carried out in a Microsoft Entra ID Free test tenant.



\## 1. App Registrations



Created two application registrations:



\- \*\*Cosmere API Lab\*\* – represents an API that exposes permissions to other applications.

\- \*\*Cosmere Client App\*\* – represents a client application that requests access to an API.



Both registrations were configured as single-tenant applications.



\## 2. Exposing an API



Configured the Cosmere API Lab application to expose an API.



\- Set the Application ID URI using the suggested `api://` identifier.

\- Created a delegated permission scope called `Cosmere.Read`.

\- Set the administrator consent display name to `Read Cosmere Data`.

\- Configured the scope to require administrator consent.

\- Enabled the permission.



The `Cosmere.Read` scope allows a client application to request access to the API on behalf of a signed-in user.



\## 3. Application Roles



Created an application role called `Cosmere Data Reader`.



| Setting | Value |

|---|---|

| Display name | Cosmere Data Reader |

| Allowed member types | Applications |

| Value | Cosmere.Data.Read |

| Enabled | Yes |



This role is intended for application-to-application access, where an application accesses an API without a signed-in user.



The role was confirmed in the Microsoft Graph application manifest.



\## 4. Client Application Configuration



Configured the Cosmere Client App to request API permissions.



Added the following delegated permissions:



\- `Cosmere.Read` from Cosmere API Lab.

\- `User.Read` from Microsoft Graph.



Administrator consent was granted for both permissions.



Also configured:



\- Mobile and desktop application redirect URI: `https://login.microsoftonline.com/common/oauth2/nativeclient`

\- Allow public client flows: Enabled.



A client secret was created with a 180-day expiry. The secret value was not included in the repository.



The Certificates section was reviewed, but no certificate was uploaded.



Federated credentials were also explored, including the GitHub Actions option. This was not completed.



\## 5. Enterprise Applications and Service Principals



Located Cosmere API Lab under:



\*\*Enterprise applications → All applications\*\*



This provided an opportunity to examine the service principal created for the application registration.



Reviewed the following areas:



\- \*\*Properties:\*\* Confirmed the application was activated and enabled for user sign-in.

\- \*\*Owners:\*\* Added Paul Shill as an enterprise application owner, with the Configuration Owner role.

\- \*\*Users and groups:\*\* Reviewed application assignments. No users or groups were assigned.

\- \*\*Roles and administrators:\*\* Reviewed the available administrative roles, including Cloud Application Administrator and Reports Reader.



The application registration and enterprise application have separate object IDs and separate ownership settings.



\## 6. Application Manifest



Reviewed the Microsoft Graph App Manifest for Cosmere API Lab.



The manifest is the JSON representation of the application registration and contains configuration that can also be managed through the Entra interface.



Confirmed the following configuration:



\### Delegated permission



`Cosmere.Read`



\- Defined under `oauth2PermissionScopes`.

\- Enabled.

\- Configured for administrator consent.



\### Application role



`Cosmere.Data.Read`



\- Defined under `appRoles`.

\- Allowed member type: `Application`.

\- Enabled.



The manifest was inspected but not manually edited.



\## 7. Key Concepts Covered



This lab helped reinforce the differences between several important Entra concepts.



| Concept | Purpose |

|---|---|

| App registration | Defines an application's identity and configuration. |

| Service principal | Represents the application within a particular tenant. |

| Delegated permission | Allows an application to access resources on behalf of a signed-in user. |

| Application permission | Allows an application to access resources independently of a signed-in user. |

| App role | Defines a role that can be assigned to users, groups or applications, depending on its allowed member types. |

| Client secret | A credential an application can use to authenticate itself. |

| Redirect URI | Specifies where an identity provider sends an authentication response. |

| Manifest | JSON representation of an application's configuration. |



\## 8. Limitations and Outstanding Work



The lab was completed using Microsoft Entra ID Free.



Some features require additional licensing, including custom administrative roles and Conditional Access policies.



The following were not completed:



\- Uploading a certificate.

\- Configuring federated credentials.

\- Building a live application that consumes the API.

\- Assigning the `Cosmere.Data.Read` application role to the client application.

\- Testing OAuth token flows.



The purpose of this exercise was to learn how to configure and manage application registrations and permissions, rather than build a fully functioning application integration.

