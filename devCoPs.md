# Development Communities of Practice

The communities cover architecture, technologies and frameworks, development environments and tooling, and AI-assisted software engineering. See the [original course brief](Original-Wiki-Project-and-Course#home) for the initial scope.

## Continuous integration

The checked-in workflows use the course's GitHub Actions self-hosted runner, with the `self-hosted`, `linux`, and `x64` labels. Some jobs also specify the `Default` runner group. Members with access to [organization runner settings](https://github.com/organizations/FEUP-MEIC-DS-2026-27/settings/actions/runners) can check availability and repository access there.

| Workflow | Coverage |
| --- | --- |
| [CI](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/.github/workflows/ci.yml) | VA2 type checking and unit tests, auth BFF unit tests, and Go vet and tests for Venue Lists and Writing Assistant. |
| [Venues service](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/.github/workflows/venues.yml) | Venues service tests with Python and pytest. |
| [Project status](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/.github/workflows/project-status.yml) | Gateway integration tests in an isolated Compose stack. |
| [Compose port guard](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/.github/workflows/compose-port-guard.yml) | Checks that the integrated Compose file publishes only the shell, with port 80 by default. |

Use the [CI guide](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/docs/ci.md) for runner access, GHCR pulls, isolation and cleanup. Check each workflow's triggers when working on a service.

## DevOps proposals

Group T01G04 proposed the practices below. The workflow table records the checks currently configured in the main repository.

### 1 - Automated Code Formatting & Linting
- Automatically checking that code conforms to the team's style guide for the language that is currently being submitted to the PR (e.g., indentations, variable naming, import ordering) before it can pass.

### 2 - Dependency Vulnerability Scanning
- Every time a developer adds or updates an external library/package (like npm or pip packages), CI automatically scans it against known security vulnerability databases.

### 3 - Automated Secret & Key Detection
- Scanning all committed code and Pull Requests for accidentally hardcoded credentials (API keys, database passwords, tokens).

### 4 - Standardized Pull Request & Issue Templates
- Forcing every PR to auto-populate a checklist asking for specific info (e.g., "Which issue does this resolve? Have you updated the Wiki? Did you test locally?").

### 5 - Continuous Integration (CI) Test Matrices
- Running unit, integration, and contract tests across multiple system configurations or node versions simultaneously in parallel using GitHub Actions runners.

### 6 - Standardized PR Title & Conventional Commits Enforcement
- Automatically enforcing standard prefixes on pull request titles to maintain a clean and structured commit history.

### 7 - Automated Branch Naming
- Automatically validating that all branch names conform to a standard convention (<type>/<description>), ensuring a tidy, structured, and easily traceable git history.
