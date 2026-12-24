# Sharing and hosting

Giving people access, who can load the screens, and hosting errors.

**In this file**

- Sharing the app with people
- Hosting the screens

## Sharing the app with people

From Microsoft's share page (learn.microsoft.com/fabric/apps/share-app), last updated 17 November 2026. Sharing is done in the Fabric portal by a person with permission to share the app. It is not a CLI command, and the owner does it, not the agent.

**Steps**

1. Open the app in Fabric and select **Share**.
2. Name the people.
3. Review the app permission and the related items the screen lists. Baseline permissions are preselected. Add only what the app's work needs.
4. Choose whether to send the email, then finish.

**What sharing does to the data behind the app**

| How the app reaches the data | What recipients need |
|---|---|
| Application authentication (`services.functions.auth.type: application`, the function route in this skill) | Nothing on the data. The app identity holds the permissions. The share screen does not offer those items for per-person grants |
| Delegated authentication (the person's own identity) | Each person needs access to every item, with the permission the operation needs. An item left unshared can break a function even though the app opens |

So with the function route, sharing the app is the only grant a user needs. Do not grant users direct access to the database to "fix" a function that fails. Find the real fault.

**Licence**

A Fabric (Free) licence is enough to share or use the app when its workspace is on a supported Fabric capacity. Power BI Pro is not a baseline need for the app itself. A Power BI item reached with the person's own identity has its own licence rules.

**How people find and open it**

- The **Apps** page in Fabric or Power BI. The Type column shows "App".
- The email from sharing links to the app inside Fabric, not to the separate `fabricapps.net` address.
- An address by itself grants nothing.
- If both ways of opening are supported, test both.
- A person without access sees a request screen. The request goes to the app owner or creator, who approves it through the same share screen.
- The app can be included in an org app. People still need the app's own permission.

**Removing access: take care**

- A direct grant on a related item is not tied to this app. The person may use the same item for a report or another app. Removing it removes all of those uses.
- Removing one grant does not prove all access is gone. Check group membership and workspace roles too.
- With the function route none of this applies to the database, because users never held a grant on it.

**Known limit**

For a lakehouse reached through its SQL endpoint with the person's own identity, sharing the app grants the endpoint but not **Read** on the parent lakehouse. Someone with authority on the lakehouse grants that separately.

**Not on this page:** whether the share box accepts security groups, guests from other tenants, workspace roles, and how to remove a person step by step. Sharing to a security group is the plan to prefer, but treat it as unproven until one share to a group has been done and a member has opened the app.

## Hosting the screens

From Microsoft's hosting page (learn.microsoft.com/fabric/apps/hosting), last updated 29 September 2026, checked against a real project's `rayfin/rayfin.yml` in December 2026.

A push builds the screens, zips the output folder and uploads it. The zip may be at most 100 MB.

**Settings under `services.staticHosting`**

| Setting | Purpose |
|---|---|
| `enabled` | Turns hosting on |
| `folder` | The build output folder, usually `dist` |
| `root` | Where the frontend lives, on the web page. The workspace template made with CLI 2.1.0 writes `path: packages/frontend` instead. Leave whichever the project already has |
| `buildCommand` | Run before packaging. The workspace template uses `npm run build:fabric` |
| `indexDocument` | Usually `index.html` |
| `assetAccess` | `protected` or `public`. See below |

**Who can load the screens: `assetAccess`**

| Value | Meaning |
|---|---|
| `protected` | A person must sign in and have permission on the app before any file is served |
| `public` | Anyone with the address gets the files, with no sign-in |

Rules:

- An internal app is always `protected`. Read the line in `rayfin/rayfin.yml` before the first push and say what it is.
- The first interactive push asks for this if it is not set. Answer `protected`. Never choose `public` for the owner.
- `public` needs the owner's clear decision, and on the Power BI Pro route public sites are not available anyway.
- Changing it needs a full `npx rayfin up`. `npx rayfin up staticapp deploy` updates files only and does not apply a new access value.
- `protected` guards the files, not the data. Functions and data rules must still check who is calling.

**Other facts**

- A full push prints the hosting address and saves it as `VITE_RAYFIN_HOSTING_URL` in the `.env.fabric-*` file.
- The push adds the deployed address to `allowedRedirectUris` by itself. Do not add it by hand.
- `npx rayfin up staticapp deploy` needs one full push to have happened first. Otherwise: "No remote endpoint is configured".
- `--skip-build` pushes the `dist` folder as it is. Use it only straight after a build that was checked.
- To confirm a push really happened, read `deployedAt` in `rayfin/.deployments.json`. An app that looks unchanged is often an app that was never pushed.

**Hosting snags**

| Snag | Fix |
|---|---|
| "Static folder not found" | `folder` is wrong, or the build did not run |
| "Empty static folder" | The build failed. Run `npm run build` and read the error |
| "Deployment exceeds size limit" | Leave source maps out of the production build, shrink or remove large images, move big files to storage |
| "No remote endpoint is configured" | Run a full `npx rayfin up` first |

**Not on this page:** custom addresses, page-refresh behaviour for routes, caching, versions and rollback. Hash routes avoid the refresh question. Rollback, per Microsoft's FAQ: check out the earlier git commit and run `npx rayfin up`. So a push that was never committed cannot be rolled back to. Commit before every push.

A related page exists on the content security policy for hosted apps (learn.microsoft.com/fabric/apps/content-security-policy). Read it before loading fonts, scripts or data from another site.
