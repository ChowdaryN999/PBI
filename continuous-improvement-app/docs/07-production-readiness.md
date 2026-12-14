# 07 Production readiness

What has to be true before real users get the app. Started in Phase 0, because most of it is owned by other people and takes weeks. Status of every line: Not started, Requested, or Done.

## 1. Security groups

One set of groups controls who can open the app, what the app lets them do, and what the data store lets them do. A person's access changes by changing group membership and nothing else.

| # | Group | Who is in it | What it controls | Owners (two) | Status |
|---|---|---|---|---|---|
| 1 | CIApp-Users | Everyone allowed to use the app. Covers Submitter and Leader | App sharing, licences, reading and submitting | Sudheer Nalamothu, second OPEN | Not started |
| 2 | CIApp-OpEx | OpEx analysts | Baseline, estimate, rollout, OpEx sign-off | Sudheer Nalamothu, second OPEN | Not started |
| 3 | CIApp-Finance | Finance validators | Finance sign-off | OPEN, two from Finance | Not started |
| 4 | CIApp-Admins | App admins | Pick lists, reopening a locked record | Sudheer Nalamothu, second OPEN | Not started |
| 5 | CIApp-ReportReaders | People who see the Power BI pages | Reporting views | Sudheer Nalamothu, second OPEN | Not started |

Group names are a proposal and follow whatever naming the group request process requires.

Rules:
- Every role in `01-brief.md` has a group here, or a written reason it needs none.
- Plain security groups. Check the group type against what the app's connector supports before asking for them.
- Two owners per group. One group, one purpose. Do not reuse a team's existing group.
- Group IDs are stored as settings in the lookup data, never typed into code.

## 2. One-time wiring per group

| Where | What gets set | Status |
|---|---|---|
| App sharing | The app is shared with the users group | Not started |
| Licences | Assigned to the users group | Not started |
| Data store | Each group mapped to its role. Nobody is granted the stored tables directly | Not started |
| Group IDs | Stored in the lookup data | Not started |
| Reports | Shared with the report readers group | Not started |

After this, adding a person is one step: put them in the right group.

## 3. Assigning users

| Step | Who |
|---|---|
| List the people for each group, pilot group first | Sudheer |
| Request the groups, and learn the lead time | Sudheer |
| Add members | Group owners |
| Joiners, movers, leavers | Group owners |
| Review membership every quarter | Group owners |

## 4. To prove before relying on it
1. The app can read a group's members.
2. The data store accepts the groups and the roles work when a member signs in.
3. Whether each person reaches the data store as themselves, or through one shared sign-in.

## 5. The rest of readiness

| Area | What is needed | Blocks | Status |
|---|---|---|---|
| Licences | Count, and who pays | Pilot | Not started |
| Environments | A production environment with the feature switched on | Pilot | Not started |
| Production data store | Built from the same numbered scripts. A written way to move a change from development to production | Pilot | Not started |
| Backup and restore | Confirmed, and one restore tried | Pilot | Not started |
| Real reference data | Lists, links and group IDs replace the samples | Pilot | Not started |
| Code hosting | Approval for where the source lives | First push | Not started |
| App completeness | Match table at zero or accepted. Test levels 1 to 5 all Pass | Pilot | Not started |
| Support | Named owner and backup. Where users report a problem | Go-live | Not started |
| Cutover | Go or no-go list. How to roll back. What happens to the old tool | Go-live | Not started |
| Communication | Launch note, short how-to, who to contact | Go-live | Not started |

## 6. Start now
Send these in Phase 0. Each is one message and takes other people the longest.
1. How are security groups requested, and how long does it take?
2. Who switches on the platform feature, and is there a production environment?
3. Are the licences in place for the audience?
4. Where may the source code be hosted?
