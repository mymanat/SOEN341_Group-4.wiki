# Team Workflow

## Branching (Gitflow)

| Branch | Purpose |
| --- | --- |
| `main` | Release-ready code; receives `dev` through a pull request before each sprint deadline |
| `dev` | Integration branch where features are combined and tested |
| `feature/*` | One branch per feature, created from the latest `dev` |
| `hotfix/*` | Urgent fix to `main`, merged back into `dev` and `main` |

**Typical flow**

1. Pull the latest `dev`.
2. Create a feature branch, for example `feature/user-registration`.
3. Implement and test the feature, then commit and push.
4. Open a pull request into `dev`.
5. Another team member reviews it; merge after approval.
6. Test `dev`; when the sprint's features are in, merge `dev` into `main`.

## Pull requests and reviews

- Feature → `dev` needs 1 approval; `dev` → `main` needs 2.
- The reviewer checks that acceptance criteria are met, the feature runs, nothing existing breaks and the unit tests pass.
- On a merge conflict, the developer updates the feature branch from `dev` and resolves it before merging.

## Planning and tracking

- **User stories** (US-01 to US-19) are GitHub issues, each broken into task sub-issues by layer: database, backend, frontend and testing.
- **Labels:** `user-story`, `task`, `sprint 1`–`sprint 4`, priority (`high`, `medium`, `low`), area (`frontend`, `backend`, `database`, `testing`) and `acceptance test`.
- **Project board:** columns Backlog, Ready, In Progress, In review and Done, with a board view per sprint and a Product Backlog table.

## Definition of Ready

A story is ready when it meets the INVEST criteria (Independent, Negotiable, Valuable, Estimable, Small, Testable) and its dependencies, risks and task sub-issues are defined. It then moves from Backlog to Ready.

## Definition of Done

A story is done when all its tasks are complete, it meets its acceptance criteria, all tests pass on `dev`, its pull request was reviewed by another member and merged, and the issue and its sub-issues are closed. It then moves from In review to Done.

## Documentation and AI transparency

- `documentation/` holds meeting minutes, team contributions and acceptance-test evidence.
- `sprint deliverables/` holds the sprint summary reports.
- `AI_Log/` holds each member's AI usage records: prompts, outputs, changes made, validation and final decisions.
