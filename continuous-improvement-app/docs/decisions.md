# Decisions

A row here is locked. To change one, add a new row that names the row it replaces and says why.

| # | Date | Decision | Why | Replaces |
|---|---|---|---|---|
| 1 | 2026-12-14 | The app is named Continuous Improvement App. Project folder: `continuous-improvement-app` | Stated by the owner | |
| 2 | 2026-12-14 | The seven-step process in `prototype/process-reference.png` is the approved process and the reference for step names and order | Shared by the owner as the starting point | |
| 3 | 2026-12-14 | What the app saves goes in a transactional SQL database, with every write through a stored procedure | Default chosen by the agent. Records lock, history is needed, roles differ, Power BI reports on it. Hard to reverse after Phase 3, easy before | |
| 4 | 2026-12-14 | Measured numbers come from Snowflake views. The app does no math across sources | Default chosen by the agent. The data already lives there. Easy to reverse: fallback is a weekly load into the SQL database | |
| 5 | 2026-12-14 | Version 1 measures one benefit type: labor hours saved | Default chosen by the agent. Proves step 5 on one measure first. Easy to reverse before Phase 2 | |
| 6 | 2026-12-14 | Step 7 (sustain and replicate) is a Power BI page over the reporting views, not an app screen | Default chosen by the agent. Monitoring is reporting, and it keeps the app to three screens. Easy to reverse | |
| 7 | 2026-12-14 | Built as a Power Apps code app | Default chosen by the agent. Works with a SQL store and stored procedures. Medium to reverse. Depends on Premium licences for end users (input 1) | |
| 8 | 2026-12-14 | A screen mock-up is made and approved before Phase 4. Until then the three screens in `02-screens.md` are guesses | Default chosen by the agent. Building screens with no approved picture is what causes rebuilds. Easy to reverse | |
| 9 | 2026-12-14 | Four roles: Submitter and Leader (one users group), OpEx analyst, Finance validator, App admin | Default chosen by the agent, from steps 1, 4 and 6. Easy to reverse before groups are requested | |
| 10 | 2026-12-14 | Start from the visuals. The screen mock-up comes first, and the tables in `03-data.md` are worked out from the fields on the approved screens. Mock-up v1 is the Design canvas "Continuous Improvement App mock-up", source copy in `prototype/mockup-v1.dc.html` | Stated by the owner | 8 |
| 11 | 2026-12-14 | The design reference for how the app looks is the SAGE app demo, kept at `prototype/design-reference-sage-app-demo.html`. The mock-up uses that demo's own stylesheet. Mock-up v2 is `prototype/continuous-improvement-mockup.html` | Stated by the owner | The look in 10 |
| 12 | 2026-12-14 | Three stages shown to users: Opportunity, In Progress, Implemented, plus Cancelled | Stated by the owner ("the simpler the better") | The seven-step status |
| 13 | 2026-12-14 | Initiative ID is CI-00001: one running number for the whole network, no DC in the ID | Stated by the owner (option 4) | |
| 14 | 2026-12-14 | Create form asks, in order: applicable locations (DC or network-wide) first, name, department (Receiving, Transportation, Shipping, Production, with Selection and Stocking under Production), owner, target date, priority, effort, problem, improvement, impact areas, expected outcome | Stated by the owner across the mock-up review | |
| 15 | 2026-12-14 | The app only manages the workflow: Opportunity, In Progress, Implemented, or Cancelled. No baseline, estimate, measured results, Finance validation or sustain tracking in the app | Stated by the owner ("we don't need the detail, all we need is to manage the workflow") | 4, 5, 6 and the Finance role in 9 |
| 16 | 2026-12-14 | Three dates are recorded automatically by the workflow: submitted on create, started on the move to In Progress, completed on the move to Implemented. Target completion date is typed on the form | Default chosen by the agent, from the owner's ask to capture submitted, start and completion dates. Easy to reverse | |
| 17 | 2026-12-14 | No roles. Everyone who can open the app can create an initiative, move it to the next stage and cancel it | Stated by the owner ("I don't think we need a role") | 9 |
| 18 | 2026-12-14 | Site is the word for where an initiative applies (not location). Category is a pick-any list: Safety, Quality, Delivery, Cost, Inventory, People. All initiatives has a Table view and a Board view | Stated by the owner | |
| 19 | 2026-12-14 | After an initiative is submitted the app tracks what happens to it: start, put on hold (reason required), resume, mark implemented, cancel (reason required), and free-text updates at any time. Every one of these is kept in an activity log on the initiative with the date and the person. On Hold is a fifth status | Stated by the owner as the gap ("there is no way to do anything after the request is submitted"). The exact set of moves is a default chosen by the agent, easy to reverse | The timeline in 16 |
| 20 | 2026-12-14 | Activity history: every change keeps its timestamp (date and time) and the identity of the person who made it | Stated by the owner as a requirement | |
| 21 | 2026-12-14 | The time and the person come from the system and the sign-in, never typed. History entries cannot be edited or deleted, by anyone | Default chosen by the agent, as what "preserve" has to mean. Hard to reverse once real history exists | |
| 22 | 2026-12-14 | Initiative ownership (priority High): owners are picked by searching the enterprise user directory (Office 365). An initiative can have more than one owner | Stated by the owner | The single owner dropdown in 14 |
| 23 | 2026-12-14 | Attachments (priority Medium): real document and image uploads, on the create form and on the initiative afterwards | Stated by the owner. Earlier left out of version 1 by the agent | Attachments under "Out of scope" in 01-brief |
| 24 | 2026-12-14 | Applicable sites: an initiative applies to network-wide, or to one or more selected sites | Stated by the owner | The single site choice in 14 |
| 25 | 2026-12-14 | One set of words across the app. Actions and the status each one leads to: Create Initiative gives Opportunity, Start Initiative gives In Progress, Put on Hold gives On Hold, Resume Initiative gives In Progress, Mark as Implemented gives Implemented, Cancel Initiative gives Cancelled | Stated by the owner (terminology table) | Button wording in 19 |
| 26 | 2026-12-14 | Put on Hold is only possible from In Progress, because Resume Initiative always returns to In Progress | Default chosen by the agent, to make the table hold. Easy to reverse | |

A decision the agent took by default says "Default chosen by the agent" in Why, and how hard it is to reverse.

## Waiting on other people (inputs, not decisions)
Facts held by someone else. Each names the phase it blocks. They never hold up work they do not block.
1. Do the DC users have Power Apps Premium, and who pays if not? Not asked yet. Blocks Phase 6, and can overturn decision 7, so ask first.
2. How are security groups requested and how long does it take? Not asked yet. Blocks Phase 5.
3. Is code apps switched on in the environment, and is there a production environment? Not asked yet. Blocks Phase 3.
4. Which Snowflake table holds weekly labor hours and volume by DC and department? Not asked yet. Blocks Phase 3.
5. Finance: who validates, where the labor rate comes from, and what "attributable" means. Not asked yet. Blocks Phase 2.
6. Where may the source code be hosted? Not asked yet. Blocks the first push.

## Still to decide, later
00. Where attachment files are stored, the size limit per file, and the allowed file types. Depends on the data store. Decide before Phase 3.
0. Data store. Decision 3 (SQL database) was made when the app measured and validated savings. With workflow only (decision 15) the app saves one simple record per initiative, so a lighter store with no premium licence may be enough. Decide before Phase 3.
1. Confirm or replace the guessed rules R1 to R11 in `04-rules.md`. Decide by Phase 2.
2. Schema names (lookup, core, ciapp, report proposed). Decide by Phase 3.
3. Which SQL product hosts the database, and who owns it. Decide by Phase 3.
4. Second owner for each security group. Decide by Phase 1.
