# Sprint 1: Team 1MEIC06 (6.3), Publications and Venues

Sprint 1 ran from 9 to 23 November 2026. Team 6.3 works in the Publications and Venues value area, together with 1MEIC03. See the [Sprint 2 record](Sprint-2-Team-1MEIC06-6.3) for carry-over and delivery updates.

## Sprint Planning

Planning Two moved six stories from the Product Backlog to the Sprint Backlog, ordered from most to least relevant to the venues work already done. They were estimated in Fibonacci story points (the table shows the estimates at the end of the sprint).

| Story | Points |
|---|---|
| [#217](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/217) Toggle venue attendance status | 13 |
| [#220](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/220) Filter attended venues history by role | 5 |
| [#216](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/216) Import catalog venue dataset | 8 |
| [#148](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/148) Notify new edition of followed venue | 8 |
| [#219](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/219) External calendar integration API | 13 |
| [#209](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/209) View one-sentence venue summary | 5 |

The estimate of #217 was raised from 8 to 13 during the sprint, because it needed the login, the gateway, the backend and the frontend.

## Sprint Review

Result of the sprint, from the Scrum board on 23 November 2026:

| Story | Points | Result |
|---|---|---|
| [#217](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/217) Toggle venue attendance status | 13 | Done. Pull request [#550](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/550), plus the list of attending colleagues with their names |
| [#148](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/148) Notify new edition of followed venue | 8 | Done. Pull request [#662](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/662) |
| [#209](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/209) View one-sentence venue summary | 5 | Done. Pull request [#638](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/638) |
| [#220](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/220) Filter attended venues history by role | 5 | Done. Pull request [#762](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/762), merged on 19 November |
| [#216](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/216) Import catalog venue dataset | 8 | Not started. We returned it to the Product Backlog, and on 19 November the Product Owner moved it back to the Sprint Backlog, without an iteration |
| [#219](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/219) External calendar integration API | 13 | Not done by this team. It moved to team 3.5 during the sprint |

Of the 39 points that stayed with the team (all stories except #219), 31 are Done. The estimate of #217 was raised from 8 to 13 during the sprint, because it needed the login, the gateway, the backend and the frontend. Mockups were added to the stories with a user interface (#217, #220, #148).

Left out of #217: the scenario that saves the status for a personal calendar. It depends on the calendar stories of other teams ([#448](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/448), [#526](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/526)). Attendance set before the colleague list was added has no stored name and shows as "A colleague".

Pull requests of the team were reviewed by other members: #619 (continuous integration for VA2, the auth BFF and venue-lists), #638, #662 and #762.

Stories chosen for Sprint 2: [#728](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/728) (8), [#732](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/732) (5) and [#729](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/729) (5).

## Sprint Retrospective

### What went well

- Four stories were finished, merged and reviewed, and the demo showed them working in the shared platform.
- The attendance story was tested end to end with the real shell, login and gateway before it was merged. That found two real problems: a gateway route that broke every app container, and a missing secret in the local setup.
- Pull requests of the team got reviews from other members, and a continuous integration workflow now runs the VA2, auth BFF and venue-lists tests on pull requests (#619).
- Mockups were added to the stories that have a user interface.

### What to improve

- The gateway change that our protected route needed (#549) waited about three days for a review and a merge.
- Pull request #550 was merged before its review was recorded.
- Four commits went straight to `main` (the attending colleagues list, its display name in the gateway identity, and the README credit). They were made during Sprint 1, before the teacher gave us the feedback on Sprint 0, in a practical class of Sprint 1, where he pointed out that we had made the same mistake in Sprint 0. The team agreed to submit subsequent changes through a branch and a pull request. The [Sprint 2 review](Sprint-2-Team-1MEIC06-6.3#sprint-review) records the follow-up on #729.
- A story of 13 points (#217) was too big for one person, and its estimate had to be raised during the sprint.
- #216 stayed without an owner and was never started.
- The Definition of Done page is missing from the wiki, so the team could not check its stories against it.

### Impediments

- #549 (gateway routes) waited about three days for a review and a merge, and blocked the protected route of #217.
- #219 and #220 depended on work of other teams (the calendar integration and the attended venues data).
- The "impediment" label does not exist in the repository, so these were not tagged on the board.

### Action points (verifiable)

Each action has an owner and a check, to be verified at the next retrospective.

| Action | Owner | Check |
|---|---|---|
| Every pull request of the team is approved by another member on GitHub before it is merged | Scrum Master | 0 merged team pull requests without a prior approval in Sprint 2 |
| No commits straight to `main`: every change goes through a branch and a pull request | Whole team | The history of `main` shows only pull request merges from the team in Sprint 2 |
| Stories above 8 points are split before they enter the Sprint Backlog | Product Owner and team, at Sprint Planning | No story above 8 points in the Sprint 2 backlog of the team (the three chosen have 8, 5 and 5) |
| Every story is assigned when it starts, and a story that nobody can start is returned to the Product Backlog before the last week | Scrum Master | At the Sprint 2 review the Sprint Backlog has no unassigned story |
| Impediments are tagged on the board when they appear | Scrum Master | Each impediment in the retrospective has a tagged issue |

## Happiness Meter

### Self-assessment

Scale: 😀 happy, 😐 neutral, ☹️ sad, 🫥 invisible (did not show up at all).

Rows are the member who rates, and columns are the member who is rated. The diagonal contains self-ratings and the other cells contain peer ratings. Blank cells are unrecorded.

| Assessor \ Assessed | M1 RuiMNFelix | M2 202603365 | M3 tomassilva03 | M4 Vasco888888 | M5 Kurosakimugen | M6 FranciscoAraujoPT |
|---|---|---|---|---|---|---|
| M1 RuiMNFelix | 😀 | 😀 | 😀 | 😀 | 😐 | 🫥 |
| M2 202603365 | 😀 | 😀 | 😀 | 😀 | 😐 | 🫥 |
| M3 tomassilva03 | 😀 | 😀 | 😀 | 😀 | 😐 | 🫥 |
| M4 Vasco888888 | 😀 | 😀 | 😀 | 😀 | 😐 | 🫥 |
| M5 Kurosakimugen | | | | | | |
| M6 FranciscoAraujoPT | | | | | | |

### Hetero-assessment

Scale: 😀 happy, 😐 neutral, ☹️ sad, 🫥 invisible (did not show up at all).

| Member | Sprint 1 |
|---|---|
| RuiMNFelix | 😀 |
| 202603365 | 😀 |
| tomassilva03 | 😀 |
| Vasco888888 | 😀 |
| Kurosakimugen | 😐 |
| FranciscoAraujoPT | 🫥 |

The source of the individual summary ratings is pending confirmation from the team.
