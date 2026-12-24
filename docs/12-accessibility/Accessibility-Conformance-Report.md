# Accessibility Conformance Report (VPAT / ACR Style)

Standards: W3C WCAG 2.2 Level A and AA; Taiwan Ministry of Digital Affairs
(MODA) Guidelines for Web Accessibility. Evidence is automated and
heuristic; full manual screen-reader testing (VoiceOver / NVDA) is
**Pending External Cohort** and marked where relevant.

Measured contrast: light text 15.66, muted 9.42, accent button 4.96; dark
text 16.80, muted 10.41, accent button 8.90; gain/loss text 6.57-7.64.
All exceed WCAG AA 4.5:1.

| Criterion | Level | Conformance | Evidence |
| --- | --- | --- | --- |
| 1.1.1 Non-text Content | A | Supports | SVG charts carry text readouts; icons labeled |
| 1.3.1 Info and Relationships | A | Supports | Semantic header/nav/main/section/article, headings |
| 1.4.1 Use of Color | A | Supports | Arrows and signed numbers redundantly encode red/green |
| 1.4.3 Contrast (Minimum) | AA | Supports | Measured ratios above, both themes |
| 1.4.11 Non-text Contrast | AA | Supports | Scale bars and markers use high-contrast tokens |
| 2.1.1 Keyboard | A | Supports | Tabs 1-4, Ctrl/Cmd+K, Esc closes dialogs |
| 2.4.7 Focus Visible | AA | Supports | Focus-visible accent rings |
| 2.4.11 Focus Not Obscured (2.2) | AA | Partially Supports | Dialogs are modal and centered; manual SR pass pending |
| 2.5.7 Dragging Movements (2.2) | AA | Supports | Tap-tap measure mode replaces drag for range return |
| 2.5.8 Target Size Minimum (2.2) | AA | Supports | Measured targets >= 44x44 px (exceeds 24 px minimum) |
| 3.3.7 Redundant Entry (2.2) | A | Supports | Recent lookups and presets avoid re-entry |
| 4.1.2 Name, Role, Value | A | Partially Supports | Native meter kept sr-only; aria-live readouts; SR pass pending |
| 2.3.3 Animation from Interactions | AAA | Not Applicable | AA scope; reduced-motion honored regardless |

## MODA Mapping

| MODA principle | WCAG basis | Status |
| --- | --- | --- |
| Perceivable | 1.x | Supports per table |
| Operable | 2.x | Supports; 2.4.11 manual verification pending |
| Understandable | 3.x | Supports |
| Robust | 4.x | Partially Supports pending screen-reader cohort |

Honest limitation: no claim is made for VoiceOver/NVDA task completion until
the external cohort protocol in 13-usability is executed.
