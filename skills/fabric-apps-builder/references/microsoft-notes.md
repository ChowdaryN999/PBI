# Notes from Microsoft pages

Read from Microsoft pages and repositories, mostly not tried in a real build. Confirm before relying on it.

**In this file**

- What Microsoft's FAQ settles
- More from Microsoft's Fabric Apps docs
- The Rayfin repository: where to look when it is not our code
- rayfin-local: running the whole app with nothing in Fabric
- Templates and examples to learn from

## What Microsoft's FAQ settles

From learn.microsoft.com/fabric/apps/faq, last updated 17 November 2026, read on a stored copy from 4 December 2026.

| Question | Answer on the page | What it means for a build |
|---|---|---|
| Can it use an existing database? | No. It manages the schema from the TypeScript models and cannot target a predefined schema | This is about the Rayfin-owned database only. An existing SQL database is reached through a function or a connector, as this skill describes. Do not read the FAQ line as "not possible" |
| Custom SQL? | Not through the generated API or connectors | Same point. Fixed SQL and stored procedure calls live in functions |
| Roll back a deployment? | Check out the earlier git commit and run `npx rayfin up` | Git is the rollback. No commit, no way back |
| More than one environment? | Yes, with deployment pipelines across workspaces, or separate workspaces managed by hand | The route from a development workspace to a production one. Not tried in the builds behind this skill |
| Git integration and deployment pipelines? | Supported | Same |
| How long does a push take? | First push about 2 to 5 minutes. Screens-only about 30 to 60 seconds | A longer wait is worth a look |
| Other sign-in providers or app-only service accounts? | Not supported | Entra sign-in only |
| Current limits | No workspace outbound access protection. No tenant-level or workspace-level private links | Ask the Fabric admin before promising an app in a work tenant. If the workspace or tenant uses either, Fabric apps may not work there |

**Debugging a failed push, per the page:** build errors, run `npm run build` first. Capacity or permission errors, check the workspace has Fabric capacity and that the account may create and change items.

**Not on the page:** Power BI Pro, regions, tenant settings, who the app runs as, sharing to security groups or guests, roles, stored procedures, deleting an app, pricing, custom addresses, and Windows or work network problems.

## More from Microsoft's Fabric Apps docs

Read on 23 December 2026 from stored copies of pages under learn.microsoft.com/fabric/apps. None of this section has been run in a real build. Confirm with the installed docs before relying on it.

### Usage numbers without building anything (page: app-metrics)

- Workspace, then the app item, then **Manage app**, then **Metrics**. Tabs for App, Database, Storage, Functions and Connectors. Ranges of 24 hours, 7 days or 30 days, in UTC.
- App shows sign-ins and app loads. Functions shows calls, failures, error rate and average time. Look here first when a function fails after a push.
- Needs Write permission on the app. It has no per-person numbers, and sign-ins are not unique people. For who did what and when, the app needs its own activity table.

### Who can already open the app (page: overview)

- Workspace members get permission to run the app by default. So in a shared business workspace, colleagues may be able to open it before it is shared. Check who is in the workspace before the first push, and never treat "not shared yet" as "private".
- Changing or deploying the app needs Edit permission.
- Microsoft lists complex multistep transactions and stored procedures as a weaker fit for the platform. The function route in this skill handles them, but keep each call short and test it deployed.

### Separate test and live copies (page: dev-prod-workflow)

- One project, two workspaces. `npx rayfin up --workspace "<test>"`, check it, then the same command with the live workspace. Each gets its own App item.
- `npx rayfin up list` shows both. `npx rayfin up switch <workspace>` changes which one a plain `up` goes to. Another reason `check` and `ship` always name the workspace.
- Once people use the app, add `ship:test` beside `ship`. Needs a second workspace, and a separate test database so tests do not write to live data. That is the owner's decision.

### The team's own starter (page: author-templates)

- Take a working app, remove every name, ID, address and data value that belongs to one tenant, and add `rayfin-template.yml` at the root.
- Placeholders such as `{{PROJECT_NAME}}` are filled in for each new app.
- Test with `npx rayfin init test-output -t ./my-template`. The `./` matters: without it the value is read as a template name.
- It can live in a private git repository with a version tag. Never put work code in a personal or public one.

### Cost (page: pricing)

- On Fabric capacity, the app uses the workspace's capacity units: SQL queries, function calls, stored data, and pushes. There is no separate price per app.
- Testing a function in the Fabric portal is charged for at least 15 minutes each time.
- On a shared work capacity, check the Capacity Metrics app after go-live.

### Secrets (page: manage-function-secrets)

- `npx rayfin secret set <NAME>` asks for the value with hidden typing. The owner runs it. Functions read it as `ctx.Secrets.<NAME>`. The name goes in `rayfin.yml`, never the value.
- The SQL function route needs no secret.

### Files (page: storage)

- File storage needs the Data service turned on and Fabric capacity. For an app whose data is in its own SQL database, a link to the document's existing home is simpler.

### Source control (page: project-structure)

- Keep `rayfin/.env`, `rayfin/.deployments.json`, `rayfin/.temp/` and `.env.local` files out of git.

### Other

- A 401 or 403 on a push usually means the sign-in expired. Run `npx rayfin login`, then push again (page: troubleshooting).
- A Power BI semantic model cannot be read through `ctx.Tokens`. It needs the `fabric-semanticmodel` connector, which runs as the signed-in person, who needs Read and Build on the model (pages: functions-connect-external-resources, data-apps-template).
- Pushing from GitHub Actions needs a service principal and a tenant setting. The sample on the page had mistakes in its login step (page: deploy-github-actions). Not recommended until proven.

## The Rayfin repository: where to look when it is not our code

The toolkit's source and issue tracker are at github.com/microsoft/rayfin (MIT licence). The copies read for this section were dated September and November 2026, before general availability, and only issue titles were visible. Read the live pages before relying on any line here.

**Use it for**

- The Known Issues filter and the bug template, when something fails that the project's own code does not explain.
- Checking whether a missing feature is a known request before designing around it.

**Open issues that matched what a real build ran into**

| Issue | Title | What it means for a build |
|---|---|---|
| #80 | Stored Procedure | Stored procedures are not supported natively. The function route in this skill is the way to call them |
| #66 | No server-side connector to Fabric data sources | Same conclusion from another angle |
| #82 | Custom roles and native row-level security | Roles are not built in. Keep them in the app's own database |
| #81 | Fabric AppBackend rejects Functions deployment and leaves typed UDF route unregistered | If "NotFound" on a function does not clear a minute after a push, read this issue |
| #68 | Redeploy removes prior asset bundles, breaking open sessions | Push outside working hours once the app has users |
| #78 | Functions deploy: shipped package-lock.json pins the developer's registry, blocking private-registry environments | An organization that routes downloads through its own package server may hit this. Raise it alongside any request to IT |
| #67 | rayfin up silently skips schema changes | Only for a Rayfin-owned database. Check the schema after a push |

**Not found there:** anything on Windows, proxies, antivirus or a blocked `esbuild.exe`, on directory or people search, on Entra groups, or on connecting to an existing SQL database. For those, this skill's own files are the record. If a work laptop blocks a build tool and IT confirms it is not their security software, the bug template is where to report it.

**The agent plugin**

The repository publishes a plugin of Rayfin skills for coding assistants, for example `/plugin marketplace add microsoft/rayfin` then `/plugin install rayfin@rayfin-skills` in Claude Code, and `copilot plugin marketplace add microsoft/rayfin` in Copilot CLI. A new project already gets a set of these skill files under `.agents/skills/`. Installing the plugin is the owner's decision, and on a work laptop it is outside software like any other.

## rayfin-local: running the whole app with nothing in Fabric

A separate Microsoft tool at github.com/microsoft/rayfin-local (MIT licence). Read on a stored copy dated 12 November 2026, at version 0.1.0. It has not been tried in the builds behind this skill. Read the live page before relying on any line here.

**What it is:** one program, started with `rayfin-local serve` inside the project, that stands in for the Fabric backend on the developer's own machine. It is a different thing from `npx rayfin dev`, which still talks to a Fabric workspace.

**What it changes for a build that uses functions and an existing SQL database**

| Part | With rayfin-local | Why it matters |
|---|---|---|
| Sign-in | Local users. The default person is the developer's own Entra account when an Azure sign-in is present, otherwise a made-up developer address | Not a test of real sign-in |
| Functions | Run on a local Node host | Good for quick function work |
| Tokens | Come from the developer's own account, not the app's identity | A function can pass locally because the developer has access, then behave differently deployed. Deployed is still the proof |
| Existing Fabric SQL database | Reached through SQL connectors, as the developer, and needs port 1433 open to Fabric | A work network may block that port |
| Sign-in step (dynamic claims) | Not mentioned on the page | Unproven. The trusted-email test stays a deployed test |

**Rules**

- Do not adopt it mid-build. `npx rayfin dev --workspace "<name>"` plus a push already works. Try it only as its own small test, on a copy of a project.
- It installs by piping a script from the internet into the shell, and its page carries a Windows Defender note. On a work laptop that is a request to IT, not something to run.
- Nothing proven with it counts as proven in Fabric. Report it as "works in rayfin-local, not yet checked in Fabric".

## Templates and examples to learn from

Microsoft keeps a public gallery of Rayfin templates at github.com/microsoft/awesome-rayfin (MIT licence, community contributions accepted). The copy read for this section was dated 25 October 2026, before general availability, so the list will have changed. Read the repo's README for the current one.

**How it is used**

- `npm create @microsoft/rayfin@latest` offers the official templates.
- `npm create @microsoft/rayfin -- --template https://github.com/microsoft/awesome-rayfin` shows a picker of the gallery's templates.
- The gallery lists a Universal App starter: React, Vite and Tailwind, with services added on request. The project made with `--template blankapp` in the build behind this skill had that same shape.

**Templates worth reading for a given need**

| Need | Template to read |
|---|---|
| Two kinds of user with different screens | Field Technician App (dispatcher and technician) |
| Work run on the server by functions | Power BI Fixer |
| Charts and tables over a Power BI semantic model, with export | Finance Analytics |
| Forms and data entry | Ray|Works, a community sample at github.com/sinedied/rayworks |
| A catalog with access review | Fabric Atlas |

**Rules**

- Read a template to learn a pattern. Do not start a governed app from a community template. The plan and the mock-up decide the structure, not a sample.
- Community templates are other people's code. On a work laptop or in a work tenant, do not create a project from one, or copy code out of one, without the owner's say and a read of what it does. Samples often take shortcuts that are wrong for a real app, such as local password sign-in or trusting values sent by the page.
- A template proves something can be done. It does not prove it is allowed in the target tenant or safe for real data. Re-check against the safety rules for functions in `references/database.md`.
- The gallery page does not cover connecting to an existing SQL database, dynamic claims, roles, work networks or blocked build tools. For those, use the files of this skill and the installed docs.
