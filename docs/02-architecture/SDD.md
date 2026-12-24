# Software Design Description

Standards: IEEE 1016 viewpoints; C4 Model levels 1-4. Components carry
`ARCH-xxx` identifiers.

## C4 Level 1: System Context (ARCH-001)

<!-- mermaid-svg:start id="sdd-c4-context" -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/sdd-c4-context-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/sdd-c4-context-light.svg">
  <img alt="sdd c4 context diagram" src="../assets/diagrams/sdd-c4-context-light.svg">
</picture>

<details>
<summary>View Mermaid source</summary>

```mermaid
flowchart LR
  USER["Owner-analyst / public visitor"] --> SYS[Invest Suite static sites]
  PIPE[Python data pipeline] --> SYS
  SYS --> EXT["Yahoo / TradingView external quote pages"]
  SYS --> AI[Private AI assistant chat via copied prompt]
```
</details>
<!-- mermaid-svg:end -->

## C4 Level 2: Container Diagram (ARCH-002)

<!-- mermaid-svg:start id="sdd-c4-container" -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/sdd-c4-container-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/sdd-c4-container-light.svg">
  <img alt="sdd c4 container diagram" src="../assets/diagrams/sdd-c4-container-light.svg">
</picture>

<details>
<summary>View Mermaid source</summary>

```mermaid
flowchart TB
  subgraph Pages[GitHub Pages PWA]
    DASH[Dashboard app]
    DEMO[Portfolio demo app]
    DATA["data/invest_data.pb + .json"]
  end
  subgraph Offline[Singlefile builds]
    SFD[Dashboard singlefile]
    SFP[Portfolio singlefile]
  end
  DOMAIN["packages/domain"]
  DS["packages/design-system"]
  RUST["crates/invest-core Rust/WASM"]
  DASH --> DOMAIN
  DEMO --> DOMAIN
  DASH --> DS
  DEMO --> DS
  DASH --> DATA
  RUST -. parity verified .-> DOMAIN
```
</details>
<!-- mermaid-svg:end -->

## C4 Level 3: Component Diagram (ARCH-003)

<!-- mermaid-svg:start id="sdd-c4-component" -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/sdd-c4-component-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/sdd-c4-component-light.svg">
  <img alt="sdd c4 component diagram" src="../assets/diagrams/sdd-c4-component-light.svg">
</picture>

<details>
<summary>View Mermaid source</summary>

```mermaid
flowchart LR
  subgraph domain["packages/domain"]
    CALC[Pure calculations]
    ADAPT["Adapters: Yahoo/TWSE/TAIFEX/FRED, normalizeInvestData"]
    STRAT["Strategies: threshold alerts, staged entry"]
    REPO["Repositories: LocalStorage / MemoryFallback / FileIO"]
    CONTRACT[Protobuf contract adapter]
    QUICK[quickLookup parser and prompt builder]
  end
  subgraph ds["packages/design-system"]
    CHART["LineChart with scrub/pinch/measure"]
    LADDER[PriceLadder]
    DIALOG[QuickLookupDialog]
    HEADER[CompactHeader]
  end
  CHART --> CALC
  DIALOG --> QUICK
  HEADER --> DIALOG
```
</details>
<!-- mermaid-svg:end -->

## IEEE 1016 Viewpoints

- **Context (ARCH-001)**: static sites, pipeline, external quote pages.
- **Composition (ARCH-002/003)**: monorepo apps, domain, design system, Rust crate.
- **Logical (ARCH-004)**: multi-paradigm split below.
- **Dependency (ARCH-005)**: apps depend on domain and design-system; domain
  depends on nothing internal except generated Protobuf types; Rust depends
  only on the shared `.proto` contract.
- **Information (ARCH-006)**: see ERD and data dictionary (ENT-xxx).
- **Interface (ARCH-007)**: see IFC-xxx contracts in 05-interfaces.
- **Interaction (ARCH-008)**: see UML dynamic models.
- **Algorithm (ARCH-009)**: Wilder RSI(14), MA20/60/200, Bollinger %B,
  252-day drawdown/percentile, 20-day annualized volatility, weighted
  temperature, support/resistance split, maintenance ratio.

## C4 Level 4: Paradigms and Patterns (ARCH-004)

- **Structured**: Python pipeline stages (fetch, normalize, publish).
- **Functional**: pure functions in domain (temperature pipeline, range
  return, weighted average cost, quick-lookup parsing) with no side effects.
- **Object-oriented**: `DataProvider`, `CachedDataProvider`,
  `PortfolioPosition` with `#private` fields.
- **Patterns**: Adapter (provider and contract normalization), Strategy
  (alerts, staged entry), Repository (storage abstraction with sandbox
  fallback), Signals (fine-grained reactive state), Command
  (`CopyPromptCommand`).
