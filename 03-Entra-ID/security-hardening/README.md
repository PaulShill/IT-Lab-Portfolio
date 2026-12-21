\# Entra ID – Security Hardening



\## Overview



In this lab I focused on improving the security of my Microsoft Entra ID test tenant. The main areas I worked on were MFA, passkeys, administrator roles, user consent and the recommendations shown in Identity Secure Score.



The aim was to apply some practical identity security measures using the free Entra ID licence, without introducing paid features that aren't available in the environment.



\## Environment



\- Microsoft Entra ID Free

\- Cloud-only test tenant

\- No on-premises Active Directory or Entra Connect

\- Security Defaults enabled



\## 1. Multi-Factor Authentication



I enabled Security Defaults in the tenant to provide a baseline level of protection.



I registered Microsoft Authenticator on my primary Global Administrator account. I also signed in as the test user Kaladin Stormblessed and completed the MFA registration process when prompted.



I had previously experimented with per-user MFA, but this was disabled afterwards. Security Defaults is now being used to manage the baseline MFA requirements.



This provides an additional layer of security beyond passwords alone.



\## 2. Passkeys and Authentication Methods



I reviewed the authentication methods available in the tenant and enabled the following methods for all users:



\- Microsoft Authenticator

\- Passkey (FIDO2)



I also reviewed the default passkey profile and changed the permitted passkey types to device-bound only.



To test this, I signed in as Emergency Admin 01 and registered a Windows Hello passkey. I checked the account's Security Info page to confirm that the passkey was registered as a device-bound Windows Hello passkey.



The account still has its password and Authenticator method available. The passkey is an additional authentication method rather than the only way to sign in.



\## 3. Administrator Accounts and Roles



I reviewed the administrator accounts and separated routine administration from the main Global Administrator accounts.



The current role assignments are:



| Account | Assigned role |

|---|---|

| Paul Shill | Global Administrator |

| Emergency Admin 01 | Global Administrator |

| Vin Venture | User Administrator |

| IT Admin 01 | User Administrator |



I created Emergency Admin 01 as a separate cloud-only account. Before assigning the Global Administrator role, I signed in and configured Microsoft Authenticator and a Windows Hello passkey.



I also created IT Admin 01 and assigned the User Administrator role. This provides a separate account for routine user administration rather than relying on Global Administrator permissions for everything.



Vin Venture already had the User Administrator role from the earlier user management exercises.



\## 4. User Consent Settings



I reviewed the user consent settings under:



\*\*Enterprise apps → Consent and permissions → User consent settings\*\*



I changed the setting to:



\*\*Do not allow user consent\*\*



This prevents users from independently granting applications access to organisational data. App permissions now need to be reviewed and approved by an administrator.



There is a trade-off here, as users may need administrator assistance when they want to use new applications, but it provides better control over application access.



\## 5. Password Expiry



I reviewed the Identity Secure Score recommendation relating to password expiry.



The recommendation to avoid forcing regular password changes was already marked as completed, so I didn't need to make any changes.



\## 6. Identity Secure Score



At the start of this work, the tenant had an Identity Secure Score of \*\*68.42%\*\*, with five recommendations showing.



I reviewed each recommendation and worked through the ones that were relevant to the current environment.



| Recommendation | Action taken |

|---|---|

| Use least privileged administrative roles | Created separate User Administrator accounts for routine administration. |

| Designate more than one Global Administrator | Created Emergency Admin 01 and assigned the Global Administrator role. |

| Enable password hash synchronisation if using a hybrid environment | Not applicable. This is a cloud-only tenant and Entra Connect is not configured. |

| Do not expire passwords | Already completed in the tenant. |

| Prevent users granting consent to unreliable applications | Changed user consent settings to Do not allow user consent. |



One thing I noticed was that the least-privilege recommendation showed zero privileged users, despite the Global Administrator accounts being visible in the role assignments. I'll need to check whether this is a reporting issue or whether the recommendation needs further attention.



The Secure Score may also take some time to reflect configuration changes. I haven't recorded a new score yet, so I won't assume that the changes have increased it until the updated score is available.



\## 7. Licensing and Limitations



This lab uses Microsoft Entra ID Free.



Some of the more advanced identity security features require additional licensing, including:



\- Conditional Access (Entra ID P1)

\- Privileged Identity Management

\- Some Identity Protection capabilities



For example, I couldn't use Conditional Access authentication strengths to enforce a phishing-resistant sign-in requirement. This is a limitation of the licence rather than a configuration issue.



\## What I Learned



This exercise gave me more experience with the security side of Microsoft Entra ID, particularly how authentication methods, administrator roles and application permissions fit together.



The main things I configured were:



\- Security Defaults and MFA registration.

\- Microsoft Authenticator and device-bound passkeys.

\- Separate administrator accounts with different roles.

\- Restrictions on user application consent.

\- Reviewing and working through Identity Secure Score recommendations.

