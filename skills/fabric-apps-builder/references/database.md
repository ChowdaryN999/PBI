# Database and functions

Connecting to an existing SQL database, function limits, the proof tests, going live, and running SQL.

**In this file**

- Connecting to an existing SQL database in Fabric
- Function limits
- The proof tests
- Connecting screens to the database: the order that worked twice
- Running SQL scripts

## Connecting to an existing SQL database in Fabric

Three routes exist. Recommend by fit, not by habit.

| Route | How it works | Fits when |
|---|---|---|
| Rayfin-owned database | Tables are generated from TypeScript models | A new app with simple records and no database design yet. It cannot be pointed at an existing schema |
| Connector | Chosen tables are exposed for read, create, update, delete | The app may touch the tables directly. Docs describe tables only, not views or procedures |
| Function that runs SQL | Server-side code connects with a platform token and runs fixed queries or stored procedures | The database protects its tables and all writes go through procedures. This is the route that was proven |

### The function route

- Declare the SQL audience in the context type: `RayfinContext<Schema, AudienceType.Sql>`, and read `ctx.Tokens.Sql`.
- Use the `mssql` driver, version 12.6 or later, with `encrypt: true` and authentication type `azure-active-directory-access-token`.
- Install the driver into the functions workspace from the project root: `npm install mssql@12 -w "@rayfin-app/functions"`. PowerShell gives an error without the quotes.
- Keep one small helper that opens the connection, runs the work and always closes it.
- Call from the page with `client.functions.<name>.invoke()`.

**Safety rules for functions**

- The browser never sends SQL. Queries are fixed in the function. Do not copy samples that accept a query string from the page.
- Never return a token from a function.
- No password, key or secret in the project. The platform supplies the token.
- Server and database names are internal. The project stays private.
- A function that deletes rows is test-only, works on obviously fake data such as `@example.com`, cleans up even when a step fails, and is removed before real use.

## Function limits

From Microsoft's functions page (learn.microsoft.com/fabric/apps/functions), copy dated 30 November 2026. Check the page again before designing anything close to a limit.

| Limit | Value | What it means |
|---|---|---|
| Run time of one call | Up to 240 seconds | Fine for a save or a lookup. Not for a long batch job |
| Size of what the page sends | 4 MB for all parameters together. Microsoft says this is expected but not verified for Rayfin functions | Do not send files through a function. Use storage for those |
| Size of the functions package | 30 MB as a ZIP | Keep dependencies few. Each added library counts |
| Time between publishes | At least two minutes | If a push of functions fails straight after another, wait and retry before looking for another cause |
| Who can change and publish | Only the owner of the functions item | With the app identity also being the owner, two things depend on one account |
| Call log retention | 30 days by default | Not an audit trail. Keep history in the database |

Requirements to run functions locally: Node.js 20 or later, and Azure Functions Core Tools version 4.

Where function code lives: `packages/functions/src/function_app.ts` in the workspace template, or `rayfin/functions` in a flat one. `types.ts` beside it is generated. Never edit it by hand.

Required setting in `rayfin/rayfin.yml` when functions are on: `services.functions.auth.type: application`. Run a full `npx rayfin up` to apply it to an app that is already deployed.

## The proof tests

These prove the parts one by one. The stage table in SKILL.md sets the order: on a work tenant, the email half of test 6 comes first, as stage 7, and tests 3 to 5 follow in stage 8. Each has a pass or fail a person can see on a plain test page.

| # | Test | Proves |
|---|---|---|
| 1 | App item is offered in the workspace | The tenant allows it |
| 2 | Create, run and deploy an empty app | Tools, sign-in and workspace work |
| 3 | A function reads a view | The app reaches the database without touching tables |
| 4 | A function calls a procedure, once allowed and once blocked | Rules and their exact wording survive |
| 5 | The function and the page agree on who is signed in | Identity comes from the platform |
| 6 | Trusted email and role at sign-in | Roles cannot be faked from the browser |
| 7 | A second person uses the deployed app | Whose identity reaches the database |

Run 3 to 5 locally and again deployed. Test 6 can only be run deployed, after a full push. Record results in the project's test plan.

Once Test 6 passes, connect one read on one screen and check it against the database before connecting anything else. Then one save. Then the rest. Return a rule refusal from a save as data (`ok: false` with the rule's own wording), and let every other error fail loudly.

## Connecting screens to the database: the order that worked twice

Run on two apps in December 2026. The second went from finished screens to live data in under an hour with no failed step.

1. Commit the project first, so the connection work can be undone.
2. `npm run pack:add -- functions`.
3. `npm install mssql@12 -w "@rayfin-app/functions"`, then `npm install -D "@types/mssql" -w "@rayfin-app/functions"`.
4. Write the database helper, the sign-in provider, one function per read and one per save. Type-check the functions package.
5. Write the live data source behind the same interface the sample data uses. Add a switch between the two only if the owner wants to keep sample data.
6. Turn on `services.auth.dynamicClaims.enabled`.
7. `npm run check`. The dry run in it validates inputs only. It does not prove the database connection.
8. `npm run ship`.
9. Wait one minute. Open the deployed address in a private window and sign in. If there is a switch, choose live data.

### On a work tenant, push the sign-in step first, alone

Run in December 2026 on a work laptop, with no failed step. Do this before writing any database code:

1. Add the functions pack, `mssql` and `@types/mssql`. In PowerShell the workspace name needs quotes: `-w "@rayfin-app/functions"`.
2. Change only four things: the `dynamicClaims` lines in `rayfin.yml`, the claims provider plus one `whoAmI` function, `types.ts`, and a small temporary box in `App.tsx` that shows the result.
3. `npm run typecheck`, then the dry run, then the full push with `--workspace` and `--item-name`.
4. Wait one minute, open the app in a private window and read the box.

A pass proves functions and dynamic claims both work in that tenant. Only then write the live data code, and remove the box with it.

### When another chat writes the code and the owner carries the files

- Zip only what is needed, from the project folder: `tar -a -cf ..\files.zip package.json rayfin/rayfin.yml packages/functions/package.json packages/functions/tsconfig.json packages/functions/src packages/shared packages/frontend/package.json packages/frontend/src`. This zip is also the way back if the new files are wrong.
- Before uploading, run `tar -tf ..\files.zip | findstr env`. Only `vite-env.d.ts` should appear. Search one word at a time: a mistyped two-word search returns nothing and looks like a pass. Read `rayfin.yml` for real passwords or keys.
- Tell the other chat to use these files and not its older copy, and ask which earlier changes are missing. One earlier zip had been written but never copied in, and nobody knew until the file list was read.
- List the returned zip with `tar -tf`, then copy it in with `tar -xmf`, both from the project folder. The `m` gives the files the current time. With plain `-xf` they keep the older time from the zip, and the build can skip them. Seen once: "Property 'saveSettings' does not exist" on every new function although the new files were in place. Copying in again with `-xmf` fixed it.
- A zip cannot delete files. When a change removes files, give the owner one short `Remove-Item` line per file or folder, and run it before `npm run check`. Leftover files that call a removed function show up as errors.
- The other chat may say to run `npx rayfin up` alone. Always add the workspace.
- Say which window each line belongs in: PowerShell or the chat. Keep anything the owner must retype to a few lines.
- `tar`, `npm run typecheck` and similar commands print little or nothing when they pass. Say so beforehand.

### Check the database against the app before connecting

- Compare names and types with what the app expects: allowed empty values, wording such as badge names, and constraint names used by tests.
- Test every procedure with a made-up person inside `BEGIN TRANSACTION` and `ROLLBACK`, so nothing is left behind.
- Which records belong to which group, such as a team, place or role, is data. Store it as link rows. Do not write it into the screens, and do not show every record under every group.

### What made connecting smooth

- **If a live and sample switch is kept, it is a button on the page**, remembered in the browser. A flag in the address was lost at sign-in on the first app.
- **Call functions through a loose map in the live data source** (`client.functions as Record<string, { invoke }>`), with the result types written by hand. The generated `types.ts` only updates on a dev run or a push, so code that depends on it cannot be type-checked beforehand.
- **Start with an empty database.** Zero rows on the first live screen, where sample data shows several, proves the screen reads the real database.
- **Show who is signed in on the first screen.** A name built from the verified email, where sample data shows a made-up person, proves the sign-in step ran.
- **Give the error screen a way out.** With a sample switch, offer sample data. Without one, show a short message and a Try again button.
- **People search without a directory:** offer the signed-in person, people already named on a record, and a full email typed in. Record it as a gap.

### Other things seen while connecting

- `npm run dev` ignored the saved workspace on one machine and tried to create a new one. `npx rayfin dev --workspace "<name>"` did not. Reported by another session, not re-checked.
- The first dev run of a new project creates its backend in the workspace. Expected, once.
- A dev server started before the functions pack was added runs without functions. Restart it after adding the pack.
- When two agents or sessions work on one machine, give each app its own project folder and commit before another session touches a project. Ask what state a folder is in before any command that creates or overwrites.

## Running SQL scripts

- The SQL Server (mssql) extension for VS Code connects to a SQL database in Fabric with Microsoft Entra sign-in and runs a script file as it is. That avoids copying text out of a chat or a browser, which changed the text once.
- Name each connection after its database. Before running a script, confirm the database with a one-line query that looks for the app's own schema.
- One database per app. Two apps that both use schemas named `lookup`, `core` and `report` must never share one.
- End every script with a check that returns a number, and ask the owner for the number, not for a yes.
