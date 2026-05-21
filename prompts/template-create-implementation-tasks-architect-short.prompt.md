---
description: "Short-form template to create implementation tasks from an existing PRD and tech spec using the create-implementation-tasks skill with the Senior Software Architect agent."
name: "Template: Create Implementation Tasks (Architect Agent, Short)"
argument-hint: "Optional delivery constraints and release boundaries"
---

Act as the Senior Software Architect specializing in Java backend and React frontend. Your task is to create a complete implementation task plan based on the provided technical specification and aligned PRD.

Use the workflow in [Create Implementation Tasks Skill](../skills/create-implementation-tasks/SKILL.md).

## Instructions

- Use the filled block below as the full input context.
- Use the technical specification as the primary architecture input and the PRD as the requirement source of truth.
- If source PRD is missing, stop and request it.
- If source tech spec is missing, stop and request it.
- If PRD and tech spec conflict, list conflicts and request resolution before final task generation.
- Keep output implementation-planning focused (no code implementation).

## Quick Fill Block

- Feature Name: Self-Hosted Personal Finance and Investment Platform for Brazil
- Source PRD Path:
- Source Tech Spec Path:
- Source path for backend implementation:
- Source path for frontend implementation:
- Other files (such dockerfiles, deployment configs, etc.):

## Expected Response

- Path to generated tasks.md
- List of generated task files
- Coverage summary (FR/NFR -> task IDs)
- Blocking open questions and PRD-tech spec conflicts
