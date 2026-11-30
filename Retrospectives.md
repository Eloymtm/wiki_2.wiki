# Retrospectives

This page links team retrospectives by sprint and preserves the summaries already recorded here. See [Teams and Sprints](Teams-and-Sprints) for the wider set of review and planning pages and [Happiness Meters](Happiness-Meters) for team assessments.

See the [original Retrospectives page](Original-Wiki-Project-and-Course#retrospectives) and the [30 November revision](Original-Wiki-November-30-Updates#retrospectives) for the pre-reorganization notes and the later addition of Team 3.3's summaries.

## Sprint 0

[Team 3.1](Team-3.1#sprint-retrospective) · [Team 3.3](Team-3.3#sprint-retrospective) · [Team 6.1](Team-6.1#sprint-retrospective)

## Sprint 1

| Class | Retrospectives |
| --- | --- |
| 1MEIC01 | [1.1 summary](#11) · [1.2](Team-1.2#sprint-retrospective) |
| 1MEIC02 | [2.2](Team-2.2#sprint-retrospective) |
| 1MEIC03 | [3.1](Team-3.1#sprint-retrospective-1) · [3.2](Team-3.2#sprint-retrospective) · [3.3 summary](#33) · [3.4](Team-3.4#sprint-retrospective) · [01MEIC03T05 record awaiting team input](Sprints-01MEIC03T05#retrospective) |
| 1MEIC04 | [4.1 record awaiting team input](Team-4.1#sprint-retrospective) · [4.2 summary](#42) |
| 1MEIC05 | [5.1](Team-5.1#sprint-retrospective) · [5.2](Team-5.2#sprint-retrospective) · [5.4](Team%E2%80%905.4#sprint-retrospective) |
| 1MEIC06 | [6.1](Team-6.1#sprint-retrospective-1) · [6.2 record awaiting team input](Team-6.2#sprint-1) · [6.3 summary](#63) · [6.4](Team-6.4#sprint-retrospective) |
| 1MEIC07 | [7.1](Team-7.1#sprint-retrospective) · [7.2](Team-7.2#sprint-retrospective) · [7.3](Team-7.3#sprint-retrospective) · [7.4](Team-7.4#sprint-retrospective) · [7.5](Team%E2%80%907.5#sprint-retrospective) |

### 1.1

Team 1.1’s original Sprint 1 report, recovered from the wiki history, follows. Its deployment reference describes what the team reported at that review.

This retrospective follows a less structured Sprint 0, during which discussions about technologies and architecture took place. The main objective of Sprint 1 was to expand the initial prototype's functionality and deploy the website beyond local environments.

In collaboration with other teams, we successfully achieved the following:
- All Strategic Commitments, Objectives, and Indicators are displayed in the interface.
- Search and filtering features were successfully implemented.
- The dashboard was deployed to INESC TEC's server.

#### To Maintain
- Effective intra- and inter-team communication, which helped us resolve issues more quickly and efficiently.
- Well-established priorities, allowing us to meet the sprint's main objectives.
- Effective testing practices.
- Good documentation practices.

#### To Improve
- Establishing a more clearly defined plan throughout the sprint, with a better division of responsibilities.
- Improving the process of reviewing team members' contributions.

#### Actionable Steps
- Allocate more time to sprint planning, ensuring that tasks are clearly defined, estimated, and assigned, and that the team agrees on the proposed scope before implementation begins.
- Keep pull requests smaller and more focused to facilitate code reviews.
- Adopt git best practices, including semantic and atomic commits, to improve code history and documentation.

### 3.3

The team recorded these observations at the Sprint 1 review.

Full retrospective, with the Sprint Review and the action points: [Team 3.3, Sprint 1](Team-3.3#sprint-retrospective-1).

**Did well:**
- Every story that was merged went through a pull request approved by another member of the team, and the reviews found real problems that were fixed before the merge.
- Every member finished at least one story, and the points were close between members.
- Stories that change the same part of the writing assistant were done one after the other to avoid conflicts.

**Do differently:**
- Open pull requests earlier: most of the work was merged in the last three days of the sprint.
- Check, before taking a story, whether it depends on the work of another team.

**Puzzles:**
- Two stories needed the deadlines calendar of team 3.5, and #522 needs data that the venues API does not have yet. We did not know when they would be ready.

### 4.2

The main goal of Sprint 1 was to add new features to the first prototype and deploy the website. Our team worked on different issues to help reach this goal. This helped us understand the project better and see what we can improve in the next sprint.

**Did well:**
* We divided the issues well inside our team. Each member knew what they had to work on.
* We had great communication within the team. Whenever someone had a question, we discussed it and solved it together, which kept us from getting stuck for too long.
* We reviewed each other's pull requests. This helped us find mistakes before merging the code.

**Do differently:**
* Split the effort in a more balanced way because some members ended up with more work than others.
* Talk about the difficulty of each issue before we assign it. This can help us give a similar amount of work to everyone.
* Check the progress of the team during the sprint. If someone has too much work, we can move some tasks to another member.


**Puzzles:**
* We think we still need to coordinate with other teams about the shared database. We need to agree on how each team can change it without affecting the work of the others.

### 6.3

Full retrospective, with the Sprint Review and the action points: [Sprint 1, Team 6.3](Sprint-1-Team-1MEIC06-6.3#sprint-retrospective).

**Did well:**
* Four stories were finished, merged and reviewed, and the demo showed them working in the shared platform.
* We tested the attendance story end to end with the real shell, login and gateway before merging it, which found two real problems.
* Pull requests got reviews from other members, and a continuous integration workflow now runs our tests on every pull request.

**Do differently:**
* Review and merge the changes that block another story faster (the gateway change waited about three days).
* Always go through a branch and a pull request, never straight to `main`, and record the review before merging.
* Split stories above 8 points before they enter the Sprint Backlog, and assign every story when it starts.

**Puzzles:**
* We need to agree with the events team on who shows conference editions, so that venues and events do not duplicate pages.
* Some stories depend on the work of other teams (calendar integration, attended venues data) and we do not know when it will be ready.

### Overall Retrospective

The overall Sprint 1 outcomes and actions still need a course-wide record. The team summaries above record the individual teams’ observations.

## Sprint 2

These links include interim updates and planning records. The individual pages give each team’s dates and review status.

| Class | Sprint 2 records |
| --- | --- |
| 1MEIC01 | [1.2](Team-1.2#sprint-2--strategic-goals-and-indicators) |
| 1MEIC02 | [2.2](Team-2.2#sprint-2) |
| 1MEIC03 | [3.2](Team-3.2#sprint-2-publications-and-venues) · [3.3 summary](#33-sprint-2) · [3.4](Team-3.4#sprint-2-publications-and-venues) |
| 1MEIC04 | [4.1](Team-4.1#sprint-2) |
| 1MEIC05 | [5.1](Team-5.1#sprint-2) · [5.2](Team-5.2#sprint-2-people-and-teams) · [5.4](Team%E2%80%905.4#sprint-2) |
| 1MEIC06 | [6.1](Team-6.1#sprint-2) · [6.2](Team-6.2#sprint-2) · [6.3](Sprint-2-Team-1MEIC06-6.3) · [6.4](Team-6.4#sprint-2--publications-and-venues) |
| 1MEIC07 | [7.1](Team-7.1#sprint-2) · [7.2](Team-7.2#sprint-2) · [7.3](Team-7.3#sprint-2) · [7.4](Team-7.4#sprint-2) · [7.5](Team%E2%80%907.5#sprint-2) |

### 3.3 Sprint 2

Full retrospective, with the Sprint Review and the action points: [Team 3.3, Sprint 2](Team-3.3#sprint-retrospective-2).

**Did well:**
- All 9 stories and 39 points Done (25 points in Sprint 1), including two stories taken during the sprint.
- Every story pull request was approved by a reviewer before the merge, and a review rotation made every member review.
- We built the notification stories on top of the notification center of team 3.2 instead of making a second one.

**Do differently:**
- Agree the merge order when several stories change the same files (four stories changed the venue lists service).
- Open every pull request at least three days before the end of the sprint.

**Puzzles:**
- How the email service of #218 will be shared: #721 sends emails itself until it is merged.
- Who creates the release tag and the changelog of the Product Increment.

## Sprint 3

The linked pages have a Sprint 3 section. Review and retrospective outcomes are pending team input.

[2.2](Team-2.2#sprint-3) · [4.1](Team-4.1#sprint-3) · [5.1](Team-5.1#sprint-3) · [6.1](Team-6.1#sprint-3) · [7.1](Team-7.1#sprint-3) · [7.2](Team-7.2#sprint-3) · [7.3](Team-7.3#sprint-3) · [7.4](Team-7.4#sprint-3) · [7.5](Team%E2%80%907.5#sprint-3)
