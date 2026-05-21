---
description: "Use when writing or refactoring Java and frontend source code to enforce clean code and clean architecture practices across the codebase."
name: "Clean Code and Clean Architecture"
applyTo: "{**/src/**/*.java,**/src/**/*.ts,**/src/**/*.tsx,**/src/**/*.js,**/src/**/*.jsx}"
---

# Clean Code and Clean Architecture

## Purpose

Maintain readable, testable code and enforce architecture boundaries that support long-term change.

## Clean Code Rules

- Use intention-revealing names for types, methods, variables, and files.
- Keep functions and methods small, focused, and single-purpose.
- Avoid deep nesting by using guard clauses and early returns.
- Replace magic literals with named constants when repeated or non-obvious.
- Remove dead code and avoid duplication.
- Use comments only for non-obvious intent, not for restating code.

## Error Handling Rules

- Fail fast at boundaries with clear validation messages.
- Prefer typed and contextual errors over generic exceptions.
- Keep exception handling close to integration boundaries.
- Never swallow errors silently.

## Testing Rules

- Add tests for behavior, not implementation detail.
- Keep tests deterministic and isolated.
- Cover edge cases and failure paths for critical logic.
- Add regression tests for fixed defects.

## Clean Architecture Rules

- Keep domain and use-case logic independent from frameworks.
- Invert dependencies so policy does not depend on detail.
- Isolate external systems behind interfaces or adapters.
- Keep layer boundaries explicit and enforceable.
- Avoid cross-layer shortcuts that create hidden coupling.

## Review Checks

- Is the code easier to understand after this change?
- Does the change preserve or improve architecture boundaries?
- Are dependencies pointing in the correct direction?
- Can core logic be tested without infrastructure?

## Completion Checks

- Naming and structure are clear.
- Architecture boundaries are preserved.
- Error handling and tests are adequate.
- No unnecessary complexity was introduced.
