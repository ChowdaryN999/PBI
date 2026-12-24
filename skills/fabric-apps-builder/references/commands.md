# More commands

The everyday commands are in SKILL.md. This file holds the rest: part pushes, finding files, backups, keys, Mac, SQL, and the full Rayfin CLI.

**In this file**

- Push only one part
- Look at files and find things
- Back up the whole project
- Keys that save typing in PowerShell
- Check the live app in the browser
- On the Mac
- SQL, in the Fabric query window
- Rayfin commands behind check and ship
- Full CLI reference

## Push only one part

| The owner says | Command | When |
|---|---|---|
| Push only the screens | `npx rayfin up staticapp deploy` | Only screen files changed. The project already had one full push |
| Push only the functions | `npx rayfin up functions deploy` | Only function code changed |
| Push everything | `npm run ship` | Settings in `rayfin.yml` changed, or both changed, or not sure |

The two part pushes take no names. They go wherever the last full push went, so read the address they print. After `npx rayfin up switch`, or when a project has a test and a live copy, use the full push with names instead.

## Look at files and find things

| The owner says | Command | When |
|---|---|---|
| What did I download | `dir $HOME\Downloads\<start of name>*` | Before extracting. Two files, one ending in `(1)`, means an old copy is still there |
| What is in this folder | `dir <folder>` | To confirm new files arrived |
| Show me this file | `type <file>` | To read a short file on screen |
| Open this file | `notepad <file>` | To read a longer file. Close it without saving |
| Find a word in a file | `Select-String <word> <file>` | Same job as `findstr` |
| Show the zip in its folder | `explorer /select,$HOME\files.zip` | To drag it into the other chat |

## Back up the whole project

| The owner says | Command | When | A pass |
|---|---|---|---|
| Back up everything | `robocopy $HOME\<project> $HOME\<project>_backup /E /XD node_modules` | Before a big change, such as going live, when the project has no git | **0** under FAILED |
| What has not been saved | `git status` | Before a commit or a push | "nothing to commit", or a list of changed files |

## Keys that save typing in PowerShell

| Key | What it does | Careful |
|---|---|---|
| Up arrow | Brings back the last command | Enter runs it again. An extra push happened this way once |
| Tab | Finishes a file or folder name | |
| Esc | Clears the line without running it | |
| Ctrl C | Stops what is running, such as `npm run dev` | |

## Check the live app in the browser

| Key | When |
|---|---|
| Ctrl Shift N | After a sign-in change: a private window signs in fresh |
| Ctrl F5 | The old screen still shows after a push |
| F12, then Console | A blank page or a missing picture. Send the red lines |

## On the Mac

| The owner says | Command | When |
|---|---|---|
| Create a project | `npm create @microsoft/rayfin@latest -- "<name>" --template blankapp --workspace "<workspace>"` | A new app where nothing blocks the normal way |
| Install and check together | `cd ~/<project> && npm install && npm run typecheck` | After files were added |
| Run it on my machine | `npm run dev` | To look at screens on sample data. The sign-in email does not work here |
| Copy a SQL file | `pbcopy < ~/Downloads/<file>.sql` | Then Cmd V in the Fabric query window |

When Claude Code runs the commands on the Mac, give it a numbered list, say "Do not change any code", and "Do not add --yes or --force. If it asks a question, stop and show me."

## SQL, in the Fabric query window

| The owner says | Statement | When |
|---|---|---|
| How many rows | `SELECT COUNT(*) FROM <Schema>.<Table>;` | After loading data. Compare with the expected number |
| Run a procedure | `EXEC <Schema>.usp_<Action><Entity> <values>;` | To test it with a made-up person |
| Test without leaving anything behind | `BEGIN TRANSACTION;` then the test, then `ROLLBACK;` | Every procedure test |
| Allow an empty value | `ALTER TABLE <Schema>.<Table> ALTER COLUMN <Column> <type> NULL;` | A column was made required by mistake |
| Is it really saving | `SELECT` the newest rows of the table the app saves to | After using the live app |

A `DELETE` with no `WHERE` empties a table. Use it only before any real person has used the app, and say so.

## Rayfin commands behind check and ship

Use these when `check` and `ship` are not in the project yet, or only one part should be pushed.

| Command | Purpose |
|---|---|
| `npx rayfin login status` | Which account is signed in. Run before any push when more than one tenant is in play |
| `npx rayfin up -n --workspace "<workspace>" --item-name "<ItemName>"` | Preview a push |
| `npx rayfin up --workspace "<workspace>" --item-name "<ItemName>"` | Full push |
| `npx rayfin up staticapp deploy` | Push only the screens. Faster when only screens changed |
| `npx rayfin up functions deploy` | Push only the functions |
| `npx rayfin up status` | What is deployed |
| `npx rayfin up switch` | Change which workspace the project points at |
| `npx rayfin logout` | Sign out before switching account |

There is no command to delete an app. That is done in the Fabric workspace.

## Full CLI reference

Taken from Microsoft's CLI reference page (learn.microsoft.com/fabric/apps/cli-reference), copy dated 16 November 2026. The tables above and in SKILL.md list the commands proven in a real build. This section lists everything else, which has NOT all been run. Before using one for the first time, confirm it with `npx rayfin <command> --help` and the installed docs.

Most commands accept `--json` for machine-readable output and `-v, --verbose` for detail.

### Create and set up

| Command | Purpose | Main options |
|---|---|---|
| `npm create @microsoft/rayfin@latest <name> --workspace <workspace name>` | Create a new project from a template | `--template <name>` |
| `npm i @microsoft/rayfin-cli` | Install the CLI into a project | |
| `npx rayfin init [directory]` | Add Rayfin to a new or existing project | `--project-name`, `-t, --template <uri>`, `--template-name`, `-l, --list-templates`, `--dialect`, `--services <list>`, `--auth-methods <list>`, `--static-hosting`, `--overwrite`, `--workspace-id`, `--workspace-uri`, `--item-id` |
| `npx rayfin init ai-files install` | Install or refresh `AGENTS.md`, `.mcp.json` and the agent skill files | `--enable <id>`, `--disable <id>`, `--remove-files`, `--force [ids...]`, `-n, --dry-run`, `-y, --yes` |
| `npx rayfin init ai-files status` | Show the state of those files | |
| `npx rayfin functions init [directory]` | Scaffold a functions package | `--force`, `--path <relative-path>`. In the workspace template, use `npm run pack:add -- functions` instead. The template's own guide says this command writes to the wrong folder there |

### Sign in

| Command | Purpose | Main options |
|---|---|---|
| `npx rayfin login` | Sign in through the browser. Always shows the account picker | `--tenant <id>`, `--select` |
| `npx rayfin login status` | Show which account is signed in | |
| `npx rayfin logout` | Sign out and clear cached credentials | |
| `npx rayfin login --service-principal` | Sign in as a service account | `-u, --client-id`, `-p, --client-secret`. The reference page says these are not supported at present. Never put a secret in a command, a file or a chat |

### Run locally

| Command | Purpose | Main options |
|---|---|---|
| `npx rayfin dev [project-path]` | Run the app and functions on this machine. `npm run dev` calls this | `--skip-db-apply`, `--env-file <path>`, `-w, --workspace <name>`, `--workspace-id`, `-t, --tenant <id>`, `--no-emit-env` |
| `npx rayfin dev functions apply` | Prepare and start local functions. Installs Azure Functions Core Tools with consent | `--port <port>` (default 7071), `--inspect-port <port>` (default 9229), `--no-debug`, `-y, --yes` |
| `npx rayfin dev storage apply` | Prepare local file storage | `--force`, `--gen-config-only` |
| `npx rayfin env` | Write `.env.local` values from `rayfin/.env` | `--framework <vite|nextjs|plain>`, `--output <dir>`, `--show` |

### Deploy

| Command | Purpose | Main options |
|---|---|---|
| `npx rayfin up` | Full push: settings, database, functions, screens | `-w, --workspace <name>`, `--workspace-id`, `--workspace-uri`, `-t, --tenant <id>`, `--item-name <name>`, `--capacity-id <id>`, `-n, --dry-run`, `--exclude-services <names>`, `--env-file <path>`, `-y, --yes`, `--force` |
| `npx rayfin up staticapp deploy` | Push only the screens | `--skip-build` to push an already built `dist` |
| `npx rayfin up functions deploy` | Push only the functions | `--skip-build` |
| `npx rayfin up db apply` | Apply database changes for a Rayfin-owned database | `--force` accepts data loss. Never use it without the owner saying so |
| `npx rayfin up storage apply` | Apply file storage settings | `--force` |
| `npx rayfin up connector apply` | Apply connector settings | `--name <name>` |
| `npx rayfin up status` | Show what is deployed | |
| `npx rayfin up list` | List recorded deployments | |
| `npx rayfin up switch [workspace]` | Change which workspace the project points at | `-l, --list`, `--no-emit-env` |

Notes on `up`:
- With no workspace given, the default is `My Workspace`. Always name the workspace.
- `--item-name` changes only the display name of the App item. It defaults to the project ID, which is a lowercase, hyphenated form of the name (`My_New_App` becomes `my-new-app`). When the App item was made in the browser first, always pass `--item-name` with the exact item name on the first preview and push. Without it the push can create a second item. Later pushes remember it.
- `--yes` also approves automatic capacity assignment and reuse of a same-named item. Do not add it for the owner.
- `--exclude-services`: the reference page lists `staticHosting` or `functions`. The guide installed with CLI 2.1.0 says only `staticHosting`. Check with a dry run before relying on leaving functions out.
- Do not combine `--capacity-id` with a workspace option.

### Connectors to existing Fabric data

| Command | Purpose | Main options |
|---|---|---|
| `npx rayfin connector types` | List connector types | |
| `npx rayfin connector search [query]` | Find Fabric items to connect to | `--type <type>`, `--workspace-id`, `--all-workspaces`, `--limit <n>` |
| `npx rayfin connector add --type <type>` | Add a connector | `--name`, `--workspace-id`, `--item-id`, `--operations <read,create,update,delete>`. Ask only for the operations the app needs |
| `npx rayfin connector list` | List connectors in the project | |
| `npx rayfin connector inspect` | Look at a source's tables and sample rows | `--name`, `-w, --workspace <name>`, `--item`, `--type`, `--entity`, `--query`, `--rows` |
| `npx rayfin connector invoke [name] [operation]` | Run one connector operation from the terminal | `--input <json>`, `--file <path>`, `--output-file <path>` |
| `npx rayfin connector remove <name>` | Remove a connector and its generated files | `-y, --yes` |

Connector types: `fabric-sqldatabase` and `fabric-warehouse` (read and write), `fabric-sqlanalytics` for a lakehouse (read only), `fabric-semanticmodel` for a Power BI model (queries).

### Project scripts in the workspace template

These are npm scripts in the project, run from the project root.

| Command | Purpose |
|---|---|
| `npm run dev` | Run locally |
| `npm run build` | Build everything |
| `npm run typecheck` | Check types. The build skips this, so run it separately |
| `npm run lint` | Check code style |
| `npm test` | Run the tests |
| `npm run pack:add -- <pack>` | Add one pack: `functions`, `connectors`, `data-modeling`, `storage`, `visuals`, `analytics`. One pack per command |

### Not covered by the reference page

Proxy, network or registry settings, offline install, Windows-specific notes, Node version requirements, sharing an app with people, and deleting an app. For Node versions, read the `engines` line in the installed packages. Sharing and deleting are done in the Fabric workspace.
