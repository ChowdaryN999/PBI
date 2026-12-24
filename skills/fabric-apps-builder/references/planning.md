# Planning an app without a companion skill

Use this only where there is no companion architecture skill and the project has no convention of its own. It is the minimum, on purpose. A project's own way always comes first: if it already keeps decisions in another file, use that file.

**In this file**

- Check the mock-up
- List the data
- Write down the minimum
- Build rules
- Test before others use it

## Check the mock-up

Open it in a browser and use it. Reading the code is not enough. Work on a copy.

1. Open every screen and press every button.
2. Compare each count with the list it opens.
3. Fill each form the wrong way: blank, twice, past dates, out of order.
4. Look at it at desktop, tablet and phone width.
5. Report errors first, then what the owner must decide, then better ways. Change nothing without a yes.

## List the data

Trace every value that changes to where it comes from, and get a yes before creating anything:

| Kind | Meaning |
|---|---|
| Read | Comes from another system. Name that system only when the owner confirms it |
| Saved | A person enters it in the app |
| Calculated | Worked out from the others. Do not store it without a reason |
| Pick list | A fixed set of choices |

For each set, write down what one row stands for, the fields, how fresh it must be, and which screen uses it.

## Write down the minimum

| File | What goes in it |
|---|---|
| `AGENTS.md` | What the app is, who uses it, its shortcuts, and any rule special to it |
| `docs/data.md` | The data list above, and each rule with its exact wording |
| `docs/decisions.md` | Date, what was decided, why |
| `docs/status.md` | What works, what is not pushed or tested, the one next step |
| `sql/` | Numbered scripts, only when the app has a database |

Four short files are enough. The maps in `references/maps.md` come later, and only if they apply. If a project already has numbered docs, use its numbers and names, here and wherever this skill names a file under `docs/`.

## Build rules

- One app, one folder, one git history. The repository stays private.
- Each rule lives in one place. When the database protects a rule, the screen shows the database's wording.
- The screens never hold passwords, keys or SQL.
- Follow the naming the project already uses. In a new database, name a procedure for its action and its subject, and never `sp_`, `V2` or `Final`.
- Change only what was asked, and add no library without a yes.
- If the same fix fails twice, stop and write down what was tried.
- Do not reopen a decision that is written down. Ask the owner if it is in the way.

## Test before others use it

- Every rule has two tests: one where it lets the action through, and one where it refuses.
- Compare a few real records with a source people already trust.
- One real person in each role tries it in the deployed app.
- Write down what was tested, where, and the result. "It ran without an error" is not a pass.
