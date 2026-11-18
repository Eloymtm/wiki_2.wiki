The runner of github actions is running: https://github.com/organizations/FEUP-MEIC-DS-2026-27/settings/actions/runners

To use it you need to specify runs-on: [self-hosted, linux, x64] in the workflows.

# Authors: Group T01G04

Here are our suggestions for the DevOps of the system:

## 1 -  Automated Code Formatting & Linting
- Automatically checking that code conforms to the team's style guide for the language that is currently being submitted to the PR (e.g., indentations, variable naming, import ordering) before it can pass.

## 2 - Dependency Vulnerability Scanning
- Every time a developer adds or updates an external library/package (like npm or pip packages), CI automatically scans it against known security vulnerability databases.

## 3 - Automated Secret & Key Detection
- Scanning all committed code and Pull Requests for accidentally hardcoded credentials (API keys, database passwords, tokens).

## 4 - Standardized Pull Request & Issue Templates
- Forcing every PR to auto-populate a checklist asking for specific info (e.g., "Which issue does this resolve? Have you updated the Wiki? Did you test locally?").

## 5 - Continuous Integration (CI) Test Matrices
- Running unit, integration, and contract tests across multiple system configurations or node versions simultaneously in parallel using GitHub Actions runners.

## 6 - Standardized PR Title & Conventional Commits Enforcement
- Automatically enforcing standard prefixes on pull request titles to maintain a clean and structured commit history.

## 7 - Automated Branch Naming & PR Standardization
- Automatically validating that all incoming Pull Request titles follow the Conventional Commits specification and that source branch names conform to a standard convention (<type>/<description>), ensuring a tidy, structured, and easily traceable git history.