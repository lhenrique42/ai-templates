---
description: "Mandatory visual reference for any frontend screen implementation. Load the corresponding UI kit screen before writing layout code."
name: "UI Kit Visual Reference"
applyTo: "**/frontend/src/{modules,components}/**/*.{tsx,ts}"
---

# UI Kit Visual Reference

## Purpose

Ensure every frontend screen matches the approved high-fidelity UI kit. The kit is the single source of truth for layout composition, component usage, data patterns, and interaction states.

## Source Files

The canonical reference lives at `.claude/skills/antiality-design/ui_kits/web-app/`:

| File                     | Screens / Patterns                                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| `Chrome.jsx`             | Sidebar, TopBar, Card, Button, Badge, Money, Eyebrow, Field, KpiCard, Page — component API and composition patterns |
| `styles.css`             | CSS class definitions, layout grids (`split-2`, `split-3-1`, `kpi-grid`), filter bars, tables, calendar cells       |
| `DashboardScreen.jsx`    | KPI strip, waterfall chart, recent transactions table, upcoming events, allocation bar                              |
| `TransactionsScreen.jsx` | Summary KPI strip, filter chip bar, full transaction table, account/card sidebar cards                              |
| `InvestmentsScreen.jsx`  | Portfolio KPIs, allocation drift, benchmark bars, positions table, dividend calendar, sparkline                     |
| `OnboardingScreen.jsx`   | Setup flow, mode selection cards, household creation form                                                           |
| `data.js`                | Realistic BR demo data shapes — use as the model for component props and API response structures                    |

## Rules

### Before writing any screen

1. Read the corresponding UI kit JSX file end-to-end.
2. Read `Chrome.jsx` for the primitive API (props, composition patterns).
3. Read `styles.css` for layout utility classes (`split-2`, `split-3-1`, `kpi-grid`, `filterbar`, `tx-table`).

### While implementing

- **Match the kit's layout structure.** If the kit uses `split-3-1` (2fr 1fr grid), use the same grid. Do not invent alternative layouts.
- **Match the kit's component composition.** If the kit wraps a value in `<Money>`, use the design-system `<Money>` component — do not hand-format currency strings.
- **Match the kit's copy and labels.** Use the exact PT-BR strings from the kit as the baseline; add them to `i18n/pt-BR.json` via `t(key)`.
- **Match the kit's data shapes.** The kit's `data.js` defines realistic prop shapes. API responses and component props should follow these structures.
- **Use design-system primitives, not raw HTML.** Every `<Card>`, `<Button>`, `<Badge>`, `<Money>`, `<KpiCard>`, `<Eyebrow>`, `<Field>`, `<Icon>`, `<Page>` must come from `@antiality/design-system`.
- **Use CSS classes from `components.css` for layout patterns** (`antiality-kpi-grid`, `antiality-tx-table`, `antiality-filterbar`, `antiality-chip`). Add layout utilities to `components.css` if the kit defines a pattern not yet present (e.g. `split-2`, `split-3-1`).

### What not to do

- Do not invent new layout patterns when the kit already defines one for that screen.
- Do not use raw hex codes — all colors come from `var(--antiality-*)` tokens or Tailwind theme classes.
- Do not bypass `<Money>` for currency display or `<Badge>` for status indicators.
- Do not use Tailwind utility classes for layouts that have a named CSS class in the kit (e.g., use `antiality-kpi-grid` not a bespoke `grid grid-cols-4 gap-4`).

### Screen-to-kit mapping for upcoming tasks

| Task                                       | Kit Screen                                        | Kit File                 |
| ------------------------------------------ | ------------------------------------------------- | ------------------------ |
| TASK-025 (Accounts & Transactions UI)      | Transactions                                      | `TransactionsScreen.jsx` |
| TASK-026 (Budgets, Recurring, Calendar UI) | Dashboard (budget KPI, upcoming events, calendar) | `DashboardScreen.jsx`    |
| TASK-027 (Portfolio UI)                    | Investments                                       | `InvestmentsScreen.jsx`  |
| TASK-028 (Analytics & Dashboards UI)       | Dashboard                                         | `DashboardScreen.jsx`    |
| TASK-029 (Tax UI)                          | Investments (IRPF KPI pattern)                    | `InvestmentsScreen.jsx`  |
| TASK-030 (Import/Export UI)                | Transactions (import/export actions pattern)      | `TransactionsScreen.jsx` |
| TASK-031 (Demo Mode)                       | Onboarding                                        | `OnboardingScreen.jsx`   |
