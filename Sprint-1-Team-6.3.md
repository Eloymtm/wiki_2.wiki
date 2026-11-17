# Sprint 1: Team 1MEIC06 (6.3), Publications and Venues

Sprint 1 ran from 9 to 23 November 2026. Team 6.3 works in the Publications and Venues value area, together with 1MEIC03.

## Sprint Planning

Planning Two moved six stories from the Product Backlog to the Sprint Backlog, ordered from most to least relevant to the venues work already done. They were estimated in Fibonacci story points (52 in total).

| Story | Points |
|---|---|
| [#217](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/217) Toggle venue attendance status | 13 |
| [#220](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/220) Filter attended venues history by role | 5 |
| [#216](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/216) Import catalog venue dataset | 8 |
| [#148](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/148) Notify new edition of followed venue | 13 |
| [#219](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/219) External calendar integration API | 13 |
| [#209](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/209) View one-sentence venue summary | 5 |

The estimate of #217 was raised from 8 to 13 during the sprint, because it needed the login, the gateway, the backend and the frontend.

## Sprint Review

Delivered:

- **#217 Toggle venue attendance status** is in Done. Signed-in users mark a venue as Interested or Attending, optionally private, from the Venues list and the venue page, which shows the public counts and the colleagues who are attending, by name. Pull request [#550](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/550), and the colleague names in a follow-up commit.
- The final state of #220, #216, #148, #219 and #209 will be added at the end of the sprint (23 November).

Left out of #217: the scenario that saves the status "for my personal calendar". It depends on the calendar stories of other teams ([#448](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/448), [#526](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/526)), and it is not clear which page the Product Owner meant. To be agreed with the Product Owner.

The feedback of the Product Owner and the teachers will be recorded here after the review.

## Sprint Retrospective

### What went well

- The attendance story was tested end to end with the real shell, login and gateway before it was merged, which found two real problems (a gateway route that broke every app container, and a missing secret in the local setup).

### What to improve

- The gateway change (#549, needed before the platform could stop exposing service ports) waited about three days for a review and a merge, and blocked our protected route.

### Impediments

The impediments registered on the board with the "impediment" tag will be listed here at the end of the sprint.

### Action points (verifiable)

Each action has an owner and a check, so it can be verified at the next retrospective. To be agreed with the team.

| Action | Owner | Check |
|---|---|---|
| Every pull request of the team gets a review from another member, recorded on GitHub, before it is merged | To be assigned | Number of merged team pull requests without a review: 0 |
| Changes to the shared gateway or Docker setup are checked by starting the stack before merging | To be assigned | The pull request description says what was started and tested |
| Commit work in small steps along the sprint, not close to the deadline | To be assigned | Commits spread over at least 3 days of the sprint |

## Happiness Meter

The happiness meter of each member for this sprint will be added at the end of the sprint.
