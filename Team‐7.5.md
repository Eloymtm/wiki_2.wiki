# Sprint 1
## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member |  Happiness |
| ------ | ---------- |
| Luís Bento | 3 |
| Gonçalo Santos | 3 |
| Sara Ribeiro | 3 |
| Lucas Alfonsi | 3 |

## Sprint Retrospective

Sprint 1 focused on delivering the Management Indicators feature in the People & Teams area: View distribution of researchers and teams across locations (#235), the workforce indicators summary (#240), colour-coded indicator statuses (#241), the prioritised list of items needing attention (#242) and the configuration of indicator thresholds and status rules (#243). By the end of the sprint the team had also moved the People & Teams backend from h.i to the People_Teams_Service repository. Below we reflect on what worked well, what slowed us down and what we will change in the next sprint.

### To Maintain

- **Clear split of work by User Story:** each member owned one part of the Management Indicators feature (#240 workforce indicators, #241/#243 indicator status and thresholds, #242 prioritised attention list). This let us work in parallel with few dependencies between us.
- **Delivering the full Sprint Goal:** all planned stories reached a working state and were integrated into the Management Indicators tab by the end of the sprint.
- **Defined API contracts before integrating:** the indicators and indicator-status clients validate the responses against an agreed shape, which made frontend–backend integration predictable and gave the page proper error states.
- **Testing alongside features:** unit and component tests were written for the indicator status, the thresholds dialog and the attention list.
- **Code review before merging:** review comments (focus handling, threshold precision, heading levels) were addressed before merge, which improved quality and accessibility.
- **Good team communication:** problems were raised early and solved together, which is reflected in everyone's happiness level.

### To Improve

- **Frequent merge conflicts:** long-lived branches and late merges with `main` caused several conflict-resolution commits, especially near the end of the sprint.
- **Integration left for the end of the sprint:** the stories were developed separately and only combined in the last days, which put pressure on the final integration (#716).
- **Hardcoded data in the frontend:** the attention list (#242) still generates its alerts, urgency rules and prioritisation in the browser from static data, instead of getting them from the People & Teams service. The same happens with the current user's roles.
- **Late repository migration:** moving the People & Teams backend from h.i to the People_Teams_Service repository happened at the very end of the sprint, adding risk close to the deadline.
- **Commit messages and branch naming:** some commits ("fix", "Merge", "Conflicts") don't describe the change and don't reference the User Story.

### Actionable Steps

- **Merge `main` into feature branches at least every two days** and open smaller Pull Requests to reduce conflicts.
- **Integrate continuously:** merge each User Story into `main` as soon as it is reviewed, instead of waiting for the end of the sprint, and keep a short integration check in the mid-sprint meeting.
- **Create and prioritise a technical debt item** to move the attention list generation and prioritisation to the People & Teams service, and to stop using the hardcoded current user and roles.
- **Plan infrastructure changes (e.g. repository migrations) at the start of the sprint** and include them explicitly in the Sprint Backlog.
- **Follow Conventional Commits and reference the User Story number** in every commit and PR (e.g. `feat(va1): ... (#242)`).
- **Agree on the API contract for each new story during Sprint Planning,** before development starts.

## Final Remarks
Overall, the sprint demonstrated significant progress in feature development, architectural consistency, and system integration. Proactive communication, knowledge sharing, and collaboration across teams were essential to achieving these results.

However, the sprint also highlighted challenges regarding workload distribution, ownership of shared technical responsibilities, insufficient documentation, and the complexity of cross-team code reviews.

Moving forward, the focus should be on establishing clearer responsibilities, improving documentation, encouraging smaller and better-documented pull requests, and distributing technical knowledge across teams.

The goal is to maintain the team's proactive and collaborative approach while ensuring a more sustainable workload and reducing dependency on individual team members.

# Sprint 2
## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member |  Happiness |
| ------ | ---------- |
| Luís Bento |  |
| Gonçalo Santos |  |
| Sara Ribeiro |  |
| Lucas Alfonsi |  |

## Sprint Retrospective

### To Maintain

### To Improve

### Actionable Steps

# Sprint 3
## Happiness Meters

Scale: 4 (very good), 3 (good), 2 (neutral), 1 (bad) , 0 (very bad)

| Member |  Happiness |
| ------ | ---------- |
| Luís Bento |  |
| Gonçalo Santos |  |
| Sara Ribeiro |  |
| Lucas Alfonsi |  |

## Sprint Retrospective

### To Maintain

### To Improve

### Actionable Steps

