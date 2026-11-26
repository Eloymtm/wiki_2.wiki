## Sprint 1 – Review and retrospective

### Sprint review: Work and individual contributions

| Member | Issue / Pull Request | Contribution |
| --- | --- | --- |
| **David Rodrigues** | [h.i#97](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/97), [h.i#710](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/710) | Implemented the membership-management screen with start- and end-date pickers. His work is part of the frontend PR, which also includes management-screen tests. The PR was still open when checked on 26 November. |
| **Felipe Coqueiro** | [h.i#98](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/98), [h.i#547](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/547) | Implemented the team-composition timeline in VA1, including team selection, date-range filters, Shell proxy routing, and unit and browser tests. The timeline initially used mock history data while the membership-history API was being developed. |
| **Francisco Gouveia** | [h.i#97](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/97), [People_Teams_Service#4](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service/pull/4) | Implemented the membership-management backend: endpoints to create, list, update, and end memberships; a database migration; validation to prevent overlapping membership periods; and tests. The PR was merged. |
| **Gonçalo França** | [h.i#710](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/710) | Added shared API-call services for the membership-management and membership-history pages, along with integration tests. His GitHub commit author is `gdgf05`. |
| **João Belchior** | [h.i#96](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/96), [h.i#471](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/471); [h.i#95](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/95), [h.i#665](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/665) | Built the create/edit teams directory, including search, research-area filters, form validation, role-based controls, and tests in #471. In #665, added the admin-only team-import interface with CSV/JSON upload, preview, confirmation, import history, and documentation. The import PR provided a frontend mock and API contract; it did not implement the backend import API. |
| **Tomás Esteves** | [h.i#98](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/98), [People_Teams_Service#12](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service/pull/12) | Implemented backend temporal queries for team composition: who belonged to a team on a given date, and which members joined or left during a date range. Added model, API, and database integration tests, including cases for open memberships and same-day changes. |

### Sprint item results

| Issue | Result |
| --- | --- |
| [h.i#97](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/97) Manage Team Memberships with Start and End Dates | Backend PR [People_Teams_Service#4](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service/pull/4) was merged. Frontend PR [h.i#710](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/710) was still open when checked on 26 November. |
| [h.i#98](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/98) View Team Composition Changes Over Time | Backend PR [People_Teams_Service#12](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service/pull/12) and timeline PR [h.i#547](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/547) were merged. The issue itself was still open when checked. |
| [h.i#434](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/434) Merge feature “Create and Edit Formal Teams and Details” | Related feature PR [h.i#471](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/471) was merged. Issue #434 itself was still open when checked. |

## Sprint retrospective

### To maintain

- **Clear task division:** Tomás said the team divided work into clear areas, helping each member focus on their implementation. Gonçalo also confirmed that the division of work was clear.
- **Open communication within the team:** Tomás described communication as easy and consistent.
- **Focused work when tasks were clear:** Francisco said well-defined tasks allowed everyone to concentrate and that the team’s internal work went smoothly.
- **Good development practices:** The team used feature branches and pull requests, and worked on tests and documentation alongside implementation.
- **Cross-stack collaboration:** The sprint involved backend membership management, frontend date-based membership screens, temporal history queries, and a team-composition timeline.

### To improve

- **Visibility of each other’s work:** Tomás noted that, despite easy communication, team members did not always know what others were implementing or the project’s overall status.
- **Branching strategy:** Gonçalo said it was unclear whether everyone should work on a shared branch or create individual branches.
- **Pull request reviews:** Felipe identified slow reviews, unclear reviewer assignment, and insufficient follow-up. Some PRs became outdated and conflicted with `main`.
- **Cross-team coordination:** Francisco noted that some problems came from the application and communication between teams. Felipe also described uncertainty caused by dependencies on other groups, including authentication.
- **End-to-end integration:** Some work depended on mock data or an API contract before the corresponding backend was available.

### Actionable steps

| # | Action | Owner |
| :---: | --- | --- |
| 1 | Post regular task updates with the current status, PR link, completed work, and blockers so everyone can follow the whole project. | Whole team |
| 2 | Assign a reviewer whenever a PR is opened and agree on a reasonable review turnaround time. | PR author and assigned reviewer |
| 3 | Keep PRs and branches up to date; review and merge continuously to reduce obsolete PRs and conflicts with `main`. | Whole team |
| 4 | Identify cross-team dependencies, such as authentication, at the beginning of the sprint. Record the responsible team, API contract, and expected delivery. | Relevant task owners and dependent teams |
| 5 | Coordinate frontend, backend, and API work early, and verify integration against the real service rather than only mock data. | Owners of the related feature |
| 6 | After PRs are merged, check that the corresponding issues and tasks have the correct status on the Scrum board. | Whole team |
| 7 | Agree on and document the branching strategy at the beginning of the sprint, clarifying when to use individual branches or a shared feature branch and how changes will be integrated. | Whole team |

### Happiness meter

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad), 0 (very bad)

| Member | Happiness | Basis |
| --- | :---: | --- |
| David Rodrigues | - | No individual retrospective comment provided. |
| Felipe Coqueiro | 2 | Reported significant difficulties with PR reviews, stale branches, cross-team dependencies, and uncertainty about what to do next. |
| Francisco Gouveia | 3 | Said the team’s task division and internal work went well, although there were some wider application and inter-team communication problems. |
| Gonçalo França | 3 | Estimated from his positive assessment of task division, with uncertainty about whether the team should use a shared branch or individual branches. |
| João Belchior | - | No individual retrospective comment provided. |
| Tomás Esteves | 3 | Described communication and task division positively, while identifying team-wide visibility and organization as areas to improve. |