# Interaction Design Specifications

## Wireframes (Low Fidelity)

Mobile 390 px:

```
[Title        search theme refresh]   <- 85 px two-line header
[status: postmarket date | TW/US   ]
[KPI][KPI]  [KPI][KPI]                <- 2x2 grid
[ETF card: temp bar, chart, ladder]
[Overview Ladder Cross Scenarios]     <- bottom thumb nav, safe-area
```

Desktop >= 1024 px:

```
[Title  search (Ctrl/Cmd+K)  theme refresh]
[KPI][KPI][KPI][KPI]
[ETF cards grid] [Ladder + chart]
[Cross-market]   [Scenario calculators]
```

## Responsive Rules

- Breakpoint 768 px: search panel persistent on desktop, dialog on demand.
- Container queries drive KPI density inside cards, not viewport alone.
- Safe-area insets pad header and bottom navigation on notched devices.

## Micro-Interaction Matrix

| Component | Trigger | Feedback latency | State change | Error / boundary degradation |
| --- | --- | --- | --- | --- |
| Two-line header (85 px) | Scroll / tap icons | Immediate | Search dialog opens, input focused | Offline singlefile hides cross-site links |
| Price ladder row | Render | Immediate | Scale bar shows relative distance | Missing levels render as no-data, never zero |
| Chart single-point | Tap / scrub / hover | < 16 ms snap | Crosshair + fixed readout | Pointer leave keeps last point with clear action |
| Chart pinch | Two-finger touch, `{ passive: false }` | Immediate preventDefault | Range locked via isPinchingRef | One finger lifts first: lock retained, no flicker |
| Measure button | Tap-tap two points | Immediate | Range return readout | Same-day selection returns 0.00% flat |
| Staged-entry calculator | Input / preset chips | Immediate recompute | Weighted average cost updates | Missing supports reuse last support, labeled by price |
| Maintenance calculator | Slider / inputs | Immediate | Bullet chart, 130%/160% lines | Zero loan shows safe state, no division by zero |
| Quick-lookup dialog | Search icon / Ctrl+Cmd+K | Dialog opens, autofocus | Tokens, links, prompt update live | Clipboard blocked: manual-copy area appears |
