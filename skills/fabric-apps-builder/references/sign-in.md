# Sign-in and identity

Who the app is, how people sign in, trusted email and roles, and sign-in errors.

**In this file**

- Identity: who the app is
- Sign-in and access
- Dynamic claims

## Identity: who the app is

| What | Identity |
|---|---|
| The page | The signed-in person. It is given their ID and email |
| A function | Told the caller's ID through `ctx.user.id`. Not the email |
| A function reaching outside data (`ctx.Tokens.*`) | The app's identity, which today is the owner of the App item |
| Locally (`npm run dev`) | The developer's own account for everything |

What follows:

- Users do not need access to the database. Only the app's identity does.
- The app depends on one person's account. A service account is listed but not supported yet. Raise this as a go-live risk, not a build blocker.
- Roles must be decided on the server. For a trusted email or role, use the sign-in step called dynamic claims, which is given ID and email and can attach a role. Never take identity or role from what the page sends.
- Passing locally does not prove the deployed path. Re-run the same checks in the deployed app.

## Sign-in and access

From Microsoft's authentication page (learn.microsoft.com/fabric/apps/authentication), copy dated 25 November 2026.

**How people sign in**

| Where | Method |
|---|---|
| Deployed app | Fabric single sign-on through Microsoft Entra. The only option |
| Local development against a local backend | Email and password is allowed. It does not work once deployed |
| An app that already holds a delegated Entra token | Can exchange it for a session with `signInWithEntraToken()`. Needs `fabric.externalEntraExchange: true` |
| App embedded in another portal | The parent page brokers the handoff. The parent's token is not passed to the app |

Service accounts, app-only tokens and other identity providers are not supported.

**Who can open the app**

- A person needs Execute permission on the App item. Grant it by sharing the item, to a security group where possible, so access is managed in one place.
- There is no sign-up step. A person is created in the app the first time they sign in.
- Sharing the app does not share the data it depends on. With the function route, only the app identity needs data access.

**What the app knows about a person**

- The session gives: signed in or not, `id`, `email`, and any custom claims.
- The session is opaque. Never decode or inspect the underlying tokens.
- The client attaches identity to every call. Never pass tokens around by hand.

**Settings in `rayfin/rayfin.yml`, under `services.auth`**

| Setting | Purpose |
|---|---|
| `enabled` | Must be `true` for any Fabric deployment, or the push fails |
| `fabric.enabled` | Turns on Fabric single sign-on. Required when deployed |
| `fabric.externalEntraExchange` | Allows the token exchange and the embedded handoff |
| `password.enabled` | Email and password, local only. Keep it `false` in a real app |
| `allowedRedirectUris` | Addresses allowed to receive the person after sign-in. Add the local address. A push adds the deployed address itself |
| `customClaims` | Fixed labels attached to every session, such as a version or a feature switch. The same for everyone |

After changing any of these, restart the local run or push again.

**Roles are not built in**

The authentication page does not cover roles or Entra group membership. Nothing maps "members of this group are admins" for you.

- Access to the app: a security group with Execute on the App item.
- Roles inside the app: decided on the server. See "Dynamic claims" below for the pattern, and for what the sign-in provider can and cannot reach.
- Reading Entra group membership from a function is not documented on the pages checked so far. Treat it as unproven until tested.
- Custom claims are the same for everyone, so they cannot carry a person's role.

**On a server**

Use a separate client and a memory-only session per user. Never share one signed-in client across users.

### How the Fabric sign-in works

From Microsoft's Fabric authentication page (learn.microsoft.com/fabric/apps/fabric-authentication), last updated 3 November 2026. It is older than the authentication page above, so where the two differ, prefer the newer one and the installed docs.

Projects made with `npm create @microsoft/rayfin@latest` already include the sign-in package and wrapper. Keep the starter's wrapper. Do not write a new one.

**One call does sign-in and first-time set-up:** `ensureSignedInWithFabric(client.auth, options)`. It tries four things in order:

| Step | What it tries | Needs a click? |
|---|---|---|
| 1 | An existing session | No |
| 2 | A silent refresh | No |
| 3 | Embedded mode, when the app is opened inside Fabric | No |
| 4 | A pop-up to the Fabric portal | Yes |

What follows:

- Opened inside Fabric, no pop-up appears. Opened at its own address with no session, a pop-up does.
- The pop-up must be started directly from a click. Started on page load or after a wait, the browser blocks it. Symptom: "nothing happens" on sign-in.
- The sign-in attempt expires after 5 minutes. If it fails after a long pause, close the pop-up and start again.
- `returnOrigin` must be a bare address such as `https://app.example.com` and must be listed in `allowedRedirectUris`.
- `client.auth.signOut()` ends the session. `client.auth.onSessionChange(cb)` reports changes.

**Sign-in snags**

| Snag | Cause and fix |
|---|---|
| Pop-up blocked or nothing happens | Sign-in was not started from a click, or the browser blocks pop-ups for the address. On a work laptop, allowing pop-ups for the app address may need IT |
| Session does not stick | Check the app's `baseUrl` and `publishableKey`. The pop-up and the app must be on the same address |
| Fails after a long delay | The 5-minute limit. Start again |

**Token exchange, `signInWithEntraToken`** (only when another app already holds the person's token)

- Needs `externalEntraExchange: true`, a push, and support in the target environment.
- The token must be a person's delegated token, from the tenant that owns the item, carrying the `Item.Execute.All` scope. An app-only token is refused.
- The person still needs Execute on the App item.
- A failed exchange can leave an older session in memory. Never treat that as the new person being signed in.
- Never send a token through `postMessage`, a file or a chat.

**App embedded in another portal** (`@microsoft/rayfin-embed-host` in the parent)

- The parent passes a one-time code, never its own token.
- Access to the parent page does not give access to the app.
- In the app, wait for `initEmbeddedAuth()` before showing anything signed-in, even when a stored session exists. The stored person may not be the parent's current person.
- List exact addresses in `allowedOrigins`.

**Not on this page:** groups, roles, guests from other tenants, session length, and local development.

## Dynamic claims

From Microsoft's dynamic claims page (learn.microsoft.com/fabric/apps/dynamic-claims). Proven in one real build in December 2026: deployed, in two tenants, a function received the verified email. In one of them the app's saves were confirmed as well. Every other tenant still needs its own test.

**What they are.** Values specific to one person, attached to their token at sign-in or session refresh by one server-side provider. The provider runs before the person gets a token and can refuse sign-in.

**Status: experimental.** The feature needs service support in the Fabric environment. Where it is not enabled, tokens are issued without the provider being called. So:

- Check it actually runs in the target tenant before designing on it.
- Every function and data rule that needs a claim must refuse when the claim is missing. Never fall back to an allowed default.

**Turn it on** in `rayfin/rayfin.yml`, keeping the existing auth and functions settings:

```yaml
services:
  auth:
    dynamicClaims:
      enabled: true
  functions:
    enabled: true
```

**Write the provider.** Exactly one, on the same `UserDataFunctions` instance as the other functions:

```typescript
import { UserDataFunctions, type AuthClaimsContext } from '@microsoft/fabric-user-data-functions';

udf.authClaims(
  async (ctx: AuthClaimsContext): Promise<{ userEmail: string }> => {
    const email = (ctx.auth.email ?? '').trim().toLowerCase();
    if (!email) ctx.denySignIn('You do not have access to this app.');
    return { userEmail: email };
  },
);
```

**What the provider can reach**

| Can | Cannot |
|---|---|
| Read `ctx.auth.userId` and `ctx.auth.email`. This is the one trusted place the email is available | Use connection bindings such as `ctx.Tokens.Sql`. It cannot reach an external database |
| Run read-only SQL against the app's own Rayfin database with `AuthClaimsContext & WithSql` and `ctx.sql`, `mssql` dialect only | Use the caller's data client |
| Refuse sign-in with `ctx.denySignIn(reason)` | Be called by a client directly |

Raw SQL in the provider runs as the app and skips entity rules. Keep it read-only, with parameters, filtered by `ctx.auth.userId`.

**The pattern when roles live in an external database**

The provider cannot look roles up there. So split the work:

1. Provider: attach the trusted email as a claim. No lookup.
2. Function: read it with `ctx.getClaims()` and pass it to the stored procedure.
3. Procedure: decide the role from its own tables and enforce the rule.

Roles then live in one place, and the database stops trusting role flags sent by the app.

**The claims contract**

- At most eight claims. Each is a string, a number or true/false.
- No optional values, no null, no lists, no nested objects.
- Names start with a letter, then letters, digits or underscores, up to 64 bytes.
- Reserved names: `sub`, `email`, `role`, `iss`, `aud`, `exp`. Reserved prefixes: `dc_`, `rfn_`, `xms_`.
- A type like `'basic' | 'premium'` is only a string at run time. Validate allowed values in the provider.

**Reading claims**

| Where | How | Note |
|---|---|---|
| In a function | `ctx.getClaims()` | Throws if a claim is missing or the wrong type. Do not catch that and carry on as allowed |
| In a function, the caller's ID | `ctx.user.id` | `ctx.auth.userId` exists only inside the provider |
| In the browser | `await client.auth.getClaims()` | Every value arrives as a string. Compare with `=== 'true'`. Use it to adapt the screen, never to decide what is allowed |

**After changing the provider**

- Run `npx rayfin dev functions apply`. It generates `claims.generated.d.ts` and `claims.contract.json` in an `auth` folder beside the functions folder.
- First time on: full `npx rayfin up`. Later changes: `npx rayfin up functions deploy`. A screens-only push does not update the contract.
- Call `client.auth.refreshSession()` for sessions that were already open. Build this into the app: on a missing claim, refresh once and retry the call once, then show the error. Without it, a person signed in before the push sees "'userEmail' is missing" even though the setting is on. This was the cause in one real build, after the setting itself had been suspected.

**Failure behaviour**

When enabled, any provider failure stops the token being issued. It does not fall back to a basic token.

| Error code | Meaning | What the app does |
|---|---|---|
| `SIGN_IN_DENIED` | The provider refused. A refused refresh also ends the session | Show an access-denied message |
| `AUTH_CLAIMS_UNAVAILABLE` | The provider timed out or could not be reached | Offer a limited retry. Never grant access |
| `AUTH_CLAIMS_FAILED` | The provider failed, or its function is not deployed | Fix the provider or the deployment |
| `AUTH_CLAIMS_INVALID_OUTPUT` | What it returned does not match the deployed contract | Deploy functions again, then refresh sessions |

- The refusal reason may be shown to the person. No secrets, no detail about entitlements, no one else's data. It is cut to 256 characters.
- A broken provider locks everyone out. The off switch: set `services.auth.dynamicClaims.enabled: false` and run `npx rayfin up`. That stops claims being issued, so anything that needs them must then refuse.
- A role change takes effect at the next token issue, not at once. Signing out does not cancel tokens already issued.

**Local runs.** In the build tested, the provider was loaded by `npm run dev` but never called, before and after the first full push. `ctx.getClaims()` threw "'userEmail' is missing" for every local session, including a fresh private window. So anything that depends on a claim can only be checked in the deployed app. Plan for a push per check, and keep a sample-data mode so screens can still be worked on locally.

**The first enable needs a full push before any test means anything.** Until `npx rayfin up` has sent the setting, Fabric issues tokens without the claim, locally and deployed.

**A data-mode switch must survive sign-in.** A flag in the address, such as `?live`, can be lost when sign-in returns the person to the app. Remember the choice in the browser and offer a visible button and label that say which data is showing.

**Display names.** Fabric gives the app an email, not a name. A name built from the email is a stopgap. Record it as something to revisit.

**Not answered by the page:** Entra group membership, Microsoft's directory, timeout values and how often the provider runs. Treat each as unproven.
