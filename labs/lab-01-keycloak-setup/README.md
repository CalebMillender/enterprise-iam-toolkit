# Lab 1: Keycloak Setup and the Riverside Realm

**Date:** December 2026
**Roadmap:** IAM Fast Track, Phase 1 (SC-300), Day 2

## What
Keycloak is a free, open-source identity provider (IdP). It handles sign-in, SSO
(SAML and OpenID Connect), users, groups and roles, the same job Microsoft Entra ID
does in the cloud.

I stood up Keycloak and created a realm called **riverside**: the identity directory
for a made-up hospital, "Riverside Health," used in every later lab.

| Keycloak | Microsoft Entra ID |
|---|---|
| Realm | Tenant |
| Users / Groups | Users / Groups |
| Realm roles | Roles |
| Clients | App registrations / Enterprise apps |
| Events | Sign-in and audit logs |

The `master` realm is only for administering Keycloak itself. All lab work happens in `riverside`.

## How I ran it
Keycloak runs in Docker inside a GitHub Codespace, opened in VS Code desktop so the
port forwards to my machine as `localhost:8080`.

```bash
docker run -d --name keycloak -p 8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:latest start-dev
```

- `-d` runs it in the background
- `-p 8080:8080` exposes Keycloak's web port
- `start-dev` is development mode. **Local lab only, never production.**

Then: http://localhost:8080/admin → signed in → **Create realm** → `riverside`.

```bash
docker start keycloak   # start of a session
docker stop keycloak    # end of a session
```

## What broke and how I fixed it

**1. Docker Desktop wouldn't install on Windows 11 Home**
- **Symptom:** the installer required the "Virtual Machine Platform" Windows feature.
- **Tried:** enabled VirtualMachinePlatform and Windows Subsystem for Linux with DISM, set
  `bcdedit /set hypervisorlaunchtype auto`. The hypervisor was then detected, but WSL 2
  still wouldn't start.
- **Decision:** moved the lab to GitHub Codespaces (Docker built in) instead of losing more time.

**2. Admin console broke in the browser Codespace**
- **Symptom:** "Server responded with an invalid status," later HTTP 502.
- **Root cause:** the browser Codespace serves apps through GitHub's HTTPS proxy, so Keycloak
  saw a different hostname and protocol than the browser used.
- **Tried:** `--proxy-headers xforwarded`, `--hostname` set to the Codespace URL, public port.
- **Fix:** opened the Codespace in **VS Code desktop**, which forwards straight to
  `127.0.0.1:8080`, so Keycloak runs with default settings.

**3. Reading a sign-in log**
Keycloak logged a mistyped password:
`type="LOGIN_ERROR" ... error="invalid_user_credentials" ... username="admin"`
It records realm, client, user, IP and reason, the same evidence I'd check in Entra sign-in logs.

## What I learned
When the environment fights you, isolate each layer (Windows features → hypervisor → WSL →
Docker → network proxy → application) and change one thing at a time.

## Screenshots
![Riverside realm](screenshots/riverside-realm.png)

## Next
Lab 2: create test users in `riverside` and compare them with Microsoft Graph's user model.
