# Sprint 1

## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member | Happiness |
| --- | --- |
| Heitor Brandão | 2 |
| Amir Masnavi | 3 |
| Wang Zihan | 3 |
| Ricardo Cardoso | |

## Sprint Review

### Sprint Goal

The main goal of Sprint 1 was to deliver the first part of the **Collaboration Availability** feature in the **People & Teams** Value Area (VA1, Researchers and Teams): a researcher can declare whether they are open to new collaborations, optionally for a period, and other users can see that status when they open the researcher's profile.

The work started from a small standalone version of the feature in our prototype repository, [Prototype_1MEIC07T02](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_1MEIC07T02), which was used to agree on the interface. The feature was then built on top of the shared HumanISE architecture: the backend in the common [People_Teams_Service](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service) and the frontend in the VA1 application of the `h.i` repository.

### Product Increment

During Sprint 1, the main work focused on building the feature end to end on the shared People & Teams architecture, instead of creating a separate service.

The main work completed during the sprint included:

- Defining and documenting the API contract and the database schema for collaboration availability before implementation.
- Adding a new `collaboration_availability` table to the shared People & Teams database, with sample data.
- Implementing the `GET` and `PUT /api/researchers/{id}/collaboration-availability` endpoints in the shared People & Teams Service ([People_Teams_Service #6](https://github.com/FEUP-MEIC-DS-2026-27/People_Teams_Service/pull/6)).
- Supporting three states: Available, Unavailable and Not declared (the default for researchers who never declared their availability).
- Supporting an optional period with a start and an end date, with validation of date ranges.
- Adding a **Collaboration Availability** section to **My Profile**, where the researcher can see their current status and change it ([h.i #883](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/883)).
- Showing the availability status as a coloured badge, together with the period, on other researchers' profiles.
- Connecting the frontend to the new backend endpoints instead of using mock data.

### Completed PBIs

The following PBIs were developed during Sprint 1:

- **[#184](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/184) - Declare Collaboration Availability**
- **[#185](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/185) - Specify Collaboration Availability Period**

The backend for both PBIs was merged into People_Teams_Service. The frontend is in review in `h.i` and will be merged at the start of Sprint 2.

### Validation

The functionality was validated through:

- Unit tests for the availability rules (statuses and date validation).
- Integration tests against PostgreSQL for reading and saving availability.
- HTTP tests for the new endpoints, including error cases (invalid status, invalid period, unknown researcher).
- Automated execution of the backend tests in the People_Teams_Service CI pipeline.
- An end-to-end check of the endpoints against the Docker image of the service.
- Manual testing of the My Profile and researcher profile pages against the backend running locally.

### Feedback and Identified Issues

During the Sprint Review and the validation of the feature, some limitations and improvement opportunities were identified:

- The acceptance criteria of #184 and #185 were completed after the backend had been implemented. They now describe the period as applying to the **Available** status and ask for the status to return to *Not declared* when the period ends, while Sprint 1 implemented the period for the **Unavailable** status. The implementation must be aligned with the final criteria.
- VA1 still has no real signed-in user: My Profile uses a hard-coded current researcher, so the feature cannot yet be tested as different real users, and saving is not yet protected by authorisation.
- The frontend should call the backend only through the HumanISE gateway, as agreed for all Value Areas.
- Frontend tests are still missing.

### Sprint Outcome

The Sprint Goal was partially achieved.
The backend of the feature was completed, tested and merged into the shared People & Teams Service, and the frontend was implemented and opened for review. The frontend merge and the alignment with the final acceptance criteria were moved to Sprint 2. The resulting functionality provides the base for the other Collaboration Availability stories planned for Sprint 2: saving potential collaborators and the availability distribution for team leaders.

## Sprint Retrospective

Sprint 1 was the first sprint in which the team integrated its work into the shared HumanISE platform. It required adapting to the architecture and service boundaries being defined across VA1, including the move of the People & Teams backend from `h.i` to its own repository during the sprint.

### To Maintain

- Clear split of work between backend and frontend, which allowed both parts to progress in parallel.
- Defining and documenting the API contract before implementation.
- Extending the shared People & Teams Service instead of creating new services, following the VA1 agreement.
- Using small prototypes to agree on the interface before integrating.
- Writing backend tests together with the feature.

### To Improve

- The PBIs entered the Sprint Backlog without acceptance criteria, so the implementation did not fully match the criteria written later.
- The frontend pull request was opened late in the sprint, leaving little time for review and integration.
- Active branches were not kept synchronised with `main`.
- Frontend tests were not written together with the feature.

### Actionable Steps

- Agree the acceptance criteria with the Product Owner before a PBI enters the Sprint Backlog.
- Open smaller pull requests earlier in the sprint and request reviews as soon as each part is ready.
- Merge `main` into feature branches regularly.
- Write frontend tests together with each new feature.
- Follow the shared authentication work so the feature can use the real signed-in user.

# Sprint 2

## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member | Happiness |
| --- | --- |
| Heitor Brandão | - |
| Ricardo Cardoso | - |
| Amir Ashkan Masnavi | - |
| Wang Max | - |

## Sprint Review

### Sprint Goal

The main goal of Sprint 2 is to complete and extend the Collaboration Availability feature delivered in Sprint 1.
The planned work includes finishing #184 and #185 (merging the frontend and aligning the availability period with the final acceptance criteria), letting researchers save potential collaborators to a private shortlist ([#186](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/186)), and giving team leaders a view of how declared availability is distributed across researchers ([#187](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/187)).

### Product Increment

_To be completed at the end of Sprint 2._

### Completed PBIs

_To be completed at the end of Sprint 2._

### Validation

_To be completed at the end of Sprint 2._

### Feedback and Identified Issues

_To be completed at the end of Sprint 2._

### Sprint Outcome

_To be completed at the end of Sprint 2._

## Sprint Retrospective

### To Maintain

_To be completed at the end of Sprint 2._

### To Improve

_To be completed at the end of Sprint 2._

### Actionable Steps

_To be completed at the end of Sprint 2._

# Sprint 3

## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member | Happiness |
| --- | --- |
| Heitor Brandão | - |
| Ricardo Cardoso | - |
| Amir Ashkan Masnavi | - |
| Wang Max | - |

## Sprint Review

### Sprint Goal

_To be completed at the beginning of Sprint 3._

### Product Increment

_To be completed at the end of Sprint 3._

### Completed PBIs

_To be completed at the end of Sprint 3._

### Validation

_To be completed at the end of Sprint 3._

### Feedback and Identified Issues

_To be completed at the end of Sprint 3._

### Sprint Outcome

_To be completed at the end of Sprint 3._

## Sprint Retrospective

### To Maintain

_To be completed at the end of Sprint 3._

### To Improve

_To be completed at the end of Sprint 3._

### Actionable Steps

_To be completed at the end of Sprint 3._
