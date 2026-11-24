# Sprint 1

## Sprint Review

Sprint 1 ran from 9 to 23 November 2026. Team 2.2 builds project search for the Projects, Consortia & Grants value area (VA3).

The Product Owner accepted all 7 items of the Sprint Backlog, 34 of 34 points.

| Item | Points | Result |
| --- | --- | --- |
| [h.i#513](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/513) Publish the Search Service as a Docker image | 5 | Done. The Search Service publishes its images ([Search-Service#9](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/9)) and h.i runs them ([h.i#512](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/512)) |
| [h.i#519](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/519) Project filter search | 3 | Done. Users can filter projects by date and status ([Search-Service#13](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/13), [h.i#555](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/555)) |
| [Search-Service#15](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/issues/15) Elastic search | 3 | Done. [Search-Service#16](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/16) |
| [h.i#597](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/597) Search Service architecture | 5 | Done. Documented on [Projects, Grants and Events API](https://github.com/FEUP-MEIC-DS-2026-27/h.i/wiki/Projects,-Grants-and-Events-API), diagram in [h.i#595](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/595) |
| [h.i#603](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/603) Projects Service with its database | 5 | Done. New service with its own database ([Projects-Service#1](https://github.com/FEUP-MEIC-DS-2026-27/Projects-Service/pull/1)), running in h.i ([h.i#610](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/610)) behind the API gateway ([h.i#650](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/650)) |
| [h.i#602](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/602) Shared Kafka repository with a random events publisher | 5 | Done. Broker and publisher in the Kafka repository ([Kafka#1](https://github.com/FEUP-MEIC-DS-2026-27/Kafka/pull/1), [Kafka#2](https://github.com/FEUP-MEIC-DS-2026-27/Kafka/pull/2), [Kafka#3](https://github.com/FEUP-MEIC-DS-2026-27/Kafka/pull/3)), added to h.i ([h.i#664](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/664)) |
| [Search-Service#19](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/issues/19) Kafka consumer in the Search Service | 8 | Done. Search loads projects from the Projects Service ([Search-Service#17](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/17)) and applies changes from Kafka ([Search-Service#18](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/pull/18)) |

### What changed in the product

Search used to read a fixed copy of 75 mock projects. Now the Projects Service owns the projects, and search follows every change through Kafka. Editing a project updates the search results without a restart.

```mermaid
flowchart LR
    UI[VA3 search page] --> GW[API gateway]
    GW --> SS[Search Service]
    GW --> PS[Projects Service]
    PS --- PDB[(Postgres)]
    SS --- ES[(Elasticsearch)]
    SS -- reads all projects on startup --> PS
    PES[post-events-service] -- projects topic --> K[(Kafka)]
    K -- project changes --> SS
```

We merged 18 pull requests across four repositories. Another member approved each one before the merge, except [h.i#610](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/610).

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