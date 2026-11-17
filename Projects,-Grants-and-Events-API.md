# Projects, Grants and Events API

APIs for projects, grants and events, owned by projects, partners, grants, events, software and supervisions (VA3). This page is the reference for how the three areas are built and how they connect. Update it when a decision changes.

| Area | Service | Status |
| --- | --- | --- |
| Events | `events-service` | Exists |
| Projects | `projects-service` | To build |
| Grants | `grants-service` | Future |

## Architecture

![VA3 architecture](https://github.com/FEUP-MEIC-DS-2026-27/h.i/wiki/images/va3-architecture.png)

Source: [`va3-architecture.excalidraw`](https://github.com/FEUP-MEIC-DS-2026-27/h.i/wiki/images/va3-architecture.excalidraw)

- **One service, one database.** Each area owns its data and is the only one that writes to it, following the Services Layer of the [architecture](HumanISE.info-Architecture-Overview).
- **Changes go through Kafka.** Every create, update and delete is published to the area's topic. Other services read the topic instead of calling the owner's API.
- **Search reads from Kafka, not from the services.** The Search Service consumes the topics and keeps an Elasticsearch index up to date. The micro-frontend searches through it.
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

**To do:** publish to `events.changes` (see [Kafka](#kafka)).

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

Every write publishes to `projects.changes`.

## Grants

Future. `grants-service` will own grants and their funding, and will follow the same pattern: its own database, a REST API under `/api/grants`, and changes published to `grants.changes`. The resource shape is not defined yet.

## Kafka

All VA3 services use the shared Kafka broker (the R&D Event Streaming Platform), not a broker per service.

| Topic | Producer | Consumers |
| --- | --- | --- |
| `events.changes` | `events-service` | `search-service` |
| `projects.changes` | `projects-service` | `search-service` |
| `grants.changes` | `grants-service` | `search-service` |

**Message**

The key is the entity `id`, so every change to the same entity lands in the same partition, in order.

```json
{
  "op": "upsert",
  "id": "INE-25-0013",
  "occurredAt": "2026-11-17T10:00:00Z",
  "data": { "...": "the full entity, as returned by GET /api/<area>/{id}" }
}
```
- `op` is `upsert` for create and update, and `delete` for delete. A `delete` message has `data: null`.
- `data` always carries the full entity, never a partial diff, so a consumer does not need to call the owner's API.
- Topics use `cleanup.policy=compact`, so Kafka keeps the latest message per `id` and a new consumer can rebuild its state by reading from the start.

A service publishes after its database write succeeds. If the publish fails, the write still stands and the publish is retried.

## Search

`search-service` serves one search across projects, grants and events.

**How the index stays up to date**
1. A service writes to its database and publishes the change to its topic.
2. `search-service` consumes the topic. On `upsert` it indexes `data` in Elasticsearch; on `delete` it removes the document.
3. To rebuild the index, reset the consumer group and replay the topics from the start.

**Endpoint**

`GET /api/search?q=solar&types=project,event&page=1`

| Parameter | |
| --- | --- |
| `q` | Optional. Words, `"quoted phrases"` and `-excluded`. Empty lists everything, newest first. |
| `types` | Optional. Any of `project`, `grant`, `event`. Defaults to all. |
| `status`, `priority`, `projectType`, `client`, `department`, `manager` | Optional project filters. |
| `page` | Optional. Starts at 1, 20 results per page. |

```json
{
  "items": [{ "type": "project", "id": "INE-25-0013", "title": "Solar Power Installation - Hamburg #13", "description": "..." }],
  "page": 1,
  "hasMore": false
}
```

Results of all types are ranked together, because they come from one Elasticsearch index.
