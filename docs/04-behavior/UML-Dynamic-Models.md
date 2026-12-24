# UML Dynamic Models

Notation: OMG UML 2.5 semantics rendered in Mermaid. Guards in the state
machine are mutually exclusive and jointly exhaustive (MECE).

## 1. Daily Data Pipeline (Sequence)

```mermaid
sequenceDiagram
  participant Pipe as Python pipeline (fin-data)
  participant JSON as invest_data.json
  participant PB as invest_data.pb
  participant Pages as GitHub Pages
  participant App as Dashboard app
  Pipe->>JSON: publish snapshot with per-series as_of dates
  Pipe->>PB: encode via Protobuf contract
  Pipe->>Pages: deploy site + data (chore(deploy) commit)
  App->>Pages: GET /data/invest_data.pb
  alt Protobuf decode succeeds
    Pages-->>App: binary snapshot
  else decode or fetch fails
    App->>Pages: GET /data/invest_data.json
    Pages-->>App: JSON snapshot (fallback)
  end
  App->>App: label stale series, suppress stale alerts
```

## 2. Interactive Chart State Machine

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> SinglePointScrub: pointer down / hover [touches = 1]
  SinglePointScrub --> Idle: pointer up [measure mode off]
  Idle --> MeasureSelectingP1: measure mode on, tap point 1
  MeasureSelectingP1 --> RangeLocked: tap point 2
  Idle --> PinchActive: touchstart [touches = 2] / gesturestart
  SinglePointScrub --> PinchActive: second finger down [touches = 2]
  PinchActive --> RangeLocked: touchend [isPinchingRef released after lock]
  RangeLocked --> Idle: clear button / tap empty area
  RangeLocked --> SinglePointScrub: new single tap [measure mode off]
  note right of PinchActive
    Non-passive listeners call preventDefault
    to block iOS Safari page zoom.
    isPinchingRef prevents flicker back to
    single-point when one finger lifts first.
  end note
```

## 3. Quick Lookup Activity Model

```mermaid
flowchart TD
  A[Raw input] --> B[Split on space, comma, plus, slash, vs]
  B --> C{Deduplicate, cap 5 tokens}
  C --> D{Classify token}
  D -->|4-6 digits or digits+letter| TW[Taiwan: Yahoo TW quote + TradingView search]
  D -->|1-5 letters, hyphen, caret index| US[US: Yahoo Finance + TradingView symbol]
  D -->|Chinese or other| KW[Keyword: Yahoo TW site search]
  TW --> E[Render external links]
  US --> E
  KW --> E
  E --> F{Tokens >= 2}
  F -->|yes| G[Comparison prompt]
  F -->|no| H[Single deep-dive prompt]
  G --> I{Include portfolio}
  H --> I
  I -->|yes| J[Append anonymized weights: symbol + percent only]
  I -->|no| K[Copy prompt via CopyPromptCommand]
  J --> K
  K -->|clipboard blocked| L[Manual-copy fallback area]
```

## 4. Portfolio Import / Export (Sequence)

```mermaid
sequenceDiagram
  participant User
  participant App as Portfolio app
  participant Repo as Repository abstraction
  participant LS as LocalStorageRepo
  participant Mem as MemoryFallbackRepo
  User->>App: import JSON file or paste
  App->>App: validate against portfolio-import schema
  alt invalid
    App-->>User: reject, keep current state
  else valid
    App->>Repo: save snapshot
    Repo->>LS: setItem
    alt storage blocked (sandbox)
      LS-->>Repo: throws / unavailable
      Repo->>Mem: keep in-memory copy
    end
    App-->>User: render imported positions
  end
  User->>App: export
  App-->>User: download snapshot JSON
```
