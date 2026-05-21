---
description: "Template prompt to implement a fullstack task using the Senior Fullstack Java React Developer agent, then run code review and QA validation gates."
name: "Template: Implement Fullstack Task + Review + QA"
argument-hint: "Task ID/path, artifact paths, and QA environment"
---

Use this execution flow in order:

1. [Implement Feature Task Skill](../skills/implement-feature-task/SKILL.md)
2. [Perform Code Review Skill](../skills/perform-code-review/SKILL.md)
3. [Validate Feature QA Skill](../skills/validate-feature-qa/SKILL.md)

## Instructions

- Treat the filled template below as the full execution request.
- Implement only the selected task objective and acceptance criteria.
- Keep backend and frontend changes traceable to PRD and tech spec.
- Do not skip code review and QA after implementation.
- If review or QA fails, return blocking findings and a clear go or no-go decision.
- Keep output implementation and validation focused (no unrelated scope expansion).

## Fill-In Template

Task ID or Task File Path:

Implementation Plan Path (tasks.md folder):

Source PRD Path:

Source Tech Spec Path:

Implementation Scope:

- Backend path: backend/
- Frontend path: frontend/
- In scope:
- Out of scope:

Dependency Status:

- Depends On complete? (yes/no + notes):

Acceptance Criteria to Validate:

- AC-1:
- AC-2:

Test Requirements:

- Unit:
- Integration:
- Workflow or E2E:
- Non-functional (performance, reliability, accessibility):

Code Review Scope:

- PR link or ID:
- Branch or commit range:
- Changed files focus (optional):

QA Execution Context:

- Test environment URL:
- Accounts or test data:
- Browser targets:
- Viewport targets:
- Core flows and edge flows:

## Risk Notes:

## Expected Response

- Completed task ID or path
- Implementation summary (backend and frontend)
- Changed files and impacted flows summary
- Tests executed with outcomes
- Code review findings by severity plus verdict
- QA findings (E2E, accessibility, visual) plus readiness verdict
- Final go or no-go recommendation
- Blocking issues and recommended next step
