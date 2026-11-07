## Researchers & Teams — Data Model and Mock Database

### Scope

The current model focuses on the following concepts:

- Researchers
- Teams
- Team memberships
- Research topics
- Researcher contracts / scholarships
- Projects
- Researcher allocation to projects

It is intended mainly to support Sprint 0 prototypes and should not yet be considered a final representation of the real INESC TEC data model.

---

### Main Entities

#### Researcher

Represents a researcher/person visible in HumanISE.

Current attributes include:

- `id`
- `name`
- `role`
- `member_status`
- `employment_type`
- `skills`
- `research_history`

The model may later be extended with additional demographic attributes required by People-related KPIs.

---

#### Team

Represents a team used by the Researchers & Teams prototypes.

Current attributes include:

- `id`
- `name`
- `description`
- `status`

> **Note:** Teams are currently used as a product/prototype abstraction. Their exact correspondence to the real organisational structure of INESC TEC still needs to be validated.

---

#### Team Membership

Represents the relationship between a researcher and a team.

Current attributes include:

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

#### Researcher Contract

Represents contract or scholarship information associated with a researcher.

Current attributes include:

- `id`
- `researcher_id`
- `type`
- `start_date`
- `end_date`

---

#### Research Topic

Represents a research topic or area of interest.

Current attributes include:

- `id`
- `name`

Researchers and teams may both be associated with multiple research topics.

---

#### Project

Represents a project referenced by People-related functionality.

Current attributes include:

- `id`
- `name`
- `status`

Projects belong mainly to another Value Area, so this entity is currently included only with the minimum data needed by Researchers & Teams prototypes.

---

#### Researcher Project Assignment

Represents the relationship between a researcher and a project.

Current attributes include:

- `researcher_id`
- `project_id`
- `allocation_percentage`

This supports prototype functionality related to researcher involvement and allocation across projects.

---

### Main Relationships

The main relationships currently represented are:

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

### Sprint 0 PBI Coverage

The current model supports the main PBIs selected for the Researchers & Teams Sprint 0 prototypes, including:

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

### Mock Database

The PostgreSQL database implements the common structure described above and contains sample data used by the Researchers & Teams prototypes.

The current schema is available at:

`services/people-teams/database/init.sql`

---
## Data Model Diagram

The current diagram provides a visual representation of the entities, attributes and relationships described on this page.


![docs/mock_database.png](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/d019d77b66b81d6f0f2de60ce5cdd01ec2b51e9b/docs/mock_database.png)

> **TODO / NOTE:** Upload the final Data Model diagram to the repository/wiki and replace this note with the correct image reference.
>
> Example:
> `![Researchers & Teams Data Model](../path/to/data-model.png)`

---