# Academic Venues and Publications Database

## Overview

The [original database page](Original-Wiki-Technical-and-Design#publications-and-venues-database) preserves the earlier schema notes and setup steps.

This PostgreSQL schema models academic publishing venues and their associated research activity. It supports:

- Journals and recurring event series (conferences, symposia, and workshops), along with historical venue rankings.
- Event editions (including submission formatting guidelines and review policies), proceedings, tracks, keynote speakers, and submission deadlines.
- People who may act as authors, committee members, or both.
- Committees, committee memberships, and track-level committee assignments.
- Publications, their authors, research fields, associated files, and user-submitted publication reports.
- User-defined lists of academic venues.
- Per-user venue following with configurable notification channels and email delivery queueing.
- Tracking user attendance and interest in academic venues.
- Questions and replies associated with individual event editions.
- Automated notifications for new editions, colleague publications, deadline changes, and next-edition alerts.

The schema uses PostgreSQL-specific features, including identity columns, enumerated types, generated columns, partial indexes, PL/pgSQL triggers, and regular-expression checks. The [database repository](https://github.com/FEUP-MEIC-DS-2026-27/Publications-Venues-Database) maintains the standalone schema and seed scripts. The integrated stack uses the [copy in `h.i`](https://github.com/FEUP-MEIC-DS-2026-27/h.i/tree/main/federation-value-areas/apps/va2/container/db). The services also add [runtime schema changes](#runtime-schema-changes) on startup.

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
| `rank` | `VARCHAR(20)` | Optional ranking (matches the latest round in `venue_rank_round` when present). |
| `rank_source` | `TEXT` | Source for the ranking (for example, `CORE 2023`). |
| `homepage_url` | `TEXT` | Venue homepage. |
| `created_at` | `TIMESTAMP` | Creation time; defaults to `now()`. |
| `summary` | `TEXT` | Optional AI-generated one-sentence summary of the venue's scope. |
| `summary_checked_at` | `TIMESTAMP` | Timestamp of the last failed summary-generation attempt. |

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

The bootstrap SQL defines this enum. The Conference Importer adds the `academic_activity.genre_source` column that uses it when the service starts.

#### `venue_rank_round`

Stores historical rankings of a venue across ranking rounds (for example, `CORE 2018`, `CORE 2020`, `CORE 2023`).

| Column | Type | Description |
|---|---|---|
| `venue_id` | `INTEGER` FK | References `academic_activity(id)` with `ON DELETE CASCADE`. |
| `year` | `INTEGER` | Year of the ranking round. |
| `rank` | `VARCHAR(20)` | Venue rank in that round; required. |
| `rank_source` | `TEXT` | Ranking source label (for example, `CORE 2018`); required. |

- Primary key: `(venue_id, year)`.
- The most recent round corresponds to `academic_activity.rank` and `academic_activity.rank_source`.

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
| `page_limit` | `TEXT` | Optional page-limit specification (for example, `10 pages + 2 pages for references`). |
| `formatting_template_name` | `TEXT` | Optional name of the required formatting template. |
| `formatting_template_url` | `TEXT` | Optional URL for the formatting template. |
| `double_blind` | `BOOLEAN` | Optional flag indicating whether peer review is double-blind. |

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

#### `edition_keynote_speaker`

Stores keynote speakers assigned to individual event editions.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Keynote-speaker record identifier. |
| `edition_id` | `INTEGER` FK | Edition at which the speaker will appear. |
| `name` | `TEXT` | Speaker's name. |
| `orcid` | `VARCHAR(19)` | Speaker's ORCID identifier. |

An edition can have at most one row for a given ORCID. The ORCID value must match the schema's ORCID format and is not nullable.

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
| `submission_type` | `TEXT` | Submission category (for example, `abstract`, `submission`, `revision`). |
| `deadline` | `TIMESTAMP` | Deadline timestamp. |

Deleting a track cascades to its deadlines. Updating `deadline` fires `trg_deadline_notify` to alert venue followers when the calendar date changes to today or a future date.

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

- `doi` is unique, so a DOI is stored once. The Publications API stores a placeholder for a work without a DOI and returns `doi: null` for that work.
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
- Inserting rows fires `trg_publication_notify` to notify followers of the publication's venue (for current or future publication years).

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

Custom venue lists are shared and use a globally unique case-insensitive name. Account-specific follows and attendance are stored separately.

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

These tables support per-user interactions with academic venues. Users are identified by their OpenID Connect (OIDC) `issuer` and `subject` identifiers.

#### `venue_follow`

Stores per-user followed academic venues and notification delivery preferences.

| Column | Type | Description |
|---|---|---|
| `venue_id` | `INTEGER` FK | References `academic_activity(id)` with `ON DELETE CASCADE`. |
| `issuer` | `TEXT` | OIDC issuer identifying the authentication provider. |
| `subject` | `TEXT` | OIDC subject identifying the user within that provider. |
| `followed_at` | `TIMESTAMP` | Time the venue was followed; defaults to `now()`. |
| `notification_channel` | `TEXT` | Alert delivery channel: `email`, `popup`, `both`, or `muted`; defaults to `popup`. |
| `email` | `TEXT` | Optional email address used when `notification_channel` is `email` or `both`; `NULL` otherwise. |

Constraints and behavior:

- Primary key: `(venue_id, issuer, subject)`.
- Each user can follow a given venue at most once.
- Deleting an academic activity automatically removes its corresponding follow records.

#### `venue_attendance`

Stores user attendance intentions for academic venues.

| Column | Type | Description |
|---|---|---|
| `venue_id` | `INTEGER` FK | Academic activity being tracked for attendance purposes. |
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
- Deleting a question automatically deletes all its replies.

**Note:** Neither `venue_question` nor `venue_question_reply` stores an authenticated user identifier. The author's identity is represented only by the `author_name` field.

### 10. Notifications, next-edition alerts, and email delivery

#### `venue_notification`

Stores per-user notifications for followed venues and next-edition subscriptions.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Notification identifier. |
| `venue_id` | `INTEGER` FK | Venue associated with the notification (`ON DELETE CASCADE`). |
| `edition_id` | `INTEGER` FK, nullable | Edition that triggered an `edition` notification (`ON DELETE CASCADE`). |
| `issuer` | `TEXT` | OIDC issuer of the recipient. |
| `subject` | `TEXT` | OIDC subject of the recipient. |
| `created_at` | `TIMESTAMP` | Notification creation time; defaults to `now()`. |
| `read_at` | `TIMESTAMP` | Read timestamp; `NULL` while unread. |
| `kind` | `TEXT` | Notification type: `edition`, `publication`, or `deadline`; defaults to `edition`. |
| `publication_id` | `INTEGER` FK, nullable | Publication that triggered a `publication` notification (`ON DELETE CASCADE`). |
| `submission_deadline_id` | `INTEGER` FK, nullable | Deadline that triggered a `deadline` notification (`ON DELETE CASCADE`). |
| `old_deadline` | `TIMESTAMP` | Previous deadline timestamp (for `deadline` notifications). |
| `new_deadline` | `TIMESTAMP` | Updated deadline timestamp (for `deadline` notifications). |

Constraints:
- `venue_notification_kind_check` enforces that:
  - `kind = 'edition'` has a non-null `edition_id` and null `publication_id` and `submission_deadline_id`.
  - `kind = 'publication'` has a non-null `publication_id` and null `edition_id` and `submission_deadline_id`.
  - `kind = 'deadline'` has non-null `submission_deadline_id`, `old_deadline`, and `new_deadline`, and null `edition_id` and `publication_id`.
- `UNIQUE (edition_id, issuer, subject)` ensures at most one notification per edition and user.
- `UNIQUE (publication_id, issuer, subject)` ensures at most one notification per publication and user.

Triggers populating `venue_notification`:
- **`trg_edition_notify` (`notify_new_edition_of_followed_venue()`):** Fires `AFTER INSERT ON edition`. If `NEW.year` is the current year or later, inserts an `edition` notification for every user following the venue in `venue_follow`.
- **`trg_publication_notify` (`notify_colleague_publication_in_followed_venue()`):** Fires `AFTER INSERT ON author_publication`. If the publication's `year` is the current year or later, inserts a `publication` notification for every follower of `publication.activity_id`. Subsequent authors linked to the same publication are ignored via `ON CONFLICT DO NOTHING`.
- **`trg_deadline_notify` (`notify_deadline_change_of_followed_venue()`):** Fires `AFTER UPDATE OF deadline ON submission_deadline`. If the calendar date (`deadline::date`) changed and the new date is today or later (`>= CURRENT_DATE`), inserts a `deadline` notification with `old_deadline` and `new_deadline` for every follower of the track's event series.
- **`trg_edition_notify_next_edition_alert` (`notify_next_edition_subscribers()`):** Fires `AFTER INSERT ON edition` for next-edition alert subscribers (described below).

#### `venue_next_edition_alert`

Stores "notify me for next year's edition" subscriptions per user and venue.

| Column | Type | Description |
|---|---|---|
| `venue_id` | `INTEGER` FK | References `academic_activity(id)` with `ON DELETE CASCADE`. |
| `issuer` | `TEXT` | OIDC issuer of the subscriber. |
| `subject` | `TEXT` | OIDC subject of the subscriber. |
| `after_year` | `INTEGER` | The edition year the user was viewing when subscribing. |
| `subscribed_at` | `TIMESTAMP` | Subscription timestamp; defaults to `now()`. |
| `notified_edition_id` | `INTEGER` FK, nullable | Edition that fulfilled the alert (`ON DELETE SET NULL`); `NULL` while waiting. |

- Primary key: `(venue_id, issuer, subject)`.
- Deleting the fulfilled edition resets `notified_edition_id` to `NULL`, returning the subscription to a waiting state.

#### `venue_next_edition_notice`

Records which `venue_next_edition_alert` subscriptions were fulfilled by a given edition.

| Column | Type | Description |
|---|---|---|
| `edition_id` | `INTEGER` FK | References `edition(id)` with `ON DELETE CASCADE`. |
| `issuer` | `TEXT` | OIDC issuer of the subscriber. |
| `subject` | `TEXT` | OIDC subject of the subscriber. |

- Primary key: `(edition_id, issuer, subject)`.
- Populated alongside `venue_notification` by `trg_edition_notify_next_edition_alert` (`notify_next_edition_subscribers()`): when a new edition is inserted that is strictly newer than all existing editions of the same series, every waiting subscription (`notified_edition_id IS NULL`) with `NEW.year > after_year` receives a `venue_notification`, a `venue_next_edition_notice` row, and has `notified_edition_id` set to the new edition.

#### `venue_notification_email`

Email delivery queue for venue notifications.

| Column | Type | Description |
|---|---|---|
| `notification_id` | `INTEGER` PK/FK | References `venue_notification(id)` with `ON DELETE CASCADE`. |
| `email` | `TEXT` | Recipient email address; required. |
| `queued_at` | `TIMESTAMP` | Time the email was queued; defaults to `now()`. |
| `attempts` | `INTEGER` | Number of delivery attempts; defaults to `0`. |
| `next_attempt_at` | `TIMESTAMP` | Earliest time for the next delivery attempt; defaults to `now()`. |
| `last_error` | `TEXT` | Optional error message from the last failed attempt. |
| `sent_at` | `TIMESTAMP` | Delivery timestamp; `NULL` until sent. |
| `gave_up_at` | `TIMESTAMP` | Timestamp set if delivery is permanently rejected or fails 24 times. |

- **`trg_venue_notification_email` (`queue_venue_notification_email()`):** Fires `AFTER INSERT ON venue_notification` and queues an email row whenever the recipient follows the venue with `notification_channel` set to `email` or `both` and a non-null `email`. Because `notification_id` is the primary key, each notification is queued at most once.

### 11. Publication reports

#### `publication_report`

Stores researcher-submitted reports of incorrect or missing publications for administrator review.

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` identity, PK | Report identifier. |
| `orcid` | `VARCHAR(19)` | ORCID of the researcher who submitted the report; required. |
| `kind` | `TEXT` | Report category: `incorrect` or `missing`; required. |
| `publication_id` | `TEXT` | Publications API identifier (for `incorrect` reports). |
| `title` | `TEXT` | Reported publication title. |
| `doi` | `VARCHAR(255)` | Reported DOI (used for `missing` reports). |
| `description` | `TEXT` | Additional details; defaults to an empty string. |
| `status` | `TEXT` | Review status: `pending` or `reviewed`; defaults to `pending`. |
| `created_at` | `TIMESTAMP` | Submission timestamp; defaults to `now()`. |

## Relationships at a glance

- `academic_activity` has one subtype row in either `journal` or `event_series`, identified by `kind`.
- `academic_activity` and `field_of_research` are many-to-many through `activity_for`.
- `academic_activity` has many historical `venue_rank_round` rows (at most one per year).
- `event_series` has many `edition` rows.
- Each `edition` can have multiple `track` rows, `edition_keynote_speaker` rows, and `proceedings` rows (at most one per proceedings type).
- Each `track` can have multiple `submission_deadline` rows.
- `person` can have an `author` row, a `committee_member` row, or both.
- `author` and `publication` are many-to-many through `author_publication`.
- `committee_member` and `committee` are many-to-many through `committee_membership`, with a role on each membership.
- `track` and `committee` are many-to-many through `track_committee`.
- `publication` belongs to one `academic_activity` and can optionally reference a track, proceedings collection, and research field.
- `publication` has many `publication_file` rows.
- `venue_list` and `academic_activity` are many-to-many through `venue_list_item`.
- `venue_follow` stores per-user followed venues (`venue_id`, `issuer`, `subject`) along with notification channel preferences.
- `venue_attendance` stores per-user attendance intentions for academic activities.
- `edition` has many `venue_question` rows, and each `venue_question` has many `venue_question_reply` rows.
- `venue_notification` stores per-user notifications triggered by new editions, colleague publications, deadline updates, or next-edition alerts.
- `venue_next_edition_alert` and `venue_next_edition_notice` track per-user subscriptions for upcoming editions of a venue.
- `venue_notification` has at most one `venue_notification_email` queue row when the follower has email notifications enabled.
- `publication_report` stores standalone researcher reports referencing publications by external API identifier or DOI.

## Indexes

In addition to primary-key and unique-constraint indexes, the schema creates these indexes to support foreign-key lookups and common filtering:

| Index | Columns / Definition |
|---|---|
| `idx_venue_next_edition_alert_user` | `venue_next_edition_alert(issuer, subject)` |
| `idx_venue_next_edition_alert_edition` | `venue_next_edition_alert(notified_edition_id)` |
| `idx_venue_notification_email_due` | `venue_notification_email(next_attempt_at) WHERE sent_at IS NULL` |
| `idx_venue_attendance_user` | `venue_attendance(issuer, subject)` |
| `idx_venue_question_edition_created` | `venue_question(edition_id, created_at DESC, id DESC)` |
| `idx_venue_question_reply_question` | `venue_question_reply(question_id, created_at, id)` |
| `idx_venue_notification_venue` | `venue_notification(venue_id)` |
| `idx_venue_notification_user` | `venue_notification(issuer, subject)` |
| `idx_venue_notification_deadline` | `venue_notification(submission_deadline_id)` |
| `idx_venue_follow_user` | `venue_follow(issuer, subject)` |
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

## Important implementation notes

1. **PostgreSQL required.** The schema uses PostgreSQL syntax and features such as `IDENTITY`, enums, generated stored columns, partial indexes, PL/pgSQL, and regular-expression matching.
2. **Subtype integrity.** The `(id, kind)` foreign keys and subtype `CHECK` constraints ensure that a journal row points to an activity marked `journal`, and an event-series row points to one marked `event`. They do not, on their own, guarantee that every `academic_activity` has exactly one subtype row.
3. **Publication classification.** A non-null publication `for_id` must be linked to the publication's activity in `activity_for`. Since `for_id` is nullable, publications may omit a research-field assignment.
4. **Publication event links.** The trigger checks the event series and edition consistency of supplied track/proceedings references. It does not require an event publication to have either reference, nor does it enforce that a journal publication has neither.
5. **Publication file uploader.** `uploaded_by` is a `VARCHAR(19)` intended for an ORCID value, without a foreign key or ORCID-format check in this schema.
6. **Committee roles.** `role` is part of the membership primary key, allowing multiple role records for the same member/committee pair.
7. **Delete behavior.** Several dependent records cascade on deletion, publication track/proceedings links are set to `NULL`, and deleting an edition resets `venue_next_edition_alert.notified_edition_id` to `NULL`. Review these behaviors against the application's retention requirements before using the schema in production.
8. **Venue following and OIDC identity.** `venue_follow`, `venue_attendance`, `venue_notification`, `venue_next_edition_alert`, and `venue_next_edition_notice` identify users via OIDC `(issuer, subject)` pairs rather than a local users table. `venue_follow` stores each user's `notification_channel` (`email`, `popup`, `both`, or `muted`) and optional `email` address.
9. **Attendance privacy.** `venue_attendance` stores a user-specific attendance status and a privacy flag. Application-level authorization and filtering must respect `is_private` when exposing attendance information.
10. **Question and reply authorship.** Questions and replies store display names but do not reference authenticated users. If user-level ownership, moderation, or editing permissions are required, additional identity fields or foreign keys may be necessary.
11. **Genre source.** The bootstrap schema defines the `genre_source` enum. The Conference Importer uses it to persist the distinction between AI-generated and manually assigned research classifications.
12. **Attendance format.** `edition.attendance_format` is nullable, so an unknown attendance format is represented by `NULL`, rather than a separate enum value.
13. **Venue summaries.** `academic_activity.summary` is optional. `summary_checked_at` records the last failed summary attempt so failing venues can be retried last, and does not itself determine whether a summary is valid.
14. **Notification triggers and email queueing.** Notifications are created automatically by triggers for current-or-future editions (`trg_edition_notify`), current-or-future publications (`trg_publication_notify`), deadline date changes moved to today or later (`trg_deadline_notify`), and newest-edition alerts (`trg_edition_notify_next_edition_alert`). Every inserted `venue_notification` is automatically queued in `venue_notification_email` if the user follows the venue with `notification_channel` in `('email', 'both')` and a non-null `email`. The in-app notification query filters out own publications when supplied with the researcher's ORCID.
15. **Publication reports.** `publication_report` does not enforce a foreign key to `publication` (it stores the external Publications API identifier as `TEXT`) and does not apply an ORCID format `CHECK` constraint.
16. **Re-running the schema script.** `pubs-venues-db.sql` starts with destructive `DROP ... IF EXISTS ... CASCADE` statements and assumes a fresh database. The drop block omits `venue_notification_email` and some trigger functions, so applying it to an initialized database can fail after deleting objects. Use the service startup migrations or the documented incremental SQL for existing volumes.

## Runtime schema changes

The live schema can include objects and columns created by the services after the bootstrap SQL runs.

| Service | Startup schema changes |
| --- | --- |
| [Publications API](https://github.com/FEUP-MEIC-DS-2026-27/Publications-API-Repo/blob/main/internal/store/store.go#L72-L88) | Creates `journal_favorite`, keyed by `orcid` and venue name, and adds `publication.keywords`, `publication.topics` and `publication.domains` as non-null `TEXT[]` with empty-array defaults. |
| [Conference Importer](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/services/conference-importer/internal/store/genre.go) | Adds the `academic_activity` fields `genre_source`, `genre_confidence`, `genre_needs_review` and `genre_checked_at`; it also ensures the summary fields exist. |
| [Venues API](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/services/venues/README.md) | On older databases, ensures the summary column and the venue discussion, keynote speaker and rank history tables exist. |
| [Venue Lists](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/services/venue-lists/README.md) | Applies startup upgrades for follows, reports, next-edition alerts, publication and deadline change notifications, and the email queue. Its README documents incremental SQL for older volumes. |

## Setup

The standalone database repository includes two SQL files under `container/db/`. From the root of `h.i/federation-value-areas`, the integrated copies are under `apps/va2/container/db/`.

- `container/db/pubs-venues-db.sql` creates the schema, constraints, indexes, triggers, and enum types.
- `container/db/seed-pubs-venues.sql` inserts local demo and VA2 data, including fields of research, venues (event series and journals), rank history (`venue_rank_round`), editions (with formatting guidelines and review policies), tracks, submission deadlines, a keynote speaker, and sample publications.

### Integrated stack

From `h.i/federation-value-areas`, configure the [Compose environment](https://github.com/FEUP-MEIC-DS-2026-27/h.i#readme)
and start the PostgreSQL 17 service:

```bash
docker compose up -d publications-db
docker compose exec publications-db pg_isready -U app -d publications
docker compose exec publications-db psql -U app -d publications -c "SELECT count(*) FROM academic_activity;"
```

The [base Compose file](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/compose.yaml)
mounts `01-schema.sql` and `02-seed-pubs-venues.sql` into the initialisation directory. The
[production authentication overlay](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/compose.auth.prod.yaml)
removes the demo seed mount. PostgreSQL runs these initialisation scripts only when the `publications_data`
volume is empty. An existing volume retains its data when the stack restarts or the mount is removed.

### Standalone database

From the [Publications-Venues-Database](https://github.com/FEUP-MEIC-DS-2026-27/Publications-Venues-Database)
checkout, create `container/.env` from the example and configure the PostgreSQL and pgAdmin credentials:

```bash
cd container
cp .env.example .env
```

Start the environment:

```bash
docker compose up -d
docker compose ps
docker compose logs -f postgres
```

This stack uses PostgreSQL 18. The database is available on host port `5432` and pgAdmin is on `http://localhost:8001`.
In pgAdmin, add the server using `postgres_db` as the hostname and the PostgreSQL credentials from `.env`.
The standalone Compose file in `h.i/federation-value-areas/apps/va2/container/` uses pgAdmin port `8290`;
provide the same environment variables yourself or copy the template from the database repository.

Both standalone configurations mount these files into `/docker-entrypoint-initdb.d/` in numeric order:

1. `pubs-venues-db.sql`
2. `seed-pubs-venues.sql`

PostgreSQL runs these scripts only when it initializes an empty data directory. For a disposable standalone stack, these commands delete the database and pgAdmin volumes and initialise them again:

```bash
docker compose down -v
docker compose up -d
```

Verify the schema and seed data:

```bash
docker compose exec postgres sh -lc 'pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
docker compose exec postgres sh -lc 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT count(*) FROM academic_activity;"'
docker compose exec postgres sh -lc 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT count(*) FROM edition;"'
docker compose exec postgres sh -lc 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT count(*) FROM venue_rank_round;"'
docker compose exec postgres sh -lc 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT count(*) FROM publication;"'
```

The counts should be greater than zero in a newly seeded database.

### Manual setup

To apply the scripts directly with `psql`, create an empty database and run them in order from the
root of the Publications-Venues-Database checkout:

```bash
psql -d your_database -v ON_ERROR_STOP=1 -f container/db/pubs-venues-db.sql
psql -d your_database -v ON_ERROR_STOP=1 -f container/db/seed-pubs-venues.sql
```

The seed script is safe to rerun. It uses natural-key and conflict checks so existing rows are skipped.
Edition dates, submission deadlines and publication years are calculated when demo rows are first inserted.
Re-running the script leaves the dates of existing demo records unchanged.

The supplied schema script begins by dropping existing tables, functions, and enum types with `CASCADE`. This is destructive and removes dependent objects and data. Use it only when rebuilding a disposable/development database or after taking an appropriate backup.

> **SQL script formatting:** PostgreSQL uses `DROP ... IF EXISTS` (without asterisks), `--` for comments, `=` for equality, and `now()` for the current timestamp. Ensure these tokens have not been altered by rich-text or HTML formatting before executing the script.
