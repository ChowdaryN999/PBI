# 04 Rules

Every rule here has at least two tests in `06-test-plan.md`: one where the action is allowed and one where it is blocked.

When the app has a database with stored procedures, the procedure is the source of truth. The app's rule function mirrors it with the same wording.

## Fixed (stated by the owner)

Taken from the approved seven-step process (`prototype/process-reference.png`) and the house rules.

### The process
- F1. An opportunity comes from operational data or from a DC-submitted initiative.
- F2. The baseline (productivity, labor hours, costs or capacity) is captured before implementation.
- F3. The estimate covers the expected operational and financial benefit.
- F4. Implementation records the owner, the implementation dates and the participating DCs.
- F5. Results after implementation are compared with the baseline automatically.
- F6. OpEx and Finance both confirm the attributable business value.
- F7. Sustained performance is monitored, and improvements are considered for other DCs.

### Weeks
- F8. Weekly numbers use the Sunday to Saturday week and carry a week-ending (Saturday) date.

## Guesses to confirm or replace

### Who can do what
- GUESS R1: Any user can submit an initiative. A name and a DC are required. Message when missing: "Add a name and a DC first." Came from: assumption.
- GUESS R2: Only an OpEx analyst can set the baseline, the estimate and the rollout. Message when refused: "Only an OpEx analyst can change this." Came from: assumption.
- GUESS R3: Only a Finance validator can give the Finance sign-off. Message: "Only Finance can validate the value." Came from: step 6.

### Baseline and rollout
- GUESS R4: The baseline cannot be changed once the initiative is marked Implemented. Message: "The baseline is locked once the improvement is implemented." Came from: step 2.
- GUESS R5: An initiative cannot be marked Implemented without an owner, an implementation date and at least one DC. Message: "Add an owner, an implementation date and at least one DC first." Came from: step 4.
- GUESS R6: An initiative cannot be marked Implemented without a baseline. Message: "Set the baseline before marking this implemented." Came from: step 2.

### Validation
- GUESS R7: Results cannot be validated until 4 full weeks have passed since the implementation date. Message: "Results need 4 full weeks after implementation before they can be validated." Came from: assumption.
- GUESS R8: OpEx signs off first, then Finance. Message: "OpEx must confirm the results before Finance can validate." Came from: step 6.
- GUESS R9: A person cannot sign off an initiative they submitted. Message: "You cannot validate an initiative you submitted." Came from: assumption.
- GUESS R10: A validated initiative is locked. Only an App admin can reopen it, and must give a reason. Message: "This initiative is validated and locked." Came from: assumption.

### Status
- GUESS R11: Status follows the seven steps in order and cannot skip a step: Identified, Baseline set, Value estimated, Implemented, Measuring, Validated, Sustaining. An initiative can be Cancelled from any step before Validated. Came from: the process.

## Open choices
| # | Choice | Option A | Option B | Blocks phase |
|---|---|---|---|---|
| 1 | Benefit type measured in version 1 | Labor hours saved (default taken, decision 5) | Productivity (units per hour) | 2 |
| 2 | Weeks in a baseline | 8 weeks before implementation (default) | Analyst picks the weeks | 2 |
| 3 | What "attributable" means in step 6 | Finance enters the validated dollars by hand (default) | A formula both teams agree | 2 |
