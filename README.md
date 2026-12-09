# enterprise-iam-toolkit

Enterprise identity and access management toolkit for automated identity auditing, user provisioning, access reviews, and authentication management using PowerShell, Python, Microsoft Entra ID, and Microsoft Graph API.

## Goals

- Automate common IAM tasks that admins otherwise do by hand in the Entra admin center
- Produce audit-ready reports on accounts, roles, access, and authentication
- Follow least privilege and secure credential handling throughout
- Document each capability with a hands-on lab

## Tech stack

| Area | Tools |
|------|-------|
| Scripting | PowerShell 7, Python 3 |
| Identity platform | Microsoft Entra ID |
| APIs | Microsoft Graph (PowerShell SDK, `msgraph-sdk` for Python) |
| Testing | Pester, pytest, PSScriptAnalyzer |
| CI | GitHub Actions |

## Repository structure

| Folder | Purpose |
|--------|---------|
| `scripts/` | PowerShell and Python automation scripts |
| `labs/` | Step-by-step hands-on labs for each capability |
| `docs/` | Architecture notes, setup guides, and design decisions |
| `notes/` | Study notes on IAM concepts (RBAC, Zero Trust, JML, etc.) |
| `tests/` | Pester and pytest tests for the scripts |
| `sample-data/` | Fake users and groups for testing (no real data) |
| `reports/` | Generated report output (ignored by Git) |

## Roadmap

### Phase 1: Project setup
- [x] Create repository and folder structure
- [x] Add `.gitignore` rules for secrets, certificates, and generated reports
- [x] Write README and roadmap

### Phase 2: Lab environment and authentication
- [x] Set up an Entra ID test tenant
- [x] Create an app registration with least-privilege Graph permissions
- [x] Connect with certificate-based authentication (no secrets in code)
- [x] Document the setup in `docs/` and `labs/`

### Phase 3: Identity auditing
- [ ] Stale account report (no sign-in for 90+ days)
- [ ] MFA / authentication method registration report
- [ ] Privileged role assignment report
- [ ] Guest user inventory and last activity
- [ ] Export all reports to CSV and HTML

### Phase 4: User provisioning (joiner / mover / leaver)
- [ ] Bulk user creation from CSV
- [ ] Group-based access assignment by department and role
- [ ] Mover workflow: update attributes and group membership
- [ ] Offboarding: disable account, revoke sessions, remove access, log actions
- [ ] `-WhatIf` / dry-run support on every change

### Phase 5: Access reviews
- [ ] Group membership and owner report
- [ ] Application and service principal permission audit
- [ ] Flag excessive or orphaned access
- [ ] Review export for manager sign-off

### Phase 6: Authentication management
- [ ] Conditional Access policy inventory and documentation
- [ ] Sign-in log analysis (failed sign-ins, risky locations)
- [ ] Legacy authentication usage report

### Phase 7: Quality and automation
- [ ] Pester and pytest test coverage
- [ ] PSScriptAnalyzer and linting
- [ ] GitHub Actions workflow to run tests on every push
- [ ] Scheduled report runs

## Security

- No credentials, certificates, or tenant data are committed to this repo
- `sample-data/` contains only fictional users and groups
- Scripts request the minimum Graph permissions they need
- All write operations support a dry-run mode

## License

MIT. See [LICENSE](LICENSE).

## Lab Notes
Hands-on labs with full write-ups: **[see all labs →](labs/)**
