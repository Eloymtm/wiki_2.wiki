# Value Areas

The HumanISE.info shell loads four independently owned value areas. The [architecture overview](HumanISE.info-Architecture-Overview) describes their integration and authentication, and [Teams and Sprints](Teams-and-Sprints) links the class and team records.

| Value area | Classes | Course contact |
| --- | --- | --- |
| [VA1 · Researchers and Teams](#va1-researchers-and-teams) | 1MEIC05, 1MEIC07 | Daniel |
| [VA2 · Publications and Venues](#va2-publications-and-venues) | 1MEIC03, 1MEIC06 | Carlos |
| [VA3 · Projects, Partners, Grants and Events](#va3-projects-partners-grants-and-events) | 1MEIC02, 1MEIC04 | Filipe |
| [VA4 · Strategic Goals and Indicators](#va4-strategic-goals-and-indicators) | 1MEIC01 | Ademar |

## VA1 Researchers and Teams

The integrated VA1 frontend is in `apps/va1`. Compose uses the published Go People & Teams image and its own PostgreSQL data volume. Use the backend repository for the current API contract and schema.

- [VA1 contributor guide](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/apps/va1/README.md) describes the Teams directory, history and composition, role-gated membership edits, researcher search and profiles, and demo data.
- [People & Teams service](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service) owns the [API contract](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service/blob/main/docs/api-contract.md) and [database schema](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service/blob/main/docs/database-schema.md).
- [Collaboration Network Service](https://github.com/FEUP-MEIC-DS-2026-27/Collaboration_Network_Service) powers the researcher and interactive collaboration graphs using data from People & Teams. See [VA1 services and permissions](HumanISE.info-Architecture-Overview#va1-researchers-and-teams) for how the shared session and VA1 authorization fit together.
- [Team structure import](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/docs/team-import.md) covers preview, confirmation, and preservation of manual edits. [Researcher ingestion and source management](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/docs/researcher-ingestion.md) covers administrator access, configured source inventory, and manual import.
- [Researchers and Teams Sprint 0 data model](Researchers-and-Teams-Sprint-0-Data-Model) preserves the original prototype diagram and SQL reference.
- The [original Value Areas page](Original-Wiki-Technical-and-Design#value-areas) has the prototype model in its original wording.

## VA2 Publications and Venues

- [Publications API](Publications-API) and [Publications and Venues Database](Publications-and-Venues-Database) cover the shared data, API ownership, and how to run or extend it.
- [VA2 feature guide](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/apps/va2/README.md) covers the catalogue, publications, venue discovery, and notifications.
- [Team 6.1 Sprint 2 mockups](Mockups-for-Team-6.1-Sprint-2) record the proposed designs.

## VA3 Projects Partners Grants and Events

- [Projects, Grants and Events API](Projects,-Grants-and-Events-API) covers the gateway contracts, search and ingestion, and links to the related services.
- [Project Funding](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/services/project-funding/README.md) documents the funding dashboard and its ingestion.
- [News Feed](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/apps/va3/NEWS_FEED.md) documents the news feed, its data, and how to run it.

## VA4 Strategic Goals and Indicators

- [Strategic Alignment](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment) owns the deployed VA4 remote and its planning, metrics, and dashboards services. The `apps/va4` workspace in `h.i` provides the local contract stub.
- [Publications indicator import](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/blob/main/docs/publications-import.md) feeds VA4 indicators 1.1.1, 1.1.2, and 1.1.5 from the VA2 Publications API. The owner repository also documents the [researcher simulation](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment/blob/main/docs/researcher-simulation.md) and other demo indicators.
- [Strategic Goals and Indicators mockups](Mockups-for-Strategic-Goals-and-Indicators) preserve the original design references and link to current features.
