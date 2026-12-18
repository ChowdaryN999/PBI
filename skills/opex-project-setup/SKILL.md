---
name: opex-project-setup
description: Sets up the standard OpEx project folder for a new project, or checks an existing one against it. Use when the user says new project, start a project, set up the folders, scaffold, organize this project, or opens an empty or messy repo.
---

# OpEx project setup

Every OpEx project uses the same folders and the same planning files, so anyone can open any project and know where things are. This skill creates that layout. It does not build the app.

## When to use

- The user starts a new project or opens an empty folder.
- The user asks to organize, clean up or check an existing project.

## Step 1: find out two things

Ask only if the user has not already said. One question at a time.

1. The project name. Use lowercase words joined by hyphens for the folder, for example `coaching-log`.
2. The project type. Pick one:
   - `power-apps-code-app` (Power Apps code app)
   - `fabric-app` (Microsoft Fabric app)
   - `canvas-app` (Power Apps canvas app)
   - `streamlit` (Streamlit in Snowflake)
   - `reporting` (Power BI report, paginated report or SQL only)

If the type is not clear, use `reporting` for anything with no screens to code and ask which one for the rest. Never guess between a Power Apps code app and a Fabric app, and say which one was chosen.

## Step 2: look before creating

- List what is already in the folder.
- Never overwrite, move or delete an existing file. Create only what is missing.
- If files exist in the wrong place, list them and suggest where each belongs. Move them only after the user says yes.

## Step 3: create the folders every project gets

```
<project-name>/
  AGENTS.md                Rules for the coding agent. Read first, every session
  README.md                What the project is, who owns it, how to run it
  .gitignore
  .github/
    copilot-instructions.md   Short pointer to AGENTS.md and docs/
  docs/
    00-environment.md      Tools, settings and licences needed, and what is installed
    01-brief.md            Problem, users, what they do, success measure, out of scope
    02-screens.md          Screen or report page list, fields, who sees it
    03-data.md             What it reads and writes, grain, source, refresh
    04-rules.md            Every business rule, split into stated and guessed
    05-build-plan.md       Phases, each with a "done" test
    06-test-plan.md        Every test, what should happen, and the result
    07-production-readiness.md   Security groups, access, go-live list
    decisions.md           Locked decisions, and ones still waiting
    status.md              Where things stand, next step, blockers, session log
    reference/             Facts learned from the user. Starts empty. See "Learn as you go"
  prototype/               Mock-ups and demos. Reference only. Never edited
  sql/                     Views and scripts, numbered in run order
```

## Step 4: add the folders for the project type

**power-apps-code-app** and **fabric-app**

These are two separate project types. They share the layout below, but their SDKs, back ends and generated files are different. Record the type in `docs/decisions.md` as row 1. Never copy generated files, config files or commands from one type to the other. Each platform's own CLI creates what goes in `generated/` and its config files.
```
  src/
    domain/        Types and fixed lists
    logic/         Business rules as plain functions, each with a test file beside it
    data/          One data interface, a sample-data version and the real version
    screens/       One file per screen in 02-screens.md
    components/    Reusable pieces
    generated/     Made by the platform CLI. Never hand-edited
```

**canvas-app**
```
  app/             Exported app source
  flows/           Power Automate flow exports
  lists/           SharePoint list definitions and column lists
```

**streamlit**
```
  app/
    streamlit_app.py   Entry page
    pages/             One file per screen in 02-screens.md
    logic/             Business rules as plain functions
    data/              All queries live here. Pages never hold SQL
  tests/
```

**reporting**
```
  powerbi/         Report files (.pbip or .pbix) and theme JSON
  dax/             Measures, one file per measure group
  paginated/       .rdl files
  flows/           Power Automate flow exports
```

Put a `.gitkeep` file in every folder that would otherwise be empty, so Git keeps it.

## Step 5: fill the starter files

Keep every file short. Use angle brackets for anything not yet known, for example `<owner>`. Do not invent facts about the project.

**AGENTS.md**
```
# <Project name>: instructions for the coding agent

Read this file first, every session. Then read docs/status.md and docs/decisions.md. After that, read only the docs the task needs:

- Building or changing a screen: 02-screens.md and 04-rules.md
- Anything touching data or SQL: 03-data.md and docs/reference/
- Starting or closing a phase: 05-build-plan.md and 06-test-plan.md
- Setup or tooling problems: 00-environment.md
- Access or go-live: 07-production-readiness.md
- A new project, or when unsure what the app is for: 01-brief.md

If a task touches something not covered by what you have read, read that doc before acting. Do not guess.

## What this is
<Two sentences: what it is and who uses it.>

## Rules
1. docs/ is the source of truth. If code and docs disagree, stop and ask.
2. Never reopen or work around an item in docs/decisions.md on your own. Only the user can change a decision. When they do, add a new row that names the row it replaces and says why. Never edit or delete the old row, so the history stays.
3. Never hand-edit generated files.
4. Business rules live in one place only. Screens and pages never hold rule math or SQL.
5. prototype/ shows look and flow only. Never edit it or copy code from it.
6. Keep it simple. Nothing gets built that is not in docs/02-screens.md.
7. Weekly data uses the Sunday to Saturday week and carries a week-ending (Saturday) column.
8. No em dashes in any text the user sees.
9. Never commit a password, key or secret.
10. Before writing any Snowflake SQL, use the snowflake-query-planning skill: plan first, get a yes, then write the query.

## Context validation

Before building anything, check that you have enough to go on:

- Business requirements are defined (docs/01-brief.md).
- Required data sources are identified (docs/03-data.md).
- Business rules are confirmed, not guessed (docs/04-rules.md).
- The existing code, views and docs for this area have been read.
- Acceptance criteria are available (the "done" test in docs/05-build-plan.md).

If any of these is missing or still a placeholder, stop and ask. One question at a time, the most blocking one first.
Do not invent missing business requirements.

## Agent execution guardrails

Before starting
- Create a concise implementation plan before making changes.
- Write the plan as the context map below, and wait for the user to review it before changing anything.
- Leave a table out when the project has nothing for it (for example no test files in a reporting project). Do not fill rows with guesses.
- Work on one defined task at a time, from the current phase in docs/05-build-plan.md.

While working
- Do not modify unrelated files to resolve an error.
- Do not reinstall dependencies without justification.
- Do not delete files, reset Git history, or push to a remote without asking first.
- Use bounded, non-interactive commands for validation.
- Never wait indefinitely for development servers, watch processes, or interactive terminal input.

When something fails
- Do not repeatedly execute unsuccessful commands.
- Stop after two unsuccessful attempts to resolve the same issue.
- Stay inside the limits below. When one is reached, stop and report.
- If blocked, report the error, attempted solutions, and recommended next steps. Write the same in docs/status.md.

When to stop
- Do not continue beyond the completed acceptance criteria. The "done" test for the phase is the finish line.

## Context map (the plan format)

### Files to modify
| File | Purpose | Changes needed |
|------|---------|----------------|
| path/to/file | description | what changes |

### Dependencies (may need updates)
| File | Relationship |
|------|--------------|
| path/to/dep | imports X from modified file |

### Test files
| Test | Coverage |
|------|----------|
| path/to/test | tests affected functionality |

### Reference patterns
| File | Pattern |
|------|---------|
| path/to/similar | example to follow |

### Risk assessment
- [ ] Breaking changes that other code relies on
- [ ] Database changes needed
- [ ] Configuration changes required

## Limits

The user can change these numbers for this project. Do not change them yourself.

| Limit | Value |
|---|---|
| Attempts at the same issue | 2 |
| Longest a single command may run | 2 minutes |
| Files changed in one task before checking in with the user | 10 |
| Dependency installs in one task without asking | 1 |

## Learn as you go

docs/reference/ starts empty. It fills up only from what the user tells you.

- When the user states a fact that will matter again (for example which WMS a DC runs, a table name, a business definition, a naming rule), offer to save it.
- Ask before saving, every time. Say what you will save, in the exact words, and which file it will go in. Save only after the user says yes.
- This covers business knowledge wherever it would be written: docs/reference/, 03-data.md, 04-rules.md, 01-brief.md or anywhere else. Never write a learned business fact without a yes.
- Routine progress notes do not need a yes. Update docs/status.md and its session log at the end of every session without asking. That is a record of what happened, not new knowledge.
- A decision is never routine. A new row in docs/decisions.md always needs the user's yes.
- Save only what the user said. Do not add guesses, do not fill in missing rows, and do not carry facts over from another project.
- One topic per file in docs/reference/, named for the topic, for example dc-wms.md. Add to an existing file before creating a new one.
- Put the date and "stated by the user" beside each fact.
- Before writing a query or a rule, check docs/reference/ first. If the fact you need is not there, ask the user. Do not assume.
- If the user says no, do not save it and do not ask again for that fact in the same session.

## Task completion

When a task is finished, report:

1. What was implemented.
2. Files modified.
3. Validation performed and results. Say plainly what was run and what was only read.
4. Known limitations.
5. Remaining work, if any.

Then update docs/status.md (what works, what changed, what is next, anything blocked) and stop.
Do not automatically begin the next task.
```

**.github/copilot-instructions.md**
```
Before any work in this repository, read AGENTS.md, then docs/status.md and docs/decisions.md, then the docs AGENTS.md lists for the task at hand. Follow the rules and the agent execution guardrails in AGENTS.md at all times, including the limit of two attempts on the same issue. Users are supervisors and managers in a distribution center, so keep everything simple and in plain words.
```

**docs/decisions.md**
```
# Decisions

A row here is locked. To change one, add a new row that names the row it replaces and says why.

| # | Date | Decision | Why | Replaces |
|---|---|---|---|---|
| 1 | | | | |

## Waiting on other people
1. <Input>. Asked on <date>. Blocks <phase>.
```

**docs/status.md**
```
# Status

Last updated: <date>

## Where things stand
- Project folder created. No build work yet.

## Next step
1. Fill in docs/01-brief.md. Owner: <name>.

## Blocked
- Nothing yet.

## Session log
- <date>: project folder created.
```

**docs/06-test-plan.md**: a title and one empty table with the columns #, Level, Rule or screen, Steps, Expected, Result.

**All other docs files**: a title, one line saying what the file is for (taken from the tree in Step 3), and the headings a reader would expect. Leave the content as placeholders.

**README.md**: project name, one line on what it is, owner, and "Start with AGENTS.md".

**.gitignore**: `node_modules/`, `dist/`, `.env`, `*.local`, `__pycache__/`, `.venv/`, `.vs/`, `bin/`, `obj/`, `*.pbix.bak`, `.DS_Store`, `Thumbs.db`.

## Step 6: report back

End with a short summary, in this order:

1. The folder tree that now exists.
2. Files created, and files that were already there and left alone.
3. Anything found in the wrong place, with the suggested new home.
4. One next action: fill in `docs/01-brief.md`.

## Rules for this skill

- Create structure only. Do not write app code, SQL or report logic here.
- Create docs/reference/ empty. Do not pre-fill it with any DC, WMS, table or business facts.
- Same folder names in every project. Do not rename them or add new top-level folders without asking.
- One project, one folder. Docs live beside the code, not in chat.
- Plain words. No corporate jargon.
