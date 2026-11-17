APIs for projects, grants and events, owned by projects, partners, grants, events, software and supervisions (VA3). This page is the reference for how the three areas are built and how they connect. Update it when a decision changes.

| Area | Service | Status |
| --- | --- | --- |
| Events | `events-service` | Exists |
| Projects | `projects-service` | To build |
| Grants | `grants-service` | Future |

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
| `/api/grants` | `grants-service` |
| `/api/search` | `search-service` |

## Events

Events are R&D happenings such as PhD defences, seminars and conferences, plus the people registered for them. `events-service` (Java 21, Spring Boot, MongoDB) already implements them.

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

## Projects

To build. `projects-service` owns projects and is the only place that writes them.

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

Future. `grants-service` will own grants and their funding, and will follow the same pattern: its own database and a REST API under `/api/grants`, read by the Search Service. The resource shape is not defined yet.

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
