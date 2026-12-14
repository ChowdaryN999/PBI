# 01 Brief

Mark anything guessed, or taken from a mock-up without the owner saying it, as GUESS.

## Problem
Improvement work across the DCs is not tracked in one place from idea to confirmed savings. Baselines are not always captured before a change, so the benefit is hard to prove afterward. Good ideas at one DC do not reliably reach the others. (GUESS: worded from the seven-step process. Owner to confirm.)

## Users

Every role gets a row. The last three columns are filled in before Phase 1, not at go-live.

| Role | What they do | Security group | Group owner | Requested on |
|---|---|---|---|---|
| Submitter (DC supervisor, manager) | Submits an initiative, follows its status | CIApp-Users (GUESS name) | Sudheer Nalamothu, second owner OPEN | Not yet |
| Leader (director, read only) | Sees all initiatives and results | CIApp-Users, no extra group. Reading is what every user can do | Same | Not yet |
| OpEx analyst | Sets baseline and estimate, records the rollout, confirms results | CIApp-OpEx (GUESS name) | Sudheer Nalamothu, second owner OPEN | Not yet |
| Finance validator | Confirms the dollar value | CIApp-Finance (GUESS name) | OPEN, two owners from Finance | Not yet |
| App admin | Keeps pick lists, reopens a locked record | CIApp-Admins (GUESS name) | Sudheer Nalamothu, second owner OPEN | Not yet |

## What the app does
1. Submit an improvement initiative, with its baseline and expected value.
2. Record the rollout: owner, dates and which DCs take part.
3. Compare results after rollout with the baseline, and have OpEx and Finance validate the benefit.

## How we know it worked
Every initiative marked Validated has a baseline dated before its implementation date and a sign-off from both OpEx and Finance. (GUESS. Owner to confirm or give a target, such as number of initiatives tracked in the first quarter.)

## Out of scope for version 1
- More than one benefit type. Version 1 measures labor hours only (decision 5).
- Sustain and replicate screens. Step 7 is a Power BI page over the app's data (decision 6).
- Finding opportunities automatically from operational data. In version 1 a person submits them.
- Email or Teams notifications.
- Attachments.
- Capital spend and cost-to-implement tracking.
