# Setting up a machine and a new project

The standard setup, and the Windows route for when `esbuild.exe` is blocked.

**In this file**

- Setup, in order
- Windows route that worked

## Setup, in order

One step at a time. Do not move on until the step passes. The owner runs every command that signs in or installs software. Never handle their password.

1. **Check the tools.** `node -v` and `npm -v`. Node 20, 22 or 24 is ideal. Node 26 works but prints "Unsupported engine" warnings.
2. **Create the App item** in Fabric: New item, then App. Copy the `npm create @microsoft/rayfin@latest ...` line it shows. If App is not offered, a tenant setting is off.
3. **Create the project.** Run that line from the home folder. Answer `y` to proceed. Sign in when a browser opens.
4. **Run locally.** `cd <project>` then `npm run dev`. Open the address it prints.
5. **Functions, only if a database connection is needed.** `npm run pack:add -- functions`, then `npx rayfin dev functions apply` to install Azure Functions Core Tools.
6. **Add the screens.** Install any libraries into the frontend workspace with `-w "@rayfin-app/frontend"`. Put app code under `packages/frontend/src/`.
7. **Preview.** `npx rayfin up -n --workspace "<workspace>" --item-name "<ItemName>"`. Creates nothing.
8. **Push.** The same line without `-n`.
9. **Check the live app** at the `fabricapps.net` address.

## Windows route that worked

Run start to finish on a locked-down Windows laptop in a work tenant in December 2026 (Node 24.20.0, npm 11.19.0, Rayfin 2.1.0). Use it when the normal create command fails on `esbuild.exe`. It swaps `esbuild` for `esbuild-wasm`, the official version from the same makers that runs inside Node, before anything downloads. It changes no security setting. The cause of the original lock was never confirmed, so have the owner check with IT that the swap is acceptable before a real app depends on it.

Give one step per message and wait for the result.

| # | What it does | Command | Pass |
|---|---|---|---|
| 1 | Check the tools, and that certificate checking is on. Never change it | `node -v`, `npm -v`, `git --version`, `npm config get strict-ssl` | Node 20, 22 or 24, and `true` |
| 2 | Check the capacity | Browser: Workspace settings, Workspace type | Fabric or Premium capacity. Do not press Edit |
| 3 | Check outbound networking | Browser: Workspace settings, Outbound networking | Protection is off. Never turn it off to make an app work |
| 4 | Make the App item | Browser: New item, App, name it | The page shows an `npm create` line. Do NOT run that line |
| 5 | Make the setup folder | `mkdir $HOME\rayfin-setup` then `cd $HOME\rayfin-setup` | Prompt ends in `rayfin-setup>` |
| 6 | Start a package file, then swap the blocked build tool | `npm init -y` then `npm pkg set "overrides.esbuild=npm:esbuild-wasm@0.28.1"` | `npm pkg get overrides` shows the swap |
| 7 | Get the Rayfin tool | `npm install "@microsoft/create-rayfin@2.1.0"` | "added ... packages" |
| 8 | Create the project | `npx rayfin init ..\<ItemName> --template blankapp --skip-install` | "Project created successfully!" Ignore its next steps |
| 9 | Go in and swap again | `cd ..\<ItemName>` then the same `npm pkg set` line as step 6 | No output |
| 10 | Install | `npm install` | "added ... packages" |
| 11 | Build it | `npm run build` | "built in ..." |
| 12 | Sign in | `npx rayfin login` | The work email |
| 13 | Preview the first push | `npx rayfin up -n --workspace "<workspace>" --item-name "<ItemName>"` | "DRY RUN MODE", right workspace, right item |
| 14 | First push | The same line without `-n` | An address ending in `fabricapps.net` |
| 15 | Look at the live app | Open it in a private window | Asks for sign-in, then shows the starter page |
| 16 | Add the screens | Add the screens, `npm run build`, then `npx rayfin up staticapp deploy` | Same address, new screens |

Notes:

- Steps 5 to 7 are needed once per laptop. For the next app, start at step 8 from `rayfin-setup`.
- Versions move. Check the current Rayfin version first, and match the `esbuild-wasm` version to the `esbuild` version it asks for.
- `--skip-install` is a hidden option on `rayfin init`. If a later version drops it, look for another way to add the swap before the install.
- The swap crashed npm 10.9 in this template ("Cannot read properties of null (reading 'edgesOut')"). npm 11.19 was fine.
- The first push needs `--item-name`. See the notes on `up` in `references/commands.md`.
- The preview lists "Start a Fabric trial if required" and capacity lines on a first push. That is standard wording. If the real push asks to start a trial, assign capacity or create a workspace, answer no.
- "13 vulnerabilities" and install-script warnings came from the toolkit's own packages. Do not run `npm audit fix` or approve scripts for a test. Raise them with IT before a rollout.
- Proven this way in the work tenant: the App item, install, build, sign-in, push, hosted screens, the signed-in email on the page, the functions pack, a deployed function, dynamic claims (a function received the verified email), and a function reading live data from a SQL database in Fabric. Not yet confirmed there: saving to the database from the app, and a second person opening the app.
