# Continuous Improvement App: instructions for the coding agent

Read this file first, every session. Then read the files in `docs/` in number order before writing any code.

## What this is
An app that tracks improvement initiatives across the distribution centers, from the first idea to savings that OpEx and Finance have confirmed. DC leaders submit and follow initiatives, OpEx analysts manage them, and Finance validates the value.

## Rules
1. `docs/` is the source of truth. If code and docs disagree, stop and ask.
2. Never reopen an item in `docs/decisions.md`. If a locked decision blocks you, stop and ask.
3. Work on one phase from `docs/05-build-plan.md` at a time. Do not start the next phase until the "done" test passes.
4. Never hand-edit generated files. The platform CLI owns them.
5. Code layout: `src/domain` (types and fixed lists), `src/logic` (rules as plain functions with tests), `src/data` (one data interface and its implementations), `src/screens` (one file per route), `src/components` (shared pieces). Screens never contain rule math and never call a connector directly.
6. `prototype/process-reference.png` is the approved seven-step process. It is the reference for the flow and the step names. There is no screen mock-up yet (decision 8). Once one is approved it goes in `prototype/` and becomes the only reference for how the app looks. Never edit anything in `prototype/`.
7. A screen is not finished until it has been put side by side with the approved mock-up and the differences are written in the match table in `docs/06-test-plan.md`.
8. If the same fix fails twice, stop, write what you tried in `docs/status.md`, and ask.
9. Keep it simple. No extra screens, settings or options beyond `docs/02-screens.md`.
10. No em dashes in any text the user sees.
11. Never commit a password, key or secret. Server and database names are internal: the repo stays private.
12. Weekly numbers use the Sunday to Saturday week and always carry a week-ending (Saturday) date.
13. Anything marked GUESS in the docs is not confirmed. Do not build on a guess that blocks the current phase. Ask the owner.

## End of every session
Update `docs/status.md`: what works, what changed, what is next, anything blocked.
