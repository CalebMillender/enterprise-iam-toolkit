# Day 2: Active Directory vs Entra ID

## Active Directory Domain Services (AD DS)
On-prem directory on domain controllers, built for Windows networks.
| Term | Meaning |
|---|---|
| Forest | Top-level security boundary; holds one or more domains |
| Domain | Users and computers sharing one directory, e.g. company.org |
| Domain controller | Server that holds the directory and authenticates sign-ins |
| OU | Container for organizing objects and targeting Group Policy |
| Group Policy | Settings pushed to domain-joined users and computers |
| Trust | Lets users in one domain or forest access another (common in mergers) |

## Microsoft Entra ID
Cloud identity run by Microsoft. No domain controllers, OUs or Group Policy.
A tenant with users, groups and administrative units. Apps use SAML, OAuth 2.0
and OIDC; admins and scripts use Microsoft Graph.

## Side by side
| | AD DS | Entra ID |
|---|---|---|
| Runs | Company servers | Microsoft's cloud |
| Structure | Forests, domains, OUs | Tenant, groups, admin units |
| Sign-in | Kerberos, NTLM | SAML, OAuth 2.0, OIDC |
| Querying | LDAP | Microsoft Graph |
| Device settings | Group Policy | Intune |
| Best for | File shares, on-prem apps | SaaS, cloud apps, remote users |

## Hybrid identity
Most large organizations run both. A sync tool copies users and groups from AD into Entra ID:
- **Entra Connect Sync:** older, full-featured, installed on-prem
- **Entra Cloud Sync:** lightweight agent managed from the cloud (Microsoft's direction)

| Sign-in method | How it works |
|---|---|
| Password hash sync | A hash of the password hash syncs; Entra checks passwords itself. Most common. |
| Pass-through auth | Entra asks an on-prem agent to check the password against AD. |
| Federation (AD FS) | Entra redirects sign-in to an on-prem IdP. Most complex. |

## Troubleshooting rules
- **Source of authority:** for synced users, fix attributes in AD; Entra changes get overwritten.
- **UPN suffix must be a verified domain** in the tenant, or users show as
  @tenant.onmicrosoft.com and sign-ins fail. A top migration issue.
