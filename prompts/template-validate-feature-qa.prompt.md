---
description: "Template prompt to run feature QA validation using Playwright MCP, WCAG 2.2 checks, visual analysis, and bug evidence capture."
name: "Template: Validate Feature QA"
argument-hint: "Feature scope, artifacts, and test environment"
agent: "agent"
---

Use the workflow in [Validate Feature QA Skill](../skills/validate-feature-qa/SKILL.md).

## Instructions
- Treat the filled template below as the QA execution plan.
- Validate implementation against PRD, tech spec, and tasks.
- Capture bug evidence with screenshots and generate QA report outputs.

## Fill-In Template
Feature Name:

Source PRD Path:

Source Tech Spec Path:

Source Tasks Path:

Test Environment URL:

Access and Test Data:
- Accounts:
- Seed data:

Browser/Viewport Scope:
- Browser targets:
- Viewport targets:

Required Validation Scope:
- Core flows:
- Edge/negative flows:
- NFR checks:

Accessibility Focus (WCAG 2.2):
- Priority criteria:

Visual Analysis Focus:
- Screens/flows of concern:

## Expected Response
- Coverage summary by PRD/tech spec/task mapping
- E2E, accessibility, and visual findings
- Bug list with severity and screenshot evidence
- Readiness verdict (Pass, Pass with Known Issues, Fail, Blocked)
