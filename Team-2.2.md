# Sprint 1

## Sprint Review

Sprint 1 ran from 9 to 23 November 2026. Team 2.2 builds project search for the Projects, Consortia & Grants value area (VA3).

We took 7 items into the sprint, worth 34 points. The Product Owner accepted all 7, so we delivered 34 of 34 points. The work spans four repositories, [h.i](https://github.com/FEUP-MEIC-DS-2026-27/h.i), [Search-Service](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service), [Kafka](https://github.com/FEUP-MEIC-DS-2026-27/Kafka) and [Projects-Service](https://github.com/FEUP-MEIC-DS-2026-27/Projects-Service).

### Delivered items

| Item | Type | Value | Points | Assignees | Pull requests | Approved by |
| --- | --- | --- | --- | --- | --- | --- |
| [h.i#513](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/513) Publish the Search Service as a Docker image | Task | Medium | 5 | João Pinto, Rafael Araújo | [Search-Service#9](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/9), [h.i#512](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/512) | João Pinto, Rafael Araújo |
| [h.i#519](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/519) Project filter search | User Story | Medium | 3 | Leonor Bidarra, Sandro Sousa | [Search-Service#13](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/13), [h.i#555](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/555) | João Pinto, Rafael Araújo, Sandro Sousa |
| [Search-Service#15](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/issues/15) Elastic search | Task | Low | 3 | Leonor Bidarra, Sandro Sousa | [Search-Service#16](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/16) | João Pinto |
| [h.i#597](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/597) Search Service architecture | Task | High | 5 | Whole team | [h.i#595](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/595), wiki page [Projects, Grants and Events API](https://github.com/FEUP-MEIC-DS-2026-27/h.i/wiki/Projects,-Grants-and-Events-API) | Rafael Araújo |
| [h.i#603](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/603) Projects Service with its database | Task | Medium | 5 | João Pinto, Rafael Araújo | [Projects-Service#1](https://github.com/FEUP-MEIC-DS-2026-27/Projects-Service/pull/1), [h.i#610](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/610), [h.i#650](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/650) | João Pinto, Rafael Araújo |
| [h.i#602](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/602) Shared Kafka repository with a random events publisher | Task | Medium | 5 | Leonor Bidarra, Rafael Araújo | [Kafka#1](https://github.com/FEUP-MEIC-DS-2026-27/Kafka/pull/1), [Kafka#2](https://github.com/FEUP-MEIC-DS-2026-27/Kafka/pull/2), [Kafka#3](https://github.com/FEUP-MEIC-DS-2026-27/Kafka/pull/3), [h.i#664](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/664) | João Pinto, Rafael Araújo |
| [Search-Service#19](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/issues/19) Kafka consumer in the Search Service | Task | High | 8 | João Pinto, Rafael Araújo | [Search-Service#17](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/17), [Search-Service#18](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/18) | João Pinto |
| Total | | | 34 | | | |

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

### Not finished

[h.i#602](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/602) asked for `projects`, `grants` and `events` topics. Only `projects` exists so far, so grant and event data can't reach search yet. That part has to go back into the backlog.

### How the work went through review

We merged 18 pull requests across the four repositories. 17 of them had an approval from another member before the merge. [h.i#610](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/610) went in without a recorded review.

We closed [h.i#652](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/652) without merging it, because another pull request had already fixed the search proxy.

### Next sprint

The Sprint 2 backlog has three items. None of them has an assignee yet.

| Item | Value | Points |
| --- | --- | --- |
| Project Details | Medium | 21 |
| Project Filter Search | Low | not estimated |
| Similar Project Detection | Low | not estimated |

Before Sprint 2 starts, these need attention:

- Project Details is 21 points, more than half of what we delivered in all of Sprint 1. It should be split.
- Project Filter Search and Similar Project Detection have no estimate.
- Project Filter Search has the same title as [h.i#519](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/519), which we delivered in this sprint. We need to check whether it repeats that story or extends it.
- All three are draft items on the board. A draft can't be linked to a pull request, so each one has to become an issue before work starts.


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

## Sprint Retrospective


### To Maintain
-

### To Improve
-

### Actionable Steps
-

# Sprint 2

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

## Sprint Retrospective

### To Maintain:
-

### To Improve:
-

### Actionable Steps
- 

# Sprint 3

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

## Sprint Retrospective

### To Maintain:
-

### To Improve:
-

### Actionable Steps
-