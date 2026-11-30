# Team 3.1: Publications and Venues (VA2)

Team 3.1 (T03G01) works in the Publications and Venues value area (VA2). Our code goes into [`h.i`](https://github.com/FEUP-MEIC-DS-2026-27/h.i). Our Sprint 0 prototype is in [`Prototype-Journals-T03G01`](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01).

| Member | Git username | Role |
|---|---|---|
| Tomás Salgueiro | [Tomassalgueiro](https://github.com/Tomassalgueiro) | Scrum Master, developer |
| Carolina Almeida | [anacarol-rsa](https://github.com/anacarol-rsa) | Developer |
| Nuno Aguiar  | [Naga1101](https://github.com/naga1101) | Developer |
| Rúben Fonseca | [rubenf11](https://github.com/rubenf11) | Developer |

---

# Sprint 0: Prototype

The prototype was built in [`Prototype-Journals-T03G01`](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01) with the starting 3 stories:

- [#131](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/131) View Journal List
- [#136](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/136) Filter Journals by quartile
- [#137](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/137) Latest publication of a Journal

| Work | Author | Date |
|---|---|---|
| Base of the prototype ([46b8485](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/commit/46b848512701035bfe46b5caf02b5e9b8f844628) and [bde6fa9](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/commit/bde6fa9df8f44a0d40c17a4b3e8da38cc07c2ad4):   | Tomás Salgueiro (Scrum Master) | 22 Oct |
| [#131](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/pull/1) Frontend for #131 | anacarol-rsa | 24 Oct |
| [#136](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/pull/2) Backend and Frontend for #136  | rubenf11 and Tomassalgueiro | 26 Oct |
| [#137](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/pull/3) Backend and Frontend for #137, latest publication of a journal | Naga1101 | 27 Oct |

This initial prototype was integrated into `h.i.` on the PR [#353](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/353). Instead of creating a new service, it was integrated into the already existing API.


## Sprint Review

| Story | Assigned to | Points | Status |
|---|---|---|---|
| [#131](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/131) View Journal List | anacarol-rsa and Naga1101 | - | Done |
| [#136](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/136) Filter Journals by Quartile | Whole team | - | Done |
| [#137](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/137) Latest publication of a Journal | Whole team | - | Done |

The three User Stories were implemented, first in the vertical prototype repository and then transferred, with the necessary changes, to the main repository, `h.i.`.

Known issues that are left (technical debt):

- The Journal list is purely mock, meaning that there are no real publications and therefore the latest publication of journal is not up-to-date.

## Sprint Retrospective

### What went well

- All the stories were completed successfully by all members of the group and then further implemented on the main repository.

### What to improve

- Make sure at least one team member reviews the work from another team member.

### Impediments

- In the beginning it was not easy to understand how and where to start as well as what standards to follow when merging work into the main repository.

### Action points (verifiable)

| Action | Owner | Check |
|---|---|---|
| Ensure user stories of the team has an estimate | Whole team | No Sprint 1 story of the team without an estimate or an assignee |
| Ensure every pull request is reviewed by at least one team member | Whole team | 0 pull requests of Sprint 1 stories merged without an approval |

## Happiness Meter

Scale: 😀 happy, 😐 neutral, ☹️ sad.

| Member | Git username | Sprint 0 |
|---|---|---|
| Tomás Salgueiro | Tomassalgueiro | 😀 |
| Carolina Almeida | anacarol-rsa | 😀 |
| Nuno Aguiar | Naga1101 | 😀 |
| Rúben Fonseca | rubenf11 | 😀 |

---

# Sprint 1: Publications and Venues

> Sprint 1 ran **3 to 16 November 2026** (Iteration field of the Scrum board).

## Sprint Planning

During sprint planning 2, in sprint 1, we chose user stories related to our previous user stories, that means, the journals.

| Story | Assigned to | Points |
|---|---|---|
| [#150](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/150) Notification preferences per venue (sub-issue of [#568](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/568)) | anacarol-rsa | 8 |
| [#510](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/510) View AI summary of a journal | naga1101 and rubenf11 | 8 |
| [#523](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/523) View Journal quartile evolution chart | Tomassalgueiro | 5 |

## Sprint Review

Result of the sprint, from the Scrum board and GitHub on 23 November 2026:

| Story | Points | Result |
|---|---|---|
| [#150](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/150) Notification preferences per venue | 8 | Done. Pull request [#4](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/pull/4) (anacarol-rsa), merged on 17 Nov, approved by Tomassalgueiro |
| [#510](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/510) View AI summary of a journal | 8 | Done. Pull request [#5](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/pull/5) (naga1101 and rubenf11), merged on 18 Nov, approved by Tomassalgueiro |
| [#523](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/523) View Journal quartile evolution chart | 5 | Done. Pull request [#6](https://github.com/FEUP-MEIC-DS-2026-27/Prototype-Journals-T03G01/pull/6) (Tomassalgueiro), merged on 18 Nov, approved by naga1101 |
| All the work was later merged into the main repository  | - | Done. Pull request [#702](https://github.com/FEUP-MEIC-DS-2026-27/h.i/pull/702), merged by naga1101 |

For [#523](https://github.com/FEUP-MEIC-DS-2026-27/h.i/issues/523), we used the already present local Ollama model (`llama3.2`).

## Sprint Retrospective

### What went well

- Every story was reviewed by a team member before being considered as done.
- All 21 points were completed successfully.

### What to improve

- Verify the sub-issues and parent issues before assigning issues.
- User stories were chosen later than expected.
- Some features were integrated in the last day of the sprint.

### Impediments

- Issue #150 was chosen without its parent issue #568, not allowing people on main the repo to verify the functionality.
- Issue #523 worked locally, however it wasn't working in the deployed version at the time of review.

### Action points (verifiable)

All actions will be checked at the next retrospective (end of Sprint 2).

| Action | Owner | Check |
|---|---|---|
| Ensure user stories of the team has an estimate | Whole team | No Sprint 2 story of the team without an estimate or an assignee |
| Ensure every pull request is reviewed by at least one team member | Whole team | 0 pull requests of Sprint 2 stories merged without an approval |
| Check the sub-issues and parent issues when choosing user stories | Whole team | User stories are selected as a whole whenever possible, rather than selecting individual sub-issues |
| Ensure all features are properly integrated into the main repository | Whole team | All features marked as "done" on the board are successfully integrated and work as expected in the main repository |

## Happiness Meter

Scale: 😀 happy, 😐 neutral, ☹️ sad.

| Member | Git username | Sprint 1 |
|---|---|---|
| Tomás Salgueiro | Tomassalgueiro | 😀 |
| Carolina Almeida | anacarol-rsa | 😀 |
| Nuno Aguiar | Naga1101 | 😀 |
| Rúben Fonseca | rubenf11 | 😀 |
