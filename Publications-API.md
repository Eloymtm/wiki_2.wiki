# Publications API

Query and import API for publications, owned by publications and venues (VA2).

**Contract:** [openapi.yaml](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/pubs-venues-import-pubs/federation-value-areas/services/publications/openapi.yaml)

**Base URL:** `http://localhost:8004/api` (local compose stack)

**Endpoints**
- `GET /publications`: filter by `orcid`, `year_from`, `year_to`, `venue`; newest first
- `GET /researchers`
- `POST /imports` and `GET /imports/{id}`: start and poll an import by ORCID iD
- `GET /healthz`

**Known limitations**
- Topic filtering returns 400 until topics are stored.
- Venue matching is a substring match on the venue name.
- Papers without a venue are stored under "Unknown venue".