# Verification & Validation Plan and Requirements Traceability Matrix

Standard: IEEE 1012. Verification cases carry `TC-xxx` identifiers in test
reports; the RTM below maps every requirement to design, decision, contract,
and executable evidence. Test names are quoted verbatim from the repository.

## V&V Activities

1. **Static analysis**: TypeScript strict typecheck, ESLint with TSDoc rules,
   Buf lint, Rust fmt and Clippy with `-D warnings`.
2. **Unit tests**: Vitest over domain pure functions (calculations, search,
   quick lookup, repository fallback, contract round-trip).
3. **Equivalence tests**: Cargo parity fixtures generated from real payloads,
   tolerances <= 1e-4 (floats) and <= 0.01 (money).
4. **Contract tests**: JSON Schema validation of a real generated
   `invest_data.json` and the demo portfolio snapshot; OpenAPI YAML parse.
5. **Build and browser smoke**: dual-target build, Pages HTTP 200 checks,
   390 px device inspection for clipping, overlap, and touch targets.
6. **Privacy scan**: deploy repository scanned for holdings, amounts,
   account identifiers, and token patterns before acceptance.

## Pass Criteria

All typecheck, lint, Vitest, Cargo, and build steps green in CI; contract
tests pass against generated artifacts; privacy scan empty; stale-data
guards verified. Any failure blocks deployment acceptance.

## Requirements Traceability Matrix

| Requirement | SDD Module | ADR | Contract / Artifact | Executable Evidence |
| --- | --- | --- | --- | --- |
| FR-001 | ARCH-002 | ADR-0001 | build scripts | build:singlefile / build:pages artifacts |
| FR-002 | ARCH-009 | ADR-0005 | packages/domain | classifies semantic tones at thresholds |
| FR-003 | ARCH-003 | ADR-0005 | design-system PriceLadder | 390 px device inspection |
| FR-004 | ARCH-008 | ADR-0005 | design-system LineChart | device interaction test |
| FR-005 | ARCH-008 | ADR-0005 | packages/domain | computes a normal range; normalizes reversed selection order; handles the same day; guards invalid and zero start prices |
| FR-006 | ARCH-009 | ADR-0003 | packages/domain | calculates maintenance ratio; computes staged-entry weighted average cost; composes temperature and batch plans |
| FR-007 | ARCH-003 | ADR-0006 | packages/domain quickLookup | classifies Taiwan stocks and bond/active ETFs; classifies US tickers, hyphenated symbols, and indexes; splits combinations, deduplicates, and caps at five |
| FR-008 | ARCH-004 | ADR-0004 | packages/domain repository | validates imported snapshots; falls back to memory when storage is unavailable |
| FR-009 | ARCH-006 | ADR-0002 | Python pipeline + dashboard | stale-label fixture inspection |
| FR-010 | ARCH-003 | ADR-0006 | packages/domain search | matches ticker shorthand and Chinese names; matches market and cross-tab section targets |
| NFR-001 | ARCH-002 | ADR-0001 | singlefile build | external-reference scan |
| NFR-002 | ARCH-003 | ADR-0005 | design-system tokens | measured contrast ratios |
| NFR-003 | ARCH-003 | ADR-0005 | design-system | 390 px device inspection |
| NFR-004 | ARCH-007 | ADR-0002 | domain contract adapter | round-trips dashboard JSON through binary protobuf |
| NFR-005 | ARCH-009 | ADR-0003 | crates/invest-core | indicator_and_temperature_parity; portfolio_and_maintenance_parity |
| NFR-006 | ARCH-007 | ADR-0002 | docs/benchmarks.md | scripts/benchmark-contract.mjs |
| SEC-001 | ARCH-001 | ADR-0004 | deploy repository | privacy scan |
| SEC-002 | ARCH-004 | ADR-0004 | portfolio app | reports blocked localStorage without throwing |
| SEC-003 | ARCH-003 | ADR-0006 | packages/domain quickLookup | builds an anonymized portfolio prompt with weights only |
| SEC-004 | ARCH-003 | ADR-0006 | QuickLookupDialog | code inspection |
| SEC-005 | ARCH-001 | ADR-0004 | both repositories | secret-pattern scan |


## Human-Centered and Accessibility Closure (Phase B)

| Requirement | Source Document | Design Evidence | Executable / Measured Evidence |
| --- | --- | --- | --- |
| UX-001 | 08-user-research | Stale labels, alert suppression | FR-009 fixture inspection |
| UX-002 | 08-user-research | Tap-tap measure mode | FR-005 unit tests |
| UX-003 | 08-user-research | QuickLookupDialog | quickLookup.test.ts |
| UX-004 | 08-user-research | Local-only portfolio | SEC-002/SEC-003 tests |
| UX-005 | 09-information-architecture | Bottom thumb nav >= 44 px | Device inspection |
| A11Y-001 | 12-accessibility | WCAG 2.2 AA contrast | Measured ratios 4.96-16.80 |
| A11Y-002 | 12-accessibility | 2.5.7 drag alternative | Tap-tap measure device test |
| A11Y-003 | 12-accessibility | 2.5.8 target size | Measured >= 44x44 px |
| A11Y-004 | 12-accessibility | 3.3.7 redundant entry | Recent lookups <= 5 |
| A11Y-005 | 13-usability | Participant protocol | Pending External Cohort |


## Rust Parity Status: Verified Reference & Parity Core

Production schedule remains on Python for dynamic watchlist agility; WASM
build retained as optional client-side acceleration. Parity fixtures cover
006208.TW, 0050.TW, 0056.TW, 2330.TW, and an 80-session short-history
boundary series within <= 1e-4 (floats) and <= 0.01 (money).

## Watchlist Configuration

Edit `config/watchlist.json` (symbol, name, market tw/us, asset_type
etf/stock, optional thresholds) and rerun the pipeline; no Python or
frontend code changes are required to add, remove, or replace symbols.
