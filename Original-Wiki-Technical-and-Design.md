# Original Wiki · Architecture, APIs, and design

[Original Wiki index](Original-Wiki) · Snapshot from 29 November 2026 (6ac2471)

Expand a page to read its original text.

## HumanISE.info Architecture Overview

[Current page](HumanISE.info-Architecture-Overview)

[Original system C4 diagram](images/archive/2026-11-29/c4-model.svg)

<details>
<summary>Read the original page</summary>

<!-- original:16bc12a41c74f42332b542e90d6aa166ba471c77 -->

**HumanISE.info** is an information radiator software system designed to gather, consolidate, aggregate, and visualize research and development (R&D) activities. Its primary purpose is to enhance organizational agility in managing research operations, tracking performance, and aligning activities with strategic objectives.

The system serves two main user personas:
* **Researcher:** Explores R&D activities, personnel details, active projects, publication outputs, venues, and strategic alignment.
* **Coordinator (Manager):** Monitors organizational R&D performance, manages projects and personnel structures, tracks indicators (KPIs), identifies trends, and supports strategic planning and decision-making.

 
## System Landscape Overview

HumanISE.info acts as a centralized aggregation and visualization system situated between external data providers and end users. It processes raw administrative, scholarly, and strategic data, normalizes it, and presents it via interactive dashboards.

![C4 Model](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/docs/c4-model.svg)

### External Integrations

HumanISE.info integrates with four primary external data sources:
1. **HR Data Sources:** Institutional systems (e.g., INESC TEC HR) containing structural information on researchers, organizational centers, roles, and affiliations.
2. **Scholarly Metadata Sources:** External or institutional repositories containing publication details, venue indices, citation data, author lists, and research outputs.
3. **Projects & Grants Data Sources:** Systems hosting project portfolios, consortium details, funding allocations, proposals, and grant metrics.
4. **Strategic Planning Data Sources:** Repositories containing institutional strategic commitments, targets, and Key Performance Indicators (KPIs).

## Architectural Layers & Container Breakdown

HumanISE.info is structured into three distinct operational layers: **Presentation Layer**, **Services Layer**, and **Data Ingestion Layer**.

### 1. Presentation Layer

The Presentation Layer follows a microfrontend architecture, allowing domain-specific UI components to be developed, deployed, and scaled independently.

The microfrontend architecture can be implemented using [Modular Federation](https://module-federation.io) ([NOTE: under decision](https://github.com/FEUP-MEIC-DS-2026-27/h.i/discussions/197)).

#### 1.1 Dashboard UI
* **Technology / Type:** Microfrontend Shell (Frontend). 
* **Description:** The primary web interface for the system. It acts as the container application that provides navigation, global layout composition, and runtime integration of the individual microfrontends.
* **Interactions:**
  * Serves **Researchers** and **Coordinators**.
  * Dynamically loads and composes all microfrontend modules (Strategic Alignment, People & Teams, Publications & Venues, Projects & Grants).

Example of an existing Dashboard from INESC TEC.

<img width="auto" height="auto" alt="SPA UI" src="https://github.com/user-attachments/assets/8be5424d-ba4c-44ef-bb7d-0c622494a17f" />

#### 1.2 Microfrontends
* **Technology / Type:** Web Microfrontend (Frontend).
* **Description:** Provides views and dashboards for the four different value areas, namely: 
  - strategic objectives, R&D activity alignment, KPIs, and progress indicators; 
  - organizational structures, researcher profiles, team compositions, expertise maps, capacity planning, and institutional affiliations;
  - bibliometric data, scholarly publication outputs, publication venues, impact metrics, and associated indicators;
  - active and historical projects, consortium networks, active grant funding, proposal statuses, and financial distributions.
* **Interactions:**
  * Loaded by **Dashboard UI**.
  * Fetches domain data via **API Gateway** over `HTTPS/JSON`.

### 2. Services Layer

The Services Layer implements a domain-driven microservices pattern. Each domain service manages its own dataset and exposes specialized REST APIs.

#### 2.1 API Gateway
* **Technology / Type:** Cloud API Gateway (Backend)
* **Description:** Serves as the single backend access point for the Dashboard UI and Microfrontends. Handles request routing, security, and payload aggregation.
* **Interactions:**
  * Receives requests from all Microfrontends via `HTTPS/JSON`.
  * Routes incoming traffic to the respective domain backend services (`Strategic`, `People`, `Publications`, `Projects`) over `HTTPS/JSON`.

#### 2.2 Services
* **Technology / Type:** Backend Service (Core Service)
* **Description:** Encapsulates business logic for each value area.
* **Interactions:**
  * Handles requests routed from **API Gateway**.
  * Performs CRUD operations on the **Databases**.
  * Consumes and produces domain events on the **R&D Event Streaming Platform**.

#### 2.3 Databases
* **Technology / Type:** Relational Database (e.g. [postgresql](https://www.postgresql.org), [ksql](https://www.confluent.io/blog/ksql-streaming-sql-for-apache-kafka/), ...)
* **Description:** Stores information useful for the services of each value area.
* **Interactions:**
  * Read/Write interactions to its respective value area's services.

### 3. Data Ingestion Layer

The Data Ingestion Layer handles asynchronous data extraction, transformation, and event-driven data propagation into the core domain services.

#### 3.1 R&D Event Streaming Platform
* **Technology / Type:** Apache Kafka (Event Streaming)
* **Description:** The central event backbone of the architecture. Decouples batch/streaming data ingestion processors from downstream domain microservices by handling standardized domain event delivery.
* **Interactions:**
  * Receives normalized domain events from all **Data Processors**.
  * Facilitates publish-subscribe communication with Core Domain Services.

#### 3.2 Data Processors
* **Technology / Type:** Data Collection Service (Data Collection)
* **Description:** Extracts raw from source systems, normalizes the data into standard domain events, and publishes them to Kafka.
* **Interactions:**
  * Pulls data from the respective **Data Sources**.
  * Publishes and subscribes to events on the **R&D Event Streaming Platform**.

## Why this architecture: A Cook's Tour

More important than to know the architecture of the system, is to understand the architectural and design problems that it addresses, what were the options, and which decisions were made.

In order to design the architecture, we followed a pattern-based approach, addressing one problem at a time, selecting candidate patterns, choosing the best patterns for our context, recording the decisions using [a modified version of a minimal Architectural Decision Record](https://github.com/adr/madr), and then finally apply the patterns.

### How to manage the data involved? Where to store it?
**h.i** is a dashboard platform to visualize information gathered from, and stored in, several distinct data sources.

At its essence, a dashboard can be seen as a [data-centered style system](https://kilthub.cmu.edu/articles/An_Introduction_to_Software_Architecture/6603365/files/12093737.pdf), therefore having as its core component a data repository, either a database or a blackboard, or both, serving a set of applications.

### How to effectively decouple data, views and interaction?
**h.i** is expected to provide different views over different data sources and different ways of interacting with them. It is important to have all of them as independent as possible, with loose coupling.

The most common solution to the decoupling of different types of components is to organize them in [layers](https://en.wikipedia.org/wiki/Multitier_architecture), such as: presentation, services and data layers.

### How to easily design, integrate and deploy new perspectives, views, and indicators in the overall dashboard?
**h.i** is expected to allow the separation of views, data, and interaction, so that they can be developed independently and easily composable.

The most common solution to this problem is addressed by [Model-View-Controller design pattern](https://en.wikipedia.org/wiki/Model–view–controller).

### How to cope with data that evolves and may lead to inconsistencies?
**h.i** is expected to provide a consolidated perspective over a myriad of data, but the dynamics of each kind of data might be a challenge.

The most common solution to this problem is addressed by [Pipes-and-Filters design pattern](https://architectural-patterns.net/pipe-and-filter).

### How to organize the different areas into one or more deployable/executable components?
**h.i** is expected to deliver changes rapidly, frequently and reliably in order to keep up with the frequents change needs, and developed by many small, loosely coupled, cross-functional teams, automatically delivering into production servers as frequent as possible.

The most common solution to this problem is addressed by [Microservices architecture pattern](https://martinfowler.com/articles/microservices.html).

### How to scale frontend development so that many teams can work simultaneously on a large and complex product?
**h.i** is expected to be a single page application composing different smaller applications, e.g. developed as microservices, into a whole uniform and cohesive application that can developed and deployed independently by different teams concurrently.

The most common solution to this problem is addressed by [Micro Frontend architecture pattern](https://martinfowler.com/articles/micro-frontends.html).

### How to deploy a service to a host without polluting the hosting environment, possibly making it unable to host incompatible applications?
**h.i** is expected to be easy to deliver, piece by piece, team by team, without the burden of maintaing uniformity among different environments and maintaining consistency of different tools and their versions on many machines.

The most common solution to this problem is addressed by [Containerized Apps pattern](https://www.cnpatterns.org/infrastructure-cloud/containerized-apps).


### How to... ?
Is this over? Probably not, you are invited to add more architectural problems and solutions here as they appear, need to be addressed, and decisions are made. Meanwhile, raise the problems and discuss them using GitHub Discussions.







</details>

## Mockups for Strategic Goals and Indicators

[Current page](Mockups-for-Strategic-Goals-and-Indicators)

<details>
<summary>Read the original page</summary>

<!-- original:c4b3e309dff91dd0f7f680aa4997e764240b3257 -->

# Strategic Goals and Indicators

The themes, epics, and user stories in this value area are based on the [INESCTEC 2023-2030 Strategic Plan](https://github.com/user-attachments/files/33428183/INESCTEC_Strategic.Plan.2023_2030.pdf), specifically section 9: Defining Success. This document describes the Strategic Commitments and Objectives referenced below and defines their Key Indicators (KPIs) and respective targets.

Each of the following sections represents a layer of the drill-down, from the dashboard level to the lower detail pages displaying the underlying data. Note that mockups are illustrative and don't necessarily represent the final design of their corresponding components.

## Strategic Commitments Overview in Dashboard

Displays a simplified overview of the progress of each of the five Strategic Commitments. Semaphore colours indicate the status of the key indicators compared to the expected progress at the current moment, not how close the goal is to completion.

<p align="center">
<img width="575" height="auto" alt="StrategicCommitmentsInDashboardMockup" src="https://github.com/user-attachments/assets/d5cf0028-bf5f-416a-a84d-4c89ced5d9ce"/>
</p>

Each of the Commitments would lead to its own Strategic Commitment detailed view.

## Strategic Commitment Detail

This view includes the evolution of total progress throughout the Commitment's Strategic Objectives, as well as an overview of the latter. It can also possibly include some of the latest events in the area.

<p align="center">
<img width="1851" height="auto" alt="StrategicCommitmentDetailMockup" src="https://github.com/user-attachments/assets/c28f6e28-a451-4317-8bce-0a301b826434" />
</p>

## Strategic Objective

This is the lowest level of the drill-down. Here is where the progress towards each key indicator for the objective is displayed, linked only to the source of the raw data. Updates to the indicators (and their effect on the progress) should also be represented.

<p align="center">
<img width="1911" height="auto" alt="StrategicObjectiveDetailMockup" src="https://github.com/user-attachments/assets/40f7919a-2ea1-4e8b-899b-4b2e3e730699" />
</p>

### How progress is calculated

There is a defined target per Key Indicator. Each has its own data sources and calculation formula, but we expect different target types, so we can parameterize their visualization to support views for all. All the targets, identified and categorized by type of target, [can be found listed here](https://docs.google.com/spreadsheets/d/1DHme5xU_Gh_NYebBuZ2l3K7ZbN__DNenIIiB47fLVMI/edit?usp=sharing).

</details>

## Mockups for Team 6.1 Sprint 2

[Current page](Mockups-for-Team-6.1-Sprint-2)

<details>
<summary>Read the original page</summary>

<!-- original:b34892d28fe6170d22027db81e2a59f6a70bb960 -->

# Mockup for US #724: HumanISE publications per year

This image represents the main chart of number of publications per year, expected to be a separate sub-page next to "My Publications". Note that other features of the US like clicking on one of the bars and showing the list of publications of that year is not represented in this mockup.

<img width="1173" height="959" alt="US#724 Mockup" src="https://github.com/user-attachments/assets/2adece41-5692-430c-88fd-3d5659668105" />

# Mockup for US #726: View Publication Details

This image represents an extension of the current representation of publications, imported or in history, but with a few more details like authors, keywords, etc.

<img width="801" height="1214" alt="US#726 Mockup " src="https://github.com/user-attachments/assets/de799c45-7927-4b54-95a4-c148b6469edc" />

# Mockup for US #727: Track my submissions venues

This image represents a feature, probably added to the venues sub-page, that tracks submitted papers to a specific venue, and their current status. A detail of which venue the paper was submitted to can also be added to the list if connecting submissions to individual venues inst easy to show in the Venue sub-page

<img width="1283" height="629" alt="US#727 Mockup" src="https://github.com/user-attachments/assets/c54863ca-f8a1-484b-8a4d-63b5692a0471" />





</details>

## Projects, Grants and Events API

[Current page](Projects,-Grants-and-Events-API)

[Original VA3 diagram](images/archive/2026-11-29/va3-architecture.png) · [Original editable source](images/archive/2026-11-29/va3-architecture.excalidraw)

<details>
<summary>Read the original page</summary>

<!-- original:8da2e94de36809d98705a713bccb3eeff9bed66a -->

APIs for projects, grants and events, owned by projects, partners, grants, events, software and supervisions (VA3). This page is the reference for how the three areas are built and how they connect. Update it when a decision changes.

| Area | Service | Status |
| --- | --- | --- |
| Events | `events-service` | Exists ([Prototype_MEIC02T1](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_MEIC02T1)) |
| Projects | `projects-service` | To build ([Projects-Service](https://github.com/FEUP-MEIC-DS-2026-27/Projects-Service)) |
| Grants | `grant-funding-service-api` | Prototype ([Prototype-T04G04](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-T04G04)) |

## Architecture

[![VA3 architecture](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/docs/projects_grants_events/architecture.png?raw=true)](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/docs/projects_grants_events/architecture.png)

Source: [`va3-architecture.excalidraw`](https://github.com/FEUP-MEIC-DS-2026-27/h.i/wiki/images/va3-architecture.excalidraw)

- **One repository and one database per service.** Projects, Grants and Events each own their data, following the Services Layer of the [architecture](HumanISE.info-Architecture-Overview).
- **Search repository.** The micro-frontend searches through Elastic Search (`GET /search?`). The Search Service fills Elastic Search with data it reads from the Projects, Grants and Events services (`GET /project`, `GET /Grants`, `GET /events`).
- **Kafka repository.** `Service "Post Events"`, with its own database, publishes events to Kafka. The Search Service consumes them to keep the search information up to date.
- **Frontend calls go through the API Gateway**, under the public routes below.

| Public route | Service |
| --- | --- |
| `/api/events` | `events-service` |
| `/api/projects` | `projects-service` |
| `/api/grants` | `grant-funding-service-api` |
| `/api/search` | `search-service` |

## Events

Events are R&D happenings such as PhD defences, seminars and conferences, plus the people registered for them. `events-service` (Java 21, Spring Boot, MongoDB) already implements them. It started as the [Events prototype](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_MEIC02T1) (`backend/`) and now lives in `federation-value-areas/services/events`.

**Endpoints**

| Request | Response |
| --- | --- |
| `GET /api/events` | `200`, every event ordered by `start` |
| `GET /api/events/{id}` | `200`; `404` when it does not exist |
| `POST /api/events` | `201` with a `Location` header |
| `PUT /api/events/{id}` | `200`; `404`; `409` when `capacity` is below the registrations already made |
| `DELETE /api/events/{id}` | `204`, also deletes its registrations; `404` |
| `GET /api/events/{id}/registrations` | `200`, oldest first; `404` |
| `POST /api/events/{id}/registrations` | `201`; `404`; `409` for a duplicate email or a full event |

**Event**
```json
{
  "id": "f9c8106e-d0ee-4c51-a76e-3cfb1bfbfeea",
  "type": "PhD Defence",
  "title": "Mobility in low-density areas: ...",
  "start": "2026-07-27T09:30:00",
  "end": "2026-07-27T12:00:00",
  "location": "University of Porto | Faculdade de Engenharia | ...",
  "capacity": null,
  "summary": "PhD defence of ...",
  "details": [{ "label": "PhD Candidate full name", "value": "..." }],
  "keywords": ["..."]
}
```
- `POST` and `PUT` take the same body without `id`. `type`, `title`, `start`, `end` and `location` are required, and `end` cannot be before `start`.
- `capacity: null` means no limit.
- `details` are label/value rows that change with the event type.

**Registration**: request `{ "name": "...", "email": "..." }`, response adds `id`, `eventId` and `registeredAt`. Emails are stored in lowercase.

**Data generator**

The prototype repository also has a `data-generator/` that creates fake events with Datafaker and publishes them to Kafka:
- Topic `events`, with the event `type` as the key.
- One message per event type: PhD Defence, Seminar, Workshop, Talk and Conference.
- The message is the event without `id`: `type`, `title`, `start`, `end`, `location`, `capacity`, `summary`, `details` and `keywords`.
- `kafka/docker-compose.yml` starts a single local Kafka broker for it.

`events-service` does not consume this topic yet.

## Projects

To build, in the [Projects-Service](https://github.com/FEUP-MEIC-DS-2026-27/Projects-Service) repository (empty for now). `projects-service` owns projects and is the only place that writes them.

**Endpoints**

| Request | Response |
| --- | --- |
| `GET /api/projects` | `200`, list of projects |
| `GET /api/projects/{id}` | `200`; `404` |
| `POST /api/projects` | `201` with a `Location` header |
| `PUT /api/projects/{id}` | `200`; `404` |
| `DELETE /api/projects/{id}` | `204`; `404` |

**Project**
```json
{
  "id": "INE-25-0013",
  "title": "Solar Power Installation - Hamburg #13",
  "description": "...",
  "status": "Active",
  "priority": "High",
  "projectType": "Energy",
  "client": "Atlantic Energy Solutions",
  "department": "Engineering",
  "manager": "Matilde Ribeiro",
  "start": "2025-03-01",
  "end": "2026-02-28"
}
```
- `id` is the project code.
- `status` is one of `Planned`, `Active`, `On Hold`, `Completed` or `Cancelled`.
- `priority` is one of `Low`, `Medium`, `High` or `Critical`.

## Grants

Grant funding: which funder gave how much to which project and team, and the grant's status and dates. The [Grant Explorer prototype](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-T04G04) implements it with a Go API on SQLite and a React dashboard exposed as the Module Federation remote `grantDashboard`.

The API is read-only: every endpoint answers `GET` and returns `405` for any other method.

**Endpoints**

| Request | Response |
| --- | --- |
| `GET /api/grants?funder=&team=&year=&theme=` | `200`, grants ordered by award date; `400` when `year` is not a positive integer |
| `GET /api/funders` | `200`, `[{ "id": "1", "name": "Northstar Foundation" }]` |
| `GET /api/teams` | `200`, `[{ "id": 1, "name": "Climate Research" }]` |
| `GET /api/themes` | `200`, `[{ "id": 1, "name": "Climate" }]` |
| `GET /api/health` | `200` `{ "status": "ok", "service": "grant-api" }`; `503` when the database is down |

`/api/grants` filters, all optional:
- `funder` matches the funder name or id.
- `team` matches the team name.
- `year` is the award year.
- `theme` matches a theme name.

**Grant**
```json
{
  "id": 1001,
  "projectId": 1001,
  "title": "Community Climate Labs",
  "funderId": "0",
  "funder": "European Green Fund",
  "team": "Climate Research",
  "themes": ["Climate"],
  "year": 2023,
  "amount": 420000,
  "status": "active",
  "awardDate": "2023-01-01",
  "expirationDate": null
}
```
- `title` is the title of the funded project. A grant belongs to one project, and the project belongs to one team.
- `themes` are the project's themes.
- `status` is one of `pending`, `approved`, `denied`, `active`, `completed` or `expired`. A grant whose `expirationDate` has passed is set to `expired` when it is inserted or its expiration date changes.
- `expirationDate` is `null` when the grant has no end date.

**Data model**: `teams`, `funders`, `projects`, `themes`, `project_themes` and `grants`. The schema is in [`backend/data/scheme.sql`](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-T04G04/blob/main/backend/data/scheme.sql).

**Kafka**: the API has an `EventPublisher` interface ready for Kafka, but the prototype uses a no-op publisher and does not connect to Kafka.

## Kafka

Kafka lives in its own repository, together with `Service "Post Events"`.

- `Service "Post Events"` stores what it receives in its own database and publishes events to Kafka.
- The Search Service is the consumer. When an event arrives, it updates the search information in Elastic Search.
- The Projects, Grants and Events services do not publish to Kafka.

## Search

The search repository holds Elastic Search and the Search Service.

**How the index stays up to date**
1. The Search Service reads data from the domain services: `GET /project`, `GET /Grants` and `GET /events`.
2. It indexes that data in Elastic Search.
3. It consumes the events on Kafka and updates the index when they arrive.

**Query**

The micro-frontend sends `GET /search?` to Elastic Search, with the search terms and filters as query parameters.


</details>

## Publications API

[Current page](Publications-API)

<details>
<summary>Read the original page</summary>

<!-- original:08216c50be96504e610738bd7a1da9de5d5ec38e -->

# HumanISE: publications-api

Dashboard and import service for the HumanISE.info publications radiator. It covers the user story "*As a HumanISE researcher, I want my publications to appear on the dashboard automatically*".

Publications are imported from three metadata providers:

| Source | What it adds |
| --- | --- |
| **ORCID** | The researcher's self-claimed works, identifiers, and years |
| **OpenAlex** | Broad coverage, venues, authors, and DOIs |
| **Crossref** | Publisher metadata and canonical DOIs |

The Go service merges the result, removes duplicates, and serves it to the
React dashboard in [h.i](https://github.com/FEUP-MEIC-DS-2026-27/h.i). This
repository contains the backend only.

## Repository layout

```text
cmd/server/     Go entry point
internal/       API, importer, sources, store and configuration
Dockerfile      Container image definition
go.mod, go.sum  Go module definition
openapi.yaml    API contract
```

## Run

### 1. Database

The backend connects to an existing PostgreSQL database. The connection string
is assembled at startup from the `POSTGRES_HOST`, `POSTGRES_PORT`,
`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, and `POSTGRES_SSLMODE`
variables.

### 2. Backend

The service listens on `:8080` by default. On startup, the backend creates the journal favorites table if it is missing. Favorites are scoped to the selected researcher's ORCID.

- `GET /api/healthz` — liveness probe
- `GET /api/publication-researchers` — registered researchers
- `GET /api/journals` — journal catalogue with ranking metadata
- `GET /api/publications` — every stored publication, with optional `orcid`, `year_from`, `year_to`, `venue`, `page`, and `page_size` filters
- `POST /api/publications` — add one publication to a profile by DOI; body `{ "orcid": "0000-0002-1825-0097", "doi": "10.1145/1234567.1234567" }`. Set `"downloadPdf": true` to also attach an open-access PDF when a provider has one.
- `PUT /api/publications/{id}` — edit a stored publication's metadata and author list
- `GET /api/publication-researchers/{orcid}/journal-favorites` — list journal venue favorites for a researcher
- `PUT` / `DELETE /api/publication-researchers/{orcid}/journal-favorites/{venue}` — add or remove a favorite journal venue
- `GET /api/publications/{id}/files` — list the full-text files attached to a publication
- `POST /api/publications/{id}/files` — upload a PDF (`multipart/form-data`: `orcid`, `file`, optional `version` and `replace`)
- `GET /api/publications/{id}/files/{fileID}` — download or open a stored PDF
- `PUT /api/publications/{id}/files/{fileID}` — change a file's version label
- `DELETE /api/publications/{id}/files/{fileID}?orcid=...` — delete a file
- `GET /api/dois?doi=10.1145/1234567.1234567` — look up publication metadata without saving it
- `POST /api/imports` — register an ORCID and start an import; body `{ "orcid": "0000-0002-1825-0097" }`. Set `"downloadPdfs": true` to download open-access PDFs (off by default).
- `GET /api/imports/{id}` — poll an import job

All routes live under the `/api` prefix, which is what the frontend uses.

#### Researcher registry and storage

Researchers and their publications are stored in the existing PostgreSQL database.

- `person` and `author` hold a researcher: the ORCID is in `author.orcid` and the resolved public name is in `person.name`. Any author row with an ORCID is treated as a registered researcher.
- `publication` stores the work itself, shared by DOI. Works without a DOI use a stable internal placeholder DOI because the column is `NOT NULL`; the API hides that value and still returns `doi: null` (placeholder behaviour, needs to be changed later).
- The venue is stored as an `academic_activity`: journals map to `journal`, and conference and workshop papers map to `event_series`.
- `publication_file` stores every attached full text: its version (`preprint`, `postprint`, `published`), origin (`open-access` or `upload`), size, and the path on disk under `PDF_STORAGE_DIR`. At most one automatically imported open-access copy is kept per publication; uploaded versions can coexist.

Running an import registers the ORCID and begins filling its publication list. The name is resolved from ORCID (falling back to OpenAlex), so the dashboard shows a real name rather than a bare identifier. Imported ORCIDs appear in `GET /api/publication-researchers`, in the dashboard, and in any optional scheduled imports.

Automatic imports are **optional and off by default**:

- `AUTO_IMPORT_ON_START=true` imports every registered researcher once when the server starts.
- `AUTO_IMPORT_SCHEDULE=true` repeats the import for every registered researcher every `IMPORT_INTERVAL` (default `12h`).
- With both flags unset, the service only imports on demand through `POST /api/imports`.

## Configuration

Configuration is read from the environment and an optional `.env` file in the repository root.

| Variable | Default | Purpose |
| --- | --- | --- |
| `ADDR` / `PORT` | `:8080` | Listen address |
| `CORS_ORIGINS` | `*` | Comma-separated allowed origins |
| `POSTGRES_HOST` / `POSTGRES_PORT` | `localhost` / `5432` | Database host and port |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` | `postgres` / — | Database credentials |
| `POSTGRES_DB` | `postgres` | Database name |
| `POSTGRES_SSLMODE` | `disable` | SSL mode |
| `CONTACT_EMAIL` | — | Contact address sent to the public APIs (placeholder `example.com`/`example.org` addresses are ignored) |
| `USER_AGENT` | HumanISE radiator | User agent for outgoing requests |
| `AUTO_IMPORT_ON_START` | `false` | Import registered researchers once on startup |
| `AUTO_IMPORT_SCHEDULE` | `false` | Repeat imports for registered researchers on a schedule |
| `IMPORT_INTERVAL` | `12h` | Period used when `AUTO_IMPORT_SCHEDULE=true` |
| `SOURCE_TIMEOUT` | `90s` | Per-source fetch timeout |
| `ORCID_MAX_WORKS` | `250` | Maximum ORCID works fetched per researcher |
| `OPENALEX_API_KEY` | — | Optional OpenAlex key with a higher budget |
| `OPENALEX_EMAIL` | — | OpenAlex polite-pool address |
| `CROSSREF_EMAIL` | falls back to `CONTACT_EMAIL` | Crossref polite-pool address |
| `UNPAYWALL_EMAIL` | falls back to `CONTACT_EMAIL` | Unpaywall contact address for PDF fallback |
| `PDF_STORAGE_DIR` | `data/pdfs` | Directory where full-text PDFs are stored |
| `MAX_PDF_BYTES` | `31457280` (30 MiB) | Maximum accepted/downloaded PDF size |

## Import behavior

Each `POST /api/imports` returns `202 Accepted` with an import job. Job status is one of `queued`, `running`, `completed`, `partial`, or `failed`. Each source reports `pending`, `running`, `ok`, or `unavailable`.

- **What is stored.** Every imported work is stored with its `title`, `authors`, `year`, `venue`, `type`, and `doi`, grouped under the researcher's ORCID. Authors are structured: each entry has a `name` and, when a source provides it, an `orcid`. When several sources describe the same work, their author lists are merged, so missing ORCID values are filled in and people are not repeated. Affiliations are merged in memory but the current schema has no column for them.
- **One copy per work.** Records are deduplicated by normalised DOI first, then by normalised title and year when no DOI is available. Both indexes are kept for every record, so a DOI-less record can still merge into a DOI-bearing one (and vice versa). When duplicates are found, the stored record is enriched with any missing metadata.
- **Graceful degradation.** If a source is unreachable or returns an error, it is marked `unavailable`, the failure is logged on the job, and the remaining sources still import. The job finishes as `partial` rather than failing outright.
- **Full texts are optional.** Imports only download metadata by default. With `"downloadPdfs": true`, the service looks for open-access PDFs reported by OpenAlex (falling back to Unpaywall), downloads one to `PDF_STORAGE_DIR`, and attaches it with a version label. Only links the provider flags as open access are used; paywalled pages are never bypassed. Each work is tried through every candidate URL (including an HTTPS variant of plain HTTP links), HTML landing pages are inspected for `citation_pdf_url`/PDF alternate links, and transient `429`/`5xx` responses are retried. If a stored file is missing from disk, its record is dropped and the copy is downloaded again. A failed download is logged and counted in `pdfFailed`, but the metadata is still stored. This keeps imports fast when PDFs are not needed.

Import jobs are kept in memory for polling; researchers and publications are persisted to PostgreSQL after each successful import. Importing a researcher also resolves their public name from ORCID (falling back to OpenAlex), so `GET /api/publication-researchers` shows a real name instead of a bare ORCID iD.

## Debugging Setup

Since this repository only contains the backend, the only debugging method available are the tests that are described in the section below. However, it helps having the container run in the environment it was designed for, with a frontend interface and a real PostgreSQL database to connect to. This testing can be achieved locally by cloning this repository, and two additional ones: [h.i](https://github.com/FEUP-MEIC-DS-2026-27/h.i) for the most updated frontend used in production and [Prototype-Publications-Venues-Database](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Publications-Venues-Database) for the PostgreSQL container also used in production. From now on, it is assumed these three repositories are present in the same parent directory in the following fashion:

```
.
├── h.i/
├── Prototype-Publications-Venues-Database/
└── Publications-API-Repo/ # this repo
```

By running the following commands, the real production environment can be simulated, allowing for more accurate testing/debugging of the backend:

```bash
cd Prototype-Publications-Venues-Database/container
#docker compose down -v # needed if this container was already started before using an old version, dropping the stale volume
POSTGRES_USER=app POSTGRES_PASSWORD=test POSTGRES_DB=db PGADMIN_DEFAULT_EMAIL=test@mail.com PGADMIN_DEFAULT_PASSWORD=test docker compose up # start the PostgreSQL database and pgadmin dashboard

# since this creates the container in the default network "container_default", we can start the backend in the same network
cd Publications-API-Repo/
docker build -t publications-backend . # build the image

cp .env.example .env # IMPORTANT: uncomment and set all the POSTGRES variables in the .env file as they are above, adding:
# CORS_ORIGINS=http://localhost:3000,http://localhost:3002,http://127.0.0.1:3000,http://127.0.0.1:3002  # replace or add to the default value
# POSTGRES_HOST=postgres
# POSTGRES_PORT=5432
# POSTGRES_SSLMODE=disable

# finally start the backend with host port 8200 mapped. The h.i VA2 dev proxy forwards
# /api/publications, /api/imports, /api/dois and /api/publication-researchers to
# http://127.0.0.1:8200, so any other host port makes every API call from the frontend fail.
docker run --rm -it --env-file .env -p 8200:8080 --network container_default --name publications-backend publications-backend

# for the frontend (needs pnpm):
cd h.i/federation-value-areas/
pnpm install
pnpm --filter @value-areas/va2 dev     # available in http://localhost:3002
```

## Tests

From the repository root:

```bash
go test ./...
go vet ./...
```

The store integration tests use a real PostgreSQL database and are skipped unless `TEST_POSTGRES_DSN` is set:

```bash
TEST_POSTGRES_DSN='postgres://test:test@localhost:5432/test?sslmode=disable' go test ./internal/store
```


</details>

## Publications and Venues Database

[Current page](Publications-and-Venues-Database)

<details>
<summary>Read the original page</summary>

<!-- original:7095fbb8ae829ba86c1debb5b5b2ed8ef7cff1bf -->

# Academic Venues and Publications Database

## Overview

This PostgreSQL schema models academic publishing venues and their associated research activity. It supports:

- Journals and recurring event series (conferences, symposia, and workshops), along with historical venue rankings.
- Event editions (including submission formatting guidelines and review policies), proceedings, tracks, keynote speakers, and submission deadlines.
- People who may act as authors, committee members, or both.
- Committees, committee memberships, and track-level committee assignments.
- Publications, their authors, research fields, associated files, and user-submitted publication reports.
- User-defined lists of academic venues.
- Per-user venue following with configurable notification channels and email delivery queueing.
- Tracking user attendance and interest in academic venues.
- Questions and replies associated with individual event editions.
- Automated notifications for new editions, colleague publications, deadline changes, and next-edition alerts.

The schema uses PostgreSQL-specific features, including identity columns, enumerated types, generated columns, partial indexes, PL/pgSQL triggers, and regular-expression checks.

## Database structure

### 1. Research fields

#### `field_of_research`

Stores Fields of Research (FoR) classifications.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Internal identifier. |
| `name` | `VARCHAR(255)` | Research field name. |
| `for_code` | `VARCHAR(20)` unique, not null | FoR classification code. |

A research field can be associated with many academic activities and publications.

### 2. Academic activities and venues

#### `activity_kind` enum

Allowed values: `journal`, `event`.

#### `academic_activity`

The common parent table for all academic activities. It contains shared venue information.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Activity identifier. |
| `kind` | `activity_kind` | Discriminator identifying the subtype. |
| `acronym` | `VARCHAR(50)` | Optional short name. |
| `name` | `TEXT` | Activity name; required. |
| `rank` | `VARCHAR(20)` | Optional ranking (matches the latest round in `venue_rank_round` when present). |
| `rank_source` | `TEXT` | Source for the ranking (for example, `CORE 2023`). |
| `homepage_url` | `TEXT` | Venue homepage. |
| `created_at` | `TIMESTAMP` | Creation time; defaults to `now()`. |
| `summary` | `TEXT` | Optional AI-generated one-sentence summary of the venue's scope. |
| `summary_checked_at` | `TIMESTAMP` | Timestamp of the last failed summary-generation attempt. |

The pair `(id, kind)` is unique so subtype tables can reference it.

#### `journal`

Represents a journal subtype of `academic_activity`.

- `activity_id` is both the primary key and a foreign key to `academic_activity`.
- `kind` defaults to `journal` and is constrained to `journal`.
- Deleting the parent activity cascades to this row.

#### `event_series`

Represents a recurring conference, symposium, or workshop series.

| Column | Type | Description |
|---|---|---|
| `activity_id` | `INTEGER` PK/FK | Parent `academic_activity` identifier. |
| `kind` | `activity_kind` | Defaults to and must equal `event`. |
| `type` | `event_series_type` | Event category. |

#### `event_series_type` enum

Allowed values: `conference`, `symposium`, `workshop`.

#### `activity_for`

Join table connecting academic activities and research fields.

- Primary key: `(activity_id, for_id)`.
- Both columns are foreign keys with cascading deletes.
- An activity can have multiple fields, and a field can describe multiple activities.

#### `genre_source` enum

Defines who assigned the fields of research (genre) to an academic activity.

Allowed values:

- `ai`: Assigned by an AI classifier.
- `manual`: Assigned manually by an administrator.

**Note:** This enum is currently defined in the schema but is not yet used by any table or column.

#### `venue_rank_round`

Stores historical rankings of a venue across ranking rounds (for example, `CORE 2018`, `CORE 2020`, `CORE 2023`).

| Column | Type | Description |
|---|---|---|
| `venue_id` | `INTEGER` FK | References `academic_activity(id)` with `ON DELETE CASCADE`. |
| `year` | `INTEGER` | Year of the ranking round. |
| `rank` | `VARCHAR(20)` | Venue rank in that round; required. |
| `rank_source` | `TEXT` | Ranking source label (for example, `CORE 2018`); required. |

- Primary key: `(venue_id, year)`.
- The most recent round corresponds to `academic_activity.rank` and `academic_activity.rank_source`.

### 3. Event editions, proceedings, and tracks

These tables describe individual editions of an event series.

#### `attendance_format` enum

Defines the available attendance formats for an event edition.

Allowed values:

- `in_person`: Physical attendance.
- `hybrid`: Both physical and virtual attendance.
- `virtual`: Online attendance.

A `NULL` value indicates that the attendance format is unknown.

#### `edition`

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Edition identifier. |
| `series_id` | `INTEGER` FK | References `event_series(activity_id)`. |
| `year` | `INTEGER` | Edition year. |
| `start_date` | `DATE` | Optional start date. |
| `end_date` | `DATE` | Optional end date. |
| `country` | `TEXT` | Country where the event takes place. |
| `city` | `TEXT` | Host city. |
| `source_url` | `TEXT` | Source for edition information. |
| `attendance_format` | `attendance_format` | Attendance format; nullable when unknown. |
| `page_limit` | `TEXT` | Optional page-limit specification (for example, `10 pages + 2 pages for references`). |
| `formatting_template_name` | `TEXT` | Optional name of the required formatting template. |
| `formatting_template_url` | `TEXT` | Optional URL for the formatting template. |
| `double_blind` | `BOOLEAN` | Optional flag indicating whether peer review is double-blind. |

Constraints:
- `(series_id, year)` is unique.
- `end_date` cannot be earlier than `start_date` when both dates are present.
- Deleting an event series cascades to its editions.

#### `proceedings`

Represents a proceedings collection for an edition.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Proceedings identifier. |
| `edition_id` | `INTEGER` FK | Parent edition. |
| `type` | `proceedings_type` | Proceedings category. |

#### `proceedings_type` enum

Allowed values: `main`, `companion`.

Only one proceedings row of each type can exist per edition, enforced by `UNIQUE (edition_id, type)`.

#### `edition_keynote_speaker`

Stores keynote speakers assigned to individual event editions.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Keynote-speaker record identifier. |
| `edition_id` | `INTEGER` FK | Edition at which the speaker will appear. |
| `name` | `TEXT` | Speaker's name. |
| `orcid` | `VARCHAR(19)` | Speaker's ORCID identifier. |

An edition can have at most one row for a given ORCID. The ORCID value must match the schema's ORCID format and is not nullable.

#### `track`

Represents a track within an event edition.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Track identifier. |
| `edition_id` | `INTEGER` FK | Parent edition. |
| `name` | `TEXT` | Track name; required. |
| `description` | `TEXT` | Optional description. |
| `source_url` | `TEXT` | Source for track information. |

Track names are unique within an edition: `UNIQUE (edition_id, name)`.

#### `submission_deadline`

Stores submission deadlines for a track.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Deadline identifier. |
| `track_id` | `INTEGER` FK | Track to which the deadline belongs. |
| `submission_type` | `TEXT` | Submission category (for example, `abstract`, `submission`, `revision`). |
| `deadline` | `TIMESTAMP` | Deadline timestamp. |

Deleting a track cascades to its deadlines. Updating `deadline` fires `trg_deadline_notify` to alert venue followers when the calendar date changes to today or a future date.

### 4. People, authors, and committees

#### `person`

Shared person record used by author and committee-member roles.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Person identifier. |
| `name` | `TEXT` | Person's name; required. |
| `email` | `VARCHAR(255)` | Optional email address. |
| `nationality` | `TEXT` | Optional nationality. |

A person can be both an author and a committee member because the role tables independently reference the same `person` row.

#### `author`

Adds author-specific and import metadata to a person.

| Column | Type | Description |
|---|---|---|
| `person_id` | `INTEGER` PK/FK | References `person(id)`. |
| `orcid` | `VARCHAR(19)` unique | Optional ORCID identifier. |
| `last_updated_at` | `TIMESTAMP` | Time author data was last updated. |
| `last_attempt_at` | `TIMESTAMP` | Time of the last import attempt. |
| `last_import_status` | `VARCHAR(20)` | Status of the last import. |

The ORCID check accepts the pattern `0000-0000-0000-0000`, with `X` permitted as the final character. ORCID values are nullable and unique when present.

#### `committee_member`

Marks a person as a committee member.

- `person_id` is both the primary key and a foreign key to `person(id)`.

#### `committee`

Stores committee definitions.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Committee identifier. |
| `name` | `TEXT` | Committee name; required. |
| `type` | `VARCHAR(50)` | Optional committee type. |

#### `committee_membership`

Associates committee members with committees and records their roles.

- `committee_member_id` references `committee_member(person_id)`.
- `committee_id` references `committee(id)`.
- `role` is required.
- Primary key: `(committee_member_id, committee_id, role)`.

The same person can therefore hold multiple roles in a committee, and can belong to multiple committees.

#### `track_committee`

Associates committees with event tracks.

- `track_id` references `track(id)`.
- `committee_id` references `committee(id)`.
- Primary key: `(track_id, committee_id)`.

### 5. Publications and authorship

#### `publication`

Stores publication metadata and links each publication to an academic activity.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Publication identifier. |
| `doi` | `VARCHAR(255)` unique, not null | DOI; one database row per DOI. |
| `title` | `TEXT` not null | Publication title. |
| `type` | `VARCHAR(50)` | Optional publication type. |
| `year` | `INTEGER` not null | Publication year. |
| `date` | `TIMESTAMP` | Optional publication date. |
| `activity_id` | `INTEGER` FK, not null | Academic activity associated with the publication. |
| `track_id` | `INTEGER` FK, nullable | Event track, when applicable. |
| `proceedings_id` | `INTEGER` FK, nullable | Proceedings collection, when applicable. |
| `for_id` | `INTEGER` FK, nullable | Research field of the publication. |

Important constraints:

- `doi` is unique, so a DOI is stored once.
- If `date` is present, `year` must equal the year extracted from `date`.
- `(activity_id, for_id)` references `activity_for(activity_id, for_id)`. Consequently, a non-null publication `for_id` must also be one of the associated activity's research fields.
- `activity_id` is required.
- `track_id` and `proceedings_id` use `ON DELETE SET NULL`.
- The schema comments describe journal publications as having no track or proceedings, and event publications as being associated with the relevant event series. The trigger enforces event-series consistency when track/proceedings references are supplied; it does not by itself prohibit those references on a journal publication.

#### `check_publication_activity()` trigger function

A `BEFORE INSERT OR UPDATE` trigger on `publication` validates event relationships:

1. If `track_id` is supplied, the track's edition is found and its event series must equal `publication.activity_id`.
2. If `proceedings_id` is supplied, the proceedings' edition is found and its event series must equal `publication.activity_id`.
3. If both are supplied, the track and proceedings must belong to the same edition.

The trigger raises an exception when one of these conditions fails.

#### `author_publication`

Join table for the many-to-many relationship between authors and publications.

- `author_id` references `author(person_id)`.
- `publication_id` references `publication(id)`.
- `author_order` optionally records the author's position in the author list.
- Primary key: `(author_id, publication_id)`.
- Inserting rows fires `trg_publication_notify` to notify followers of the publication's venue (for current or future publication years).

### 6. Publication files

#### `publication_file`

Stores file metadata and storage references for a publication.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | File record identifier. |
| `publication_id` | `INTEGER` FK | Associated publication. |
| `version` | `VARCHAR(20)` | File version; defaults to `published`. |
| `origin` | `VARCHAR(20)` | File origin; defaults to `upload`. |
| `url` | `TEXT` | File URL. |
| `stored_path` | `TEXT` | Storage path. |
| `filename` | `TEXT` | Optional original/display filename. |
| `content_type` | `TEXT` | MIME type; defaults to `application/pdf`. |
| `size_bytes` | `BIGINT` | File size in bytes. |
| `license` | `TEXT` | Optional license information. |
| `oa_status` | `TEXT` | Optional open-access status. |
| `uploaded_by` | `VARCHAR(19)` | Optional ORCID of uploader. |
| `created_at` | `TIMESTAMP` | Creation time; defaults to `now()`. |

Checks:
- `version` must be `preprint`, `postprint`, or `published`.
- `origin` must be `open-access` or `upload`.
- `size_bytes` must be zero or greater.

Deleting a publication cascades to its file records.

### 7. Custom venue lists

#### `venue_list`

Stores user-defined lists of academic activities.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | List identifier. |
| `name` | `TEXT` | List name; required. |
| `name_key` | Generated `TEXT` | Lowercase version of `name`, stored and unique. |
| `created_at` | `TIMESTAMP` | Creation time; defaults to `now()`. |

Because `name_key` is generated as `lower(name)` and is unique, list names are unique without regard to case.

#### `venue_list_item`

Join table connecting venue lists to academic activities.

- `list_id` references `venue_list(id)`.
- `venue_id` references `academic_activity(id)`.
- `added_at` records when the item was added and defaults to `now()`.
- Primary key: `(list_id, venue_id)`.

Deleting a list or an activity cascades to the corresponding list items.

### 8. Venue following and attendance

These tables support per-user interactions with academic venues. Users are identified by their OpenID Connect (OIDC) `issuer` and `subject` identifiers.

#### `venue_follow`

Stores per-user followed academic venues and notification delivery preferences.

| Column | Type | Description |
|---|---|---|
| `venue_id` | `INTEGER` FK | References `academic_activity(id)` with `ON DELETE CASCADE`. |
| `issuer` | `TEXT` | OIDC issuer identifying the authentication provider. |
| `subject` | `TEXT` | OIDC subject identifying the user within that provider. |
| `followed_at` | `TIMESTAMP` | Time the venue was followed; defaults to `now()`. |
| `notification_channel` | `TEXT` | Alert delivery channel: `email`, `popup`, `both`, or `muted`; defaults to `popup`. |
| `email` | `TEXT` | Optional email address used when `notification_channel` is `email` or `both`; `NULL` otherwise. |

Constraints and behavior:

- Primary key: `(venue_id, issuer, subject)`.
- Each user can follow a given venue at most once.
- Deleting an academic activity automatically removes its corresponding follow records.

#### `venue_attendance`

Stores user attendance intentions for academic venues.

| Column | Type | Description |
|---|---|---|
| `venue_id` | `INTEGER` FK | Academic activity being tracked for attendance purposes. |
| `issuer` | `TEXT` | OIDC issuer identifying the authentication provider. |
| `subject` | `TEXT` | OIDC subject identifying the user within that provider. |
| `display_name` | `TEXT` | User's display name; defaults to an empty string. |
| `status` | `TEXT` | Attendance status: `interested` or `attending`. |
| `is_private` | `BOOLEAN` | Whether the attendance information is private; defaults to `false`. |
| `updated_at` | `TIMESTAMP` | Last update time; defaults to `now()`. |

Constraints and behavior:

- Primary key: `(venue_id, issuer, subject)`.
- `venue_id` references `academic_activity(id)` with `ON DELETE CASCADE`.
- `status` must be either `interested` or `attending`.
- A user can have only one attendance record per venue.
- The `is_private` flag indicates whether the attendance information should be hidden from public views.
- Deleting an academic activity automatically removes its attendance records.

### 9. Venue edition questions and replies

These tables provide a question-and-answer mechanism associated with individual event editions.

#### `venue_question`

Stores questions submitted by users about a particular event edition.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Question identifier. |
| `edition_id` | `INTEGER` FK | Event edition the question belongs to. |
| `author_name` | `TEXT` | Question author's display name; defaults to `User`. |
| `text` | `TEXT` | Question content; required. |
| `created_at` | `TIMESTAMPTZ` | Creation timestamp; defaults to `now()`. |

Constraints and behavior:

- `edition_id` references `edition(id)` with `ON DELETE CASCADE`.
- `text` must contain between 1 and 1000 characters after trimming leading and trailing whitespace.
- `author_name` defaults to `User` when not provided.
- Deleting an edition automatically removes its questions and their associated replies.

#### `venue_question_reply`

Stores replies to questions submitted about event editions.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Reply identifier. |
| `question_id` | `INTEGER` FK | Question being answered. |
| `author_name` | `TEXT` | Reply author's display name; defaults to `User`. |
| `text` | `TEXT` | Reply content; required. |
| `created_at` | `TIMESTAMPTZ` | Creation timestamp; defaults to `now()`. |

Constraints and behavior:

- `question_id` references `venue_question(id)` with `ON DELETE CASCADE`.
- `text` must contain between 1 and 1000 characters after trimming leading and trailing whitespace.
- `author_name` defaults to `User` when not provided.
- Deleting a question automatically deletes all its replies.

**Note:** Neither `venue_question` nor `venue_question_reply` stores an authenticated user identifier. The author's identity is represented only by the `author_name` field.

### 10. Notifications, next-edition alerts, and email delivery

#### `venue_notification`

Stores per-user notifications for followed venues and next-edition subscriptions.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Notification identifier. |
| `venue_id` | `INTEGER` FK | Venue associated with the notification (`ON DELETE CASCADE`). |
| `edition_id` | `INTEGER` FK, nullable | Edition that triggered an `edition` notification (`ON DELETE CASCADE`). |
| `issuer` | `TEXT` | OIDC issuer of the recipient. |
| `subject` | `TEXT` | OIDC subject of the recipient. |
| `created_at` | `TIMESTAMP` | Notification creation time; defaults to `now()`. |
| `read_at` | `TIMESTAMP` | Read timestamp; `NULL` while unread. |
| `kind` | `TEXT` | Notification type: `edition`, `publication`, or `deadline`; defaults to `edition`. |
| `publication_id` | `INTEGER` FK, nullable | Publication that triggered a `publication` notification (`ON DELETE CASCADE`). |
| `submission_deadline_id` | `INTEGER` FK, nullable | Deadline that triggered a `deadline` notification (`ON DELETE CASCADE`). |
| `old_deadline` | `TIMESTAMP` | Previous deadline timestamp (for `deadline` notifications). |
| `new_deadline` | `TIMESTAMP` | Updated deadline timestamp (for `deadline` notifications). |

Constraints:
- `venue_notification_kind_check` enforces that:
  - `kind = 'edition'` has a non-null `edition_id` and null `publication_id` and `submission_deadline_id`.
  - `kind = 'publication'` has a non-null `publication_id` and null `edition_id` and `submission_deadline_id`.
  - `kind = 'deadline'` has non-null `submission_deadline_id`, `old_deadline`, and `new_deadline`, and null `edition_id` and `publication_id`.
- `UNIQUE (edition_id, issuer, subject)` ensures at most one notification per edition and user.
- `UNIQUE (publication_id, issuer, subject)` ensures at most one notification per publication and user.

Triggers populating `venue_notification`:
- **`trg_edition_notify` (`notify_new_edition_of_followed_venue()`):** Fires `AFTER INSERT ON edition`. If `NEW.year` is the current year or later, inserts an `edition` notification for every user following the venue in `venue_follow`.
- **`trg_publication_notify` (`notify_colleague_publication_in_followed_venue()`):** Fires `AFTER INSERT ON author_publication`. If the publication's `year` is the current year or later, inserts a `publication` notification for every follower of `publication.activity_id`. Subsequent authors linked to the same publication are ignored via `ON CONFLICT DO NOTHING`.
- **`trg_deadline_notify` (`notify_deadline_change_of_followed_venue()`):** Fires `AFTER UPDATE OF deadline ON submission_deadline`. If the calendar date (`deadline::date`) changed and the new date is today or later (`>= CURRENT_DATE`), inserts a `deadline` notification with `old_deadline` and `new_deadline` for every follower of the track's event series.
- **`trg_edition_notify_next_edition_alert` (`notify_next_edition_subscribers()`):** Fires `AFTER INSERT ON edition` for next-edition alert subscribers (described below).

#### `venue_next_edition_alert`

Stores "notify me for next year's edition" subscriptions per user and venue.

| Column | Type | Description |
|---|---|---|
| `venue_id` | `INTEGER` FK | References `academic_activity(id)` with `ON DELETE CASCADE`. |
| `issuer` | `TEXT` | OIDC issuer of the subscriber. |
| `subject` | `TEXT` | OIDC subject of the subscriber. |
| `after_year` | `INTEGER` | The edition year the user was viewing when subscribing. |
| `subscribed_at` | `TIMESTAMP` | Subscription timestamp; defaults to `now()`. |
| `notified_edition_id` | `INTEGER` FK, nullable | Edition that fulfilled the alert (`ON DELETE SET NULL`); `NULL` while waiting. |

- Primary key: `(venue_id, issuer, subject)`.
- Deleting the fulfilled edition resets `notified_edition_id` to `NULL`, returning the subscription to a waiting state.

#### `venue_next_edition_notice`

Records which `venue_next_edition_alert` subscriptions were fulfilled by a given edition.

| Column | Type | Description |
|---|---|---|
| `edition_id` | `INTEGER` FK | References `edition(id)` with `ON DELETE CASCADE`. |
| `issuer` | `TEXT` | OIDC issuer of the subscriber. |
| `subject` | `TEXT` | OIDC subject of the subscriber. |

- Primary key: `(edition_id, issuer, subject)`.
- Populated alongside `venue_notification` by `trg_edition_notify_next_edition_alert` (`notify_next_edition_subscribers()`): when a new edition is inserted that is strictly newer than all existing editions of the same series, every waiting subscription (`notified_edition_id IS NULL`) with `NEW.year > after_year` receives a `venue_notification`, a `venue_next_edition_notice` row, and has `notified_edition_id` set to the new edition.

#### `venue_notification_email`

Email delivery queue for venue notifications.

| Column | Type | Description |
|---|---|---|
| `notification_id` | `INTEGER` PK/FK | References `venue_notification(id)` with `ON DELETE CASCADE`. |
| `email` | `TEXT` | Recipient email address; required. |
| `queued_at` | `TIMESTAMP` | Time the email was queued; defaults to `now()`. |
| `attempts` | `INTEGER` | Number of delivery attempts; defaults to `0`. |
| `next_attempt_at` | `TIMESTAMP` | Earliest time for the next delivery attempt; defaults to `now()`. |
| `last_error` | `TEXT` | Optional error message from the last failed attempt. |
| `sent_at` | `TIMESTAMP` | Delivery timestamp; `NULL` until sent. |
| `gave_up_at` | `TIMESTAMP` | Timestamp set if delivery is permanently rejected or fails 24 times. |

- **`trg_venue_notification_email` (`queue_venue_notification_email()`):** Fires `AFTER INSERT ON venue_notification` and queues an email row whenever the recipient follows the venue with `notification_channel` set to `email` or `both` and a non-null `email`. Because `notification_id` is the primary key, each notification is queued at most once.

### 11. Publication reports

#### `publication_report`

Stores researcher-submitted reports of incorrect or missing publications for administrator review.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Report identifier. |
| `orcid` | `VARCHAR(19)` | ORCID of the researcher who submitted the report; required. |
| `kind` | `TEXT` | Report category: `incorrect` or `missing`; required. |
| `publication_id` | `TEXT` | Publications API identifier (for `incorrect` reports). |
| `title` | `TEXT` | Reported publication title. |
| `doi` | `VARCHAR(255)` | Reported DOI (used for `missing` reports). |
| `description` | `TEXT` | Additional details; defaults to an empty string. |
| `status` | `TEXT` | Review status: `pending` or `reviewed`; defaults to `pending`. |
| `created_at` | `TIMESTAMP` | Submission timestamp; defaults to `now()`. |

## Relationships at a glance

- `academic_activity` has one subtype row in either `journal` or `event_series`, identified by `kind`.
- `academic_activity` and `field_of_research` are many-to-many through `activity_for`.
- `academic_activity` has many historical `venue_rank_round` rows (at most one per year).
- `event_series` has many `edition` rows.
- Each `edition` can have multiple `track` rows, `edition_keynote_speaker` rows, and `proceedings` rows (at most one per proceedings type).
- Each `track` can have multiple `submission_deadline` rows.
- `person` can have an `author` row, a `committee_member` row, or both.
- `author` and `publication` are many-to-many through `author_publication`.
- `committee_member` and `committee` are many-to-many through `committee_membership`, with a role on each membership.
- `track` and `committee` are many-to-many through `track_committee`.
- `publication` belongs to one `academic_activity` and can optionally reference a track, proceedings collection, and research field.
- `publication` has many `publication_file` rows.
- `venue_list` and `academic_activity` are many-to-many through `venue_list_item`.
- `venue_follow` stores per-user followed venues (`venue_id`, `issuer`, `subject`) along with notification channel preferences.
- `venue_attendance` stores per-user attendance intentions for academic activities.
- `edition` has many `venue_question` rows, and each `venue_question` has many `venue_question_reply` rows.
- `venue_notification` stores per-user notifications triggered by new editions, colleague publications, deadline updates, or next-edition alerts.
- `venue_next_edition_alert` and `venue_next_edition_notice` track per-user subscriptions for upcoming editions of a venue.
- `venue_notification` has at most one `venue_notification_email` queue row when the follower has email notifications enabled.
- `publication_report` stores standalone researcher reports referencing publications by external API identifier or DOI.

## Indexes

In addition to primary-key and unique-constraint indexes, the schema creates these indexes to support foreign-key lookups and common filtering:

| Index | Columns / Definition |
|---|---|
| `idx_venue_next_edition_alert_user` | `venue_next_edition_alert(issuer, subject)` |
| `idx_venue_next_edition_alert_edition` | `venue_next_edition_alert(notified_edition_id)` |
| `idx_venue_notification_email_due` | `venue_notification_email(next_attempt_at) WHERE sent_at IS NULL` |
| `idx_venue_attendance_user` | `venue_attendance(issuer, subject)` |
| `idx_venue_question_edition_created` | `venue_question(edition_id, created_at DESC, id DESC)` |
| `idx_venue_question_reply_question` | `venue_question_reply(question_id, created_at, id)` |
| `idx_venue_notification_venue` | `venue_notification(venue_id)` |
| `idx_venue_notification_user` | `venue_notification(issuer, subject)` |
| `idx_venue_notification_deadline` | `venue_notification(submission_deadline_id)` |
| `idx_venue_follow_user` | `venue_follow(issuer, subject)` |
| `idx_activity_for_for` | `activity_for(for_id)` |
| `idx_proceedings_edition_id` | `proceedings(edition_id)` |
| `idx_track_edition_id` | `track(edition_id)` |
| `idx_submission_deadline_track` | `submission_deadline(track_id, deadline)` |
| `idx_committee_membership_committee` | `committee_membership(committee_id)` |
| `idx_track_committee_committee` | `track_committee(committee_id)` |
| `idx_publication_activity_year` | `publication(activity_id, year)` |
| `idx_publication_year` | `publication(year)` |
| `idx_publication_track_id` | `publication(track_id)` |
| `idx_publication_proceedings_id` | `publication(proceedings_id)` |
| `idx_publication_for_id` | `publication(for_id)` |
| `idx_author_publication_publication` | `author_publication(publication_id)` |
| `idx_publication_file_publication` | `publication_file(publication_id)` |
| `idx_publication_file_origin` | `publication_file(publication_id, origin, version)` |
| `idx_venue_list_item_venue` | `venue_list_item(venue_id)` |

## Important implementation notes

1. **PostgreSQL required.** The schema uses PostgreSQL syntax and features such as `IDENTITY`, enums, generated stored columns, partial indexes, PL/pgSQL, and regular-expression matching.
2. **Subtype integrity.** The `(id, kind)` foreign keys and subtype `CHECK` constraints ensure that a journal row points to an activity marked `journal`, and an event-series row points to one marked `event`. They do not, on their own, guarantee that every `academic_activity` has exactly one subtype row.
3. **Publication classification.** A non-null publication `for_id` must be linked to the publication's activity in `activity_for`. Since `for_id` is nullable, publications may omit a research-field assignment.
4. **Publication event links.** The trigger checks the event series and edition consistency of supplied track/proceedings references. It does not require an event publication to have either reference, nor does it enforce that a journal publication has neither.
5. **Publication file uploader.** `uploaded_by` is a text field intended for an ORCID value; it is not declared as a foreign key and has no ORCID-format check in this schema.
6. **Committee roles.** `role` is part of the membership primary key, allowing multiple role records for the same member/committee pair.
7. **Delete behavior.** Several dependent records cascade on deletion, publication track/proceedings links are set to `NULL`, and deleting an edition resets `venue_next_edition_alert.notified_edition_id` to `NULL`. Review these behaviors against the application's retention requirements before using the schema in production.
8. **Venue following and OIDC identity.** `venue_follow`, `venue_attendance`, `venue_notification`, `venue_next_edition_alert`, and `venue_next_edition_notice` identify users via OIDC `(issuer, subject)` pairs rather than a local users table. `venue_follow` stores each user's `notification_channel` (`email`, `popup`, `both`, or `muted`) and optional `email` address.
9. **Attendance privacy.** `venue_attendance` stores a user-specific attendance status and a privacy flag. Application-level authorization and filtering must respect `is_private` when exposing attendance information.
10. **Question and reply authorship.** Questions and replies store display names but do not reference authenticated users. If user-level ownership, moderation, or editing permissions are required, additional identity fields or foreign keys may be necessary.
11. **Genre source.** The `genre_source` enum is defined but is not currently referenced by any table. It is intended to distinguish AI-generated and manually assigned research classifications, but that distinction is not persisted in the current schema.
12. **Attendance format.** `edition.attendance_format` is nullable, so an unknown attendance format is represented by `NULL`, rather than a separate enum value.
13. **Venue summaries.** `academic_activity.summary` is optional. `summary_checked_at` records the last failed summary attempt so failing venues can be retried last, and does not itself determine whether a summary is valid.
14. **Notification triggers and email queueing.** Notifications are created automatically by triggers for current-or-future editions (`trg_edition_notify`), current-or-future publications (`trg_publication_notify`), deadline date changes moved to today or later (`trg_deadline_notify`), and newest-edition alerts (`trg_edition_notify_next_edition_alert`). Every inserted `venue_notification` is automatically queued in `venue_notification_email` if the user follows the venue with `notification_channel` in `('email', 'both')` and a non-null `email`. Own publications are filtered out at query time rather than inside the trigger.
15. **Publication reports.** `publication_report` does not enforce a foreign key to `publication` (it stores the external Publications API identifier as `TEXT`) and does not apply an ORCID format `CHECK` constraint.
16. **Re-running the schema script.** `pubs-venues-db.sql` starts with destructive `DROP ... IF EXISTS ... CASCADE` statements. Note that `venue_notification_email` is not currently listed in the top `DROP TABLE` block, so re-running the script against an already initialized database requires dropping `venue_notification_email` (and any un-dropped functions) first or starting from a fresh database.

## Setup

The repository includes two SQL files:

- `container/db/pubs-venues-db.sql` creates the schema, constraints, indexes, triggers, and enum types.
- `container/db/seed-pubs-venues.sql` inserts local demo and VA2 data, including fields of research, venues (event series and journals), rank history (`venue_rank_round`), editions (with formatting guidelines and review policies), tracks, submission deadlines, a keynote speaker, and sample publications.

### Docker Compose

Create `container/.env` from the example and configure the PostgreSQL and pgAdmin credentials:

```bash
cd container
cp .env.example .env
```

Start the environment:

```bash
docker compose up -d
docker compose ps
docker compose logs -f postgres
```

The Compose configuration mounts the schema and seed files into `/docker-entrypoint-initdb.d/` in numeric order:

1. `pubs-venues-db.sql`
2. `seed-pubs-venues.sql` (mounted in local development; removed in `compose.auth.prod.yaml` so production starts empty)

PostgreSQL runs these scripts only when it initializes an empty data directory. To discard existing database data and initialize it again:

```bash
docker compose down -v
docker compose up -d
```

Verify the schema and seed data:

```bash
docker compose exec postgres sh -lc 'pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
docker compose exec postgres sh -lc 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT count(*) FROM academic_activity;"'
docker compose exec postgres sh -lc 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT count(*) FROM edition;"'
docker compose exec postgres sh -lc 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT count(*) FROM venue_rank_round;"'
docker compose exec postgres sh -lc 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT count(*) FROM publication;"'
```

The counts should be greater than zero in a newly seeded database.

### Manual setup

To apply the scripts directly with `psql`, create an empty database and run them in order:

```bash
psql -d your_database -v ON_ERROR_STOP=1 -f container/db/pubs-venues-db.sql
psql -d your_database -v ON_ERROR_STOP=1 -f container/db/seed-pubs-venues.sql
```

The seed script is safe to rerun. It uses natural-key and conflict checks so existing rows are skipped. Edition dates, submission deadlines, and publication years are relative to the day it runs, so future conferences and upcoming deadlines do not age while previously seeded rows remain unchanged.

The supplied schema script begins by dropping existing tables, functions, and enum types with `CASCADE`. This is destructive and removes dependent objects and data. Use it only when rebuilding a disposable/development database or after taking an appropriate backup.

> **SQL script formatting:** PostgreSQL uses `DROP ... IF EXISTS` (without asterisks), `--` for comments, `=` for equality, and `now()` for the current timestamp. Ensure these tokens have not been altered by rich-text or HTML formatting before executing the script.

</details>

## Value Areas

[Current page](Value%E2%80%90Areas)

<details>
<summary>Read the original page</summary>

<!-- original:45c2f9ac48153b8e03f322869d9bd269d1063b42 -->

## Researchers & Teams — Data Model and Mock Database

### Scope

The current model focuses on the following concepts:

- Researchers
- Teams
- Team memberships
- Research topics
- Researcher contracts / scholarships
- Projects
- Researcher allocation to projects

It is intended mainly to support Sprint 0 prototypes and should not yet be considered a final representation of the real INESC TEC data model.

---

### Main Entities

#### Researcher

Represents a researcher/person visible in HumanISE.

Current attributes include:

- `id`
- `name`
- `role`
- `member_status`
- `employment_type`
- `skills`
- `research_history`

The model may later be extended with additional demographic attributes required by People-related KPIs.

---

#### Team

Represents a team used by the Researchers & Teams prototypes.

Current attributes include:

- `id`
- `name`
- `description`
- `status`

> **Note:** Teams are currently used as a product/prototype abstraction. Their exact correspondence to the real organisational structure of INESC TEC still needs to be validated.

---

#### Team Membership

Represents the relationship between a researcher and a team.

Current attributes include:

- `team_id`
- `researcher_id`
- `is_leader`
- `start_date`
- `end_date`

This intermediate entity allows:

- one researcher to belong to multiple teams;
- one team to contain multiple researchers;
- leadership information to be represented;
- membership history to be represented over time.

---

#### Researcher Contract

Represents contract or scholarship information associated with a researcher.

Current attributes include:

- `id`
- `researcher_id`
- `type`
- `start_date`
- `end_date`

---

#### Research Topic

Represents a research topic or area of interest.

Current attributes include:

- `id`
- `name`

Researchers and teams may both be associated with multiple research topics.

---

#### Project

Represents a project referenced by People-related functionality.

Current attributes include:

- `id`
- `name`
- `status`

Projects belong mainly to another Value Area, so this entity is currently included only with the minimum data needed by Researchers & Teams prototypes.

---

#### Researcher Project Assignment

Represents the relationship between a researcher and a project.

Current attributes include:

- `researcher_id`
- `project_id`
- `allocation_percentage`

This supports prototype functionality related to researcher involvement and allocation across projects.

---

### Main Relationships

The main relationships currently represented are:

```text
Researcher * ---- * Team
 (via Team Membership)

Researcher * ---- * Research Topic

Team       * ---- * Research Topic

Researcher 1 ---- * Researcher Contract

Researcher * ---- * Project
  (via Researcher Project Assignment)
```

---

### Sprint 0 PBI Coverage

The current model supports the main PBIs selected for the Researchers & Teams Sprint 0 prototypes, including:

- High-Level People Metrics
- Team Information / Overview
- People Distribution across Projects
- People by Research Topic
- Current / Former Member Status
- Personal Researcher Profile
- Researcher Contract / Scholarship Information
- Researcher Project Assignments and Allocation Percentages
- Create / Edit Formal Teams

Some PBIs depend on information owned by other Value Areas, especially Projects and Publications. For Sprint 0, these dependencies are represented using mock data where necessary.

---

### Mock Database

The PostgreSQL database implements the common structure described above and contains sample data used by the Researchers & Teams prototypes.

The current schema is available at:

`services/people-teams/database/init.sql`

---
## Data Model Diagram

The current diagram provides a visual representation of the entities, attributes and relationships described on this page.


![docs/mock_database.png](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/d019d77b66b81d6f0f2de60ce5cdd01ec2b51e9b/docs/mock_database.png)

> **TODO / NOTE:** Upload the final Data Model diagram to the repository/wiki and replace this note with the correct image reference.
>
> Example:
> `![Researchers & Teams Data Model](../path/to/data-model.png)`

---

</details>
