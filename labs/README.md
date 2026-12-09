# Lab Notes

Hands-on identity and access management labs from my IAM Engineer roadmap.
Each lab has its own folder with a write-up (what I did, how to run it, what broke
and how I fixed it) plus screenshots and scripts.

**Lab environment:** Keycloak (open-source identity provider) in Docker, running in
a GitHub Codespace, plus Microsoft Graph Explorer for Entra ID practice.
All data is synthetic; no real users or employer systems.

## Phase 1: Identity fundamentals (SC-300)
| # | Lab | Skills | Status |
|---|---|---|---|
| 01 | [Keycloak setup and riverside realm](lab-01-keycloak-setup/) | Docker, identity provider setup, troubleshooting | ✅ Done |
| 02 | [Test users vs Graph user model](lab-02-test-users-graph/) | User administration, Microsoft Graph | ✅ Done |
| 03 | Build the Riverside directory | Groups, RBAC, admin roles | ⏳ Planned |
| 04 | SSO with SAML and OIDC | SAML, OpenID Connect, OAuth 2.0 | ⏳ Planned |
| 05 | Break and fix sign-ins | Sign-in troubleshooting, event logs | ⏳ Planned |
| 06 | Microsoft Graph queries | Graph API, least-privilege permissions | ⏳ Planned |
| 07 | User inventory automation | PowerShell, REST API, service accounts | ⏳ Planned |
| 08 | Identity audit scripts | Access auditing, Pester tests | ⏳ Planned |

## Phase 2: Identity automation (in `scripts/`)
| # | Lab | Skills | Status |
|---|---|---|---|
| 09 | Audit toolkit module | PowerShell modules, error handling | ⏳ Planned |
| 10 | Onboarding from an HR file | Joiner automation, provisioning | ⏳ Planned |
| 11 | Movers and leavers | Transfers, deprovisioning | ⏳ Planned |
| 12 | Audit log and notifications | Logging, email alerts | ⏳ Planned |
| 13 | Tests on every push | GitHub Actions CI | ⏳ Planned |

## Write-up format
Every lab follows [_TEMPLATE.md](_TEMPLATE.md).
