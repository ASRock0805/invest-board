# Invest Board

Live Taiwan ETF and cross-market investment dashboard featuring interactive
range-return charts, valuation thermometers, scenario calculators, and an
anonymized portfolio demo.

- **Live Dashboard**: https://asrock0805.github.io/invest-board/
- **Anonymized Portfolio Demo**: https://asrock0805.github.io/invest-board/portfolio/

## Highlights

- Valuation thermometers, single-row price ladders, and cross-market panels
  for Taiwan ETFs, the TWSE index, US indexes, ADR, VIX, and chips data.
- Native SVG charts with single-point lookup, drag selection, two-finger
  pinch, and one-hand measure mode for range returns.
- Scenario calculators for staged entries and margin-maintenance stress.
- Smart quick lookup for arbitrary Taiwan/US tickers with external quote
  links and one-click AI prompt generation.
- Installable PWA with Protobuf data delivery and JSON fallback.

## Technology

Preact, Signals, TypeScript, Tailwind CSS v4, Vite, Protobuf, and a Rust/WASM
calculation core, built from the private `invest-suite` monorepo and published
here as static assets. This repository is a deployment artifact; please do not
edit generated files by hand.

## Academic & Engineering Documentation Suite

| # | Document | Standard |
| --- | --- | --- |
| 01 | [Requirements (SRS)](docs/01-requirements/SRS.md) | ISO/IEC/IEEE 29148, EARS, RFC 2119 |
| 02 | [Architecture (SDD)](docs/02-architecture/SDD.md) | IEEE 1016, C4 Model |
| 03 | [Data Model (ERD)](docs/03-data-model/ERD-and-Data-Dictionary.md) | Relational theory, 3NF |
| 04 | [Behavior (UML)](docs/04-behavior/UML-Dynamic-Models.md) | OMG UML 2.5 |
| 05 | [Interfaces](docs/05-interfaces/INTERFACE-SPEC.md) | OpenAPI 3.1, JSON Schema 2020-12 |
| 05a | [OpenAPI Contract](docs/05-interfaces/openapi.yaml) | OpenAPI 3.1.0 |
| 05b | [Protobuf Contract](docs/05-interfaces/invest.proto) | Proto3, invest.v1 |
| 06 | [Verification & RTM](docs/06-verification/VV-Plan-and-RTM.md) | IEEE 1012 |
| 07 | [ADRs](docs/07-adrs/ADR-0001-dual-target-monorepo.md) | Scientific-method decisions |
| 08 | [HCD User Research](docs/08-user-research/HCD-User-Research.md) | ISO 9241-210 |
| 09 | [Information Architecture](docs/09-information-architecture/IA-and-Task-Flows.md) | IA, cognitive psychology |
| 10 | [Interaction Design](docs/10-interaction-design/Interaction-Specs.md) | IxD specifications |
| 11 | [Design System](docs/11-design-system/Design-System-Spec.md) | Atomic Design |
| 11a | [Design Tokens](docs/11-design-system/design.tokens.json) | W3C DTCG |
| 12 | [Accessibility Conformance](docs/12-accessibility/Accessibility-Conformance-Report.md) | WCAG 2.2 AA, Taiwan MODA |
| 13 | [Usability Evaluation](docs/13-usability/Usability-Evaluation-Report.md) | ISO 9241-11 |

## Privacy Notice

This public site contains only public market data and an anonymized demo
portfolio. Personal calculator inputs and any portfolio JSON you import are
stored solely in your browser `localStorage` and are never uploaded.

## Financial Disclaimer

For informational purposes only; not financial advice. Market data may be
delayed; verify figures with your broker before trading.

## License

[MIT](LICENSE) (c) 2026 Starke Wang (ASRock0805)


## Rust Parity Status: Verified Reference & Parity Core

Production schedule remains on Python for dynamic watchlist agility; WASM
build retained as optional client-side acceleration. Parity fixtures cover
006208.TW, 0050.TW, 0056.TW, 2330.TW, and an 80-session short-history
boundary series within <= 1e-4 (floats) and <= 0.01 (money).

## Watchlist Configuration

Edit `config/watchlist.json` (symbol, name, market tw/us, asset_type
etf/stock, optional thresholds) and rerun the pipeline; no Python or
frontend code changes are required to add, remove, or replace symbols.
