---
description: "Generate ADR draft files from a completed technical specification using the project's ADR capture and traceability rules."
name: "Generate ADR Drafts from Tech Spec"
argument-hint: "Path to completed tech spec"
agent: "agent"
---

Generate ADR drafts directly from the provided completed technical specification.

References:
- [ADR Capture from Tech Specs](../instructions/adr-capture-from-tech-spec.instructions.md)
- [Create Tech Spec Skill](../skills/create-tech-spec/SKILL.md)
- [Tech Spec Template](../skills/create-tech-spec/assets/tech-spec-template.md)

## Goal
Create ADR draft markdown files for major technical decisions in the tech spec.

## Scope
- Work from the completed tech spec as the source of truth.
- Capture major architecture decisions that materially affect design, operations, cost, compliance, or compatibility.
- Preserve traceability to source PRD requirements and tech spec sections.

## Generation Steps
1. Parse the tech spec and extract decision candidates from sections such as:
   - Proposed Architecture
   - Data Design
   - API and Integration Design
   - Non-Functional Design
   - Rollout and Migration Strategy
   - Alternatives Considered
2. Decide whether each candidate requires an ADR using the ADR rules.
3. Resolve ADR output directory using this priority:
   - Existing `docs/adr/`
   - Existing `docs/architecture/adr/`
   - Existing `tasks/adr/`
   - If none exist, create `docs/adr/`
4. For each qualifying decision, create file name:
   - `ADR-YYYY-MM-DD-<decision-slug>.md`
5. Draft each ADR with status `Proposed` unless the tech spec states another status.
6. Add traceability links:
   - Source tech spec path
   - Related PRD requirement IDs (`FR-*`, `NFR-*`) when available
   - Source section references from the tech spec
7. If a major decision does not warrant an ADR, record one explicit justification in a "Non-ADR Decisions" section of the response.

## ADR Draft Template
Use this structure for each generated file:

```markdown
# ADR: <Decision Title>

- ADR ID: <ADR-YYYY-MM-DD-slug>
- Status: <Proposed|Accepted|Superseded>
- Date: <YYYY-MM-DD>
- Source Tech Spec: <path>
- Related PRD Requirements: <FR-*, NFR-* or TBD>

## Context
<Problem context, constraints, and drivers>

## Decision
<Chosen approach and boundary of decision>

## Alternatives Considered
- Option A: <summary + tradeoff>
- Option B: <summary + tradeoff>

## Consequences
- Positive:
  - <impact>
- Negative:
  - <impact>

## Rollout and Migration Implications
<Compatibility, migration path, rollback concerns>

## Traceability Notes
- Tech Spec Sections: <section names>
- Validation Notes: <how to verify this decision>
```

## Quality Rules
- Do not invent unsupported decisions; use `TBD` when evidence is missing.
- Keep each ADR focused on one major decision.
- Ensure alternatives and tradeoffs are explicit.
- Ensure operations/migration impact is stated.
- Maintain terminology consistency with the tech spec.

## Response Format
### ADR Drafts Created
- <path 1>
- <path 2>

### ADR Coverage Summary
| Decision Area | ADR ID | Status | Notes |
|---|---|---|---|
| <area> | <id> | <status> | <notes> |

### Non-ADR Decisions
- <decision + justification>

### Open Questions
- <question 1>
- <question 2>
