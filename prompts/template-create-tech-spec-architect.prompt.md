---
description: "Template prompt to create a technical specification using the Senior Software Architect agent and the create-tech-spec workflow."
name: "Template: Create Tech Spec (Architect Agent)"
argument-hint: "PRD path, architecture constraints, Java and React context"
---

Use the architecture workflow in [Create Tech Spec Skill](../skills/create-tech-spec/SKILL.md) and produce output aligned with [Tech Spec Template](../skills/create-tech-spec/assets/tech-spec-template.md).

## Instructions

- Treat the filled template below as the source input.
- Operate in senior architect mode for Java backend, React frontend, and microservices boundaries.
- If PRD path/content is missing, stop and request it before drafting.
- Prioritize architecture tradeoffs, boundary clarity, and non-functional strategy.
- Keep output at architecture/design level (no task breakdown, no direct code implementation).

## Fill-In Template

Feature Name:

Source PRD Path:

Priority Requirement IDs:

- FR-
- NFR-

Current System Context:

- Java backend modules/services:
- React app areas/components:
- Existing microservices and integration points:

Architecture Constraints:

- Compliance/security:
- Performance/scalability:
- Reliability/availability:
- Cost/operability:

Preferred Direction (if any):

Data and Contract Impact:

- Data model changes:
- API/event contract changes:
- Compatibility concerns:

Deployment and Migration Constraints:

-

Observability Requirements:

- Metrics:
- Logging/tracing:
- Alerting:

Risks and Known Tradeoffs:

-

Open Questions:

-

## Expected Response

- Created tech spec file path
- Executive architecture summary
- Decision log with options and rationale
- Key tradeoffs and risks
- Rollout/migration/rollback notes
- Remaining open questions
