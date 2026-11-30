# Sprint 1 – Strategic Goals and Indicators

## Sprint Planning

**Sprint goal:** Deliver end-to-end progress tracking and automated tests for our assigned Strategic Commitment 1 key indicators, add objective progress date-range filtering, and stabilize the shared Kafka messaging infrastructure.

During the practical class on **5 November 2026**, we selected our initial user stories for this sprint and moved them from the `Product Backlog` to the `Sprint Backlog`. During the sprint, we also picked up `#417` and added three items (`#531`, `#580`, `#657`) to address shared Kafka stability and objective history filtering. Each item was estimated in story points on the Scrum board.

| User Story | Points |
| --- | :---: |
| [h.i#258](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/258) Progress towards target 1.1.2 | 4 |
| [h.i#260](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/260) Progress towards target 1.1.4 | 5 |
| [h.i#261](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/261) Progress towards target 1.2.2 | 3 |
| [h.i#262](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/262) Progress towards target 1.2.3 | 5 |
| [h.i#263](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/263) Progress towards target 1.3.1 | 4 |
| [h.i#264](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/264) Progress towards target 1.4.1 | 3 |
| [h.i#265](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/265) Progress towards target 1.4.2 | 4 |
| [h.i#266](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/266) Progress towards target 1.5.1 | 4 |
| [h.i#417](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/417) Points in graph point to event | 3 |
| [h.i#531](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/531) Improve shared Kafka broker stability and recovery | 5 |
| [h.i#580](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/580) Filter objective progress history by date range | 8 |
| [h.i#657](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/657) Migrate the shared Kafka broker to KRaft | 5 |
| **Total** | **53** |

## Sprint Review

These results come from the Scrum board on **19 November 2026**, during our sprint review with the professor in the practical class.

| User Story | Points | Result | Pull Request |
| --- | :---: | --- | --- |
| [h.i#258](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/258) Progress towards target 1.1.2 | 4 | Done | [Strategic_alignment#6](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/6) |
| [h.i#260](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/260) Progress towards target 1.1.4 | 5 | Done | [Strategic_alignment#13](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/13) |
| [h.i#261](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/261) Progress towards target 1.2.2 | 3 | Done | [Strategic_alignment#10](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/10), [h.i#528](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/528) |
| [h.i#262](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/262) Progress towards target 1.2.3 | 5 | Done | [Strategic_alignment#29](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/29) |
| [h.i#263](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/263) Progress towards target 1.3.1 | 4 | Done | [Strategic_alignment#7](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/7) |
| [h.i#264](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/264) Progress towards target 1.4.1 | 3 | Done | [Strategic_alignment#27](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/27) |
| [h.i#265](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/265) Progress towards target 1.4.2 | 4 | Done | [Strategic_alignment#8](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/8) |
| [h.i#266](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/266) Progress towards target 1.5.1 | 4 | Done | [Strategic_alignment#9](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/9) |
| [h.i#417](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/417) Points in graph point to event | 3 | Carried over to Sprint 2 | [Strategic_alignment#30](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/30) |
| [h.i#531](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/531) Improve shared Kafka broker stability and recovery | 5 | Done | [h.i#528](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/528) |
| [h.i#580](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/580) Filter objective progress history by date range | 8 | Done | [Strategic_alignment#23](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/23) |
| [h.i#657](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/657) Migrate the shared Kafka broker to KRaft | 5 | Done | [h.i#658](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/658) |

### Sprint Metrics

| Metric | Value |
| --- | :---: |
| Planned story points | 53 |
| Completed story points | 50 |
| Accepted story points | 0 (11 items in `Done`, pending PO move to `Accepted` on the board) |
| User stories carried over | 1 ([h.i#417](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/417)) |

**Issues during the sprint:** The shared Kafka broker experienced memory and stability problems under simulation load, which required opening an impediment ([h.i#531](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/531)) to cap heap usage and add auto-restart policies, followed by a tech debt item ([h.i#657](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/657)) to migrate the broker from ZooKeeper to KRaft mode. Additionally, [h.i#417](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/417) had its pull request ([Strategic_alignment#30](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/30)) opened on 18 November and approved before the review, but was not merged in time and had to be carried over to Sprint 2.

## Sprint Retrospective

### What Went Well
- Communication was much better than in Sprint 0. Talking regularly within the team and with other Strategic Alignment groups helped us coordinate changes across `Strategic_alignment` and `h.i` cleanly.
- We completed all 8 initially planned target user stories ([h.i#258](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/258), [h.i#260](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/260)–[h.i#266](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/266)) with automated tests and Kafka ingestion, plus 3 mid-sprint items ([h.i#531](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/531), [h.i#580](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/580), [h.i#657](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/657)), totaling 50 story points.
- Working in focused pairs across the six members of the group kept test suites and calculation logic consistent across indicators.
- Shared Kafka infrastructure issues were tracked explicitly as an impediment and tech debt on the Scrum board and resolved cleanly.

### What Could Be Improved
- Frontend user stories (such as [h.i#417](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/417) and [h.i#580](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/580)) did not include mockups at planning time, which made the expected UI result less clear.
- Pull request merges piled up on 18 November ahead of the 19 November classroom review. Several PRs opened and approved on 11–12 November waited until the final day to be merged, and [Strategic_alignment#30](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/30) missed the sprint review cutoff.
- Some pull requests ([Strategic_alignment#10](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/10), [Strategic_alignment#13](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/13), [Strategic_alignment#23](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/23), [Strategic_alignment#27](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/27), and [h.i#528](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/528)) were merged into `main` without a recorded peer approval.
- Not all pull requests linked their `h.i` issues using `Closes FEUP-MEIC-DS-2026-27/h.i#N`, reducing traceability on the Scrum board.
- Story point estimates occasionally used non-Fibonacci numbers (`4`), and completed stories were left in `Done` instead of confirming `Accepted` status with the PO during review.

### Action Items

| # | Action | Owner |
| :---: | --- | --- |
| 1 | Attach a mockup or clear UI acceptance criteria to every frontend user story before implementation starts | Whole team |
| 2 | Merge approved pull requests continuously instead of batching merges on the final day of the sprint | Whole team |
| 3 | Require at least one approved peer review before merging any pull request into `main` | Whole team |
| 4 | Reference the corresponding `h.i` issue (`Closes FEUP-MEIC-DS-2026-27/h.i#N`) in every pull request description | Whole team |
| 5 | Estimate strictly on the Fibonacci scale and verify `Done` to `Accepted` transitions with the PO during sprint review | Whole team |

## Happiness Meter

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad), 0 (very bad)

| Member | Git username | Sprint 1 |
| --- | --- | :---: |
| Ana Beatriz Pinto | `anabspinto` | 3 |
| Dinis Silva | `DinisBSilva` | 3 |
| Eduardo Brito | `EDbrito-99` | 3 |
| João Ferreira | `Forreca05` | 3 |
| João Marques | `jPMm7` | 3 |
| Micael Rotaru | `Celllier` | 3 |

---

# Sprint 2 – Strategic Goals and Indicators

## Sprint Planning

**Sprint goal:** Improve the Strategic Alignment dashboard visualizations and usability (redesigned overview page, spider and stacked charts, interactive event drill-down, tabular view, and data freshness timestamps) while integrating real publication metrics from VA2 and adding validation for suspicious measurement values.

After presenting our Sprint 1 work to the professor in the practical class on **19 November 2026**, we went to the Scrum board to select the user stories and tasks allocated to Team 1.2 for Sprint 2, alongside carrying over [h.i#417](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/417) from Sprint 1.

| User Story | Points | Notes at planning |
| --- | :---: | --- |
| [h.i#375](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/375) Publications count from the Publications API | 5 | High value; integrates VA2 Publications API (`Forreca05`, `jPMm7`) |
| [h.i#417](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/417) Points in graph point to event | 3 | Carried over from Sprint 1; PR [Strategic_alignment#30](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/30) open (`anabspinto`) |
| [h.i#489](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/489) Detect suspicious measurement values | 5 | High value; data-entry validation warnings (`Forreca05`, `jPMm7`) |
| [h.i#774](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/774) View Data Last Updated Information | 2 | Medium value; in progress (`Forreca05`, `jPMm7`) |
| [h.i#781](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/781) View Measurement Values in a Tabular Format | 3 | Medium value; tabular history view (`Forreca05`, `jPMm7`) |
| [h.i#788](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/788) Create stacked chart for Strategic Commitment | TBD | Task; not yet estimated on board; PR [Strategic_alignment#47](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/47) open (`EDbrito-99`) |
| [h.i#800](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/800) Rearrange Strategic Alignment face page | 8 | Task; completed early via [Strategic_alignment#40](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/40) (`Celllier`, `DinisBSilva`) |
| [h.i#809](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/809) Add spider chart to face page | 13 | User Story; completed early via [Strategic_alignment#46](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/46) (`Celllier`, `DinisBSilva`) |
| **Total** | **39+** | 39 estimated points across 7 items; [h.i#788](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/788) still needs an estimate |

### Risks at planning
- **Cross-value-area dependency ([h.i#375](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/375)):** Consuming live publication metrics from VA2's Publications API depends on the stability of its API contract and gateway routing.
- **Unestimated work ([h.i#788](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/788)):** Starting implementation before estimating story points on the Scrum board can distort sprint capacity tracking.
- **Validation edge cases ([h.i#489](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/489)):** Detecting suspicious measurement values across different indicator target types requires clear alignment with the PO on warning thresholds.
- **Review discipline:** Ensuring every Sprint 2 pull request receives a peer approval before merging (including keeping carried-over [Strategic_alignment#30](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/30) and [Strategic_alignment#47](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/47) moving smoothly).

## Sprint Review

Progress as of 29 November 2026. The team will record the sprint outcome and Product Owner acceptance at the review.

| User Story | Points | Result | Pull Request |
| --- | :---: | --- | --- |
| [#375](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/375) Publications count from the Publications API | 5 | Merged on 28 November. Compose runs the Publications API import for indicators 1.1.1, 1.1.2, and 1.1.5. | [h.i#918](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/918) |
| [#417](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/417) Points in graph point to event | 3 | Issue open. Carried over from Sprint 1. | [Strategic_alignment#30](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/30) |
| [#774](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/774) View Data Last Updated Information | 2 | Issue closed on 27 November. | |
| [#788](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/788) Create stacked chart for Strategic Commitment | TBD at planning | Issue closed on 27 November. The linked PR merged. | [Strategic_alignment#47](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/47) |

## Sprint Retrospective

### Review of Sprint 1 Action Items

Record the results of these checks and the team's new action items during the Sprint 2 retrospective.

| # | Action | Result |
| :---: | --- | --- |
| 1 | Mockups / UI acceptance criteria for frontend user stories | |
| 2 | Continuous merging throughout the sprint | |
| 3 | Peer-approved reviews before merging | |
| 4 | Linking `h.i` issues in every PR description | |
| 5 | Fibonacci estimates and `Done` to `Accepted` checks with the PO | |

## Happiness Meter

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad), 0 (very bad)

| Member | Git username | Sprint 1 | Sprint 2 |
| --- | --- | :---: | :---: |
| Ana Beatriz Pinto | `anabspinto` | 3 | |
| Dinis Silva | `DinisBSilva` | 3 | |
| Eduardo Brito | `EDbrito-99` | 3 | |
| João Ferreira | `Forreca05` | 3 | |
| João Marques | `jPMm7` | 3 | |
| Micael Rotaru | `Celllier` | 3 | |

The Sprint 2 ratings are pending.
