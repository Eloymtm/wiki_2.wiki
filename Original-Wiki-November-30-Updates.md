# Original Wiki Updates · 30 November 2026

[Original Wiki index](Original-Wiki)

The original wiki branch added or changed the following five pages after commit 6ac2471. These are their original texts at f313e414. Use their current pages for updated guidance and navigation.

- [Team 3.1](#team-31)
- [Team 3.3](#team-33)
- [Happiness Meters](#happiness-meters)
- [Retrospectives](#retrospectives)
- [Publications API](#publications-api)

## Team 3.1

[Current page](Team-3.1)

<details>
<summary>Read the original page updated on 30 November</summary>

<!-- original:af8c451217f88b858ae94a7f56e73b4cc8189931 -->

# Team 3.1: Publications and Venues (VA2)

Team 3.1 (T03G01) works in the Publications and Venues value area (VA2). Our code goes into [`h.i`](https://github.com/FEUP-MEIC-DS-2026-27/h.i). Our Sprint 0 prototype is in [`Prototype-Journals-T03G01`](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01).

| Member | Git username | Role |
|---|---|---|
| Tomás Salgueiro | [Tomassalgueiro](https://github.com/Tomassalgueiro) | Scrum Master, developer |
| Carolina Almeida | [anacarol-rsa](https://github.com/anacarol-rsa) | Developer |
| Nuno Aguiar  | [Naga1101](https://github.com/naga1101) | Developer |
| Rúben Fonseca | [rubenf11](https://github.com/rubenf11) | Developer |

---

# Sprint 0: Prototype

The prototype was built in [`Prototype-Journals-T03G01`](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01) with the starting 3 stories: 

- [#131](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/131) View Journal List
- [#136](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/136) Filter Journals by quartile
- [#137](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/137) Latest publication of a Journal

| Work | Author | Date |
|---|---|---|
| Base of the prototype ([46b8485](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/commit/46b848512701035bfe46b5caf02b5e9b8f844628) and [bde6fa9](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/commit/bde6fa9df8f44a0d40c17a4b3e8da38cc07c2ad4):   | Tomás Salgueiro (Scrum Master) | 22 Oct |
| [#131](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/pull/1) Frontend for #131 | anacarol-rsa | 24 Oct |
| [#136](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/pull/2) Backend and Frontend for #136  | rubenf11 and Tomassalgueiro | 26 Oct |
| [#137](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/pull/3) Backend and Frontend for #137, latest publication of a journal | Naga1101 | 27 Oct |

This initial prototype was integrated into `h.i.` on the PR [#353](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/353). Instead of creating a new service, it was integrated into the already existing API.


## Sprint Review

| Story | Assigned to | Points | Status |
|---|---|---|---|
| [#131](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/131) View Journal List | anacarol-rsa and Naga1101 | - | Done |
| [#136](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/136) Filter Journals by Quartile | Whole team | - | Done |
| [#137](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/137) Latest publication of a Journal | Whole team | - | Done |

The three User Stories were implemented, first in the vertical prototype repository and then transferred, with the necessary changes, to the main repository, `h.i.`.

Known issues that are left (technical debt):

- The Journal list is purely mock, meaning that there are no real publications and therefore the latest publication of journal is not up-to-date.

## Sprint Retrospective

### What went well

- All the stories were completed successfully by all members of the group and then further implemented on the main repository.

### What to improve

- Make sure at least one team member reviews the work from another team member.

### Impediments

- In the beginning it was not easy to understand how and where to start as well as what standards to follow when merging work into the main repository.

### Action points (verifiable)

| Action | Owner | Check |
|---|---|---|
| Ensure user stories of the team has an estimate | Whole team | No Sprint 1 story of the team without an estimate or an assignee |
| Ensure every pull request is reviewed by at least one team member | Whole team | 0 pull requests of Sprint 1 stories merged without an approval |

## Happiness Meter

Scale: 😀 happy, 😐 neutral, ☹️ sad.

| Member | Git username | Sprint 0 |
|---|---|---|
| Tomás Salgueiro | Tomassalgueiro | 😀 |
| Carolina Almeida | anacarol-rsa | 😀 |
| Nuno Aguiar | Naga1101 | 😀 |
| Rúben Fonseca | rubenf11 | 😀 |

---

# Sprint 1: Publications and Venues

> Sprint 1 ran **3 to 16 November 2026** (Iteration field of the Scrum board).

## Sprint Planning

During sprint planning 2, in sprint 1, we chose user stories related to our previous user stories, that means, the journals.

| Story | Assigned to | Points |
|---|---|---|
| [#150](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/150) Notification preferences per venue (sub-issue of [#568](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/568)) | anacarol-rsa | 8 |
| [#510](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/510) View AI summary of a journal | naga1101 and rubenf11 | 8 |
| [#523](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/523) View Journal quartile evolution chart | Tomassalgueiro | 5 |

## Sprint Review

Result of the sprint, from the Scrum board and GitHub on 23 November 2026:

| Story | Points | Result |
|---|---|---|
| [#150](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/150) Notification preferences per venue | 8 | Done. Pull request [#4](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/pull/4) (anacarol-rsa), merged on 17 Nov, approved by Tomassalgueiro |
| [#510](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/510) View AI summary of a journal | 8 | Done. Pull request [#5](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/pull/5) (naga1101 and rubenf11), merged on 18 Nov, approved by Tomassalgueiro |
| [#523](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/523) View Journal quartile evolution chart | 5 | Done. Pull request [#6](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/pull/6) (Tomassalgueiro), merged on 18 Nov, approved by naga1101 |
| All the work was later merged into the main repository  | - | Done. Pull request [#702](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/702), merged by naga1101 |

For [#523](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/523), we used the already present local Ollama model (`llama3.2`).

## Sprint Retrospective

### What went well

- Every story was reviewed by a team member before being considered as done.
- All 21 points were completed successfully. 

### What to improve

- Verify the sub-issues and parent issues before assigning issues.
- User stories were chosen later than expected.
- Some features were integrated in the last day of the sprint.

### Impediments

- Issue #150 was chosen without its parent issue #568, not allowing people on main the repo to verify the functionality. 
- Issue #523 worked locally, however it wasn't working in the deployed version at the time of review.

### Action points (verifiable)

All actions will be checked at the next retrospective (end of Sprint 2).

| Action | Owner | Check |
|---|---|---|
| Ensure user stories of the team has an estimate | Whole team | No Sprint 2 story of the team without an estimate or an assignee |
| Ensure every pull request is reviewed by at least one team member | Whole team | 0 pull requests of Sprint 2 stories merged without an approval |
| Check the sub-issues and parent issues when choosing user stories | Whole team | User stories are selected as a whole whenever possible, rather than selecting individual sub-issues |
| Ensure all features are properly integrated into the main repository | Whole team | All features marked as "done" on the board are successfully integrated and work as expected in the main repository |

## Happiness Meter

Scale: 😀 happy, 😐 neutral, ☹️ sad.

| Member | Git username | Sprint 1 |
|---|---|---|
| Tomás Salgueiro | Tomassalgueiro | 😀 |
| Carolina Almeida | anacarol-rsa | 😀 |
| Nuno Aguiar | Naga1101 | 😀 |
| Rúben Fonseca | rubenf11 | 😀 |


</details>

## Team 3.3

[Current page](Team-3.3)

<details>
<summary>Read the original page updated on 30 November</summary>

<!-- original:e0f5234319de1dacc94a2218105ee095f64ca766 -->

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
| [#527](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/527) Filter deadlines calendar by followed venues or custom lists | 3 | Not done. It needs the deadlines calendar of team 3.5, which reached `main` on 18 November ([#643](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/643)). Moved to Sprint 2, pull request [#845](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/845) open |
| [#529](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/529) Color-code deadline types on the calendar | 2 | Not done, for the same reason. Moved to Sprint 2, pull request [#844](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/844) open |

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


---

# Sprint 2: Publications and Venues

> Sprint 2 ran **17 to 30 November 2026** (Iteration field of the Scrum board).

## Sprint Planning

At Sprint Planning One, the PO and the APOs set the priority for the sprint: technical debt first, then refinements of existing features, then new features. At Planning Two we took seven Publications and Venues stories (29 points): #527 and #529, carried over from Sprint 1 now that the deadlines calendar of team 3.5 was in `main`, four refinements of features that already existed (journals, notifications and alerts), and one new feature, #730. During the sprint we added two stories created on 24 November, #907 and #905 (10 points), so the sprint ended with nine stories and 39 points.

| Story | Assigned to | Points |
|---|---|---|
| [#735](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/735) Compare two journals | Litone11 | 3 |
| [#730](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/730) Report an incorrect or missing publication | Litone11 | 5 |
| [#721](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/721) Receive venue notifications on both channels reliably | guilhermeao2005 | 8 |
| [#907](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/907) Notify when a colleague publishes in a venue I follow | guilhermeao2005 | 5 |
| [#576](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/576) Subscribe to next-edition alerts for a recurring conference | alvarottsp10 | 5 |
| [#720](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/720) View full notification history via "View All" overflow link | alvarottsp10 | 3 |
| [#527](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/527) Filter deadlines calendar by followed venues or custom lists | henriqueg05 | 3 |
| [#529](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/529) Color-code deadline types on the calendar | henriqueg05 | 2 |
| [#905](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/905) Show open access availability | henriqueg05 | 5 |

The bigger stories were split into tasks with sub-issues (for example #730 into #864, #865 and #866, and #721 into #884 to #887).

## Sprint Review

Result of the sprint, from the Scrum board and GitHub on 29 November 2026:

| Story | Points | Result |
|---|---|---|
| [#735](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/735) Compare two journals | 3 | Done. Pull request [#891](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/891) (Litone11), merged on 24 Nov, approved by guilhermeao2005 |
| [#730](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/730) Report an incorrect or missing publication | 5 | Done. Pull request [#894](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/894) (Litone11), merged on 25 Nov, approved by guilhermeao2005 |
| [#529](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/529) Color-code deadline types on the calendar | 2 | Done. Pull request [#844](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/844) (henriqueg05), merged on 25 Nov, approved by Litone11 |
| [#527](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/527) Filter deadlines calendar by followed venues or custom lists | 3 | Done. Pull request [#845](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/845) (henriqueg05), merged on 25 Nov, approved by Litone11 |
| [#720](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/720) View full notification history via "View All" overflow link | 3 | Done. Pull request [#848](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/848) (alvarottsp10), merged on 26 Nov, approved by diogopmac (team 3.2, who built the notification center). It was reverted the same day ([#943](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/943)) because the automatic deploy failed; the cause was the deploy script, fixed in [#945](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/945). The same code went back in [#962](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/962) on 27 Nov |
| [#576](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/576) Subscribe to next-edition alerts for a recurring conference | 5 | Done. Pull request [#847](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/847) (alvarottsp10), merged on 27 Nov, approved by henriqueg05 after several review rounds |
| [#907](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/907) Notify when a colleague publishes in a venue I follow | 5 | Done. Pull request [#957](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/957) (guilhermeao2005), merged on 28 Nov, approved by alvarottsp10 |
| [#721](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/721) Receive venue notifications on both channels reliably | 8 | Done. Pull request [#983](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/983) (guilhermeao2005), merged on 29 Nov. alvarottsp10 asked for changes first and then approved it |
| [#905](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/905) Show open access availability | 5 | Done. Pull request [#1006](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/1006) (henriqueg05), merged on 29 Nov, approved by Litone11 |

**All 39 points are Done.** By member: Litone11 8, guilhermeao2005 13, alvarottsp10 8, henriqueg05 10.

Decisions:

- #720 and #576 build on the per-user notification center of team 3.2 ([#879](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/879), story #611). #720 was first built on its own and then rebuilt on top of it, after talking with team 3.2 in the pull request, so the platform has a single notification center.
- #721 sends the emails from the venue lists service over SMTP, because the email service of #218 ([#705](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/705), another team) is not in `main` yet. All sending goes through one interface, so it can move to #218 later.
- #730 stores the reports in the venue lists service, since the Publications API belongs to another team.
- #735 compares journals with the data that the venues API already returns. Its third task, #863 (use the journal data of #722, team 6.1), was closed as not planned: #722 keeps the same API format, so nothing changes on our side.

## Sprint Retrospective

### What went well

- We finished every story of the sprint and more than in Sprint 1: 39 points Done, against 25, including two stories taken during the sprint.
- Every story pull request was approved by a reviewer before the merge, and the reviews found real problems that were fixed first (for example deleting a venue that has alerts, in #847, and restarting the service while it sends emails, in #983).
- On 24 November we agreed a review rotation: each member reviews the pull requests of one fixed colleague. Every member reviewed at least one pull request.
- We worked with team 3.2 on notifications instead of building a second notification center.
- The bigger stories were split into tasks with sub-issues.

### What to improve

- Four stories (#576, #720, #721 and #907) changed the same files of the venue lists service, which caused conflicts and rebases near the end of the sprint.
- Two pull requests were opened in the last two days of the sprint (#721 and #905).

### Impediments

- The shared CI runner ran out of disk space (24 to 26 November), so the checks failed before they ran and merges had to wait.
- After #848 was merged, the automatic deploy failed and the merge was reverted. The cause was the deploy script (fixed in #945), not our code.
- The email service of #218 (another team) is still not merged.

### Check of the Sprint 1 action points

| Action | Result |
|---|---|
| Every pull request of the team is approved by another member before it is merged | Done. All 9 story pull requests were approved before their merge. #962 had no new review because it only restored the approved code of #848 |
| Each member reviews at least one pull request of the team | Done. All 4 members reviewed at least one |
| Before a story is taken, check whether it depends on the work of another team and write it in the issue | Done for #527, #529, #721 and #735. The dependency of #720 on #611 (team 3.2) was agreed in its pull request |
| Open the pull request of each story at least three days before the end of the sprint | 7 of 9 stories. #721 was opened on 28 November and #905, added during the sprint, on 29 November |
| Every story has an estimate, an assignee and the current iteration on the board | Done. All 9 stories |

### Action points (verifiable)

Each action will be checked at the next retrospective (end of Sprint 3).

| Action | Owner | Check |
|---|---|---|
| Every pull request of the team, including the ones that restore or fix code, is approved by another member before it is merged | Scrum Master | 0 team pull requests merged without an approval in Sprint 3 |
| Open the pull request of each story at least three days before the end of the sprint | Whole team | Each Sprint 3 story has a pull request opened by 11 December |
| At Planning Two, when two stories change the same files, agree the order in which they are merged | Scrum Master, at Sprint Planning | Each Sprint 3 story that shares files with another one has the merge order written in its issue |
| Write every dependency on another team in the issue, also when it is agreed in a pull request | Whole team | Every Sprint 3 story with a dependency has it written in the issue |
| No story of the team is left in "In progress" at the end of the sprint | Scrum Master | On 14 December, no team story is "In progress" on the board |

## Happiness Meter

Scale: 😀 happy, 😐 neutral, ☹️ sad.

| Member | Git username | Sprint 2 |
|---|---|---|
| Luís Martins | Litone11 | 😀 |
| Guilherme Oliveira | guilhermeao2005 | 😀 |
| Álvaro Pacheco | alvarottsp10 | 😀 |
| Henrique Gonçalves | henriqueg05 | 😀 |


</details>

## Happiness Meters

[Current page](Happiness-Meters)

<details>
<summary>Read the original page updated on 30 November</summary>

<!-- original:767505c37b59ccae5c7c37c565395d9298158b50 -->

# Team by team

### [1.1](https://docs.google.com/spreadsheets/d/10wcoy3M22tK2tHfsjN9fJlow_UkK_jP7S9pXxpEVXv8/edit?gid=1813002476#gid=1813002476)

### [1.2](https://example.com)

### [1.3](https://example.com)

### [1.4](https://example.com)

### [3.3](https://github.com/FEUP-MEIC-DS-2026-27/h.i/wiki/Team-3.3#happiness-meter-2)


### [6.3](https://github.com/FEUP-MEIC-DS-2026-27/h.i/wiki/Sprint-1-Team-1MEIC06-6.3#happiness-meter)

etc.


</details>

## Retrospectives

[Current page](Retrospectives)

<details>
<summary>Read the original page updated on 30 November</summary>

<!-- original:a5c0df9713540c504da19e8761019e4a098a5796 -->

# Sprint #1

## Team by team

### 1.1

This retrospective follows a less structured Sprint 0, during which discussions about technologies and architecture took place. The main objective of Sprint 1 was to expand the initial prototype's functionality and deploy the website beyond local environments.

In collaboration with other teams, we successfully achieved the following:
* All Strategic Commitments, Objectives, and Indicators are displayed in the 
* Search and filtering features were successfully 
* The dashboard was deployed to INESC TEC's server.

Did well:
* Effective intra- and inter-team communication, which helped us resolve issues more quickly and efficiently.
* Well-established priorities, allowing us to meet the sprint's main 
* Effective testing 
* Good documentation practices.

Do differently:
* Allocate more time to sprint planning, ensuring that tasks are clearly defined, estimated, and assigned, and that the team agrees on the proposed scope before implementation begins.
* Keep pull requests smaller and more focused to facilitate code reviews.
* Adopt git best practices, including semantic and atomic commits, to improve code history and documentation.

Puzzles:
* 

### 1.2

### 1.3

### 1.4

### 2.X

### 3.x

### 3.3

Full retrospective, with the Sprint Review and the action points: [Team 3.3, Sprint 1](https://github.com/FEUP-MEIC-DS-2026-27/h.i/wiki/Team-3.3#sprint-1-publications-and-venues).

**Did well:**
* Every story that was merged went through a pull request approved by another member of the team, and the reviews found real problems that were fixed before the merge.
* Every member finished at least one story, and the points were close between members.
* Stories that change the same part of the writing assistant were done one after the other to avoid conflicts.

**Do differently:**
* Open pull requests earlier: most of the work was merged in the last three days of the sprint.
* Check, before taking a story, whether it depends on the work of another team.

**Puzzles:**
* Two stories needed the deadlines calendar of team 3.5, and #522 needs data that the venues API does not have yet. We did not know when they would be ready.

### 4.2

The main goal of Sprint 1 was to add new features to the first prototype and deploy the website. Our team worked on different issues to help reach this goal. This helped us understand the project better and see what we can improve in the next sprint.

**Did well:**
* We divided the issues well inside our team. Each member knew what they had to work on.
* We had great communication within the team. Whenever someone had a question, we discussed it and solved it together, which kept us from getting stuck for too long.
* We reviewed each other's pull requests. This helped us find mistakes before merging the code.

**Do differently:**
* Split the effort in a more balanced way because some members ended up with more work than others.
* Talk about the difficulty of each issue before we assign it. This can help us give a similar amount of work to everyone.
* Check the progress of the team during the sprint. If someone has too much work, we can move some tasks to another member.


**Puzzles:**
* We think we still need to coordinate with other teams about the shared database. We need to agree on how each team can change it without affecting the work of the others.


### 4.X

### 6.3

Full retrospective, with the Sprint Review and the action points: [Sprint 1, Team 6.3](https://github.com/FEUP-MEIC-DS-2026-27/h.i/wiki/Sprint-1-Team-1MEIC06-6.3).

**Did well:**
* Four stories were finished, merged and reviewed, and the demo showed them working in the shared platform.
* We tested the attendance story end to end with the real shell, login and gateway before merging it, which found two real problems.
* Pull requests got reviews from other members, and a continuous integration workflow now runs our tests on every pull request.

**Do differently:**
* Review and merge the changes that block another story faster (the gateway change waited about three days).
* Always go through a branch and a pull request, never straight to `main`, and record the review before merging.
* Split stories above 8 points before they enter the Sprint Backlog, and assign every story when it starts.

**Puzzles:**
* We need to agree with the events team on who shows conference editions, so that venues and events do not duplicate pages.
* Some stories depend on the work of other teams (calendar integration, attended venues data) and we do not know when it will be ready.

etc.



## Overall Retrospective

Did well:
* ...

Do differently:
* ...

Puzzles:
* ...


***

# Sprint #2

## Team by team

### 3.3

Full retrospective, with the Sprint Review and the action points: [Team 3.3, Sprint 2](https://github.com/FEUP-MEIC-DS-2026-27/h.i/wiki/Team-3.3#sprint-2-publications-and-venues).

**Did well:**
* All 9 stories and 39 points Done (25 points in Sprint 1), including two stories taken during the sprint.
* Every story pull request was approved by a reviewer before the merge, and a review rotation made every member review.
* We built the notification stories on top of the notification center of team 3.2 instead of making a second one.

**Do differently:**
* Agree the merge order when several stories change the same files (four stories changed the venue lists service).
* Open every pull request at least three days before the end of the sprint.

**Puzzles:**
* How the email service of #218 will be shared: #721 sends emails itself until it is merged.
* Who creates the release tag and the changelog of the Product Increment.

***


# Sprint #3

...

***


</details>

## Publications API

[Current page](Publications-API)

<details>
<summary>Read the original page updated on 30 November</summary>

<!-- original:dac2b45eee3435b5e5dc7e7647cc07dc4b98eaeb -->

# HumanISE: publications

Dashboard and import service for the HumanISE.info publications radiator. It covers the user story "*As a HumanISE researcher, I want my publications to appear on the dashboard automatically*".

Publications are imported from three metadata providers:

| Source | What it adds |
| --- | --- |
| **ORCID** | The researcher's self-claimed works, identifiers, and years |
| **OpenAlex** | Broad coverage, venues, authors, and DOIs |
| **Crossref** | Publisher metadata and canonical DOIs |

The Go service merges the result, removes duplicates, and serves it to the
React dashboard in [h.i](https://github.com/FEUP-MEIC-DS-2026-27/h.i). This
repository contains the backend only.

## Repository layout

```text
cmd/server/     Go entry point
internal/       API, importer, sources, store and configuration
Dockerfile      Container image definition
go.mod, go.sum  Go module definition
openapi.yaml    API contract
```

## Run

### 1. Database

The backend connects to an existing PostgreSQL database. The connection string
is assembled at startup from the `POSTGRES_HOST`, `POSTGRES_PORT`,
`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, and `POSTGRES_SSLMODE`
variables.

### 2. Backend

The service listens on `:8080` by default. On startup, the backend creates the journal favorites table if it is missing. Favorites are scoped to the selected researcher's ORCID.

- `GET /api/healthz` — liveness probe
- `GET /api/publication-researchers` — registered researchers
- `GET /api/journals` — journal catalogue with ranking metadata
- `GET /api/publications` — every stored publication, with optional `orcid`, `year_from`, `year_to`, `venue`, `topic` (whole topic name), `keyword` (part of a keyword), `page`, and `page_size` filters, combined with AND
- `GET /api/publications/venue-stats?year_from=&year_to=` — distinct publication counts by venue or journal for registered researchers; both year bounds are optional and inclusive
- `POST /api/publications` — add one publication to a profile by DOI; body `{ "orcid": "0000-0002-1825-0097", "doi": "10.1145/1234567.1234567" }`. Set `"downloadPdf": true` to also attach an open-access PDF when a provider has one.
- `PUT /api/publications/{id}` — edit a stored publication's metadata and author list
- `GET /api/publication-researchers/{orcid}/journal-favorites` — list journal venue favorites for a researcher
- `PUT` / `DELETE /api/publication-researchers/{orcid}/journal-favorites/{venue}` — add or remove a favorite journal venue
- `GET /api/publications/{id}/files` — list the full-text files attached to a publication
- `POST /api/publications/{id}/files` — upload a PDF (`multipart/form-data`: `orcid`, `file`, optional `version` and `replace`)
- `GET /api/publications/{id}/files/{fileID}` — download or open a stored PDF
- `PUT /api/publications/{id}/files/{fileID}` — change a file's version label
- `DELETE /api/publications/{id}/files/{fileID}?orcid=...` — delete a file
- `GET /api/dois?doi=10.1145/1234567.1234567` — look up publication metadata without saving it
- `POST /api/imports` — register an ORCID and start an import; body `{ "orcid": "0000-0002-1825-0097" }`. Set `"downloadPdfs": true` to download open-access PDFs (off by default).
- `GET /api/imports/{id}` — poll an import job

All routes live under the `/api` prefix, which is what the frontend uses.

#### Researcher registry and storage

Researchers and their publications are stored in the existing PostgreSQL database.

- `person` and `author` hold a researcher: the ORCID is in `author.orcid` and the resolved public name is in `person.name`. Any author row with an ORCID is treated as a registered researcher.
- `publication` stores the work itself, shared by DOI. Works without a DOI use a stable internal placeholder DOI because the column is `NOT NULL`; the API hides that value and still returns `doi: null` (placeholder behaviour, needs to be changed later).
- The venue is stored as an `academic_activity`: journals map to `journal`, and conference and workshop papers map to `event_series`.
- `publication_file` stores every attached full text: its version (`preprint`, `postprint`, `published`), origin (`open-access` or `upload`), size, and the path on disk under `PDF_STORAGE_DIR`. At most one automatically imported open-access copy is kept per publication; uploaded versions can coexist.

Running an import registers the ORCID and begins filling its publication list. The name is resolved from ORCID (falling back to OpenAlex), so the dashboard shows a real name rather than a bare identifier. Imported ORCIDs appear in `GET /api/publication-researchers`, in the dashboard, and in any optional scheduled imports.

Automatic imports are **optional and off by default**:

- `AUTO_IMPORT_ON_START=true` imports every registered researcher once when the server starts.
- `AUTO_IMPORT_SCHEDULE=true` repeats the import for every registered researcher every `IMPORT_INTERVAL` (default `12h`).
- With both flags unset, the service only imports on demand through `POST /api/imports`.

## Configuration

Configuration is read from the environment and an optional `.env` file in the repository root.

| Variable | Default | Purpose |
| --- | --- | --- |
| `ADDR` / `PORT` | `:8080` | Listen address |
| `CORS_ORIGINS` | `*` | Comma-separated allowed origins |
| `POSTGRES_HOST` / `POSTGRES_PORT` | `localhost` / `5432` | Database host and port |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` | `postgres` / — | Database credentials |
| `POSTGRES_DB` | `postgres` | Database name |
| `POSTGRES_SSLMODE` | `disable` | SSL mode |
| `CONTACT_EMAIL` | — | Contact address sent to the public APIs (placeholder `example.com`/`example.org` addresses are ignored) |
| `USER_AGENT` | HumanISE radiator | User agent for outgoing requests |
| `AUTO_IMPORT_ON_START` | `false` | Import registered researchers once on startup |
| `AUTO_IMPORT_SCHEDULE` | `false` | Repeat imports for registered researchers on a schedule |
| `IMPORT_INTERVAL` | `12h` | Period used when `AUTO_IMPORT_SCHEDULE=true` |
| `SOURCE_TIMEOUT` | `90s` | Per-source fetch timeout |
| `ORCID_MAX_WORKS` | `250` | Maximum ORCID works fetched per researcher |
| `OPENALEX_API_KEY` | — | Optional OpenAlex key with a higher budget |
| `OPENALEX_EMAIL` | — | OpenAlex polite-pool address |
| `CROSSREF_EMAIL` | falls back to `CONTACT_EMAIL` | Crossref polite-pool address |
| `UNPAYWALL_EMAIL` | falls back to `CONTACT_EMAIL` | Unpaywall contact address for PDF fallback |
| `PDF_STORAGE_DIR` | `data/pdfs` | Directory where full-text PDFs are stored |
| `MAX_PDF_BYTES` | `31457280` (30 MiB) | Maximum accepted/downloaded PDF size |

## Import behavior

Each `POST /api/imports` returns `202 Accepted` with an import job. Job status is one of `queued`, `running`, `completed`, `partial`, or `failed`. Each source reports `pending`, `running`, `ok`, or `unavailable`.

- **What is stored.** Every imported work is stored with its `title`, `authors`, `year`, `venue`, `type`, and `doi`, grouped under the researcher's ORCID. Authors are structured: each entry has a `name` and, when a source provides it, an `orcid`. When several sources describe the same work, their author lists are merged, so missing ORCID values are filled in and people are not repeated. Affiliations are merged in memory but the current schema has no column for them.
- **What a work is about.** OpenAlex also reports each work's keywords and topics. They are stored with the work as `keywords`, `topics` (the subfields of its topics, such as `Artificial Intelligence`) and `domains` (their fields, such as `Computer Science`), strongest first, and returned by `GET /api/publications`. Only a copy of the work that has terms replaces them, so adding a work by DOI or an import where OpenAlex is unavailable keeps the ones already stored. The service adds these three `TEXT[]` columns to `publication` on startup when they are missing.
- **One copy per work.** Records are deduplicated by normalised DOI first, then by normalised title and year when no DOI is available. Both indexes are kept for every record, so a DOI-less record can still merge into a DOI-bearing one (and vice versa). When duplicates are found, the stored record is enriched with any missing metadata.
- **Graceful degradation.** If a source is unreachable or returns an error, it is marked `unavailable`, the failure is logged on the job, and the remaining sources still import. The job finishes as `partial` rather than failing outright.
- **Full texts are optional.** Imports only download metadata by default. With `"downloadPdfs": true`, the service looks for open-access PDFs reported by OpenAlex (falling back to Unpaywall), downloads one to `PDF_STORAGE_DIR`, and attaches it with a version label. Only links the provider flags as open access are used; paywalled pages are never bypassed. Each work is tried through every candidate URL (including an HTTPS variant of plain HTTP links), HTML landing pages are inspected for `citation_pdf_url`/PDF alternate links, and transient `429`/`5xx` responses are retried. If a stored file is missing from disk, its record is dropped and the copy is downloaded again. A failed download is logged and counted in `pdfFailed`, but the metadata is still stored. This keeps imports fast when PDFs are not needed.

Import jobs are kept in memory for polling; researchers and publications are persisted to PostgreSQL after each successful import. Importing a researcher also resolves their public name from ORCID (falling back to OpenAlex), so `GET /api/publication-researchers` shows a real name instead of a bare ORCID iD.

## Debugging Setup

Since this repository only contains the backend, the only debugging method available are the tests that are described in the section below. However, it helps having the container run in the environment it was designed for, with a frontend interface and a real PostgreSQL database to connect to. This testing can be achieved locally by cloning this repository, and two additional ones: [h.i](https://github.com/FEUP-MEIC-DS-2026-27/h.i) for the most updated frontend used in production and [Prototype-Publications-Venues-Database](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Publications-Venues-Database) for the PostgreSQL container also used in production. From now on, it is assumed these three repositories are present in the same parent directory in the following fashion:

```
.
├── h.i/
├── Prototype-Publications-Venues-Database/
└── Publications-API-Repo/ # this repo
```

By running the following commands, the real production environment can be simulated, allowing for more accurate testing/debugging of the backend:

```bash
cd Prototype-Publications-Venues-Database/container
#docker compose down -v # needed if this container was already started before using an old version, dropping the stale volume
POSTGRES_USER=app POSTGRES_PASSWORD=test POSTGRES_DB=db PGADMIN_DEFAULT_EMAIL=test@mail.com PGADMIN_DEFAULT_PASSWORD=test docker compose up # start the PostgreSQL database and pgadmin dashboard

# since this creates the container in the default network "container_default", we can start the backend in the same network
cd Publications-API-Repo/
docker build -t publications-backend . # build the image

cp .env.example .env # IMPORTANT: uncomment and set all the POSTGRES variables in the .env file as they are above, adding:
# CORS_ORIGINS=http://localhost:3000,http://localhost:3002,http://127.0.0.1:3000,http://127.0.0.1:3002  # replace or add to the default value
# POSTGRES_HOST=postgres
# POSTGRES_PORT=5432
# POSTGRES_SSLMODE=disable

# finally start the backend with host port 8200 mapped. The h.i VA2 dev proxy forwards
# /api/publications, /api/imports, /api/dois and /api/publication-researchers to
# http://127.0.0.1:8200, so any other host port makes every API call from the frontend fail.
docker run --rm -it --env-file .env -p 8200:8080 --network container_default --name publications-backend publications-backend

# for the frontend (needs pnpm):
cd h.i/federation-value-areas/
pnpm install
pnpm --filter @value-areas/va2 dev     # available in http://localhost:3002
```

## Tests

From the repository root:

```bash
go test ./...
go vet ./...
```

The store integration tests use a real PostgreSQL database and are skipped unless `TEST_POSTGRES_DSN` is set:

```bash
TEST_POSTGRES_DSN='postgres://test:test@localhost:5432/test?sslmode=disable' go test ./internal/store
```


</details>
