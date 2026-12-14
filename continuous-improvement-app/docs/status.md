# Status

Last updated: 2026-12-14

## Where things stand
- Mock-up v2 is the reference for the screens: `prototype/continuous-improvement-mockup.html`. Open it in a browser. It runs on sample data and saves nothing.
- Screens in the mock-up: Overview, All initiatives (table and board), Create Initiative (three steps), and the initiative screen with its activity history.
- Decisions 1 to 26 are recorded in `decisions.md`. Decisions 10 onward came from reviewing the mock-up with the owner and replace much of the first plan.
- `02-screens.md`, `03-data.md`, `04-rules.md`, `06-test-plan.md` and `07-production-readiness.md` still describe the first guess (seven steps, roles, Finance validation, Snowflake). They are out of date and get rewritten from the approved mock-up.
- No code, no database yet. Environment not checked on the machine yet.
- Not in this repository: the SAGE app demo used as the style reference, and the reference screenshots. They stay on the owner's machine.

## Next step
1. Sudheer confirms the mock-up screens are right. The agent then lists every field shown, rewrites docs 02, 03 and 04 from it, and recommends the data store again (decision 3 is open again after decision 15).

## Blocked
- Data store choice, and where attachments are stored.
- Which time zone the activity history uses.
- Real site list and two-character codes, and the Office 365 directory connection.

## Session log
- 2026-12-14: Project named, folder created, docs 00 to 07 filled from the process screenshot, defaults recorded in decisions. Owner chose visuals first (decision 10). Mock-up v1 built.
- 2026-12-14: Mock-up reviewed with the owner over several rounds and rebuilt on the SAGE demo's stylesheet (decisions 11 to 14). Docs 02, 03 and 04 still describe the first guess and get rewritten from the approved mock-up.
- 2026-12-14: Mock-up taken through owner review to decisions 15 to 26: workflow only, no roles, On Hold with reasons, activity history with time and identity, owners from the directory, several sites, attachments, agreed wording. Pushed to GitHub.
