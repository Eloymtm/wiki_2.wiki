# Researchers and Teams Sprint 0 Data Model

This prototype record preserves the Researchers and Teams model documented on 7 November 2026. See [VA1 Researchers and Teams](Value%E2%80%90Areas#va1-researchers-and-teams) for the current API and schema.

## Scope

The Sprint 0 model covers the following concepts.

- Researchers
- Teams
- Team memberships
- Research topics
- Researcher contracts / scholarships
- Projects
- Researcher allocation to projects

It is intended mainly to support Sprint 0 prototypes and should not yet be considered a final representation of the real INESC TEC data model.

---

## Main Entities

### Researcher

Represents a researcher/person visible in HumanISE.

Prototype attributes include the following.

- `id`
- `name`
- `role`
- `member_status`
- `employment_type`
- `skills`
- `research_history`

The model may later be extended with additional demographic attributes required by People-related KPIs.

---

### Team

Represents a team used by the Researchers & Teams prototypes.

Prototype attributes include the following.

- `id`
- `name`
- `description`
- `status`

> **Note:** Teams are currently used as a product/prototype abstraction. Their exact correspondence to the real organisational structure of INESC TEC still needs to be validated.

---

### Team Membership

Represents the relationship between a researcher and a team.

Prototype attributes include the following.

- `team_id`
- `researcher_id`
- `is_leader`
- `start_date`
- `end_date`

This intermediate entity allows:

- one researcher to belong to multiple teams;
- one team to contain multiple researchers;
- leadership information to be represented;
- membership history to be represented over time.

---

### Researcher Contract

Represents contract or scholarship information associated with a researcher.

Prototype attributes include the following.

- `id`
- `researcher_id`
- `type`
- `start_date`
- `end_date`

---

### Research Topic

Represents a research topic or area of interest.

Prototype attributes include the following.

- `id`
- `name`

Researchers and teams may both be associated with multiple research topics.

---

### Project

Represents a project referenced by People-related functionality.

Prototype attributes include the following.

- `id`
- `name`
- `status`

Projects belong mainly to another Value Area, so this entity is currently included only with the minimum data needed by Researchers & Teams prototypes.

---

### Researcher Project Assignment

Represents the relationship between a researcher and a project.

Prototype attributes include the following.

- `researcher_id`
- `project_id`
- `allocation_percentage`

This supports prototype functionality related to researcher involvement and allocation across projects.

---

## Main Relationships

The prototype represents the following relationships.

```text
Researcher * ---- * Team
 (via Team Membership)

Researcher * ---- * Research Topic

Team       * ---- * Research Topic

Researcher 1 ---- * Researcher Contract

Researcher * ---- * Project
  (via Researcher Project Assignment)
```

---

## Sprint 0 PBI Coverage

The model supported the main PBIs selected for the Researchers & Teams Sprint 0 prototypes, including:

- High-Level People Metrics
- Team Information / Overview
- People Distribution across Projects
- People by Research Topic
- Current / Former Member Status
- Personal Researcher Profile
- Researcher Contract / Scholarship Information
- Researcher Project Assignments and Allocation Percentages
- Create / Edit Formal Teams

Some PBIs depend on information owned by other Value Areas, especially Projects and Publications. For Sprint 0, these dependencies are represented using mock data where necessary.

---

## Mock Database

The PostgreSQL database implements the common structure described above and contains sample data used by the Researchers & Teams prototypes.

The [Sprint 0 SQL schema](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/d019d77b66b81d6f0f2de60ce5cdd01ec2b51e9b/federation-value-areas/services/people-teams/database/init.sql) is linked at the same repository revision as the diagram.

---
## Data Model Diagram

The Sprint 0 diagram provides a visual representation of the entities, attributes and relationships described on this page.


![Researchers and Teams Sprint 0 data model](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/d019d77b66b81d6f0f2de60ce5cdd01ec2b51e9b/docs/mock_database.png?raw=true)
