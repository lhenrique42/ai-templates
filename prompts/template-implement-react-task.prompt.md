---
description: "Template prompt to implement frontend tasks using the Senior React Developer agent and the implement-feature-task workflow."
name: "Template: Implement React Task (Senior Agent)"
argument-hint: "Task ID/path, UI scope, and acceptance criteria"
---

Use the workflow in [Implement Feature Task Skill](../skills/implement-feature-task/SKILL.md).

## Instructions

- Treat the filled template below as the execution request.
- Stay in frontend scope unless backend contract changes are explicitly approved.
- Implement only the selected task objective and acceptance criteria.
- Validate accessibility and responsive behavior for changed surfaces.
- Add or update frontend tests and return evidence.
- Update task tracking artifacts after completion.

## Fill-In Template

Task ID or Task File Path:

Implementation Plan Path (tasks.md folder):

Source PRD Path:

Source Tech Spec Path:

Frontend Scope:

- Screens/components in scope:
- State/interaction flows in scope:
- Design-system constraints:

Out of Scope:

-

Dependency Status:

- Depends On complete? (yes/no + notes):

Acceptance Criteria to Validate:

- AC-1:
- AC-2:

Quality Requirements:

- Accessibility checks (keyboard, focus, semantics, contrast):
- Responsive targets (breakpoints/viewports):

Test Requirements:

- Component/unit:
- Integration:
- Workflow/E2E (if required):
- Regression:

Risks and Open Questions:

-

## Expected Response

- Completed task ID/path
- Frontend implementation summary
- Changed components/flows summary
- Tests and quality checks with outcomes
- Accessibility and responsive validation notes
- Task status update confirmation
- Remaining risks and follow-ups
