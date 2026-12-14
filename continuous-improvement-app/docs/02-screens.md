# 02 Screens

A screen that is not on this list does not get built. All three screens are GUESS until the owner approves a mock-up (decision 8).

| Route | Screen | Who sees it |
|---|---|---|
| `/` | Initiatives | Everyone |
| `/new` | New initiative | Everyone |
| `/initiative/:id` | Initiative | Everyone. What can be changed depends on role and status |

## Initiatives
- What is on it: one list of initiatives with name, DC, owner, status (the seven steps), expected value and validated value. Filters: DC and status only.
- Who sees it: everyone.
- Where each button goes: "New initiative" goes to `/new`. A row goes to `/initiative/:id`.
- What changes by role: nothing. Same list for all.

## New initiative
- What is on it: name, DC, what the improvement is, where the idea came from (operational data or DC idea). One page, no steps.
- Who sees it: everyone.
- Where each button goes: "Submit" saves and opens the new initiative. "Cancel" goes back to the list.
- What changes by role: nothing.

## Initiative
- What is on it: the seven steps shown as a progress line across the top, then one card per step that is reached: Opportunity, Baseline, Estimate, Rollout (owner, dates, DCs), Results (baseline against actual, by week ending), Validation (OpEx and Finance sign-off).
- Who sees it: everyone.
- Where each button goes: each card has one "Save" for the role that owns it. "Back" goes to the list.
- What changes by role: Submitter and Leader read only after submitting. OpEx analyst edits Baseline, Estimate, Rollout and the OpEx sign-off. Finance validator edits the Finance sign-off only. App admin can reopen a locked record.

## In the mock-up but not carried into the app
- Step 7, Sustain and replicate: shown as the last step on the progress line, but the monitoring itself is a Power BI page, not an app screen (decision 6).
