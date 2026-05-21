---
description: "Use when implementing Java backend APIs and service workflows. Enforces clean API contracts, validation, error handling, and backend layering practices."
name: "Java Backend API Standards"
applyTo: "**/src/main/java/**/*Controller.java|**/src/main/java/**/*Resource.java|**/src/main/java/**/*Service.java|**/src/main/java/**/*Repository.java|**/src/main/java/**/*Entity.java|**/src/main/java/**/*Dto.java|**/src/main/java/**/*DTO.java"
---

# Java Backend API Standards

## Purpose

Deliver backend APIs that are predictable, secure, and aligned with architecture constraints.

## API Contract Rules

- Define explicit request and response models.
- Validate all external input at controller boundaries.
- Keep endpoint behavior deterministic and scope-limited.
- Evolve contracts safely and preserve backward compatibility where required.

## Layering Rules

- Keep controllers thin: validate, delegate, map response.
- Keep business rules in services and domain components.
- Keep repositories focused on persistence operations.
- Do not leak persistence entities across API boundaries.

## Error and Security Rules

- Return consistent error structures.
- Distinguish validation, business, and system failures.
- Enforce authorization and access control at proper boundaries.
- Do not expose sensitive internals in errors or logs.

## Data and Reliability Rules

- Define transaction boundaries explicitly.
- Avoid N+1 and unbounded query patterns.
- Keep write operations idempotent where retries are possible.
- Add logging and metrics for critical API flows.

## Clean Architecture Checks

- Service logic remains framework-light and testable.
- Repository details do not leak into controllers.
- Use interfaces where dependency inversion improves isolation.
- Integration boundaries are explicit and documented.

## Completion Checks

- Contracts are explicit and validated.
- Layer responsibilities are respected.
- Error handling and security are consistent.
- Unit and integration tests cover critical paths.
