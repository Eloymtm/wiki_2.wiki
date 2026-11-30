# Publications API

Dashboard and import service for the HumanISE.info publications radiator. It covers the user story "*As a HumanISE researcher, I want my publications to appear on the dashboard automatically*".

Publications are imported from three metadata providers:

| Source | What it adds |
| --- | --- |
| **ORCID** | The researcher's self-claimed works, identifiers, and years |
| **OpenAlex** | Broad coverage, venues, authors, and DOIs |
| **Crossref** | Publisher metadata and canonical DOIs |

The Go service merges the results, removes duplicates, and serves the
[Publications & Venues](Value‐Areas) frontend in `h.i`. The [Publications API
repository](https://github.com/FEUP-MEIC-DS-2026-27/Publications-API-Repo) maintains the
backend and its [OpenAPI contract](https://github.com/FEUP-MEIC-DS-2026-27/Publications-API-Repo/blob/main/openapi.yaml).
The integrated Compose stack pulls the `publications-service` image from GHCR.

## Backend repository layout

```text
cmd/server/     Go entry point
internal/       API, importer, sources, store and configuration
Dockerfile      Container image definition
go.mod, go.sum  Go module definition
openapi.yaml    API contract
```

## Run through the shell

Follow [Getting Started](Getting-Started) to configure the Compose environment in `h.i/federation-value-areas`,
then start the integrated stack with `docker compose up --build`. Open `http://localhost/va2/publications`
or call `http://localhost/api/publications` using the default shell port. The shell forwards the request to
`publications-service:8080` on the Compose network. The integrated Compose configuration
does not publish the Publications API container port directly on the host.

The [original Publications API page](Original-Wiki-Technical-and-Design#publications-api) preserves the earlier three-checkout debugging workflow and its examples.

### Database

The backend connects to the shared [Publications and Venues PostgreSQL database](Publications-and-Venues-Database).
In the integrated stack it connects to `publications-db`. The connection string
is assembled at startup from the `POSTGRES_HOST`, `POSTGRES_PORT`,
`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, and `POSTGRES_SSLMODE`
variables.

## HTTP endpoints

The service listens on `:8080` by default. On startup, it adds the journal favorites table and
publication classification columns if they are missing. Favorites are scoped to the selected
researcher's ORCID.

- `GET /api/healthz` — internal liveness probe, available when calling the Go backend directly
- `GET /api/publication-researchers` — registered researchers
- `GET /api/publications` — stored publications with optional `orcid`, `year_from`, `year_to`, `venue`, `topic` (whole topic name), `keyword` (substring), `page`, and `page_size`. Filters combine with AND.
- `GET /api/publications/venue-stats?year_from=&year_to=` — distinct publication counts by venue or journal for registered researchers. Both year bounds are optional and inclusive.
- `POST /api/publications` — add one publication to a profile by DOI; body `{ "orcid": "0000-0002-1825-0097", "doi": "10.1145/1234567.1234567" }`. Set `"downloadPdf": true` to also attach an open-access PDF when a provider has one.
- `PUT /api/publications/{id}` — edit `title`, `year`, `venue` and `type` using the associated researcher's `orcid`. The stored author list is preserved.
- `GET /api/publication-researchers/{orcid}/journal-favorites` — list journal venue favorites for a researcher
- `PUT` / `DELETE /api/publication-researchers/{orcid}/journal-favorites/{venue}` — add or remove a favorite journal venue
- `GET /api/publications/{id}/files` — list the full-text files attached to a publication
- `POST /api/publications/{id}/files` — upload a PDF (`multipart/form-data`: `orcid`, `file`, optional `version` and `replace`)
- `GET /api/publications/{id}/files/{fileID}` — download or open a stored PDF
- `PUT /api/publications/{id}/files/{fileID}` — change a file's version label with a JSON body containing `orcid` and `version`
- `DELETE /api/publications/{id}/files/{fileID}?orcid=...` — delete a file
- `GET /api/dois?doi=10.1145/1234567.1234567` — look up publication metadata without saving it
- `POST /api/imports` — register an ORCID and start an import; body `{ "orcid": "0000-0002-1825-0097" }`. Set `"downloadPdfs": true` to download open-access PDFs (off by default).
- `GET /api/imports/{id}` — poll an import job

The gateway routes `/api/publications`, `/api/publication-researchers`, `/api/imports`, and `/api/dois` to
the Publications API. For the journal catalogue, it routes `GET /api/journals` to the Venues API
at `/api/v1/journals`. The standalone Publications backend also implements `GET /api/journals`.
Use the [gateway configuration](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/deploy/nginx-shell.conf)
for route ownership and the [OpenAPI contract](https://github.com/FEUP-MEIC-DS-2026-27/Publications-API-Repo/blob/main/openapi.yaml)
for response shapes, pagination and validation.

### Related VA2 services

| Service | Gateway routes and responsibility |
| --- | --- |
| [Venues API](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/services/venues/README.md) | `/api/venues` and `/api/journals` serve venue and journal data, editions, rankings, deadlines and venue discussions. |
| [Venue Writer](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/services/venue-writer/README.md) | `/venues/va2/v1/...` manages venues, editions, tracks and deadlines. Follow the service's API key instructions. |
| [Venue Lists](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/services/venue-lists/README.md) | `/api/lists` manages custom venue lists. `POST /api/publication-reports` reports a wrong or missing publication. Signed-in routes cover followed venues, attendance, notifications and next-edition alerts. |
| [Writing Assistant](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/services/writing-assistant/README.md) | `POST /api/citations` looks up citation counts and open-access links for DOIs. `POST /api/paper-chat` answers questions about a publication. |
| [Conference Importer](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/services/conference-importer/README.md) | Imports conference information into PostgreSQL and supplies venue classification and summaries. |

#### Researcher registry and storage

Researchers and their publications are stored in the existing PostgreSQL database.

- `person` and `author` hold a researcher: the ORCID is in `author.orcid` and the resolved public name is in `person.name`. Any author row with an ORCID is treated as a registered researcher.
- `publication` stores the work itself, shared by DOI. Works without a DOI use a stable internal placeholder DOI because the column is `NOT NULL`; the API hides that value and still returns `doi: null` (placeholder behaviour, needs to be changed later).
- OpenAlex supplies `keywords`, `topics` (subfields such as Artificial Intelligence) and `domains` (fields such as Computer Science). `GET /api/publications` returns these arrays with the most relevant terms first and duplicates removed. For works with no stored terms, the arrays are empty. The service stores them in three `TEXT[]` columns that it adds to `publication` at startup if needed. Importing without terms, such as when OpenAlex is unavailable, and adding a work by DOI without terms preserve the values already stored.
- The venue is stored as an `academic_activity`: journals map to `journal`, and conference and workshop papers map to `event_series`.
- `publication_file` stores every attached full text: its version (`preprint`, `postprint`, `published`), origin (`open-access` or `upload`), size, and the path on disk under `PDF_STORAGE_DIR`. At most one automatically imported open-access copy is kept per publication; uploaded versions can coexist.

Running an import registers the ORCID and begins filling its publication list. The name is resolved from ORCID (falling back to OpenAlex), so the dashboard shows a real name rather than a bare identifier. Imported ORCIDs appear in `GET /api/publication-researchers`, in the dashboard, and in any optional scheduled imports.

Automatic imports are **optional and off by default**:

- `AUTO_IMPORT_ON_START=true` imports every registered researcher once when the server starts.
- `AUTO_IMPORT_SCHEDULE=true` repeats the import for every registered researcher every `IMPORT_INTERVAL` (default `12h`).
- With both flags unset, the service only imports on demand through `POST /api/imports`.

VA4 uses a separate Compose job, `publications-import`, to read publications from this service for indicators
1.1.1, 1.1.2 and 1.1.5. It runs every six hours by default (`PUBLICATIONS_IMPORT_INTERVAL=21600`)
and retains the previous indicator values if the API is unavailable. See the
[Compose job](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/compose.yaml).

## Configuration

The backend reads its environment and an optional `.env` file in the directory from which it starts.
The table lists backend defaults. See the integrated `publications-service` block for Compose-specific values.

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

## Develop locally

To use the standalone VA2 dev server, expose the Publications API only on the local machine.
Create a local Compose override in `h.i/federation-value-areas`, for example `compose.publications.local.yaml`:

```yaml
services:
  publications-service:
    ports:
      - "127.0.0.1:8200:8080"
```

From `h.i/federation-value-areas`:

```bash
docker compose -f compose.yaml -f compose.publications.local.yaml up -d publications-db publications-service
curl http://127.0.0.1:8200/api/healthz
pnpm install
pnpm --filter @value-areas/va2 dev
```

Open `http://localhost:3002`. The [VA2 dev proxy](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/apps/va2/rsbuild.config.ts)
also has separate local targets for Venues, Venue Lists and Writing Assistant. Use the integrated shell
to develop against the full set of gateway routes and signed-in features.

For backend changes, use the [Publications API source checkout](https://github.com/FEUP-MEIC-DS-2026-27/Publications-API-Repo).
Its `.env.example` lists the database and API settings. For a database-only setup on the host, follow the
[standalone database instructions](Publications-and-Venues-Database#standalone-database).
Run the server from the backend root with `go run ./cmd/server`, setting `ADDR=127.0.0.1:8200` for the VA2 dev proxy.

For stored PDF files, back up the directory configured by `PDF_STORAGE_DIR` separately from PostgreSQL.
The [backend image](https://github.com/FEUP-MEIC-DS-2026-27/Publications-API-Repo/blob/main/Dockerfile)
declares a `/data` volume, and the integrated Compose configuration does not name a PDF volume.
Check the actual mount before recreating the container if you need to retain uploads.

## Tests

From the Publications API repository root:

```bash
go test ./...
go vet ./...
```

The store integration tests use a real PostgreSQL database and are skipped unless `TEST_POSTGRES_DSN` is set:

```bash
TEST_POSTGRES_DSN='postgres://test:test@localhost:5432/test?sslmode=disable' go test ./internal/store
```
