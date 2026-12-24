# Software Requirements Specification

Standard: ISO/IEC/IEEE 29148 (structure after IEEE 830). Requirement syntax:
EARS (Easy Approach to Requirements Syntax) with RFC 2119 keywords
SHALL / SHOULD / MAY.

## 1. Scope

Invest Suite is a static, backend-free analytics system for Taiwan ETFs and
cross-market indicators. It renders valuation, price-level, chart, scenario,
quick-lookup, and anonymized portfolio functions from a periodically
published market snapshot. It does not execute trades and provides no
financial advice.

## 2. System Context

A Python data pipeline publishes `invest_data.json` and `invest_data.pb` to
GitHub Pages and embeds JSON into offline singlefile builds. Browsers are the
only runtime; there is no application server, database server, or user
account system.

## 3. User Classes

- **Owner-analyst**: reviews valuation and scenarios; imports local portfolio
  JSON; copies AI prompts into a private assistant chat.
- **Public visitor**: views public market data and the anonymized demo only.

## 4. Operating Environment

- Mobile PWA at 390 px viewport width (iOS Safari, Android Chrome).
- Desktop browsers (keyboard shortcuts, mouse drag selection).
- Sandboxed offline singlefile HTML (no network, possibly no localStorage).

## 5. Functional Requirements

| ID | Requirement (EARS + RFC 2119) | Verification Method | Acceptance Criteria |
| --- | --- | --- | --- |
| FR-001 | When a release is built, the system SHALL produce both a zero-CDN singlefile build and a GitHub Pages PWA build from the same source. | Build artifacts inspected; external reference count equals 0. | Both targets build; singlefile opens offline. |
| FR-002 | When market data is rendered, the system SHALL display a valuation temperature with semantic subscores for each tracked ETF. | UI inspection against payload; unit test 'classifies semantic tones at thresholds'. | Temperature and subscores match payload values. |
| FR-003 | When a price ladder is rendered, the system SHALL show support and resistance levels as single rows with distance scale bars. | 390 px device inspection. | No row wrapping; scale bar width and height > 0. |
| FR-004 | When the user taps, scrubs, or hovers a chart, the system SHALL snap to the nearest trading day and show date, adjusted price, and daily change. | Device and desktop interaction test. | Readout matches series values. |
| FR-005 | When the user pinches with two fingers, drags with a mouse, or uses measure mode, the system SHALL compute the range return between two trading days. | Unit tests 'computes a normal range', 'normalizes reversed selection order'. | Return percent equals (end/start - 1) x 100. |
| FR-006 | When scenario inputs change, the system SHALL recompute staged-entry weighted average cost and maintenance-ratio stress results immediately. | Unit tests 'computes staged-entry weighted average cost', 'calculates maintenance ratio'. | Outputs match closed-form formulas. |
| FR-007 | When the user enters an arbitrary ticker or combination in quick lookup, the system SHALL classify Taiwan, US, and keyword tokens and offer external quote links plus a copyable AI prompt. | Unit tests in quickLookup.test.ts. | 2330, 00679B, NVDA, and combinations resolve correctly. |
| FR-008 | When portfolio JSON is imported, the system SHALL validate the schema before applying it and SHALL support export of the current snapshot. | Unit test 'validates imported snapshots'. | Invalid JSON is rejected without state loss. |
| FR-009 | When a series observation date lags the market date, the system SHALL label it stale and SHALL NOT trigger alerts from stale values. | Payload fixture inspection. | Stale label present; no alert fired. |
| FR-010 | When the user searches, the system SHALL offer in-site destinations and cross-tab navigation before external lookup. | Unit tests 'matches ticker shorthand and Chinese names'. | Selecting a result navigates to the correct tab. |

## 6. Non-Functional Requirements

| ID | Requirement (EARS + RFC 2119) | Verification Method | Acceptance Criteria |
| --- | --- | --- | --- |
| NFR-001 | The singlefile dashboard SHALL contain zero external CDN references. | Static scan of built HTML. | External src/href count equals 0. |
| NFR-002 | Text and badge contrast in both themes SHALL meet WCAG 2.2 AA (>= 4.5:1). | Measured contrast ratios recorded in design-system doc. | All measured pairs >= 4.5:1. |
| NFR-003 | Interactive targets SHALL be at least 44x44 px at 390 px viewport width. | Device inspection. | No clipped or overlapping controls. |
| NFR-004 | Protobuf decoding SHALL fall back to JSON on any failure without user intervention. | Unit test 'round-trips dashboard JSON through binary protobuf' plus code inspection. | Fallback path renders identical data. |
| NFR-005 | Rust calculations SHALL match Python fixtures within <= 1e-4 (floats) and <= 0.01 (money). | Cargo parity tests indicator_and_temperature_parity, portfolio_and_maintenance_parity. | All parity assertions pass. |
| NFR-006 | The Pages payload SHOULD prefer Protobuf (21,727 raw bytes measured) over JSON (42,241 raw bytes) while retaining JSON fallback. | docs/benchmarks.md measured evidence. | Benchmark table reproducible via scripts/benchmark-contract.mjs. |

## 7. Security & Privacy Requirements

| ID | Requirement (EARS + RFC 2119) | Verification Method | Acceptance Criteria |
| --- | --- | --- | --- |
| SEC-001 | The public site SHALL contain only public market data and an anonymized demo portfolio. | Privacy scan of deploy repository. | No holdings, amounts, or account identifiers found. |
| SEC-002 | Portfolio import/export and calculator inputs SHALL remain in browser storage and SHALL NOT be uploaded. | Code inspection; no network calls in portfolio app. | No outbound request carries portfolio data. |
| SEC-003 | Quick-lookup portfolio prompts SHALL include symbols and weight percentages only, never amounts or share counts. | Unit test 'builds an anonymized portfolio prompt with weights only'. | Prompt contains no currency or share figures. |
| SEC-004 | External links SHALL use target=_blank with rel=noopener noreferrer. | Code inspection of QuickLookupDialog. | All external anchors carry both attributes. |
| SEC-005 | Secrets SHALL NOT appear in code, commits, documentation, or git configuration. | Repository scan. | No token patterns found. |

