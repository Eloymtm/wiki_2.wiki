# Team 6.4

The team works on Publications and Venues (VA2) in HumanISE. This page records the sprint backlog, delivery evidence and retrospective actions.

| GitHub username | Role |
| --- | --- |
| [MigFOliv](https://github.com/MigFOliv) | Developer |
| [fmbb8](https://github.com/fmbb8) | Developer |
| [sophcruz](https://github.com/sophcruz) | Developer |
| [up202305199](https://github.com/up202305199) | Developer |

**To confirm with the team** — Full names, Scrum Master, and any team-specific working agreements.

## Sprint 0 — Prototype

**To complete from the Sprint 0 records** — Link the prototype and list the assigned stories, each member's contribution, demo outcomes and retrospective actions.

## Sprint 1 — Publications and Venues

3–16 November 2026.

### Sprint Planning

**To complete from the Sprint 1 Scrum board** — Add the planned stories, assignees and estimates. Check whether stories merged after 16 November were carried over.

### Sprint Review

| Story | Contributor | Result |
| --- | --- | --- |
| Recommend papers by research topics [#149](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/149) | MigFOliv | Integrated on 16 November. [PR #548](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/548) |

**To complete with the team** — Confirm the rest of the Sprint 1 results, the retrospective and each member's happiness rating.

## Sprint 2 — Publications and Venues

17–30 November 2026. Progress as of 29 November.

### Sprint Planning

The Sprint 2 stories documented below cover publication discovery, citation counts, conference acceptance rates and duplicate venue management.

| Story | Contributor | Estimate |
| --- | --- | --- |
| Search publications by title, author or DOI [#896](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/896) | MigFOliv | Confirm on board |
| Merge venues [#899](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/899) | up202305199 | Confirm on board |
| See citation counts and most cited publications [#901](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/901) | fmbb8 | Confirm on board |
| View a conference's acceptance rate [#904](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/904) | MigFOliv | 5 |

### Sprint Review

| Story | Result |
| --- | --- |
| #896 | Merged. Searches the current catalogue by title keywords, partial author name or exact DOI. The final changes combine search with the existing Newest and Most cited options. The PR showed two approvals and four passing checks before merge. [PR #948](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/948) |
| #899 | In review at the last check. The updated PR migrates publications and tests a shared year where both linked records exist on the target. The review identified a remaining case involving a track or proceedings that exists only on the source venue. GitHub also reported a conflict in `venuesApi.ts`. [PR #964](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/964) |
| #901 | Merged on 27 November. Displays OpenAlex citation counts and sorts by most cited, with unavailable counts last. A review follow-up added pagination before caching unknown DOIs. [PR #917](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/917) |
| #904 | Merged on 26 November. Shows sourced rates for three ICSE editions and an unavailable state for venues with no recorded rate. The review prompted the API data, shared percentage formatter and tests for both scenarios. [PR #920](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/920) |

Other VA2 work integrated during the sprint includes the notification channel preference, publication-specific AI chat, global publication AI chat and the venue submission rules guide. [PR #568](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/568) · [PR #843](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/843) · [PR #557](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/557) · [PR #832](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/832)

**To complete from the Sprint 2 board** — Confirm the full story list, assignees, estimates and final statuses before calculating delivered points.

### Sprint Retrospective

#### What went well

- The team reviewed both data and UI behavior. Reviews led to API coverage for acceptance rates, improved handling of OpenAlex pagination, and more robust ordering for publications with missing years. [PR #920](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/920) · [PR #917](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/917) · [PR #948](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/948)
- The search and citation features touched the same screen. The integration kept both filtering and citation sorting, with a test that exercises them together. [PR #948](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/948)

#### Impediments

- The self-hosted runner ran out of disk space while restoring the Go cache after #920 was merged. The team disabled cache restoration for the Venue lists job while retaining its vet and test steps. [PR #947](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/947)
- The Compose port guard waited for a self-hosted runner, then passed on #948. A trial with a GitHub-hosted runner could not start because of a billing restriction. [PR #948](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/948) · [PR #968](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/968)

#### What to improve

- Coordinate PRs that touch the same files and rerun the affected tests after updating from `main`.
- Include database integration tests for relationships that exist only on the source when moving or merging records.
- Record recurring runner issues with their job logs and identify who can act on them.

#### Proposed action points

| Action | Proposed owner | Check |
| --- | --- | --- |
| Coordinate dependencies during planning | Scrum Master and story owners | Each story with a dependency links to it on the board. |
| Verify data migration edge cases before approval | PR author and reviewer | Migration tests cover shared and source-only relationships. |
| Track repeat CI infrastructure failures | Scrum Master and CI maintainer | Each recurring failure has a linked job log and an owner. |

#### Happiness Meter

Scale used in the example: 😀 happy, 😐 neutral, ☹️ sad.

| GitHub username | Sprint 2 |
| --- | --- |
| MigFOliv | To collect |
| fmbb8 | To collect |
| sophcruz | To collect |
| up202305199 | To collect |
