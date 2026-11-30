# Original Wiki · Teams 1–5

[Original Wiki index](Original-Wiki) · Snapshot from 29 November 2026 (6ac2471)

Expand a page to read its original text.

## Sprints 01MEIC03T05

[Current page](Sprints-01MEIC03T05)

<details>
<summary>Read the original page</summary>

<!-- original:c3138e62466dce51f6920b07b0765d9093491996 -->

# Sprints - 01MEIC03T05

## Happiness Meter

Scale: 😀 (good), 😐 (neutral), 🙁 (bad) , 🫥 (ghost)

| Member | Sprint 1 |
| --- | --- |
| António Pereira |😀
| Casemiro Medeiros |😀
| Guilherme Triães |😀
| Lucas Fernandes |😀

## Sprint 1

### Planning

| Code | US | Points |
| --- | --- | --- |


### Review

<!-- compare planned vs done -->

## Retrospective

<!-- TODO -->


</details>

## Team 1.2

[Current page](Team-1.2)

<details>
<summary>Read the original page</summary>

<!-- original:a4b5df73badd3b381c268220c6d3722bd956f128 -->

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
- Pull request merges piled up right before the review on 18 November: several PRs opened and approved on 11–12 November waited until the final day to be merged, and [Strategic_alignment#30](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/30) missed the sprint review cutoff.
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

| User Story | Points | Notes |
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

### Risks
- **Cross-value-area dependency ([h.i#375](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/375)):** Consuming live publication metrics from VA2's Publications API depends on the stability of its API contract and gateway routing.
- **Unestimated work ([h.i#788](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/788)):** Starting implementation before estimating story points on the Scrum board can distort sprint capacity tracking.
- **Validation edge cases ([h.i#489](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/489)):** Detecting suspicious measurement values across different indicator target types requires clear alignment with the PO on warning thresholds.
- **Review discipline:** Ensuring every Sprint 2 pull request receives a peer approval before merging (including keeping carried-over [Strategic_alignment#30](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/30) and [Strategic_alignment#47](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/pull/47) moving smoothly).

## Sprint Review

_To be completed at the end of the sprint._

| User Story | Points | Result | Pull Request |
| --- | :---: | --- | --- |
| | | | |

## Sprint Retrospective

### Review of Sprint 1 Action Items

| # | Action | Result |
| :---: | --- | --- |
| 1 | Mockups / UI acceptance criteria for frontend user stories | |
| 2 | Continuous merging throughout the sprint | |
| 3 | Peer-approved reviews before merging | |
| 4 | Linking `h.i` issues in every PR description | |
| 5 | Fibonacci estimates and `Done` to `Accepted` checks with the PO | |

### What Went Well
-

### What Could Be Improved
-

### Action Items

| # | Action | Owner |
| :---: | --- | --- |
| | | |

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


</details>

## Team 2.2

[Current page](Team-2.2)

<details>
<summary>Read the original page</summary>

<!-- original:58bf9125f1c8a2439d91377ae410be94081f6ce9 -->

# Sprint 1

## Sprint Review

Sprint 1 ran from 9 to 23 November 2026. Team 2.2 builds project search for the Projects, Consortia & Grants value area (VA3).

We took 7 items into the sprint, worth 34 points. The Product Owner accepted all 7, so we delivered 34 of 34 points. The work spans four repositories, [h.i](https://github.com/FEUP-MEIC-DS-2026-27/h.i), [Search-Service](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service), [Kafka](https://github.com/FEUP-MEIC-DS-2026-27/Kafka) and [Projects-Service](https://github.com/FEUP-MEIC-DS-2026-27/Projects-Service).

### Delivered items

| Item | Type | Value | Points | Pull requests |
| --- | --- | --- | --- | --- |
| [h.i#513](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/513) Publish the Search Service as a Docker image | Task | Medium | 5 | [Search-Service#9](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/9), [h.i#512](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/512) |
| [h.i#519](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/519) Project filter search | User Story | Medium | 3 | [Search-Service#13](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/13), [h.i#555](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/555) |
| [Search-Service#15](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/issues/15) Elastic search | Task | Low | 3 | [Search-Service#16](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/16) |
| [h.i#597](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/597) Search Service architecture | Task | High | 5 | [h.i#595](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/595), wiki page [Projects, Grants and Events API](https://github.com/FEUP-MEIC-DS-2026-27/h.i/wiki/Projects,-Grants-and-Events-API) |
| [h.i#603](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/603) Projects Service with its database | Task | Medium | 5 | [Projects-Service#1](https://github.com/FEUP-MEIC-DS-2026-27/Projects-Service/pull/1), [h.i#610](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/610), [h.i#650](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/650) |
| [h.i#602](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/602) Shared Kafka repository with a random events publisher | Task | Medium | 5 | [Kafka#1](https://github.com/FEUP-MEIC-DS-2026-27/Kafka/pull/1), [Kafka#2](https://github.com/FEUP-MEIC-DS-2026-27/Kafka/pull/2), [Kafka#3](https://github.com/FEUP-MEIC-DS-2026-27/Kafka/pull/3), [h.i#664](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/664) |
| [Search-Service#19](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/issues/19) Kafka consumer in the Search Service | Task | High | 8 | [Search-Service#17](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/17), [Search-Service#18](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/18) |
| Total | | | 34 | |

### What changed in the product

Before this sprint, the Search Service kept its own copy of 75 mock projects in Postgres. Search results never changed unless someone edited that copy.

Now the Projects Service owns project data, with create, read, update and delete under `/api/projects`. On startup the Search Service reads every project from it and indexes them in Elasticsearch. After that it follows the Kafka `projects` topic and applies each create, update and delete as it arrives. A change to a project shows up in search without restarting anything.

```mermaid
flowchart LR
    UI[VA3 search page] --> GW[API gateway]
    GW --> SS[Search Service]
    GW --> PS[Projects Service]
    PS --- PDB[(Postgres)]
    SS --- ES[(Elasticsearch)]
    SS -- reads all projects on startup --> PS
    PES[post-events-service] -- projects topic --> K[(Kafka)]
    K -- search-service consumer group --> SS
```

Other changes users and other teams can see:

- The VA3 search page filters projects by date and status.
- The frontend reaches search and projects through the API gateway.
- Search and projects ship as Docker images, and the h.i compose file pulls the published tags.
- The Kafka repository runs a shared broker that any group can join with its own consumer group. Its README documents the message format.
- The wiki page [Projects, Grants and Events API](https://github.com/FEUP-MEIC-DS-2026-27/h.i/wiki/Projects,-Grants-and-Events-API) describes how search gets data from every service in the value area.

### How the work went through review

We merged 18 pull requests across the four repositories. 17 of them had an approval from another member before the merge. [h.i#610](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/610) went in without a recorded review.

We closed [h.i#652](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/652) without merging it, because another pull request had already fixed the search proxy.

## Sprint Retrospective

### To Maintain
- Every change reached `main` through a pull request. Apart from the first commit of the two new repositories, nobody in the team committed straight to `main` in Sprint 1.
- We finished every item in the Sprint Backlog, 34 of 34 points, and closed all 7 by 19 November.
- Another member approved 17 of the 18 merged pull requests before the merge.
- The two new repositories, [Kafka](https://github.com/FEUP-MEIC-DS-2026-27/Kafka) and [Projects-Service](https://github.com/FEUP-MEIC-DS-2026-27/Projects-Service), started with CI and a CONTRIBUTING guide.

### To Improve
- None of the 18 pull requests has a written review comment. An approval with no comment tells the author nothing. Big pull requests got approved fast, too. [Projects-Service#1](https://github.com/FEUP-MEIC-DS-2026-27/Projects-Service/pull/1) added 2,068 lines and had its approval about an hour after it opened.
- We merged [h.i#610](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/610) without an approval.
- We created some issues after the work was done. [h.i#513](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/513) and [h.i#597](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/597) came after their pull requests. [Search-Service#19](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/issues/19) was opened and closed in the same minute, a day after its pull requests merged. The board showed the work only once it was over.
- Pull requests didn't reference their issues, so 4 of the 7 issues had no linked pull request when the sprint ended.

### Actionable Steps

| Action | Owner | Check |
| --- | --- | --- |
| Create each issue at Sprint Planning, before any work on it | Whole team | Every Sprint 2 issue exists before its first pull request |
| Write `Closes #N` in every pull request description | Pull request author | Every closed Sprint 2 issue has a linked pull request |
| Leave at least one written comment before approving a pull request above 300 changed lines | Reviewer | Every Sprint 2 pull request above 300 lines has a review comment |
| Merge only after an approval | Whole team | No Sprint 2 pull request merged without an approval |

## Happiness Meters

Scale: 😀 (good), 😐 (neutral), ☹️ (bad), 💀 (very bad)

| Member | Happiness |
| --- | --- |
| João Bettencourt | 😀 |
| João Pinto | 😀 |
| Leonor Bidarra | 😀 |
| Rafael Araújo | 😀 |
| Sandro Sousa | 😀 |
| Tomás Linhares | 😀 |

# Sprint 2

## Sprint Retrospective

### To Maintain:
-

### To Improve:
-

### Actionable Steps
- 

## Happiness Meters

Scale: 😀 (good), 😐 (neutral), ☹️ (bad), 💀 (very bad)

| Member | Happiness |
| --- | --- |
| João Bettencourt | - |
| João Pinto | - |
| Leonor Bidarra | - |
| Rafael Araújo | - |
| Sandro Sousa | - |
| Tomás Linhares | - |

# Sprint 3

## Sprint Retrospective

### To Maintain:
-

### To Improve:
-

### Actionable Steps
-

## Happiness Meters

Scale: 😀 (good), 😐 (neutral), ☹️ (bad), 💀 (very bad)

| Member | Happiness |
| --- | --- |
| João Bettencourt | - |
| João Pinto | - |
| Leonor Bidarra | - |
| Rafael Araújo | - |
| Sandro Sousa | - |
| Tomás Linhares | - |


</details>

## Team 3.2

[Current page](Team-3.2)

<details>
<summary>Read the original page</summary>

<!-- original:5c183ae07a676e4d89be07317bce537926356fb3 -->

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
- [Publications-Venues-Database #9](https://github.com/FEUP-MEIC-DS-2026-27/Publications-Venues-Database/pull/9) *Database Seeding* (diogopmac, opened on 22 Nov) is still open and has no review.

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

</details>

## Team 3.3

[Current page](Team-3.3)

<details>
<summary>Read the original page</summary>

<!-- original:4fbda8ef6756d058a84ff887e5275f0b177f7026 -->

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


</details>

## Team 3.4

[Current page](Team-3.4)

<details>
<summary>Read the original page</summary>

<!-- original:b6939f82354e470c3cef0730cd3aac59a411e1b3 -->

# Sprint 1 . publications and venues  
## Sprint Planning  
For the planning two during our practical class we choose 8 user stories to be completed by the end of the Sprint. We moved them from the `Product Backlog` to the `Sprint Backlog`. We estimated them using the Fibonacci story points.  
The following table shows the user stories and their value:  
| User Story | Points | 
| --- | --- | 
| #152 Ask questions about a venue | 5 | 
| #215 Reply to venue question | 3 |
| #211 Remove venue from custom list | 3 |
| #564 View personal publication viewing history | 3 | 
| #563 Opt-in or opt-out of publication viewing history tracking | 3 |
| #566 Delete entries from publication viewing history | 3 | 
| #567 View adaptive publication recommendations with explanation labels | 8 | 
| #214 Sort venues by speaker publication record | 3 |  

## Sprint Review  
Result of the sprint, from the Scrum board on 20 November 2026 (during our sprint review with the professor in the practical class):  
| User Story | Points | Result |
| --- | --- | --- |
| #152 Ask questions about a venue | 5 | Done. Pull request #596 |
| #215 Reply to venue question | 3 | Done. Pull request #596 | 
| #211 Remove venue from custom list | 3 | Done. Pull request #636 |
| #564 View personal publication viewing history | 3 | Done. Pull request #717 | 
| #563 Opt-in or opt-out of publication viewing history tracking | 3 | Done. Pull request #717 | 
| #566 Delete entries from publication viewing history | 3 | Done. Pull request #717 |
| #567 View adaptive publication recommendations with explanation labels | 8 | Done. Pull request #682 |
| #214 Sort venues by speaker publication record | 3 | Done. Pull request #683 |  

We were able to do all the user sories that we planned.  
The only problem we had was that one of the PO erased one of our user stories from the scrumboard (#214). We talked to them and solved the problem so that the user story appears again on the board.   

## Sprint Retrospective  
### What went well:  
- The communication was much better than during the Sprint 0, we were able to talk to other groups. This communication allowed us to solve problems that other groups "created".  
- The work charge was well distributed among the four members of the group.  
- We did every user storie that we planned on the beggining of the sprint.  
- We interacted the right way with the scrumboard, always moving the user stories when it was needed   

### What we have to improve:  
- For the frondend user stories we have to add the mockups to the user stories.  
- Do a better sprint planning, last time we didn't have enough user stories so during the refinement we had to add some more.  
- Distribute the work more evenly throughout the sprint and don't wait until the last two days to finish our user stories. 
- Wait for more review before pushing our pull requests to the main branch of the project.   

## Happiness Meter  
For the happiness meter we are using the following scale : 😊 TOP, 😐 MEH, 😞 BRUH, 👻 MIA.  

| Member | Git username | Sprint 1 |  
| --- | --- | --- |  
| Ana Luís Carvalho | analuispsc | 😊 | 
| Emilie Kernivinen | emilie-kernivinen | 😊 | 
| Leonardo Carvalho | lccaracol | 😊 | 
| José Ferreira | zepedro09 | 😊 |  


# Sprint 2 - publications and venues  
## Sprint planning  
During our practical class, after showing to the teacher our work done during the previous sprint, we went to the scrumboard to select some user stories to do during the next sprint. Unfortunately they were none available because all the groups had taken the one existing. We talked to our PO, she noticed some groups had to many user stories and we are now waiting for them to "give up" some so we can also have user stories. In addition during this sprint we will also be working on some past user stories that weren't accepted during te retrospective of the past sprint. We were able to select our user stories for this sprint on the 21 November 2026   
The following table shows the user storie we will be working on and their value:  

|User Storie | Points | 
| --- | --- |  
| #567 View adaptive publication recommendations with explanation labels | 8 |
| #211 Remove venue from custom list | 3 |
| #826 View the list of collaborators and their permissions on a shared venue list | 5 | 
| #827 Grant or switch colleague permissions to "Can Edit" | 5 | 
| #829 Revoke sharing access from custom venue list (Owner's Side) | 5 | 
| #828 Add and remove venues in a shared list ("Can Edit") | 5 | 
| #824 Share a custom venue list with a colleague in read-only mode | 3 | 
| #825 View custom venuw lists shared with me in read-only mode | 3 | 
| #830 Leave a custom venue list shared with me (Collaborator side) | 3 | 
| #831 Receive a notification when a colleague shares a venue list with me | 2 |  

This time we have more user stories because some of them are just a small refinement from the previous sprint so we consider that it will be really quick to do.

</details>

## Team 4.1

[Current page](Team-4.1)

<details>
<summary>Read the original page</summary>

<!-- original:df4fced5997a8ac19f29df79f360b3ad537b90c2 -->

# Sprint #1

## Team by team

### 1.1

This retrospective follows a less structured Sprint 0, during which discussions about technologies and architecture took place. The main objective of Sprint 1 was to expand the initial prototype's functionality and deploy the website beyond local environments.

In collaboration with other teams, we successfully achieved the following:
* All Strategic Commitments, Objectives, and Indicators are displayed in the 
* Search and filtering features were successfully implemented
* Feedback feature was successfully implemented to enable professors to give feedback to the students
* The dashboard was deployed to INESC TEC's server.

Did well:
* Effective intra- and inter-team communication, which helped us resolve issues more quickly and efficiently.
* Well-established priorities, allowing us to meet the sprint's main 
* Effective testing 
* Good documentation practices.
* Applied development process with pull requests, tests, and code reviews.
* Colaboration between team members and great team work. 

Do differently:
* Allocate more time to sprint planning, ensuring that tasks are clearly defined, estimated, and assigned, and that the team agrees on the proposed scope before implementation begins.
* Keep pull requests smaller and more focused to facilitate code reviews.
* Adopt git best practices, including semantic and atomic commits, to improve code history and documentation.
* Have more visilibity of our tickets developed during the sprint 

Puzzles:
* 

### 1.2

### 1.3

### 1.4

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

...

***


# Sprint #3

...

***


</details>

## Team 5.1

[Current page](Team-5.1)

<details>
<summary>Read the original page</summary>

<!-- original:f7503d5e24d962a699d9b32b9717c26f97566753 -->

# Sprint 1

## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member | Happiness |
| --- | --- |
| Gonçalo Ferros | 2 |
| João Silva | 2 |
| Rodrigo Rocha | 2 |
| Taha Mazaheri Kalahroodi | 2 |

## Sprint Retrospective

### To Maintain:
- A good distribution of work among the team members

### To Improve:
- The coordination between our team and other teams/classes
- Rodrigo was assigned an almost done issue

### Actionable Steps
- Investigate technical debt issues, document them in the sprint backlog and priotitize them
- Keep in touch with the POs and class 7 regarding the authentication implementation status
- Coordinate with other teams' SMs to rehearse a automated demonstration of VA1 features using Selenium


# Sprint 2

## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member | Happiness |
| --- | --- |
| Gonçalo Ferros | - |
| João Silva | - |
| Rodrigo Rocha | - |
| Taha Mazaheri Kalahroodi | - |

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
| Gonçalo Ferros | - |
| João Silva | - |
| Rodrigo Rocha | - |
| Taha Mazaheri Kalahroodi | - |

## Sprint Retrospective

### To Maintain:
-

### To Improve:
-

### Actionable Steps
-

</details>

## Team 5.2

[Current page](Team-5.2)

<details>
<summary>Read the original page</summary>

<!-- original:2169e9abb41dc7133013a03c163e4f1ffb0bf021 -->

# Team 5.2: People and Teams (VA1)


| Member | Git username |
|---|---|
| Afonso Poças | `afonsocp35` |
| Catarina Guimarães | `Catarina-Guimaraes` |
| Diogo Sousa | `DiogoSousa25` |
| Inês Oliveira | `inesroliveira` |
| Pedro Ribas | `pedroRibas372` |
| Sara García | `staragarcia` |

---

# Sprint 0: Prototype
The prototype was built in [Prototype_1MEIC05T02](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_1MEIC05T02), which was created on 19 October 2026, around the story [#93](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/93) View Researcher Contract and Scholarship Information. We then moved the feature into h.i.



# Sprint 1: People and Teams

> Sprint 1 ran **9 to 23 November 2026**

## Sprint Planning
During Planning Sprint 1, the Product Owners shared a list of user stories on Discord organized by team. From the Team Management section, the team selected the two core user stories ([#83](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/83) and [#94](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/94)), alongside an additional technical debt item ([#578](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/578)) to integrate the researcher routes into the unified VA backend.

| Story | Assigned to | Points |
|---|---|---|
| [#578](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/578) Researcher routes added to unified VA backend | Pedro Ribas (`pedroRibas372`) | 5 |
| [#83](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/83) View Team Members, Expertise, and Capabilities | Sara García (`staragarcia`) | 5 |
| [#94](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/94) Receive Alerts for Approaching Contract and Scholarship End Dates | Diogo Sousa (`DiogoSousa25`), Afonso Poças (`afonsocp35`), Pedro Ribas (`pedroRibas372`) | 3 |


## Sprint Review

Result of the sprint, from GitHub on 22 November 2026:

| Story | Points | Result |
|---|---|---|
| [#578](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/578) Researcher routes added to unified VA backend | 5 | Accepted |
| [#83](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/83) View Team Members, Expertise, and Capabilities | 5 | Accepted |
| [#94](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/94) Receive Alerts for Approaching Contract and Scholarship End Dates | 3 | Accepted |



## Sprint Retrospective

### What went well
- Pull request were reviewed from other teams devs
- All PBIs were implemented.
- Good coordination within the team


### What to improve
- Better communication between teams and POs
- Improve understanding and integration time for all teams within sprint.
- Technical Debt is still needed in order to make everything coordinator 


### Impediments
- Authentication was introduced without being ready and created bugs in implemented version with backend integration. 


## Happiness Meter

Scale: 😀 happy, 😐 neutral, ☹️ sad, 🫥 ghosted

| Member | Git username | Sprint 1 |
|---|---|---|
| Afonso Poças | `afonsocp35` | 😀 |
| Catarina Guimarães | `Catarina-Guimaraes` | 😀 |
| Diogo Sousa | `DiogoSousa25` | 😀 |
| Inês Oliveira | `inesroliveira` | 😀 |
| Pedro Ribas | `pedroRibas372` | 😀 |
| Sara García | `staragarcia` | 😀 |


---

# Sprint 2: People and Teams

## Sprint Planning


| Story | Points |
|---|---|

</details>

## Team 5.4

[Current page](Team%E2%80%905.4)

<details>
<summary>Read the original page</summary>

<!-- original:302a0a1557982f4d6c10b0408348effb22e494a4 -->

## Sprint 1 – Review and retrospective

### Sprint review: work and individual contributions

| Member | Issue / Pull request | Contribution |
| --- | --- | --- |
| **David Rodrigues** | [h.i#97](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/97), [h.i#710](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/710) | Implemented the membership-management screen with start- and end-date pickers. His work is part of the frontend PR, which also includes management-screen tests. The PR was still open when checked on 26 November. |
| **Felipe Coqueiro** | [h.i#98](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/98), [h.i#547](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/547) | Implemented the team-composition timeline in VA1, including team selection, date-range filters, Shell proxy routing, and unit and browser tests. The timeline initially used mock history data while the membership-history API was being developed. |
| **Francisco Gouveia** | [h.i#97](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/97), [People_Teams_Service#4](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service/pull/4) | Implemented the membership-management backend: endpoints to create, list, update, and end memberships; a database migration; validation to prevent overlapping membership periods; and tests. The PR was merged. |
| **Gonçalo França** | [h.i#710](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/710) | Added shared API-call services for the membership-management and membership-history pages, along with integration tests. His GitHub commit author is `gdgf05`. |
| **João Belchior** | [h.i#96](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/96), [h.i#434](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/434), [h.i#471](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/471); [h.i#95](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/95), [h.i#665](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/665) | Integrated the Teams prototype into the main project, adapting the directory, overview, and create/edit forms to the project’s conventions. Added search, research-area filters, validation, role-based controls, an API client, in-memory demo data, an OpenAPI contract, and unit and end-to-end tests in #471. In #665, implemented the administrator-only CSV/JSON import interface with preview, explicit confirmation, import history, 40+ unit tests, and documentation in `docs/team-import.md`. Specified rules for protecting manually edited records, reporting invalid rows, and ensuring repeated imports are idempotent. Both PRs were merged. The import PR provided a frontend mock and API contract; it did not implement the backend import API. |
| **Tomás Esteves** | [h.i#98](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/98), [People_Teams_Service#12](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service/pull/12) | Implemented backend temporal queries for team composition: who belonged to a team on a given date, and which members joined or left during a date range. Added model, API, and database integration tests, including cases for open memberships and same-day changes. |

### Sprint item results

| Issue | Result |
| --- | --- |
| [h.i#97](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/97) Manage Team Memberships with Start and End Dates | Backend PR [People_Teams_Service#4](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service/pull/4) was merged. Frontend PR [h.i#710](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/710) was still open when checked on 26 November. |
| [h.i#98](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/98) View Team Composition Changes Over Time | Backend PR [People_Teams_Service#12](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service/pull/12) and timeline PR [h.i#547](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/547) were merged. The issue itself was still open when checked. |
| [h.i#434](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/434) Merge feature “Create and Edit Formal Teams and Details” | PR [h.i#471](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/471) was merged, integrating the Teams directory, overview, and create/edit forms into VA1. Included an API client, demo data, an OpenAPI contract, and unit and end-to-end tests. Issue #434 itself was still open when checked. |
| [h.i#95](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/95) Import Team Structure and Memberships from Institutional Source | Frontend PR [h.i#665](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/665) was merged. Delivered an administrator-only import interface with CSV/JSON upload, row-by-row preview, confirmation, import history, 40+ unit tests, and documentation. The frontend used a mock service, with the required backend endpoints specified in the API contract. |

## Sprint retrospective

### To maintain

- **Clear task division:** Tomás said the team divided work into clear areas, helping each member focus on their implementation. Gonçalo also confirmed that the division of work was clear.
- **Open communication within the team:** Tomás described communication as easy and consistent.
- **Focused work when tasks were clear:** Francisco said well-defined tasks allowed everyone to concentrate and that the team’s internal work went smoothly.
- **Good development practices:** The team used feature branches and pull requests, and worked on tests and documentation alongside implementation. João’s contributions included unit and end-to-end tests for the Teams flows, plus 40+ unit tests and documentation for the import interface.
- **Explicit API contracts:** João provided an OpenAPI description for the teams service and documented the endpoints needed for imports, giving the frontend and backend teams a shared integration reference.
- **Cross-stack collaboration:** The sprint involved team creation and editing, the team-import interface, backend membership management, frontend date-based membership screens, temporal history queries, and a team-composition timeline.

### To improve

- **Visibility of each other’s work:** Tomás noted that, despite easy communication, team members did not always know what others were implementing or the project’s overall status.
- **Branching strategy:** Gonçalo said it was unclear whether everyone should work on a shared branch or create individual branches.
- **Pull request reviews:** Felipe identified slow reviews, unclear reviewer assignment, and insufficient follow-up. Some PRs became outdated and conflicted with `main`.
- **Cross-team coordination:** Francisco noted that some problems came from the application and communication between teams. Felipe also described uncertainty caused by dependencies on other groups, including authentication.
- **End-to-end integration:** Some work depended on mock data or an API contract before the corresponding backend was available. João’s Teams screens included in-memory demo data, and the import interface still required the backend endpoints described in its documentation.

### Actionable steps

| # | Action | Owner |
| :---: | --- | --- |
| 1 | Post regular task updates with the current status, PR link, completed work, and blockers so everyone can follow the whole project. | Whole team |
| 2 | Assign a reviewer whenever a PR is opened and agree on a reasonable review turnaround time. | PR author and assigned reviewer |
| 3 | Keep PRs and branches up to date; review and merge continuously to reduce obsolete PRs and conflicts with `main`. | Whole team |
| 4 | Identify cross-team dependencies, such as authentication, at the beginning of the sprint. Record the responsible team, API contract, and expected delivery. | Relevant task owners and dependent teams |
| 5 | Coordinate frontend, backend, and API work early, and verify integration against the real service rather than only mock data. For team imports, validate manual-edit protection, row-level error reporting, and idempotency against the backend implementation. | Owners of the related feature |
| 6 | After PRs are merged, check that the corresponding issues and tasks have the correct status on the Scrum board. | Whole team |
| 7 | Agree on and document the branching strategy at the beginning of the sprint, clarifying when to use individual branches or a shared feature branch and how changes will be integrated. | Whole team |

### Happiness meter

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad), 0 (very bad)

| Member | Happiness | Basis |
| --- | :---: | --- |
| David Rodrigues | - | No individual retrospective comment. |
| Felipe Coqueiro | 2 | Reported significant difficulties with PR reviews, stale branches, cross-team dependencies, and uncertainty about what to do next. |
| Francisco Gouveia | 3 | Said the team’s task division and internal work went well, although there were some wider application and inter-team communication problems. |
| Gonçalo França | 2 | Estimated from his neutral assessment of task division, with uncertainty about whether the team should use a shared branch or individual branches. |
| João Belchior | 3 | Inferred from his delivery-focused summary: both PRs were merged, with substantial testing and documentation. These achievements suggest a positive sprint experience, while backend integration remained pending for imports. This score is an estimate, not a self-reported assessment. |
| Tomás Esteves | 3 | Described communication and task division positively, while identifying team-wide visibility and organization as areas to improve. |

</details>
