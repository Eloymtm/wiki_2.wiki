# Team 3.2: Publications and Venues (VA2)

Team 3.2 works in the Publications and Venues value area (VA2). Our code goes into [`h.i`](https://github.com/FEUP-MEIC-DS-2026-27/h.i). Our Sprint 0 prototype is in [`Prototype_T03G02`](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_T03G02).

| Member | Git username |
|---|---|
| Afonso Saraiva | [atfas](https://github.com/atfas) |
| Ana Francisca Pacheco | [ffpacheco](https://github.com/ffpacheco) |
| Diogo Campeão | [diogopmac](https://github.com/diogopmac) |
| José Ferreira | [joseferreira02](https://github.com/joseferreira02) |

---

# Sprint 0: Prototype

The prototype was built in [`Prototype_T03G02`](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_T03G02), which was created on 23 October 2026, around the story [#210](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/210) *Add venue to custom list*. We then moved the feature into `h.i`.

| Pull request | Author | Merged | Reviewed by |
|---|---|---|---|
| [Prototype #1](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_T03G02/pull/1) Docker configuration for frontend, backend and Postgres | diogopmac | 31 Oct (merged by atfas) | ffpacheco, joseferreira02 |
| [Prototype #2](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_T03G02/pull/2) Lists API (#210) | joseferreira02 | 1 Nov | ffpacheco |
| [Prototype #3](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_T03G02/pull/3) Lists frontend (#210) | ffpacheco | 1 Nov | joseferreira02 |
| [Prototype #5](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_T03G02/pull/5) Move the database to PostgreSQL | diogopmac | 2 Nov | ffpacheco |
| [Prototype #6](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_T03G02/pull/6) Show the venue ranking | diogopmac | 3 Nov | atfas |
| [h.i #344](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/344) VA2 Add venue to custom lists (closes [#210](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/210)) | ffpacheco | 5 Nov | diogopmac |
| [h.i #422](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/422) Fix the venues-list API port (commits by diogopmac and atfas) | diogopmac | 8 Nov | ffpacheco |

---

# Sprint 1: Publications and Venues

> Sprint 1 ran **9 to 23 November 2026**

## Sprint Planning

During Planning Two we chose stories related to the venues work we were already doing (custom lists, venue questions and the venue calendar), because they fit what we had built so far. There were not many stories left to choose from on the Scrum board, so we took the ones that were available and fitted our area.

| Story | Assigned to | Points |
|---|---|---|
| [#463](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/463) View venue last edition topics | atfas, diogopmac | 3 |
| [#541](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/541) View venues added to custom list | atfas, diogopmac | 2 |
| [#540](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/540) Delete a custom list | atfas, diogopmac | 3 |
| [#221](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/221) Delete posted venue forum reply | joseferreira02, ffpacheco | 5 |
| [#574](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/574) Filter calendar by milestone type | joseferreira02, ffpacheco | 5 |
| [#814](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/814) Seed VA2 demo venues when the database is created | diogopmac | 5 |

That makes 18 points of user stories, plus 5 points for the task #814.

## Sprint Review

Result of the sprint, from GitHub on 22 November 2026:

| Story | Points | Result |
|---|---|---|
| [#463](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/463) View venue last edition topics | 3 | Done. Pull request [#713](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/713) (atfas), merged on 19 Nov |
| [#541](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/541) View venues added to custom list | 2 | Done. Pull request [#685](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/685) (diogopmac), merged on 19 Nov |
| [#540](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/540) Delete a custom list | 3 | Done. Pull request [#706](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/706) (diogopmac), merged on 19 Nov |
| [#221](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/221) Delete posted venue forum reply | 5 | Done. Pull request [#668](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/668) (joseferreira02), merged on 18 Nov |
| [#574](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/574) Filter calendar by milestone type | 5 | Done. Pull request [#659](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/659) (ffpacheco), merged on 18 Nov |
| [#814](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/814) Seed VA2 demo venues when the database is created | 5 | Done. Pull request [#819](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/819) (diogopmac), merged on 22 Nov |

All five user stories (18 points) and the task #814 (5 points) are Done on the board: **23 of 23 points**. There is also some supporting work:

- [#690](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/690) (diogopmac, merged on 18 Nov) makes the VA2 checks run on the organization's self-hosted runner.
- [Publications-Venues-Database #9](https://github.com/FEUP-MEIC-DS-2026-27/Publications-Venues-Database/pull/9) *Database Seeding* was opened on 22 November and merged on 29 November, after Sprint 1.

## Sprint Retrospective

### What went well

- We finished every story we planned: the 5 user stories (18 points) and the task #814 (5 points) are Done on the board, 23 of 23 points.
- Every change reached `main` through a pull request. No commits went straight to `main`.
- We worked in two pairs at the same time (atfas and diogopmac on the custom lists and venue topics, joseferreira02 and ffpacheco on the forum replies and the calendar filter), so no one waited on anyone else.
- 4 of our 7 pull requests were approved by another member of the team before they were merged.
- Review comments were acted on: in #819 the README note asked for by ffpacheco was added (`20b5c92`) and the edition dates pointed out by atfas were fixed (`0d7da18`) before the merge.
- We added things that help the whole value area: the VA2 checks now run on the organization's self-hosted runner (#690), and the database now gets demo venues when it is created (#819).

### What to improve

- 3 pull requests were merged without an approval: #659 and #668 (merged by someone outside the team) and #690.
- Most of the work was merged at the end of the sprint: all 6 stories were merged between 18 and 22 November.

### Impediments

- At Sprint Planning there were few stories left to choose from on the board.
- There was extra work on the database and backend because the teams did not agree on the shared database at the start. This led to the seeding task [#814](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/814) ([#819](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/819)) and the pull request [Publications-Venues-Database #9](https://github.com/FEUP-MEIC-DS-2026-27/Publications-Venues-Database/pull/9).
- Two of our pull requests ([#659](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/659) and [#668](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/668)) were merged by someone outside the team before we had reviewed them, which caused confusion about their state.

### Action points (verifiable)

Each action comes out of this retrospective and will be checked at the next one (end of Sprint 2).

| Action | Owner | Check |
|---|---|---|
| Every pull request gets an approval from another team member before it is merged | Whole team | 0 team pull requests merged without an approval in the next sprint |
| After a "changes requested" review, the reviewer approves again before the merge | Author of the PR and reviewer | No team pull request merged while it still had changes requested |
| Each member reviews at least one pull request of the team | Whole team | Each of the 4 members has at least 1 review on a team pull request in the next sprint |
| Open the first pull request of each story in the first week of the sprint | Whole team | Each story of the next sprint has a pull request opened before the middle of the sprint |
| Every pull request uses `Closes #<issue>` and every story is set to the current iteration on the board | Author of the PR / Scrum Master | All stories of the next sprint are linked to their PR and appear in the right iteration on the board |

## Happiness Meter

Scale: 😀 happy, 😐 neutral, ☹️ sad, 🫥 ghosted

| Member | Git username | Sprint 1 |
|---|---|---|
| Afonso Saraiva | atfas | 😀 |
| Ana Francisca Pacheco | ffpacheco | 😀 |
| Diogo Campeão | diogopmac | 😀 |
| José Ferreira | joseferreira02 | 😀 |

---

# Sprint 2: Publications and Venues

## Sprint Planning

During Planning Two we chose four stories for Sprint 2. Two of them, [#611](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/611) and [#719](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/719), go together: marking notifications as read needs the notification center, so it made sense to take both. The other two, [#725](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/725) and [#733](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/733), keep us in the venues area we worked on in Sprint 0 and Sprint 1.

Since we finished all the points of Sprint 1, we took more points this time (24, against 18 points of user stories in Sprint 1). All four stories are assigned to the whole team.

| Story | Points |
|---|---|
| [#611](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/611) View in-app notifications in a notification center | 5 |
| [#719](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/719) Mark in-app notifications as read | 3 |
| [#725](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/725) Upcoming deadlines of my followed venues | 8 |
| [#733](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/733) Venue rank history | 8 |

## Sprint 2 progress

As of 29 November 2026, the [notification center](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/879) and [venue rank history](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/961) had merged into `main`. The [notification history](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/962) includes a **Mark as read** action. [#719](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/719) and [#725](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/725) are open. The sprint review, retrospective, and Happiness Meter are pending team input.
