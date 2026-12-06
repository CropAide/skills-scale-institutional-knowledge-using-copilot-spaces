# OctoAcme Project Management

This guide is the entry point to OctoAcme's project management processes. The documents below cover the project lifecycle, from validating an idea through delivery, release, and continuous improvement.

## Project lifecycle

Projects begin with **initiation**, where the team confirms the business need, measurable outcomes, stakeholders, timeline, risks, and resource needs. Once success measures, priority, and team availability are clear, the work moves into **planning**: stakeholders and the delivery team create a prioritized backlog with acceptance criteria, estimates, dependencies, a Definition of Done, and a release plan.

During **execution**, teams deliver small, testable increments and track work on a project board from Backlog through Ready, In Progress, In Review, QA, and Done. After acceptance criteria are met and required checks pass, teams release with a rollback or mitigation plan, verify the deployment, and communicate the outcome. Retrospectives after sprints, releases, or incidents turn lessons into a few owned, time-bound improvement actions.

## Roles and communication

The Project Manager coordinates schedules, risks, dependencies, and communications. The Product Manager defines outcomes, prioritizes the backlog, and measures impact. Developers build and test features and collaborate on design and reviews; QA validates quality and acceptance criteria; stakeholders provide input and approvals.

Teams use standups and delivery syncs to share progress and surface blockers, with regular PM/Product Manager alignment and weekly or milestone-based stakeholder updates. Risks and dependencies are recorded and reviewed regularly. Blockers escalate from team-level triage through the Project Manager and Product Lead to the sponsor.

## Quality and delivery

Quality is part of each increment: define acceptance criteria and a Definition of Done, write unit tests for new logic, add integration tests where applicable, and smoke-test critical flows. Automated tests, linting, and security scanning should pass before release; pull requests should include the related issue and acceptance criteria and receive at least one approval, or follow the team's defined policy. Release preparation includes notes, smoke tests, post-deployment verification, and a documented rollback or mitigation plan.

## Process documents

- [Project management overview](octoacme-project-management-overview.md) - principles, lifecycle, roles, and key artifacts.
- [Project initiation](octoacme-project-initiation.md) - validate an idea and decide whether to proceed to planning.
- [Project planning](octoacme-project-planning.md) - shape scope, backlog, estimates, dependencies, and milestones.
- [Execution and tracking](octoacme-execution-and-tracking.md) - track delivery, team rhythm, quality checks, and escalation.
- [Risk management and communication](octoacme-risks-and-communication.md) - maintain the risk register and coordinate stakeholder updates.
- [Roles and personas](octoacme-roles-and-personas.md) - responsibilities and communication patterns for common project roles.
- [Release and deployment](octoacme-release-and-deployment.md) - prepare, deploy, verify, and roll back releases.
- [Retrospective and continuous improvement](octoacme-retrospective-and-continuous-improvement.md) - capture lessons and track improvement actions.
