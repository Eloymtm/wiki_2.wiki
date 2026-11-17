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
