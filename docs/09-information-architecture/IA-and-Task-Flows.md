# Information Architecture and Task Flows

## Sitemap

<!-- mermaid-svg:start id="ia-sitemap" -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/ia-sitemap-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/ia-sitemap-light.svg">
  <img alt="ia sitemap diagram" src="../assets/diagrams/ia-sitemap-light.svg">
</picture>

<details>
<summary>View Mermaid source</summary>

```mermaid
flowchart TB
  subgraph Dashboard
    OV[Overview] --> LAD[Ladder]
    OV --> CROSS[Cross-market and chips]
    OV --> SCEN[Scenarios]
  end
  subgraph Portfolio
    ALLOC[Allocation] --> PNL[Profit and loss]
    ALLOC --> RISK[Risk]
    ALLOC --> BAL[Rebalance]
  end
  QL[Quick lookup dialog] -. cross-site .-> Dashboard
  QL -. cross-site .-> Portfolio
```
</details>
<!-- mermaid-svg:end -->

## Core Task Flow

<!-- mermaid-svg:start id="ia-task-flow" -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/ia-task-flow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/ia-task-flow-light.svg">
  <img alt="ia task flow diagram" src="../assets/diagrams/ia-task-flow-light.svg">
</picture>

<details>
<summary>View Mermaid source</summary>

```mermaid
flowchart LR
  A["10 s: KPI and temperature"] --> B["1 min: ladder, subscores, chart"]
  B --> C["3 min: staged-entry / maintenance scenario"]
  C --> D[Copy AI prompt or external quote]
```
</details>
<!-- mermaid-svg:end -->

## Cognitive Psychology: Quantitative Mapping

| Principle | Measured layout evidence | Effect |
| --- | --- | --- |
| Hick's Law | Bottom navigation = 4 options; ratio presets <= 3 groups | Decision time grows with log2(n+1); small sets keep choice fast |
| Miller's Law | KPI chunked 2x2; recent lookups <= 5; ladder labels grouped by side | Working-memory chunks stay within 7 +/- 2 |
| Fitts's Law | Bottom thumb zone targets >= 44x44 px; primary copy button full width | Larger, nearer targets reduce movement time and error |
| Shneiderman's Mantra | Overview KPI -> zoom/filter tabs and search -> details-on-demand dialogs | Overview first, details only on request |
| Gestalt proximity / common region | Warning and demo notices isolated in bordered regions; core rows with subordinate rows | Related items group visually; anomalies cannot blend in |
