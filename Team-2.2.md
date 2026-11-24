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
- Pull requests came from three of the six members.

### Actionable Steps

| Action | Owner | Check |
| --- | --- | --- |
| Create each issue at Sprint Planning, before any work on it | Whole team | Every Sprint 2 issue exists before its first pull request |
| Write `Closes #N` in every pull request description | Pull request author | Every closed Sprint 2 issue has a linked pull request |
| Leave at least one written comment before approving a pull request above 300 changed lines | Reviewer | Every Sprint 2 pull request above 300 lines has a review comment |
| Merge only after an approval | Whole team | No Sprint 2 pull request merged without an approval |
| Every member authors at least one pull request | Whole team | Sprint 2 pull requests come from all six members |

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
