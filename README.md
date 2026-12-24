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

## Engineering Documentation

The source monorepo maintains full IEEE / ISO / WCAG specification
documents (requirements, architecture, data model, UML, interface contracts,
verification traceability, human-centered design, and accessibility
conformance).

## Privacy Notice

This public site contains only public market data and an anonymized demo
portfolio. Personal calculator inputs and any portfolio JSON you import are
stored solely in your browser `localStorage` and are never uploaded.

## Financial Disclaimer

For informational purposes only; not financial advice. Market data may be
delayed; verify figures with your broker before trading.

## License

[MIT](LICENSE) (c) 2026 Starke Wang (ASRock0805)
