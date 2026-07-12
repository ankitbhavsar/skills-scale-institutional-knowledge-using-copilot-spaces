# OctoAcme Project Management Docs

## Overview
Welcome to the OctoAcme Project Management Docs. This folder is the central entry point for the project management practices, roles, and delivery workflows used by OctoAcme teams. These documents are designed to make project knowledge easy to find, easy to reuse, and easy to keep current across cross-functional teams.

OctoAcme's approach emphasizes customer value, iterative delivery, clear ownership, psychological safety, and data-informed decision-making. Use this README to quickly navigate the full set of process documents and supporting artifacts.

## Quick Links

### Core Overview
- [Project Management Overview](./octoacme-project-management-overview.md) - High-level principles, lifecycle, roles, artifacts, and communication cadence.

### Lifecycle Guides
- [Project Initiation](./octoacme-project-initiation.md) - Validate ideas, align stakeholders, and prepare a project one-pager.
- [Project Planning](./octoacme-project-planning.md) - Build the backlog, define scope, estimate work, and document Definition of Done.
- [Execution & Tracking](./octoacme-execution-and-tracking.md) - Run delivery rhythms, manage pull requests, and track progress against milestones.
- [Release & Deployment](./octoacme-release-and-deployment.md) - Prepare releases, execute deployments, and document rollback plans.
- [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) - Capture learnings and turn them into actionable improvements.

### Roles, Risks, and Communication
- [Roles & Personas](./octoacme-roles-and-personas.md) - Responsibilities and goals for Project Managers, Product Managers, Developers, QA/Testing, and stakeholders.
- [Risks & Communication](./octoacme-risks-and-communication.md) - Risk register expectations, stakeholder updates, and escalation paths.

## Project Management Process Summary

### Lifecycle & Workflows
OctoAcme follows a structured, five-stage project lifecycle designed to deliver customer value while maintaining psychological safety and data-driven decision-making. The process begins with **Initiation**, where new ideas are validated through a lightweight Project One-pager that defines the problem statement, objectives, success metrics, and stakeholder alignment. This moves into **Planning**, where approved initiatives are broken into prioritized, estimated backlog items with clear acceptance criteria and Definition of Done standards. Dependencies and risks are identified upfront, and release timelines are established. The **Execution** phase emphasizes iterative delivery through daily standups, weekly syncs, and sprint-based iterations, using GitHub Projects for visibility. Teams emphasize small, reviewable pull requests (≤400 lines), automated CI/CD with testing and security scanning, and staged code reviews requiring at least one approval. **Release & Deployment** follows a standardized process with pre-release checklists, smoke tests, and rollback plans to minimize production risk. Finally, each project concludes with a **Retrospective**, where teams capture learnings, identify process improvements, and create actionable items with clear owners and timelines.

### Roles & Personas
OctoAcme defines clear ownership across three core roles. **Project Managers (PM)** coordinate delivery, manage schedules and risks, facilitate planning and retrospective meetings, and maintain transparent project documentation and status reporting. **Product Managers (PdM)** own the product vision, prioritize the backlog based on customer and business value, define success metrics, and validate solutions through research and data. **Developers** implement features, write and maintain tests, participate in design and code reviews, and help estimate work and identify technical risks. **QA/Testing** teams validate quality against acceptance criteria, and **Stakeholders** provide inputs and approvals at key decision gates. This clear role definition ensures accountability and reduces ambiguity across cross-functional teams.

### Communication & Risk Management
Communication follows a consistent cadence: weekly syncs between PM and PdM, twice-weekly (or agreed) standups for delivery teams, and monthly stakeholder updates with ad-hoc escalations as needed. A three-level escalation path (team → PM → Product Lead → Sponsor) ensures critical blockers are addressed quickly. The **Risk Register** is the central artifact for tracking identified risks with description, impact, likelihood, owner, and mitigation plan; it's reviewed weekly during syncs. Stakeholder communication uses a standard template covering progress, next steps, risks/blockers, and decisions needed. For incidents, communication includes a triage summary, actions being taken, expected timeline, and a blameless retrospective.

### Quality Assurance & Decision Gates
Quality is embedded throughout the lifecycle via multiple gates and practices. During Planning, a Definition of Done is established for all work items. In Execution, quality is enforced through unit tests, integration tests, end-to-end smoke tests for critical flows, security scanning in CI, and manual QA for feature acceptance when needed. All PRs must pass automated tests and linting before review. Acceptance criteria are explicit in every backlog item and verified before code merges. Success is measured through velocity tracking, burndown charts, and product-specific metrics identified in the Project One-pager. Each sprint/milestone includes a demo and review, and retrospectives measure the impact of process improvements, creating a continuous feedback loop.

## Getting Started Guide
If you're new to OctoAcme project management, use this quick start sequence:

1. Read the [Project Management Overview](./octoacme-project-management-overview.md) for the shared principles, lifecycle, and key artifacts.
2. Review the [Roles & Personas](./octoacme-roles-and-personas.md) document to understand team responsibilities and collaboration expectations.
3. Start new work with the [Project Initiation](./octoacme-project-initiation.md) guide and complete a project one-pager.
4. Move approved initiatives into [Project Planning](./octoacme-project-planning.md) to build the backlog, define acceptance criteria, and capture dependencies.
5. Use [Execution & Tracking](./octoacme-execution-and-tracking.md), [Risks & Communication](./octoacme-risks-and-communication.md), and [Release & Deployment](./octoacme-release-and-deployment.md) during delivery.
6. Close the loop with [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) after each sprint, milestone, release, or incident.

## Related Artifacts
- [Add/Update Content to Process Docs issue template](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml)
- [Repository Issues](https://github.com/ankitbhavsar/skills-scale-institutional-knowledge-using-copilot-spaces/issues)
- [Pull Requests](https://github.com/ankitbhavsar/skills-scale-institutional-knowledge-using-copilot-spaces/pulls)
- [GitHub Actions](https://github.com/ankitbhavsar/skills-scale-institutional-knowledge-using-copilot-spaces/actions)
