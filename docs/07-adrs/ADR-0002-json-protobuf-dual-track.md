# ADR-0002: JSON + Protobuf Dual Track

## Context

Python `as_of` vs TypeScript `asOf` drift caused a visible stale-data bug; payload size mattered for mobile.

## Hypothesis

A Protobuf contract as single source of truth eliminates naming drift; binary payload will be smaller uncompressed.

## Experiment & Empirical Evidence

Measured 2026-12-24: JSON 42,241 raw / 6,768 gzip / 0.464 ms; Protobuf 21,727 raw / 7,546 gzip / 0.401 ms (docs/benchmarks.md).

## Decision

Ship both: Pages prefers .pb with JSON fallback; singlefile embeds JSON to avoid Base64 inflation.

## Consequences & Falsifiability

Contract safety with debuggability retained. Falsified if gzip JSON advantage grows enough that .pb adds only complexity.
