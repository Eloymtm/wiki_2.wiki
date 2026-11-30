# Team 3.3: Publications and Venues (VA2)

Team 3.3 (T03G03) works in the Publications and Venues value area (VA2). Our code goes into [`h.i`](https://github.com/FEUP-MEIC-DS-2026-27/h.i). Our Sprint 0 prototype is in [`Prototype-FollowVenues-Lists-T03G03`](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-FollowVenues-Lists-T03G03).

| Member | Git username | Role |
|---|---|---|
| Luís Martins | [Litone11](https://github.com/Litone11) | Scrum Master, developer |
| Guilherme Oliveira | [guilhermeao2005](https://github.com/guilhermeao2005) | Developer |
| Álvaro Pacheco | [alvarottsp10](https://github.com/alvarottsp10) | Developer |
| Henrique Gonçalves | [henriqueg05](https://github.com/henriqueg05) | Developer |

Team rules: every change goes through a branch and a pull request, and every pull request needs one approval from another member of the team.

---

# Sprint 0: Prototype

The prototype was built in [`Prototype-FollowVenues-Lists-T03G03`](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-FollowVenues-Lists-T03G03) (Go API, PostgreSQL, React, Docker), around two stories:

- [#142](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/142) *Follow a venue*
- [#143](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/143) *Create custom venue list*

The Scrum Master, Luís Martins (Litone11), set up the whole base of the prototype on 1 November, before the stories started: the PostgreSQL database, the Go API, the React frontend, Docker, the continuous integration and a README with the API contract and the tasks of each member. The backend and the frontend of each story were then split among the other members, following that contract. The Scrum Master also followed the progress of each member, kept the status of the tasks up to date in the README and merged every pull request of the prototype and of the integration into `h.i`.

| Work | Author | Date |
|---|---|---|
| Base of the prototype, 15 commits ([d980d08](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-FollowVenues-Lists-T03G03/commit/d980d08) to [efc25c9](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-FollowVenues-Lists-T03G03/commit/efc25c9)): database schema with mock venues and editions, Go API with the health and venues endpoints and their tests, Docker setup for the database and the API, React + TypeScript frontend with the venues page, navigation and tests, continuous integration on GitHub Actions, README with the setup and the API contract, and the task instructions for each member | Litone11 (Scrum Master) | 1 Nov |
| [Prototype #1](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-FollowVenues-Lists-T03G03/pull/1) Backend for #142 Follow a venue | guilhermeao2005 | 1 Nov (merged by Litone11) |
| [Prototype #2](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-FollowVenues-Lists-T03G03/pull/2) Backend for #143 Create custom venue list | guilhermeao2005 | 1 Nov (merged by Litone11) |
| [Prototype #3](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-FollowVenues-Lists-T03G03/pull/3) Frontend for #142 Follow a venue | alvarottsp10 | 3 Nov (merged by Litone11) |
| [Prototype #6](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-FollowVenues-Lists-T03G03/pull/6) Frontend for #143 Create custom venue list | henriqueg05 | 6 Nov (merged by Litone11) |
| [Prototype #4](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-FollowVenues-Lists-T03G03/pull/4), [#5](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-FollowVenues-Lists-T03G03/pull/5), [#7](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-FollowVenues-Lists-T03G03/pull/7) and [2bbeaef](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-FollowVenues-Lists-T03G03/commit/2bbeaef) Team members, tasks and their status in the README | Litone11 (Scrum Master) | 2 to 6 Nov |
| [h.i #431](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/431) Follow venues and manage custom venue lists (#142, #143) | henriqueg05 | 13 Nov (merged by Litone11) |

We then moved the feature into `h.i` with [#431](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/431). Instead of a new service, it extends the `services/venue-lists` Go service that team 3.2 created for [#210](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/210) ([#344](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/344)). It adds the follow endpoints and list renaming to that service, allows `PATCH`, `PUT` and `DELETE` in CORS, makes the venue optional when a list is created, and adds tests to VA2. Before the merge, the branch was updated with `main`, and the VA2 typecheck, tests and build and the Go tests were run.

## Sprint Review

| Story | Assigned to | Points | Result |
|---|---|---|---|
| [#142](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/142) Follow a venue | Whole team | 8 | Done. Prototype #1 and #3, in `h.i` through #431 |
| [#143](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/143) Create custom venue list | Whole team | 5 | Done. Prototype #2 and #6, in `h.i` through #431 |

**13 of 13 points are Done.** Both stories were built twice: first from scratch in the prototype (Go API, PostgreSQL table and React frontend), and then again inside `h.i`, on top of the venue-lists service of team 3.2.

On 14 November all six acceptance scenarios of #142 and #143 were tested by hand in `h.i` (database, venues and venue-lists services in Docker, with the seed data), and all of them passed.

Known issues that are left (technical debt):

- The "Unfollow" confirmation dialog does not close with Escape, and the focus is not kept inside the dialog or returned to the "Following" button.
- The "Following" and "Rename" buttons do not include the name of the venue or list in their accessible name.

## Sprint Retrospective

### What went well

- The base of the prototype (database, API, frontend, Docker, continuous integration and API contract), set up by the Scrum Master, was ready before the stories started, so each member could work on their own part in parallel.
- Both stories were finished in the prototype and then moved into `h.i`, where they reuse the venue-lists service of team 3.2 instead of a second service.

### What to improve

- The way of working (how stories are chosen, and how branches, reviews and merges into the shared repository work) should have been made clear earlier, with the teachers and the other teams.

### Impediments

- At the start it was not clear how stories were assigned to the teams, or how to merge into the shared repository when the teams work at different speeds.

### Action points (verifiable)

| Action | Owner | Check |
|---|---|---|
| Every pull request of the team is approved by another member before it is merged | Scrum Master | 0 pull requests of Sprint 1 stories merged without an approval |
| Every story of the team has an estimate and an assignee on the board | Scrum Master | No Sprint 1 story of the team without an estimate or an assignee |

## Happiness Meter

Scale: 😀 happy, 😐 neutral, ☹️ sad.

| Member | Git username | Sprint 0 |
|---|---|---|
| Luís Martins | Litone11 | 😀 |
| Guilherme Oliveira | guilhermeao2005 | 😀 |
| Álvaro Pacheco | alvarottsp10 | 😀 |
| Henrique Gonçalves | henriqueg05 | 😀 |

---

# Sprint 1: Publications and Venues

> Sprint 1 ran **3 to 16 November 2026** (Iteration field of the Scrum board).

## Sprint Planning

At Planning Two we chose nine Publications and Venues stories from the board (30 points). We could only choose stories that already existed on the board. We picked stories close to the venues work of Sprint 0 and stories of the writing assistant, and kept about the same number of points per member.

| Story | Assigned to | Points |
|---|---|---|
| [#522](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/522) Compare metrics and deadlines of two venues | Litone11 | 3 |
| [#507](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/507) AI abstract and keywords generator for draft | Litone11 | 3 |
| [#222](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/222) Accept AI Style Suggestion | Litone11 | 2 |
| [#524](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/524) Suggest alternative venues with similar scope | alvarottsp10 | 5 |
| [#509](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/509) Auto-classify unclassified venue genres | guilhermeao2005 | 5 |
| [#223](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/223) Decline AI Style Suggestion | guilhermeao2005 | 2 |
| [#506](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/506) AI academic writing style and clarity check | henriqueg05 | 5 |
| [#527](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/527) Filter deadlines calendar by followed venues or custom lists | henriqueg05 | 3 |
| [#529](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/529) Color-code deadline types on the calendar | henriqueg05 | 2 |

## Sprint Review

Result of the sprint, from the Scrum board and GitHub on 23 November 2026:

| Story | Points | Result |
|---|---|---|
| [#522](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/522) Compare metrics and deadlines of two venues | 3 | Done. Pull request [#543](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/543) (Litone11), merged on 14 Nov, approved by alvarottsp10 |
| [#507](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/507) AI abstract and keywords generator for draft | 3 | Done. Pull request [#545](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/545) (Litone11), merged on 14 Nov, approved by alvarottsp10 |
| [#524](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/524) Suggest alternative venues with similar scope | 5 | Done. Pull request [#542](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/542) (alvarottsp10), merged on 14 Nov, approved by Litone11 |
| [#509](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/509) Auto-classify unclassified venue genres | 5 | Done. Pull request [#552](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/552) (guilhermeao2005), merged on 15 Nov. Litone11 asked for changes first and then approved it |
| [#506](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/506) AI academic writing style and clarity check | 5 | Done. Pull request [#556](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/556) (henriqueg05), merged on 16 Nov. Litone11 asked for changes first and then approved it |
| [#222](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/222) Accept AI Style Suggestion | 2 | Done. Pull request [#560](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/560) (Litone11), merged on 16 Nov, approved by guilhermeao2005 |
| [#223](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/223) Decline AI Style Suggestion | 2 | Done. Pull request [#561](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/561) (guilhermeao2005), merged on 16 Nov, approved by Litone11 |
| [#527](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/527) Filter deadlines calendar by followed venues or custom lists | 3 | Carried over to Sprint 2. It depended on Team 3.5's deadlines calendar, which reached `main` on 18 November. [#643](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/643) |
| [#529](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/529) Color-code deadline types on the calendar | 2 | Carried over to Sprint 2 because it depended on the same calendar. |

**25 of 30 points are Done.** By member: Litone11 8, guilhermeao2005 7, alvarottsp10 5, henriqueg05 5 (plus 5 in Sprint 2 with #527 and #529).

Decision: #507 and #506 use a new Go service, `services/writing-assistant`, with a local Ollama model (`llama3.2`). The existing chatbot service belongs to VA3 and only answers questions about projects and grants. #222 and #223 build on the style check of #506 and were merged after it.

Known issues that are left (technical debt):

- #522: the quartile and the acceptance rate always show "N/A". Journals, the only venues with a quartile, are not in the venues list, and the venues API has no acceptance rate.
- #509: any error while reading a call for papers is treated as temporary. A venue with a dead link and no tracks is therefore never classified and never sent to manual review. If the first track is longer than 1500 characters, the prompt is sent without tracks.

## Sprint Retrospective

### What went well

- Every story that was merged went through a pull request with an approval from another member of the team (7 of 7).
- Reviews found real problems: in #552 and #556 changes were asked for and fixed before the merge.
- Every member finished at least one story, and the points were close between members (5 to 8 each).
- #506, #222 and #223 change the same part of the writing assistant. They were done one after the other to avoid conflicts.

### What to improve

- Most of the work was merged in the last three days of the sprint (14 to 16 November).
- We took #527 and #529 without checking that the calendar they need (team 3.5) would be ready in time.

### Impediments

- #527 and #529 depended on the deadlines calendar of team 3.5, which only reached `main` on 18 November, after the end of the sprint.
- #522 depends on data that the venues API (another team) does not have yet: the quartile of journals and the acceptance rate.

### Action points (verifiable)

Each action will be checked at the next retrospective (end of Sprint 2).

| Action | Owner | Check |
|---|---|---|
| Every pull request of the team is approved by another member before it is merged | Scrum Master | 0 team pull requests merged without an approval in Sprint 2 |
| Each member reviews at least one pull request of the team | Whole team | Each of the 4 members has at least 1 review on a team pull request in Sprint 2 |
| Before a story is taken, check whether it depends on the work of another team and talk to that team in the first week | Scrum Master, at Sprint Planning | Every Sprint 2 story with a dependency has it written in the issue |
| Open the pull request of each story at least three days before the end of the sprint | Whole team | Each Sprint 2 story has a pull request opened by 27 November |
| Every story has an estimate, an assignee and the current iteration on the board | Scrum Master | All Sprint 2 stories of the team show estimate, assignee and "Sprint 2" on the board |

## Happiness Meter

Scale: 😀 happy, 😐 neutral, ☹️ sad.

| Member | Git username | Sprint 1 |
|---|---|---|
| Luís Martins | Litone11 | 😀 |
| Guilherme Oliveira | guilhermeao2005 | 😀 |
| Álvaro Pacheco | alvarottsp10 | 😀 |
| Henrique Gonçalves | henriqueg05 | 😀 |

# Sprint 2: Publications and Venues

## Sprint 2 progress

Both carry-over pull requests merged on 25 November 2026. Calendar filtering now supports followed venues and custom lists, and deadline types have distinct colours, a legend, and a fallback badge. [Calendar filters #845](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/845) · [Deadline colours #844](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/844)

The remaining Sprint 2 backlog, review, retrospective, and Happiness Meter are pending team input.
