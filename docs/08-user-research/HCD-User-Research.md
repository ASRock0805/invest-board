# Human-Centered Design and User Research

Standards: ISO 9241-210; Design Thinking (Empathize, Define, Ideate,
Prototype, Test). Status: **Domain-Driven HCD Baseline**. Personas and
journeys below are anonymized design baselines derived from domain analysis
and observed usage constraints, not from a fabricated survey. External
participant research is **Protocol / Pending External Cohort** (see
13-usability).

## Context of Use

| Context | Device | Constraints | Design response |
| --- | --- | --- | --- |
| Commute glance | Mobile 390 px PWA | One hand, glare, interruptions | 85 px two-line header, bottom thumb nav, 2x2 KPI |
| Deep analysis | Desktop browser | Keyboard, mouse drag | Ctrl/Cmd+K lookup, drag range selection, multi-column grid |
| Offline sandbox | Singlefile HTML | No network, storage may be blocked | Embedded data, memory-fallback repository |

## Personas (Anonymized)

- **P1 Shift-worker analyst**: checks valuation before/after shifts; needs
  10-second situational awareness and stale-data honesty.
- **P2 Portfolio maintainer**: imports local JSON, checks concentration and
  maintenance ratio; privacy is non-negotiable.
- **P3 Public visitor**: explores the anonymized demo; must never mistake
  demo data for real holdings.

## Empathy Map (P1)

- **Sees**: red/green moves, temperature, alerts. **Hears**: market noise.
- **Thinks**: "Is this cheap enough to stage in?" **Feels**: FOMO vs. risk.
- **Pain**: stale quotes presented as live; dense tables on mobile.
- **Gain**: one-glance temperature plus explicit data dates.

## POV and How-Might-We

POV: A shift-worker analyst needs trustworthy, date-labeled valuation at a
glance because decisions are made in short windows with real money at stake.

- HMW make staleness impossible to miss? (UX-001)
- HMW measure any range return with one hand? (UX-002)
- HMW look up off-watchlist tickers without a backend? (UX-003)
- HMW keep portfolio tooling rich yet fully private? (UX-004)

## Journey 1: Daily Market Review

Open PWA -> 2x2 KPI (10 s) -> ETF temperature and ladder (1 min) -> chart
range measurement -> staged-entry calculator (3 min) -> copy AI prompt.

## Journey 2: Portfolio Check

Open portfolio -> import local JSON -> weight drift -> maintenance stress ->
anonymized health-check prompt -> export snapshot.

## Design Requirements

| ID | Requirement |
| --- | --- |
| UX-001 | Stale series SHALL be labeled with actual dates and never trigger alerts. |
| UX-002 | Range return SHALL be measurable by tap-tap without dragging. |
| UX-003 | Arbitrary tickers SHALL resolve to external links and prompts client-side. |
| UX-004 | Portfolio data SHALL remain local; prompts carry weights only. |
| UX-005 | Primary navigation SHALL be reachable by thumb with >= 44 px targets. |
