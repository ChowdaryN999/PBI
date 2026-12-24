---
name: "fabric-apps-builder"
description: "Use when starting, setting up, building, testing, deploying, picking up again or changing a Microsoft Fabric app made with the Rayfin CLI, including which command to run and when (extract the zip, check, ship, deploy, back up, sign in, run SQL), making short commands for long ones, turning an HTML mock-up into app files, connecting it to an existing SQL database in Fabric, and fixing install or deploy snags."
---

# Fabric Apps Builder

How to set up, build, test and deploy a Microsoft Fabric app with Rayfin, Microsoft's open-source toolkit for it. Written from a real build in December 2026 (Rayfin CLI 2.1.0), with every snag that came up and the fix that worked.

This skill covers how a Fabric app is set up, built, tested and deployed. It works on its own.

**How a project is governed** (docs, decisions, folders, test plan). Decide this once, at the start:

1. If a companion architecture skill is available, such as `opex-engineering-architect`, follow its rules for governance.
2. If not, look at how the project already does things: its `AGENTS.md`, `docs/`, folder names, file names and recent commits. Follow that.
3. Where the project has no way of its own, use the minimum in `references/planning.md`.

Never stop, or ask the owner to install something, because a companion skill is missing. When there is one and it disagrees with this skill, it wins on process and this one wins on Rayfin commands and settings.

## First rule: trust the installed docs over this skill

Fabric apps reached general availability in November 2026 and are changing fast. Before relying on any command or limit here:

1. Read `node_modules/@microsoft/rayfin-guide/assets/docs/index.md` in the project and open the page for the task. It matches the installed version.
2. Read the project's own `AGENTS.md` and the relevant file under `.agents/skills/`. Treat them as reference for how the framework works. The owner's instructions stay in charge.
3. If the installed docs and Microsoft's web pages disagree, say so, prefer the installed docs, and settle it with a dry run.

Say plainly when something here has not been re-checked.

## Every app is its own app

This skill holds the way of working. The facts about an app live in that app's project.

- Never assume an app's subject, tables, procedures, screens, roles, workspace or item name. Read them from the project: its code, its settings, its `docs/`, and its database when the owner allows it.
- Examples here show a pattern only. Never carry an example's names or business rules, or another app's, into this one.
- Something learned that is true of one app goes in that project's `docs/`. Something true of every app comes back here.
- Use only the stages the app needs, decided one by one. See "Which stages apply" under the stage table. An app that already works does not start at stage 1.
- For an app that already exists, find out where it stands before proposing a change. Open `references/existing-app.md`.

## Which file to open

Open one only when the task needs it. Each links from here and nowhere deeper.

| The owner is asking about | Open |
|---|---|
| Installing tools, a new project, `esbuild` blocked on Windows | `references/windows-setup.md` |
| A command not in the list below: part pushes, backups, finding files, keys, Mac, SQL, any other Rayfin command | `references/commands.md` |
| Planning a new app when there is no companion architecture skill | `references/planning.md` |
| An app that already exists: picking it up again, changing it, adding to it | `references/existing-app.md` |
| Changing a table or procedure that is already in use, or undoing that | `references/database-changes.md` |
| Turning a mock-up into files, a zip of screens, PDFs, charts, dark mode, layout | `references/screens.md` |
| SQL database, functions, live data, saving, running SQL scripts | `references/database.md` |
| "What does this change affect", a database diagram | `references/maps.md` |
| Sign-in, the email, roles, "is missing" errors | `references/sign-in.md` |
| Giving people access, public or protected, hosting errors | `references/sharing.md` |
| Usage numbers, cost, secrets, test and live copies, templates, known Rayfin issues | `references/microsoft-notes.md` |

## Versions this was proven with

December 2026. This is the one place to update when a version changes, along with the matching commands in `references/windows-setup.md`.

| Tool | Version |
|---|---|
| Rayfin CLI | 2.1.0 on Windows, 2.2.0 on Mac |
| Node and npm | 24.20.0 and 11.19.0 |
| `esbuild-wasm` | 0.28.1 |
| `mssql` | 12 |
| `pdfjs-dist` | 6.5.438 |

## Words

| Name | Meaning |
|---|---|
| Fabric app | The finished app that lives in a Fabric workspace as an App item |
| Rayfin | The toolkit on the developer's machine that creates, runs and pushes it |
| Pack | An add-on installed one at a time: functions, connectors, data-modeling, storage, visuals |
| Function | Trusted code that runs on the server, not in the browser |

## New app, start to finish

The owner likes this way of working and wants it for every new Fabric app. It is the order that took a real app live in December 2026. When the owner says "start a new app", say which stage they are at, show this table, and begin with the first stage that has not passed.

| Stage | What happens | It has passed when | Details |
|---|---|---|---|
| 1. Screens | Mock-up made, checked for errors, approved | The owner says yes to the screens | The companion skill, or `references/planning.md` |
| 2. Data | Every value that changes traced to where it really comes from: a table, a Power BI model, another system, or typed by a person. Fixed wording needs no source | The owner says yes to the list of sources, and to the table list if there are tables | The companion skill, or `references/planning.md` |
| 3. Empty app live | App item, project, first push of the starter page | The address opens and asks for sign-in | `references/windows-setup.md` steps 1 to 15. From the second app on the same laptop, steps 5 to 7 are skipped |
| 4. `check` and `ship` | The two short commands added, with the exact workspace and item names copied from the push that worked | `npm run check` shows the right workspace and item | "Check and ship" |
| 5. Screens live | The approved screens on sample data, labelled as sample | Same address, new screens, fills the window | `references/screens.md` |
| 6. Database | Tables, views, procedures, then one real record | Row counts match. Each procedure tested with a made-up person, inside a transaction that is rolled back | `references/database.md` |
| 7. Sign-in test | Functions pack, claims step, one test function, and `mssql` when the app has a SQL database. No database code yet | The box says Passed, with the owner's email | `references/database.md`, "push the sign-in step first" |
| 8. Live data | Test box removed, screens read and save for real. Sample data removed too, unless the owner asks to keep a switch | The one real record shows. If the app saves anything, one save of each kind is still there after a refresh | `references/database.md` |
| 9. Fill it | The rest of the records in one script, from one list | Counts match the list, split by whatever matters in this app, such as status, owner or location | `references/database.md` |
| 10. Write it down | Database map, dependency map, SQL files, lessons | All in `docs/` and `sql/`, saved in git | `references/maps.md` |
| 11. Before others use it | Approval, a second person with no database access, who can already open the workspace | The second person can do everything the app offers them, and nothing it should refuse | `references/sharing.md` |

Stages 3 and 6 can run side by side with 1 and 2 only as far as the empty app. No table is created before stage 2 passes.

**Which stages apply.** Stages 1, 3, 4, 5, 10 and 11 are for every app. Decide the others one by one, because each answers a different question:

| Question | If yes | If no |
|---|---|---|
| Does anything on screen change or come from somewhere? | Stage 2 | Skip it |
| Does the app have its own database? | Stage 6, and 9 when there is a list to load | Skip both |
| Does the server need to know who is signed in, for roles, saving under a name, or limiting what a person sees? | Stage 7 | Skip it. People still sign in to open the app |
| Does it read or save through a function or connector, to any system? | Stage 8 | Skip it |

So an app with no database can still need stages 7 and 8. Say which stages are left out and why, and get a yes. In stage 10 write only the maps that apply.

### How each step is given

This is the part the owner liked. Keep to it:

- One command at a time, ready to paste, with what a pass looks like before they run it.
- Say which window it goes in: PowerShell, the SQL editor, the browser or the other chat.
- The owner sends a photo or the result. Say first whether it passed, then the next step.
- Say beforehand when a command prints nothing on success.
- Read each result before moving on. "Done" is not a pass.
- Undo is ready before every change: the zip of the current files, or a git commit.
- If it fails, give the cause in one line and one fix. Do not send several guesses.
- Once stage 4 has passed, a routine change is three steps only: copy the zip in, `check`, `ship`. Ask for a photo only when something fails.

### Who does what when there are two chats

- The chat inside the work environment writes the code and SQL, because it can hold internal names and links.
- The owner runs every command, sign-in and push.
- This chat checks results and gives the next command. No internal data, server names or links are needed here.

## What to settle before any command

1. **Which tenant and workspace.** Use a development or sandbox workspace, never one business users browse. Fabric admins can see every app.
2. **Which machine.** Signing in to a work tenant from a personal device, or moving code onto a work laptop, may be covered by policy. Raise it once. The owner decides.
3. **Capacity.** Functions need the workspace on Fabric or Premium capacity. On the Power BI Pro route the screens can run but functions, file storage and public sites cannot.
4. **Nothing crosses tenants.** Never carry a database address, test functions or deployment files from one tenant's project into another. Start a fresh project per tenant.

## Check and ship: add these to every app

The owner asked for these two short commands in every Fabric app. Add them to the `scripts` section of the root `package.json` when the project is set up, with that project's own names:

```json
"check": "npm run typecheck && rayfin up --dry-run --workspace \"<workspace>\" --item-name \"<ItemName>\"",
"ship": "rayfin up --workspace \"<workspace>\" --item-name \"<ItemName>\""
```

| Command | What it does | A pass |
|---|---|---|
| `npm run check` | Finds code errors, then previews the push. Changes nothing in Fabric | No `error` lines, "DRY RUN MODE", the right workspace and item |
| `npm run ship` | The real push | The parts that changed say `success`, and the app address is the same as before |

Rules:

- Always `check` first. Ship only when it passes. Then test in the live app, because `check` does not test the database connection.
- Copy the workspace and item names from a push that worked. Never retype or dictate them. Dictated names came out wrong once, and a wrong item name can create a second app.
- `staticHosting: skipped` means the screens did not change since the last push. If they should have changed, the new files are not in the project or were not rebuilt.
- Leave at least two minutes between pushes that include functions.
- For the owner, each change is then three short steps: copy the zip in, `npm run check`, `npm run ship`.

## Making a shortcut for a long command

A shortcut is a line in the `scripts` section of the root `package.json`, run with `npm run <word>`. `check` and `ship` are the two every app gets. They are ours, not part of npm or Rayfin.

**When to offer one**

- The owner will type the same long command three times or more.
- It holds names that must be exact, such as a workspace or an item.
- Two commands always run one after the other.
- The owner says it is hard to type, or a command failed because of a typing slip.

Offer it in one line: what it will be called and what it will run. Do not wait to be asked.

**When not to make one**

- The command is used once, or is already short.
- Part of it changes each time, such as a zip name. Give the full line with that part filled in.
- It deletes something, or it would hide `--yes` or `--force`.

**Ask for the details every time**

Never guess these and never carry them over from another app. Ask once, in one message, before writing the shortcut:

| Ask | Why |
|---|---|
| Which project folder | The shortcut works only there |
| The exact workspace name | A wrong one pushes to the wrong place |
| The exact item name | A wrong one can create a second app |
| Is this the test app or the live one | Each has its own project and its own names |

- First look for the answers in the project: an earlier push, or the existing scripts. If they are there, show them and ask for a yes instead of asking the owner to type them.
- Ask the owner to copy the names from the Fabric page or from a push that worked. Dictated names came out wrong once.
- If a name looks odd, such as different capitals or missing underscores, ask again before writing the file.
- If a shortcut only runs local work and has no names in it, no questions are needed.

**How to make it**

1. Read the current `scripts` first. Do not replace one that is already there. If the word is taken, say so and suggest another.
2. Use one short, plain word for what it does. No abbreviations.
3. Show the owner the word and the full command behind it, and get a yes.
4. Add it and keep everything else in the file as it was. In `package.json`, a quote inside a command is written `\"`.
5. Have the owner run `npm run` with no word. The new one must be in the list.
6. Test the safe one first. For a push shortcut that means `npm run check`, and the workspace and item it prints must match what the owner gave.
7. Add a row to the project's `AGENTS.md`: the word, what it runs, and when to use it.

When the workspace or item name changes, update every shortcut that holds it in the same change, then run `check` before `ship`.

## Command list: what the owner says, what to run

These are the commands used on real builds in December 2026. When the owner asks in plain words, such as "extract the zip" or "push it", find the row, give that exact command and say what a pass looks like. Do not make up another command for the same job. On Windows they go in PowerShell, from the project folder. `<name>`, `<workspace>` and `<ItemName>` are replaced with the real ones before giving the line.

**Every day: put in a change**

| The owner says | Command | When | A pass |
|---|---|---|---|
| Go to the project | `cd $HOME\<project folder>` | First, in every new window | The prompt ends in the project folder |
| See what is in the zip | `tar -tf "$HOME\Downloads\<name>.zip"` | Before extracting | The same file list the chat gave |
| Extract the zip | `tar -xmf "$HOME\Downloads\<name>.zip"` | After the list looks right | Prints nothing |
| Remove an old file | `Remove-Item <path>`, and `-Recurse` for a folder | When a change drops a file. A zip cannot delete | Prints nothing |
| Check it | `npm run check` | After every extract, before every push | No `error` lines, "DRY RUN MODE", right workspace and item |
| Ship it, push it | `npm run ship` | Only after `check` passes | Changed parts say `success`, same address as before |

In order: **see, extract, check, ship**, then open the live app.

**Send the current files to another chat, or keep a way back**

| The owner says | Command | When | A pass |
|---|---|---|---|
| Zip my files | `tar -a -cf ..\files.zip package.json rayfin/rayfin.yml packages/functions/package.json packages/functions/tsconfig.json packages/functions/src packages/shared packages/frontend/package.json packages/frontend/src` | Before a big change, or when another chat needs the current code | Prints nothing. The zip is one folder above the project |
| Is anything private in it | The search line below this table | Before uploading that zip | Only `vite-env.d.ts` |
| Is this file or word in there | `findstr <one word> <file>` | To confirm new code really arrived | The line prints. Nothing printed means it is not there |
| Save a version | `git status`, then `git add -A`, then `git commit -m "<what changed>"` | Before a change and after a good push, where the project uses git. Stop if `git status` lists an `.env` file or `.deployments.json` | "files changed" |

The search line, ready to paste:

```
tar -tf ..\files.zip | findstr env
```

**Once per app: set up**

| The owner says | Command | When | A pass |
|---|---|---|---|
| Start a new app | See `references/windows-setup.md` for the numbered steps. On another computer, the `npm create` line that Fabric shows | Stage 3 | The starter page opens |
| Install | `npm install` | After setup, or when `package.json` changed | "added" or "up to date" |
| Add functions | `npm run pack:add -- functions` | Before the sign-in test, stage 7 | A `packages/functions` folder |
| Add the database driver | `npm install mssql@12 -w "@rayfin-app/functions"` | Straight after adding functions. PowerShell needs the quotes | "added" |
| Add its types | `npm install -D "@types/mssql" -w "@rayfin-app/functions"` | Straight after the driver | `Select-String mssql packages\functions\package.json` shows two lines |
| Add a screen library | `npm install <library> -w "@rayfin-app/frontend"` | Only when the owner agreed to it, such as `pdfjs-dist` for guides | "added" |
| Which account am I | `npx rayfin login status` | Before a push, when more than one tenant is in use | The right email |
| Sign in | `npx rayfin login` | When the account is wrong or has expired | The right email |

**When something is wrong**

| What happened | Command | Note |
|---|---|---|
| `check` shows code errors | `npm run typecheck` | Only the code part. Quicker while fixing |
| New code is in place but `check` cannot see it | The extract line again, with `-xmf` | The files kept an older date |
| Errors name a file that should be gone | `Remove-Item <path>` | Left over from before |
| A function says NotFound just after a push | None. Wait one minute | It is still coming online |
| The app looks unchanged | `npx rayfin up status` | Shows what is deployed. Then refresh the page |
| A push of functions fails straight after another | None. Wait two minutes, then `npm run ship` | Two pushes were too close together |

**Never give the owner:** `--yes`, `--force`, `npm audit fix`, or a full push without the workspace and item names. `npm run ship` already holds the names. The two part pushes in `references/commands.md` are the only exception.

More commands are in `references/commands.md`.

## Snags and fixes

| Snag | Fix |
|---|---|
| Spinner for minutes during create or install | Normal on a slow or work network. Allow 5 minutes. Check behind other windows for a sign-in page |
| "Directory already exists. Overwrite?" | Stop and look inside the folder first. Answer `y` only when it is confirmed to be an empty leftover from a cancelled try. Never assume it from memory of an earlier session: another tool or person may have built a working project there since |
| Typed commands do nothing | The window running `npm run dev` is busy. Use a second terminal, or press Ctrl C first |
| "Found another Vite dev process (PID n)" | Stop the old copy. Mac: `kill n`. Windows: `Stop-Process -Id n` |
| "Port 5173 is in use" | Fine. Use the address printed |
| "Azure Functions Core Tools is not installed" | `npx rayfin dev functions apply` and consent |
| Windows: installing Core Tools | `npm install --global azure-functions-core-tools@4`. No Homebrew on Windows. It is a large program download, so a work network that blocks other program downloads will likely block this too |
| Mac: Core Tools install fails with no reason | Homebrew is missing. `brew --version`. Install from brew.sh, then run the PATH lines it prints |
| Mac: "Refusing to load formula from untrusted tap" | `brew trust azure/functions` |
| Mac: "already installed, it's just not linked" | `brew link azure/functions/azure-functions-core-tools@4`, then `func --version` |
| "Process reporting unhealthy ... AzureWebJobsStorage" | Harmless during local runs |
| `ECONNRESET` on a download such as `@esbuild/win32-x64` | Retry once. If it fails the same way, read `npm config get registry`, `proxy` and `https-proxy`, then ask IT with the exact address from the error |
| Windows: `EBUSY` on `esbuild.exe` during create or install | Something has the file locked. Check for leftover processes with `Get-Process node, esbuild -ErrorAction SilentlyContinue`. Retry once after a few minutes. If it fails the same way with no leftover process, endpoint security is likely blocking the program. Do not retry again. Tell IT, giving the file path, the times and the log file named at the end of the error, and ask whether the package swap in `references/windows-setup.md` is acceptable. If they say the program is blocked on purpose, do not use the swap without their yes |
| "NotFound ... invocation failed" on a function straight after a push | A new function takes about a minute to come online after the push reports success. Wait and try again before looking for another cause |
| npm warns install scripts were not run | Leave them unapproved unless something actually fails. Approve only the package that is needed |

**Never suggest on a work laptop:** switching off certificate checks, or tethering to another network to get around a work filter. A blocked download is a request to IT.

## Deployment discipline

- Preview first, every time the target could be in doubt. In the preview, check three lines: the workspace is the intended one, it says it will keep the current capacity, and it reuses the intended item.
- Stop and ask if it wants to assign a capacity or create a workspace.
- Never add `--force` or `--yes` unless the owner asks for it.
- A push is not proof. After it, open the live address and check the result there.
- Say "works on my machine, not yet checked in Fabric" when that is the truth.
- Once people use the app, push outside working hours. An open issue on the Rayfin repository (#68) reports that a redeploy removes the earlier asset bundles and breaks sessions that are open.
- Commit before a push and after it is checked. Git never commits by itself, and an agent that can write files into a folder often cannot finish a commit there, so give the owner the commit as a step. "Uncommitted" means no snapshot to go back to. It does not mean the files are lost.

## Reporting

- When the owner has to run SQL, give them the SQL itself, ready to run. A short statement with single spaces can go in the chat. A script with spaces lined up in columns can break when copied from a chat window (seen once: "Incorrect syntax near ','" on a line that ran fine from the file), so send that as a file, or strip the alignment first.
- When another tool or person has also been working on the same machine, ask what state it is in before giving a command that creates or overwrites anything.
- Lead with what the app does and what passed. Mention commands and file paths only when the owner needs them to act.
- One step at a time when the owner is running commands. Say what a pass looks like before they run it.
- When the owner sends photos of a screen, read the prompt first to confirm the folder and the tenant, then the result. Give the next command only after the last one passed.
- Test a new or unusual command in a sandbox with the owner's exact Node and npm versions before handing it over.
- Follow one chat for commands. Another chat without the history will guess, and its commands can undo a step.
- State what was checked and where: local, deployed, which tenant.
- When a check fails, read the actual output before proposing a fix. Do not assume a tool is installed.
