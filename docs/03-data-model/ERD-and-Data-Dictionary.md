# Entity-Relationship Model and Data Dictionary

The logical model is relational and in third normal form (3NF). The physical
system is static and backend-free; Section 4 explains the serialization
mapping. Entities carry `ENT-xxx` identifiers.

## 1. ER Diagram

<!-- mermaid-svg:start id="erd-3nf" -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/erd-3nf-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/erd-3nf-light.svg">
  <img alt="erd 3nf diagram" src="../assets/diagrams/erd-3nf-light.svg">
</picture>

<details>
<summary>View Mermaid source</summary>

```mermaid
erDiagram
  INSTRUMENT ||--o{ MARKET_QUOTE : "quoted as"
  INSTRUMENT ||--o{ DAILY_PRICE_SERIES : "has"
  INSTRUMENT ||--o{ SIGNAL_EVALUATION : "evaluated by"
  SIGNAL_EVALUATION ||--o{ PRICE_LEVEL : "derives"
  PORTFOLIO_PROFILE ||--o{ HOLDING_POSITION : "contains"
  INSTRUMENT ||--o{ HOLDING_POSITION : "held as"
  HOLDING_POSITION ||--o{ LENDING_CONTRACT : "collateralizes"
  INSTRUMENT {
    string symbol PK
    string name
    string market
  }
  MARKET_QUOTE {
    string symbol FK
    date as_of PK
    double value
    double move_1d_pct
  }
  DAILY_PRICE_SERIES {
    string symbol FK
    date as_of PK
    double adjusted_close
    double ma20
    double ma60
    double ma200
  }
  SIGNAL_EVALUATION {
    string symbol FK
    date as_of PK
    double temperature
    double rsi14
    string zone
  }
  PRICE_LEVEL {
    string symbol FK
    date as_of FK
    string side PK
    int rank PK
    double price
  }
  CHIPS_DAILY {
    date as_of PK
    double foreign_net_billion
    double trust_net_billion
    double dealer_net_billion
    int futures_net_contracts
    double maintenance_pct
  }
  PORTFOLIO_PROFILE {
    string profile_id PK
    string label
  }
  HOLDING_POSITION {
    string position_id PK
    string profile_id FK
    string symbol FK
    double shares
    double average_cost
    double target_weight
  }
  LENDING_CONTRACT {
    string contract_id PK
    string position_id FK
    double loan_amount
    double annual_rate_pct
  }
```
</details>
<!-- mermaid-svg:end -->

## 2. Normalization Proof (1NF to 3NF)

- **1NF**: every attribute is atomic; repeated price levels and series points
  are rows in `PRICE_LEVEL` and `DAILY_PRICE_SERIES`, not lists in a cell.
- **2NF**: composite keys are `(symbol, as_of)` or `(symbol, as_of, side,
  rank)`; non-key attributes depend on the whole key (a quote value depends
  on both instrument and date), eliminating partial dependency. Instrument
  `name` and `market` live only in `INSTRUMENT`.
- **3NF**: no transitive dependency remains: `zone` is stored on
  `SIGNAL_EVALUATION` as a derived classification of that evaluation, while
  instrument facts are reachable only through the `symbol` foreign key;
  portfolio totals are computed, never stored on `HOLDING_POSITION`.

## 3. Data Dictionary

| Entity | Attribute | Type | Nullable | Domain / Constraints | Unit | Source |
| --- | --- | --- | --- | --- | --- | --- |
| ENT-001 Instrument | symbol | string | No | `^[0-9]{4,6}[A-Z]?$` or US ticker | - | Watchlist config |
| ENT-001 Instrument | name | string | No | Non-empty | - | Provider metadata |
| ENT-002 MarketQuote | value | double | Yes | > 0 when present | index / TWD | Yahoo, TWSE official |
| ENT-002 MarketQuote | move_1d_pct | double | Yes | Finite | percent | Computed |
| ENT-003 DailyPriceSeries | adjusted_close | double | No | > 0 | TWD | Yahoo adjusted series |
| ENT-003 DailyPriceSeries | ma20/ma60/ma200 | double | Yes | > 0 when present | TWD | Computed |
| ENT-004 SignalEvaluation | temperature | double | Yes | 0-100 | score | Temperature pipeline |
| ENT-004 SignalEvaluation | rsi14 | double | Yes | 0-100 | score | Wilder RSI(14) |
| ENT-005 PriceLevel | price | double | No | > 0 | TWD | Support/resistance split |
| ENT-006 ChipsDaily | foreign_net_billion | double | Yes | Finite | TWD billion | TWSE/TAIFEX |
| ENT-006 ChipsDaily | maintenance_pct | double | Yes | > 0 when present | percent | Margin statistics |
| ENT-007 PortfolioProfile | label | string | No | Non-empty | - | Local user input |
| ENT-008 HoldingPosition | shares | double | No | >= 0 | shares | Local import (demo on public site) |
| ENT-008 HoldingPosition | average_cost | double | No | >= 0 | TWD | Local import |
| ENT-009 LendingContract | loan_amount | double | No | >= 0 | TWD | Local scenario input |
| ENT-009 LendingContract | annual_rate_pct | double | No | >= 0 | percent/year | Local scenario input |

## 4. Physical Denormalization & Serialization Mapping

There is no database server. For static delivery the 3NF logical model is
deliberately denormalized into one snapshot document: `invest_data.json`
(human-readable, debuggable) and `invest_data.pb` (Protobuf, contract-typed),
both defined by `05-interfaces/invest.proto` (`MarketSnapshot`, `MarketQuote`,
`SignalReport`, `PriceSeriesPoint`, `PriceLevel`, `ChipsSnapshot`,
`HoldingPosition`, `LendingPosition`). Denormalization is safe here because
the snapshot is immutable, single-writer (the pipeline), and regenerated
wholesale; update anomalies cannot occur. Portfolio data never leaves the
browser and is serialized as local JSON validated by
`portfolio-import.schema.json`.
