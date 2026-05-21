---
description: "Template prompt to run comprehensive code review using the perform-code-review skill with severity findings and pre-merge verdict."
name: "Template: Perform Code Review"
argument-hint: "PR or diff scope plus optional spec/task references"
agent: "agent"
---

Use the workflow in [Perform Code Review Skill](../skills/perform-code-review/SKILL.md).

## Instructions
- Treat the filled template below as the review scope.
- Analyze the diff, validate tests, and verify adherence to specs and tasks.
- Return evidence-based findings ordered by severity.
- Provide a clear merge-readiness verdict.

## Fill-In Template
Review Scope:
- PR link or ID:
- Branch/commit range:
- Changed files focus (optional):

Feature Context:
- Related Task IDs:
- Related Tech Spec Path:
- Related PRD Path:

Quality Priorities:
- Security/privacy:
- Reliability/performance:
- Backward compatibility:

Validation Context:
- Tests expected to run:
- Known constraints or skipped checks:

## Expected Response
- Severity-classified findings (Critical to Low)
- Evidence per finding (path and line references)
- Test and validation summary
- Spec/task adherence summary
- Final verdict (Approve, Approve with Conditions, Request Changes, or Blocked)
