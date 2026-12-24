# Working on an app that already exists

Use this when the owner comes back to an app, hands over one this chat has never seen, or asks for a change to one that works.

**In this file**

- Find out where it stands
- Make the change
- Check that nothing else broke
- Leave it ready for next time

## Find out where it stands

Do this before proposing anything. Read, do not change. Do not rely on memory of an earlier chat: another person or tool may have worked on it since.

| Question | Where the answer is |
|---|---|
| What is it for, and what is next | `AGENTS.md`, then `docs/status.md`. If they are missing, say so |
| What has already been decided | `docs/decisions.md` |
| Which shortcuts does it have, and where do they push | `scripts` in the root `package.json` |
| Is any work not saved | `git status`, then `git log -5 --oneline` |
| When was it last pushed | `deployedAt` in `rayfin/.deployments.json` |
| Which parts are switched on | `rayfin/rayfin.yml` |
| Which functions does it have | `packages/functions/src/function_app.ts` |
| What are its screens | `packages/frontend/src/App.tsx` and the app's folder beside it |
| What depends on what | `docs/dependency-map.md`, `docs/database-map.md` |
| Does the database match the code | Ask the owner before reading the database. Then list its tables, views and procedures, and compare them with what the functions call |

When the files are out of reach, as with a work laptop, ask for one zip of the current files. The command is in SKILL.md under "zip my files".

Then tell the owner in a few lines: what the app does, what is live, what is not saved or not pushed, and anything that does not match. When the docs and the code disagree, the code shows what is running. Ask which one is right before changing either.

If there are no docs, write `AGENTS.md` and `docs/status.md` from what was found, and mark each guess as a guess. Use the companion architecture skill's blank files if there is one. If not, `references/planning.md` says what goes in each.

## Make the change

1. Say in one line what will change, and list what it touches: screens, functions, procedures, tables. Use the dependency map.
2. Make sure there is a way back: a commit, or a zip of the current files.
3. Change only what was asked. List other problems separately. Do not fix them in the same change.
4. Pick the smallest route:

| What changes | Route |
|---|---|
| Wording, color or layout | Screen files, `check`, `ship` |
| A new screen | Screens first and a yes from the owner, then its data, then `check` and `ship` |
| New data on a screen | Database first, then the function, then the screen |
| A table or procedure in use | `references/database-changes.md` |
| Rows only, such as a new record | One SQL script. No push |
| Sign-in or settings in `rayfin.yml` | A full push, tested in a private window |

5. Update the maps and `docs/status.md` in the same change.

## Check that nothing else broke

After the push, in the live app:

1. The thing that changed works.
2. Everything the dependency map lists beside it still works.
3. Always: sign-in works and the first screen loads.
4. Then only what this app has:

| If the app | Check |
|---|---|
| Saves anything | One save is still there after a refresh |
| Opens links or files | One of each kind opens |
| Has roles | A person in each role sees what they should, and is refused what they should not |
| Calls another system | One call works, and a failed call shows a clear message |
| Has search or filters | One search finds a record known to be there |
| Sends emails or runs on a schedule | One run arrives, sent only to the owner |

Put any fault found this way in the project's test plan, so it is checked again next time.

If something broke, go back first and look for the cause after. Put the earlier files back, then `check` and `ship`. A database change has its own way back, in `references/database-changes.md`.

## Leave it ready for next time

Before stopping, update `docs/status.md`: what works, what changed, what is not pushed or not tested, and the one next step. Then commit. The next chat starts from that file, not from this conversation.
