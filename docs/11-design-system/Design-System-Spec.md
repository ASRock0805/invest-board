# Design System Specification

Machine-readable tokens: `11-design-system/design.tokens.json`
(W3C Design Tokens Community Group format: `$value`, `$type`,
`$description`), mirroring `styles.css` values exactly, including `oklch()`
light/dark semantic colors, font stack, 8 pt spacing, radii, touch-target
and header sizes, and shadows.

## Atomic Design Inventory

| Level | Components |
| --- | --- |
| Atoms | Buttons, chips, badges, inputs, sliders, icons, meter (sr-only) |
| Molecules | KPI card, subscore row, ladder row, search result row, token link row |
| Organisms | CompactHeader, PriceLadder, LineChart, QuickLookupDialog, calculators, bottom nav |
| Templates | Dashboard tab shell, portfolio tab shell, dialog shell |
| Pages | Overview, Ladder, Cross-market, Scenarios, Allocation, P&L, Risk, Rebalance |

## State Rules

- Every interactive element defines default, hover, focus-visible, active,
  and disabled states; focus rings use the accent token.
- Taiwan semantics: gain red / loss green always paired with arrows and
  signed numbers (redundant encoding).
- `prefers-reduced-motion` disables non-essential transitions.
- Critical layout uses dedicated CSS classes; arbitrary utilities that may
  not be generated across packages are prohibited for structural layout.
