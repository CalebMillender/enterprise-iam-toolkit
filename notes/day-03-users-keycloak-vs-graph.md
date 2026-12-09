# Day 3: User Objects in Keycloak vs Microsoft Graph

Today I created test users in my `riverside` realm, pulled them as JSON from the
Keycloak Admin API, and compared them with my own user in Graph Explorer.
Hands-on write-up: [Lab 2](../labs/lab-02-test-users-graph/).

## Two ways to read a user
| | Keycloak | Microsoft Graph |
|---|---|---|
| Endpoint | `GET /admin/realms/riverside/users` | `GET /v1.0/users` or `/v1.0/me` |
| Auth | Admin token from the `master` realm (`admin-cli`) | Delegated or app token with `User.Read` / `User.Read.All` |
| Full object | `?briefRepresentation=false` | `$select=` the properties you want |

## What I noticed about Graph
- `/me` only returns a default set (displayName, givenName, surname, mail,
  userPrincipalName, jobTitle, officeLocation, mobilePhone, businessPhones,
  preferredLanguage, id). Properties like `department` and `employeeId` only come
  back if I ask for them with `$select`.
- To **create** a user, Graph needs `accountEnabled`, `displayName`,
  `mailNickname`, `userPrincipalName` and `passwordProfile`.
- `userType` is `Member` or `Guest`. Guests are B2B users from outside the tenant.
- Synced users (from on-prem AD) show `onPremisesSyncEnabled = true`. Their
  attributes must be fixed in AD, not in Entra (source of authority, Day 2).
- My personal Microsoft account returned `null` for org fields. I need a work or
  developer tenant to practice real user admin.

## What I noticed about Keycloak
- Only a few built-in fields: username, email, firstName, lastName, enabled,
  emailVerified. Everything org-related is a custom **attribute**.
- Attributes are key/value pairs and every value is an array: `"department": ["IT"]`.
- `requiredActions: ["UPDATE_PASSWORD"]` forces a password change at next sign-in,
  similar to "require password change" on a temporary password in Entra.
- `createdTimestamp` is epoch milliseconds; Graph `createdDateTime` is ISO 8601.

## Mistake I made
I put `IT` in the attribute **Key** box and the user's id in **Value**. Key = the
attribute name (`department`), Value = the data (`IT`). The id is already the
user's built-in `id` and never goes in attributes.

## SC-300 tie-in
- User administration: create, update, disable (`accountEnabled = false`) and
  delete users; bulk operations; member vs guest.
- Microsoft Graph is how admins and scripts read and change these objects at scale.
