# 06 Test plan

"It ran without an error" is never a pass. The person who runs a test pastes the result. Result is Pass, Fail or Not run, with the date and who ran it.

The rule tests below follow the guessed rules in `04-rules.md`. When a rule is confirmed or replaced, its tests change in the same session.

## Summary

| Level | What it proves | Tests | Status |
|---|---|---|---|
| 1 Structure | Everything exists | 1 | Not run |
| 2 Rules | Each rule holds, allowed and blocked | 20 | Not run |
| 3 Data | The numbers match the trusted report | 5 to add | Not run |
| 4 Connection | The app reaches the data | 3 | Not run |
| 5 Roles | Each role sees and changes only what it should | 5 | Not run |
| 6 Acceptance | Real users can do the job | 3 | Not run |

## Level 1: Structure

| # | Steps | Expected | Result |
|---|---|---|---|
| S1 | Count the screens in the app, then the objects per schema once the database exists | 3 screens. Database counts added when `03-data.md` is locked | Not run |

## Level 2: Rules

| # | Rule tested | Kind (Allowed or Blocked) | Steps | Expected, with exact wording | Result |
|---|---|---|---|---|---|
| R1a | R1 | Allowed | A Submitter submits an initiative | Saved, status Identified | Not run |
| R1b | R1 | Blocked | Submit with no name or no DC | Refused: "Add a name and a DC first." | Not run |
| R2a | R2 | Allowed | OpEx analyst sets the baseline | Saved, status Baseline set | Not run |
| R2b | R2 | Blocked | Submitter tries to set the baseline | Refused: "Only an OpEx analyst can change this." | Not run |
| R3a | R3 | Allowed | Finance validator signs off after OpEx | Saved, status Validated | Not run |
| R3b | R3 | Blocked | OpEx analyst tries the Finance sign-off | Refused: "Only Finance can validate the value." | Not run |
| R4a | R4 | Allowed | Change the baseline before Implemented | Saved, history row written | Not run |
| R4b | R4 | Blocked | Change the baseline after Implemented | Refused: "The baseline is locked once the improvement is implemented." | Not run |
| R5a | R5 | Allowed | Mark Implemented with owner, date and one DC | Saved, status Implemented | Not run |
| R5b | R5 | Blocked | Mark Implemented with no DC | Refused: "Add an owner, an implementation date and at least one DC first." | Not run |
| R6a | R6 | Allowed | Mark Implemented with a baseline set | Saved | Not run |
| R6b | R6 | Blocked | Mark Implemented with no baseline | Refused: "Set the baseline before marking this implemented." | Not run |
| R7a | R7 | Allowed | OpEx sign-off 4 full weeks after implementation | Saved | Not run |
| R7b | R7 | Blocked | OpEx sign-off 3 weeks after implementation | Refused: "Results need 4 full weeks after implementation before they can be validated." | Not run |
| R8a | R8 | Allowed | Finance signs off after OpEx has | Saved | Not run |
| R8b | R8 | Blocked | Finance signs off before OpEx | Refused: "OpEx must confirm the results before Finance can validate." | Not run |
| R9a | R9 | Allowed | An analyst signs off an initiative someone else submitted | Saved | Not run |
| R9b | R9 | Blocked | An analyst signs off their own initiative | Refused: "You cannot validate an initiative you submitted." | Not run |
| R10a | R10 | Allowed | App admin reopens a validated initiative with a reason | Reopened, history row written | Not run |
| R10b | R10 | Blocked | OpEx analyst changes a validated initiative | Refused: "This initiative is validated and locked." | Not run |

### Rules not yet covered by a test
- R11, status order. Tests added once the status list is confirmed.
- F8, week ending Saturday. Covered in level 3 with a partial-week record.

## Level 3: Data

At least five real records, one of them awkward (a partial week or a DC that joined the rollout late).

| # | Record ID | Value in the app | Value in the trusted report | Result |
|---|---|---|---|---|
| D1 to D5 | To pick once the Snowflake source is confirmed | | | Not run |

## Match to the mock-up

Reference: none approved yet (decision 8). `prototype/process-reference.png` is the reference for the step names and order only.

| Screen | In the mock-up | In the app today | Match (Yes, Close, Partly, No) |
|---|---|---|---|
| Initiatives | No mock-up yet | Not built | No |
| New initiative | No mock-up yet | Not built | No |
| Initiative | No mock-up yet | Not built | No |

Summary: 0 of 3 matching.

## Level 4: Connection

| # | Steps | Expected | Result |
|---|---|---|---|
| C1 | From the app, read the initiatives view on the Initiatives screen | Rows from the store show in the app | Not run |
| C2 | From the app, submit one initiative named "TEST example.com", then run the clean-up | The write lands and the clean-up leaves nothing | Not run |
| C3 | From the app, read one week of labor hours for one DC from the Snowflake view | The value matches Snowflake | Not run |

## Level 5: Roles

One real account per role. Test what each role can do and what it must not be able to do.

| # | Role | Steps | Expected | Result |
|---|---|---|---|---|
| A1 | Submitter | Submit, then try to edit the baseline | Submit works, baseline is read only | Not run |
| A2 | Leader | Open the list and an initiative | Sees everything, changes nothing | Not run |
| A3 | OpEx analyst | Set baseline, estimate, rollout. Try the Finance sign-off | First three work, Finance sign-off refused | Not run |
| A4 | Finance validator | Give the Finance sign-off. Try to edit the baseline | Sign-off works, baseline refused | Not run |
| A5 | App admin | Reopen a validated initiative | Works, reason required | Not run |

## Level 6: Acceptance

| # | User | Task from the brief | Done without help? | Where they hesitated |
|---|---|---|---|---|
| U1 | A DC manager | Submit an initiative | | |
| U2 | An OpEx analyst | Record the rollout | | |
| U3 | A Finance partner | Validate the benefit | | |
