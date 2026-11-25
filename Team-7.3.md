# Sprint 1
## Happiness Meter

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad), 0 (very bad)

| Member                       | Happiness |
| ---------------------------- | --------- |
| Gustavo Silva up202602790    | 3         |
| Rafael Rodrigues up202303855 | 3         |
| Gonçalo Martins up202306967  | 3         |
| Pedro Marques up202306326    | 3         |

## Sprint Review

### Sprint Goal

The main goal of Sprint 1 was to integrate the collaboration-network functionality into the shared HumanISE platform.
The work started from the standalone prototype developed previously, [Prototype_1MEIC07T03](https://github.com/FEUP-MEIC-DS-2026-27/Prototype_1MEIC07T03.git), which served as the initial development base. As the shared `h.i` platform evolved, changes from the common repository were progressively incorporated, and the collaboration functionality was adapted to align with the architecture, services and integration mechanisms being defined across the project.
This allowed the team to transition from an isolated prototype towards the shared HumanISE environment, while also highlighting the importance of keeping development branches closely aligned with the latest `main`.

### Product Increment

During Sprint 1, the main work focused on adapting the collaboration-network prototype to the shared HumanISE architecture.
The initial prototype relied mainly on mock data and frontend-side logic. As the architecture of the platform became clearer, the team replaced this approach with an integration based on the services defined across HumanISE, including the creation of a dedicated [Collaboration Network Service](https://github.com/FEUP-MEIC-DS-2026-27/Collaboration_Network_Service.git).

The main work completed during the sprint included:

- Creating a dedicated Collaboration Network Service for collaboration specific logic.
- Replacing mock-based collaboration data with information retrieved from the shared People & Teams Service.
- Adapting the collaboration backend to the service boundaries defined by the other teams.
- Integrating the Collaboration Network Service through the HumanISE gateway.
- Updating the frontend to consume the new collaboration endpoint instead of relying on prototype data.
- Preserving and adapting the existing collaboration-network interface to work with the integrated backend.
- Adapting authentication and authorization so that protected People & Teams endpoints could be accessed correctly through the collaboration flow.
- Supporting the retrieval of researcher information, direct and indirect connections, shared projects, shared collaborators and research topics through the integrated architecture.
- Validating the complete flow locally using the shared HumanISE environment.

### Completed PBIs

The following collaboration-network PBIs were completed and integrated during Sprint 1:

- **[#84](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/84) - Interactive Collaboration Network and Bridge Visualization**
- **[#85](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/85) - Explore Personal Collaboration Network and Connections**
- **[#86](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/86) - View Supporting Evidence for Researcher Connections**

### Validation

The collaboration functionality was validated through:

- Automated service-level tests for the Collaboration Network Service.
- Integration testing with the shared People & Teams Service.
- Gateway endpoint testing.
- Local integration testing using the Docker-based HumanISE environment.
- End-to-end validation of the collaboration flow, including authentication and role-based access.

The personal collaboration-network functionality and its integration with the shared HumanISE architecture were successfully validated and merged.

### Feedback and Identified Issues

During the Sprint Review and validation of the integrated platform, some limitations and improvement opportunities were identified:

- Some actions or navigation options were still visible to users without the required permissions. Instead of only displaying an authorization error after the user attempts to access the functionality, access restrictions should also be reflected directly in the interface by hiding or disabling unavailable actions when appropriate.
- Some fields available in the shared database did not contain data for all researchers, which limited the information that could be displayed in certain parts of the interface.
- Because several features depend on shared services and data maintained by other teams, the availability and completeness of that data directly affects the collaboration functionality.
- Further validation with different user roles and different researcher records is necessary to ensure consistent behaviour across the application.
  
### Sprint Outcome

The Sprint Goal was achieved.
The sprint represented the transition from a mock-based prototype to an implementation integrated with the shared HumanISE architecture and services.
The resulting collaboration functionality now provides a stable base for the additional filtering, global-network and organisational-unit features planned for Sprint 2.

## Sprint Retrospective

Sprint 1 required the team to adapt the work developed during the prototype phase to the architecture, service boundaries and integration mechanisms being defined across HumanISE.
This process highlighted the importance of coordinating dependencies with other teams, keeping development branches aligned with the shared platform and validating integration decisions early.

### To Maintain

- Effective communication with teams responsible for shared services.
- Reuse of useful frontend concepts from the prototype.
- Separation of collaboration-specific business logic from researcher data ownership.
- Service level and end-to-end testing.
- Use of focused pull requests and code reviews.
- Documentation of important integration decisions.

### To Improve

- Improve early alignment on shared services and integration details.
- Keep active branches more closely synchronized with `main`.
- Consider access control behaviour and shared-data availability earlier during implementation.

### Actionable Steps

- Confirm relevant service contracts and permissions before integrating new functionality.
- Update active branches regularly with the latest `main`.
- Continue validating the feature with different user roles and data scenarios.


# Sprint 2

## Happiness Meter

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad), 0 (very bad)

| Member                       | Happiness |
| ---------------------------- | --------- |
| Gustavo Silva up202602790    | -         |
| Rafael Rodrigues up202303855 | -         |
| Gonçalo Martins up202306967  | -         |
| Pedro Marques up202306326    | -         |

## Sprint Review

### Sprint Goal

The main goal of Sprint 2 is to extend the collaboration-network functionality delivered in Sprint 1, improving how collaboration relationships are explored, filtered and understood by different user roles.
The planned work includes improvements to the individual researcher network, a global collaboration-network view for managers, and organisational-unit filtering for administrators.
The existing individual researcher network should remain available and provide the foundation for these new capabilities.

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

## Happiness Meter

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad), 0 (very bad)

| Member                       | Happiness |
| ---------------------------- | --------- |
| Gustavo Silva up202602790    | -         |
| Rafael Rodrigues up202303855 | -         |
| Gonçalo Martins up202306967  | -         |
| Pedro Marques up202306326    | -         |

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