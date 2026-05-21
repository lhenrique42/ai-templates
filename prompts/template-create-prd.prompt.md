---
description: "Template prompt to create a PRD using the create-prd skill with structured product inputs."
name: "Template: Create PRD"
argument-hint: "Feature details, users, goals, and constraints"
agent: "agent"
---

Use the PRD workflow in [Create PRD Skill](../skills/create-prd/SKILL.md).

## Instructions
- Treat the filled template below as the source input.
- Ask only focused clarifying questions when required fields are missing or contradictory.
- Create a single PRD markdown file in the tasks directory using the skill output rules.
- Keep output at product-requirements level (no implementation design, no task breakdown).

## Fill-In Template
Feature Name:

Problem Statement:

Target Users:

Business/User Outcome:

Goals:
- 
- 

Out of Scope:
- 
- 

In-Scope Capabilities:
- 
- 

Functional Requirements (draft):
- FR-1:
- FR-2:

Non-Functional Requirements (draft):
- NFR-1:
- NFR-2:

Dependencies:
- 

Constraints (timeline, compliance, platform, budget):
- 

Success Metrics:
- 
- 

Risks:
- 

Open Questions:
- 

## Expected Response
- Created PRD file path
- One-paragraph PRD summary
- Remaining unresolved questions
