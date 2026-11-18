# Academic Venues and Publications Database

## Overview

This PostgreSQL schema models academic publishing venues and their associated research activity. It supports:

- Journals and recurring event series (conferences, symposia, and workshops).
- Event editions, proceedings, tracks, and submission deadlines.
- People who may act as authors, committee members, or both.
- Committees, committee memberships, and track-level committee assignments.
- Publications, their authors, research fields, and associated files.
- User-defined lists of academic venues.
- Following academic venues.
- Notifying followers when a new edition of a followed venue is added.
- Tracking user attendance and interest in academic venues.
- Questions and replies associated with individual event editions.

The schema uses PostgreSQL-specific features, including identity columns, enumerated types, generated columns, PL/pgSQL triggers, and regular-expression checks.

## Database structure

### 1. Research fields

#### `field_of_research`

Stores Fields of Research (FoR) classifications.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Internal identifier. |
| `name` | `VARCHAR(255)` | Research field name. |
| `for_code` | `VARCHAR(20)` unique, not null | FoR classification code. |

A research field can be associated with many academic activities and publications.

### 2. Academic activities and venues

#### `activity_kind` enum

Allowed values: `journal`, `event`.

#### `academic_activity`

The common parent table for all academic activities. It contains shared venue information.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Activity identifier. |
| `kind` | `activity_kind` | Discriminator identifying the subtype. |
| `acronym` | `VARCHAR(50)` | Optional short name. |
| `name` | `TEXT` | Activity name; required. |
| `rank` | `VARCHAR(20)` | Optional ranking. |
| `rank_source` | `TEXT` | Source for the ranking. |
| `homepage_url` | `TEXT` | Venue homepage. |
| `created_at` | `TIMESTAMP` | Creation time; defaults to `now()`. |

The pair `(id, kind)` is unique so subtype tables can reference it.

#### `journal`

Represents a journal subtype of `academic_activity`.

- `activity_id` is both the primary key and a foreign key to `academic_activity`.
- `kind` defaults to `journal` and is constrained to `journal`.
- Deleting the parent activity cascades to this row.

#### `event_series`

Represents a recurring conference, symposium, or workshop series.

| Column | Type | Description |
|---|---|---|
| `activity_id` | `INTEGER` PK/FK | Parent `academic_activity` identifier. |
| `kind` | `activity_kind` | Defaults to and must equal `event`. |
| `type` | `event_series_type` | Event category. |

#### `event_series_type` enum

Allowed values: `conference`, `symposium`, `workshop`.

#### `activity_for`

Join table connecting academic activities and research fields.

- Primary key: `(activity_id, for_id)`.
- Both columns are foreign keys with cascading deletes.
- An activity can have multiple fields, and a field can describe multiple activities.

#### `genre_source` enum

Defines who assigned the fields of research (genre) to an academic activity.

Allowed values:

- `ai`: Assigned by an AI classifier.
- `manual`: Assigned manually by an administrator.

**Note:** This enum is currently defined in the schema but is not yet used by any table or column.

### 3. Event editions, proceedings, and tracks

These tables describe individual editions of an event series.

#### `attendance_format` enum

Defines the available attendance formats for an event edition.

Allowed values:

- `in_person`: Physical attendance.
- `hybrid`: Both physical and virtual attendance.
- `virtual`: Online attendance.

A `NULL` value indicates that the attendance format is unknown.

#### `edition`

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Edition identifier. |
| `series_id` | `INTEGER` FK | References `event_series(activity_id)`. |
| `year` | `INTEGER` | Edition year. |
| `start_date` | `DATE` | Optional start date. |
| `end_date` | `DATE` | Optional end date. |
| `country` | `TEXT` | Country where the event takes place. |
| `city` | `TEXT` | Host city. |
| `source_url` | `TEXT` | Source for edition information. |
| `attendance_format` | `attendance_format` | Attendance format; nullable when unknown. |

Constraints:
- `(series_id, year)` is unique.
- `end_date` cannot be earlier than `start_date` when both dates are present.
- Deleting an event series cascades to its editions.

#### `proceedings`

Represents a proceedings collection for an edition.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Proceedings identifier. |
| `edition_id` | `INTEGER` FK | Parent edition. |
| `type` | `proceedings_type` | Proceedings category. |

#### `proceedings_type` enum

Allowed values: `main`, `companion`.

Only one proceedings row of each type can exist per edition, enforced by `UNIQUE (edition_id, type)`.

#### `track`

Represents a track within an event edition.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Track identifier. |
| `edition_id` | `INTEGER` FK | Parent edition. |
| `name` | `TEXT` | Track name; required. |
| `description` | `TEXT` | Optional description. |
| `source_url` | `TEXT` | Source for track information. |

Track names are unique within an edition: `UNIQUE (edition_id, name)`.

#### `submission_deadline`

Stores submission deadlines for a track.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Deadline identifier. |
| `track_id` | `INTEGER` FK | Track to which the deadline belongs. |
| `submission_type` | `TEXT` | Submission category (for example, a paper type). |
| `deadline` | `TIMESTAMP` | Deadline timestamp. |

Deleting a track cascades to its deadlines.

### 4. People, authors, and committees

#### `person`

Shared person record used by author and committee-member roles.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Person identifier. |
| `name` | `TEXT` | Person's name; required. |
| `email` | `VARCHAR(255)` | Optional email address. |
| `nationality` | `TEXT` | Optional nationality. |

A person can be both an author and a committee member because the role tables independently reference the same `person` row.

#### `author`

Adds author-specific and import metadata to a person.

| Column | Type | Description |
|---|---|---|
| `person_id` | `INTEGER` PK/FK | References `person(id)`. |
| `orcid` | `VARCHAR(19)` unique | Optional ORCID identifier. |
| `last_updated_at` | `TIMESTAMP` | Time author data was last updated. |
| `last_attempt_at` | `TIMESTAMP` | Time of the last import attempt. |
| `last_import_status` | `VARCHAR(20)` | Status of the last import. |

The ORCID check accepts the pattern `0000-0000-0000-0000`, with `X` permitted as the final character. ORCID values are nullable and unique when present.

#### `committee_member`

Marks a person as a committee member.

- `person_id` is both the primary key and a foreign key to `person(id)`.

#### `committee`

Stores committee definitions.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Committee identifier. |
| `name` | `TEXT` | Committee name; required. |
| `type` | `VARCHAR(50)` | Optional committee type. |

#### `committee_membership`

Associates committee members with committees and records their roles.

- `committee_member_id` references `committee_member(person_id)`.
- `committee_id` references `committee(id)`.
- `role` is required.
- Primary key: `(committee_member_id, committee_id, role)`.

The same person can therefore hold multiple roles in a committee, and can belong to multiple committees.

#### `track_committee`

Associates committees with event tracks.

- `track_id` references `track(id)`.
- `committee_id` references `committee(id)`.
- Primary key: `(track_id, committee_id)`.

### 5. Publications and authorship

#### `publication`

Stores publication metadata and links each publication to an academic activity.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Publication identifier. |
| `doi` | `VARCHAR(255)` unique, not null | DOI; one database row per DOI. |
| `title` | `TEXT` not null | Publication title. |
| `type` | `VARCHAR(50)` | Optional publication type. |
| `year` | `INTEGER` not null | Publication year. |
| `date` | `TIMESTAMP` | Optional publication date. |
| `activity_id` | `INTEGER` FK, not null | Academic activity associated with the publication. |
| `track_id` | `INTEGER` FK, nullable | Event track, when applicable. |
| `proceedings_id` | `INTEGER` FK, nullable | Proceedings collection, when applicable. |
| `for_id` | `INTEGER` FK, nullable | Research field of the publication. |

Important constraints:

- `doi` is unique, so a DOI is stored once.
- If `date` is present, `year` must equal the year extracted from `date`.
- `(activity_id, for_id)` references `activity_for(activity_id, for_id)`. Consequently, a non-null publication `for_id` must also be one of the associated activity's research fields.
- `activity_id` is required.
- `track_id` and `proceedings_id` use `ON DELETE SET NULL`.
- The schema comments describe journal publications as having no track or proceedings, and event publications as being associated with the relevant event series. The trigger enforces event-series consistency when track/proceedings references are supplied; it does not by itself prohibit those references on a journal publication.

#### `check_publication_activity()` trigger function

A `BEFORE INSERT OR UPDATE` trigger on `publication` validates event relationships:

1. If `track_id` is supplied, the track's edition is found and its event series must equal `publication.activity_id`.
2. If `proceedings_id` is supplied, the proceedings' edition is found and its event series must equal `publication.activity_id`.
3. If both are supplied, the track and proceedings must belong to the same edition.

The trigger raises an exception when one of these conditions fails.

#### `author_publication`

Join table for the many-to-many relationship between authors and publications.

- `author_id` references `author(person_id)`.
- `publication_id` references `publication(id)`.
- `author_order` optionally records the author's position in the author list.
- Primary key: `(author_id, publication_id)`.

### 6. Publication files

#### `publication_file`

Stores file metadata and storage references for a publication.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | File record identifier. |
| `publication_id` | `INTEGER` FK | Associated publication. |
| `version` | `VARCHAR(20)` | File version; defaults to `published`. |
| `origin` | `VARCHAR(20)` | File origin; defaults to `upload`. |
| `url` | `TEXT` | File URL. |
| `stored_path` | `TEXT` | Storage path. |
| `filename` | `TEXT` | Optional original/display filename. |
| `content_type` | `TEXT` | MIME type; defaults to `application/pdf`. |
| `size_bytes` | `BIGINT` | File size in bytes. |
| `license` | `TEXT` | Optional license information. |
| `oa_status` | `TEXT` | Optional open-access status. |
| `uploaded_by` | `VARCHAR(19)` | Optional ORCID of uploader. |
| `created_at` | `TIMESTAMP` | Creation time; defaults to `now()`. |

Checks:
- `version` must be `preprint`, `postprint`, or `published`.
- `origin` must be `open-access` or `upload`.
- `size_bytes` must be zero or greater.

Deleting a publication cascades to its file records.

### 7. Custom venue lists

#### `venue_list`

Stores user-defined lists of academic activities.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | List identifier. |
| `name` | `TEXT` | List name; required. |
| `name_key` | Generated `TEXT` | Lowercase version of `name`, stored and unique. |
| `created_at` | `TIMESTAMP` | Creation time; defaults to `now()`. |

Because `name_key` is generated as `lower(name)` and is unique, list names are unique without regard to case.

#### `venue_list_item`

Join table connecting venue lists to academic activities.

- `list_id` references `venue_list(id)`.
- `venue_id` references `academic_activity(id)`.
- `added_at` records when the item was added and defaults to `now()`.
- Primary key: `(list_id, venue_id)`.

Deleting a list or an activity cascades to the corresponding list items.

### 8. Venue following and attendance

These tables support user interactions with academic venues, including following venues and recording attendance intentions.

#### `venue_follow`

Stores followed academic venues.

| Column | Type | Description |
|---|---|---|
| `venue_id` | `INTEGER` PK/FK | References `academic_activity(id)`. |
| `followed_at` | `TIMESTAMP` | Time the venue was followed; defaults to `now()`. |

Important characteristics:

- Each academic activity can have at most one row in this table.
- `venue_id` is the primary key, meaning a venue is either followed or not followed.
- Deleting an academic activity automatically removes its corresponding follow record.
- This table does not store individual user identities; it represents a global follow relationship.

#### `venue_attendance`

Stores user attendance intentions for academic venues.

Users are identified by their OpenID Connect (OIDC) issuer and subject identifiers.

| Column | Type | Description |
|---|---|---|
| `venue_id` | `INTEGER` FK | Academic activity being followed for attendance purposes. |
| `issuer` | `TEXT` | OIDC issuer identifying the authentication provider. |
| `subject` | `TEXT` | OIDC subject identifying the user within that provider. |
| `display_name` | `TEXT` | User's display name; defaults to an empty string. |
| `status` | `TEXT` | Attendance status: `interested` or `attending`. |
| `is_private` | `BOOLEAN` | Whether the attendance information is private; defaults to `false`. |
| `updated_at` | `TIMESTAMP` | Last update time; defaults to `now()`. |

Constraints and behavior:

- Primary key: `(venue_id, issuer, subject)`.
- `venue_id` references `academic_activity(id)` with `ON DELETE CASCADE`.
- `status` must be either `interested` or `attending`.
- A user can have only one attendance record per venue.
- The `is_private` flag indicates whether the attendance information should be hidden from public views.
- The OIDC issuer and subject combination identifies the user without requiring a direct foreign key to an application user table.
- Deleting an academic activity automatically removes its attendance records.

### 9. Venue edition questions and replies

These tables provide a question-and-answer mechanism associated with individual event editions.

#### `venue_question`

Stores questions submitted by users about a particular event edition.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Question identifier. |
| `edition_id` | `INTEGER` FK | Event edition the question belongs to. |
| `author_name` | `TEXT` | Question author's display name; defaults to `User`. |
| `text` | `TEXT` | Question content; required. |
| `created_at` | `TIMESTAMPTZ` | Creation timestamp; defaults to `now()`. |

Constraints and behavior:

- `edition_id` references `edition(id)` with `ON DELETE CASCADE`.
- `text` must contain between 1 and 1000 characters after trimming leading and trailing whitespace.
- `author_name` defaults to `User` when not provided.
- Questions are associated with an edition rather than the event series as a whole.
- Deleting an edition automatically removes its questions and their associated replies.

#### `venue_question_reply`

Stores replies to questions submitted about event editions.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Reply identifier. |
| `question_id` | `INTEGER` FK | Question being answered. |
| `author_name` | `TEXT` | Reply author's display name; defaults to `User`. |
| `text` | `TEXT` | Reply content; required. |
| `created_at` | `TIMESTAMPTZ` | Creation timestamp; defaults to `now()`. |

Constraints and behavior:

- `question_id` references `venue_question(id)` with `ON DELETE CASCADE`.
- `text` must contain between 1 and 1000 characters after trimming leading and trailing whitespace.
- `author_name` defaults to `User` when not provided.
- A question can have multiple replies.
- Deleting a question automatically deletes all its replies.

**Note:** Neither `venue_question` nor `venue_question_reply` stores an authenticated user identifier. The author's identity is represented only by the `author_name` field.

### 10. Venue notifications

These objects announce new editions of followed venues, so that followers do not miss a call for papers. The venue lists service reads and marks them as read; it never creates them.

#### `venue_notification`

Stores one "new edition announced" notification per edition of a followed venue.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Notification identifier. |
| `venue_id` | `INTEGER` FK | Followed academic activity the new edition belongs to. |
| `edition_id` | `INTEGER` FK, unique | Edition that was added. |
| `created_at` | `TIMESTAMP` | Time the notification was created; defaults to `now()`. |
| `read_at` | `TIMESTAMP` | Time the notification was first marked as read; `NULL` while unread. |

Constraints and behavior:

- `venue_id` references `academic_activity(id)` and `edition_id` references `edition(id)`, both with `ON DELETE CASCADE`.
- `edition_id` is unique, so an edition is announced at most once.
- Rows are written only by the `trg_edition_notify` trigger below.

#### `notify_new_edition_of_followed_venue()` trigger function

An `AFTER INSERT` trigger on `edition` (`trg_edition_notify`) inserts a `venue_notification` row when both conditions hold:

- the edition's event series is in `venue_follow` at that moment, and
- the edition's `year` is the current year or later, so importing past editions does not announce them.

Because the logic lives in the database, editions added by the conference importer, the venues seed or plain SQL all notify the same way. Following a venue does not create notifications for editions it already had.

## Relationships at a glance

- `academic_activity` has one subtype row in either `journal` or `event_series`, identified by `kind`.
- `academic_activity` and `field_of_research` are many-to-many through `activity_for`.
- `event_series` has many `edition` rows.
- Each `edition` can have multiple `track` rows and proceedings rows (at most one per proceedings type).
- Each `track` can have multiple `submission_deadline` rows.
- `person` can have an `author` row, a `committee_member` row, or both.
- `author` and `publication` are many-to-many through `author_publication`.
- `committee_member` and `committee` are many-to-many through `committee_membership`, with a role on each membership.
- `track` and `committee` are many-to-many through `track_committee`.
- `publication` belongs to one `academic_activity` and can optionally reference a track, proceedings collection, and research field.
- `publication` has many `publication_file` rows.
- `venue_list` and `academic_activity` are many-to-many through `venue_list_item`.
- `venue_follow` stores followed academic activities, with at most one follow record per venue.
- `venue_attendance` stores user-specific attendance intentions for academic activities.
- `edition` has many `venue_question` rows.
- `venue_question` has many `venue_question_reply` rows.
- Deleting an edition cascades to its questions, and deleting a question cascades to its replies.
- `edition` has at most one `venue_notification` row, created when the edition is added to a followed venue.
- `academic_activity` has many `venue_notification` rows; deleting the venue or the edition removes them.

## Indexes

In addition to primary-key and unique-constraint indexes, the schema creates these indexes to support foreign-key lookups and common filtering:

| Index | Columns |
|---|---|
| `idx_venue_attendance_user` | `venue_attendance(issuer, subject)` |
| `idx_venue_question_edition_created` | `venue_question(edition_id, created_at DESC, id DESC)` |
| `idx_venue_question_reply_question` | `venue_question_reply(question_id, created_at, id)` |
| `idx_activity_for_for` | `activity_for(for_id)` |
| `idx_proceedings_edition_id` | `proceedings(edition_id)` |
| `idx_track_edition_id` | `track(edition_id)` |
| `idx_submission_deadline_track` | `submission_deadline(track_id, deadline)` |
| `idx_committee_membership_committee` | `committee_membership(committee_id)` |
| `idx_track_committee_committee` | `track_committee(committee_id)` |
| `idx_publication_activity_year` | `publication(activity_id, year)` |
| `idx_publication_year` | `publication(year)` |
| `idx_publication_track_id` | `publication(track_id)` |
| `idx_publication_proceedings_id` | `publication(proceedings_id)` |
| `idx_publication_for_id` | `publication(for_id)` |
| `idx_author_publication_publication` | `author_publication(publication_id)` |
| `idx_publication_file_publication` | `publication_file(publication_id)` |
| `idx_publication_file_origin` | `publication_file(publication_id, origin, version)` |
| `idx_venue_list_item_venue` | `venue_list_item(venue_id)` |
| `idx_venue_notification_venue` | `venue_notification(venue_id)` |

## Important implementation notes

1. **PostgreSQL required.** The schema uses PostgreSQL syntax and features such as `IDENTITY`, enums, generated stored columns, PL/pgSQL, and regular-expression matching.
2. **Subtype integrity.** The `(id, kind)` foreign keys and subtype `CHECK` constraints ensure that a journal row points to an activity marked `journal`, and an event-series row points to one marked `event`. They do not, on their own, guarantee that every `academic_activity` has exactly one subtype row.
3. **Publication classification.** A non-null publication `for_id` must be linked to the publication's activity in `activity_for`. Since `for_id` is nullable, publications may omit a research-field assignment.
4. **Publication event links.** The trigger checks the event series and edition consistency of supplied track/proceedings references. It does not require an event publication to have either reference, nor does it enforce that a journal publication has neither.
5. **Publication file uploader.** `uploaded_by` is a text field intended for an ORCID value; it is not declared as a foreign key and has no ORCID-format check in this schema.
6. **Committee roles.** `role` is part of the membership primary key, allowing multiple role records for the same member/committee pair.
7. **Delete behavior.** Several dependent records cascade on deletion, while publication track/proceedings links are set to `NULL`. Review these behaviors against the application's retention requirements before using the schema in production.
8. **Venue following.** `venue_follow` has no user identifier and stores only one follow record per academic activity. It therefore represents a global follow state rather than individual users' follow preferences.
9. **Attendance privacy.** `venue_attendance` stores a user-specific attendance status and a privacy flag. Application-level authorization and filtering must respect `is_private` when exposing attendance information.
10. **Question and reply authorship.** Questions and replies store display names but do not reference authenticated users. If user-level ownership, moderation, or editing permissions are required, additional identity fields or foreign keys may be necessary.
11. **Genre source.** The `genre_source` enum is defined but is not currently referenced by any table. It is intended to distinguish AI-generated and manually assigned research classifications, but that distinction is not persisted in the current schema.
12. **Attendance format.** `edition.attendance_format` is nullable, so an unknown attendance format is represented by `NULL`, rather than a separate enum value.
13. **Venue notifications.** Like `venue_follow`, `venue_notification` has no user identifier: notifications and their read state are shared by every user. On an existing database, create the table, trigger and index with `apps/va2/container/db/migrations/002-venue-notifications.sql` (safe to run more than once).

## Setup

Run the schema SQL against a PostgreSQL database using a migration tool or `psql`.

For example:

```bash
psql -d your_database -f schema.sql
```

The supplied script begins by dropping existing tables, functions, and enum types with `CASCADE`. This is destructive and removes dependent objects and data. Use it only when rebuilding a disposable/development database or after taking an appropriate backup.

> **SQL script formatting:** PostgreSQL uses `DROP ... IF EXISTS` (without asterisks), `--` for comments, `=` for equality, and `now()` for the current timestamp. Ensure these tokens have not been altered by rich-text or HTML formatting before executing the script.