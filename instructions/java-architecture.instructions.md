---
description: "Use when implementing or refactoring Java architecture and module boundaries. Enforces clean architecture layering, dependency direction, and domain isolation."
name: "Java Architecture Standards"
applyTo: "**/src/**/java/**/*.java"
---

# Java Architecture Standards

## Purpose

Keep Java services modular, maintainable, and aligned with clean architecture.

## Architecture Rules

- Use clear layers: interface, application, domain, infrastructure.
- Keep dependency direction inward toward domain and use-case logic.
- Domain layer must not depend on framework, transport, or persistence details.
- Use ports and adapters where external dependencies exist.

## Package and Module Rules

- Prefer package by feature with clear internal boundaries.
- Avoid cyclic dependencies across packages or modules.
- Keep shared utilities minimal and avoid hidden coupling.
- Keep integration concerns out of domain objects.

## Boundary Rules

- Validate all incoming data at boundaries.
- Keep framework annotations out of core domain classes where possible.
- Use dedicated DTOs for API input and output.
- Keep mapping logic explicit and testable.

## Reliability and Operations

- Define transaction boundaries in application services.
- Translate low-level exceptions into domain-safe errors at boundaries.
- Add structured logs for critical state changes.
- Instrument critical paths with metrics.

## Clean Architecture Checks

- Domain code has no framework imports unless explicitly justified.
- Use cases are testable without infrastructure.
- Interfaces are stable and implementation detail is isolated.
- Dependency flow is acyclic and layered correctly.

## Completion Checks

- Layer boundaries are respected.
- Dependency direction is correct.
- Domain and use-case tests cover core behavior.
- Observability for critical paths is in place.
