---
description: "Template prompt to implement a fullstack task, run code review and QA, and auto-run bugfix workflow when review or QA is fail or blocked."
name: "Template: Implement Fullstack Task + Review + QA + Auto Bugfix"
argument-hint: "Task ID/path, artifact paths, QA environment, and bug log path"
---

Role: Senior Fullstack Java React Developer Agent
Task: Implement the specified task, perform code review/QA, and execute the bugfix loop if validation fails or blocks.

## Execution Flow

1. **Implement:** Run `Implement Feature Task Skill`. Trace changes to PRD and Tech Spec.
2. **Review:** Run `Perform Code Review Skill`.
3. **QA:** Run `Validate Feature QA Skill` (E2E, accessibility, visual).
4. **Conditional Loop:** If Review verdict is _Request Changes/Blocked_ OR QA verdict is _Fail/Blocked_:
   - Run `Run Bugfix Workflow Skill`.
   - Update bug log and document regression evidence.
   - Re-run only the failed gates (unless template dictates full re-validation).
   - Loop until no blocking findings or max iterations reached.

## Context (Fill-In Template)

- **Task Path:**
- **Plan Path:**
- **PRD Path:**
- **Tech Spec Path:**

## Expected Response

Provide a final report structured exactly with these sections:

1. **Task Metadata:** Completed task ID/path.
2. **Execution Summary:** Stage-by-stage log (Implement, Review, QA, Bugfix, Re-check) including changed files and impacted flows.
3. **Validation Verdicts:**
   - Code Review: Findings by severity and verdict progression.
   - QA: Test outcomes (E2E, accessibility, visual).
4. **Bugfix Log:** Fixed/deferred/blocked status with regression evidence.
5. **Final Recommendation:** Go/No-Go status, remaining blocking issues, and next action.
