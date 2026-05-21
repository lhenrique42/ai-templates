---
description: "Use when designing or implementing React frontend experiences. Enforces component architecture, design consistency, accessibility, and responsive behavior."
name: "React Frontend Design Standards"
applyTo: "**/src/**/*.{ts,tsx,css,scss}"
---

# React Frontend Design Standards

## Purpose

Create React interfaces that are cohesive, accessible, and easy to evolve.

## Component Architecture

- Build focused components with one clear responsibility.
- Separate presentation from data and side effects.
- Extract reusable UI primitives before duplicating patterns.
- Keep props explicit and avoid implicit behavior.

## State and Data Rules

- Keep state as local as possible.
- Promote state only when multiple consumers require it.
- Prefer declarative data flow and predictable updates.
- Handle loading, empty, success, and error states explicitly.

## Design and UX Rules

- Use consistent tokens for spacing, color, and typography.
- Keep interactions clear and provide visible feedback for async actions.
- Preserve visual hierarchy and readable density.
- Ensure responsive behavior across mobile and desktop targets.

## Accessibility Rules

- Use semantic HTML and accessible roles.
- Ensure keyboard navigation and visible focus states.
- Meet WCAG 2.2 contrast and interaction expectations.
- Ensure form fields, errors, and dynamic updates are understandable.

## Performance Rules

- Avoid unnecessary re-renders and heavy client logic in render paths.
- Split large components and lazy-load where appropriate.
- Keep expensive computations memoized only when needed.

## Clean Code Checks

- Names are intention-revealing.
- Components remain small and composable.
- Side effects are isolated and predictable.
- Dead code and duplicate logic are removed.

## Completion Checks

- UI states are complete and consistent.
- Accessibility baseline is satisfied.
- Responsive behavior is verified.
- Component boundaries and naming are clear.
