---
description: "Template prompt to implement backend tasks using the Senior Java Developer agent and the implement-feature-task workflow."
name: "Template: Implement Java Task (Senior Agent)"
argument-hint: "Task ID/path, backend scope, and acceptance criteria"
---

Use the workflow in [Implement Feature Task Skill](../skills/implement-feature-task/SKILL.md).

## Instructions

- Treat the filled template below as the execution request.
- Stay in backend scope unless cross-layer changes are explicitly approved.
- Implement only the selected task objective and acceptance criteria.
- Add or update backend tests and return evidence.
- Update task tracking artifacts after completion.

## Fill-In Template

Task ID or Task File Path:

Implementation Plan Path (tasks.md folder):

Source PRD Path:

Source Tech Spec Path:

Backend Scope:

- Modules/services in scope:
- API endpoints/contracts in scope:
- Domain rules in scope:
- Persistence changes in scope:

Out of Scope:

-

Dependency Status:

- Depends On complete? (yes/no + notes):

Acceptance Criteria to Validate:

- AC-1:
- AC-2:

Test Requirements:

- Unit:
- Integration:
- Contract/API:
- Regression:

Operational Concerns:

- Logging/metrics changes:
- Performance/reliability concerns:

Risks and Open Questions:

-

## Expected Response

- Completed task ID/path
- Backend implementation summary
- Changed files/modules summary
- Tests executed with outcomes
- Task status update confirmation
- Remaining risks and follow-ups
