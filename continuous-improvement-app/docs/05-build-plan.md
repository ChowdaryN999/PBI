# 05 Build plan

One phase at a time. A phase closes only when its "done" test passes.

| Phase | What happens | Done when | Tests that must pass | Status |
|---|---|---|---|---|
| 0 | Lock the plan. Docs 00 to 07 written, guesses confirmed, groups requested, environment checked, mock-up approved | Nothing open blocks Phase 1 | None | In progress |
| 1 | Shell: project runs, navigation across the three screens, sample data, roles switchable for testing | The app opens in each role | S1 | Not started |
| 2 | Rules as plain functions with tests | Every rule has an allowed and a blocked test passing | R-tests in level 2 | Not started |
| 3 | Data proof: database built from numbered scripts, the Initiatives screen reads one view and makes one write. Snowflake route proven or the fallback chosen | Real rows show, one write lands | S1 (database), C1, C2 | Not started |
| 4 | Screens, one at a time, each compared with the mock-up | Match table is Yes or accepted for every screen | Level 3, match table | Not started |
| 5 | Roles: real groups wired in, one real account per role | Each role sees and changes only what it should | Level 5 | Not started |
| 6 | Pilot with real users | The three main tasks are done without help | Level 6 | Not started |

Phases 3 and 5 depend on other people (admin settings, groups). Ask for those in Phase 0.
