# Day 1: IAM Fundamentals

## IAM (Identity and Access Management)
Makes sure the right identities reach the right resources under the right conditions.
Lifecycle: identify → authenticate → authorize → provision → deprovision → audit → govern.
Example: a hospital hires a nurse. IAM creates her account, grants approved apps,
and removes access the day she leaves.

## Authentication vs authorization
- **Authentication:** proving who you are (password, MFA, passkey).
- **Authorization:** deciding what you can access once you're proven.

## Single sign-on (SSO)
Sign in once at a trusted identity provider and reach many apps without signing in
again. Protocols: SAML, OpenID Connect (OIDC), Kerberos.

## Microsoft Entra ID (formerly Azure AD)
Microsoft's cloud identity service: users and groups, SSO, MFA, Conditional Access,
app registrations, PIM, identity governance. Some features need P1/P2 licenses.

## Active Directory Domain Services (AD DS)
On-prem directory for domain-joined computers: Kerberos/NTLM, LDAP, Group Policy, OUs.
Entra Connect Sync links AD to Entra ID in a hybrid setup.

## Key terms
| Term | Meaning |
|---|---|
| IdP | Identity provider: where users sign in |
| SP | Service provider: the app that trusts the IdP |
| Tenant | An organization's dedicated identity directory |
| UPN | User Principal Name, e.g. user@company.com |
| RBAC | Role-based access control |
| PIM / PAM | Privileged identity / access management |
| Least privilege | Only the access needed, only for as long as needed |
| Zero Trust | Verify explicitly, use least privilege, assume breach |
