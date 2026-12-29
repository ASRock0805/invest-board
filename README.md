# Invest Board

![Preact TypeScript](https://img.shields.io/badge/Preact-TypeScript-0F4C81?style=flat-square&labelColor=24292F) ![PWA Protobuf](https://img.shields.io/badge/PWA-Protobuf-0F766E?style=flat-square&labelColor=24292F) [![Live Dashboard](https://img.shields.io/badge/Live-Dashboard-9A3412?style=flat-square&labelColor=24292F)](https://asrock0805.github.io/invest-board/) ![License MIT](https://img.shields.io/badge/License-MIT-15803D?style=flat-square&labelColor=24292F)

Live Taiwan ETF and cross-market investment dashboard featuring interactive
range-return charts, valuation thermometers, scenario calculators, and an
anonymized portfolio demo.

- **Live Dashboard**: https://asrock0805.github.io/invest-board/
- **Anonymized Portfolio Demo**: https://asrock0805.github.io/invest-board/portfolio/

<table>
<tr>
<td><img src="screenshot-wide.png" width="640" alt="Invest Board dashboard, wide layout"></td>
<td><img src="screenshot-narrow.png" width="200" alt="Invest Board dashboard, narrow layout"></td>
</tr>
</table>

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

## Documentation

The full source code, architecture documents (SRS, SDD with C4 models,
ERD, UML behavior models, interface contracts, ADRs, design system,
accessibility conformance, and verification traceability), and test
suites live in the private `invest-suite` development monorepo. This
repository publishes only the built static site, public market-data
snapshots, and this README; documentation links are therefore not
mirrored here.

## Privacy Notice

This public site contains only public market data and an anonymized demo
portfolio. Personal calculator inputs and any portfolio JSON you import are
stored solely in your browser `localStorage` and are never uploaded.

## Financial Disclaimer

For informational purposes only; not financial advice. Market data may be
delayed; verify figures with your broker before trading.

## Rust Parity Status: Verified Reference & Parity Core

Production schedule remains on Python for dynamic watchlist agility; WASM
build retained as optional client-side acceleration. Parity fixtures cover
006208.TW, 0050.TW, 0056.TW, 2330.TW, and an 80-session short-history
boundary series within <= 1e-4 (floats) and <= 0.01 (money).

## Watchlist Configuration

Edit `config/watchlist.json` (symbol, name, market tw/us, asset_type
etf/stock, optional thresholds) and rerun the pipeline; no Python or
frontend code changes are required to add, remove, or replace symbols.

## License

[MIT](LICENSE) (c) 2026 Starke Wang (ASRock0805)
