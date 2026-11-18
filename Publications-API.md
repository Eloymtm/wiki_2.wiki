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
