Projects, Grants and Events are part of [Value Area 3](Value‐Areas), alongside partners, software and supervisions. The shell gateway exposes the routes below. The service repositories and READMEs contain the full contracts and standalone development instructions.

## Services and gateway routes

The [original VA3 API page](Original-Wiki-Technical-and-Design#projects-grants-and-events-api) preserves the initial design, example payloads, and original diagrams.

| Area | Gateway route | Implementation |
| --- | --- | --- |
| Projects | `/api/projects` | [Projects Service](https://github.com/FEUP-MEIC-DS-2026-27/Projects-Service) runs on .NET with PostgreSQL and Flyway migrations. |
| Search | `/api/search` | [Search Service](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service) uses Elasticsearch for projects and queries the Events service for events. |
| Events | `/api/events` | [Events service](https://github.com/FEUP-MEIC-DS-2026-27/h.i/tree/main/federation-value-areas/services/events) runs on Java 21, Spring Boot and MongoDB. |
| Event subscriptions | `/api/protected/event-subscriptions` | The Events service receives a verified account from the shell gateway. |
| Grant Explorer | `/remotes/grant-explorer/api/grants` | [Grant Explorer](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-T04G04) runs as a Go API on SQLite and a federated React app. |
| Projects and milestones | `/api/project-status`, `/api/project-status/events` | [Project Status](https://github.com/FEUP-MEIC-DS-2026-27/T04G02-Prototype) exposes the dashboard API and a server-sent event stream. |
| Project Funding | `/api/funding/` | [Project Funding](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/services/project-funding/README.md) is a Django API with PostgreSQL and a Kafka consumer. The dashboard is served under `/funding/`. |
| Consortium partners and activity | `/api/partners`, `/api/activity` | [Partners and Activity services](https://github.com/FEUP-MEIC-DS-2026-27/h.i/tree/main/federation-value-areas/services) serve partner records and activity history. |
| Financial analytics | `/api/v1/analytics/` | [Financial Analytics](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/services/analytics/README.md) serves financial data and aggregations. |

The [VA3 News Feed](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/apps/va3/NEWS_FEED.md) builds announcements from Project Status and Financial Analytics data.

## Search architecture

![VA3 search architecture showing requests through the shell gateway, live Events queries, and the Elasticsearch project index fed by Projects and Kafka](images/va3-architecture.png)

[Editable Excalidraw source](images/va3-architecture.excalidraw) · [Gateway routes](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/deploy/nginx-shell.conf) · [Compose services](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/compose.yaml)

1. The VA3 app calls `GET /api/search`. The gateway forwards it to Search Service as `GET /api/v1/search`.
2. Search Service loads projects from `GET /api/projects` at startup and indexes them in Elasticsearch. It applies subsequent messages from the `projects` topic on `post-events-kafka`.
3. Search Service sends live `GET /api/events/search` requests to Events. Project results are listed first and event results follow. Each group uses its own ranking.

The supported `types` values are `project` and `event`. Repeat the parameter to request both or omit it to include both. `q` is the search text. Use `page` starting at 1 and project filters such as `status`, `priority`, `projectType`, `client`, `department`, `manager`, `startDate`, `endDate`, `minFunding`, and `maxFunding`. The response includes `items`, `page`, `hasMore`, `filters`, and `unavailable`. The `unavailable` array identifies a source that could not be searched while results from the other source may still be available. See the [Search Service API reference](https://github.com/FEUP-MEIC-DS-2026-27/Search-Service/blob/main/search-service/README.md#api).

## Projects

`projects-service` owns the project records. The integrated stack pulls its API and migration images. Development loads demo projects through Flyway.

| Request | Response |
| --- | --- |
| `GET /api/projects` | `200` with projects ordered by `start`. |
| `GET /api/projects/{id}` | `200` or `404`. |
| `POST /api/projects` | `201` with `Location`, `400` for invalid input, or `409` when the code is taken. |
| `PUT /api/projects/{id}` | `200`, `400` for invalid input, or `404`. |
| `DELETE /api/projects/{id}` | `204` or `404`. |

A project has a code (`id`), `title`, `description`, `status`, `priority`, `projectType`, `client`, `department`, `manager`, `start`, and `end`. The response also includes approved `funding` in euros (nullable), `grantIds`, `researcherIds`, `partnerIds`, and the server-maintained UTC `updatedAt`. Project status is one of `Planned`, `Active`, `On Hold`, `Completed`, and `Cancelled`. Priority is one of `Low`, `Medium`, `High`, and `Critical`. An end date must be on or after the start date. Project updates preserve existing grant and partner associations. Use the [Projects Service API reference](https://github.com/FEUP-MEIC-DS-2026-27/Projects-Service/blob/main/projects-service/README.md#api) for input validation, writable fields and example responses.

Project Status imports project records when it starts and its source consumer follows the `projects` Kafka topic. In Project Status, milestones can be updated. The Projects service owns the status and deadline of its imported records. A request to change either through Project Status returns `409`. See [Project Status integration](https://github.com/FEUP-MEIC-DS-2026-27/h.i#project-status-service-va3).

## Events

The current service is in `federation-value-areas/services/events`. The [Events prototype](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_MEIC02T1) records its origin.

| Request | Response |
| --- | --- |
| `GET /api/events` | `200` with events ordered by `start`. |
| `GET /api/events/search?q=&offset=0&limit=20` | `200` with full-text results. `limit` is 1–100. A blank `q` lists events newest first. |
| `GET /api/events/{id}` | `200` or `404`. |
| `POST /api/events` | `201` with `Location`, or `400` for invalid input. |
| `PUT /api/events/{id}` | `200`, `400`, `404`, or `409` when capacity is below the registration count. Changing the date, time or location of an upcoming event can notify subscribers. |
| `POST /api/events/{id}/cancel` | `200` with `status: "CANCELLED"`, or `404`. Cancelling an upcoming event notifies subscribers. |
| `DELETE /api/events/{id}` | `204` and removes registrations and subscriptions, or `404`. Subscribers can receive a cancellation email. |
| `GET /api/events/{id}/registrations` | `200` with registrations oldest first, or `404`. |
| `POST /api/events/{id}/registrations` | `201` with `Location`, `400`, `404`, or `409` for duplicate email or full capacity. |
| `DELETE /api/events/{id}/registrations/{registrationId}` | `204`, `404`, or `409` after the event has ended. |

Event responses include `id`, `type`, `title`, `start`, `end`, `location`, `capacity`, `summary`, `details` (label/value rows), `keywords`, and `status` (`SCHEDULED` or `CANCELLED`). Create and update take the same request fields, with `id` and `status` managed by the service. The required fields are `type`, `title`, `start`, `end`, and `location`. The end must be on or after the start. `capacity` is positive when supplied. `null` means unlimited. Event dates are local times in `EVENTS_TIME_ZONE`, which defaults to `Europe/Lisbon`.

Example create or update request body

```json
{
  "type": "PhD Defence",
  "title": "Mobility in low-density areas",
  "start": "2027-01-14T09:30:00",
  "end": "2027-01-14T12:00:00",
  "location": "Faculdade de Engenharia, Universidade do Porto",
  "capacity": null,
  "summary": "A thesis defence on transport access in rural areas.",
  "details": [{ "label": "Research area", "value": "Transport planning" }],
  "keywords": ["mobility"]
}
```

Registration requests contain `name` and `email`. Responses add `id`, `eventId`, and `registeredAt`. The service stores lower-case email addresses.

Signed-in users can list, subscribe, change reminders or unsubscribe under `/api/protected/event-subscriptions`. When subscribing, choose from `ONE_WEEK`, `ONE_DAY`, and `ONE_HOUR`. Every notification email links to `/api/event-subscriptions/unsubscribe`. Use the [Events API documentation](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/services/events/README.md) for status codes, reminder timing, Mailpit testing and backend/frontend test commands.

The prototype repository also contains `data-generator/`, which publishes synthetic event payloads to a prototype `events` topic. The integrated Events service currently uses MongoDB and serves events over HTTP. Its demo events are seeded from `src/main/resources/seed/events.json` when the collection is empty.

## Grants

The Grant Explorer runs as `grant-funding-service-api` and `grant-funding-service-web` in the integrated stack. VA3 loads the `grants/App` remote from `/remotes/grant-explorer/mf-manifest.json`. The shell forwards that prefix to the web container, which proxies the API requests to the Go service.

| Request through the shell | Response |
| --- | --- |
| `GET /remotes/grant-explorer/api/grants` | `200` with grants ordered by award date and then ID, oldest first. Optional filters are `funder` (name or ID), `team` (name), `year` (award year), and `theme` (name). A supplied year must be a positive integer, or the API returns `400`. |
| `GET /remotes/grant-explorer/api/funders` | `200` with `{id, name}` entries and string IDs. |
| `GET /remotes/grant-explorer/api/teams` | `200` with `{id, name}` entries and integer IDs. |
| `GET /remotes/grant-explorer/api/themes` | `200` with `{id, name}` entries and integer IDs. |
| `GET /remotes/grant-explorer/api/health` | `200` with `{"status":"ok","service":"grant-api"}` or `503` with `"status":"error"` when the database is unavailable. |

These routes are read-only. When running the grant app on its own, call its `/api/...` paths directly. The `Grant` response includes `id`, `projectId`, `title`, `funderId`, `funder`, `team`, `themes`, `year`, `amount`, `status`, `awardDate`, and nullable `expirationDate`. A grant belongs to a project, and the project belongs to a delivery team. `title` and `themes` describe the funded project. Status can be `pending`, `approved`, `denied`, `active`, `completed`, or `expired`. SQLite updates the status when a past expiration date is inserted or set.

See the [Grant Explorer SQLite schema](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-T04G04/blob/master/backend/data/scheme.sql), [response models](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-T04G04/blob/master/backend/internal/models/grants/grants.go), and [HTTP handlers](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-T04G04/blob/master/backend/cmd/api/controllers/grants/grants.go). The grant API currently uses a no-op event publisher.

Project Funding provides a separate view of project disbursements, including project and partner lists and summary endpoints with year and partner filters. Its consumer accepts `funding.events` on the shared `kafka` broker. See the [Project Funding contract and Kafka events](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/services/project-funding/README.md#http-api-endpoints).

## Kafka project changes

The [Post Events service](https://github.com/FEUP-MEIC-DS-2026-27/Kafka) stores project change events in `post-events-db` and publishes `created`, `updated`, and `deleted` events to `projects`, keyed by project ID. The integrated broker is `post-events-kafka:9092`. Search and the Project Status source consumer subscribe to this topic. The Projects service does not publish directly. Changes come from the Post Events API and, in development, its demo generator. Disable the generator in the integrated stack with `POST_EVENTS_GENERATOR_ENABLED=false`.

## Run through the shell

Follow [Getting Started](Getting-Started) to run the integrated shell. Example read requests using the default Compose address

```bash
curl http://localhost/api/projects
curl 'http://localhost/api/search?types=project&types=event'
curl http://localhost/api/events
curl http://localhost/remotes/grant-explorer/api/grants
```

Use the service references above for standalone API and test commands. Signed-in event subscription requests use a session configured through the [authentication setup](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/docs/authentication.md).
