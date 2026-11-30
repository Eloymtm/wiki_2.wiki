# Original Wiki · Teams 6–7

[Original Wiki index](Original-Wiki) · Snapshot from 29 November 2026 (6ac2471)

Expand a page to read its original text.

## Team 6.3 Sprint 1

[Current page](Sprint-1-Team-1MEIC06-6.3)

<details>
<summary>Read the original page</summary>

<!-- original:327398d4dfb804b241d5712a550aadb680a7e038 -->

# Sprint 1: Team 1MEIC06 (6.3), Publications and Venues

Sprint 1 runs from 9 to 23 November 2026. Team 6.3 works in the Publications and Venues value area, together with 1MEIC03.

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
- Four commits went straight to `main` (the attending colleagues list, its display name in the gateway identity, and the README credit). They were made during Sprint 1, before the teacher gave us the feedback on Sprint 0, in a practical class of Sprint 1, where he pointed out that we had made the same mistake in Sprint 0. Since then every change of the team goes through a branch and a pull request.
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

Rows are the member who rates, columns the member who is rated.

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


</details>

## Team 6.3 Sprint 2

[Current page](Sprint-2-Team-1MEIC06-6.3)

<details>
<summary>Read the original page</summary>

<!-- original:51485a7bef35f53b88c28d5966675d9131da2c9f -->

# Sprint 2: Team 1MEIC06 (6.3), Publications and Venues

Sprint 2 runs from 23 November to 7 December 2026. Team 6.3 works in the Publications and Venues value area, together with 1MEIC03.

## Sprint Planning

Planning Two moved four stories to the Sprint Backlog, in the order below. They have story points in Fibonacci and, when they have a user interface, a mockup in the issue. None of them is above 8 points, as agreed in the Sprint 1 retrospective.

| Story | Points | Notes |
|---|---|---|
| [#728](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/728) Notify when a followed venue's deadline changes | 8 | Reuses the notifications of #148 |
| [#729](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/729) Export my publications | 5 | Done in the browser from the filtered My publications list, with no backend |
| [#732](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/732) Filter publications by topic | 5 | Needs publications classified by topic ([#627](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/627), team 6.2) |
| [#216](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/216) Import catalog venue dataset | 8 | Not done in Sprint 1. The Product Owner moved it back to the Sprint Backlog on 19 November |

A story is assigned to a member only when the member starts it.

## Sprint Review

## Sprint Retrospective

### What went well

### What to improve

### Impediments

### Action points (verifiable)

| Action | Owner | Check |
|---|---|---|
| | | |

## Happiness Meter

### Self-assessment

Scale: 😀 happy, 😐 neutral, ☹️ sad, 🫥 invisible (did not show up at all).

Each member rates every member of the team, including themselves, at the end of the sprint. Rows are the member who rates, columns the member who is rated. Each member fills only their own row.

| Assessor \ Assessed | M1 RuiMNFelix | M2 202603365 | M3 tomassilva03 | M4 Vasco888888 | M5 Kurosakimugen | M6 FranciscoAraujoPT |
|---|---|---|---|---|---|---|
| M1 RuiMNFelix | | | | | | |
| M2 202603365 | | | | | | |
| M3 tomassilva03 | | | | | | |
| M4 Vasco888888 | | | | | | |
| M5 Kurosakimugen | | | | | | |
| M6 FranciscoAraujoPT | | | | | | |

### Hetero-assessment

Scale: 😀 happy, 😐 neutral, ☹️ sad, 🫥 invisible (did not show up at all).

One rating per member, at the end of the sprint.

| Member | Sprint 2 |
|---|---|
| RuiMNFelix | |
| 202603365 | |
| tomassilva03 | |
| Vasco888888 | |
| Kurosakimugen | |
| FranciscoAraujoPT | |


</details>

## Team 6.1

[Current page](Team-6.1)

<details>
<summary>Read the original page</summary>

<!-- original:76c6b741786d428a7f3231aa21d4aa35c82dc848 -->

# Sprint 0

## Happiness Meter

| Face | 😀 | 😐 | ☹️ | 🫥 |
|---|---|---|---|---|
| Meaning | happy | neutral | sad | ghosted |

Each line corresponds to the ratings given by the member in the first column to the members in the remaining columns.

|   | João Silva | José Vizcaíno | Pedro Ferreira | Vasco Alves  | Hugo Silva | Maria Sousa |
|---|---|---|---|---|---|---|
| João Silva |  |  |  |  | 😀 | 😀 |
| José Vizcaíno | | | | |😀 | 😀 |
| Pedro Ferreira | | | | | 😀| 😀 |
| Vasco Alves |  |  |  |  | 😀| 😀 |
| Hugo Silva | | | | |😀 | 😀 |
| Maria Sousa | | | | |😀 | 😀 |

## Sprint Retrospective

I think Sprint 0 went well. We built a working prototype and learned how important communication and integration are, especially when depending on other teams.

**To Maintain:**
- Good teamwork and communication within the team.
- Helping each other when problems arise.
- Sharing responsibilities and combining everyone's contributions.
- Reusing existing APIs and datasets when appropriate.

**To Improve:**
- **Earlier integration:** Some features were combined late, making it harder to identify problems early.
- **Better planning:** Organise tasks and dependencies more effectively.
- **More testing:** Most testing was manual, so adding automated tests would be useful.
- **Communication:** Contact other teams earlier to agree on API requirements and data structures.

**Actionable Steps:**
- Integrate features regularly instead of waiting until the end of the sprint.
- Establish clearer task assignments and identify dependencies at the beginning of each sprint.
- Write automated tests for important features.
- Arrange earlier discussions with other teams when integration is required.

---


# Sprint 1

## Happiness Meter


|   | João Silva | José Vizcaíno | Pedro Ferreira | Vasco Alves  | Hugo Silva | Maria Sousa |
|---|---|---|---|---|---|---|
| João Silva |  |  |  |  | 😀 |  😀 |
| José Vizcaíno | | | | | 😀 | 😀 |
| Pedro Ferreira | | | | | 😀 | 😀 |
| Vasco Alves |  |  |  |  | 😐 | 😀 |
| Hugo Silva | | | | | 😐 | 😀 |
| Maria Sousa | | | | | 😀 | 😀 |

## Sprint Retrospective

Overall, I think the development work during Sprint 1 went well. We managed to implement our assigned features, and I don't have major concerns regarding the actual development process. However, I think our sprint organisation and planning could be improved.

**To Maintain:**
- Good teamwork and collaboration.
- Helping each other when facing implementation difficulties.
- Maintaining progress on assigned user stories.

**To Improve:**
- **Sprint planning:** Improve how we organise and distribute tasks at the beginning of the sprint.
- **Task management:** Avoid assigning tasks that only get started several days later.
- **Prioritisation:** Establish clearer priorities so that work starts earlier and is distributed more evenly.
- **Progress tracking:** Follow up on assigned tasks more regularly to identify delays.

**Actionable Steps:**
- Break larger user stories into smaller, manageable tasks.
- Agree on priorities and expected starting times during sprint planning.
- Start working on assigned tasks earlier rather than postponing them.
- Review task progress regularly during team meetings.

---

# Sprint 2

## Happiness Meters

|   | João Silva | José Vizcaíno | Pedro Ferreira | Vasco Alves  | Hugo Silva | Maria Sousa |
|---|---|---|---|---|---|---|
| João Silva |  |  |  |  |  |   |
| José Vizcaíno | | | | | | |
| Pedro Ferreira | | | | | | |
| Vasco Alves |  |  |  |  |  | |
| Hugo Silva | | | | | | |
| Maria Sousa | | | | | | |

## Sprint Retrospective

**To Maintain:**

**To Improve:**

**Actionable Steps:**

---

# Sprint 3

## Happiness Meters

|   | João Silva | José Vizcaíno | Pedro Ferreira | Vasco Alves  | Hugo Silva | Maria Sousa |
|---|---|---|---|---|---|---|
| João Silva |  |  |  |  |  |   |
| José Vizcaíno | | | | | | |
| Pedro Ferreira | | | | | | |
| Vasco Alves |  |  |  |  |  | |
| Hugo Silva | | | | | | |
| Maria Sousa | | | | | | |

## Sprint Retrospective

**To Maintain:**

**To Improve:**

**Actionable Steps:**

</details>

## Team 6.2

[Current page](Team-6.2)

<details>
<summary>Read the original page</summary>

<!-- original:30d21175affb927f7123537269165444c51000d6 -->

# Team 6.2: Publications and Venues (VA2)

| Member | Name | GitHub username |
|---|---|---|
| M1 | Francisco Mouta | `Mouta284` |
| M2 | Bernardo Friões | `BernaX453` |
| M3 | Dinis Pinto | `dinisafonsopinto` |
| M4 | Rafael Oliveira | `up202305373` |
| M5 | Gustavo Madureira | `GustavoCMadureira` |

---

# Sprint 0

## Overview

During Sprint 0 our team worked on two prototypes. The publications dashboard and import service was built in `Prototype-1MEIC06T02` (now `Publications-API-repo`), while the shared venues and publications database was built in `Prototype-Publications-Venues-Database` (now `Publications-Venues-Database`). We then moved both features into h.i.

## Product Backlog Items

- (#134) Publications API
- (#135) Import HumanISE publications
- (#160) Publications database

## Happiness Meter

| Face | 😀 | 😐 | ☹️ | 🫥 |
|---|---|---|---|---|
| Meaning | happy | neutral | sad | ghosted |

Each line corresponds to the ratings given by the member in the first column to the members in the remaining columns.

|   | M1 | M2 | M3 | M4 | M5 |
|---|---|---|---|---|---|
| M1 | 😀 | 😐 | 😐 | 😀 | 😀 |
| M2 | | | | | |
| M3 | 😀 | 😐 | 😐 | 😀 | 😀 |
| M4 | 😀 | 😀 | 😐 | 😀 | 😀 |
| M5 | 😀 | 😐 | 😐 | 😀 | 😀 |

# Sprint 1

## Overview

## Happiness Meter

Each line corresponds to the ratings given by the member in the first column to the members in the remaining columns.

|   | M1 | M2 | M3 | M4 | M5 |
|---|---|---|---|---|---|
| M1 | 😀 | 😀 | 😀 | 😀 | 😀 |
| M2 | | | | | |
| M3 | 😀 | 😀 | 😐 | 😀 | 😀 |
| M4 | 😀 | 😀 | 😀 | 😀 | 😀 |
| M5 | 😀 | 😀 | 😀 | 😀 | 😀 |

---

# Sprint 2

</details>

## Team 6.4

[Current page](Team-6.4)

<details>
<summary>Read the original page</summary>

<!-- original:718a569b89b97b84301eca355ac15e821bbe6aa6 -->

# Team 6.4

The team works on Publications and Venues (VA2) in HumanISE. This page records the sprint backlog, delivery evidence and retrospective actions.

| Member | GitHub username | Role |
| --- | --- | --- |
| Miguel Oliveira | [MigFOliv](https://github.com/MigFOliv) | Scrum Master, developer |
| Sofia Cruz | [sophcruz](https://github.com/sophcruz) | Developer |
| Francisco Araújo | [fmbb8](https://github.com/fmbb8) | Developer |
| Luisa Monteira | [up202305199](https://github.com/up202305199) | Developer |

## Sprint 1 — Publications and Venues

3–16 November 2026.

### Sprint Planning

| Story | Assignee | Estimate |
| --- | --- | --- |
| Interact with a specific publication via AI chat [#511](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/511) | fmbb8 | 5 |
| Route Publications and Venues service endpoints through Nginx [#517](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/517) | up202305199 | 5 |
| Interact with all publications via global AI chat [#515](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/515) | MigFOliv | 5 |
| View venue submission rules [#212](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/212) | up202305199 | No estimate recorded |
| Recommend papers by research topics [#149](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/149) | MigFOliv | 5 |
| Email notification service API [#218](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/218) | sophcruz | 3 |
| Set venue notification channel [#508](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/508) | fmbb8 | 3 |

### Sprint Review

| Story | Contributor | Result |
| --- | --- | --- |
| Recommend papers by research topics [#149](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/149) | MigFOliv | Integrated on 16 November. [PR #548](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/548) |
| Interact with a specific publication via AI chat [#511](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/511) | fmbb8 | Done on the board under Sprint 1. Integrated on 24 November, after the sprint ended. [PR #843](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/843) |
| Route Publications and Venues service endpoints through Nginx [#517](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/517) | up202305199 | Done on the board under Sprint 1. Integrated on 17 November, after the sprint ended. [PR #549](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/549) |
| Interact with all publications via global AI chat [#515](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/515) | MigFOliv | Done on the board. Integrated on 24 November, after the sprint ended. [PR #557](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/557) |
| View venue submission rules [#212](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/212) | up202305199 | Done on the board. Integrated on 27 November, after the sprint ended. [PR #832](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/832) |
| Email notification service API [#218](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/218) | sophcruz | Done on the board. [PR #704](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/704) · [PR #705](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/705) |
| Set venue notification channel [#508](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/508) | fmbb8 | Done on the board. Integrated on 22 November. [PR #568](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/568) |

As of 29 November, all seven Sprint 1 stories were marked Done on the board, with 26 estimated points. Several were merged after the sprint ended.

### Sprint Retrospective

We could have been more consistent in how we contributed and communicated throughout the sprint. Updates were sometimes shared late, and checking the board, confirming the status of stories and collecting links for the sprint review often came down to a few people. By the end of the sprint, we had to spend extra time piecing together information that would have been easier to record as the work happened.

For the next sprint, we want everyone to take an active part in keeping the team informed. Each member can update their own stories when something changes, flag blockers early and bring a short summary of their work to the review. A brief check-in halfway through the sprint would give us time to notice gaps and help each other before the deadline.

#### Happiness Meter

| GitHub username | Sprint 1 |
| --- | --- |
| MigFOliv | 😐 |
| fmbb8 | 😐 |
| sophcruz | 😐 |
| up202305199 | 😐 |

## Sprint 2 — Publications and Venues

17–30 November 2026. As of 29 November, the board showed **five of six stories Done (28 of 36 points)**. The remaining story, #898, was In progress (8 points).

### Sprint Planning

The Sprint 2 stories documented below cover publication discovery, citation counts, conference acceptance rates and duplicate venue management.

| Story | Contributor | Estimate |
| --- | --- | --- |
| Search publications by title, author or DOI [#896](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/896) | MigFOliv | 5 |
| Review reported publication issues (admin) [#898](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/898) | up202305199 | 8 |
| Merge duplicate venues (admin) [#899](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/899) | up202305199 | 8 |
| Save publications to a reading list [#900](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/900) | up202305199 (latest board card) | 5 |
| See citation counts and most cited publications [#901](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/901) | fmbb8 | 5 |
| View a conference's acceptance rate [#904](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/904) | MigFOliv | 5 |

### Sprint Review

| Story | Result |
| --- | --- |
| #896 | Merged. Searches the current catalogue by title keywords, partial author name or exact DOI. The final changes combine search with the existing Newest and Most cited options. The PR showed two approvals and four passing checks before merge. [PR #948](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/948) |
| #898 | In progress. Administrators review open publication reports and resolve or reject them with a reason. [Issue #898](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/898) |
| #899 | Done on the board. Provides a preview and merge flow for duplicate venues. [PR #964](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/964) |
| #900 | Done on the board. Researchers can save publications, mark them as read and remove them. [PR #959](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/959) |
| #901 | Merged on 27 November. Displays OpenAlex citation counts and sorts by most cited, with unavailable counts last. A review follow-up added pagination before caching unknown DOIs. [PR #917](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/917) |
| #904 | Merged on 26 November. Shows sourced rates for three ICSE editions and an unavailable state for venues with no recorded rate. The review prompted the API data, shared percentage formatter and tests for both scenarios. [PR #920](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/920) |

### Sprint Retrospective

#### What went well

- The team reviewed both data and UI behavior. Reviews led to API coverage for acceptance rates, improved handling of OpenAlex pagination, and more robust ordering for publications with missing years. [PR #920](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/920) · [PR #917](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/917) · [PR #948](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/948)
- The search and citation features touched the same screen. The integration kept both filtering and citation sorting, with a test that exercises them together. [PR #948](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/948)

#### Impediments

- The self-hosted runner ran out of disk space while restoring the Go cache after #920 was merged. The team disabled cache restoration for the Venue lists job while retaining its vet and test steps. [PR #947](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/947)
- The Compose port guard waited for a self-hosted runner, then passed on #948. A trial with a GitHub-hosted runner could not start because of a billing restriction. [PR #948](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/948) · [PR #968](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/968)

#### What to improve

Communication improved considerably in Sprint 2. We kept up with each other's work more closely, shared updates more regularly and reached out to other teams when our work overlapped. That made it easier to stay informed and coordinate changes across the project.

We also put more effort into following stories through, taking part in reviews and helping resolve blockers. We want to keep that momentum by sharing progress early and keeping the board up to date as work moves forward.

- Coordinate PRs that touch the same files and rerun the affected tests after updating from `main`.
- Include database integration tests for relationships that exist only on the source when moving or merging records.
- Record recurring runner issues with their job logs and identify who can act on them.

#### Proposed action points

| Action | Proposed owner | Check |
| --- | --- | --- |
| Coordinate dependencies during planning | Scrum Master and story owners | Each story with a dependency links to it on the board. |
| Verify data migration edge cases before approval | PR author and reviewer | Migration tests cover shared and source-only relationships. |
| Track repeat CI infrastructure failures | Scrum Master and CI maintainer | Each recurring failure has a linked job log and an owner. |

#### Happiness Meter

😀 Happy · 😐 Neutral · ☹️ Sad

| GitHub username | Sprint 2 |
| --- | --- |
| MigFOliv | 😀 |
| fmbb8 | 😀 |
| sophcruz | 😐 |
| up202305199 | 😀 |

### Integration and deployment

Team 6.4's Sprint 2 increment includes publication search, OpenAlex citation counts, and sourced conference acceptance rates. The linked pull requests document the implementation and its checks. [Search PR #948](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/948) · [Citations PR #917](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/917) · [Acceptance rates PR #920](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/920)

The publication search PR passed all four GitHub checks before merging into `main`. Production deployment of the team's increment remains unverified.


</details>

## Team 7.1

[Current page](Team-7.1)

<details>
<summary>Read the original page</summary>

<!-- original:aaddae2adc2540c5d22d59fc1df89fed37edbdb0 -->

# Sprint 1

## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member | Happiness |
| --- | --- |
| António Ferreira | 2 |
| Tiago Arteiro | 2 |
| Tiago Moreira | 2 |
| Tiago Monteiro | 2 |

## Sprint Retrospective
Overall, Sprint 1 was a neutral experience. Although some development work was completed, the team encountered a few technical difficulties that affected the development process.

### To Maintain
- We were able to overcome the difficulties and develop and deliver most of the features we intended to implement.
- Some of the project's foundations were established and agreed.
- The issues encountered helped identify areas that need further attention.

### To Improve
- Some technical problems slowed down the team's progress.
- The authentication error remains unresolved, preventing us from fully proceeding with certain tasks.
- Better communication and faster resolution of technical issues could help avoid delays in future sprints.

### Actionable Steps
- Follow up on the authentication issue and ensure it is fixed before proceeding with dependent tasks.
- Investigate and resolve the remaining development problems.
- Improve communication when technical issues block progress.
- Continue development once the authentication system is working correctly.


### Final remarks
Sprint 1 was neither particularly successful nor unsuccessful. The team made some progress, but technical difficulties limited the overall development experience. Hopefully, these issues will be resolved in the next sprint, allowing the team to work more efficiently and make better progress.

# Sprint 2

## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member | Happiness |
| --- | --- |
| António Ferreira | |
| Tiago Arteiro |  |
| Tiago Moreira |  |
| Tiago Monteiro |  |

## Sprint Retrospective

### To Maintain:
-

### To Improve:
-

### Actionable Steps
- 

# Sprint 3

## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member | Happiness |
| --- | --- |
| António Ferreira |  |
| Tiago Arteiro |  |
| Tiago Moreira |  |
| Tiago Monteiro |  |

## Sprint Retrospective

### To Maintain:
-

### To Improve:
-

### Actionable Steps
-

</details>

## Team 7.2

[Current page](Team-7.2)

<details>
<summary>Read the original page</summary>

<!-- original:56d62fd2e8da901096e80fcabf8f377c1c5d5d1d -->

# Sprint 1

## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member | Happiness |
| --- | --- |
| Heitor Brandão | 2 |
| Amir Masnavi | 3 |
| Wang Zihan | 3 |
| Ricardo Cardoso | |

## Sprint Review

### Sprint Goal

The main goal of Sprint 1 was to deliver the first part of the **Collaboration Availability** feature in the **People & Teams** Value Area (VA1, Researchers and Teams): a researcher can declare whether they are open to new collaborations, optionally for a period, and other users can see that status when they open the researcher's profile.

The work started from a small standalone version of the feature in our prototype repository, [Prototype_1MEIC07T02](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_1MEIC07T02), which was used to agree on the interface. The feature was then built on top of the shared HumanISE architecture: the backend in the common [People_Teams_Service](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service) and the frontend in the VA1 application of the `h.i` repository.

### Product Increment

During Sprint 1, the main work focused on building the feature end to end on the shared People & Teams architecture, instead of creating a separate service.

The main work completed during the sprint included:

- Defining and documenting the API contract and the database schema for collaboration availability before implementation.
- Adding a new `collaboration_availability` table to the shared People & Teams database, with sample data.
- Implementing the `GET` and `PUT /api/researchers/{id}/collaboration-availability` endpoints in the shared People & Teams Service ([People_Teams_Service #6](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service/pull/6)).
- Supporting three states: Available, Unavailable and Not declared (the default for researchers who never declared their availability).
- Supporting an optional period with a start and an end date, with validation of date ranges.
- Adding a **Collaboration Availability** section to **My Profile**, where the researcher can see their current status and change it ([h.i #883](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/883)).
- Showing the availability status as a coloured badge, together with the period, on other researchers' profiles.
- Connecting the frontend to the new backend endpoints instead of using mock data.

### Completed PBIs

The following PBIs were developed during Sprint 1:

- **[#184](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/184) - Declare Collaboration Availability**
- **[#185](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/185) - Specify Collaboration Availability Period**

The backend for both PBIs was merged into People_Teams_Service. The frontend is in review in `h.i` and will be merged at the start of Sprint 2.

### Validation

The functionality was validated through:

- Unit tests for the availability rules (statuses and date validation).
- Integration tests against PostgreSQL for reading and saving availability.
- HTTP tests for the new endpoints, including error cases (invalid status, invalid period, unknown researcher).
- Automated execution of the backend tests in the People_Teams_Service CI pipeline.
- An end-to-end check of the endpoints against the Docker image of the service.
- Manual testing of the My Profile and researcher profile pages against the backend running locally.

### Feedback and Identified Issues

During the Sprint Review and the validation of the feature, some limitations and improvement opportunities were identified:

- The acceptance criteria of #184 and #185 were completed after the backend had been implemented. They now describe the period as applying to the **Available** status and ask for the status to return to *Not declared* when the period ends, while Sprint 1 implemented the period for the **Unavailable** status. The implementation must be aligned with the final criteria.
- VA1 still has no real signed-in user: My Profile uses a hard-coded current researcher, so the feature cannot yet be tested as different real users, and saving is not yet protected by authorisation.
- The frontend should call the backend only through the HumanISE gateway, as agreed for all Value Areas.
- Frontend tests are still missing.

### Sprint Outcome

The Sprint Goal was partially achieved.
The backend of the feature was completed, tested and merged into the shared People & Teams Service, and the frontend was implemented and opened for review. The frontend merge and the alignment with the final acceptance criteria were moved to Sprint 2. The resulting functionality provides the base for the other Collaboration Availability stories planned for Sprint 2: saving potential collaborators and the availability distribution for team leaders.

## Sprint Retrospective

Sprint 1 was the first sprint in which the team integrated its work into the shared HumanISE platform. It required adapting to the architecture and service boundaries being defined across VA1, including the move of the People & Teams backend from `h.i` to its own repository during the sprint.

### To Maintain

- Clear split of work between backend and frontend, which allowed both parts to progress in parallel.
- Defining and documenting the API contract before implementation.
- Extending the shared People & Teams Service instead of creating new services, following the VA1 agreement.
- Using small prototypes to agree on the interface before integrating.
- Writing backend tests together with the feature.

### To Improve

- The PBIs entered the Sprint Backlog without acceptance criteria, so the implementation did not fully match the criteria written later.
- The frontend pull request was opened late in the sprint, leaving little time for review and integration.
- Active branches were not kept synchronised with `main`.
- Frontend tests were not written together with the feature.

### Actionable Steps

- Agree the acceptance criteria with the Product Owner before a PBI enters the Sprint Backlog.
- Open smaller pull requests earlier in the sprint and request reviews as soon as each part is ready.
- Merge `main` into feature branches regularly.
- Write frontend tests together with each new feature.
- Follow the shared authentication work so the feature can use the real signed-in user.

# Sprint 2

## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member | Happiness |
| --- | --- |
| Heitor Brandão | - |
| Ricardo Cardoso | - |
| Amir Ashkan Masnavi | - |
| Wang Max | - |

## Sprint Review

### Sprint Goal

The main goal of Sprint 2 is to complete and extend the Collaboration Availability feature delivered in Sprint 1.
The planned work includes finishing #184 and #185 (merging the frontend and aligning the availability period with the final acceptance criteria), letting researchers save potential collaborators to a private shortlist ([#186](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/186)), and giving team leaders a view of how declared availability is distributed across researchers ([#187](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/187)).

### Product Increment

_To be completed at the end of Sprint 2._

### Completed PBIs

_To be completed at the end of Sprint 2._

### Validation

_To be completed at the end of Sprint 2._

### Feedback and Identified Issues

_To be completed at the end of Sprint 2._

### Sprint Outcome

_To be completed at the end of Sprint 2._

## Sprint Retrospective

### To Maintain

_To be completed at the end of Sprint 2._

### To Improve

_To be completed at the end of Sprint 2._

### Actionable Steps

_To be completed at the end of Sprint 2._

# Sprint 3

## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member | Happiness |
| --- | --- |
| Heitor Brandão | - |
| Ricardo Cardoso | - |
| Amir Ashkan Masnavi | - |
| Wang Max | - |

## Sprint Review

### Sprint Goal

_To be completed at the beginning of Sprint 3._

### Product Increment

_To be completed at the end of Sprint 3._

### Completed PBIs

_To be completed at the end of Sprint 3._

### Validation

_To be completed at the end of Sprint 3._

### Feedback and Identified Issues

_To be completed at the end of Sprint 3._

### Sprint Outcome

_To be completed at the end of Sprint 3._

## Sprint Retrospective

### To Maintain

_To be completed at the end of Sprint 3._

### To Improve

_To be completed at the end of Sprint 3._

### Actionable Steps

_To be completed at the end of Sprint 3._


</details>

## Team 7.3

[Current page](Team-7.3)

<details>
<summary>Read the original page</summary>

<!-- original:6d55d4b361378aa480acb1f8fa25488a3f0fb5f6 -->

# Sprint 1
## Happiness Meter

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad), 0 (very bad)

| Member                       | Happiness |
| ---------------------------- | --------- |
| Gustavo Silva up202602790    | 3         |
| Rafael Rodrigues up202303855 | 3         |
| Gonçalo Martins up202306967  | 3         |
| Pedro Marques up202306326    | 3         |

## Sprint Review

### Sprint Goal

The main goal of Sprint 1 was to integrate the collaboration-network functionality into the shared HumanISE platform.
The work started from the standalone prototype developed previously, [Prototype_1MEIC07T03](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_1MEIC07T03.git), which served as the initial development base. As the shared `h.i` platform evolved, changes from the common repository were progressively incorporated, and the collaboration functionality was adapted to align with the architecture, services and integration mechanisms being defined across the project.
This allowed the team to transition from an isolated prototype towards the shared HumanISE environment, while also highlighting the importance of keeping development branches closely aligned with the latest `main`.

### Product Increment

During Sprint 1, the main work focused on adapting the collaboration-network prototype to the shared HumanISE architecture.
The initial prototype relied mainly on mock data and frontend-side logic. As the architecture of the platform became clearer, the team replaced this approach with an integration based on the services defined across HumanISE, including the creation of a dedicated [Collaboration Network Service](https://github.com/FEUP-MEIC-DS-2026-27/Collaboration_Network_Service.git).

The main work completed during the sprint included:

- Creating a dedicated Collaboration Network Service for collaboration specific logic.
- Replacing mock-based collaboration data with information retrieved from the shared People & Teams Service.
- Adapting the collaboration backend to the service boundaries defined by the other teams.
- Integrating the Collaboration Network Service through the HumanISE gateway.
- Updating the frontend to consume the new collaboration endpoint instead of relying on prototype data.
- Preserving and adapting the existing collaboration-network interface to work with the integrated backend.
- Adapting authentication and authorization so that protected People & Teams endpoints could be accessed correctly through the collaboration flow.
- Supporting the retrieval of researcher information, direct and indirect connections, shared projects, shared collaborators and research topics through the integrated architecture.
- Validating the complete flow locally using the shared HumanISE environment.

### Completed PBIs

The following collaboration-network PBIs were completed and integrated during Sprint 1:

- **[#84](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/84) - Interactive Collaboration Network and Bridge Visualization**
- **[#85](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/85) - Explore Personal Collaboration Network and Connections**
- **[#86](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/86) - View Supporting Evidence for Researcher Connections**

### Validation

The collaboration functionality was validated through:

- Automated service-level tests for the Collaboration Network Service.
- Integration testing with the shared People & Teams Service.
- Gateway endpoint testing.
- Local integration testing using the Docker-based HumanISE environment.
- End-to-end validation of the collaboration flow, including authentication and role-based access.

The personal collaboration-network functionality and its integration with the shared HumanISE architecture were successfully validated and merged.

### Feedback and Identified Issues

During the Sprint Review and validation of the integrated platform, some limitations and improvement opportunities were identified:

- Some actions or navigation options were still visible to users without the required permissions. Instead of only displaying an authorization error after the user attempts to access the functionality, access restrictions should also be reflected directly in the interface by hiding or disabling unavailable actions when appropriate.
- Some fields available in the shared database did not contain data for all researchers, which limited the information that could be displayed in certain parts of the interface.
- Because several features depend on shared services and data maintained by other teams, the availability and completeness of that data directly affects the collaboration functionality.
- Further validation with different user roles and different researcher records is necessary to ensure consistent behaviour across the application.
  
### Sprint Outcome

The Sprint Goal was achieved.
The sprint represented the transition from a mock-based prototype to an implementation integrated with the shared HumanISE architecture and services.
The resulting collaboration functionality now provides a stable base for the additional filtering, global-network and organisational-unit features planned for Sprint 2.

## Sprint Retrospective

Sprint 1 required the team to adapt the work developed during the prototype phase to the architecture, service boundaries and integration mechanisms being defined across HumanISE.
This process highlighted the importance of coordinating dependencies with other teams, keeping development branches aligned with the shared platform and validating integration decisions early.

### To Maintain

- Effective communication with teams responsible for shared services.
- Reuse of useful frontend concepts from the prototype.
- Separation of collaboration-specific business logic from researcher data ownership.
- Service level and end-to-end testing.
- Use of focused pull requests and code reviews.
- Documentation of important integration decisions.

### To Improve

- Improve early alignment on shared services and integration details.
- Keep active branches more closely synchronized with `main`.
- Consider access control behaviour and shared-data availability earlier during implementation.

### Actionable Steps

- Confirm relevant service contracts and permissions before integrating new functionality.
- Update active branches regularly with the latest `main`.
- Continue validating the feature with different user roles and data scenarios.


# Sprint 2

## Happiness Meter

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad), 0 (very bad)

| Member                       | Happiness |
| ---------------------------- | --------- |
| Gustavo Silva up202602790    | -         |
| Rafael Rodrigues up202303855 | -         |
| Gonçalo Martins up202306967  | -         |
| Pedro Marques up202306326    | -         |

## Sprint Review

### Sprint Goal

The main goal of Sprint 2 is to extend the collaboration-network functionality delivered in Sprint 1, improving how collaboration relationships are explored, filtered and understood by different user roles.
The planned work includes improvements to the individual researcher network, a global collaboration-network view for managers, and organisational-unit filtering for administrators.
The existing individual researcher network should remain available and provide the foundation for these new capabilities.

### Product Increment

_To be completed at the end of Sprint 2._

### Completed PBIs

_To be completed at the end of Sprint 2._

### Validation

_To be completed at the end of Sprint 2._

### Feedback and Identified Issues

_To be completed at the end of Sprint 2._

### Sprint Outcome

_To be completed at the end of Sprint 2._

## Sprint Retrospective

### To Maintain

_To be completed at the end of Sprint 2._

### To Improve

_To be completed at the end of Sprint 2._

### Actionable Steps

_To be completed at the end of Sprint 2._

# Sprint 3

## Happiness Meter

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad), 0 (very bad)

| Member                       | Happiness |
| ---------------------------- | --------- |
| Gustavo Silva up202602790    | -         |
| Rafael Rodrigues up202303855 | -         |
| Gonçalo Martins up202306967  | -         |
| Pedro Marques up202306326    | -         |

## Sprint Review

### Sprint Goal

_To be completed at the beginning of Sprint 3._

### Product Increment

_To be completed at the end of Sprint 3._

### Completed PBIs

_To be completed at the end of Sprint 3._

### Validation

_To be completed at the end of Sprint 3._

### Feedback and Identified Issues

_To be completed at the end of Sprint 3._

### Sprint Outcome

_To be completed at the end of Sprint 3._

## Sprint Retrospective

### To Maintain

_To be completed at the end of Sprint 3._

### To Improve

_To be completed at the end of Sprint 3._

### Actionable Steps

_To be completed at the end of Sprint 3._

</details>

## Team 7.4

[Current page](Team-7.4)

<details>
<summary>Read the original page</summary>

<!-- original:719c4f7caf26f491afbb339f3102a9550b7811e5 -->

# Sprint 1

## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member | Happiness |
| --- | --- |
| Pedro Batista | 2 |
| Miguel  | 3 |
| Gonçalo Calvo | 3 |
| Pedro Araújo | 3 |

## Sprint Retrospective

This retrospective reflects on the team experience throughout the sprint, focusing on feature development, architectural improvements, infrastructure, and cross-team collaboration. The main objective was to expand the functionality of the People & Teams Value Area while improving the integration, maintainability, and deployment of the overall system.

During this sprint, we contributed to the following:

- Consolidation of People & Teams backend services into a unified implementation.
- Discussion with the client (professor) to clarify the expected API route structure, particularly regarding endpoint atomicity and consistency across services.
- Implementation and integration of the API Gateway.
- Improvements to the Docker Compose configuration to facilitate deployment.
- Collaboration through pair programming with the member of other team in charge for the deploy to support the deployment process.
- Implementation of a CI workflow for the People & Teams backend service.
- Review of multiple pull requests to improve code quality and architectural consistency.
- Investigation and clarification of the authentication mechanisms due to the lack of existing documentation.
- Development and testing of backend functionalities.
- Continuous communication with our Product Owner and other Scrum Masters to coordinate and facilitate the integration of existing functionalities with the new unified backend.
- Cross-team collaboration to resolve integration and architectural challenges.

Despite the progress achieved, the accumulation of cross-team responsibilities and infrastructure-related tasks led to an uneven workload distribution. This highlighted the need for clearer ownership, better documentation, and improved coordination between teams.

Following the Sprint Review, discussions were held with other Product Owners to request the identification of one volunteer from each class group to collaborate with our team as authentication specialists. The aim is to establish a dedicated cross-team group responsible for coordinating authentication, ensuring consistency across the system, sharing technical knowledge, and distributing responsibilities more effectively.

### To Maintain
- Proactive communication with Product Owners, Scrum Masters, and other teams to ensure successful integration.
- Collaboration and knowledge sharing through pair programming and technical discussions.
- Constructive pull request reviews to ensure code quality and architectural consistency.
- Continuous improvement of shared infrastructure and deployment processes.
- Direct communication with the client to clarify technical and architectural requirements.
- Proactive identification and resolution of cross-team integration issues.
- Focus on maintainability, consistency, and scalability across the system.
- Willingness to support other teams in resolving technical challenges.

### To Improve
- More balanced workload distribution within and across teams, avoiding excessive reliance on individual team members.
- Clearer ownership and allocation of shared technical responsibilities.
- Better documentation of shared services, authentication mechanisms, and architectural decisions.
- Earlier alignment between teams on architectural and integration requirements.
- Improved coordination when introducing changes that affect multiple teams.
- Greater involvement of other teams in shared infrastructure and integration tasks.
- Earlier identification and communication of cross-team dependencies and blockers.
- More consistent adherence to agreed architectural standards and API conventions.
- Better distribution of knowledge across teams to avoid dependency on individual specialists.
- Excessively large pull requests from other teams, making the review process time-consuming and difficult.
- Lack of meaningful pull request descriptions and context, making it difficult to understand the purpose and impact of changes.
- Insufficient documentation of complex code changes, increasing the effort required for code reviews.

### Actionable Steps
- Establish a cross-team group of authentication specialists, with one volunteer from each class group working alongside our team.
- Define and document a common authentication strategy across all Value Areas.
- Assign clear owners to shared infrastructure and cross-team integration tasks.
- Distribute technical responsibilities more evenly to prevent individual workload accumulation.
- Document shared architectural decisions, API conventions, and deployment procedures in the GitHub Wiki.
- Communicate breaking changes and integration requirements to the affected teams before implementation.
- Coordinate with Product Owners and Scrum Masters to ensure that cross-team dependencies are identified and addressed during Sprint Planning.
- Organize short knowledge-sharing sessions to reduce dependency on individual team members.
- Review the agreed actions during the next Sprint Retrospective to assess their effectiveness.
- Encourage teams to submit smaller, focused pull requests with a clearly defined scope.
- Establish a common pull request template requiring a description of changes, related issues, testing evidence, and potential impact on other services.
- Require adequate explanations for complex or significant architectural changes.
- Encourage teams to review their own changes before requesting external reviews.
- Distribute pull request review responsibilities more evenly across team members.

### Final Remarks

Overall, the sprint demonstrated significant progress in feature development, architectural consistency, and system integration. Proactive communication, knowledge sharing, and collaboration across teams were essential to achieving these results.

However, the sprint also highlighted challenges regarding workload distribution, ownership of shared technical responsibilities, insufficient documentation, and the complexity of cross-team code reviews.

Moving forward, the focus should be on establishing clearer responsibilities, improving documentation, encouraging smaller and better-documented pull requests, and distributing technical knowledge across teams.

The goal is to maintain the team's proactive and collaborative approach while ensuring a more sustainable workload and reducing dependency on individual team members.

# Sprint 2

## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member | Happiness |
| --- | --- |
| Pedro Batista | - |
| Miguel  | - |
| Gonçalo Calvo | - |
| Pedro Araújo | - |

## Sprint Retrospective

### To Maintain:
-

### To Improve:
-

### Actionable Steps
- 

# Sprint 3

## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member | Happiness |
| --- | --- |
| Pedro Batista | - |
| Miguel  | - |
| Gonçalo Calvo | - |
| Pedro Araújo | - |

## Sprint Retrospective

### To Maintain:
-

### To Improve:
-

### Actionable Steps
-

</details>

## Team 7.5

[Current page](Team%E2%80%907.5)

<details>
<summary>Read the original page</summary>

<!-- original:31fcdfb73588fa051ee0dbcf88fabe1efeaf3648 -->

# Sprint 1
## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member |  Happiness |
| ------ | ---------- |
| Luís Bento | 3 |
| Gonçalo Santos | 3 |
| Sara Ribeiro | 3 |
| Lucas Alfonsi | 3 |

## Sprint Retrospective

Sprint 1 focused on delivering the Management Indicators feature in the People & Teams area: View distribution of researchers and teams across locations (#235), the workforce indicators summary (#240), colour-coded indicator statuses (#241), the prioritised list of items needing attention (#242) and the configuration of indicator thresholds and status rules (#243). By the end of the sprint the team had also moved the People & Teams backend from h.i to the People_Teams_Service repository. Below we reflect on what worked well, what slowed us down and what we will change in the next sprint.

### To Maintain

- **Clear split of work by User Story:** each member owned one part of the Management Indicators feature (#235 locations distribution, #240 workforce indicators, #241/#243 indicator status and thresholds, #242 prioritised attention list). This let us work in parallel with few dependencies between us.
- **Delivering the full Sprint Goal:** all planned stories reached a working state and were integrated into the Management Indicators tab by the end of the sprint.
- **Defined API contracts before integrating:** the indicators and indicator-status clients validate the responses against an agreed shape, which made frontend–backend integration predictable and gave the page proper error states.
- **Testing alongside features:** unit and component tests were written for the indicator status, the thresholds dialog and the attention list.
- **Code review before merging:** review comments (focus handling, threshold precision, heading levels) were addressed before merge, which improved quality and accessibility.
- **Good team communication:** problems were raised early and solved together, which is reflected in everyone's happiness level.

### To Improve

- **Frequent merge conflicts:** long-lived branches and late merges with `main` caused several conflict-resolution commits, especially near the end of the sprint.
- **Integration left for the end of the sprint:** the stories were developed separately and only combined in the last days, which put pressure on the final integration (#716).
- **Hardcoded data in the frontend:** the attention list (#242) still generates its alerts, urgency rules and prioritisation in the browser from static data, instead of getting them from the People & Teams service. The same happens with the current user's roles.
- **Late repository migration:** moving the People & Teams backend from h.i to the People_Teams_Service repository happened at the very end of the sprint, adding risk close to the deadline.
- **Commit messages and branch naming:** some commits ("fix", "Merge", "Conflicts") don't describe the change and don't reference the User Story.
 - **Unclear requirements and missing data model for Locations:** it was difficult to start developing parts of the #235 Locations tab because we had no clear specification of what was supposed to be shown, and there were no tips or information about which location fields existed or which database tables held them. We should have insisted more with the Product Owner (P.O.) to talk to the people responsible for the backend to clarify and obtain the relevant data early on.

### Actionable Steps

- **Merge `main` into feature branches at least every two days** and open smaller Pull Requests to reduce conflicts.
- **Integrate continuously:** merge each User Story into `main` as soon as it is reviewed, instead of waiting for the end of the sprint, and keep a short integration check in the mid-sprint meeting.
- **Align with the P.O. and backend responsibles earlier:** proactively insist with the P.O. to coordinate with the backend team whenever acceptance criteria, required fields, or database tables are unclear before starting frontend development.
- **Create and prioritise a technical debt item** to move the attention list generation and prioritisation to the People & Teams service, and to stop using the hardcoded current user and roles.
- **Plan infrastructure changes (e.g. repository migrations) at the start of the sprint** and include them explicitly in the Sprint Backlog.
- **Follow Conventional Commits and reference the User Story number** in every commit and PR (e.g. `feat(va1): ... (#242)`).
- **Agree on the API contract for each new story during Sprint Planning,** before development starts.

## Final Remarks
Overall, Sprint 1 was a positive sprint for the team: we delivered the planned User Stories, integrated them into a single Management Indicators area and kept a good working relationship. Everyone rated their happiness at 3 (good). The main lessons are about how we integrate our work rather than what we built: merging earlier and more often, and planning infrastructure changes from the start, should make the next sprint smoother. In Sprint 2 we will pay off the technical debt we found, especially the hardcoded data in the frontend.

# Sprint 2
## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member |  Happiness |
| ------ | ---------- |
| Luís Bento |  |
| Gonçalo Santos |  |
| Sara Ribeiro |  |
| Lucas Alfonsi |  |

## Sprint Retrospective

### To Maintain

### To Improve

### Actionable Steps

# Sprint 3
## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member |  Happiness |
| ------ | ---------- |
| Luís Bento |  |
| Gonçalo Santos |  |
| Sara Ribeiro |  |
| Lucas Alfonsi |  |

## Sprint Retrospective

### To Maintain

### To Improve

### Actionable Steps



</details>
