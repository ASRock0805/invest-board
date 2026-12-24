# Usability Evaluation Report and Protocol

Standard: ISO 9241-11 (effectiveness, efficiency, satisfaction).

## Section A: Verified Automated & Heuristic Baseline Metrics

Real measured values only; no participant data.

| Metric | Measured value | Source |
| --- | --- | --- |
| Mobile header height | 85 px (two lines) | 390 px device inspection |
| Protobuf parse | 0.401 ms average | docs/benchmarks.md, 200 runs |
| JSON parse | 0.464 ms average | docs/benchmarks.md |
| Tap-tap range measurement | 3 taps (measure on, point 1, point 2) | Interaction spec |
| Quick lookup to copy | 2 actions (type, tap copy) | Device test |
| Touch targets | >= 44x44 px | Device inspection |
| Contrast (worst text pair) | 4.96:1 | Measured tokens |

## Section B: Empirical Participant Trial Protocol & Recording Sheet

**Status: Protocol / Pending External Cohort.** No participant records
exist yet; none are fabricated here.

### Tasks

- T1: Report today's temperature zone for a named ETF.
- T2: Measure the range return between two chart points one-handed.
- T3: Find the first support price and staged-entry average cost.
- T4: Look up an off-watchlist ticker and copy the AI prompt.
- T5: Import demo portfolio JSON and report the largest weight.

### Variables

- Independent: device class (390 px mobile vs desktop), task order
  (counterbalanced), theme (light/dark).
- Dependent: Effectiveness (completion rate, error count), Efficiency
  (task time, action count), Satisfaction (SUS), workload (NASA-TLX).

### Recording Sheet (per participant, anonymized ID only)

| Field | Entry |
| --- | --- |
| Participant ID | P-___ |
| Device / theme | |
| T1-T5 completion (Y/N), errors, seconds, actions | |
| SUS score (0-100) | |
| NASA-TLX subscales | |
| Notes | |

Analysis plan: report medians and completion proportions with Wilson
intervals; no inferential claim below n=15 per device class.
